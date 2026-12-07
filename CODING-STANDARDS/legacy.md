# IBM i Coding Standards: Legacy and scratch code

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 11. Legacy and scratch code

- **Scratch:** `JUNK*` members are experiments. Git-ignores them going forward;
  never reference or promote them, and don't cite them as precedent.
- **Third-party:** members with external authorship headers — Carsten
  Flensburg's `CPYMSGD*`, Giuseppe Costagliola's `SQL2XLSX*`, Scott Klement's
  YAJL/JDBCR4 material — keep their original style and attribution. Fix bugs;
  don't restyle.

  The reason is practical, not ceremonial: their style is the upstream author's,
  so restyling makes the next version harder to take up and makes a local defect
  harder to tell from an upstream one. **Where that reason has expired, so has
  the exemption.**

- **Forks that have diverged are house code with an attribution.** A member
  branched from someone else's work and then rewritten over years is no longer
  tracking an upstream. Nobody is going to merge a new release into it, so
  nothing is being protected by holding it to the original author's conventions
  — the exemption just leaves a permanent inconsistency in the middle of the
  library.

  `BLDOBJ` is the worked example. It began as a branch of Klement's BUILD tool
  in 2019 and has drifted a long way since. **The `@author` line stays** — the
  origin is a fact and the credit is owed — but house standards apply to the
  code. The test is not "was this written elsewhere" but "is there still an
  upstream we intend to follow." Keep the attribution, drop the exemption.
- **Legacy fixed-form:** don't expand fixed-form code. Small fix = match the
  existing style locally; real enhancement = convert to `**FREE` first (add a
  MODIFICATIONS entry for the conversion).

- **Embedded 5250 display attributes become a single space.** Old source can
  carry EBCDIC **x'20'–x'3F'** — the 5250 field attribute bytes. They are there
  because the comment or heading was laid out on a green screen, where an
  attribute byte turned highlighting or colour on and off. Converted off the
  platform they surface as Unicode C1 controls, mostly `U+0080`–`U+009F`.

  **Replace each with exactly one space.** An attribute byte occupies one display
  position on a 5250 — it is not zero-width — so one space is what preserves the
  column alignment the original author was looking at. That is the whole
  justification, and it is why the two obvious alternatives are both wrong:

  - **Leaving them** means the next tool to read the member decides for you. One
    that cannot decode the byte writes `U+FFFD` in its place, which is silent
    corruption that survives review because it still looks like a character.
  - **Deleting them** closes up the line. `NOTE:` + attribute + `WHEN` becomes
    `NOTE:WHEN`, and in CL it can be worse than cosmetic — an attribute sitting
    before a `+` continuation is holding the blank that separates it from the
    preceding keyword, so removing it changes what the compiler reads.

  Byte-count matters as much as appearance here: source is fixed-width
  (see §1.4), so a substitution that is not one-for-one shifts everything after
  it.

  **They do not all land in the C1 range — match on the whole set.** EBCDIC
  x'20'–x'3F' converts to a scatter of Unicode code points, not a contiguous
  block: most become C1 controls (`U+0080`–`U+009F`), but x'26' becomes
  `U+0017`, x'2F' becomes `U+0007`, x'3F' becomes `U+001A`, and several more
  land in C0. A pattern written against `U+0080`–`U+009F` alone looks like it
  works and quietly leaves the C0 ones behind. Match **C0 except tab/LF/CR, all
  of C1, and `U+FFFD`**:

  ```text
  [\u0000-\u0008\u000B\u000C\u000E-\u001F\u007F\u0080-\u009F\uFFFD]
  ```

  x'25' is the one to leave alone — it converts to `U+000A`, a real line
  ending.

  **Do not widen this to "any non-ASCII".** A handful of members genuinely
  contain extended characters — a few across a thousand-plus — and those are
  content, not artefacts. The rule is scoped to control code points precisely so
  a sweep cannot eat them.
- **Write new source in ASCII, and treat anything outside it as needing a
  reason.** Source reaches the system through the IFS and is translated to
  EBCDIC on the way in. A character with no equivalent in the target CCSID is
  replaced with the substitution character, **x'3F'** — silently, with no
  warning and no way to recover what it was.

  Most non-ASCII in source is a *choice* rather than a requirement, and the
  choice is free to make differently: an em-dash where a hyphen reads the same,
  `≫` where `>>` does. Use the ASCII form. **The test is whether an ASCII
  alternative conveys the same thing, not whether one exists.**

  Occasionally it does not — a visual marker or a simulated bullet that no
  ASCII character stands in for. Those are content and stay, as above. Verify
  one survives the round trip on the system rather than assuming it will.

  **x'3F' hides inside the display-attribute sweep.** It falls within
  x'20'–x'3F', so the rule above replaces it with a space along with the
  genuine attribute bytes — erasing the evidence that a character was lost in
  translation, and leaving the two indistinguishable afterwards. Check a member
  for substitution characters *before* sweeping attributes, not after.

  This is worth a check rather than a habit, since nothing surfaces it: a byte
  scan for anything above 127 across the source directories catches it before
  the member ever reaches the system.

- **Control codes in DATA you are about to display: replace the whole
  x'00'–x'3E' range with x'3F', mark the positions, and restore after the
  read.** This is the same byte range and the same substitution character as
  above, in the other direction — not characters that arrived in source, but
  characters a program is about to send to a 5250.

  **The failure is worse than a bad character.** Writing a control code to the
  display can end the program in error, and has been seen to drop the session
  outright. So this is not a cosmetic rule; it is what keeps a display program
  alive when it meets data it did not expect.

  **The data does not have to be text for this to happen.** The case that
  produced this was a display of an Island Pacific formatted LDA, whose program
  option areas are *supposed* to hold character and signed numeric data and
  overwhelmingly do. The fraction of procedures putting packed or binary values
  there is small — a couple of percent — and depending on the value, those bytes
  land in the control range. A display that works on almost everything is one
  unusual caller away from killing a session.

  **x'3F' is the replacement because it round-trips.** It reaches the display
  and comes back to the program unchanged, which is what makes the substitution
  reversible. Marking each replaced position and restoring the original after
  reading the screen is what keeps it lossless — without that step the
  substitution corrupts the data it was protecting.

  **Replace the range, do not filter it.** The obvious instinct is to substitute
  only the codes that actually misbehave, and it has been measured: too few of
  x'00'–x'3E' can be displayed safely for selectivity to be worth the logic.
  Take the whole range. The experiment is not worth running again.
- **The standard applies to each repository on its own merit.** It travels to
  every Godsend IBM i repo, but says nothing about the relationship *between*
  them. Nothing here requires two repos to hold identical members, and
  divergence between them is not a standards violation — a developer library
  drifts from a curated one as a matter of course, work gets tested and
  abandoned, and other hands change production. Where a change is made because
  of a standard and belongs in more than one repo, **apply it in each repo
  separately, judged against that repo's own code**. Never reconcile one repo by
  copying from another on the strength of this document.

  What *is* kept identical is this document. Edit the canonical copy in
  `IBMI-STANDARDS`, run `sync-standards.ps1`, and commit the refreshed copy
  everywhere it lands. How a particular pair of repositories relate — which is
  authoritative for what, what is being migrated where — is that project's
  business and belongs in that project's own documentation.
