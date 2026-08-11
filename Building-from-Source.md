# Building from Source

## Requirements

- **CMake 3.20+**
- **SDL2 development libraries**
- Visual Studio 2022 on Windows, GCC on Linux, Clang on macOS

No assembler and no DOSBox — the original ~34,000 lines of x86 assembly were rewritten in C++.

## Quick build on Windows

Both scripts auto-download SDL2 and CMake into `%LOCALAPPDATA%\imgtool-build\`.

```cmd
build.bat              :: 64-bit (default)
build.bat x86          :: 32-bit
```

```powershell
.\build.ps1              # 64-bit (default)
.\build.ps1 -Arch x86    # 32-bit
```

Output: `imgtool.exe` and `imgtool-cli.exe`.

## Manual CMake build

**Windows (Visual Studio 2022):**

```cmd
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

**Linux:**

```bash
cmake -B build
cmake --build build
```

**macOS (Apple Silicon or Intel):**

```bash
brew install sdl2
cmake -B build -DCMAKE_PREFIX_PATH="$(brew --prefix)"
cmake --build build
```

The build copies `SDL2.dll` (Windows) and the Material Symbols icon font next to the executable. Keep them together when you move the binary — a missing icon font gives you a UI with blank toolbar buttons.

`CMakePresets.json` is available if you prefer presets.

## What gets built

| Target | Purpose |
|---|---|
| `imgtool` | GUI editor |
| `imgtool-cli` | Headless console entry point |

## Source layout

| Path | Purpose |
|---|---|
| `platform/main.cpp` | Entry point, SDL2 window creation, main loop, CLI parsing |
| `platform/ui_main.cpp` | Menus, image list, toolbar |
| `platform/ui_canvas.cpp` | Canvas, view tabs, World View, sequence workspace |
| `platform/ui_modals.cpp` | Dialogs, help text, About |
| `platform/ui_palette.cpp` | Palette bar and palette editing UI |
| `platform/img_format.h` | IMG/PAL structures, allocators, palette helpers |
| `platform/img_io.{h,cpp}` | IMG load/save, TGA/LBM/PNG/GIF import/export |
| `platform/paint_tools.{h,cpp}` | Blur, smudge, content-aware erase |
| `platform/canvas_ops.{h,cpp}` | Canvas-level operations |
| `platform/image_ops.{h,cpp}` | Sprite-level operations |
| `platform/palette_math.{h,cpp}` | Color math, quantization |
| `platform/anipoint*.{h,cpp}` | Animation points, editing, mirroring |
| `platform/body_split.{h,cpp}` | Body-part detection and splitting |
| `platform/stamp_erase.{h,cpp}` | Erase Copied Object matching and subtraction |
| `platform/dma_pack.{h,cpp}` | DMA compression modeling |
| `platform/load2_verify.{h,cpp}` | LOAD2 packing verifier |
| `platform/lod_parser.{h,cpp}` | `.lod` manifest parsing |
| `platform/mk2_hitbox.{h,cpp}` | `MKSTK.ASM` strike-table parser/writer |
| `platform/mk2_fatality.{h,cpp}` | Fatality source editing |
| `platform/document.{h,cpp}` | Open-document state and tabs |
| `platform/shim_*.c` | SDL2 renderer, input, file system, dialogs |
| `imgui/` | Dear ImGui v1.91.0, SDL2 backend only, trimmed |
| `test/` | Unit tests |
| `tools/wiki/` | Generator and prose fragments for this wiki's Keyboard Reference |
| `doc/` | Original DOS tool / LOAD2 / BLIMP reference — **gitignored, not in a clone** |

## Reference material

The features here were reverse-engineered from the original Williams/Midway
sources — the 1992 Image Tool (`it.hlp`, `itimg.asm`, `it3d.asm`), LOAD2
(`load2.c`, `load2.hlp`, `zcom.c`, which the [packing verifier](LOAD2-Verification)
mirrors), BLIMP, and the Williams DMA hardware documents.

> **These are not in the repository.** `doc/` is gitignored, so a fresh clone
> will not contain them — the file references in the source comments point at a
> local reference tree, not at something you can check out. The one piece that
> *does* ship is the DMA #2 hardware document, embedded in the app: press `h`
> and scroll to the DMA2 section.

## Contributing

See [CONTRIBUTING.md](https://github.com/junkwax/midway-imgtool/blob/SDL-main/CONTRIBUTING.md) and [AGENTS.md](https://github.com/junkwax/midway-imgtool/blob/SDL-main/AGENTS.md).

CI at `.github/workflows/c-cpp.yml` build-verifies every pull request. Tagged pushes (`v*`) publish a Release, using the matching `## [vX.Y.Z]` section of `CHANGELOG.md` as the release body — so keep changelog anchors in exactly that form.

### Editing the Keyboard Reference

[Keyboard Reference](Keyboard-Reference) is the one wiki page that is **generated**, not hand-edited. Its tables come from `g_help_text` in `platform/ui_modals.cpp`, so the wiki cannot contradict the shortcut list that ships in the binary.

To change a shortcut's documentation, edit the help text. `.github/workflows/wiki-sync.yml` republishes the page on push to `SDL-main`.

```bash
python tools/wiki/gen_keyboard_reference.py --out wiki/Keyboard-Reference.md
python tools/wiki/gen_keyboard_reference.py --check --out wiki/Keyboard-Reference.md
```

The help text is a fixed-column console layout, and the generator parses it accordingly: descriptions begin at column 23, and a key that outgrows its column pushes the description right. If you add an entry whose key runs into the description, the generator **fails loudly** rather than publishing a mangled table. Give it at least three spaces, or let it land on column 23.

Every other wiki page is hand-written and freely editable in the browser.

## Status

**`SDL-main`** is the actively maintained branch. The original DOSBox build on `main` and the older `sdl-experimental` branch are retired.

**Works:** full 2D sprite editing parity with the DOS tool, modern UI, file dialog with previews, all MK1/MK2/MK3/NBA-era IMG files load and save correctly, PNG import with proper quantization, cross-platform Windows/Linux/macOS.

**Missing:** the 3D model editor. The original `it3d.asm` was stubbed; this tool is 2D only.
