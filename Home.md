# midway-imgtool

Sprite and palette editor for the **IMG** container files used by 1990s Midway arcade games — Mortal Kombat II/3, NBA Jam, NBA Hangtime, and others. It loads, edits, and saves `.IMG` libraries plus their LBM, TGA, PNG, and GIF siblings, preserving the proprietary point-table and animation data the original tools wrote.

Originally a 1992 DOS tool (Shawn Liptak, Williams Electronics) built on ~34,000 lines of x86 assembly. This is a pure C/C++ port on SDL2 + Dear ImGui — no assembler, no DOSBox, no virtualization. Runs on Windows (x64/x86), Linux (x64), and macOS (Intel + Apple Silicon).

![imgtool](https://raw.githubusercontent.com/junkwax/midway-imgtool/SDL-main/imgtool.png)

---

## New here?

| If you want to… | Go to |
|---|---|
| Install it and open your first IMG | [Getting Started](Getting-Started) |
| Understand what's on screen | [The Interface](The-Interface) |
| Paint, erase, or retouch pixels | [Pixel Tools](Pixel-Tools) |
| Recolor, merge, or clean up palettes | [Palettes](Palettes) |
| Line up animation frames | [Animation Points](Animation-Points) · [World View](World-View) |
| Get art in or out of the tool | [Import & Export](Import-and-Export) |
| Edit MK2 collision boxes | [MK2 Tools](MK2-Tools) |
| Script it or run it in CI | [Command Line](Command-Line) |
| Look up a shortcut | [Keyboard Reference](Keyboard-Reference) |
| Build it yourself | [Building from Source](Building-from-Source) |

---

## What an IMG file is

An IMG is a **container**: many sprites (images) plus one or more palettes that colorize them. A single file can hold hundreds of frames — `NINJAS10.IMG` holds essentially every animation frame for a ninja character. Think of imgtool as a sprite-sheet editor where the sheet is a structured archive rather than a grid of pixels.

Each sprite carries more than pixels:

- **Pixel data** — 8-bit indices into a palette, index 0 being transparent
- **A palette assignment** — which of the file's palettes colorizes it
- **Animation points** — a primary (X/Y) anchor and an optional secondary (X/Y/Z) anchor
- **A hitbox** — collision rectangle, where present
- **A name and flags** — including the mark bit used for batch operations

Some IMGs additionally embed **SEQSCR** data: ordered sequences of frames and higher-level scripts that call those sequences. See [Timeline & Sequences](Timeline-and-Sequences).

Sprite flags used by the game generally do **not** live in the IMG — they live in the IRW or `.TBL` produced from it. See [File Formats](File-Formats).

---

## Feature map

**Editing** — pencil, paint bucket, variant paint, marquee, lasso, magic wand, eyedropper, clone stamp, smart eraser, smart remap, blur, smudge, content-aware erase. Floating paste with free transform. 32 levels of undo across pixels, anipoints, hitboxes, and palettes.

**Palettes** — 256-color palettes with 15-bit RGB editing, HSL sliders scoped to a selection or the whole palette, locate-on-canvas highlighting, cross-file palette clipboard, histogram, merge, cleanup, and dedupe.

**Animation** — draggable animation points with onion-skin registration, a scrubbable timeline with ping-pong playback, an editor for embedded SEQSCR sequences and scripts, and World View for aligning frames on a real playfield.

**Game-specific** — a direct `MKSTK.ASM` strike-table editor, a Fatality Lab, and an ASM animation viewer for MK2.

**Pipeline** — PNG/GIF/TGA/LBM import and export, palette import/export (`.PAL` and Adobe `.ACT`), ANILST/TBL/IRW export, LOD manifest parsing, a LOAD2 packing verifier, and a headless CLI.

---

## Getting help

- Press **`h`** anywhere in the app for the built-in reference, including the full Williams DMA #2 hardware document.
- Press **`F9`** for the debug info popup.
- [CHANGELOG.md](https://github.com/junkwax/midway-imgtool/blob/SDL-main/CHANGELOG.md) has release-by-release detail on why each feature exists.
- Bugs and requests: [Issues](https://github.com/junkwax/midway-imgtool/issues).

> **A note on accuracy.** These pages describe the `SDL-main` branch, currently **v3.22.0**. Where the wiki and the in-app help (`h`) disagree, the in-app help ships with your binary and wins.
