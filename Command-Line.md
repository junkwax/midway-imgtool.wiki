# Command Line

Builds ship two executables:

| Executable | Use |
|---|---|
| `imgtool` | The GUI. Also accepts every headless command below. |
| `imgtool-cli` | Console entry point with normal stdout/stderr behavior on Windows. **Use this for scripts and CI.** |

On Windows the GUI binary is a windowed subsystem application, so its output doesn't reach a console reliably. That's the only reason `imgtool-cli` exists.

```
imgtool-cli --help
```

## Commands

```
imgtool-cli --verify-load2     <input.img> [--ppp=N] [--limit-scales-to-3]
imgtool-cli --export-anilst    <input.img> <output.asm>
imgtool-cli --export-tbl       <input.img> <output.tbl> [options]
imgtool-cli --compare-tbl      <input.img> <existing.tbl>
imgtool-cli --export-irw       <input.img> <output.irw> [options]
imgtool-cli --export-png       <input.img> <output_dir>
imgtool-cli --build-tga        <input.img> <output.tga>
imgtool-cli --debug-spritesheet <sheet.png|jpg|tga> <output_dir> [options]
imgtool-cli --build-lod        <manifest.lod> <output.img> [--override-dir=DIR]
```

The GUI form is `imgtool [file]` — pass a path to open it on launch.

## TBL options

| Option | Effect |
|---|---|
| `--mk3` | Write MK3 7-value headers |
| `--include-pal` | Include palette label pointers |
| `--padding` | Pad packed data to a 4-bit boundary (`/P`) |
| `--align-16` | Align sprite starts to a 16-bit boundary (`/L`) |
| `--dual-bank` | Emit dual-bank addresses (`/E`) |
| `--bank=N` | Bank number for dual-bank output (0 or 1) |
| `--base=HEX` | ROM base address, default `02000000` |

## IRW options

| Option | Effect |
|---|---|
| `--bpp=N` | Fixed bits per pixel, 1..8 |
| `--bpp=auto` | Infer bpp from image data |
| `--bpp=palette` | Infer bpp from palette size (`/B`) |
| `--no-align` | Disable 16-bit alignment |
| `--base=HEX` | ROM base address, default `02000000` |

## Sprite sheet debug

Options for `--debug-spritesheet`:

| Option | Default | Effect |
|---|---|---|
| `--background=N` | 245 | Background cutoff, 180..255 |
| `--min-pixels=N` | 160 | Minimum accepted frame pixels |
| `--padding=N` | 2 | Extra transparent padding around crops |
| `--no-crop` | off | Keep candidate box padding instead of tight-cropping |
| `--prefix=NAME` | `FRAME` | Naming prefix for debug crops |

## LOAD2 verification options

| Option | Effect |
|---|---|
| `--ppp=N` | Palette-per-page value |
| `--limit-scales-to-3` | Restrict scale handling |

See [LOAD2 Verification](LOAD2-Verification) for what the checks mean.

## Exit status

**0 on success; non-zero on invalid arguments, failed loads, or LOAD2 breaking issues.**

`--compare-tbl` exits **1 when the table and the IMG disagree**, so a build can gate on it.

> SAG is never compared: LOAD2 assigns ROM addresses, and the `.IMG` does not carry them.

## Examples

```bash
# Verify packing before committing an edited IMG
imgtool-cli --verify-load2 MK2MIL.IMG --ppp=6

# MK3-format table with palette pointers at a specific ROM base
imgtool-cli --export-tbl MK2MIL.IMG mk2mil.tbl --mk3 --include-pal --base=02000000

# Raw ROM layout, bpp inferred from the art
imgtool-cli --export-irw MK2MIL.IMG mk2mil.irw --bpp=auto --base=02000000

# Assembly animation list
imgtool-cli --export-anilst MK2MIL.IMG anilst.asm

# Dump every sprite as PNG
imgtool-cli --export-png MK2MIL.IMG png-out

# One TGA from the marked set
imgtool-cli --build-tga MK2MIL.IMG marked.tga

# Rebuild an IMG from a LOD manifest with an override source directory
imgtool-cli --build-lod MK2MIL.LOD rebuilt.img --override-dir=./img
```

## In CI

A useful gate for a game build:

```bash
set -e
imgtool-cli --verify-load2 assets/MK2MIL.IMG --ppp=6
imgtool-cli --compare-tbl  assets/MK2MIL.IMG build/mk2mil.tbl
```

The first fails on packing breaks, the second on a stale table. Both are non-zero exits, so `set -e` stops the build.

`IMGDIR`, `TGADIR`, and `MODELS` are honored in headless mode too — see [Import & Export](Import-and-Export#environment-variables).
