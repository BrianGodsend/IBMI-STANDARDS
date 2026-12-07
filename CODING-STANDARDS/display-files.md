# IBM i Coding Standards: Display files (QDDSSRC)

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

## 8. Display files (QDDSSRC)

- Standard header applies: `A*` comment lines carrying the purpose,
  `MODIFICATIONS:` log, and `*>` build directives (`CRTDSPF`, continued
  with `-`).
- **Record formats are named `FMnn?`** — `FM`, a two-digit number `nn`
  (01–99), and a type suffix. Formats that work together (a subfile and its
  control, a window and the records displayed in it) share the same `nn`:

  | Suffix   | Format                     |
  | -------- | -------------------------- |
  | *(none)* | Plain record               |
  | `S`      | Subfile record (`SFL`)     |
  | `C`      | Subfile control (`SFLCTL`) |
  | `F`      | Footer                     |
  | `B`      | Blank                      |
  | `W`      | Window                     |

- **Number ranges — a loose convention, not a rule.** Where a display file has
  enough formats for grouping to help, the higher numbers carry a role:

  | Range  | Use                                                                       |
  | ------ | ------------------------------------------------------------------------- |
  | `FM8x` | Error handling — the error message subfile and its control                |
  | `FM9x` | Utility formats, often never written: an `ASSUME` dummy, a mode switch    |

  An `FM9x` format may display nothing at all. `GUIPMNU`'s `FM93` exists only
  to put the display in 24 x 80 (`DSPMOD(*DS3)`, `FRCDTA`), so a format with
  no fields is the point of it, not an omission.

  **Fields take the number of their format** — `W3OPT` on `FM03C`, `S3TXT` on
  `FM03S`, `S81PGM` on the message subfile `FM81`. Fields shared by a group of
  formats take the group's round number.

  **Where one display file carries both screen sizes in separate formats**, the
  last digit may name the size: `FMx3` for `*DS3` (24 x 80), `FMx4` for `*DS4`
  (27 x 132). This is an adaptation for that case, not a general scheme — most
  display files state both sizes on one format and have no use for it.
  `GUIPMNU` is the example: `FM03*` and `FM04*` are the narrow and wide menus.
  Its heading `FM01` and message subfile `FM81` serve both sizes in one format
  each, with a `*DS3` location on each field that moves.

- Note: these repos hold only a handful of display files from a much larger
  code base, so local DSPF members are weak precedent. Follow the naming rule
  as stated here rather than patterns inferred from the few local examples.
