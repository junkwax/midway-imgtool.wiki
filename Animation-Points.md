# Animation Points

Animation points ("anipoints") are the anchors that make a sequence of frames read as one moving figure instead of a jittering pile of drawings. This is the most important concept in the tool, and the easiest to get subtly wrong.

## Frame origin

The origin of an IMG frame is **local pixel coordinate (0,0)** — the top-left corner of its rectangular pixel buffer. Transparent padding is part of that rectangle. X increases right, Y increases down.

The origin is **not** the top-left opaque pixel, unless the artwork happens to touch both edges.

This is why trimming or resizing a frame shifts its alignment: the buffer changed, so the origin moved relative to the art.

## Primary animation point (AX/AY)

AX/AY is a **signed offset measured from the frame origin**. The white crosshair draws at local coordinate (AX, AY), so it can legitimately appear *outside* the rectangle — `AY = -14` places the anchor 14 pixels above the frame origin.

When the game or editor places a frame at world anchor (WX, WY):

```
frame top-left       = (WX - AX, WY - AY)
local pixel (x, y)   → (WX + x - AX, WY + y - AY)
```

**Consecutive frames look stable when AX/AY identifies the same physical feature in every drawing** — the feet, the body center, a hand, a weapon pivot. Pick the feature that shouldn't move, and put the anchor on it in every frame.

### Editing the primary point

- Drag the white crosshair on the canvas
- Type into **X1 / Y1** under **Sprite → Anipts Tools**
- Use [World View](World-View) and step frames with `Left` / `Right`
- Batch: **Operations → Set Marked Anipoints to X/Y…** or **Align Marked Anipoints to Selected**

### The group X/Y dialog

**Set Marked Anipoints to X/Y…** can change either axis independently. The **first marked frame is the reference**, and the anchor mode decides how the rest follow:

| Mode | Effect on other frames |
|---|---|
| **Left / Top** | Preserves the entered coordinate exactly |
| **Center** | Adds half of each frame's size difference |
| **Right / Bottom** | Adds the full size difference, so the anchor keeps the same distance from that edge |

Right/Bottom is the one you want when frames grow off the far edge — a punch extending forward keeps its back foot planted.

**Shift Anipoints by dX/dY…** moves the whole marked set by a constant offset.

## Secondary animation point (AX2/AY2/AZ2)

A second anchor **inside the same frame**. It does *not* link one frame to the next.

An active secondary point draws **cyan**, with a **yellow line** to the primary.

`-1 / -1 / -1` — stored as `FFFF/FFFF/FFFF` — means **unused**. **Clear 2nd Point** restores that sentinel. Note that `0 / 0 / 0` is *not* unused: it's an active point sitting at the frame origin.

## Mirroring

**Operations → Mirror Marked Anipoints to Reverse** flips anchors for a reversed facing.

Two conventions exist, selectable under **View → Mirror Preview**, because MK-era code used both:

| Convention | Formula | Applies to |
|---|---|---|
| `ani2` | `w - x` | Multipart sprites |
| `ganiof` | `w - 1 - x` | Single-part sprites |

The one-pixel difference is real and visible in game. Preview modes are **Off**, **Ghost** (draws both placements), and **Flipped only**. Ghost mode is the fastest way to see which convention a given file was authored against.

## Anipoint warnings

**View → Anipoint Warnings** flags anchors that look wrong — the cheapest sanity check after a batch operation or a bulk trim.

In [World View](World-View), sprite bounds are color-coded: **green** inside the 400×254 safe area, **yellow** clipped in X, **red** vertically out of range or badly anchored.

## The Link workspace

The **Link** canvas tab gives a direct way to register two frames:

**Drag from a feature on one World View sprite to the matching feature on another.** On release, the target sprite's anipoint moves so the two points meet.

That is the whole interaction — no numeric entry, no guessing. Use it when a frame is visibly off and you can see exactly which knuckle should line up with which.

## Onion skin

With onion mode on, the previous frame's anipoint draws as a **dim gray crosshair** underneath the active one, matching the original DOS tool's behavior. Combined with `Ctrl`-clicked paired timeline frames, this is the standard way to compare adjacent poses.

Dragging a paired sprite adjusts its anipoint directly.

## Connecting frames — two different jobs

People conflate these, and the tool treats them separately.

**1. Visual alignment.** Putting matching physical features at a common world anchor. Mark the frames and set or align AX/AY, or enable World View and step `Left`/`Right`. Onion skin and paired frames help compare poses.

**2. Playback / runtime order.** **Anipoints do not create a frame-to-frame link.** Embedded IMG relationships live in the **SEQSCR/ENTRY** blob — a Sequence is an ordered list of sprite indices, and a Script is a higher-level ordered list that calls Sequences. External MK2 game ASM may also define runtime animation.

Consequences worth internalizing:

- Changing AX/AY does **not** alter SEQSCR animation order.
- The bottom Animation Timeline is a **preview** — its order is not written into SEQSCR.

See [Timeline & Sequences](Timeline-and-Sequences) for editing the real thing.

## Auto Anipts

In World View, with a paired frame locked, **Auto Anipts** aligns a sequence by sprite sizes — a fast first pass before hand-correcting. Lock **Back**/**Front** to protect a frame you've already got right.

## Related

- [World View](World-View) — align frames on a real playfield
- [Timeline & Sequences](Timeline-and-Sequences) — the data that actually drives playback
- [Sprite Operations](Sprite-Operations#anipoint-batch-operations) — batch anipoint commands
