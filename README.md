<img width="960" height="480" alt="cmd_azVWqBsyaW" src="https://github.com/user-attachments/assets/33b6d49a-677f-4d3f-8b61-597aad22b1d8" />
<img width="1536" height="384" alt="image" src="https://github.com/user-attachments/assets/d02ca2b1-74a9-4f8e-8c7c-76e1633d8ebb" />
<img width="1622" height="928" alt="Noesis_NHOmCIXuRq" src="https://github.com/user-attachments/assets/b142d81c-d577-4413-9250-daa1216b3098" />



# wa2tool: Wild Arms 2 (PS1) dumper, rebuilder and previewer

Tested on the NTSC-U release (Disc 1 `SCUS_944.84`, Disc 2 `SCUS_944.98`). Both discs share
every data file and `EXE/WILDARM2.EXE`; only the boot EXE differs. Dump once from either disc,
and rebuild each disc's tree with the same edits.

Requirements: Python 3.8+. `numpy` is optional but makes texture building about 50 times faster
(`pip install numpy`). The previewer needs a browser with internet access, because it loads
three.js from a CDN.

## Commands

```
python wa2tool.py info    <disc_dir>
python wa2tool.py dump    <disc_dir> <out_dir> [--only BTL/BATL.BIN,STG/STGMAP.BIN] [--chunks 300-340] [--sections]
python wa2tool.py rebuild <disc_dir> <out_dir> <new_disc_dir> [--recompress-all] [--allow-grow]
python wa2tool.py preview <out_dir>
```

`<disc_dir>` is the extracted disc folder (`SYSTEM.CNF`, `SCUS_944.xx`, `EXE/`, `STG/`, `BTL/`, `SYS/`, `IXA/`).

Typical session:

```
python wa2tool.py dump Disc1 wa2_out --only BTL/BATL.BIN      # about 1 minute
open wa2_out/preview/index.html                               # browse, play animations
# edit wa2_out/BTL_BATL_BIN/0313/tex_001.png (keep it 16-colour indexed)
python wa2tool.py rebuild Disc1 wa2_out Disc1_mod
python wa2tool.py rebuild Disc2 wa2_out Disc2_mod
# then build the bin/cue with mkpsxiso (see "Making a disc image" below)
```

A full dump takes about 1 minute for `BTL/BATL.BIN` and roughly 10 to 15 minutes for
`STG/STGMAP.BIN` (185 MB). Use `--chunks` to work on part of an archive.

## What gets dumped

| Archive | Contents | Output |
|---|---|---|
| `BTL/BATL.BIN` | 547 battle models (party, guests, every monster, battle stages), named from the game's own data | `model.glb` with skeleton hierarchy and **all animation clips**, textures as PNG |
| `STG/STGMAP.BIN` | 1,483 field-map chunks: map geometry, textures, palettes, per-map sound banks | `stage_NNN.glb` (map pieces laid out on a grid), textures, WAV |
| `BTL/BATLSND.BIN`, `SYS/SYSSND.BIN`, `SYS/TIT.BIN`, STGMAP | SShd sound banks (PS-ADPCM) | one WAV per sample |
| everything else | chunk containers | `chunk.bin` + `chunk.json` section table (and `sections/*.bin` with `--sections`) |

Each chunk gets a folder `<out>/<ARCHIVE>/<chunk#>/` with `chunk.bin`, `chunk.json` (section
offsets and detected types), and any decoded assets. `<out>/catalog.json` lists every model,
texture and sound, and `<out>/preview/index.html` is the viewer.

### Models and animations (`model.glb`)

* One node per body part, parented exactly as the game's skeleton (the parent opcode in the
  clip's base pose). Units are scaled 0.02, and the root is rotated 180° about X because PS1 is Y-down.
* Every animation clip in the chunk becomes a glTF animation (`clipNN_<frames>fr`) at 30 fps,
  with per-part rotation and translation keys. It imports straight into Blender
  (File > Import > glTF 2.0) and plays in the previewer.
* Textures are baked per texture-page/palette pair from the model chunk's VRAM uploads, with
  colour 0 transparent (alpha mask). Parts whose texture page lives in another chunk, mostly
  weapons/ARMs, show a grey checker instead of being invisible.
* Vertex colours carry the PS1 shading colours (0x80 = 1.0).

### Textures (`tex_NNN.png`)

4bpp texture pages are written as **8-bit indexed PNGs** whose palette is the CLUT the model
actually uses most on that page (grey ramp if no faces reference it). Edit them in any editor
that keeps indexed colour (Aseprite, GraphicsGale, GIMP in Indexed mode). Only indices 0 to 15
are allowed, and index 0 is transparent in game wherever the CLUT entry is 0x0000.

### Sounds

Samples are decoded with the standard PS-ADPCM filters and written at 22,050 Hz. The bank's
instrument table (which holds per-sample pitch) is not parsed yet, so some samples play at the
wrong pitch. Sequences (the music/SFX scripts next to the banks) are kept in the raw sections.

## Rebuilding

`rebuild` copies the original disc tree to `<new_disc_dir>` and writes only what changed:

1. For every chunk it checks for edited texture PNGs (by hash), replaced `sections/NNN.bin`
   files, or an edited `chunk.bin`.
2. Edited textures are packed back to 4bpp and LZSS-compressed with an optimal-parse encoder.
   That encoder is about 2% smaller than the original, so a same-complexity edit fits.
3. The chunk is rebuilt with a fresh section table: pointer tables are rebased, and
   offset/size tables are rewritten.
4. **`STGMAP.BIN` and `BATL.BIN`** are repacked chunk by chunk, sector-aligned, and the
   chunk index tables inside `EXE/WILDARM2.EXE` are patched (0x15944 and 0x164E0).
5. All other archives have no index the tool understands yet, so edited chunks must fit in
   their original space and are written in place.

**Archive sizes never change.** No file table with sizes or names was found in either EXE, so
the game most likely reads files at fixed disc sectors, and growing a file would shift everything
after it. If an edit makes `BATL.BIN`/`STGMAP.BIN` bigger than the original:

* `--recompress-all` re-encodes the archive's other textures with the better encoder until
  the edit fits. This is slow the first time, but results are cached in `<out>/_lzcache`.
* `--allow-grow` writes the larger file anyway. Only use this if you rebuild the disc with a
  tool that keeps every other file's LBA and you have verified the game still boots.

### Making a disc image

The tool works on the extracted file tree. To get a bootable image:

1. Run `dumpsxiso -x Disc1 -s Disc1.xml Disc1.bin` on your original image. This also saves
   XA/STR movie sectors, which a plain file copy loses.
2. Copy the files rebuild changed over the `Disc1/` folder dumpsxiso made.
3. Run `mkpsxiso Disc1.xml -o Disc1_mod.bin -c Disc1_mod.cue`. The XML keeps file order, so LBAs
   stay put as long as sizes are unchanged.

## Not decoded yet

* Field characters are 2D sprites (`SYS/CH0.BIN`, NPC chunks in STGMAP). Their frame tables
  and cell graphics are found but not yet converted to sprite sheets/animations.
* Where field-map pieces sit within a map (the objects are exported side by side on a grid).
* `SYS/MONSTER.BIN`, `STG/OUTMAP.BIN` (world map), `STG/STGEVT.BIN` (events), `IXA/*.IXA`
  (portrait/event image archives), `BTL/BATLOVR.BIN`: containers are split, contents are raw.
* Importing edited models/animations and WAV back into the game (raw section replacement works).

See `FORMATS.md` for everything known about the file formats.
<img width="960" height="480" alt="cmd_oE8z801wmB" src="https://github.com/user-attachments/assets/88e80b13-ab8c-40ed-9831-57c03eb0a011" />
