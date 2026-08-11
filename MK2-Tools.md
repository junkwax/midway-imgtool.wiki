# MK2 Tools

Three editors under the **Tools** menu that work against the Mortal Kombat II source tree rather than against IMG data. They all share one design decision:

> **The original assembly source stays the source of truth.** These editors parse `.ASM` files, edit them in place, and write back through the same line buffer — preserving comments, indentation, and symbolic literals. No binary round-trip, no regenerated files.

That means you can run them against a real MK2 source checkout and commit the diff.

---

## MK2 Hitboxes (MKSTK.ASM)

**Tools → MK2 Hitboxes (MKSTK.ASM)…**

A direct editor for the strike table. Imgtool parses `MKSTK.ASM` and writes back in place, keeping tokens like `sf_squeeze` exactly as written. No `stk.bin` round-trip is required.

### Workflow

| Button | Does |
|---|---|
| **Browse…** | Native file picker; remembers the last directory |
| **Load** | Parse the `.asm` into memory |
| **Save** | Write in-memory edits back to disk |
| **Reload** | Re-read from disk, dropping unsaved edits |

Undo and redo are per-record, with `Ctrl+Z` / `Ctrl+Shift+Z` while the panel has focus. There's a separate unsaved-changes guard on quit, independent of the IMG dirty flow — the two documents are tracked apart.

### Three-pane navigator

**Left — characters.** The two-letter codes `MKSTK.ASM` itself uses: `jc`, `lk`, `hh`, `nj`, and so on. The panel **auto-jumps to the matching character** when you open a sprite IMG with a recognized prefix — `CAGE` → `jc`, `KANG` → `lk`, `HATHED` → `hh`, `NINJAS` → `nj`.

**Middle — moves** for the selected character, with a filter box.

**Right — fields** for the selected move:

| Field | Meaning |
|---|---|
| `x_offset` / `y_offset` | Box position |
| `x_size` / `y_size` | Box dimensions |
| `strike_routine` | Raw token, preserved as written |
| `damage` | Split into hit and block bytes |
| `score` | 32-bit |
| `sound` | Raw token |

### Canvas overlay

The selected move's collision box draws on the active sprite as a **magenta rectangle with drag-to-resize corner handles**. Coordinates flow straight back into the `.ASM`.

The IMG-embedded hitbox overlay **auto-hides** while an MK2 move is selected, so the two systems don't stack on top of each other. That's expected behavior, not a bug — deselect the move to get the IMG hitbox back.

---

## Fatality Lab

**Tools → MK2 Fatality Lab…**

Source-backed editing of MK2 fatality definitions, which are spread across several files:

| Data | Lives in |
|---|---|
| Fatality commands | `MOVES.ASM` |
| Controller sequences | `scom_*` tables |
| Victim / body animation sequences | The `MK*.ASM` character files |

The Lab edits the raw assembly lines in place, so the original source remains authoritative.

### Tabs

**Fatalities** — command blocks, each carrying its label, the `movi <routine>,a7` routine, the transfer (`fatality_xfer` or `fatality_xfer_close`), the combo label from `movi <scom_*>,a11` where present, the detected trigger token (`l_*` or `f*b*`), and whether it's Finish-Him-only.

**Animations** — animation blocks per character file, with long/word/adjust counts and whether the block is a body ending.

**Controller** — the `scom_*` combo blocks: label, time token, and the word list.

Each block records the file and the line range it occupies, which is what makes in-place writeback possible.

---

## ASM Animation Viewer

**Tools → ASM Animation Viewer…**

Views the per-character ASM animation scripts that define runtime animation outside the IMG. Use it when a sequence you see in game doesn't correspond to any SEQSCR record in the IMG — because for MK2, much of it doesn't.

Pairs with [World View](World-View#asm-export), which can **Load ASM** and **Copy ASM** for animation tables, exporting one table per marked tab plus aligned local-anipoint tables.

---

## Which hitbox system am I editing?

Easy to confuse, so:

| System | Stored in | Edited via | Overlay |
|---|---|---|---|
| **IMG hitbox** | The IMG file itself | Sprite panel sliders, canvas drag | Toggled by **View → Hitboxes** |
| **MK2 strike table** | `MKSTK.ASM` in the game source | Tools → MK2 Hitboxes | Magenta, with corner handles |

They are unrelated data. Editing one never changes the other.

## Related

- [File Formats](File-Formats) — what the IMG does and doesn't carry
- [World View](World-View) — previewing the animations these scripts drive
- [Animation Points](Animation-Points) — anchors, mirroring conventions
