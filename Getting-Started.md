# Getting Started

This page takes you from a fresh binary to a saved edit.

## Install

Grab a build from [Releases](https://github.com/junkwax/midway-imgtool/releases), or [build from source](Building-from-Source). Each build contains two executables:

| Executable | Use |
|---|---|
| `imgtool` | The GUI editor. Also accepts headless commands. |
| `imgtool-cli` | Console entry point with normal stdout/stderr on Windows. Use this for scripts and CI. |

On Windows, `SDL2.dll` and the Material Symbols icon font sit next to the executable — keep them together.

Launch by double-clicking `imgtool.exe`. You get a mostly-black window waiting for a file.

## Step 1 — Open a file

`Ctrl+O`, or **File → Open…**. You can also **drag and drop** an `.img`, `.png`, `.gif`, `.tga`, or `.lbm` file onto the window.

In the file browser:

| Key | Action |
|---|---|
| `Up` / `Down` | Move through the listing |
| `Enter` | Enter a directory, or load the highlighted file |
| `Backspace` | Up one directory |
| `Esc` | Cancel |

Double-clicking opens too. The browser previews thumbnails for highlighted PNG, GIF, and TGA files, sorts by name/date/size in either direction, and remembers a **separate last-used folder per category** — IMG, PNG, GIF, palette, TGA, and LBM each return to where you last were. **File → Open Recent** keeps your history.

If you have no IMG handy, any MK2/MK3/NBA-era `.IMG` from a game's asset tree will load. Files older than version 2.x are converted automatically on open.

## Step 2 — Read the screen

```
+----------------------------------+-------------------+
|         MAIN IMAGE VIEW          |                   |
|     current sprite drawn here    |   PROPERTIES      |
|                                  |   (anim points,   |
|                                  |    hitbox sliders)|
+-----------------+----------------+-------------------+
|  PALETTE LIST   |        IMAGE LIST                  |
|  (pal names)    |   (all sprites in this IMG)        |
+-----------------+------------------------------------+
```

- **Main view** — the currently selected sprite
- **Image list** — every sprite in the file; `*` marks a sprite
- **Palette list** — the palettes this IMG contains
- **Bottom palette bar** — 256 swatches for the current palette

Full detail in [The Interface](The-Interface).

## Step 3 — Browse the sprites

`Up` / `Down` moves one sprite, `PgUp` / `PgDn` jumps a page. Clicking a row selects it.

If you last clicked the palette list, those same keys navigate palettes instead — the arrow keys follow whichever list you touched last. Click back on the image list to steer sprites again.

## Step 4 — Mark sprites

**Marking is how you choose sprites for batch operations.** Almost every bulk command in the Operations menu acts on marked sprites.

| Key | Action |
|---|---|
| `Space` | Mark / unmark the current sprite |
| `M` (shift) | Mark all |
| `m` | Clear all marks |

**Image → Invert All Marks** flips the set, and **Jump to Prev/Next Marked** walks between them.

## Step 5 — Zoom and pan

| Input | Action |
|---|---|
| `Ctrl+=` / `Ctrl+-` | Zoom in / out |
| `Ctrl+0` | Fit sprite to canvas |
| `Ctrl` + mouse wheel | Zoom from canvas center |
| Mouse wheel | Scroll vertically |
| Middle-drag | Pan |
| `Space` + left-drag | Pan, Photoshop hand-tool style |

The toolbar also has `Z+` / `Z-` buttons.

## Step 6 — Assign a palette

Click a palette in the palette list to apply it to the active sprite. With **no paint tool active**:

- `[` sets the palette for all **marked** sprites
- `]` sets it for the **current** sprite

Watch out: when Pencil or Variant Paint is active, `[` and `]` change brush radius instead. Press the tool's key again to deactivate it, then the palette bindings return. See [Palettes](Palettes).

## Step 7 — Make an edit

Press `P` for Pencil, click a swatch in the bottom bar, and paint. `Ctrl+Z` undoes, `Ctrl+Y` redoes — 32 levels deep, covering pixels, anipoints, hitboxes, and palette operations. Everything else is in [Pixel Tools](Pixel-Tools).

## Step 8 — Work with two files at once

Press `Tab` to swap between image list 1 and image list 2. Open a second IMG after pressing `Tab`, then swap back. This is how you copy sprites and palettes between files — the [palette clipboard](Palettes#copying-palettes-between-files) and sprite clipboard both persist across the swap.

## Step 9 — Save

`Ctrl+S`, or **File → Save**. Saves are bit-identical in structure to what the original 1992 tool produced.

- **File → Append** merges another IMG's contents into the open one.
- Opening a different file while you have unsaved changes prompts first, so palette and hue edits aren't silently discarded.

> There is no autosave and no periodic nag. Save deliberately.

## Where to go next

- [The Interface](The-Interface) — every panel, tab, and toolbar control
- [Pixel Tools](Pixel-Tools) — the full painting toolset
- [Sprite Operations](Sprite-Operations) — resize, trim, chop, split, bulk edits
- [Keyboard Reference](Keyboard-Reference) — the complete key list
