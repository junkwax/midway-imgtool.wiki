<!-- Generated from platform/ui_modals.cpp (g_help_text) by
     tools/wiki/gen_keyboard_reference.py. Edits to the tables below
     will be overwritten. Change the help text instead; the surrounding
     prose lives in tools/wiki/Keyboard-Reference.{header,footer}.md. -->

# Keyboard Reference

The tables below are generated from the in-app help (`h`), which ships inside
your binary — so this page and the app cannot disagree.

## Context-sensitive keys

Several keys change meaning depending on state. These are the ones that
surprise people:

| Key | Normally | But when… |
|---|---|---|
| `[` `]` | Set palette for marked / for current image | **Pencil or Variant Paint active** → shrink / grow brush radius |
| `H` | Show help | **Floating paste active** → flip horizontally |
| `V` | Variant Paint tool | **Floating paste active** → flip vertically |
| `L` | Lasso tool | **Floating paste active** → drop paste to a layer |
| `Del` | Delete image (image list focused) | **Selection active** → clear the selected pixels |
| `Arrows` | Navigate the image list | **After Paste as New Sprite or a canvas resize** → nudge art inside the canvas |
| `Up`/`Down`/`PgUp`/`PgDn` | Navigate the image list | **Palette list clicked last** → navigate palettes |

Pressing a tool's key a second time toggles it back off.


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
| `Ctrl+Z` | Undo (paint stroke, anipoint, hitbox, palette ops) |
| `Ctrl+Y` | Redo |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / Cut / Paste (a whole copied sprite pastes as a new sprite; Edit > Paste into Sprite overrides) After a click in the Palettes list, Ctrl+C / Ctrl+V copy and paste whole palettes (marked ones, else the selected) |
| `Ctrl+Shift+C` | Copy selection to a new sprite |
| `Ctrl+Shift+X` | Cut selection to a new sprite |
| `Ctrl+Shift+V` | Paste clipboard as a new sprite |
| `Ctrl+A` | Select all |
| `Ctrl+D` | Deselect |
| `Ctrl+Shift+I` | Invert selection |
| `Del` / `Backspace` | Clear the pixels inside an active selection |
| `Arrows` | After Paste as New Sprite or a canvas resize, nudge the art inside its canvas (Shift = 10px; Esc to stop) |
| `Ctrl+J` | Duplicate image (or duplicate floating paste) |
| `Ctrl+E` | Merge Down: commit floating paste in place |
| `Ctrl+T` | Free Transform floating paste (scale / rotate) |
| `H` / `V` | Flip floating paste horizontally / vertically |
| `L` | Drop floating paste to a non-destructive sprite layer |

## Image list

| Key | Action |
|---|---|
| `Space` | Mark / Unmark current image |
| `Shift+M` | Set all marks (typed as "M") |
| `M` | Clear all marks (typed as "m") |
| `Del` | Delete image when image list is active and no selection is up (a selection gets cleared instead) |
| `Shift+Del` | Delete image from anywhere |
| `Ctrl+R` | Rename current image |
| `Ctrl+P` | Add / Remove point table on current image |
| `Alt+PgUp` / `Alt+PgDn` | Move current image up / down in the list (or drag a row onto another to move it there) |
| `Tab` | Swap image lists (lists 1 and 2) |
| `;` | Least-squares size reduce on marked |

## Tools (toolbar shortcuts)

| Key | Action |
|---|---|
| `P` | Pencil - paint at current color |
| `G` | Paint Bucket - fill contiguous area |
| `V` | Variant Paint - target-palette-only color over opaque pixels |
| `R` | Marquee - rectangular selection |
| `W` | Magic Wand (Ctrl-click adds) |
| `L` | Lasso |
| `I` | Eyedropper - pick color from canvas |
| `E` | Smart Eraser - chroma-key remove with tolerance |
| `C` | Clone Stamp - Alt+click anchors the source |
| (no shortcut) | Smart Remap, Blur, Smudge, Content-Aware Erase (toolbar buttons) |

## Smudge or Content-Aware Erase is active)

| Key | Action |
|---|---|
| `[` / `]` | Shrink / grow brush radius (1..16) |

## Palette (only fire when no paint tool is active)

| Key | Action |
|---|---|
| `[` | Set palette for marked images |
| `]` | Set palette for current image |
| `Shift+8 (*)` | Merge marked palettes |
| `Shift+R` | Rename selected palette |
| `Del` | Delete selected palette when palette list is active |

## Timeline / Anim

| Key | Action |
|---|---|
| `K` | Toggle timeline play / stop |
| `Left` / `Right` | Step prev / next animation frame |
| `Ctrl+Left` / `Ctrl+Right` | Move current timeline frame earlier / later |
| `Hold` | Set extra base ticks before the current frame advances |
| Ctrl-click frames | Pair two frames; Play/Left/Right advances both |
| Drag paired sprite | Move sprite by editing its anipoint; lock Back/Front to protect it |
| Auto Anipts | With a paired frame locked, align the sequence by sprite sizes |
| World Marked | Play marked animations from up to ten IMG rows together |
| World Sequence | On-canvas Pause/Refresh plus per-frame delay thumbnails |
| Split Row | Move the selected World Sequence entry onward to a new row |
| Auto Y | Bulk Show@/Hide@ plus per-entry vX/vY until a Y line is crossed |
| `Eye` / `Borders` | Hide individual World rows, or all sprite bounds |
| `Bounds` | Green 400x254 safe, yellow X-clipped, red vertical/bad anchor |
| Dummy Body | Adds stock *DECAP1-7 body fall as an editable sync lane |
| World Left / Right | Pause and scrub all marked-row sequences together |

## View / Help

| Key | Action |
|---|---|
| `Ctrl+=` / `Ctrl+-` | Zoom in / out |
| `Ctrl+0` | Fit sprite to canvas |
| `H` | Show this help |
| `F9` | Debug info popup |

## Mouse on canvas

| Key | Action |
|---|---|
| Mouse wheel | Scroll vertically |
| `Ctrl + mouse wheel` | Zoom in / out from canvas center |
| Middle drag | Pan |
| `Space + left drag` | Pan (Photoshop hand-tool style) |
| `Right-click` | Eyedrop (any tool mode) |
| Blank left-drag | Starts marquee selection from transparent pixels |
| `Shift + left-click` | Flood fill (when no select tool active) |

---

## MK2 strike-table panel

| Key | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo, while the panel has focus |

Its undo history is separate from the IMG's.

## Notes

`*` is read as a typed character rather than a physical key, so palette merge
works on non-US keyboard layouts.

`Ctrl+Shift+=` and the keypad `+` / `-` / `0` also work for zoom.

Timeline controls that are not keys — **Hold**, **Auto Anipts**, **World
Marked**, **World Sequence**, **Split Row**, **Auto Y**, **Eye/Borders**,
**Dummy Body**, **World Left/Right** — are covered in
[World View](World-View).

---

*This page is generated from `platform/ui_modals.cpp`. To correct a shortcut,
edit the help text there rather than this page — a wiki edit to the generated
tables will be overwritten on the next push. The prose sections come from
`tools/wiki/Keyboard-Reference.header.md` and `.footer.md`.*
