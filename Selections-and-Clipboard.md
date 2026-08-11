# Selections & Clipboard

Selecting pixels, moving them around, and the floating-paste workflow.

## Making a selection

| Tool | Key | Behavior |
|---|---|---|
| Marquee | `R` | Rectangular drag |
| Magic Wand | `W` | Color-similarity select; tolerance slider, contiguous/global toggle, `Ctrl`-click adds |
| Lasso | `L` | Freehand polygon; release closes it into a mask-aware pixel selection |

Dragging from a transparent area of the canvas starts a marquee even with no tool active.

| Key | Action |
|---|---|
| `Ctrl+A` | Select all |
| `Ctrl+D` | Deselect |
| `Ctrl+Shift+I` | Invert selection |
| `Del` / `Backspace` | Clear the pixels inside the selection |

Deselecting a selection tool (pressing its key a second time) also drops the selection.

> `Del` is context-sensitive. With a selection up it clears the selected pixels. With the image list focused and no selection, it deletes the sprite. `Shift+Del` deletes the sprite from anywhere.

## Copy, cut, paste

| Key | Action |
|---|---|
| `Ctrl+C` / `Ctrl+X` | Copy / cut |
| `Ctrl+V` | Paste as a floating selection |
| `Ctrl+Shift+C` | Copy selection to a **new sprite** |
| `Ctrl+Shift+X` | Cut selection to a **new sprite** |
| `Ctrl+Shift+V` | Paste clipboard as a **new sprite** |

The clipboard carries a **palette snapshot** alongside the pixels, so pasted art remaps correctly into a destination with a different palette. It survives `Tab` swaps between image lists, which is how you move art between two open IMGs.

**Edit → Add Pasted Colors to Palette** is a toggle. On, colors the destination palette lacks get added rather than approximated.

## The floating paste

`Ctrl+V` drops a **floating selection** — art that hovers above the sprite until you commit it — and automatically enters scale mode.

| Key | Action while floating |
|---|---|
| Drag | Move it |
| `Shift` + drag | Snap to the edges of the underlying content |
| `Ctrl+T` | Free Transform (scale / rotate) |
| `H` / `V` | Flip horizontally / vertically |
| `Ctrl+J` | Duplicate the floating paste |
| `Ctrl+E` | Merge Down — commit in place |
| `L` | Drop to a non-destructive sprite layer |
| `Esc` | Cancel |

While a paste is floating, `H`, `V`, and `L` belong to it — they are not Help, Variant Paint, and Lasso until you commit or cancel.

**Guides.** Dragging shows live magenta guides when the paste centers on the sprite's axis, and edge snapping engages with `Shift` held.

### Free Transform

`Ctrl+T`, or automatic on paste. Drag the handles to resize. Aspect ratio is **locked by default** — the chain icon toggles between locked (proportional) and free. `Enter` commits.

Scale and rotate blend in **RGB and then remap** to the destination palette, rather than sampling index numbers nearest-neighbor. That's why a rotated paste keeps its shading instead of dissolving into unrelated hues.

## Cookie cutter

**Edit → Capture Sprite Cookie Cutter** takes the currently selected sprite's silhouette as a cutter. **Edit → Place Cookie Cutter** then stamps that shape elsewhere.

After a cut, the clipboard holds **the pixels that were removed**, along with that frame's palette snapshot — so what you cut away can be pasted somewhere else and still remap correctly.

## Overlay frames

Two Operations-menu commands promote a selection into its own frame while preserving the source sprite's geometry, anipoints, palette, flags, and alternate-palette metadata:

- **Split Selection to Overlay Frame** — moves the pixels out, clearing them from the source. Participates in pixel undo.
- **Copy Selection to Overlay Frame** — leaves the source intact.

Use these to separate an effect layer from the body it was composited onto.

## Nudging art inside its canvas

After **Paste as New Sprite** or a canvas resize, the arrow keys nudge the artwork within its canvas rather than navigating the image list. `Shift` moves 10 pixels at a time; `Esc` ends the mode.

## Erase Copied Object

**Operations → Erase Copied Object** subtracts a copied object from every frame it was composited into.

The case it was built for: `UMK3FIRE.IMG` holds a clean skeleton in `UMK3SKEL18` and the same skeleton under a flame in `UMK3SKEL4..17`. Getting the flame on its own otherwise means removing the skeleton from fourteen frames by hand.

**Nothing has to line up first.** Each frame is searched for the object by its own pixels — samples from across the object vote on where it must sit, votes weighted toward colors the frame rarely uses, with no single color allowed to cast many (so a large flat region can't outvote everything else). The best-supported placements are scored and the winner walked to its exact position. Anipoints are never consulted, and frames being different sizes doesn't matter. Roughly 1.3 ms per frame.

Only pixels whose palette index matches the object **exactly** are cleared, so whatever was painted over it stays. That's the trick: where the flame covers the skeleton the indices differ, those pixels survive, and the flame comes out whole.

- Scope is marked frames, all frames, or just the selected one. The frame the clipboard came from is skipped by default — it matches itself perfectly and would be wiped clean.
- Every searched frame is listed with its match percentage, where the object was found, and how many pixels would go. Click a row to jump the editor there. Rows are ticked by threshold and can be overridden by hand.
- The whole sweep is **one undo step**.

> **Don't expect high percentages.** Against the real `UMK3FIRE` art, frames that genuinely hold the skeleton score **21–35%** — the flame recolors most of it — while frames that don't hold it sit under 12%. The gap is the signal, which is why the threshold defaults to 20% rather than something more confident-looking.

## Related

- [Pixel Tools](Pixel-Tools) — the painting toolset
- [Sprite Operations](Sprite-Operations) — geometry and bulk edits
- [Keyboard Reference](Keyboard-Reference)
