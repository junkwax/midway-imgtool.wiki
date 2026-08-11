# Pixel Tools

Every painting tool, what it does, and when to reach for it.

## The indexed-color rule

Sprites are **8-bit palette indices**, not RGB pixels. **Index 0 is transparent** everywhere in the app.

This matters for the retouch tools. Blur, smudge, and content-aware erase all work the same way: read the indices, resolve them to the palette's 15-bit colors, do the arithmetic **in color space**, then map the result back to the nearest available index. Averaging index *numbers* would land on whatever color happens to occupy the slot in between — in a hand-authored MK2 palette that is usually an unrelated hue.

Blur and smudge neither read index 0 as a color nor write over it, so a stroke near an edge softens the art without bleeding the silhouette outward or eating into it. Content-aware erase is the deliberate exception: writing transparency is its whole purpose.

## Selecting a tool

Click the toolbar, or use a key. Pressing a tool's key again toggles back to no tool.

| Key | Tool |
|---|---|
| `P` | Pencil |
| `G` | Paint Bucket |
| `V` | Variant Paint |
| `R` | Marquee |
| `W` | Magic Wand |
| `L` | Lasso |
| `I` | Eyedropper |
| `E` | Smart Eraser |
| `C` | Clone Stamp |
| — | Smart Remap, Blur, Smudge, Content-Aware Erase (toolbar only) |

`L` and `V` are suppressed while a floating paste is active — there they mean "drop paste to layer" and "flip vertically". See [Selections & Clipboard](Selections-and-Clipboard).

Deactivating a selection tool also clears the active selection.

---

## Painting

### Pencil — `P`

Paints the current swatch. `[` and `]` shrink and grow the brush radius, 1 to 16 pixels.

While Pencil (or Variant Paint) is active, `[` and `]` are **brush keys**. With no paint tool active they are **palette keys** instead — set palette for marked / for current image. This is the single most common source of "why did my palette change?".

### Paint Bucket — `G`

Fills the clicked color with the current swatch. Tolerance is measured on **palette indices**, and you choose contiguous flood or global replace.

`Shift` + left-click does a one-off flood fill without switching tools, as long as no selection tool is active.

### Variant Paint — `V`

Paints the current image's palette *appearance* while preserving the original color in every **other** palette, by automatically creating shadow slots.

Use it when several palettes share one sprite's pixel data — recoloring a costume for one variant without disturbing the others. It only works over opaque pixels and needs an opaque target color; the status line tells you when it doesn't have one. `[` and `]` size its brush like Pencil's.

The same logic applies to an existing selection via **Operations → Apply Variant Paint to Selection**, or from palette properties.

### Eyedropper — `I`

Picks the color under the cursor. **Right-click on the canvas eyedrops in any tool mode**, which is usually faster than switching.

---

## Retouching

### Smart Eraser

A chroma-key remove with a tolerance slider and an optional **defringe** pass that averages the 1-pixel halo around the removed area. Built for the blue/green-screen spill on digitized actors — the MK-era sprite libraries are full of it.

Pair it with the **BG:** backdrop button on the canvas tab strip: switch to a flat pink or green key and leftover fringe pixels stop hiding against the checkerboard.

### Clone Stamp

`Alt`+click sets the source anchor, then paint to copy from there. Round-disc brush with a radius slider, a cyan crosshair marking the source, and a white ring at the cursor. The source anchor does not leak across image switches.

### Smart Remap

Paint over a color to swap it for the currently selected index. Honors a tolerance slider, and the target color resets when you release the mouse — so each stroke re-picks whatever you started on.

For the same job across many sprites, use **Operations → Remap Similar Regions to Current Swatch**.

### Blur

Softens a disc of pixels by averaging each with its neighbors. `radius` is in pixels — 1 is a no-op. `strength` is 0–100 and blends the blurred color back toward the original, so repeated passes build up gradually instead of flattening the area in one click.

### Smudge

Drags paint the way a finger pulls wet paint. Each pixel under the brush takes a weighted mix of its own color and the color at the same offset from the previous brush position; `strength` 0–100 sets how much is carried.

### Content-Aware Erase

Erases a disc and heals it from its surroundings — color diffuses inward from the ring just outside the erased area, so a patch of texture closes over instead of punching a transparent hole. `passes` controls how far color is carried inward.

Pixels whose neighborhood is entirely transparent become transparent, so erasing at the edge of a sprite still trims the silhouette rather than smearing it outward. The marquee offers a rectangular form of the same operation.

---

## Selection tools

Covered in depth in [Selections & Clipboard](Selections-and-Clipboard).

- **Marquee** (`R`) — rectangular selection; also the entry point for rectangular content-aware erase
- **Magic Wand** (`W`) — tolerance slider plus a contiguous/global toggle; `Ctrl`-click adds to the selection
- **Lasso** (`L`) — freehand polygon; release to get a mask-aware pixel selection that copy and paste honor

Dragging from a transparent area of the canvas starts a marquee even with no tool selected.

---

## Undo

`Ctrl+Z` / `Ctrl+Y`, **32 levels deep**, covering pixel strokes, animation point moves, hitbox edits, and palette operations in one shared history.

Bulk operations are recorded as a **single** undo step — an Erase Copied Object sweep across fourteen frames undoes in one press.

---

## Related

- [Selections & Clipboard](Selections-and-Clipboard) — floating paste, free transform, cookie cutter, layers
- [Sprite Operations](Sprite-Operations) — gradients, strokes, defringe, artifact cleanup, bulk work
- [Palettes](Palettes) — picking, editing, and scoping colors
