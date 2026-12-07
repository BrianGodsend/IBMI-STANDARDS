# IBM i Coding Standards: Commands (QCMDSRC)

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 5. Commands (QCMDSRC)

```text
/*  MODIFICATIONS: +
    BS  08/02/25  Created. +
    @@  */
/*> CRTCMD CMD(&O/&ON) SRCFILE(&L/&F) SRCMBR(&N) PGM(TMACRUSR)       <*/
/*> <BLDOBJ EOF/>                                                    <*/
/*  (c) Copyright Godsend Consulting, 2025-2026 */
             CMD        PROMPT('Add User') MSGF(TMMSG) HLPID(*CMD) +
                          HLPPNLGRP(ADDUSRTM) TEXT(*CMDPMT)
```

- Every command declares `PROMPT`, `MSGF(TMMSG)` (or product message file),
  `HLPID(*CMD)`, and `HLPPNLGRP(<own name>)` — help is not optional.
- **The command's text is its prompt: `TEXT(*CMDPMT)`.** Writing the prompt a
  second time as `TEXT('Add User')` adds nothing but a second literal to keep
  in step with the first. Write the text out only for a command with no
  prompt — `PROMPT` omitted or `PROMPT(*NONE)` — where there is nothing for
  `*CMDPMT` to refer to. `ADDTXTDIR` applies the same rule when it writes the
  keyword.
- `PARM` conventions:
  - `EXPR(*YES)` on user-enterable parameters.
  - Mixed-case text parameters: `TYPE(*CHAR) LEN(n) CASE(*MIXED)`, **fixed
    length**. See below before reaching for `VARY`.
  - Special values via `SPCVAL((*NONE ' '))` mapping to storable values.
  - Selection lists via `CHOICE(*PGM) CHOICEPGM(<…CHC program>)`.
  - Shared-CPP commands pass their mode as
    `PARM KWD(MODE) TYPE(*CHAR) CONSTANT('*ADD')`.
  - **A special value that replaces the WHOLE parameter goes in `SNGVAL`.**
    `VALUES` and `SPCVAL` are **per element**. On a single, base-data-type
    parameter that is exactly right and `SPCVAL` is where special values go —
    the element *is* the parameter, so `SNGVAL` has nothing to add. The
    distinction bites on every **compound** parameter:

    | Parameter              | Why it is compound                |
    | ---------------------- | --------------------------------- |
    | `MAX()` greater than 1 | a list of elements                |
    | `TYPE(ELEM-label)`     | a list of parts, one `ELEM` each  |
    | `TYPE(QUAL-label)`     | a qualified name, one `QUAL` each |

    On any of those, `SPCVAL((*SAME))` says *each entry may be `*SAME`*, so
    `LIBL(*SAME QGPL)` and `LIBL(*SAME *SAME)` are both accepted. `SNGVAL`
    ("single value") is the one that means **this value may only appear alone**,
    which is what `*SAME`, `*NONE`, `*ALL` and their like almost always want.
  - **A list of BASE-DATA-TYPE elements arrives as a 2-byte binary count
    followed by the elements, each at its FULL declared length.** Fixed-length
    `*CHAR`, `*NAME` and decimal elements are padded to `LEN()`, so the stride is
    constant and the structure maps directly — in RPG as a `dim()` array behind
    the count, in CL as `%BIN` plus `%SST` or a `STG(*DEFINED)` overlay:

    ```rpgle
    dcl-ds xxx_libl_t  template qualified inz;
      count          Int(5);
      library        Char(10) dim(250);
    end-ds;
    ```

    A `VARY` element does not lay out this way — each carries its own length — so
    do not assume a constant stride for one.
  - **`MAX()` over `ELEM` or `QUAL` is a DIFFERENT structure. Do not reach for a
    `dim()` array.** The elements are not contiguous; the parameter opens with a
    count and then an **offset table**, and each entry carries its own element
    count before its components:

    | Offset                     | Content                                                                          |
    | -------------------------- | -------------------------------------------------------------------------------- |
    | 1–2                        | number of entries passed (2-byte binary)                                         |
    | 3 …                        | one **2-byte offset** per entry, relative to the start of the parameter          |
    | *per entry, at its offset* | 2-byte count of elements supplied, then the components at their declared lengths |

    `QCLSRC/INF2XLSX.CLLE` is the worked reference — `PARM KWD(ATR) TYPE(EATR)
    MAX(50)` with `ELEM` lengths 50 and 256. It walks the offset table with a
    based pointer, advancing `%OFS(&ATROFSPTR)` by 2 per entry and setting the
    entry pointer to `%OFS(&ATRPTR) + &ATROFS`. The declared sizes confirm the
    layout: entry = 2 + 50 + 256 = 308; 50 offsets × 2 = 100, plus 50 × 308 =
    15,400, giving the `LEN(15502)` = 2 + 15,500 on the receiving variable.

    **The offset table is the authority on where an entry is — never compute
    it.** The entries have been observed loaded **back to front**: the first
    offset points at the *last* entry in storage, so walking the offsets forward
    walks backwards through the array. That is an observation rather than
    documented behaviour, which is exactly the point — the arrangement is not
    something to depend on in either direction, and reading the offsets is what
    makes it not matter. Stride arithmetic would land on the wrong entry even
    with every length correct.

    **Confirm the layout before writing against it.** The above is verified for
    `ELEM`; a `QUAL` inside a list is not, and IBM documents these structures per
    parameter type rather than as one rule. The widths in particular are easy to
    get wrong — 2 bytes, not the 4 the shape suggests.
  - **The CPP must bound every loop by the COUNT**, never by the declared
    dimension. The command materialises the elements it was
    given, not `MAX()` of them, so the array past the count is not blank and is
    not reliably even this parameter. Probed with one `*SAME` in each of two
    lists followed by a `MODE` constant:

    ```text
    LIBL   n=00001 [1]=*SAME [2]= <attr>*SAME
    MRGENV n=00001 [1]=*SAME [2]=*RSTD
    MODE   = *RSTD
    ```

    `MRGENV` element 2 returned `*RSTD` — the value of the **`MODE` parameter
    that follows it**. Reading past the count reads adjacent parameter data,
    which looks like a plausible name and would be written to the table as one.
    **What lies past the count is the call stack**, so this is not a tidy-up: it
    is reading storage that belongs to something else, and the value it returns
    changes with the caller.
  - **`RSTD(*YES)` restricts which values are accepted, not how many**, so it is
    no substitute for `SNGVAL` — `MAX()` governs the count independently.
  - **What `DFT` may be, in order.** A default has to be:

    1. valid for the data type — length and precision;
    2. inside `RANGE` and any other restriction;
    3. one of `VALUES`, where `RSTD(*YES)` is specified;

    **…or one of `SPCVAL`, which overrides all of it.** `SPCVAL` is special in
    the literal sense: a value declared there is available to `DFT` whatever
    else the parameter says, including when it resolves to something the
    restrictions would reject.

    ```text
    PARM  KWD(NBR) TYPE(*INT) RANGE(11 22) SPCVAL((*JUNK -1)) DFT(*JUNK)
    ```

    That is legal and passes `-1` to the CPP. `DFT(-1)` on the same parameter
    is not, because `RANGE` governs values written literally.

    So a default that will not fit the restrictions is not a reason to loosen
    them — it is a reason to name the value in `SPCVAL`, which is also how the
    CPP ends up receiving something it can recognize as "the user said nothing"
    rather than a number in the valid range that has to double as a flag.
  - **`VALUES` is the parameter's real domain. Anything that is not a member of
    it goes in `SPCVAL`** — even when it looks like it belongs, and IBM special
    values look like they belong.

    An object type parameter is the clean example. `*CMD`, `*DTAARA`, `*FILE`,
    `*PGM` and `*SRVPGM` are IBM object types: a subset of a real enumeration,
    so they are `VALUES`. A `*DFT` or `*ALL` meaning *do not filter on type* is
    not an object type at all, however much the asterisk makes it look like one
    — it is a pseudo-value, and it belongs in `SPCVAL` where it can resolve to
    the blank the CPP actually wants.

    The tell is not the leading asterisk, which both kinds carry. Ask whether
    the value **names a member of the set the parameter is about**. `*FILE`
    names an object type. `*DFT` names a decision about filtering.

    Getting it wrong compiles and works, which is why it persists — `IPOXINQ`
    carried `*OBJ` in `VALUES` for twenty years. The cost is that the prompt and
    the help present a pseudo-value as though it were one more object type, and
    the parameter stops documenting its own domain.
  - **`CONSTANT` requires `MAX(1)`** — `CPD6228`. A list parameter cannot be
    locked with it, so a shared-CPP command that must pass a list parameter it
    has no use for declares it with `SNGVAL` and a `DFT` instead.

**`VARY(*YES *INT2)` is for long text, and it is a cost to justify.** A varying
parameter arrives as a 2-byte length followed by the data. RPG receives that as a
`Varchar` and nothing more is needed. **CL has no varying type**, so a CL CPP must
take the parameter apart by hand — a base variable plus two `STG(*DEFINED)`
overlays, and an `%SST` to extract:

```text
             DCL        VAR(&RCPV) TYPE(*CHAR) LEN(10242)
               DCL        VAR(&RCPL) TYPE(*INT) STG(*DEFINED) LEN(2) +
                            DEFVAR(&RCPV 1)
               DCL        VAR(&RCPD) TYPE(*CHAR) STG(*DEFINED) +
                            LEN(10240) DEFVAR(&RCPV 3)
   ...
             CHGVAR     VAR(&RCP) VALUE(%SST(&RCPD 1 &RCPL))
```

Three declarations per parameter, and most CPPs are CL. So:

| Field                                                                                             | Form                                                     |
| ------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Tens of bytes — a description, a name, a subject                                                  | fixed `TYPE(*CHAR) LEN(n) CASE(*MIXED)`                  |
| Hundreds of bytes or more — a note body, a recipient list, an SQL statement                       | add `VARY(*YES *INT2)`                                   |
| Any length, where the CPP is **RPG** and the value maps to a `VARCHAR` column typed with `like()` | add `VARY(*YES *INT2)` — one shape from command to table |

The test is whether the CPP genuinely benefits from being **told** the length. At
50 bytes it does not: `%TRIMR` is free and the buffer is trivial, so the overlays
buy nothing. At 5,000 or 10,000 they buy something real.

**Existing `VARY` parameters stay as they are — not violations, and not tracked
for revision.** The cumbersomeness is its own filter: nobody writes three overlay
declarations per parameter by accident, so where `VARY` is already in place
someone had a reason. Changing it would land on a working CPP for no behavioural
gain. This rule governs new parameters.

This rule was rewritten 08/17/26. It previously read `VARY(*YES *INT2)` flatly for
every mixed-case text parameter, generalized from four commands — three of which
share one **RPG** CPP (`TMACRUSR`, 50-byte parameters against `VARCHAR(50)`
columns), while the fourth (`SNDXLSX`, 10240/5000/255) is CL and pays nine `DCL`s
to receive three parameters. Meanwhile a dozen other commands already used fixed
`*CHAR` with `CASE(*MIXED)`. The stated rule was the minority practice.

- Every command ends with the hidden cross-reference parameter:

  ```text
               PARM       KWD(PGMXRF) TYPE(QPGMXRF) PGM(*YES)
   QPGMXRF:    QUAL       TYPE(*NAME) LEN(10) CONSTANT(<CPP name>)
               QUAL       TYPE(*NAME) LEN(10) CONSTANT(<command name>)
  ```

  The CPP receives it as a 20-byte qualified name (`pxPgmXrf` / `&PGMXRF`).

  **This parameter is what makes command usage cross-referenceable, and it is
  not optional.** No compiler records "this program used command X" — command
  invocation leaves no reference behind. `PGM(*YES)` on a qualified name does:
  the compiler records it as a **program reference**, and because the two
  constants are *CPP first, command second*, the reference arrives with the CPP
  in the object field and **the command name in the library field**. A cross
  reference build detects that pairing and turns it into a command reference.

  Omit the parameter and the command becomes invisible to the cross reference —
  "what uses this command" answers nothing, and nobody can tell whether it is
  safe to change. Get the two constants the wrong way round and the pairing does
  not match, with the same result and no error to say so.

  **There is no recovering this after the fact.** Command invocation leaves no
  compiled reference of any kind, so nothing can be derived later — establishing
  usage would mean parsing source, which is not a thing anyone is going to do.
  The parameter at build time is the only record that will ever exist.

  And the failure is in the dangerous direction: a command with no callers in the
  cross reference looks *unused*, which is indistinguishable from one that is
  used everywhere by programs the tool could not see. This convention is the only
  thing standing between that and a deletion.
