# LOAD2 Verification

**Tools → Verify LOAD2 Packing**, or `imgtool-cli --verify-load2`.

## The problem it solves

LOAD2 is the tool that packs an IMG into the game's IRW/ROM layout. When it does, it computes a **destbits** value per sprite and assigns each sprite a ROM address (**SAG**).

Those addresses are **sequential**. If your edit changes the packed size of one sprite, every sprite after it shifts — and the game reads the wrong data at the wrong address. The IMG still loads fine in the editor, the sprite still looks right on your canvas, and the game shows garbage.

The verifier compares each image against its **baseline snapshot** and reports edits that would move destbits.

## The three failure modes

Each of these shifts destbits for the affected image and misaligns every following image's SAG.

### 1. Width / height drift

**Any** change to `w` or `h` shifts the uncompressed size.

Caused by: Resize Sprite, Canvas Size, Trim Transparent Bounds, Crop to Content, Break into Subframes, Split Body Parts, Least-Squares Reduce, bulk trim.

### 2. Palette color count over the limit

When a palette's `numc` exceeds what the configured bits-per-pixel allows, LOAD2 falls back — producing a **silent bpp jump**.

Caused by: adding colors, merging palettes, importing a PNG that quantizes to more colors than the target depth carries.

### 3. Zero-shape drift

The subtle one. LOAD2's `zcom_analysis` encodes each row's **leading and trailing zero-pixel counts**. Change those counts and it emits different destbits — even when width and height are untouched.

Caused by: painting into previously transparent pixels at a row's edge, erasing pixels at a row's edge, defringing, smart-erasing, content-aware erase near the silhouette.

**This is why the checker exists.** A one-pixel highlight added to the outer edge of a shoulder changes nothing you can see and breaks every sprite after it in the ROM.

The rules mirrored here come from LOAD2's own `load2.c` and `zcom.c`. Those
sources are reference material and are **not** in the repository — `doc/` is
gitignored, so the paths cited in the code comments will not exist in a fresh
clone.

## Reading the report

Issues carry a severity:

| Severity | Meaning |
|---|---|
| **OK** | No packing impact |
| **Warn** | Worth a look; does not break SAG alignment on its own |
| **Break** | Will misalign SAGs |

The report also counts images checked and images with **no baseline** — a sprite with no baseline snapshot can't be compared, so it is neither cleared nor blamed.

Each break shows a **per-row drift visualization** on the sprite, so you can see exactly which rows changed shape.

## Settings

| Setting | Meaning |
|---|---|
| **PPP** | Bits-per-pixel from the LOD's `PPP>` directive — **6 for `MK2MIL.LOD`**. Pass 0 for auto, which uses the palette's `bitspix`. |
| **Limit scales to 3** | Enforces the `/3` limit — no eighth scales. |

Getting PPP right matters: verifying at the wrong depth either invents palette-overflow breaks or hides real ones.

## The pre-save hook

The check also runs **before save**. If breaking issues are found, a summary appears in the status message.

> **The save proceeds either way.** This is advisory, not a block. If you see the warning and save anyway, you have a broken pack and the tool will not stop you.

## Command line

```bash
imgtool-cli --verify-load2 MK2MIL.IMG --ppp=6
imgtool-cli --verify-load2 MK2MIL.IMG --ppp=6 --limit-scales-to-3
```

Exits non-zero on breaking issues, so a build can gate on it:

```bash
set -e
imgtool-cli --verify-load2 assets/MK2MIL.IMG --ppp=6
```

## Related checks

**Compare Against TBL…** (`--compare-tbl`) catches a *stale table* rather than a bad pack — it exits 1 when an existing `.tbl` and the IMG disagree. SAG itself is never compared, because LOAD2 assigns ROM addresses and the IMG doesn't carry them.

Run both: the verifier for geometry drift, the comparison for table staleness.

## Related

- [Command Line](Command-Line) — headless usage
- [Import & Export](Import-and-Export#build-artifacts) — TBL and IRW export
- [Sprite Operations](Sprite-Operations) — the operations most likely to trip this
