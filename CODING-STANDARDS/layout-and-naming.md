# IBM i Coding Standards: Layout, naming and member families

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

### 1.4 Layout

- **Line width.** The hard maximum is the source file's **`SRCDTA` length** —
  the source line itself — and a longer line is **truncated silently**:

  | Source file                                                                            | Line (`SRCDTA`) | Record length |
  | -------------------------------------------------------------------------------------- | --------------- | ------------- |
  | `QRPGLESRC`                                                                            | **100**         | 112           |
  | `QPNLSRC`, `QSHSRC`, `QCPPSRC`                                                         | **134**         | 146           |
  | `QTXTSRC`                                                                              | **132**         | 144           |
  | Everything else — `QCLSRC`, `QCMDSRC`, `QSQLSRC`, `QDDSSRC`, `QREXSRC`, `QMNUSRC`, ... | **80**          | 92            |

  **Measure against the `SRCDTA` column, never the record length.** A source
  physical file record carries a 12-byte prefix — a 6-byte sequence number and a
  6-byte date — that is not part of your line. Quoting the record length as a
  line limit hands you 12 characters that do not exist, and the overflow is
  discovered by truncation. That mistake is exactly how the `XFENV.SQLT` lines
  below got through review at 81 and 83 characters in an 80-column file.

  RBUTL practice is ~76, and these are a limit rather than a budget to spend.

  **Nothing warns you when you exceed it.** The line is cut when the member is
  written or transferred, and the loss surfaces later as a compile failure — or
  worse, as code that still looks right with a character missing. The dangerous
  case is a truncated string literal: lose the closing quote and the parser runs
  on into whatever follows, so the error is reported nowhere near the damage.
  This has actually happened here (`XFENV.SQLT`, two `LABEL ON COLUMN` lines at
  81 and 83 characters in an 80-wide file, both cut to exactly 80). Any tool that
  rewrites source in bulk will do this to every over-length line at once.

  **An over-length line is not the only cause of truncation, and the symptom is
  identical.** A build or source-manipulation tool that stages members through a
  work file — typically `QTEMP/QSQLSRC` or `QTEMP/QSQLTEMP` — truncates to
  *that* file's record length, whatever your lines measure. If the work file was
  created earlier by something else, at the wrong width, it persists for the life
  of the job and silently cuts every member that passes through it.

  Diagnose in this order:

  1. **Measure the longest line in the member.** If nothing exceeds the limit in
     §1.4, the member is not the problem and no amount of reformatting will fix
     it. Verified `XFBLD.SQLT`, whose longest line was 79 in an 80-column file,
     while the build still failed.
  2. **Delete the QTEMP work files and let the system recreate them** —
     `DLTF QTEMP/QSQLSRC`, and `QTEMP/QSQLTEMP` with it. Recreated on demand,
     they come back at the correct width.

  The failure surfaces from wherever the truncated text lands, which is rarely
  where the truncation happened. A compound `CREATE OR REPLACE` built as dynamic
  SQL goes to the SQL precompiler, which generates C and compiles it — so a cut
  line is reported as a **C compile error**, naming neither your member nor the
  work file. Balanced quotes plus a C-level error is the signature: the source is
  fine and something between it and the compiler is not.

  - **Hybrid RPG** (no `**FREE`): fixed-form specs are, well, fixed — their
    columns aren't a style choice. Free-form lines in a hybrid member must fit
    **columns 8–80** whatever the record length, because the compiler does not
    read free-form code past column 80.
  - **PNLGRP:** a `:HELP` title that would exceed 80 stays on one line (see §6)
    rather than wrapping or being abbreviated — that is what the 134 is for.
- **Section separators close a section; they do not head it.** A full-width
  comment rule follows the last line of each major section: the control
  options, the file declarations, the copybooks, the constants, the entry
  interface, each group of declarations, the mainline, and every subroutine
  and subprocedure. Do not put a banner (rule, title, rule) above a section.
  That was the old practice, and it is noise: the closing rule already marks
  the boundary, and the first declaration in a section says what the section
  is. A one-line comment that says something specific about the next
  declaration is still welcome. Inside a procedure, a shorter dashed rule
  separates minor groups (2.5).
  - RPG: `// ****...****` (free form), ` * ****...****` (fixed form),
    `// ----...----` (minor)
  - CL/SQL: `/* ****...**** */`
  - PNLGRP: `.* ****...****` with a `.* Title` + `.* -----` underline per section
- **No end-of-line comments.** A comment goes on its own line above what it
  describes. If it is worth saying, it is worth a full line, and related
  remarks belong together in one block comment, not scattered along the right
  margin.
- **Blocks read top-down:** mainline first, error handling next, subroutines/
  procedures last. In RPG each routine is introduced by its ILEDoc block (2.5);
  elsewhere, by a one-line comment saying what it does.

### 1.5 Naming and member families

- **Prefixes:** `TM*` / `*TM` = Task Manager, `RB*` = developer utilities,
  `BS*` = BSLIB personal utilities. `JUNK*` = scratch (never promote, git-ignored).
- A user-facing command is a **family sharing one base name**:
  - `QCMDSRC/NAME.CMD` — command definition (`HLPPNLGRP(NAME)`, `MSGF(TMMSG)`)
  - `QCLSRC/NAME.CLLE` or an RPGLE — command-processing program (CPP)
  - `QPNLSRC/NAME.PNLGRP` — command help
  - messages come from the shared `TMMSG` message file (`QREXSRC/TMMSG.REXX`)
- **RPG member suffixes:** base name = program/entry, `…H` = prototypes/constants
  copybook, `…P` = service-procedure implementations. Example: `RTVLOCTM` +
  `RTVLOCTMH`. An `…R` suffix (subprocedure-only module, e.g. `SQL2XLSXR`)
  appears in third-party code and tool-generated members — recognize it as a
  pattern, but it is not required for new members.
- Related CRUD commands funnel into one shared CPP distinguished by a
  `CONSTANT(*ADD|*CHANGE|…)` MODE parameter (e.g. `TMACRUSR`, `TMCCDTSK`).
- **Symbol namespaces — use the full object name, never a truncation.**
  A member that publishes names into other members — any `…H` copybook, and
  the `…P` implementation copybook that goes with it — prefixes **every**
  constant, template, and procedure it publishes with its own full name.

  **The namespace exists to prevent collisions, and that is a requirement, not
  a preference.** Every name a member publishes lands in the symbol table of
  every program that pulls it in, alongside the names from every other member
  pulled into the same program. Without a namespace those names compete, and
  the failure is a compile error at best and the wrong procedure at worst.
  That a prefix also tells a reader where a name came from is a large bonus —
  but it is the bonus, not the reason. Do not weigh the bonus against the cost
  and conclude a namespace is optional; the requirement is not negotiable.

  | Kind      | Form                        | Example                |
  | --------- | --------------------------- | ---------------------- |
  | Constant  | `@FULLNAME_SCREAMING_SNAKE` | `@GUXLINF_ATR_MAX`     |
  | Template  | `fullname_lowercase_t`      | `guxlinf_infatr_t`     |
  | Procedure | `fullname_camelCase`        | `guxlinf_getSheetName` |

  The namespace is the object name **in full**. An older IP convention dropped
  the two-character application id and namespaced on the remainder — `GUXLINF`
  publishing `xlinf_*` — and that is no longer used anywhere. Do not
  reintroduce it, and never mix the two within one member: `@GUXLINF_ATR_MAX`
  sitting beside `xlinf_infatr_t` is the specific defect this rule exists to
  prevent. The full name is what a reader greps for and what `WRKOBJ` shows;
  a truncation is a second name for the same thing.

  This applies to a `/copy` copybook exactly as it does to a bound service
  program — a copy member's names carry the same collision exposure as a
  `*SRVPGM`'s exports, which is why `GUSQCPYP` namespaces its procedures
  despite being copied rather than bound.

  **A copybook shared by only one closed family of programs is not exempt.**
  The argument for exempting one is that nothing outside the family will ever
  pull it in, so nothing can collide — but that premise is a claim about the
  future, and the include graph is what actually decides it. Copy members
  include each other, sometimes mutually behind their guards, so a member
  three includes away can acquire the whole set without anyone intending it.
  Check before believing the premise, and expect it to have already failed.
  `TMXXXWRKH` is the worked example: it serves the `WRK*TM` panel family, yet
  `RTVLOCTM` — a retrieve CPP, not a panel program — receives every one of its
  names through `RTVLOCTMH`, which `TMXXXWRKH` in turn includes.

  Two things keep their own names rather than taking the copybook's:

  - **External-file templates**, which are namespaced by the table they
    mirror — `dcl-ds tmusr_t extname('TMUSR')`. Two copybooks may declare the
    same one behind an `/IF NOT DEFINED` guard so both can be pulled in.
  - **Names owned by IBM or a third party** — the C types that arrive with
    `/copy QSYSINC/QRPGLESRC,IFS` (`size_t`, `mode_t`, `pid_t`), IBM API
    structure names, and third-party members, which keep their original
    spelling so they still match the documentation.

  Constants are namespaced by **what they describe**, which is not always the
  member that declares them. Three cases, all correct:

  - **Owned by the publishing member** — `@GUXLINF_ATR_MAX`. Takes the
    member's full name, as above.
  - **Owned by another object** — `@WRKOBJTM_PNLID` belongs to the `WRKOBJTM`
    panel group (see section 6), `@QUIM_*` to UIM. Takes that object's name,
    which is what keeps the panel-group constants matching their `:VARRCD`
    and `:LISTDEF` names.
  - **Owned by a concept rather than an object** — `@OPTNBR_*` for list option
    numbers, `@QUALOBJ_*` for qualified object names. There is no object to
    name, so a stable category prefix serves.

  The third case is a **fallback that has to be justified, not a free choice**.
  Use it only when no object owns the concept; if one does, its name wins. The
  risk being accepted is that nothing stops a second member declaring its own
  `@OPTNBR_*`, and two copy members pulled into one program would compete.
  That surfaces as a duplicate-definition compile error where the collision
  happens rather than as wrong behaviour at run time, which is what makes it
  tolerable — but only while the set of programs that can see the constant
  stays small.

  **`@SQLCODE_*` was in this list and has been taken out of it, which is the
  case working as intended.** The SQLCODE values had no owner, so three
  separate members each declared their own — and the moment two of them could
  be pulled into one program, the category prefix was a collision waiting to
  happen. Giving them an owner resolved it: `GUSQCPYH` already published
  `@GUSQCPY_SQLSTATE_CLASS_*`, so SQLCODE belonged beside it as
  `@GUSQCPY_SQLCODE_*`. **When a concept turns out to have a natural owner,
  move it — the fallback is not a resting place.**

  **So category prefixes must not appear in a general-use copybook.** A member
  written to be pulled in broadly — the API wrapper copybooks (`QAPIH`,
  `QILEH`, `QUIMH`), a library-wide utility header, anything a new program is
  expected to `/copy` as a matter of course — declares **only** constants in
  its own namespace. Two reasons: its reach is exactly what makes a category
  name likely to collide, and every name it declares is imposed on every
  consumer whether that consumer wants it or not. A category prefix is only
  defensible where the consumer set is bounded and known, as in a copybook
  serving one application family. Test it by asking who can see the constant:
  if the answer is "anything that might be written later," take the member's
  namespace instead.

  So the rule is that a namespace is the full name of whatever owns the
  symbol — not that every symbol in a file carries that file's name.

  Local subprocedures inside a single program are not published and take the
  plain `<verb><Object>` form of section 2.5.
- **Object-role suffixes.** Object names follow a 2+2+3 shape — application,
  area, object. Where the third element has no entity to describe, because the
  object is infrastructure rather than application, it names the object's
  **role** instead. These are reserved across all repos:

  | Suffix | Object type | Role                                                  |
  | ------ | ----------- | ----------------------------------------------------- |
  | `…SRV` | `*SRVPGM`   | Bound service program — the API other programs call   |
  | `…AGT` | `*PGM`      | Agent — a never-ending job that processes queued work |
  | `…REQ` | `*FILE`     | The request table an agent drains                     |
  | `…DTQ` | `*DTAQ`     | Data queue, where one is used as a doorbell           |

  `SVR` is **never** used for a service program. `SRV` and `SVR` sort adjacent
  in `WRKOBJ`, are one transposition apart when typing, and are
  indistinguishable when spoken aloud. Pick `SRV` and never write the other.

  Prefer a role suffix that stays true for the whole life of a row or object.
  `…REQ` beats `…QUE` for the request table because a sent row is still a
  request that was fulfilled, whereas it is no longer queued — and because
  `QUE` reads as `*DTAQ`/`*MSGQ` in an object listing.
