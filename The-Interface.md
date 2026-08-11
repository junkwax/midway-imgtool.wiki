# The Interface

Everything on screen, and what each part is for.

## Layout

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

Panels are Dear ImGui windows — drag the splitters to resize, and the layout persists in `imgui.ini` next to the executable. Delete that file to reset to defaults.

## Document tabs

Open files appear as tabs across the top. An asterisk marks unsaved changes. Multiple IMGs can be open at once, and several features — World View marked-row playback, the MK2 Dummy Body picker — pull frames from *all* open tabs, not just the active one.

Separately, `Tab` swaps between **image list 1 and image list 2**, the original DOS tool's two-file model. Use it for cross-file copy of sprites and palettes.

## Canvas view tabs

Directly above the canvas, a tinted tab strip picks what the canvas shows. These are view modes, not files — they're colored differently from the document tabs above for exactly that reason.

| Tab | Shows |
|---|---|
| **Image** | The normal sprite editor |
| **World** | [World View](World-View) — sprites on a real playfield, anchored at their anipoints |
| **Anim** | The [sequence and script workspace](Timeline-and-Sequences) for this IMG's embedded SEQSCR data |
| **Link** | The [anipoint link workspace](Animation-Points#the-link-workspace) — drag a feature on one sprite to the matching feature on another |

On the **Image** tab only, a trailing **BG:** button cycles the backdrop drawn behind transparent pixels: Checker, Pink, Green, Blue. A flat key makes stray fringe pixels obvious, which is the point — digitized MK-era art is full of blue-screen spill.

## The canvas

The current sprite, drawn at the current zoom.

| Input | Action |
|---|---|
| Mouse wheel | Scroll vertically |
| `Ctrl` + wheel | Zoom from canvas center |
| Middle-drag | Pan |
| `Space` + left-drag | Pan (hand tool) |
| Right-click | Eyedrop, in any tool mode |
| `Shift` + left-click | Flood fill, when no select tool is active |
| Left-drag from a blank area | Starts a marquee selection |

Opened sprites get small clockwise/counterclockwise **rotate buttons** in the canvas's top-right corner.

Overlays drawn on the canvas, each toggleable under **View**:

- **Anim Points** — white crosshair for the primary anipoint, cyan for the secondary with a yellow line joining them
- **Hitboxes** — the IMG-embedded collision box
- **Anipoint Warnings** — flags anchors that look wrong
- **Mirror Preview** — Off, Ghost (both placements), or Flipped only, using either the `ani2` multipart convention (`w - x`) or `ganiof` single-part (`w - 1 - x`)
- **DMA Compression** — visualize the hardware's leading/trailing zero-run encoding
- **World Reference Figure** — a standing-fighter silhouette at the shared anchor, flippable to check both facings

## Properties panel

The right-hand panel is tabbed.

**Sprite** — name, dimensions, palette assignment, animation point fields (X1/Y1 primary; X2/Y2/Z2 secondary), hitbox sliders, and the **Anipts Tools** group. Also holds per-sprite geometry actions like resize, canvas size, and trim.

**Animation** — the embedded SEQSCR editor: expandable **Sequences** and **Scripts** lists, in-place record editing, and the controls that append marked or selected sprites as frames. Covered in [Timeline & Sequences](Timeline-and-Sequences).

**Assets** — asset browsing for the open document.

## Image list

Every sprite in the file. `*` marks a sprite.

- **Click** selects, **`Space`** marks
- **Drag a row onto another** to move it there; `Alt+PgUp` / `Alt+PgDn` nudge one step
- **Right-click** for a context menu: mark, rename, duplicate, resize, canvas size, auto-chop, transform, trim bounds, delete, delete marked, build TGA, set palette
- **Sort** by original order, name, or size, ascending or descending — sorting is a view, it does not reorder the file
- **Subframe folders** — sprites named like `BASE1A`, `BASE1B`, `BASE1C` collapse into a visual folder. This is presentation only; no hierarchy is written back into the IMG.

The context menu also carries **Marking**, **Clipboard**, and **Bulk Operations** submenus for list-wide work.

## Palette list

The palettes in this IMG. Click one to assign it to the active sprite. Palettes carry their own mark flags, with Mark All / Clear Marks / Invert Marks under the **Palette** menu, used by merge operations.

## Palette bar

256 swatches for the current palette along the bottom. Click to pick the paint color. `Ctrl`/`Shift`-click multi-selects swatches, which scopes the HSL sliders and drives the locate-on-canvas dimming. See [Palettes](Palettes).

## Timeline

The bottom strip: Play/Stop, scrubbable frame thumbnails, drag-to-reorder, an FPS slider, ping-pong playback, and onion-skin ghosting. `K` toggles playback. See [Timeline & Sequences](Timeline-and-Sequences).

> The timeline's order is a **preview** order. It is not written into the IMG's SEQSCR data — use the **Anim** tab for that.

## Menus at a glance

| Menu | Contains |
|---|---|
| **File** | New, Open, Open Recent, Save, Append, Open LOD, Import, Export, Quit |
| **Edit** | Undo/redo, clipboard, selection, free transform, merge down, cookie cutter, rename/delete/duplicate, trim bounds |
| **Image** | Marking, jump to marked, reorder, point table, switch image list, clear extra data |
| **Operations** | Bulk and generative work: chop, body split, resize, gradients, strokes, defringe, artifact cleanup, anipoint batch ops, restore, bulk rename/delete |
| **Palette** | Add, duplicate, merge, clean up, group, downscale, histogram, import/export, marking |
| **View** | Zoom, overlays, mirror preview, World View, workspaces, marked-row playback |
| **Tools** | [Verify LOAD2 Packing](LOAD2-Verification), [MK2 Hitboxes](MK2-Tools), [MK2 Fatality Lab](MK2-Tools#fatality-lab), [ASM Animation Viewer](MK2-Tools#asm-animation-viewer) |
| **Help** | Show Help (`h`), Debug Info (`F9`), About |

## Status and messages

Operations report results in a status message near the canvas — pixel counts changed, sprites affected, why something was refused. When a tool declines to act ("Variant paint needs an opaque target color"), that line is where the reason appears.
