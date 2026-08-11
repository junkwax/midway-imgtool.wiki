# Keyboard Reference

The complete key list. The in-app version (`h`) ships with your binary — if the two ever disagree, trust that one.

## Context-sensitive keys

Several keys change meaning depending on state. These are the ones that surprise people:

| Key | Normally | But when… |
|---|---|---|
| `[` `]` | Set palette for marked / for current image | **Pencil or Variant Paint active** → shrink / grow brush radius |
| `H` | Show help | **Floating paste active** → flip horizontally |
| `V` | Variant Paint tool | **Floating paste active** → flip vertically |
| `L` | Lasso tool | **Floating paste active** → drop paste to a layer |
| `Del` | Delete image (image list focused) | **Selection active** → clear the selected pixels |
| `Arrows` | Navigate the image list | **After Paste as New Sprite or a canvas resize** → nudge art inside the canvas |
| `Up`/`Down`/`PgUp`/`PgDn` | Navigate the image list | **Palette list clicked last** → navigate palettes |

---

## File

| Key | Action |
|---|---|
| `Ctrl+O` | Open IMG |
| `Ctrl+S` | Save IMG |
| `Alt+L` / `Alt+S` | Load / Save LBM |
| `Ctrl+L` | Load TGA |
| `Ctrl+B` | Build TGA from marked images |
| `Esc` | Quit (prompts on unsaved changes) |

## Edit

| Key | Action |
|---|---|
| `Ctrl+Z` | Undo — paint, anipoint, hitbox, palette |
| `Ctrl+Y` | Redo |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste |
| `Ctrl+Shift+C` | Copy selection to a new sprite |
| `Ctrl+Shift+X` | Cut selection to a new sprite |
| `Ctrl+Shift+V` | Paste clipboard as a new sprite |
| `Ctrl+A` | Select all |
| `Ctrl+D` | Deselect |
| `Ctrl+Shift+I` | Invert selection |
| `Del` / `Backspace` | Clear pixels inside an active selection |
| `Arrows` | Nudge art inside its canvas after paste-as-new or resize (`Shift` = 10 px, `Esc` to stop) |
| `Ctrl+J` | Duplicate image, or duplicate the floating paste |
| `Ctrl+E` | Merge Down — commit floating paste in place |
| `Ctrl+T` | Free Transform the floating paste (scale / rotate) |
| `H` / `V` | Flip floating paste horizontally / vertically |
| `L` | Drop floating paste to a non-destructive sprite layer |

## Image list

| Key | Action |
|---|---|
| `Space` | Mark / unmark current image |
| `M` (shift) | Set all marks |
| `m` | Clear all marks |
| `Del` | Delete image — image list active, no selection up |
| `Shift+Del` | Delete image from anywhere |
| `Ctrl+R` | Rename current image |
| `Ctrl+P` | Add / remove point table on current image |
| `Alt+PgUp` / `Alt+PgDn` | Move current image up / down (or drag a row onto another) |
| `Tab` | Swap image lists 1 and 2 |
| `;` | Least-squares size reduce on marked |

## Tools

| Key | Tool |
|---|---|
| `P` | Pencil — paint at current color |
| `G` | Paint Bucket — fill contiguous area |
| `V` | Variant Paint — target-palette-only color over opaque pixels |
| `R` | Marquee — rectangular selection |
| `W` | Magic Wand (`Ctrl`-click adds) |
| `L` | Lasso |
| `I` | Eyedropper — pick color from canvas |
| `E` | Smart Eraser — chroma-key remove with tolerance |
| `C` | Clone Stamp — `Alt`+click anchors the source |
| — | Smart Remap, Blur, Smudge, Content-Aware Erase — toolbar buttons, no key |

Pressing a tool's key again toggles it off.

## Brush

Only while Pencil or Variant Paint is active:

| Key | Action |
|---|---|
| `[` / `]` | Shrink / grow brush radius (1..16) |

## Palette

Only when **no** paint tool is active:

| Key | Action |
|---|---|
| `[` | Set palette for marked images |
| `]` | Set palette for current image |
| `Shift+8` (`*`) | Merge marked palettes into selected |
| `Shift+R` | Rename selected palette |
| `Del` | Delete selected palette, when the palette list is active |

`*` is read as a typed character, not a physical key, so it works on non-US keyboard layouts.

## Timeline & animation

| Key | Action |
|---|---|
| `K` | Toggle timeline play / stop |
| `Left` / `Right` | Step previous / next animation frame |
| `Ctrl+Left` / `Ctrl+Right` | Move current timeline frame earlier / later |
| `Ctrl`-click frames | Pair two frames — Play and `Left`/`Right` advance both |

Non-key controls worth knowing: **Hold** (extra base ticks before the frame advances), **Auto Anipts**, **World Marked**, **World Sequence**, **Split Row**, **Auto Y**, **Eye/Borders**, **Dummy Body**, **World Left/Right**. See [World View](World-View).

## View & help

| Key | Action |
|---|---|
| `Ctrl+=` / `Ctrl+-` | Zoom in / out |
| `Ctrl+0` | Fit sprite to canvas |
| `H` | Show help |
| `F9` | Debug info popup |
| `Esc` | Cancel current action |

`Ctrl+Shift+=` and the keypad `+` / `-` / `0` also work for zoom.

## Mouse on canvas

| Input | Action |
|---|---|
| Mouse wheel | Scroll vertically |
| `Ctrl` + wheel | Zoom from canvas center |
| Middle-drag | Pan |
| `Space` + left-drag | Pan (Photoshop hand tool) |
| Right-click | Eyedrop, in any tool mode |
| Left-drag from a blank area | Start a marquee selection |
| `Shift` + left-click | Flood fill, when no select tool is active |

## MK2 strike-table panel

| Key | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo, while the panel has focus |

Its undo history is separate from the IMG's.
