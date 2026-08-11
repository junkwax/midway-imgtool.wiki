# Palettes

An IMG holds one or more palettes; each sprite points at one of them. Editing a palette recolors every sprite assigned to it — which is either exactly what you want or a nasty surprise, so check the assignment first.

## How palettes are stored

- **256 colors** maximum per palette
- Each color is **15-bit RGB packed into 2 bytes** — 5 bits per channel, not 3-byte RGB triplets
- **Index 0 is transparent** and is not drawn
- Palette records carry a name (10 chars), flags, bits-per-pixel, and a color count

That 15-bit depth is why imported PNG colors shift slightly: 8-bit-per-channel source has to land on a 5-bit-per-channel grid.

## Assigning palettes

Click a palette in the palette list to assign it to the active sprite. With **no paint tool active**:

| Key | Action |
|---|---|
| `]` | Set palette for the **current** sprite |
| `[` | Set palette for all **marked** sprites |

While Pencil or Variant Paint is active, `[` and `]` resize the brush instead. Press the tool's key again to release them.

## Editing colors

Click a swatch in the bottom palette bar to select it — that's also the paint color. The color editor gives 15-bit RGB control.

### HSL sliders

Hue, saturation, and lightness with live preview. The sliders are **scoped**: with swatches multi-selected they affect only those; with nothing selected they affect the whole palette. This is how you shift a costume's hue without dragging the whole sprite's shading with it.

### Locate on canvas

`Ctrl`/`Shift`-click to multi-select swatches. Every pixel that is **not** one of the selected colors dims on the canvas, so you can see at a glance where a color actually lives. Invaluable when a palette has six near-identical browns and you need to know which one the boot uses.

## Palette menu

### Creating

| Command | Does |
|---|---|
| **Add Palette** | Append a new empty palette |
| **Duplicate Palette** | Copy the selected palette |
| **Clean Copy Palette** | Create a cleaned-up copy, leaving the original alone |
| **Rename Palette** (`Shift+R`) | Rename |
| **Delete Palette** (`Del`) | Remove, when the palette list is focused |

### Merging

| Command | Does |
|---|---|
| **Merge Marked into Selected** (`*`) | Fold marked palettes into the selected one |
| **Preview Merge Marked into Selected** | See the result before committing |
| **Merge Duplicate Palettes** | Collapse palettes that are byte-identical |
| **Inherit Colors from Marked** | Pull colors into the selected palette from the marked set |

`*` is typed as `Shift+8` on a US layout, but the binding reads the actual typed character, so it works on non-US keyboards too.

Palettes have their own mark flags — **Mark All**, **Clear Marks**, and **Invert Marks** live at the bottom of the Palette menu.

### Cleaning up

| Command | Does |
|---|---|
| **Clean Up Palette** | Drop colors nothing uses |
| **Group Like Colors** | Reorder so similar colors sit together |
| **Downscale Palette…** | Reduce the color count |
| **Single-Color Shading…** | Build a shading ramp from one color |
| **Copy #0 to Opaque Slot** | Duplicate the transparent color into a paintable slot, so you can draw the background color as real pixels |
| **Show Histogram** | Per-color usage counts across the file |

Run the histogram before downscaling — it tells you which colors are load-bearing.

## Copying palettes between files

The palette clipboard persists across file loads. Copy a palette out of one IMG, open another, paste it in. Combined with `Tab` (swap between image lists 1 and 2), this is the standard way to unify palettes across a character's files.

## Import and export

**Palette → Import Palette… / Export Palette…**, also under File → Import/Export.

| Format | Notes |
|---|---|
| Raw Midway `.PAL` | 2 bytes per color, 15-bit packed |
| Adobe `.ACT` | RGB color table |

## Palettes and PNG import

Importing a PNG has two modes:

- **Import PNG…** — median-cut quantization in 15-bit RGB space, then every pixel mapped to its nearest color. Creates a palette.
- **Import PNG (Match to Active Palette)…** — skips quantization entirely and maps onto the palette you already have.

Use match mode whenever the art has to stay compatible with an existing character palette. See [Import & Export](Import-and-Export).

## Variant palettes

**Variant Paint** (`V`) edits how a sprite looks under its *current* palette while preserving the original color in every other palette, via automatically created shadow slots. That's the tool for "make this costume red in palette 3 only". See [Pixel Tools](Pixel-Tools#variant-paint--v).

## Undo

Palette operations join pixels, anipoints, and hitboxes in the shared 32-level undo history — `Ctrl+Z` backs out a merge or an HSL shift.

Opening another file with unsaved palette edits prompts first, precisely because hue work is easy to lose.
