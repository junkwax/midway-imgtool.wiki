# File Formats

## Support matrix

| Format | Load | Save | Notes |
|---|---|---|---|
| **IMG** | Yes | Yes | Primary format. Pre-2.x files auto-converted on open. |
| **TGA** | Yes | Yes | 8-bit color-mapped Truevision Targa, bottom-up pixel order. |
| **LBM** | Yes | Yes | IFF/ILBM. CMAP + BODY with RLE decompression. |
| **PNG** | Yes | Yes | Median-cut quantization on import; RGBA on export. |
| **GIF** | Yes | Yes* | Import one or all frames; export via the timeline. |
| **PAL / ACT** | Yes | Yes | Raw Midway palette data and Adobe color tables. |
| **LOD** | Yes | — | Manifest describing an IMG build. |

\* GIF export is animated-GIF-from-timeline, not a general GIF writer.

---

## IMG — Image Library

Binary, little-endian, packed structs.

```
LIB_HDR        28 bytes    imgcnt, palcnt, version (0x634+)
IMAGE records  50 bytes    name[16], flags, anix/y, w, h, palnum
PALETTE recs   26 bytes    name[10], flags, bitspix, numc
BLOB                       raw pixel data + packed palettes
```

- **Pixel stride** is `(w + 3) & ~3` — rows are padded to a 4-byte boundary
- **Palettes** are 15-bit packed RGB, **2 bytes per color** (not 3-byte triplets)
- **Index 0 is transparent**
- **Max sprite size** 640×400
- **Max 2000** images and 2000 palettes per file
- Files with version `< 0x500` (pre-2.x) are **converted automatically on open**

Some IMGs additionally embed a **SEQSCR/ENTRY** blob holding animation sequences and scripts. See [Timeline & Sequences](Timeline-and-Sequences).

### What an IMG does *not* carry

This trips people up regularly:

| Data | Actually lives in |
|---|---|
| Sprite flags used by the game | The IRW or `.TBL` produced from the IMG |
| ROM addresses (SAG) | Assigned by LOAD2 at pack time |
| MK2 collision boxes | `MKSTK.ASM` in the game source — see [MK2 Tools](MK2-Tools) |
| MK2 fatality definitions | `MOVES.ASM`, `scom_*` tables, `MK*.ASM` |

The IMG holds image data, palettes, animation points, and an embedded hitbox — that's the extent of it.

---

## TGA

8-bit color-mapped Truevision Targa, bottom-up by default. Loads as a new image plus palette; saves the current image with its palette.

---

## LBM

IFF/ILBM chunk format. `CMAP` supplies the palette, `BODY` the bitmap, with RLE-compressed bodies supported.

**Save Marked LBM** writes the marked set.

---

## PNG

Handled via `stb_image`.

- **Import** quantizes to the nearest 15-bit palette color. Median-cut in 15-bit RGB space, then nearest-color mapping per pixel.
- **Import (Match to Active Palette)** skips quantization entirely.
- **Export** writes RGBA, with transparency for color 0.

---

## LOD

A manifest describing how an IMG is assembled. Referenced files resolve through the `IMGDIR` environment variable, or an explicit override directory (`--override-dir`, `/O`).

The `PPP>` directive in a LOD supplies the bits-per-pixel value the [LOAD2 verifier](LOAD2-Verification) needs — `MK2MIL.LOD` uses 6.

---

## Williams DMA #2

The hardware that MK/NBA-era games used to blit sprites, and the reason several IMG constraints exist. The full original document — *"THE BRAND SPANKING NEW DMA (#2)"*, Keep Enterprises, January 1992, Rev 1.5 — **ships inside the app**: press **`h`** and scroll to the DMA2 section. That embedded copy is the one you can rely on; the `DMA.txt` / `DMA2.txt` files are local reference material and are not tracked in the repository.

The parts that matter when editing sprites:

**Variable pixel size.** The DMA processes 1- to 8-bit pixels stored serially in image memory. This is what `--bpp` selects on [IRW export](Import-and-Export#irw).

**Compression of leading and trailing zeros.** To save image space, leading and trailing zero pixels are run-length encoded. The first byte of each compressed line holds the trailing-zero count in its upper nibble and the leading-zero count in its lower nibble, with `TMx`/`LMx` control bits multiplying those values by 1, 2, 4, or 8.

> **This is the mechanism behind zero-shape drift.** Editing pixels at the left or right edge of a row changes that row's encoded counts, which changes the packed size, which moves every following sprite's ROM address. See [LOAD2 Verification](LOAD2-Verification). **View → DMA Compression** visualizes it on the canvas.

**Control register (Register 1) layout:**

```
|DGO|  PIX SIZE |TM1|TM0|LM1|LM0|CMP|CLP|VFL|HFL|   PIXEL OPS   |
```

| Field | Bits | Meaning |
|---|---|---|
| `DGO` | 15 | DMA go / halt |
| `PIX` | 14–12 | Pixel size (0 = 8 bits) |
| `TM1`/`TM0` | 11–10 | Trailing-pixel multiplier |
| `LM1`/`LM0` | 9–8 | Leading-pixel multiplier |
| `CMP` | 7 | Compress mode |
| `CLP` | 6 | Clip on, using the U/D/L/R method |
| `VFL` | 5 | Vertical flip (about the X axis) |
| `HFL` | 4 | Horizontal flip (about the Y axis) |
| `OPS` | 3–0 | Pixel constant / substitution ops |

**In compression mode, scaling and clipping are both inhibited.** That constraint is why some sprite sets can't be scaled in hardware and have to ship pre-scaled.

The hardware flip bits are also why the [mirroring conventions](Animation-Points#mirroring) matter — `ani2` uses `w - x`, `ganiof` uses `w - 1 - x`, and the off-by-one is visible in game.

---

## Related

- [Import & Export](Import-and-Export) — moving data between these formats
- [LOAD2 Verification](LOAD2-Verification) — what breaks when geometry changes
- [Palettes](Palettes) — the 15-bit color model
