# Timeline & Sequences

Two different things share the word "animation" in this tool. Keep them apart:

| | **Timeline** (bottom strip) | **SEQSCR** (Anim tab) |
|---|---|---|
| What it is | A preview scrubber | Data embedded in the IMG |
| Persisted? | No | Yes, on save |
| Reordering affects the file? | **No** | Yes |
| Use it for | Checking how frames read | Authoring real animation records |

Reordering the timeline does **not** write into SEQSCR. If you want the change in the file, do it on the Anim tab.

---

## The timeline

The bottom strip: Play/Stop, scrubbable frame thumbnails, drag-to-reorder, an FPS slider, ping-pong playback, and onion-skin ghosting.

| Key | Action |
|---|---|
| `K` | Toggle play / stop |
| `Left` / `Right` | Step previous / next frame |
| `Ctrl+Left` / `Ctrl+Right` | Move the current frame earlier / later |

`K` rather than `Space` follows the Premiere/DaVinci convention — `Space` stays bound to marking, and to panning on the canvas.

**Hold** sets extra base ticks before the current frame advances.

**Paired frames.** `Ctrl`-click two frames to pair them; Play and `Left`/`Right` then advance both together. Dragging a paired sprite moves it by editing its anipoint — lock **Back** or **Front** to protect one side while you adjust the other.

Thumbnails come from a per-image texture cache, so scrubbing a large file stays responsive.

---

## Embedded SEQSCR data

Some IMGs carry animation records inside the file.

- A **Sequence** is an ordered list of sprite indices. Each **ENTRY** stores an index, **Ticks**, **dX/dY**, and three preserved spare words.
- A **Script** is a higher-level ordered list that calls Sequences.

Ticks are a frame hold, 0–255 — one byte in the ENTRY record. That's the number you write for in-game timing, not the FPS slider.

### Editing sequences and scripts

Open the **Anim** canvas tab (or **View → Sequence / Script Workspace**), then expand **Sequences** or **Scripts** in the Animation panel.

1. Select a record and click **Edit…**, or use **View/Edit Anim Data**.
2. **New Sequence** creates an empty frame list.
3. Select a sprite in the normal image list, then **Add Selected Sprite** appends it as the next frame.
4. **Add Marked Frames** appends the whole marked group in image-list order.
5. Turn on **in-place editing** to change the record's name, flags, and start position, plus each ENTRY's Index, Ticks, dX/dY, and spare words. The `x` button removes an entry; `^`/`v` reorder.
6. **New Script** creates a record whose entries call sequence indices.
7. **Save the IMG** to persist the edits to the SEQSCR/ENTRY blob.

Per-entry controls in the workspace include:

- **`< >`** move this frame earlier/later, **`+`** duplicates it, **`-`** removes it
- **Duplicate this sequence entry** so the same sprite can use different local anipoints later
- **Show@ / Hide@** — show or hide an entry once the global preview tick reaches a value; `0` disables the cutoff
- **Tick stop** — freeze a script lane or slot at a given global preview tick; `0` disables

Load a Sequence or Script in **World View** to preview it with its saved timing and offsets.

> This is still a fairly low-level editor. There's no thumbnail drag-and-drop sequence builder and no visual sprite-name picker yet — you work with indices and lists.

### A caution on cross-file entries

A SEQSCR entry **cannot name a sprite outside its own file**. Where the workspace lets you pull a frame from another open tab, that combination is **preview and ASM export only** — it will not round-trip through the IMG.

---

## Exporting animation

- **File → Export → Animated GIF (Timeline)…** renders what the timeline is showing.
- **File → Export → Write ANILST…** writes assembly animation lists.
- World View has its own PNG and PNG-sequence exports.

See [Import & Export](Import-and-Export).

---

## Related

- [Animation Points](Animation-Points) — the anchors that make sequences read correctly
- [World View](World-View) — playfield preview, marked-row playback, ASM export
- [MK2 Tools](MK2-Tools#asm-animation-viewer) — per-character ASM animation scripts
