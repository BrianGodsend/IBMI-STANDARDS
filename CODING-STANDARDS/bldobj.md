# IBM i Coding Standards: BLDOBJ build directives

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

### 1.3 BLDOBJ build directives

There is no external build system. Each member embeds its own create/compile
command(s) between `*>` and `<*` markers; the `BLDOBJ` command extracts and runs
them on the IBM i (see `QRPGLESRC/BLDOBJ.SQLRPGLE` header for the full reference).

- If the default create command for the member type is correct, use:

  ```text
  /*> <BLDOBJ CRTDFT/>                                                <*/
  /*> <BLDOBJ EOF/>                                                   <*/
  ```

- Otherwise spell out the command(s) with substitution variables — `&O` object
  library, `&L` source library, `&F` source file, `&N` member, `&ON` object name,
  `&T` type, `&X` member text:

  ```text
  /*> CRTCMD CMD(&O/&ON) SRCFILE(&L/&F) SRCMBR(&N) PGM(TMACRUSR)      <*/
  /*> <BLDOBJ EOF/>                                                   <*/
  ```

- Prefix a command with `IGN:` when its failure must not stop the build
  (e.g. `IGN:DLTF QTEMP/OUTPUT`).
- Always end with `<BLDOBJ EOF/>` so scanning stops. **Without it BLDOBJ reads
  the whole member** looking for directives it will not find, on every build.
  That is the entire job of the tag — it bounds the scan and nothing else.
- **`CRTDFT` and `EOF` are not the same kind of tag.** `CRTDFT` inserts the
  default create command for the member type; `EOF` stops the scan. A member
  with neither still builds, because BLDOBJ derives the same default once it has
  read to the end and found nothing — so `CRTDFT` buys clarity and `EOF` buys
  the read.
- **A member that builds nothing carries `<BLDOBJ NOBUILD/>`** — a copybook
  (`…H`, `…P`), a CL `INCLUDE` member (`FWDMSGH`), a reference layout, notes.
  Without it, compiling a whole source file runs the default create command
  over every one of them and each one fails. With it, BLDOBJ runs nothing
  and completes with *Skipped
  NOBUILD member &N file &F in &L* — a completion message, because nothing went
  wrong. `NOBUILD` ends the scan as `EOF` does, so it needs no `EOF` with it.
  Read it as **`EOF` that allows there to be no commands**. Commands coded
  above it still run — `CRTDFT` then `NOBUILD` builds the object — and
  BLDOBJ logs an informational message that `NOBUILD` was treated as `EOF`.
  Only a member with no command before it is skipped.

  It is a GCUTL `BLDOBJ` directive (11/11/26). A `BLDOBJ` that predates it
  does not recognize the tag and falls through to the default create, so a
  member marked `NOBUILD` behaves exactly as an unmarked one there.
- Keep directives correct when copying a member — that *is* its build script.

**Declare in the source whatever the source can declare, and the directive stays
`CRTDFT`.** Most of what looks like it needs a spelled-out create command does
not, because the same attribute has a source form:

| Attribute                 | Source form                                  | Not                      |
| ------------------------- | -------------------------------------------- | ------------------------ |
| help panel group, help id | `HLPID` / `HLPPNLGRP` on the `CMD` statement | `CRTCMD` parameters      |
| validity checker          | `VLDCKR` on the `CMD` statement              | a `CRTCMD` parameter     |
| choice program            | `CHOICEPGM` on the `PARM`                    | anything at create time  |
| bound service program     | `BNDSRVPGM` on `DCLPRCOPT` (CL)              | a spelled-out `CRTBNDCL` |
| binding directory         | `BNDDIR` on `DCLPRCOPT` or `ctl-opt`         | a spelled-out create     |
| activation group          | `ACTGRP` on `DCLPRCOPT`                      | a create parameter       |

A custom command is forced only by something with **no** source equivalent —
`PGM()` on a command whose CPP is named differently, or the `CRTPF` keywords a
DDS member cannot carry. Everything else belongs in the member, where a reader
finds it.

**The failure mode is silent.** An attribute that lived only on a hand-written
build script disappears when the script is replaced by `CRTDFT`, and the object
is created without it. A command whose `HLPPNLGRP` was on its old `CRTCMD` builds
perfectly and has no help.

**Naming the BUILD library has no source form either, and that moves the
attribute to the create command.** When a command library need not be on the
library list, the references from the command to the CPP and the help panel
must resolve without the library list — a menu driver launched by a qualified
name is the case that produced this rule (`STRMNUIP`).
Source cannot say *the library this is being built into*; only a substitution
variable can, and BLDOBJ substitutes only in the directives:

```text
/*> CRTCMD CMD(&O/&ON) PGM(&O/GUIPMNU) SRCFILE(&L/&F) SRCMBR(&N) -  <*/
/*>        HLPPNLGRP(&O/STRMNUIP) HLPID(*CMD)                       <*/
```

Three rules follow, each learned while building `STRMNUIP`:

- **Take the attribute OFF the `CMD` statement.** *CL Overview and Concepts*:
  "Values that are specified on the CMD statement take precedence over any
  values specified on the CRTCMD command." A `HLPPNLGRP(STRMNUIP)` left on the
  statement silently undoes the qualified one on the create.
- **`HLPID` goes with `HLPPNLGRP`.** `CRTCMD` validates the `CRTCMD`
  parameters on their own, rejecting a panel group without a help id even when
  the `CMD` statement supplies one. Keep the pair together on the create, and
  off the statement, so a later change to one copy cannot be overridden by the
  other.
- **Qualify only what the command uses.** `MSGF` serves `DEP` statements; a
  command with no `DEP` statements has no use for `MSGF`, qualified or not.

`&O`, not `&L` — the object library, not the source library. The reference is
fixed when the command is built, which suits a build-per-location promotion and
does not suit a copy: a command duplicated, moved or restored into another
library still references the library the command was built in. Say so in the
member header, because nothing else will, and give the `CHGCMD` that repoints
a copied command.

`PRDLIB` looks like an alternative and is not one. The product library stays on
the list for as long as the CPP runs — for a menu, the whole session.

**Member text lives in the source.** Source edited off-platform round-trips
through the IFS, and a source physical file member's **text description does not
survive that trip**. The only place it can be kept is the member itself, so every
member carries its own:

| Member type                                          | Where the text goes                        |
| ---------------------------------------------------- | ------------------------------------------ |
| `.CMD`                                               | `TEXT(*CMDPMT)` on the `CMD` statement (5) |
| CL program (`.CLLE`, `.CLP`)                         | `TEXT('…')` on `DCLPRCOPT` (3.1)           |
| RPG with control options (`.RPGLE`, `.SQLRPGLE`)     | `text('…')` on `ctl-opt` (2.2)             |
| Everything else, RPG copybooks and CL includes too   | `*> <BLDOBJ TEXT="…"/>`                    |

So altering the source is what preserves the source. This applies even to
members that are never built — a reference-only layout still has member text
worth keeping, and a `TEXT` directive carries no create command, so it does not
make the member buildable.

**Put it immediately after the `@@`.** Two reasons, and the second is the
general one:

- `@@` is the marker everyone navigates to, because appending a `MODIFICATIONS`
  entry means finding it and working back. A directive on the line after it is
  seen by anyone who touches the member; the same directive above the include
  guard, or anywhere else in the header, is documentation nobody scrolls to.
- It is **one location for every member type**. A buildable member already
  carries its create commands there, so putting the text directive in the same
  place means source-only and source-to-object members read alike — you look
  after the `@@` and find whatever that member has, without first working out
  which kind it is.

**Text at the top is better than no text at all.** A member carrying the
directive somewhere else in the header is not broken and is not worth a sweep;
move it down when you are in the member for another reason.

**In RPG, the directives live INSIDE the ILEDoc block** — after the `@@`, with
the closing `///` after them:

```rpgle
///
//  Purpose of the member ...
//
//  MODIFICATIONS:
//  BS  08/20/26  Created.
//  @@
//  *>  <BLDOBJ CRTDFT/>
//  *>  <BLDOBJ EOF/>
///
```

This follows from the rule above rather than adding to it: the point of putting
the directive after the `@@` is that whoever appends a `MODIFICATIONS` entry sees
it, and a closing `///` between the two separates them for no reason. The header
is one block, so it closes once, at the end.

It applies to **every** RPG member — program, module and copybook alike. There is
nothing about a copybook that makes its header different from a program's.

**CL is left alone, for now.** CLLE supports ILEDoc too, but nothing in these
repos uses it — not one `@param` across `QCLSRC`, against several hundred in
`QRPGLESRC` — and it is not established that anything reads it, including the
VS Code extension. So a CL member keeps its `/*> … <*/` directive lines as they
are: there is no block for them to be inside of, and inventing one would mean
choosing a convention with no consumer to validate it. Not a gap to be filled by
whoever notices it next.
