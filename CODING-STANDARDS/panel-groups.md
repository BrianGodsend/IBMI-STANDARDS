# IBM i Coding Standards: Panel groups (QPNLSRC)

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 6. Panel groups (QPNLSRC)

- Header: `.*` purpose comment, `MODIFICATIONS:` log, `.*>` BLDOBJ directives.
- Open with `:PNLGRP ENBGUI=YES.` and `:COPYR.(c) Copyright Godsend
  Consulting, <years>`.
- **Reuse shared help:** `:IMPORT NAME='*' PNLGRP='TMHLP'.` and `:IMHELP` the
  shared modules (`TMHLP/<PARM>/REQ`) instead of retyping parameter help.
- **`:HELP` titles stay on one line:** the descriptive text that follows
  `:HELP NAME='…'.` cannot wrap to the next line, and must not be abbreviated to
  fit — let the line run long (up to the 134 hard limit) rather than shorten the
  wording.
- Command-help members define this fixed set of help IDs, in order:
  1. `'<CMD>/ALL'` — aggregate of all sections (for full-command help).
     **It carries no title text and no prose of its own** — just `:IMHELP`
     for each section, in the order below:

     ```text
     :HELP NAME='DSPENVXF/ALL'.
     :IMHELP NAME='DSPENVXF'.
     :IMHELP NAME='DSPENVXF/ENV'.
     :IMHELP NAME='DSPENVXF/OUTPUT'.
     :IMHELP NAME='DSPENVXF/COMMAND/EXAMPLES'.
     :IMHELP NAME='DSPENVXF/ERROR/MESSAGES'.
     :EHELP.
     ```

     `:IMHELP` is the only way to pull one help module into another — there
     is no include tag. Put a title after the `.` on the `ALL` tag and
     `CRTPNLGRP` answers:

     ```text
     CPD5A8F  More than one line of text specified for HELP tag.
     ```

     which names the symptom rather than the cause: the title is one line of
     text and whatever follows becomes a second, so any stray line under the
     tag surfaces as this message.
  2. `'<CMD>'` — extended description
  3. `'<CMD>/<PARM>'` — one per parameter, titled
     `<Prompt> (<KWD>) - Help`
  4. `'<CMD>/COMMAND/EXAMPLES'` — numbered examples in `:XMP.` blocks with a
     prose explanation per example
  5. `'<CMD>/ERROR/MESSAGES'` — message text pulled live via
     `&msg(MSGID,MSGF,*LIBL,nosub).`, one `:DL COMPACT.` list per message
     *type*, each introduced by a highlighted paragraph rather than a list term:

     ```text
     :P.:HP3.*ESCAPE &msg(CPX0006,QCPFMSG).:EHP3.
     :DL COMPACT.
     :DT.ENV0001
     :DD.&msg(ENV0001,XFMSG,*LIBL,nosub).
     :EDL.
     ```

- **A period in column one is a control word — use `&period.` instead.** UIM
  reads column one for markup before it reads the line as text, so a line
  beginning with `.` is a control word (`.im`, and `.*` for a comment). The
  compiler rejects the rest of the word as one it does not know:

  ```text
  .savf    .bin    .    .svf    .dta    .data
  CPD5A02  Control word SAVF not defined.
  ```

  Which names a control word nobody wrote, on a line that is plainly text —
  and inside an `:XMP.` block, where literal text is exactly what was asked
  for. The block does not suspend control word processing; nothing does.

  The manual supplies a symbol for precisely this: `&period.` *"Creates a
  period (.) in the text. This symbol is used when a period is needed in column
  one of the text without triggering control word processing."* Only the
  leading period needs it, and it resolves to one character, so the column
  alignment of a sample survives:

  ```text
  &period.savf    .bin    .    .svf    .dta    .data
  ```

  Prefer this to indenting the line, which fixes the compile by changing the
  text.

  **Where the text is a list, tag it as one and the question does not arise.**
  A run of values in an `:XMP.` block is the usual way a column-one period
  gets written in the first place, and the block was rarely the right tag for
  it: a `:UL.`/`:LI.` puts the text after the tag, so no item starts in
  column one. Reach for `&period.` when the text genuinely is a sample.

  **Prefer `:UL.` to `:OL.`.** The numbers an ordered list draws are a claim
  that the position of an item means something — a step, a rank, a count the
  prose refers back to. A list that is merely *in* an order does not need
  them, and getting that wrong is not neutral: it invites the reader to look
  for a significance that is not there. Order the items and say so in the
  lead-in sentence instead.

  Picking the list is the same test as everywhere else in this section.
  `:PARML.` is for the values a **parameter** may be set to, so a list of
  things the user never types is not one, however value-like it looks.
  `:DL.` pairs a term with a description, so it earns its place only where
  the descriptions are real — a list whose items are self-explanatory would
  need five invented `:DD.`s to carry one that is not, which is worse than
  the plainer tag.

  **`&slr.` is the same thing for a right slash**, and it is worth knowing
  before it is needed: a `/` in column one *compiles*, then breaks the member
  when the source is part of a batch input stream, because the reader takes it
  for `/*` or `//`. That failure arrives nowhere near the panel group.

- **Let the tags do the formatting.** UIM renders text according to the tag that
  contains it — lists, definition terms, parameter values and keywords all carry
  their own appearance. **Tag the text correctly and the highlighting takes care
  of itself.**

  `:HPn.` is for **headings**, plus the occasional term or special reference
  inside running prose. Reaching for it to make tagged content *look* right is a
  sign the wrong tag was used — and it is **not valid inside `:PV.`, `:PK.` or
  `:DT.`** at all, because those take a bare term and already render it.

  The two forms that are idiomatic here, and the only ones needed in practice:

  ```text
  :P.:HP2.Example 1: Simple Command Example:EHP2.
  :P.:HP3.*ESCAPE &msg(CPX0006,QCPFMSG).:EHP3.
  ```

  Getting the invalid nesting wrong compiles nowhere — `CRTPNLGRP` rejects it
  with

  ```text
  CPD5A92  PK tag not allowed in text for DT tag.
  ```

  — and it is easy to write by analogy from HTML or Markdown, where nesting
  emphasis inside anything is fine:

  | Want                                   | Write                           | Not                       |
  | -------------------------------------- | ------------------------------- | ------------------------- |
  | A variable value                       | `:PT.:PV.environment-name:EPV.` | `:PV.:HP2.…:EHP2.:EPV.`   |
  | A special value                        | `:PT.:PK.*ALL:EPK.`             | `:PT.:PV.*ALL:EPV.`       |
  | The **default** value                  | `:PT.:PK DEF.*YES:EPK.`         | —                         |
  | A list of the values a parameter takes | `:PARML.` with `:PT.`/`:PD.`    | `:DL.` with `:DT.`/`:DD.` |
  | A message-group heading                | `:P.:HP3.*ESCAPE …:EHP3.`       | `:DT.:HP4.…:EHP4.`        |

  **`:PARML` and `:DL` are two different lists, and only `:PARML` accepts value
  tags.** `:PT.` is a parameter *term* and takes `:PK.` and `:PV.`; `:DT.` is a
  definition *term* and takes neither. So anything enumerating what a parameter
  or a field may be set to is a `:PARML`, every time — including help written
  for a **panel** field rather than a command parameter, which is where the
  wrong one gets reached for, because the content is prose and the `:DL` looks
  like the plainer choice.

  `:DL`/`:DT`/`:DD` is for plain terms with no value tagging. In practice that
  is the `ERROR/MESSAGES` section, where `:DT.` carries a bare message id and
  `:DD.` its `&msg(...)` — and that one stays as it is.

  **The restriction is on the TERM, not on the whole list.** `:DT.` is the
  tag that refuses; `:DD.` is running text and takes `:HPn.` quite happily —
  `BLDOBJ.PNLGRP` has `:DD.The specified :HP2.ALWCMDRTV:EHP2. parameter value`
  and compiles in all three repos. So a `:DL` carrying emphasis in its
  descriptions is not the defect this rule is about; do not "fix" one.

  `:PV.` is a *variable* — something the user substitutes, like
  `environment-name`. `:PK.` is a *keyword* — a literal special value such as
  `*ALL`. Only `:PK.` takes the `DEF` attribute, which underlines the value to
  mark it as the parameter default; `:PV.` has no equivalent, so a default that
  is a variable cannot be marked and does not need to be.
- Work-with (inquiry) panels declare, in separate banner-labeled sections:
  classes (`cls<type><len>`, e.g. `clsname10`, `clsyesno` with `:TL.` truth
  labels), variables (lowercase, matching the RPG DS subfields), `:VARRCD`s
  (`header`, `detail`, `csrrcd`, `cmdlin`), `:LISTDEF`s (`dtllist` with
  `EMPHASIS` columns), conditions, and key lists — the names must match the
  `@…_PNLID` / `@…_VARRCD` / `@…_LSTNAM` constants in the RPG `…H` copybook.
- **`DEPTH` counts the separator lines, not just the content.** The manual:
  *"The depth of the area in lines, including separators if any are
  specified."* So a `:DATA` area with `BOTSEP=space` holding one line of
  content needs `DEPTH=2` — at `DEPTH=1` the separator consumes the whole
  area and `CRTPNLGRP` says

  ```text
  CPD5B8A  DATAI will not fit in the body of this DATA area.
  ```

  which reads as though the *item* were too wide. It is not about width at
  all. Check the separators before touching the item.

  `WRKOBJTM`'s description area is the reference: one line of text,
  `BOTSEP=space`, `DEPTH=2`. It looks like it has a spare line and it does
  not.

  **`COMPACT` is not cosmetic — without it every item costs two lines.** The
  manual: *"If COMPACT is specified, no blank lines are left between column
  headings and all items and outer groups in the area. If COMPACT is not
  specified, a blank line appears after the area column headings and between all
  items and outer groups."* So a `LAYOUT=1` area holding four items needs seven
  lines without it and four with it, and `CRTPNLGRP` reports the shortfall as

  ```text
  CPD5B99  No space left in this DATA area for remaining items.
  ```

  naming neither the blank lines nor the keyword that would remove them. **Put
  `compact` on every data area** unless the spacing is wanted, and then count
  the depth as one line per row.

  The arithmetic, once and for all — an area needs:

  |        |                              |
  | ------ | ---------------------------- |
  | rows   | items ÷ `LAYOUT`, rounded up |
  | + gaps | rows − 1, unless `compact`   |
  | + 1    | if `MAXHEAD=1`               |
  | + 1    | per `:TOPINST`               |
  | + 1    | if `BOTSEP=space`            |

  Only one area on a panel may code `DEPTH='*'`, and `DEPTH` is **not allowed
  at all on a print panel** — there the areas simply flow onto the page.
- **`MAXWIDTH` sizes the column, not the data** — it must cover the *wider* of
  the value and the column heading. A `CHAR(10)` name under a heading reading
  `Environment` needs `MAXWIDTH=11`, because the heading is the wider of the
  two. Sizing it from the data alone is the easy mistake, and it is caught by
  `CRTPNLGRP` rather than at run time, so it costs a compile rather than a
  defect.
- **Each WORD of a column heading goes on its own line — apostrophes are what
  hold them together.** The manual is explicit, in the same wording for
  `:LISTCOL` and `:DATACOL`:

  > "Each word of the column heading is placed on a new line. If multiple words
  > are necessary in a line of the column heading, they must be enclosed in
  > apostrophes ('). Each word or quoted string must fit within the maximum
  > column width defined by the MAXWIDTH attribute of this tag. The maximum
  > number of words or quoted strings allowed is specified by the MAXHEAD
  > attribute on the LIST tag."

  So `.Merge Env` draws on two lines and `.'Merge Env'` draws on one. **The
  multi-line form is a default, not a constraint** — which is worth stating
  because the default is what you get by accident, and it reads like the tag
  refusing to do what you asked.

  Three consequences, and the second is the one that bites:

  - **`MAXHEAD` counts words or quoted strings**, not lines of text.
  - **The limit a quoted heading must fit is `MAXWIDTH`, not the layout
    column.** A heading quoted into one line still has to fit the column it
    heads, so widening `LAYOUT` does not buy room for it.
  - Column data is **centred** under a wider heading, the slack going right
    for `JUSTIFY=LEFT`.

  `'Merge Env'` is 9 against `MAXWIDTH=10`, so it fits and stays on one line.
  `From Environment` in `WRKENVXF` is 16 against `MAXWIDTH=11`, so it cannot be
  quoted onto one line at all and `MAXHEAD=2` is genuinely required — the two
  cases look alike and are decided by that comparison.

  Prefer a heading that fits on one line, and abbreviate to get there —
  `Merge Env` over `Merge Environment`. A two-line heading costs a list line,
  which at `LAYOUT=6` is six entries a page.

- **Size every list column, and oversize the last one on purpose.** UIM
  maintains a separator of *"two to five characters"* between list columns and
  chooses the width itself, spending whatever is left after the columns are
  placed. On a list of narrow columns that means wide gaps and a row strung
  right across the panel.

  The lever is the arithmetic, not an attribute. Give the last column more
  width than the row can hold and there is no slack to spend: every separator
  falls to its two-character minimum and that column truncates at the right
  margin. `WRKOBJTM` and `WRKTSKTM` are the worked examples — text columns at
  48, 50, 92 and 100 characters on an eighty-column list, `WRKTSKTM`'s first
  view asking for 121 characters of column before separators.

- **`MAXWIDTH='*'` does the opposite of what it reads like.** *"If '\*' is
  coded, the remainder of the area width is used for the column"* — but the
  remainder is what is left **after** UIM has placed the separators, so the
  `'*'` column hands UIM the slack rather than denying it. The gaps go wide and
  the column absorbs the loss. No panel in these repos uses it.

  It has a second cost that only shows up later: a `'*'` column may not sit
  inside a `:LISTGRP`, and the compiler says so at the point you reach for a
  group to fix the spacing `'*'` caused.

- **`:LISTGRP` is not the answer to column spacing, and is rarely the answer
  to anything here.** It carries `COLSEP=N`, which is the only *attribute* that
  sets a separator width, so it looks like the fix — but it is the expensive
  route to what the paragraph above gets for free, and it is worth knowing why
  before reaching for it:

  - **Grouping moves the help up to the group; it does not add a level.**
    `HELP=` is required on `:LISTGRP` and **forbidden** on a `:LISTCOL` inside
    one: *"The HELP attribute is not allowed if the column is part of a list
    column group defined by the LISTGRP tag, but is required if the column is
    not part of a group."* So four columns pulled into a group to fix their
    spacing lose their four help modules and share one.
  - **Neither the action column nor a `MAXWIDTH='*'` column may be in a
    group**, so `Opt` and the text column stay outside it either way.
  - **`COLSEP` governs only the gaps *inside* the group.** *"This attribute
    does not affect the space between list column groups and other list
    columns."* The gaps on either side are still UIM's to choose.

  The compiler charges the help rules in two instalments — first the missing
  `HELP` on the group, then `HELP attribute on LISTCOL tag already specified on
  LISTGRP tag` on the first column — so a fix that answers only the first
  message is not finished.

  Use a group when the columns genuinely belong under one heading and one help
  panel. Do not use one to control spacing.

- **A function key whose legend changes is two `:KEYI` tags for the one key,
  each with a complementary `COND=`.** This is the only way to do it, and the
  obvious way does not exist: the manual is explicit that key-description text
  *"must appear on the same or next line as the tag and can only contain the
  reverse text (RT) tag"* — so no `&variable.` substitution, and the legend
  cannot be built by the program.

  ```text
  :KEYI    KEY=f14
           COND=notexcl
           PRIORITY=1
           HELP='WRKXRFXF/HLPF14'
           ACTION='return 14'
           VARUPD=no
           .F14=Exclude duplicates

  :KEYI    KEY=f14
           COND=isexcl
           …
           .F14=Include duplicates
  ```

  with a dialog variable the program writes on the panel's header record, and
  two conditions over it:

  ```text
  :COND    NAME=notexcl
           EXPR='hexcl *EQ "0"'.
  :COND    NAME=isexcl
           EXPR='hexcl *EQ "1"'.
  ```

  **Naming the same key twice in one `:KEYL` is accepted** — `COND=` says the
  key *"is in effect on the panel only if the condition specified is true"*,
  and complementary conditions mean exactly one tag is ever in effect, so
  exactly one legend is drawn. The manual does not say in so many words that a
  key may appear twice; `WRKXRFXF` compiles and runs this way, which is the
  evidence for it.

  **Word the legend as what pressing it WILL do, not as what the state is.**
  `F14=Exclude duplicates` on an expanded list and `F14=Include duplicates` on
  a collapsed one. A legend naming the current state reads as a label rather
  than an action, and leaves the user to work out which way the key goes.

  The state variable is a dialog variable like any other, so it belongs in a
  `:VARRCD` and in the matching RPG structure — even though nothing displays
  it. Say so in a comment at both ends; a field in a header record that never
  appears on the panel looks like a leftover.
