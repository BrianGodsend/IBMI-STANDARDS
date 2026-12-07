# IBM i Coding Standards: Messages

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 9. Messages

### 8.1 Message identifiers

A message id is a **3-character prefix and a 4-character number**. Compose the
prefix as a **2-character module id plus a type letter**, following IBM's own
scheme in `QCPFMSG`:

| Letter | Type                                              | IBM's |
| ------ | ------------------------------------------------- | ----- |
| `A`    | Action — inquiry messages expecting a reply       | `CPA` |
| `C`    | Completion                                        | `CPC` |
| `D`    | Diagnostic                                        | `CPD` |
| `I`    | Informational — including `*STATUS`               | `CPI` |
| `X`    | Text — titles, help text, NLS and cultural values | `CPX` |
| `F`    | Everything else — escape, notify                  | `CPF` |

So the Cross Reference module sends `XFF*`, `XFC*`, `XFD*` and `XFI*`. (IBM's
`F` stands for *facility*; `CPF` as a whole is System/38 compatibility. The
letter is worth keeping anyway, because a module needs a bucket for the messages
that are not one of the named types.)

**Match the letter to the send type**: `*COMP` is `C`, `*DIAG` is `D`, and both
`*INFO` and `*STATUS` are `I` — a status message is informational, not an
"everything else".

**But the letter records what the message IS, not every way it is ever sent** —
and the test is where it could have ORIGINATED. `*DIAG` is the one send type
that may be an escape in transit: forwarding an escape as a diagnostic is
routine, and is exactly what the `FWDMSGH` pattern of section 3.4 does. So a
message sent `*ESCAPE` in one place and `*DIAG` in another stays an `F` message
being used as a diagnostic.

That is also why `*STATUS` is unambiguous where `*DIAG` is not. A `*STATUS`
message is never sent as `*ESCAPE` and never arrives by being forwarded from one,
so it has no other origin to weigh — it is `I` and nothing else.

**Number by area within the prefix**, so related messages read together:
`XFF0nnn` for the build, `XFF1nnn` for environment definition. The number is
hexadecimal — `A`–`F` are legal digits — but **do not use them in user-defined
ids**. Reserve that for a custom version of an IBM message whose id already
contains them.

### 8.2 One module id per module

**Every message a module owns carries the same 2-character module id.** Only the
type letter varies.

**This exists because messages are monitored by prefix group.** `MONMSG
MSGID(CPF0000)` catches every `CPF` message; a module that spreads its messages
across unrelated prefixes forces every caller to name each one:

```text
             MONMSG     MSGID(... TSK0000 OBJ0000 LOC0000 DEP0000 +
                          EXC0000 UIM0000) EXEC(GOTO CMDLBL(STDERR))
```

Six prefixes for one module's failures, and a caller that names five of them
misses the sixth **silently** — the escape is simply not caught, and the failure
surfaces somewhere else as something else.

**Splitting by type letter does not reintroduce the problem**, which is the point
of putting the type in the prefix rather than in the number range. Only escapes
are monitored, and escapes are all `F`, so a single `xxF0000` covers what a
`MONMSG` needs. Completion, diagnostic and informational messages are read, not
trapped.

**Task Manager is the standing exception**, not a model. `TMMSG` predates this
rule and uses `TSK*`, `OBJ*`, `LOC*`, `DEP*`, `EXC*` and `UIM*`. It is left alone
because the remapping is genuinely hard — the areas hold colliding numbers, so
they cannot simply be re-prefixed — and it is tracked in
`GCUTL/QRPGLESRC/READMETM.MD` rather than done piecemeal. New modules follow the
rule.

### 8.3 Sending

- Product messages live in one message file per product (`XFMSG`, `TMMSG`), built
  from a `QREXSRC` REXX member.
- Programs send message IDs, not hardcoded text, wherever a message exists;
  status messages use `CPDA0FF`.
- **Write message text the way IBM writes it, so ours reads like the
  system's own.** Two patterns, both taken from `QCPFMSG`:

  | Rule                                           | Write                                         | Not                                        |
  | ---------------------------------------------- | --------------------------------------------- | ------------------------------------------ |
  | Name a member as *member … file … in …*        | `Skipped NOBUILD member BLDDEPH file QRPGLESRC in GCUTL.` | `… member BLDDEPH in QRPGLESRC, GCUTL.` |
  | A completion message is **past tense**         | `Skipped …`, `Created …`                       | `Skipping …`, `Creating …`                  |

  *Member &N file &F in &L* is the predominant form across `QCPFMSG`, and
  the comma form reads as a list of three things rather than one thing and
  where it lives.

  A completion message reports what has already happened, so it is past
  tense, as IBM's are — *Program X created in library Y.* The present
  participle belongs to a `*STATUS` message, sent while the work is still
  going on; on a completion message it reads as though the program never
  finished. Neither kind of message should sound like an error when nothing
  went wrong: *Skipped* reports a decision, where *is not built* reads as a
  failure.
- **Keep a `*STATUS` message to 76 characters assembled.** That is the text plus
  the *declared width* of every replacement value, not the width of what a
  particular caller happens to pass. Longer messages are truncated, and possibly
  not shown at all — either way the tail is lost, and the tail is usually the
  part that says what the program is doing.

  Measure it when the message is written: literal text with the `&n` tokens
  removed, plus each value's `FMT` length. `'Building cross reference &1.  &2'`
  with `(*CHAR 10) (*CHAR 30)` is 28 + 10 + 30 = 68.

- **`MSGDTA` must supply exactly the bytes the `FMT` declares.** A short
  `MSGDTA` leaves later replacement values reading whatever follows in storage,
  which shows as stray characters rather than as an error. Concatenating a
  10-byte variable with a shorter expression is the easy way to get this wrong:

  ```text
             CHGVAR     VAR(&STSTXT) VALUE('Scanning' *BCAT &LIB)
             SNDPGMMSG  MSGID(XFI0007) MSGF(XFMSG) MSGDTA(&ENV *CAT +
                          &STSTXT) TOPGMQ(*EXT) MSGTYPE(*STATUS)
  ```

  `&STSTXT` is declared at the `FMT` width, so the total is right whatever the
  text inside it happens to be.
- **No apostrophe in message text.** A `QREXSRC` message-file builder hands
  `MSG` and `SECLVL` to `ADDMSGD` inside CL quotes, so an apostrophe in the text
  closes the CL string early and the command fails with

  ```text
  CPF0001  Error found on ADDMSGD command.
  ```

  which names the command and says nothing about quoting. It surfaces on the
  *one* message that has one, so a file of forty builds thirty-nine and stops.

  Doubling it for CL does work, and costs **four** apostrophes in a REXX
  literal — `job''''s` yields `job''s`, which CL renders as `job's`. Reword
  instead: "the job library list", not "the job's library list". The
  possessive earns nothing in message text and the quadruple apostrophe is a
  trap for whoever edits the line next.
- Escapes propagate (FWDMSGH pattern / `%target('*PGMBDY': 1)`) so the original
  failure reaches the user.
