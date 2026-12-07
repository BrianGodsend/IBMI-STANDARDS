# IBM i Coding Standards: CL / CLLE

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 3. CL / CLLE

`QCLSRC/TEMPLATE.CLP` is the canonical skeleton — start new programs from it.

### 3.1 Member type and header

- New CL is **CLLE** (`.CLLE`). `.CLP` remains only for legacy/OPM-specific cases.
- Header: purpose comment, `MODIFICATIONS:` log (comment lines continued with
  `+`), BLDOBJ directives, then:

  ```text
             PGM        PARM(&TSKNAME &#TOLOC ... &PGMXRF)
             COPYRIGHT  TEXT('(c) Copyright Godsend Consulting, 2020-2026')
             DCLPRCOPT  DFTACTGRP(*NO) ACTGRP(*CALLER) +
                          TEXT('Retrieve Location Attributes')
  ```

- **The member text goes on `DCLPRCOPT TEXT('…')`**, not on a `BLDOBJ TEXT`
  directive (1.3), the same as RPG's `ctl-opt text` (2.2). The exception is a
  member that is only ever pulled in with `INCLUDE`. It has no `PGM` or
  `DCLPRCOPT` of its own, so its text goes on `/*> <BLDOBJ TEXT="…"/> <*/`,
  usually followed closely by `/*> <BLDOBJ NOBUILD/> <*/`. `FWDMSGH` is the
  worked example.

### 3.2 Layout

- Keyword form always — `DCL VAR(&X) TYPE(*CHAR) LEN(10)`, never positional
  (except `CMD`/`PARM` positional prompts where conventional).
- **The layout is what `F4=Prompt` produces.** That is the whole rule, and
  everything below follows from it: prompting emits keywords in **command
  definition order**, aligns the columns, and wraps at keyword boundaries. When
  in doubt about a statement's shape, prompt it and keep what comes back.

  The one thing prompting does not do is **indent** — SEU has no concept of
  block level, so the nesting in the table below is the house addition. (A VS
  Code formatter appears to apply the same rules *with* indentation, but driving
  it would mean a round-trip syntax check per line, which is far too slow to
  use in bulk.)

- **Columns follow standard CL prompting.** The command name occupies a 10-wide
  field followed by one blank, so the keyword column is always the command
  column **+ 11**:

  |                            | Command | Keywords | Wrapped keywords |
  | -------------------------- | ------: | -------: | ---------------: |
  | Top level                  | **14**  | **25**   | **27**           |
  | Inside one control block   | 16      | 27       | 29               |
  | Inside two                 | 18      | 29       | 31               |
  | …each level                | +2      | +2       | +2               |

  **A subroutine is a control block.** `SUBR`/`ENDSUBR` sit at column 14 and the
  body starts at 16 — which is a good reason to prefer `SUBR` over wrapping work
  in a `DO`, since it costs no extra level.

  - **Labels** start in column 2 on their own line, at any depth (1.7). The
    one exception is an Island Pacific process phase's `STEPnn:` label, which
    shares its line with `IPINCJOB` (3.6).
  - **`DCL` with `STG(*DEFINED)`** is indented 2 under the variable it overlays,
    shifting the line and its continuations right by 2 like any other level.
  - **Comments start in column 1**, not the command column, and then follow the
    indentation level like anything else: column 1 at top level, 3 inside a
    subroutine, 5 inside a block within it. Continuations align under the
    comment text.
  - Stay within the 80-column `SRCDTA` limit (§1.4) at every level; deeper
    nesting spends the same budget.

- **Wrap on a keyword boundary.** Given
  `MYCMD KWD1(xxx) KWD2(yyy) KWD3(zzz)`, break so the continuation *starts* with
  a keyword rather than splitting one across lines:

  ```text
             MYCMD      KWD1(xxx) KWD2(yyy) +
                          KWD3(zzz)
  ```

  Two things the column rules do not govern, so do not "correct" them:

  - **A command name longer than 10 characters** — a fully qualified name such as
    `HAWKEYE/DSPFILSETUP` — pushes its keywords right of the nominal column. The
    field cannot hold it; nothing is wrong.
  - **Large literals — SQL statements, built command strings — break the column
    rules on purpose, so the literal stays readable.** The command itself follows
    the normal columns; the *content* is laid out as what it is:

    ```text
                   CHGVAR     VAR(&SQL) VALUE('+
    DELETE +
      FROM qtemp.' *CAT &OUTFILE1 *TCAT ' a +
      WHERE a.tudlib <> ''' *CAT &JC_LIB *CAT ''' +
                                ')
    ```

    The `CHGVAR` sits at its proper column, the SQL starts in column 1 and is
    indented by SQL rules (§4.6), and the closing `')` returns to the
    continuation column. `RUNSQL SQL('` takes the same shape.

    **Prefer this to concatenating a statement across CL continuations.** Wrapping
    SQL at CL keyword columns produces text that is legal and nearly unreadable —
    the statement's own structure disappears, and a reviewer cannot see the
    clauses. Readability of the literal outranks column discipline here, which is
    why the exception exists rather than being tolerated.
- Commands UPPERCASE; comments sentence case.
- **Block form for conditionals:** wrap `IF`/`ELSE`/`WHEN` bodies in
  `DO … ENDDO` even when the body is a single statement, so a block can grow
  later without rewriting the conditional (1.7). Recognized exceptions where a
  one-liner is fine: the standard STDERR handler (`IF COND(&STDERR)
  THEN(RETURN)` — the most common one, written verbatim across programs),
  the occasional `SELECT`/`WHEN` one-liner such as the recovery branch of 3.6,
  and legacy code.

### 3.3 Declarations

Order after `PGM`/`COPYRIGHT`/`DCLPRCOPT`:

1. **Parameters**, in `PARM` order.
2. **`DCLF`** if the program reads a file (use `OPNID`).
3. **Named-constant style variables** (`DCL ... VALUE(...)`) used as enums,
   e.g. `&FROMTO_FRM ... VALUE(1)`.
4. **Locals, alphabetical**, except that a pointer comes directly before the
   variables based on it (below).
5. **`&STDERR` + the global MONMSG** (see 3.4) — always last.

- Structure overlays use `STG(*DEFINED)` with `DEFVAR`, indented two extra
  spaces under their base variable:

  ```text
             DCL        VAR(&JOBD) TYPE(*CHAR) LEN(20)
               DCL        VAR(&JOBD_NAME) TYPE(*CHAR) STG(*DEFINED) +
                            LEN(10) DEFVAR(&JOBD 1)
               DCL        VAR(&JOBD_LIB) TYPE(*CHAR) STG(*DEFINED) +
                            LEN(10) DEFVAR(&JOBD 11)
  ```

- **A declared variable's name is at most 10 characters after the `&`.**
  The compiler counts the `&` too, so its message gives the limit as 11:

  ```text
  Value '&ARG_TRSPA' for VAR exceeds 11 characters.
  Variable &ARG_TRSPASS is referred to but not declared.
  ```

  A field declared by `DCLF` with an `OPNID` is the exception. The compiler
  names it from the open ID, an underscore and the field name
  (`&RD_WRKARCSRC`), and that name can be longer.
- **Abbreviate names the way IBM does: three characters per component.**
  `&SAVMBR` is *save member*; a name needs a third part now and then, as in
  `&PRVEDTMBR`, *previous edit member*. Stay short of the full ten unless
  trimming would leave the name unreadable.
- **A pointer comes directly before the variables based on it**, whatever
  the alphabet says. The compiler has to have seen the pointer named on
  `BASPTR` by the time it reaches the based variable. Declared the other
  way round, the based variable is not declared at all, and the compile
  reports every use of it as a missing declaration. That is exactly what
  sorting the locals strictly produces, because `&FROMCHAR` sorts ahead of
  `&FROMPTR`. The pair sorts as one, by the pointer's name:

  ```text
             DCL        VAR(&FROMPTR) TYPE(*PTR)
             DCL        VAR(&FROMCHAR) TYPE(*CHAR) STG(*BASED) +
                          LEN(1) BASPTR(&FROMPTR)
  ```

- A matter of style rather than a rule: an overlay often takes an
  abbreviation of its base variable's name as a prefix, two letters and an
  underscore, so `&ROWDTA` has `&RD_NAM` and `&RD_LIB`. With only ten
  characters, a shorter prefix leaves more room for the part of the name
  that says which field it is.
- Qualified-object parameters are `*CHAR 20` (name + library) split with
  overlays, as above.
- A parameter that can carry special values (`*SAME`, `*N`, generics) is named
  `&#NAME`; resolve it into a plain working variable `&NAME` before use.

### 3.4 Error handling — the STDERR pattern

Every program monitors globally and funnels to one handler, except an Island
Pacific setup or process phase program, which has no global trap at all (3.6):

```text
             DCL        VAR(&STDERR) TYPE(*LGL) VALUE('0')
             MONMSG     MSGID(CEE0000 CPA0000 CPD0000 CPF0000 +
                          CPI0000 CPP0000 MCH0000 QSH0000 PDM0000 +
                          RNI0000 RNQ0000 RNS0000 RNX0000 RPG0000 +
                          SQL0000 SQ20000 SQ30000 TCP0000 USR0000) +
                          EXEC(GOTO CMDLBL(STDERR))
   ...
/* Handles thrown errors */
 STDERR:
             IF         COND(&STDERR) THEN(RETURN)
             CHGVAR     VAR(&STDERR) VALUE('1')

/* Forward messages, resignaling escape message(s). */
             INCLUDE    SRCMBR(FWDMSGH) SRCFILE(QCLSRC)
             RETURN
```

- A module adds its own message prefix to the MSGID list — `XFF0000` for the
  Cross Reference. Task Manager adds `DEP0000 EXC0000 LOC0000 OBJ0000 TSK0000
  UIM0000`, six prefixes for one module — the standing exception of section 9.2,
  not the pattern to copy.
- The `&STDERR` flag prevents handler re-entry; `FWDMSGH` (QMHMOVPM +
  QMHRSNEM) moves diagnostics to the caller and resignals the escape — callers
  see the original error, not a generic one.
- **Expected** conditions are monitored per-command and cleaned up immediately:

  ```text
             CHKOBJ     OBJ(QTEMP/&OUTFILE) OBJTYPE(*FILE)
             MONMSG     MSGID(CPF9801) EXEC(DO)
               RCVMSG     MSGTYPE(*LAST) RMV(*YES)
               CHGVAR     VAR(&EXISTS) VALUE('0')
             ENDDO
  ```

  Always `RCVMSG ... RMV(*YES)` a handled message so the joblog stays honest.

### 3.5 Subroutines and flow

- Mainline delegates with `CALLSUBR`; `SUBR ... ENDSUBR` blocks sit after the
  STDERR handler, each preceded by a one-line comment. Use `RTNSUBR` for early
  exit. Standard names: `INITPGM`, `SNDSTSMSG`, plus task-specific ones.
- **`MONMSG` cannot follow `CALLSUBR`.** A monitor placed after a `CALLSUBR`
  does not catch what happened inside the subroutine — it attaches to the wrong
  statement. So a caller cannot trap an escape thrown by a subroutine it called.

  Where the caller must react rather than let the escape reach the STDERR
  handler, **monitor each statement inside the subroutine and return a code**:

  ```text
             CALLSUBR   SUBR(BLDONE) RTNVAL(&RC)
             IF         COND(&RC *EQ -1) THEN(GOTO CMDLBL(NEXTONE))
  ```

  with the subroutine ending `RTNSUBR RTNVAL(-1)` on the failure path. The
  return variable must be a **4-byte signed integer** — `TYPE(*INT) LEN(4)`.

  Reset the variable before the first call in a loop. After a failed iteration it
  still holds -1, and a subroutine that succeeds without an explicit
  `RTNVAL` will not necessarily clear it.

  Use this only for conditions the caller can act on — typically a property of
  the data being processed, where the next item may still succeed. A genuine
  error still escapes to the STDERR handler; converting those to return codes
  discards the message that says what went wrong.
- Optional parameters: `IF COND(%PARMS *GE n *AND %ADDR(&VAR) *NE *NULL)`.
- Work files live in `QTEMP`; inline SQL uses `RUNSQL ... COMMIT(*NONE)`;
  file repositioning uses `OVRDBF ... POSITION(*RRN &N) SECURE(*YES)` followed by
  `DLTOVR` — always scope and remove overrides.
- **Create an outfile explicitly, and remove its size limit.** Do not let the
  command that fills it create it as a side effect:

  ```text
             CRTDUPOBJ  OBJ(QADSPPGM) FROMLIB(QSYS) OBJTYPE(*FILE) +
                          TOLIB(QTEMP) NEWOBJ(XFPGMREF)
             CHGPF      FILE(QTEMP/XFPGMREF) SIZE(*NOMAX)
  ```

  `CRTDUPOBJ` of the IBM-supplied template (`QADSPPGM`, `QADSPOBJ`, …) gives the
  correct record format, and `CHGPF SIZE(*NOMAX)` removes the member size limit
  the template carries.

  **The `CHGPF` is not optional.** The inherited limit is generous enough that
  development-sized data never reaches it, so omitting it fails only once the
  program is pointed at real volume — and it fails as a member-full condition on
  a `QTEMP` file, which explains nothing about the program that caused it. A
  limit that only bites in production is worse than one that bites immediately.

### 3.6 Island Pacific setup and process phase programs

An Island Pacific procedure runs as a pair of CLLE programs, in whichever
repository the procedure lives:

- The **setup phase** collects any options. It then calls `IPSETJOB`, which
  asks whether to submit or run interactively, and either submits the process
  phase with `IPSBMJOB` or `CALL`s it with the job id.
- The **process phase** does the work in recoverable steps. It starts with
  `IPSTRJOB`, then branches to the step recorded in the LDA (positions 295–296)
  so that a recovered job resumes where it stopped. Each step opens with its
  `STEPnn:` label and `IPINCJOB STEP(nn)` **on the same line**, which ties
  the label and the step it records together. The label is in column 2 and the
  command in its usual column 14. `STEP99` cleans up — it clears the job id
  members, removes overrides and ends with `IPENDJOB`.

  ```text
   STEP01:     IPINCJOB   STEP(01)
               IPSNDMSG   MSG('Downloading the styles.')
  ```

  The branch to the recorded step is a `SELECT` of one-line `GOTO`s:

  ```text
               SELECT
                 WHEN       COND(&STP *EQ '01') THEN(GOTO CMDLBL(STEP01))
                 WHEN       COND(&STP *EQ '05') THEN(GOTO CMDLBL(STEP05))
                 WHEN       COND(&STP *EQ '99') THEN(GOTO CMDLBL(STEP99))
               ENDSELECT
  ```

  A strict reading of 1.7 would make each `WHEN` a `DO`/`GOTO`/`ENDDO` block,
  or a stand-alone `IF` for each step, because each one leaves. Write it as
  shown anyway. The pattern is common enough to read at a glance, and a `WHEN`
  here never grows past its single `GOTO`.

Two rules for these programs override the rest of section 3:

- **No global error trap.** Neither phase declares `&STDERR`, the global
  `MONMSG` or the STDERR handler of 3.4. Any error is left to bubble up. The
  job stops at the step it was on with the message in front of the operator,
  and the operator decides what to do: fix the cause and recover the job from
  that step, or cancel it. A handler adds nothing to that, and anything more
  elaborate takes the decision away from the person who has to make it.

  Expected conditions are still monitored per command and cleaned up, exactly
  as in 3.4 — for example, `CPF3288` on the `CHGPFM` that checks whether the
  job id member already exists.
- **`IPJOBID` only when the setup itself works with job id members.**
  `IPSETJOB` returns the job id that `IPSBMJOB` and the `CALL` pass to the
  process phase. A setup phase with no job id members of its own has no use
  for `IPJOBID`.

Two more rules apply to the programs the process phase calls:

- **The process phase does the overrides.** Overrides to job id members, and
  to files that live in another library (resolved in the CL, for example
  through `RB403Z RETMODLIB`), are done by the process CL, scoped
  `OVRSCOPE(*CALLLVL)` with `SECURE(*YES)`. The programs it calls declare
  those files plainly, with no `extfile()` or override of their own (2.4).
- **Called programs read job values from the LDA.** When a value is in the LDA,
  such as the procedure's setup program name (`@ldPgm`), the called program
  reads it there through the LDA copybook. It is not passed as a parameter.
