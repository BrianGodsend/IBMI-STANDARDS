# IBM i Coding Standards

Baseline standards for RPGLE/SQLRPGLE, CL/CLLE, SQL, CMD, PNLGRP, and DDS source
in **all Godsend Consulting IBM i repositories** — GCUTL, BSLIB, RBUTL, and any
future project. They were derived from the current best practice in these libraries —
primarily the Task Manager (`TM*`) and developer-utility (`RB*`) members in
**RBUTL**, which is the curated exemplar. BSLIB additionally carries legacy,
third-party, and scratch code that does *not* set the standard (see section 11,
Legacy and scratch code).

> **Canonical copy:** the master of this document lives in the `IBMI-STANDARDS`
> repository; every IBM i repo carries an identical copy so the standard travels
> with the code. Edit the master, then run its `sync-standards.ps1` to refresh
> the repo copies — don't edit a repo copy directly.

**How this document is organized.** This file carries the rules most tasks
need. Each section below that has more to say ends with a link to its topic
file in [`CODING-STANDARDS/`](CODING-STANDARDS/), which holds the section in
full, with its reasons and worked examples. **The topic file governs**; the
summary here is a pointer, not a restatement. Section numbers are the same in
both. Before writing or changing a member of a given type, read the topic file
for that type.

| Topic file                                                        | Sections          |
| ----------------------------------------------------------------- | ----------------- |
| [bldobj.md](CODING-STANDARDS/bldobj.md)                           | 1.3               |
| [layout-and-naming.md](CODING-STANDARDS/layout-and-naming.md)     | 1.4, 1.5          |
| [agent-jobs.md](CODING-STANDARDS/agent-jobs.md)                   | 1.6               |
| [rpg.md](CODING-STANDARDS/rpg.md)                                 | 2                 |
| [cl.md](CODING-STANDARDS/cl.md)                                   | 3                 |
| [sql.md](CODING-STANDARDS/sql.md)                                 | 4                 |
| [commands.md](CODING-STANDARDS/commands.md)                       | 5                 |
| [panel-groups.md](CODING-STANDARDS/panel-groups.md)               | 6                 |
| [uim-programs.md](CODING-STANDARDS/uim-programs.md)               | 7                 |
| [display-files.md](CODING-STANDARDS/display-files.md)             | 8                 |
| [messages.md](CODING-STANDARDS/messages.md)                       | 9                 |
| [legacy.md](CODING-STANDARDS/legacy.md)                           | 11                |
| [changing-members.md](CODING-STANDARDS/changing-members.md)       | 12                |

**Precedence:** when this document and an existing member disagree, follow this
document for new code. When this document is silent, match the closest RBUTL
sibling of the same member type.

**Section 12 is broader than the rest.** It governs *changing* any member of
any source physical file, in any library, whether or not that member is
covered by this document.

**The IBM manuals are on this machine. Read them before reasoning from first
principles.** A local, maintained set lives in:

```text
C:\Users\Public\Documents\Programming\IBM i Manuals
```

Around eighty PDFs, covering nearly everything this document touches — *ILE RPG
Language Reference* and *Programmer's Guide*, *CL Overview and Concepts*, the
three DDS manuals, *SQL Reference*, *SQL Programming*, *Embedded SQL
Programming*, *API Overview and Concepts*, *ILE Concepts*, *Application Display
Programming* (the UIM tag reference behind section 7), the REXX pair, and a
shelf of Redbooks.

**Some of it IBM no longer publishes, so treat the directory as irreplaceable
rather than merely convenient.** The ADTS set is the clearest case — *Source
Entry Utility*, *Programming Development Manager*, *Screen Design Aid*, *Report
Layout Utility*, *Data File Utility* — documenting tools this shop uses daily
and for which there is no current edition to download. The RPG/400 pair is
there for the same reason: fixed-form OPM code still exists in these libraries
(section 11) and nothing current describes it. Do not assume a manual can be
re-fetched; back the directory up as source, not as cache.

**A PDF that size does not read, it greps.** Extract once and search the text:

```text
pdftotext -layout "IBM i Manuals\Application Display Programming [sc415715].pdf" adp.txt
```

Several rules in sections 6 and 7 were worked out the expensive way and then
found stated plainly in that manual. One was corrected only after the manual
was finally consulted — the standard had recorded a formatting *default* as
though it were a constraint. **Check the manual first; it is faster than the
experiment and it is right.**

---

## 1. Universal member conventions

These apply to every source member regardless of language.

### 1.1 Standard header

Every member begins with, in order:

1. **Purpose comment** — what the member does, plus any design notes worth a
   paragraph. Write *why*, not just *what*.
2. **`MODIFICATIONS:` log** (see 1.2).
3. **BLDOBJ build directives** (see 1.3).
4. **Copyright** — `(c) Copyright Godsend Consulting, <first year>-<current year>`.
   In RPG this is the `ctl-opt copyright(...)` keyword; in CL the `COPYRIGHT`
   command; elsewhere a comment line (CMD) or `:COPYR.` tag (PNLGRP).

Comment syntax per language:

| Language       | Block comment                              | Build directive line           |
| -------------- | ------------------------------------------ | ------------------------------ |
| RPGLE (**FREE) | `///` doc block / `//`                     | `//  *>  <BLDOBJ CRTDFT/>`     |
| CL, CMD        | `/* ... */` with floating `+` continuation | `/*> CRTCMD ... <*/`           |
| SQL            | `/* ... */`                                | `/*> RUNSQLSTM ... <*/`        |
| PNLGRP         | `.*`                                       | `.*> <BLDOBJ CRTDFT/>`         |
| DDS (DSPF)     | `␣*` doc block / `A*`                      | `*> CRTDSPF FILE(&O/&N) ... -` |

**In CL and CMD, EVERY line of a multi-line comment ends with `+`.** The
continuation is not decoration on the `MODIFICATIONS` entries — it is what makes
the comment one statement. Without it the compiler takes each line as its own,
and the ones that do not open with `/*` are not comments at all:

```text
/*  Copies a job schedule entry to a new job name. +
 +
    ENTRYNBR selects which entry when the job name is not unique - +
     the same job name may hold several entries. +
*/
```

A blank separator line inside the block is a bare `+`, as above. **A hyphen at
the end of a line is lost**, because the `+` takes that position — so end a line
on a word and put the dash mid-line, or the sentence reads as a run-on after the
next edit.

### 1.2 MODIFICATIONS log

Every change appends a dated entry. Format is fixed — tools and habit depend on it:

```text
MODIFICATIONS:
BS  08/03/25  Created.
BS  06/15/26  Updated documentation to acknowledge that default
               values for an undefined location effectively remove
               all restrictions that can be set for a location.
@@
```

- `XX  MM/DD/YY  description` — contributor initials, US date, sentence-case
  description ending in a period.
- Entries are chronological, oldest first; **append new entries at the bottom**,
  immediately before the `@@` terminator line.
- Continuation lines align under the description, indented one extra space.
- **A change is everything that goes in one commit** — one move to production —
  however many days the work took. While a member's change is uncommitted, a
  later day's work extends that entry, with the date range below and the new
  work on its own continuation line. It does not start a new dated entry.
- **A change spanning more than one day carries a date RANGE**: the start date in
  the date column of the first line, the end date in the same columns on the
  **second** line, with the initials column left blank. Only two dates are ever
  shown, and only when the work actually crossed a day — a same-day change has no
  second date. Where the description needs no second line, the end date stands
  alone on one:

  ```text
  MW  09/07/18  Do not purge POSCL if the filegroup or blockout is not
                 populated for some reason.
  MW  06/21/19  Do not enforce Louise Paris edit.
  BS  11/22/19  Add question to allow blockout to be
      12/22/19   split by style if the buyer has been
                 configured to allow this feature.
  MW  06/21/20  Some change 2-day change text here.
      06/22/20
  MW  07/21/20  The last change
  @@
  ```

- One entry may describe several changes made together; start each on its own
  continuation line.
- The `@@` line terminates the log. Never remove it.
- `@todo` lines may follow the log (before the build directives) to record known
  future work. **One `@todo` per item** — two things to do are two lines, not one
  line with two sentences, so that each can be read, counted and struck off on
  its own. **Lowercase**, like every other ILEDoc command (§2.3): `@todo`, never
  `@TODO` or `@ToDo`.
- **The `@todo` line is a complete summary on its own.** A search for `@todo`
  shows that line and nothing else, so it must say what is to be done without
  the lines under it. Detail, where it is worth keeping, follows on
  continuation lines indented like a `MODIFICATIONS` continuation:

  ```text
  @todo Record the screen width each procedure needs, in IPPRGMS or IPMENUS.
         Some procedures require wide mode (27x132), others narrow
         (24x80), and nothing tells the menu driver which.
  ```

  A design discussion outgrows a `@todo`. Put it in its own section of the
  header and have the `@todo` refer to it.

### 1.3 BLDOBJ build directives

Each member embeds its own create commands between `*>` and `<*`; `BLDOBJ`
extracts and runs them.

- Use `<BLDOBJ CRTDFT/>` when the default create command is correct, and
  **always end with `<BLDOBJ EOF/>`**, which stops the scan.
- A member that builds nothing — copybook, CL `INCLUDE` member, notes —
  carries `<BLDOBJ NOBUILD/>` (which also ends the scan).
- **Declare in the source whatever the source can declare** (`HLPPNLGRP`,
  `VLDCKR`, `BNDDIR`, `ACTGRP`, …) and keep the directive at `CRTDFT`. A
  spelled-out create is forced only by something with no source form.
- **Member text lives in the source**, because it does not survive the IFS
  round trip:

  | Member type                                        | Where the text goes      |
  | -------------------------------------------------- | ------------------------ |
  | `.CMD`                                             | `TEXT(*CMDPMT)` on `CMD` |
  | CL program (`.CLLE`, `.CLP`)                       | `TEXT('…')` on `DCLPRCOPT` |
  | RPG with control options                           | `text('…')` on `ctl-opt` |
  | Everything else, RPG copybooks and CL includes too | `*> <BLDOBJ TEXT="…"/>`  |

- Put the directives **immediately after the `@@`**. In RPG they go inside the
  ILEDoc block, before its closing `///`.

Full section, including qualified build-library references (`&O`):
[CODING-STANDARDS/bldobj.md](CODING-STANDARDS/bldobj.md).

### 1.4 Layout

- **Line width is the source file's `SRCDTA` length, and a longer line is
  truncated silently:**

  | Source file                     | Line (`SRCDTA`) |
  | ------------------------------- | --------------- |
  | `QRPGLESRC`                     | **100**         |
  | `QPNLSRC`, `QSHSRC`, `QCPPSRC`  | **134**         |
  | `QTXTSRC`                       | **132**         |
  | Everything else                 | **80**          |

  Measure against `SRCDTA`, never the record length (which adds 12).
- **Section separators close a section; they do not head it.** A full-width
  comment rule follows the last line of each major section and every
  subroutine and subprocedure.
- **No end-of-line comments.** A comment goes on its own line above what it
  describes.
- Blocks read top-down: mainline, then error handling, then routines.

Full section, including truncation diagnosis and the QTEMP work-file trap:
[CODING-STANDARDS/layout-and-naming.md](CODING-STANDARDS/layout-and-naming.md).

### 1.5 Naming and member families

- A user-facing command is a family sharing one base name: `.CMD`, its CPP,
  and its `.PNLGRP` help. RPG suffixes: `…H` prototypes/constants copybook,
  `…P` procedure implementations.
- **Everything a copybook publishes carries the copybook's FULL object name as
  its namespace** — never a truncation, and no exemption for a copybook used
  by one family:

  | Kind      | Form                        | Example                |
  | --------- | --------------------------- | ---------------------- |
  | Constant  | `@FULLNAME_SCREAMING_SNAKE` | `@GUXLINF_ATR_MAX`     |
  | Template  | `fullname_lowercase_t`      | `guxlinf_infatr_t`     |
  | Procedure | `fullname_camelCase`        | `guxlinf_getSheetName` |

  External-file templates take the table's name (`tmusr_t`); IBM and
  third-party names keep their own.
- Object-role suffixes: `…SRV` service program (never `SVR`), `…AGT` agent,
  `…REQ` request table, `…DTQ` data queue.

Full section: [CODING-STANDARDS/layout-and-naming.md](CODING-STANDARDS/layout-and-naming.md).

### 1.6 Agents — the never-ending job pattern

The `…SRV` / `…REQ` / `…AGT` / worker family for a never-ending job, with
claiming, locking, recovery and shutdown rules:
[CODING-STANDARDS/agent-jobs.md](CODING-STANDARDS/agent-jobs.md). Read it
before building or changing one.

### 1.7 Control flow

These rules hold in every language: CL, RPG, SQL PL, and C or any other brace
language. They are **guidelines, not mechanical rules**. Each one exists for
readability and for ease of maintenance. Where a strict reading would hurt
either of those, the reading gives way. The recovery branch of an Island
Pacific process phase (3.6) is the standing example.

- **A label goes on its own line.** The label is easy to find, and a new first
  statement can be added at the label without disturbing the line that is there
  now. CL's column rules are in 3.2. The exception is a step label that shares
  its line with the command recording the step (3.6).
- **Conditional bodies are blocks.** Code the body of an `IF`, `ELSE` or `WHEN`
  as a block even when it is one statement: `DO … ENDDO` in CL, braces in C.
  This is the same reasoning as the label rule. A new first statement goes in
  without rewriting the conditional, and the block's extent is visible at a
  glance. CL's recognized one-liners are listed in 3.2.
- **A branch that leaves stands alone.** When a block ends by leaving, whether
  by `return`, `leave`, `iter`, `GOTO`, `RTNSUBR` or `break`, do not hang an
  `else` after it. The code that follows is simply the next statement:

  ```c
  /* Wrong: the else implies a choice that the return already made */
  if (a == b) {
    c = 1;
    return;
  } else {
    d = 3;
  }

  /* Right */
  if (a == b) {
    c = 1;
    return;
  }

  d = 3;
  ```

  The block says "if this condition is met, we end here". An `else` after that
  end suggests the two paths rejoin, and they do not.
- **`SELECT` is a switch.** RPG and CL let every `WHEN` test anything. Use
  `SELECT` the way C uses `switch`: every `WHEN` tests the **same** value or
  expression against a different result. When the `WHEN`s test different
  variables, or combine several conditions, the construct is an
  `if`/`elseif` chain. Write it as one.

  Newer RPG compilers accept the switched value on the `SELECT` itself, which
  states this intent directly. The compiler in use here does not support it
  yet, so do not use that form until it does.

---

## 2. RPGLE / SQLRPGLE

- **All new RPG is fully free-form** (`**FREE`); `.SQLRPGLE` when it has
  embedded SQL. Never write new fixed-form or hybrid code.
- Standard `ctl-opt` set, one keyword per statement, `copyright` then `text`.
  `ctl-opt` takes `BNDDIR`, never `BNDSRVPGM`.
- **Copybooks start with the include guard**, immediately after `**FREE`,
  ahead of the header. Document every prototype in ILEDoc: lowercase tags,
  `@param name Description`, `@return` (never `@returns`).
- Constants `@SCREAMING_SNAKE`; templates `name_t`, `template qualified inz`;
  camelCase variables; type keywords capitalized, other keywords lowercase,
  figurative constants uppercase; entry parameters `px…`.
- **Declare files externally, with `prefix()` of the record format name.**
  **Never `inz(*EXTDFT)`** — use plain `inz`. Be wary of `extfile()`/`extmbr()`.
- Program structure: `*ENTRY` block, `main()` block, `return;` always coded;
  subroutines only for flow plumbing, real logic in subprocedures; every
  routine gets an ILEDoc block (third-person verb, sentence case, no period).
- **Always parenthesize an `in %list(...)` test.** Indent 2; continuation lines
  double-indented and **start with the operator**.
- Embedded SQL: keywords uppercase, leading commas, alias every table,
  `DECLARE CURSOR` in `*inzsr`, test `sqlcode` against `@GUSQCPY_SQLCODE_*`.

Full section: [CODING-STANDARDS/rpg.md](CODING-STANDARDS/rpg.md).

## 3. CL / CLLE

- New CL is CLLE, started from `QCLSRC/TEMPLATE.CLP`. Text on
  `DCLPRCOPT TEXT('…')`.
- **The layout is what `F4=Prompt` produces**: command in column 14, keywords
  25, wrapped keywords 27, plus 2 per nesting level; wrap on a keyword
  boundary; labels in column 2 on their own line.
- Conditional bodies are `DO … ENDDO` blocks. Variable names at most 10
  characters after the `&`.
- **Every program uses the STDERR pattern** — global `MONMSG` to one handler
  that includes `FWDMSGH` — except Island Pacific setup and process phases,
  which have no global trap. Expected conditions are monitored per command and
  `RCVMSG … RMV(*YES)`.
- `MONMSG` cannot follow `CALLSUBR`; return a code instead.

Full section: [CODING-STANDARDS/cl.md](CODING-STANDARDS/cl.md).

## 4. SQL (QSQLSRC)

- DDL members are one `BEGIN … END` compound block of dynamic SQL that resolves
  the schema at run time; the probe table name ends with the member name.
  Re-runnable: `CREATE OR REPLACE`, identities re-seeded.
- Tables: long names with `FOR COLUMN` short names, domain-prefixed to avoid
  reserved words; hidden audit columns and a `<table>T1` trigger; **every
  temporal column gets a literal `DEFAULT`, never `NULL`**.
- **Block comments only, never `--`.** A `CASE` search condition may not hold a
  subquery. Test `sqlcode` after `PREPARE` and `OPEN`.
- **`COALESCE`, not `IFNULL`.** Treat IBM i Services columns as nullable. No
  `NULLS FIRST`/`LAST` on `ORDER BY`.

Full section: [CODING-STANDARDS/sql.md](CODING-STANDARDS/sql.md).

## 5. Commands (QCMDSRC)

- Every command declares `PROMPT`, `MSGF`, `HLPID(*CMD)`, `HLPPNLGRP(<own
  name>)` and `TEXT(*CMDPMT)`.
- Mixed-case text is fixed `*CHAR` with `CASE(*MIXED)`; `VARY` only for long
  text. A value that replaces the whole of a list or qualified parameter goes
  in `SNGVAL`; a pseudo-value goes in `SPCVAL`, not `VALUES`.
- The CPP bounds every list loop by the **count**, never the declared size.
- **Every command ends with the hidden `PGMXRF` parameter** (CPP first,
  command second). It is not optional.

Full section: [CODING-STANDARDS/commands.md](CODING-STANDARDS/commands.md).

## 6. Panel groups (QPNLSRC)

- Command help defines `<CMD>/ALL` (only `:IMHELP`s, no title), `<CMD>`, one
  `<CMD>/<PARM>` each, `COMMAND/EXAMPLES` and `ERROR/MESSAGES`. `:HELP` titles
  stay on one line.
- A period in column one is a control word: use `&period.`.
- Let the tags format: `:PARML` for parameter values, `:PK DEF.` for the
  default; `:HPn.` only for headings and never inside `:PV.`, `:PK.`, `:DT.`.
- Work-with panels: `DEPTH` counts separators, use `compact`, `MAXWIDTH` covers
  the heading.

Full section: [CODING-STANDARDS/panel-groups.md](CODING-STANDARDS/panel-groups.md).

## 7. Application display programming (UIM)

The driver and exit-program pair behind a work-with panel: call types,
`:VARRCD` versus `:LISTDEF`, confirmation lists, positioning, and maintaining
the list per entry rather than reloading it. Read
[CODING-STANDARDS/uim-programs.md](CODING-STANDARDS/uim-programs.md) before
writing or changing one.

## 8. Display files (QDDSSRC)

Record formats are `FMnn?` (`S` subfile, `C` control, `F` footer, `W` window …),
fields take their format's number. Full section:
[CODING-STANDARDS/display-files.md](CODING-STANDARDS/display-files.md).

## 9. Messages

- Message id = 2-character module id + type letter (`C`, `D`, `I`, `X`, `F`) +
  4 digits. **One module id per module**, so one `xxF0000` monitors it.
- Send message ids, not text. Write text the way IBM does: *member … file … in
  …*, completion messages in the past tense, no apostrophes. `*STATUS` text at
  most 76 characters assembled; `MSGDTA` supplies exactly the `FMT` bytes.

Full section: [CODING-STANDARDS/messages.md](CODING-STANDARDS/messages.md).

## 10. Cross-cutting rules

- **Self-documenting builds:** if it can't be rebuilt from its BLDOBJ
  directives, it isn't done.
- **Re-runnable everything:** DDL re-creates, programs clean up QTEMP, handled
  messages are removed from the joblog.
- **No duplicate knowledge:** lengths via `like()`, help via `IMHELP`, message
  text via `&msg(...)`, schema via `DFTRDBCOL` resolution. One source of truth
  each.
- **Order dependencies are documented at both ends** — e.g. the build-order
  `CASE` in `RUNTSKTM` and `TMOBJWRK`'s sort carry matching "keep in sync"
  comments. Do the same for any new coupled logic.
- **Coded values are numeric, not mnemonic.** This governs *codes* — values
  where a character stands in for a word the reader has to know: status,
  option, scope, selector. It has nothing to say about values that are already
  words, such as IBM-style special values (`*LIBL`, `*MERGE`) or text labels
  (`STEP07`); those are names and stay as they are. Codes store digits. A
  single letter is ambiguous the
  moment someone other than its author reads it: `C` is Continue, Confirmed,
  Cancel, … A digit makes no false promise, so the reader goes to the column
  text or the panel for the meaning instead of guessing wrong.
  - Number from 1 in the natural progression of the thing, and reserve **9 for
    the error or terminal state**, leaving room for states added later.
  - Where the values are nested scopes rather than distinct states, number them
    in widening order so the ordering itself carries meaning.
  - Keep the column `CHAR(1)` holding a digit — it is a coded value, not
    arithmetic — and spell every value out in `LABEL ON COLUMN … TEXT IS` so the
    decode travels with the table.
  - Write that legend as `value=Description`, description in **sentence case**,
    values separated by **comma + space**:
    `Status: 1=Running, 2=Complete, 9=Error`. Column `TEXT` caps at **50
    characters** — abbreviate the descriptions to fit and keep the authoritative
    decode in the design document; do not let the legend run past the cap and
    truncate mid-word, which is how IBM's own `QADSPPGM` legends ended up
    unreadable.
  - No `UPPER()` normalization for these columns in the `<table>T1` trigger;
    it is dead code once the domain is numeric.
  - The readable form belongs at the **command layer**, spelled out in full:
    `SPCVAL((*STDIP 1) (*DEVIP 2) (*ALL 3))`. The user types the special value,
    never the digit.

---

## 11. Legacy and scratch code

- `JUNK*` is scratch: never promote or cite it. Third-party members keep their
  style; a diverged fork is house code with an attribution.
- Legacy fixed form: match it for a small fix, convert to `**FREE` for an
  enhancement.
- **Embedded 5250 attribute bytes become one space each. New source is ASCII.**
  Control codes in data about to be displayed are replaced with x'3F' and
  restored after the read.
- The standard applies to each repository on its own; never reconcile one repo
  by copying from another.

Full section: [CODING-STANDARDS/legacy.md](CODING-STANDARDS/legacy.md).

## 12. Changing source members

**Read [CODING-STANDARDS/changing-members.md](CODING-STANDARDS/changing-members.md)
before changing any member of any source physical file**, by any means. In
short:

- IBM reads a member in **relative record order**, not `SRCSEQ` order.
- Change a line in place; **insert or delete by rewriting the whole member**.
  Never `INSERT` mid-member, never `DELETE` in place.
- Inserted lines take the previous `SRCSEQ` + 0.01; changed and inserted lines
  get today's `SRCDAT`, unchanged lines keep theirs.
- **Hash the whole member when reading it and again before writing**; on a
  mismatch, reload and start over.
