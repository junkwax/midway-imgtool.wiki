# Troubleshooting

Common confusions, in rough order of how often they come up.

## "My palette changed when I meant to resize the brush"

`[` and `]` do double duty. With **Pencil or Variant Paint active** they resize the brush. With **no paint tool active** they are *Set Palette for Marked* and *Set Palette for Current Image*.

Press the tool's key again to deselect it and the palette bindings come back — or the reverse, if you wanted the brush. `Ctrl+Z` undoes an accidental palette assignment.

## "The sprite looks fine but the game shows garbage"

You almost certainly moved a sprite's packed size. Run **Tools → Verify LOAD2 Packing**.

Width/height changes, palette color-count overflow, and **zero-shape drift** each shift the sprite's destbits and misalign every following sprite's ROM address. Zero-shape drift is the invisible one: painting or erasing a pixel at the left or right edge of a row changes that row's run-length encoding without changing anything you can see.

Full explanation in [LOAD2 Verification](LOAD2-Verification).

## "The verifier warned me and it saved anyway"

Correct. The pre-save check is **advisory** — it reports and lets the save through. Nothing blocks you from writing a broken pack.

## "My hitbox overlay disappeared"

The IMG-embedded hitbox overlay **auto-hides while an MK2 strike-table move is selected**, so the two systems don't draw on top of each other. Deselect the move in the MK2 panel, or close it.

Also check **View → Hitboxes** is on.

## "I reordered the timeline and the file didn't change"

The bottom timeline is a **preview** scrubber. Its order is never written into the IMG's SEQSCR data.

To change real animation data, use the **Anim** canvas tab. See [Timeline & Sequences](Timeline-and-Sequences).

## "I changed the anipoints and playback order didn't change"

Anipoints do **not** create frame-to-frame links. They control *where a frame is drawn*, not *which frame comes next*. Playback order lives in the SEQSCR/ENTRY blob, or in external MK2 game ASM.

## "My frames drift after trimming"

Trimming changes the pixel rectangle, and the frame origin is the rectangle's top-left corner — so the art moved relative to the origin, and the anipoint now points at a different physical feature.

Re-align in [World View](World-View), or use **Operations → Align Marked Anipoints to Selected**.

## "H opens help instead of flipping my paste"

It flips only while a paste is **floating**. If you already committed with `Ctrl+E` or clicked away, there's nothing to flip. Same for `V` (flip vertical) and `L` (drop to layer).

## "The arrow keys are moving the wrong thing"

Three possibilities:

1. **After Paste as New Sprite or a canvas resize** the arrows nudge art inside the canvas. `Esc` exits that mode.
2. **If you last clicked the palette list**, arrows navigate palettes. Click the image list to steer sprites.
3. Otherwise they navigate the image list.

## "Del deleted my sprite instead of clearing pixels"

`Del` clears pixels when a selection is active. With the image list focused and no selection, it deletes the image. `Ctrl+Z` gets it back.

## "Colors shifted slightly on PNG import"

Expected. PNG is 8 bits per channel; the hardware palette is **15-bit, 5 bits per channel**. Every imported color lands on the nearest point of a coarser grid.

To avoid a *new* palette on top of that, use **Import → PNG (Match to Active Palette)…**, which skips quantization and maps onto the palette you already have.

## "Erase Copied Object only matched 30% — is it broken?"

No. Against real composited art, **21–35% is a genuine match**. The overlay recolors most of the object, so only the pixels whose indices are still identical count. Frames that genuinely don't contain the object sit under 12%.

The gap between those two bands is the signal, which is why the default threshold is 20% rather than something that sounds more confident.

## "Toolbar buttons are blank squares"

The Material Symbols icon font isn't next to the executable. The build copies it there — keep the font (and `SDL2.dll` on Windows) alongside the binary when you move it.

## "My panel layout is wrecked"

Layout persists in `imgui.ini` next to the executable. Delete that file and restart for defaults.

## "I lost palette edits when opening another file"

There's a confirmation prompt on File → Open for exactly this. If you clicked through it, the edits are gone — there is no autosave. Save deliberately with `Ctrl+S`.

## "Where's the 3D model editor?"

Not implemented. The original `it3d.asm` was stubbed during the port; this tool is 2D only.

## "`imgtool.exe` prints nothing in my terminal"

On Windows the GUI binary is a windowed-subsystem application, so its output doesn't reach a console reliably. Use **`imgtool-cli.exe`** for anything scripted. Same commands, normal stdout/stderr.

## Still stuck

- Press **`h`** in the app — the built-in help ships with your binary and is authoritative.
- Press **`F9`** for debug info.
- Check [CHANGELOG.md](https://github.com/junkwax/midway-imgtool/blob/SDL-main/CHANGELOG.md) — feature entries explain the reasoning behind behavior that looks odd.
- Open an [issue](https://github.com/junkwax/midway-imgtool/issues) with the file, the steps, and what you expected.
