# IBM i Coding Standards: Changing source members

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 12. Changing source members

**This section governs every change to a member of a source physical file** —
by editor, by SQL, by program, in any library, whether or not the member
belongs to one of these repositories. It is less a coding standard than a
handling standard: the other sections say what the source should contain,
this one says how to change it without damaging it.

It exists so a member can be edited where it lives, instead of the round trip
of copying it to the IFS, downloading the stream file, editing it locally,
uploading it and copying it back. That round trip is also where the damage
described below is most easily done.

### 12.1 The member is its physical order

**IBM reads a source member by relative record number, not by `SRCSEQ`.** The
compilers and SEU both process records in arrival order; the sequence number
is only a label. A member whose records are out of order *compiles out of
order*. This was verified with a six-record CL member written in the wrong
physical order:

- every record whose `SRCSEQ` was lower than the one before it drew
  **CPD0780 (severity 30) Source sequence numbers not valid**;
- the misplaced `PGM` drew **CPD0728 PGM command cannot be nested** — the
  order is not cosmetic, it changes what the compiler parses;
- the record that sat physically after `ENDPGM` did not appear in the listing
  at all.

SEU, opening the same member, issued **EDT0304 Duplicate or non-ascending
sequence number** and resequenced it **in RRN order**: starting from the
`SRCSEQ` of the first record, incrementing by 1.00, leaving every `SRCDAT`
as it was.

**IBM tooling never leaves a deleted record in a source member.** SEU clears
and rewrites the whole member on every save, so `REUSEDLT` is irrelevant and a
member never carries a gap. Anything else that changes a member must leave it
in the same state.

Read a member in the order IBM does:

```sql
select rrn(a), a.srcseq, a.srcdat, a.srcdta
  from mylib.myalias a
 order by rrn(a)
```

Ordering by `srcseq` instead shows a different member from the one the
compiler sees whenever the sequence is out of order — which makes the
comparison a quick test for exactly that fault.

### 12.2 Change in place; insert and delete by rewrite

| Operation         | How                                                                 |
| ----------------- | ------------------------------------------------------------------- |
| **Change** a line | `UPDATE` that record in place: new `SRCDTA`, `SRCDAT` set to today. |
| **Insert** lines  | Rewrite the whole member in order.                                  |
| **Delete** lines  | Rewrite the whole member in order.                                  |

A rewrite is: read every record in RRN order, apply the change and the
sequence and date rules below, clear the member, and write every record back
in order.

- **Never `INSERT` into the middle of a member.** The new record lands at the
  end of the physical file whatever `SRCSEQ` it is given, so it compiles in the
  wrong place — or, after `ENDPGM`, is silently not compiled at all.
- **Never `DELETE` a record in place.** It leaves a deleted record, a state IBM
  tooling never produces (12.1).
- `SRCSEQ` may be updated in place, but in practice it never is: it only
  changes when resequencing, resequencing only follows an insert, and an insert
  is already a rewrite.

### 12.3 Sequence numbers

`SRCSEQ` is `NUMERIC(6,2)`: 0.01 to 9999.99.

- **Inserted lines** take the `SRCSEQ` of the line before the insert plus
  **0.01**, and 0.01 more for each further line.
- **Before the first line**, start at **0.01**.
- **Collision:** if the last inserted line reaches or passes the next existing
  line's `SRCSEQ`, increment that existing line's `SRCSEQ`, and each one after
  it, until no duplicates remain. **Change only `SRCSEQ` on those lines** —
  their `SRCDAT` records when their content last changed, and it did not.
- **Appended lines** — added after the last line — start at the last
  `SRCSEQ` rounded **up to the next whole number** (7.56 → 8.00) and increment
  by **1.00**. Once 9999.00 has been assigned, drop back to 0.01.
- **At 9999.99**, keep assigning 9999.99. SEU warns about the duplicates when
  the member is next opened, but nothing fails. (The strict alternative is to
  assign backwards from the last line at 9999.99, decrementing by 0.01 until a
  line is reached that is already below its calculated value.) A member is
  capped at 32,764 records, so this is theoretical: it has not been seen in
  thirty years.

**`SRCSEQ` is not unique by definition.** Nothing in the database enforces
it. Before using a sequence number to identify a line, confirm it is unique in
that member:

```sql
select a.srcseq, count(*)
  from mylib.myalias a
 group by a.srcseq
having count(*) > 1
```

### 12.4 Source dates

- A **changed** or **inserted** line gets today's date in `SRCDAT`
  (`YYMMDD`).
- An **unchanged** line keeps its `SRCDAT` — including a line whose `SRCSEQ`
  was bumped by a collision.

**Code for IBM i decides this per connection**, through `enableSourceDates` in
that connection's entry in `code-for-ibmi.connectionSettings` (VS Code
`settings.json`). On, it preserves both `SRCSEQ` and `SRCDAT`. **Off, saving
the member zeroes `SRCDAT` on every line** — the whole change history of the
member, not just the lines edited. Check the setting before saving a member
through the editor.

### 12.5 Concurrency: hash the whole member

Between reading a member and writing it back, someone else may change it.
**Capture an MD5 of the whole member when it is read, and compare it
immediately before writing.** Hash every column that matters, in physical
order:

```sql
select hex(hash_md5(xmlserialize(
         xmlagg(xmltext(digits(a.srcseq) || digits(a.srcdat)
                        || a.srcdta || x'25')
                order by rrn(a))
         as clob(8M))))
  from mylib.myalias a
```

- `LISTAGG` cannot do this: it caps at roughly 32K, which a member of a few
  hundred lines exceeds. `XMLAGG` into a CLOB has no practical limit.
- The `x'25'` separator keeps two different sets of lines from concatenating
  to the same string.
- `QSYS2.SYSPSTAT.LAST_SOURCE_UPDATE_TIMESTAMP` is a cheap first check, but it
  resolves only to the second. It does not replace the hash.

**On any mismatch, reload the member and redo the change from the start** —
including deciding whether it is still needed. The member is no longer the
one the change was written against, and nothing about the change can be
assumed to still apply.

**Do not try to salvage by matching individual lines.** Legacy source is full
of copied blocks, so a run of lines with identical hashes can be the block you
meant or a copy of it, and there is no reliable way to tell which.

### 12.6 Reading members with SQL

A plain `select` against a source file reads its **first** member only. Reach
a specific member through an alias:

```sql
create alias mylib.myalias for mylib.qrpglesrc (mymbr)
```

`QSYS2.IFS_READ` on the member's `/QSYS.LIB/…/…MBR` path also reads it, in
RRN order, but returns only the source text — no `SRCSEQ` or `SRCDAT`. It is
enough to read a member; it is not enough to change one.
