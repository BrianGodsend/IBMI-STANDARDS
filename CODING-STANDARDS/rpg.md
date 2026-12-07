# IBM i Coding Standards: RPGLE / SQLRPGLE

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 2. RPGLE / SQLRPGLE

### 2.1 Form

- **All new RPG is fully free-form:** `**FREE` on line 1, column 1.
- Use `.SQLRPGLE` when the member contains embedded SQL, `.RPGLE` otherwise.
- Never write new fixed-form or hybrid code. Convert opportunistically when a
  fixed member needs nontrivial changes (CVTRPGFREE/CVTRPG1511 tools exist for
  this).
- When maintaining fixed-form **D specs**: subfields indent the **name only**,
  by one space — nothing else shifts. Keywords always start in the first
  column of the keyword area (column 44); don't stagger them per line:

  ```rpgle
       D PgmSts         SDs                  Qualified
       D  PgmNam           *Proc
       D  CurJob                       10a   Overlay( PgmSts: 244 )
       D  UsrPrf                       10a   Overlay( PgmSts: 254 )
  ```

### 2.2 Header and control options

```rpgle
**FREE
///
//  Retrieves the attributes for the requested location.  If the
//       location has not been setup in the Task Manager, default
//       values will be returned.
//
//  MODIFICATIONS:
//  BS  08/03/25  Created.
//  @@
///
//  *>  <BLDOBJ CRTDFT/>
//  *>  <BLDOBJ EOF/>

ctl-opt copyright('(c) Copyright Godsend Consulting, 2020-2026');
ctl-opt text('Retrieve Location Attributes');
ctl-opt option(*NODEBUGIO: *NOUNREF);
ctl-opt debug(*CONSTANTS);
ctl-opt decedit('0.');
ctl-opt expropts(*ALWBLANKNUM: *USEDECEDIT);
ctl-opt extbinint(*YES);
/IF NOT DEFINED(*CRTRPGMOD)
ctl-opt dftactgrp(*NO);
ctl-opt actgrp(*CALLER);
/ENDIF
```

- One keyword per `ctl-opt` statement: `copyright` first, then `text`. Where a
  member carries no copyright (client code), `text` is first.
- **The member text goes on `ctl-opt text('…')`**, not on a `BLDOBJ TEXT`
  directive (1.3), 50 characters at most.

  A member with no control options of its own still needs the directive. That
  covers any member that is only ever included: prototypes, procedure
  implementations, fragments of code. Its text goes on `*> <BLDOBJ TEXT="…"/>`,
  usually followed closely by `*> <BLDOBJ NOBUILD/>` (2.3).
- The standard option set is exactly the block above. Add `bnddir(...)`,
  `alwnull(*USRCTL)`, etc. only when needed.
- Guard binding-only keywords with `/IF NOT DEFINED(*CRTRPGMOD)` so the member
  compiles as either a bound program or a module.
- Activation group: `*CALLER` for called/service-style programs; `*NEW` for
  top-level interactive programs (work-with panels, menus).

**`ctl-opt` takes `BNDDIR`. It has never taken `BNDSRVPGM`.** CL's `DCLPRCOPT`
takes both, so a CL program names a service program it binds and keeps its
build directive at `CRTDFT` (§1.3). **An RPG member cannot** — there is no
source form, so an RPG program or service program that must name what it binds
needs either a binding directory or a spelled-out create command.

Reach for the binding directory. A spelled-out create is a second place the
build lives, and it is the place nobody looks.

**Most of the time nothing needs naming at all.** The `Q*` system service
programs resolve on their own — the per-program binding directories that used to
be built for them are legacy practice, and finding one in an old build script is
not evidence that it is still required.

### 2.3 Copybooks (`…H` members)

- Include with `/copy qrpglesrc,membername` (lowercase, no library).
- **Every copybook starts with an include guard, and the guard comes FIRST** —
  immediately after `**FREE`, ahead of the purpose comment, the `MODIFICATIONS`
  log and the `BLDOBJ` directives:

  ```rpgle
  **FREE
  /IF DEFINED(TMXXXWRKH)
  /EOF
  /ENDIF
  /DEFINE TMXXXWRKH

  ///
  //  Purpose of the member ...
  //
  //  MODIFICATIONS:
  //  BS  08/20/26  Created.
  //  @@
  //  *> <BLDOBJ TEXT="..."/>
  //  *> <BLDOBJ NOBUILD/>
  ///
  ```

  **The order matters because of what reads the member.** `BLDOBJ` does not
  inline copy members today, but the SQL precompiler does: it builds an exploded
  copy of the source before compiling, with every `/copy` expanded in place. On a
  second inclusion the guard's `/EOF` stops that expansion — but only from the
  `/EOF` onward. **Anything above it has already been read**, on every inclusion.

  Comments above the guard are harmless, which is why an existing member carrying
  its purpose block on top is not a defect worth a sweep. A **compiler directive**
  above it is not harmless: a `/DEFINE`, `/SET` or `/COPY` placed there is acted
  on again on the second inclusion, which is the thing the guard exists to
  prevent. Nothing marks that boundary, so the safe rule is the simple one — put
  the guard first, and there is no "is this line safe above the guard" question
  left to get wrong later.

  **The header comment is an ILEDoc `///` block, as it is in any other member.**
  Nothing today parses ILEDoc into a documentation repository — the one thing
  that reads it is the VS Code *Code for IBM i* plugin, which turns it into hover
  and content-assist help **on a symbol**, and a member-level block has no symbol
  to attach to. So it earns nothing right now.

  Write it anyway. It is an opening and a closing line; it keeps copybooks
  looking like the rest of the source instead of a category with its own comment
  style; and if a documentation repository is ever built from these, the members
  are already annotated rather than needing a retrofit. Cheap now, and the only
  version of this that is expensive is the one done later.

  The `BLDOBJ` directives go inside that block, after the `@@`, exactly as
  they do in a program — see section 1.3. A copybook's header is not a
  different kind of header. `TEXT` keeps the member text and `NOBUILD` keeps
  a whole-file compile from trying to create an object from it.

  Copybooks whose header is plain `//` are not defects — convert one when you are
  in it for another reason.

- A copybook contains, in order: nested `/copy` of its dependencies, named
  constants, data-structure templates, then prototypes. Terminate each group with
  a separator rule.
- Everything a copybook publishes carries the copybook's **full** name as its
  namespace — `@GUSQCPY_*`, `gusqcpy_*_t`, `gusqcpy_*` — including the `…P`
  member's procedure bodies. See section 1.5 for the rule and its two
  exceptions.
- Shared IBM API prototypes live in the `QAPIH` (QUS*/QMH* APIs), `QILEH` (ILE
  CEE/QSN), and `QUIMH` (UIM) copybooks — extend those rather than redeclaring
  APIs inline.
- Document every prototype with a `///` doc block in **ILEDoc format**:
  one-line summary, `@param` per parameter, `@return` when a value is
  returned.

  **Two of these rules are Code for i's, not ILEDoc's** — and the spec is the
  more permissive of the two, so reading it alone leads you wrong:

  |            | ILEDoc                  | Code for i         |
  | ---------- | ----------------------- | ------------------ |
  | tag case   | any                     | **lowercase only** |
  | return tag | `@return` or `@returns` | **`@return` only** |

  Write lowercase, and write `@return` without the s. Code for i is the only
  tool that reads any of this, so its restrictions are the effective standard
  whatever the spec allows.

  **`@param` names the variable — `@param var Description`.** That is the
  ILEDocs syntax, and it stays.

  **Code for i renders the name twice.** Its hover supplies the declared name
  and then prints the whole tag body after it, so a tag written to the syntax
  comes out as:

  ```text
  @param pxForce pxForce Retrieve again even though it has been retrieved
  ```

  **That is a defect in the extension, not a reason to drop the name** — and
  dropping it is the poor practice the doubling invites. The extension binds
  tags to parameters **by position** and compares nothing, so a block that
  falls out of step with the parameter list silently re-attaches every later
  description to the wrong parameter. The name in the tag is the only thing
  that makes that findable. A feature request is open with the extension to
  strip a leading token when it matches the parameter, and to leave it alone
  when it does not — which would keep the clean hover *and* the mismatch
  visible.

### 2.4 Declarations

- **Constants:** SCREAMING_SNAKE_CASE prefixed with `@` (C-style), grouped by
  topic: `dcl-c @QUIM_FNCKEY_ENTER 1;`, `dcl-c @GUSQCPY_SQLCODE_NODATA 100;`

  A constant holds a value, not a calculation, because a constant cannot be
  computed. A value that results from other figures belongs in a field set in
  `*inzsr` — a **soft constant**, named like a constant but with `#` in place
  of `@`: `#CELLS_PER_ELEMENT = @PLAN_YEARS * @PERIODS_PER_YEAR;`. The same
  goes for any other value fixed for the run, such as a table of codes filled
  in `*inzsr`. Declare soft constants as a group straight after the true
  constants. The exception is a result needed to define something else — a
  `dim()` can only take a constant — and then the constant is written out with
  a comment showing what it is made of. Before adding one, check for a
  built-in that gives the value directly: `%elem(@sdO)` instead of a constant
  for the number of columns in a row.
- **Templates:** all-lowercase name with a `_t` suffix — "My Template
  Variable" becomes `mytemplatevariable_t` — declared `template qualified inz`,
  and namespaced with the publishing member's full name (section 1.5):

  ```rpgle
  dcl-ds tmxxxwrk_usrlste_t   template qualified inz;
    opt            Int(5);
    usrPrf         Char(10);
  end-ds;
  ```

  Instances drop the namespace, since they are local:
  `dcl-ds usrLstE likeds(tmxxxwrk_usrlste_t) inz(*LIKEDS);`
- **External-file templates:** one per table, used for `like()` typing and fetch
  buffers. These are namespaced by the table, not by the copybook, so two
  copybooks may declare the same one behind an `/IF NOT DEFINED` guard:

  ```rpgle
  dcl-ds tmusr_t  extname('TMUSR') qualified template inz;
  end-ds;
  ```

- **Declare files externally. When in doubt, declare it externally.** A
  program-described file is the exception, kept for a file that *must* be
  described in the program — some printer files are the usual case — and never
  coded over a file that has an external description.

  No program reads or writes The Eye's datamart data files directly; it goes
  through The Eye's own programs (Element Resolution, Plan Update). Its other
  files, such as the datamart definitions in `IPSDDES`, are declared
  externally like any other.

  Positions inside a field are reached through the external field, not
  through hard-coded record positions. The usual case is an array overlaid on
  a flag string to divide it into its elements:

  ```rpgle
  dcl-ds dsStrTb extname('IPSTRTB') prefix(strtb) inz;
    strtbSelected  Char(1)    dim(@coStxMax) overlay(strtbsArr);
  end-ds;
  ```

  Legacy Island Pacific code is full of program-described files. Through the
  1990s that was IP's standard, for performance; it changed around 2000. Those
  members are not a model.

- **An externally described file always takes `prefix()` with its record
  format name.** A logical takes its physical's format name. The format name
  is the reliable source. Most formats are the object name without its
  two-character application id, but not all of them, and the object name can
  change while the format stays the same. Look the format up rather than
  working it out from the file name.

  | File                  | Format    | Prefix    |
  | --------------------- | --------- | --------- |
  | `IPSTORE`, `IPSTOREA` | `STORE`   | `store`   |
  | `RBOTBPL`             | `OTBPL`   | `otbpl`   |
  | `RBW444L` (work file) | `W444L`   | `w444l`   |
  | `RBCONSTANT`          | `RBCONST` | `rbconst` |

  ```rpgle
  dcl-f ipstrtb keyed usage(*INPUT) prefix(strtb);
  ```

  **A data structure built from the file's description takes the same
  prefix**, so its subfields are the file's fields and an input operation
  fills it directly. **Its name must not be a record format name** — IPSTRTB's
  format is `STRTB`, so a structure called `strTb` will not compile once the
  file is declared. Name it `ds` plus the prefix:

  ```rpgle
  dcl-ds dsStrTb extname('IPSTRTB') prefix(strtb) inz;
    strtbSelected  Char(1)    dim(@coStxMax) overlay(strtbsArr);
  end-ds;
  ```

  Where an IBM or vendor copybook insists on its own name for the structure,
  use that name in place of the `ds` name — one structure, not two. If that
  name is also the file's format name, rename the format on the file
  declaration, prefixing it with `r` (or `rec`). Island Pacific's `@sdviw`
  requires IPSDDES (format `SDDES`) in a structure named `sdDes`:

  ```rpgle
  dcl-f ipsddes keyed usage(*INPUT) prefix(sddes) rename(sddes: rsddes);

  dcl-ds sdDes extname('IPSDDES') prefix(sddes) inz;
  end-ds;
  ```

  **A logical file's format is renamed with the logical's suffix**, since it
  usually shares its physical's format name. The prefix stays the physical's,
  so both files fill the same fields — unless the program genuinely needs
  separate fields for each, which is the exception:

  ```rpgle
  dcl-f ipithdr  keyed usage(*INPUT) prefix(ithdr);
  dcl-f ipithdra keyed usage(*INPUT) prefix(ithdr) rename(ithdr: ithdra);
  ```

  **Key structures are `likerec(format: *KEY)`, named with the prefix plus
  `Key`**, and the logical's suffix where there is one:

  ```rpgle
  dcl-ds ithdrKey  likerec(ithdr: *KEY);
  dcl-ds ithdrAKey likerec(ithdra: *KEY);

  ithdrAKey.ithdriSku = sku;
  chain %kds(ithdrAKey) ipithdra;
  ```

- **Use `extfile()` and `extmbr()` with extreme caution.** They read as if
  they name the file the program opens, but they do not have the last word.
  The open honours any override in effect for that file, so an override
  silently replaces what the keyword names. Point a file at another library or
  member with an override, where the override is visible and scoped:
  - Under an Island Pacific process phase, the process CL does the override
    (3.6), and the program declares the file plainly.
  - A program called interactively, outside a procedure, usually does the
    override itself before opening the file.

- **Do not use `inz(*EXTDFT)`.** Over a table built to section 4.3 this is not a
  judgement call — such a table always holds at least one timestamp column that
  cannot carry a default, and any date, time, or timestamp field lacking one
  initializes to **the current date or time** instead of to `*LOVAL`,
  permanently, since `reset` restores that same value. Over a foreign file the
  keyword is legal only where every temporal field — hidden columns included —
  carries a literal default. Plain `inz`, as above, is the standard form.

  The reasoning below matters, because the failure is silent: the members
  carrying it compile clean and read correctly.

  The mechanism is documented on every side and no half of it is a bug. The
  *ILE RPG Reference* on `INZ(*EXTDFT)`: "If no DFT or constant value is
  specified, the DDS default value for the field type is used." And the
  field-type default for these three types is not a low value:

  |                                      | Where it is stated                                  | Value when no usable default is coded                                                                                                                                            |
  | ------------------------------------ | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | DDS `L`, `T`, `Z`                    | *DDS for Physical and Logical Files*, `DFT` keyword | "If the DFT keyword is not specified, the default value is the current date" — and the same sentence for time and timestamp                                                      |
  | SQL `DATE`, `TIME`, `TIMESTAMP`      | *SQL Reference*, `CREATE TABLE` default-value table | January 1, 0001 for rows that already exist; **the current date for added rows**                                                                                                 |
  | Any of the above, defaulting to null | *ILE RPG Reference*, notes under `INZ(*EXTDFT)`     | "If `*NULL` is specified for a null-capable field in the DDS, the compiler will use the DDS default value for that field as the initial value" — which is the current date again |

  **Two of those rows are traps, not merely facts.**

  The SQL row reads as though the low value were in play. It is not: the
  "existing rows" value applies only to rows already on disk when an
  `ALTER TABLE` adds the column. The column *default* — the value
  `INZ(*EXTDFT)` retrieves — is the added-rows one.

  The null row is the one that survives a careful reading of section 4.3.
  **A default of `NULL` lands in exactly the same place as no default at all**,
  because there is no null for RPG to initialize the subfield with, so it falls
  back to the field-type default. That closes both of the ways a column reaches
  this state without anyone writing "current date" anywhere: an explicit
  `DEFAULT NULL`, and the omission of both `NOT NULL` and `DEFAULT`, which the
  *SQL Reference* calls "an implicit specification of DEFAULT NULL". Nullable is
  not a hiding place. A nullable column still needs a literal default before
  `*EXTDFT` may be used over it.

  **Hidden columns are in the external description, and they count.** An
  `IMPLICITLY HIDDEN` column is hidden from SQL — `SELECT *` skips it, per the
  *SQL Reference* — and from nothing else. It is a real column in the record
  format, RPG puts it in the data structure, and `INZ(*EXTDFT)` initializes it
  from its default like every other subfield. A temporal column that no query
  ever names is therefore exactly as dangerous as one on the panel, and harder
  to find: the DDL reads as though the table has no dates in it at all.

  **This is a behaviour change, and the code that predates it still looks
  right.** DDS and DDL did not always agree here, and a member written when a
  DDS date field initialized to `0001-01-01` compiles clean, reads correctly,
  and now does something else. Nothing in the source marks the difference.

  **`reset` restores the wrong value, not the right one.** The reference defines
  the reset value as the value held at the end of the \*INIT phase — which is
  the `*EXTDFT` value. A structure cleared between iterations comes back holding
  the same current date it started with. There is no point in the program's life
  at which the subfield is `*LOVAL`.

  **The defect travels through `likeds`.** `INZ(*LIKEDS)` initializes subfields
  "in the same way as the parent data structure", so an instance declared
  `likeds(sometable_t) inz(*LIKEDS)` inherits the initialization from a template
  it does not name, in a member that never writes `*EXTDFT`. Auditing the
  `inz(*LIKEDS)` sites is wasted effort — each is correct exactly when its
  parent is. Audit the `INZ(*EXTDFT)` declarations and the files behind them.

  What breaks is any date used as a *not-set* sentinel: `if dueDate = *LOVAL`, a
  `WHERE` predicate built only when a date was supplied, a `%diff()` against an
  unset field. The structure that should read "no date" reads "today" — and
  reads a different "today" tomorrow, which is why this surfaces as an
  intermittent defect rather than as a failing compile.

  **Which is why this shop does not use `inz(*EXTDFT)` over its own tables at
  all.** Section 4.3 mandates an `audit_timestamp` column defined
  `GENERATED ALWAYS FOR EACH ROW ON UPDATE AS ROW CHANGE TIMESTAMP`, and the
  *SQL Reference* is explicit about that column: "A row change timestamp column
  cannot have a DEFAULT clause and must be NOT NULL." It cannot be given one.
  Every table built to this standard therefore carries a hidden timestamp column
  that is permanently ineligible, and no amount of tidying the DDL will make
  `INZ(*EXTDFT)` safe over it. The condition is unsatisfiable by construction —
  which is the useful form of this rule, because it leaves nothing to check.

  **Use plain `inz`.** RPG's own default initialization for these types is
  `0001-01-01`, `00.00.00`, and `0001-01-01-00.00.00.000000` — identical to
  `*LOVAL`, which is what the code was written against. It costs nothing, it is
  what the rest of this section already mandates for templates, and it does not
  depend on a file the member cannot show the reader.

  That leaves `inz(*EXTDFT)` a keyword for foreign files only — ones this shop
  neither owns nor built this way. Even there it has to be earned column by
  column, hidden columns included, and the source still shows the reader nothing.
  Prefer plain `inz` there too. If you keep it, put the justification in a
  comment on the declaration naming the file and the columns that were checked;
  otherwise the next reader has to redo the audit to find out whether it was ever
  done.

- Type fields with `like(...)`/`likeds(...)` against templates or other fields —
  avoid re-hardcoding lengths.
- **Casing:** camelCase for variables, procedures, and DS subfields; type
  keywords capitalized (`Char`, `Varchar`, `Int`, `Uns`, `Packed`, `Ind`,
  `Timestamp`); all other keywords lowercase — opcodes, declarations, and
  control words (`dcl-s`, `dcl-ds`, `ds`, `begsr`, `exsr`, `endif`) and BIFs
  (`%scan`, `%char`, `%trim`); figurative constants and compiler values
  uppercase (`*ON`, `*OFF`, `*BLANK`, `*NULL`, `*VARSIZE`, `*ESCAPE`,
  `*LIKEDS`).

  **External field names are cased by their parts.** Most Island Pacific
  fields start with a one-character file prefix: keep it lowercase and
  TitleCase the rest — `SKEY` is `sKey`, `CDIV` is `cDiv` — and a `prefix()`
  goes in front unchanged: `strtbsKey`. Some IP files use a longer prefix,
  often close to the format name but not always; case it the same way when you
  can tell where it ends, and as one camelCase word when you cannot.
- Align the type column within a declaration group; separate groups with blank
  lines or minor rules.
- Entry parameters take a `px` prefix (`pxTskName`); indicators declare `Ind`;
  cursors are named `csrXxx`.

### 2.5 Program structure

- **Entry:** the program's `dcl-pi PGMNAME` sits immediately after `/copy` of
  the program's own `…H` copybook (the copybook carries the matching
  `dcl-pr … extpgm('PGMNAME')`), and both sit directly under an ILEDoc block
  holding the short description and a `// *ENTRY` marker:

  ```rpgle
  ///
  // Handles the Work with Locations UIM exit
  // *ENTRY
  ///
  /copy qrpglesrc,tmxxxwrkh
  dcl-pi TMLOCEXT;
  ```

  **`*ENTRY` is how a developer finds the top of the data definitions.** One
  search lands there, however long the header and the control options grow.
  Never leave it out.
- **Mainline** is linear cycle-main code introduced by an ILEDoc block, the
  same as a subroutine or subprocedure, and closed by a full-width rule. It
  delegates to subprocedures and ends with `exsr exitPgm` / `return`.

  **Always code the `return;`**, even though the end of the mainline implies
  it. It goes at the end of `exitPgm`, after `*inLR = *ON;`. A program too
  simple to need an `exitPgm`, where the mainline is just a few statements,
  ends its mainline with `*inLR = *ON;` and `return;` instead.

  ```rpgle
  ///
  // main()
  ///
  ```

  The block holds that one line and nothing else — no description, no
  `@param` lines, no `*ENTRY` (that belongs to the entry interface's block).
  `main()` is fixed text: the placeholder a developer searches for to land on
  the mainline. Anything to say about the program as a whole goes in the
  member's header block or in the entry interface's block, by `*ENTRY`.
- Use **subroutines** (`begsr`) only for mainline flow plumbing: `exitPgm`
  (set `*inLR`, close handles), `initPgm` (initialization the mainline calls
  explicitly) and `*inzsr` (one-time init, cursor DECLAREs — see 2.7).
  All real logic goes in **subprocedures** (`dcl-proc`).
- **The special subroutines come last in the mainline**, after every other
  subroutine, always in this order:

  1. any other special subroutine — `*PSSR`, a file I/O handler and the like
  2. `exitPgm`
  3. `initPgm` (`srInit` in older members)
  4. `*INZSR`, always the very last

  The order comes from an old practice: keeping the frequently called
  subroutines close to the mainline, and the run-once ones out of the way,
  avoided paging and long address jumps. That optimization is unlikely to
  matter on current hardware and compilers. The convention stays because a
  fixed position means a reader always knows where to find these routines,
  without searching.
- Name subroutines — and subprocedures — `<verb><Object>` in camelCase:
  `getItemHeader`, `loadList`, `sndStsMsg`, `exitPgm`. A subprocedure that is
  published to other members through a copybook takes the namespace of
  section 1.5 in front of that name — `tmxxxwrk_sndStsMsg`.
- **Every subroutine and subprocedure carries a `///` doc block** (ILEDoc,
  see 2.3) immediately before its `begsr` or `dcl-proc`, and a full-width rule
  immediately after its `endsr` or `end-proc` (1.4). The block opens with a
  one-line short description that:
  - starts with a third-person verb saying what the routine does: *Writes*,
    *Cleans*, *Polishes*, *Retrieves*. Not *Write*, and not *This routine
    writes*;
  - is in sentence case;
  - has no closing period.

  `@param` and `@return` lines follow as needed.

  ```rpgle
  ///
  // Does something
  ///
  begsr something;
  endsr;
  // ****************************************************************
  ```

  Fixed form follows the same rules, in a `/** … */` block:

  ```rpgle
       /**
        * Sends an escape message
        */
       p die             b
       p                 e
        * ***************************************************************
  ```

- **A hand-coded interface carries only its short description.** A program's
  `dcl-pi`, or a local `dcl-pr` for another program, gets no `@param` lines:
  parameters are documented once, in the include header that publishes the
  prototype (2.3). Where no header exists, do not create one just to hold the
  documentation.
- Subprocedure skeleton:

  ```rpgle
  ///
  // Loads a panel work with ... list
  //
  // @param hdl        Panel handle
  // @param refreshDta Refresh the list data before loading
  // @return *ON when the list is not positioned at the first entry
  ///
  dcl-proc loadList;
    dcl-pi *N Ind;
      hdl            Char(8)    const;
      refreshDta     Ind        const options(*NOPASS);
    end-pi;
    // ----------------------------------------------------------------

    dcl-s rcdNam       Char(10);
    // ----------------------------------------------------------------

    ...body...
    return endOpt <> @QUIM_LSTPOS_FIRST;
  end-proc;
  // ****************************************************************
  ```

  `dcl-pi *N`, locals after a minor rule, single exit where practical.
- Parameters are `const` unless returned; use `options(*NOPASS)` /
  `options(*OMIT: *NOPASS)` for optional parameters. Test them with:

  ```rpgle
  if %parms() >= %parmnum(topEnt) and %addr(topEnt) <> *NULL;
  ```

- Prefer modern expression forms: `%char(%date(): *ISO0)`, `snd-msg`, and the
  `IN` operator — which has one rule attached to it.
- **ALWAYS parenthesize an `in %list(...)` test.** Write it

  ```rpgle
  if (needle in %list('stack1': 'stack2'));
  if not (needle in %list('stack1': 'stack2'));
  ```

  A bare `if needle in %list(…)` on its own **evaluates correctly** — IBM gets
  that case right and there is nothing to fix in existing code that reads this
  way. The rule is not about the statement as written; it is about the statement
  as it will be edited.

  **`not` binds tighter than `in`.** Put a `not` in front of an unparenthesized
  test and it negates the **needle**, then searches the list for *that* — it does
  not negate the result of the search. The comparison still runs, still returns
  something, and the program carries on with the wrong answer. No compile error,
  nothing to see in the source. The same exposure applies once the condition
  grows an `and` or an `or`.

  So the parentheses are insurance against the edit, not a fix for the
  expression. `if needle in %list(…)` is correct today and becomes silently
  wrong the moment somebody adds a `not` in front or joins another condition to
  it — and that somebody will not stop to re-check operator precedence first.
  Parenthesizing always costs nothing and removes the trap.

  **The fragility is also how the unprotected form keeps creeping in.** Nothing
  pushes back on it: it compiles, it runs, and it is right. Every other bad
  habit eventually meets a compile error or a failing test, so it gets trained
  out; this one never does, and spreads unopposed. That is why the rule is
  absolute rather than a preference — the parentheses have to come from the
  standard, because they will never come from the feedback.

  **Balance the siblings.** Once one operand of an `and`/`or` is parenthesized,
  parenthesize the others so the alternatives read as parallel:

  ```rpgle
  when (srcType in %list(@SRCTYPE_RPGLE: @SRCTYPE_SQLRPGLE))
      or (%scan('RPG': srcType) > 0);

  if (objType = @OBJTYPE_FILE)
      and (%subst(objName: 1: 3) in %list('PRT': 'WRK': 'WSN'));
  ```

  The parentheses arrive for the `in %list()`, but leaving the other side bare
  makes the two sides look like different kinds of thing when they are the same
  kind of thing. This applies to **expressions** — a comparison, a BIF result
  being tested. A bare indicator or boolean variable is already atomic and gains
  nothing: write `when isNative and (inBldDir in %list(…))`, not
  `when (isNative) and (…)`.

  **Do not read this as C-style `if (condition)`.** The parentheses go around
  each operand, never around the whole condition — that is a different language's
  convention and RPG has no use for it.

  There is also **no `NOT IN` operator**: `needle not in %list(…)` does not
  compile. The negation goes in front of the parenthesized test.
- Indent 2 spaces per level. **A continuation line is double-indented** (two
  levels, 4 spaces), so it never lines up with the statements of a nested
  block.
- **Break before the connecting operator, so the continuation line starts with
  it**: `and`, `or`, `+`, the `:` between parameters. A line that opens with an
  operator cannot be read as a statement of its own. Wherever it is seen, alone
  in a search result or at the top of the screen, it says to look up a line for
  the start. Break after the operator instead, and the continuation can look
  complete:

  ```rpgle
  // Wrong: the second line reads like a stand-alone call
  if (a = b) and
      isValid();

  // Right
  if (a = b)
      and isValid();

  quim_displayPanel(hdl: fncKey: pnlIDName: @QUIM_REDISPLAY_YES
      : errc0100: @QUIM_USRTSK_OLD
      : msgRefKey);

  msg = 'RBCONSTANT key "' + %trimr(key)
      + '" is missing.';
  ```

  The one exception is a continued literal, where the `+` or `-` must end
  the line. SQL's leading commas (2.7) and CL's wrapping on a keyword boundary
  (3.2) apply the same idea.

  **Exception: RPGLE source in the `IPTSMOD*` libraries indents 3 spaces per
  level**, following Island Pacific's own convention there. Continuation lines
  are still double-indented (6 spaces). The statement inside an `exec sql`
  still follows the SQL style of 2.7.

### 2.6 Error handling and messages

- Call APIs through the `qapi_*`/`quim_*`/`qile_*` wrappers with an
  `errc0100` structure (`likeds(qapi_errc0100_t)`); `reset errc0100;` and set
  `bytPrv` before each call, then test `bytAvl`.
- Use `callp(e)` + `%error()` for tolerated command failures; escalate with
  `snd-msg *ESCAPE %msg(...) %target('*PGMBDY': 1);`.
- **"Qualified" and "fully qualified" are two DIFFERENT layouts, and the
  component order is reversed between them.** The terms differ by one word and
  are used in different contexts, which is the whole difficulty:

  | Term                | Bytes    | Layout                                                | Where it appears                                                         |
  | ------------------- | -------- | ----------------------------------------------------- | ------------------------------------------------------------------------ |
  | **fully qualified** | up to 21 | `LIB/NAME` — library first, slash, name               | what a user *types*; what `%msg` accepts                                 |
  | **qualified**       | 20       | `NAME` in 1–10, `LIB` in 11–20 — name first, no slash | what a `QUAL` parameter *delivers to the CPP*; what the `QMH*` APIs take |

  So typing `MSGF(MSGLIB/MSGF)` hands the CPP `'MSGF      MSGLIB    '`. The
  library leads on the way in and the name leads on the way out. This is the same
  inversion that makes the `PGMXRF` convention work (§5): the two `QUAL`
  constants are written *CPP then command*, so the compiled reference arrives
  with the CPP in the object field and the command name in the library field.

  **This is not a battle worth fighting on the word alone.** "Qualified" is too
  overloaded across IBM's own documentation, the API reference and the command
  reference for the adjective to carry the meaning by itself, and no house
  convention will change that. So do not depend on it: when the layout matters,
  **name it** — say "20-byte", or write `LIB/NAME`, or say "as the CPP receives
  it". Context is what disambiguates, so supply the context.

- **`%msg` takes the message file as a name — plain or FULLY qualified, never the
  20-byte form.** It accepts `MSGF`, `MSGLIB/MSGF` and `*LIBL/MSGF`, so a
  variable holding one needs room for 21 characters. Name the file from a
  constant rather than a literal, and pick the right constant — `QAPIH` publishes
  two that look interchangeable and are not:

  | Constant               | Value                    | For                                                 |
  | ---------------------- | ------------------------ | --------------------------------------------------- |
  | `@QAPI_QCPF_MSGF_NAME` | `'QCPFMSG   '`           | `%msg` — a 10-byte name, trailing blanks ignored    |
  | `@QAPI_QCPF_MSGF`      | `'QCPFMSG   *LIBL     '` | `QMHSNDPM` and friends — the 20-byte qualified form |

  Passing `@QAPI_QCPF_MSGF` to `%msg` is wrong even though it compiles and looks
  deliberate: `%msg` would read the whole 20 bytes as one name.
- Status messages go through a small `sndStsMsg` procedure (CPDA0FF / *STATUS);
  clear with a blank message when done.

### 2.7 Embedded SQL

- `exec sql` on its own line; the statement indented under it.
- SQL keywords UPPERCASE; table/column names lowercase; host variables
  `:camelCase` (qualified DS subfields allowed: `:recUsr.usrPrf`).
- Continuation style: **leading commas**, 2-space progressive indent:

  ```rpgle
  exec sql
    SELECT a.usrPrf
        , a.grpPrf, a.usrName, a.emlAdr
      INTO :recUsr
      FROM tmusr a
      WHERE a.usrPrf = :usrPrf;
  ```

- Alias every table (`a`, `b`; `z` for innermost subselects) and qualify every
  column.
- Singleton reads end with `FETCH FIRST 1 ROWS ONLY`.
- Bulk reads use a `DECLARE`d cursor + multi-row fetch into a `dim(...)` DS
  array, then `CLOSE`; row count from `sqlEr3`:

  ```rpgle
  exec sql
    FETCH csrUsrs FOR :@WRKUSRTM_USRS_MAX ROWS INTO :recUsrs;
  ```

- **`DECLARE CURSOR` goes in `*inzsr`** — always, even when the declarations
  are the only thing in it. Declaring a cursor in a subprocedure is a warning,
  not a prohibition: activation-group and scoping surprises make it the wrong
  default, but some cases need it, service programs above all (below).

  **A `NOMAIN` service program has no mainline, and therefore no `*inzsr`
  either**, so its cursors have to be declared in a procedure. That is the case
  the warning above allows for:

  | Used by            | Declare it in     |
  | ------------------ | ----------------- |
  | one procedure      | that procedure    |
  | several procedures | a common `init()` |

  This is not an exception to the rule above; it is where the rule lands when
  there is no mainline to point at.
- Test `sqlcode` against named constants — `@GUSQCPY_SQLCODE_SUCCESS`,
  `@GUSQCPY_SQLCODE_NODATA` from `GUSQCPYH` —
  right after each statement; reset stale state (e.g. counts) before reuse.
