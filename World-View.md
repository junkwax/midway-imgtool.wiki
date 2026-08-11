# World View

A fixed playfield canvas — **400×254** by default — with each sprite drawn anchored at its animation point, the way the game would place it. This is where you check that a sequence actually reads as a moving figure, and where you fix the frames that don't.

Open it from the **World** canvas tab or **View → World View**.

## Why it exists

On the Image canvas, every frame is centered in its own box, so a badly anchored frame looks fine. In World View the frames sit at their real world positions, and a wrong anipoint is immediately obvious as a limb that jumps.

## Guides and bounds

**TV-safe guides** draw the playfield: **green** is `0..399 × 0..253`.

Sprite bounds are color-coded:

| Color | Meaning |
|---|---|
| **Green** | Inside the 400×254 safe area |
| **Yellow** | Clipped in X |
| **Red** | Vertically out of range, or badly anchored |

**Borders** toggles all sprite bounds at once; the **eye** icon hides an individual row while you test others.

**World Reference Figure** draws a standing fighter at the shared anchor, flippable so both facings can be checked. It's the fastest way to judge whether a pose sits at the right height.

## Playback

| Control | Action |
|---|---|
| `Left` / `Right` | Step the active slot, loading each frame's real IMG anipoints |
| **World Left / Right** | Pause and scrub **all** marked-row sequences together |
| **Pause / Refresh** | On-canvas, next to the per-frame delay thumbnails |
| **Jump to tick** | Go straight to an exact tick; pauses playback |

**Ticks are the unit**, not FPS. "Hold every frame this many ticks" is the number you write for in-game timing.

## Rows and slots

A **row** (or slot) is one animation lane. Up to **ten IMG rows** play together via **Marked Row Playback**, pulling from all open document tabs — so a fatality with a separate body, torso, and effect can be assembled from several files at once.

Per-slot controls:

| Control | Does |
|---|---|
| **Z** | Draw priority for the whole slot — higher draws on top |
| **Hold on final entry** | Stop on the last frame instead of looping |
| **Ping Pong extra ticks** | Chain waits before the slot reverses |
| **Tick stop** | Freeze this slot at a given global preview tick; `0` disables |
| **Copy row to new slot** | Duplicate the whole row into a new editable slot |
| **Split Row** | Move the selected sequence entry onward into a new row |
| **Mirror** | Flip the row |
| **Eye** | Hide this row while testing others |

Per-entry controls:

| Control | Does |
|---|---|
| **Show@ / Hide@** | Appear or disappear at a global preview tick; `0` disables |
| **vX / vY** | Per-entry velocity |
| **Second copy** | Draw this entry's sprite a second time in the same frame, with its own Z |
| **Delayed reverse pass** | Linked copies retract in the opposite order |

The base anchor is `(X, 20)`, and each entry then offsets by its own **dX/dY**.

## Auto Y

Bulk-applies **Show@/Hide@** together with per-entry **vX/vY**, running until a Y line is crossed.

**Apply From Entry** applies motion from the selected entry onward. Downward motion hides when the sprite's **bottom** passes Y; upward motion hides when the **top** passes Y. A fallback visible-tick count covers the case where vY is 0 or no Y breach can be computed. **Clear** removes vX/vY from an entry through the end of the row.

This is what turns "these frames exist" into "this body falls and lands".

## Chop at Waterline

An **absolute world Y** at which a composite hands off to fine subframes: once the composite's bottom crosses the line, each fine piece takes over and hides individually as its own bottom crosses it.

**Capture** takes the sprite currently selected in the editor as the fine-subframe source; its children are found the same way the Subframes list finds them.

## Dummy Body

Adds the stock fatality decap body as its own editable sync lane, using `*DECAP1-7` frames from open tabs. You can also assign the body from a selected `*DECAP` frame, `*DECAPLEG` piece, or `*DECAPTORSO` piece.

Use it to time an effect against the standard body fall without rebuilding that fall yourself.

## Auto Anipts

With a paired frame locked, aligns the sequence by sprite sizes. Lock **Back** or **Front** to protect a frame you've already corrected. Treat it as a first pass — then fix the rest by hand or with the [Link workspace](Animation-Points#the-link-workspace).

## ASM export

**Copy ASM** / **Load ASM** move animation tables in and out as assembly text. The export copies **one animation table per marked tab, plus aligned local-anipoint tables**.

Remember that a SEQSCR entry cannot name a sprite outside its own file — cross-file rows are **preview and ASM export only**.

## Exporting images

- **File → Export → World View PNG (Current Tick)…**
- **File → Export → World View PNG Sequence…**

Both require World View to be live.

## Related

- [Animation Points](Animation-Points) — the anchors World View exposes
- [Timeline & Sequences](Timeline-and-Sequences) — the underlying SEQSCR records
- [MK2 Tools](MK2-Tools) — strike tables, fatalities, ASM animation
