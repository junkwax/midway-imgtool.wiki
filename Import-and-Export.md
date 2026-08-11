# Import & Export

Getting art in and out, and producing the assembly and ROM artifacts the game build consumes.

## Opening files

`Ctrl+O`, **File → Open…**, **File → Open Recent**, or **drag and drop** an `.img`, `.png`, `.gif`, `.tga`, or `.lbm` onto the window.

**File → Append** merges another IMG into the currently open one. **File → Open LOD…** reads a `.lod` manifest.

The dialog remembers a **separate last-used folder per category** — IMG, PNG, GIF, palette, TGA, LBM — previews thumbnails for highlighted PNG/GIF/TGA files, and sorts by name, date, or size in either direction.

---

## Import

### PNG

| Command | Behavior |
|---|---|
| **Import → PNG File…** | Median-cut quantization in 15-bit RGB space, then every pixel mapped to its nearest color. Creates a palette. |
| **Import → PNG (Match to Active Palette)…** | **Skips quantization** and maps onto the palette you already have. |

Use match mode when the art must stay compatible with an existing character palette. Use plain import when you want the best possible palette for this image alone.

Expect slight color shifts either way: PNG is 8 bits per channel, the hardware palette is 5.

### Sprite Sheet (Match Palette)…

Imports a sheet against the active palette. `Ctrl`-click and `Shift`-click work for multi-selection in the PNG and GIF import modes.

For tuning sheet detection outside the GUI, see [`--debug-spritesheet`](Command-Line#sprite-sheet-debug).

### GIF

**Import → GIF File…** loads **one frame or every frame**, with **blend mode and opacity controls** presented before anything is quantized to an IMG palette.

### TGA and LBM

**Load TGA** (`Ctrl+L`) and **Load LBM** (`Alt+L`) bring the image in as a new sprite plus its palette.

### Palette

**Import → Palette…** accepts raw Midway `.PAL` data (2 bytes per color, 15-bit packed) and Adobe `.ACT` RGB palettes. See [Palettes](Palettes).

---

## Export

### Images

| Command | Key | Output |
|---|---|---|
| **Export → PNG File…** | — | RGBA with transparency for color 0 |
| **Save TGA** | — | Current sprite with its palette |
| **Save LBM** | `Alt+S` | IFF/ILBM |
| **Save Marked LBM** | — | The marked set |
| **Build TGA from Marked** | `Ctrl+B` | One TGA assembled from marked sprites |

### Animation

| Command | Output |
|---|---|
| **Export → Animated GIF (Timeline)…** | Renders what the timeline is showing |
| **Export → World View PNG (Current Tick)…** | Single frame of the live World View |
| **Export → World View PNG Sequence…** | Frame sequence from World View |
| **Write ANILST…** | Assembly animation lists |

The World View exports require World View to be live.

### Palette

**Export → Palette…** writes raw Midway `.PAL` or Adobe `.ACT`.

---

## Build artifacts

These produce what the game's build actually links against. Every option has a CLI equivalent — see [Command Line](Command-Line).

### TBL

**File → Export → Write TBL…**

| Option | Switch | Effect |
|---|---|---|
| MK3 headers | `--mk3` | Write MK3 7-value headers |
| Include palette | `--include-pal` | Include palette label pointers |
| Padding | `--padding` (`/P`) | Pad packed data to a 4-bit boundary |
| 16-bit align | `--align-16` (`/L`) | Align sprite starts to a 16-bit boundary |
| Dual bank | `--dual-bank` (`/E`) | Emit dual-bank addresses |
| Bank number | `--bank=N` | 0 or 1, for dual-bank output |
| ROM base | `--base=HEX` | Default `02000000` |

**Compare Against TBL…** checks an existing table against the IMG. It **exits 1 when they disagree**, so a build can gate on it.

> SAG is never compared. LOAD2 assigns ROM addresses; the `.IMG` does not carry them.

### IRW

**File → Export → Write IRW…** — raw binary ROM layouts.

| Option | Switch | Effect |
|---|---|---|
| Bits per pixel | `--bpp=N` | Fixed, 1..8 |
| | `--bpp=auto` | Infer from image data |
| | `--bpp=palette` (`/B`) | Infer from palette size |
| Alignment | `--no-align` | Disable 16-bit alignment |
| ROM base | `--base=HEX` | Default `02000000` |

### LOD

`.lod` manifests are read via **File → Open LOD…**, resolving referenced files through the `IMGDIR` environment variable or an explicit override directory (`--override-dir`, `/O`).

---

## Environment variables

| Variable | Purpose |
|---|---|
| `IMGDIR` | Default directory for `.img` files, and LOD resolution |
| `TGADIR` | Default directory for `.tga` files |
| `MODELS` | Default directory for model files |
| `ITUSR1` / `ITUSR2` / `ITUSR3` | User-defined shortcut directories |

---

## Before you ship a change

Run **Tools → Verify LOAD2 Packing** on any IMG whose sprite geometry you edited. Resizing, trimming, or chopping can shift the addresses LOAD2 computes and misalign sprites in the packed ROM — the verifier catches that before the game does. See [LOAD2 Verification](LOAD2-Verification).
