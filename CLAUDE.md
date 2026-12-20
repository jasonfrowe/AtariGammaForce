# Atari Gamma Force — Atari 7800 vertical shmup (7800basic + 6502 asm)

## Build / run
- `tools/build.sh` → `build/gammaforce.a78` (~2 s; needs `wasmtime`; 7800basic is vendored in `tools/7800basic`).
  Prints ROM bytes left per bank: check it after every change.
- Test build: `GF_DEFINES="CHEAT BOSSTEST STAGE5TEST NOCUT" tools/build.sh` → `build/gammaforce-test.a78`
  (each name un-comments `rem const NAME = 1` in `src/gammaforce.bas`).
- Python tools: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` (Pillow, numpy). Always run tools with `.venv/bin/python`.
- Emulator: `../a7800/mame64` (a7800 fork with profiling/DMA logging). Interactive: `../a7800/mame64 a7800 -cart build/gammaforce.a78`.
- Headless scripted play: `tools/play.sh tests/smoke.txt [out_dir]` → screenshots in `out_dir/a7800/*.png` + `play.txt`.
  Script format (`<frame> press|release|snap|peek|poke|dma|dl|exit ...`) is documented at the top of `tools/emu/play.lua`.
  Example: press P1 Button 1 at frame 300, `snap` at 900 shows the prologue cutscene.
- Other checks: `tools/test_scroll.sh` (scroll regression), `tools/fps_test.sh`, `tools/snap.sh ROM out 60,120`.
- Builds share `build/work`: never run two `tools/build.sh` at once (copy each test ROM aside, then emulate in parallel).

## Layout
- `src/gammaforce.bas` main game; `src/stageN.bas`, `src/bossN.bas` live in their stage's bank.
- `src/asm/` hand-written engine (scroll/plotter `engine.asm`, `music.asm`, `objects.asm`).
- `src/gen/`, `src/gfx/` GENERATED but committed. Never hand-edit; regenerate and commit both source and output.
- `assets/art7800.txt` sprites as text; `assets/mgf/` imported MegaGammaForce maps/waves/music.
- `tools/` generators: `gen_assets.py` (sprites/tiles/stages), `gen_cutscenes.py` (cutscene banks 11–21),
  `cutscene7800.py` (check/convert cutscene pictures), `gen_jukebox.py`, `tiles7800.py`, `boss7800.py`, `logo7800.py`, `make_manual.py`.
- `storyboard/` story bible, `script.txt` (in-game cutscene text), `panels/` (cutscene pictures + drawing rules in `panels/README.md`).
- `docs/ENGINE.md` (how display/banks work), `docs/DESIGN.md`, `docs/manual/` (manual.html → PDFs via `make_manual.py`).
- `web/game.json` + `.github/workflows/web.yml`: browser player on GitHub Pages (js7800_astrocart).
  Kona (jasonrowe.org/Atari7800/): `../../js7800_astrocart/player/publish.sh <this repo>` (builds the last commit).
- Sibling repos in `..` (Astrowing, Sheepdog_7800, etc.) are reference 7800 projects; `../7800basic` is upstream.

## Cutscene pipeline
`storyboard/panels/<name>.png` + `storyboard/script.txt`
→ `.venv/bin/python tools/gen_cutscenes.py` → `src/gen/cutN*.asm`, `cutgfxN.bas`, `src/gfx/cut_*.png` (banks 11–16 only)
→ `tools/build.sh`. Check a picture first: `.venv/bin/python tools/cutscene7800.py check storyboard/panels/act3.png --out /tmp/x.png`;
`cutscene7800.py previews` remakes the `_preview.png` files.
Scene → bank: prologue 11, act1 13, act2 14, act3 15, epilogue 16, briefings 17–21 (stages 2–5, 7);
bank 12 is the high score table. A briefing's first page is its picture (`>> sector:` in the script).
Banks ≥17: 7800basic (528K) misplaces their incgraphic block, so the generator writes their $A000/$B000 blocks itself.
Palette animation: `ANIMS` in `gen_cutscenes.py` (a picture color → a sequence; every register holding it changes),
so an animated element needs a color used nowhere else in that picture.

## Key constraints
- Cutscene pictures: 160×96, 2:1 pixels (or 320×96 doubled), 7800 NTSC palette only (`panels/atari7800.gpl`).
  One background color; 8×16 cells (20×6); ≤3 colors + bg per cell; ≤6 palettes of 3 per picture (portraits 32×48, 2 palettes).
  Palettes 6 and 7 are reserved (amber header, hazard stripe / white text).
- A picture is one 4 KB 160A graphics block ($A000) per bank; text is 320A via NMI mode switch at the stripe.
- MARIA DMA: keep objects per zone low (cutscene pictures ≤13, Neon Spires 15). The main game is near its DMA/CPU limit.
- 528K SuperGame: banks 2–32 switch in at $8000, 33 is fixed at $C000; 22–32 are free.
  ROM is tight in game banks (1 and 8 have <200 bytes). Cutscene banks 12–21 have ~2–3 KB free.
  Bank 2's reported 188 bytes is only after the title song; the title code's real room is the gap before
  `$B700` (`src/asm/titlepad.asm`): ~1.27 KB. For banks 17–21 read the "(its code, before its graphics)" line.
- Spare RAM outside play: $2740-$27FF (stage 5 / boss 4 arrays) holds the jukebox dancers; the ring buffers
  $1900-$1FFF are the cutscenes' and jukebox's screens.
- Commit style: one-line imperative subject naming the area ("Cutscenes: ...", "Act 3 picture: ..."), prose body explaining why.
- Keep README, `docs/ENGINE.md` and the manual in step when behavior changes.
