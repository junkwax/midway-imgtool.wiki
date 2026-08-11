# Sprite Operations

Geometry, generative effects, cleanup, and bulk work — mostly the **Operations** menu, plus the sprite half of **Edit** and **Image**.

Most bulk commands act on **marked** sprites (`Space` to mark, `M` to mark all, `m` to clear). Several fall back to the selected sprite when nothing is marked.

## Managing sprites

| Command | Key | Notes |
|---|---|---|
| Rename Image | `Ctrl+R` | |
| Duplicate | `Ctrl+J` | |
| Delete Image | `Del` / `Shift+Del` | `Del` only when the image list is focused and no selection is up |
| Move Up / Down | `Alt+PgUp` / `Alt+PgDn` | Or drag a row onto another |
| Mark / Unmark | `Space` | |
| Switch Image List | `Tab` | Between lists 1 and 2 |
| Add/Del Point Table | `Ctrl+P` | Attach or remove the anipoint table |
| Set ID from 2nd List | — | Take identity from the other list |
| Clear Extra Data | — | Strip auxiliary per-sprite data |

**Jump to Prev/Next Marked** (Image menu) walks the marked set without hunting through the list.

## Geometry

### Resize Sprite…

Rescales the artwork. **Bulk Resize Marked…** applies the same across the marked set.

### Canvas Size…

Changes the canvas without rescaling the art. Afterward the **arrow keys nudge the art inside the canvas** (`Shift` = 10 px, `Esc` exits) so you can reposition without repainting.

### Trim Transparent Bounds / Crop Selected to Content

Shrinks the canvas to the artwork's actual extent. **Bulk Trim Marked to Content** does the marked set at once.

Trimming changes where the frame origin sits relative to the art, which moves the anipoint relationship — re-check alignment afterward in [World View](World-View).

### Transform Selected

Rotate and flip the selected sprite. Small clockwise/counterclockwise rotate buttons also sit in the canvas's top-right corner.

### Least-Squares Reduce — `;`

Size reduction on marked sprites using a least-squares fit rather than naive decimation.

## Splitting sprites

### Break into Subframes… (Auto-Chop)

Slices marked sprites — or the selected one when none are marked — into Midway-style **A/B/C pieces** on a hardware grid, trimming transparent borders and **recalculating ANIX/ANIY** so the pieces align in-game.

A preview overlays the generated split on the sprite before it commits. Defaults favor a taller horizontal subframe layout.

Resulting names like `BASE1A`, `BASE1B`, `BASE1C` collapse into a visual folder in the image list. That grouping is presentation only — no hierarchy is written into the IMG.

### Split Body Parts…

Detects **head, arms, torso, and legs** from a sprite's silhouette — narrowest rows locate the neck and waist, the dense central column run locates the torso core — then shows them as **draggable, resizable boxes** over the sprite so you can correct a bad guess before committing.

Splitting creates one child IMG per part with the parent's anipoint rebased into each, and optionally trims each part to its own pixels and erases the cut regions from the original.

## Generative effects

| Command | Does |
|---|---|
| **Opacity Gradient…** | Fade across the sprite |
| **Indexed Color Gradient…** | Gradient expressed in palette indices |
| **3-Tone Inner Stroke…** | Three-tone stroke inside the silhouette |

## Cleanup

| Command | Does |
|---|---|
| **Defringe Marked Edges** | Average away the 1-px halo left by chroma-keying |
| **Clean Sprite Artifacts…** | Remove stray compression and compositing debris |
| **Remove Hard Stroke (1-2px)** | Strip a hard outline |
| **Strip Edge** / **Strip Edge Low** / **Strip Edge (Selected Color)** | Peel edge pixels at differing aggressiveness, optionally only a chosen color |
| **Dither Replace** | Replace dithered regions using the selected color |

Turn the canvas backdrop to a flat key (**BG:** button) before judging fringe work — leftover pixels are invisible against the checkerboard.

## Color operations across sprites

| Command | Does |
|---|---|
| **Match All Sprites to Marked Source Colors** | Bring the file into line with a reference set |
| **Apply Variant Paint to Selection** | Apply [variant](Pixel-Tools#variant-paint--v) logic to the current selection |
| **Remap Similar Regions to Current Swatch** | Push a remap across matching sprites |
| **Apply Marked Likeness to Selected** | Transfer the marked set's appearance onto the selected sprite |

## Restoring pixel data

For recovering censored, damaged, or over-edited frames from a known-good parent.

| Command | Mode |
|---|---|
| **Restore from Selected (pixel-diff)** | Diff against the selected sprite |
| **Bulk Restore from Source (overwrite)** | Replace outright |
| **Bulk Restore via Regex…** | Choose targets by name pattern |

Reconstruct-from-parent repaints censored interior pixels using the master frame as ground truth. Regex mode is how you hit "every `LEGxx` frame" without ticking sixty boxes.

## Anipoint batch operations

These live in Operations but belong to [Animation Points](Animation-Points):

- **Align Marked Anipoints to Selected**
- **Set Marked Anipoints to X/Y…**
- **Shift Anipoints by dX/dY…**
- **Mirror Marked Anipoints to Reverse**

## Bulk rename and delete

- **Rename Marked** — sequential renaming with optional tailing of existing names
- **Delete Marked**
- **Set Palette for Marked** (`[`)

## Undo

Bulk operations record as a **single** undo step, so a sweep across dozens of frames backs out with one `Ctrl+Z`. History is 32 levels, shared with pixels, anipoints, hitboxes, and palettes.
