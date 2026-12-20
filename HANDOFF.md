# Handoff — 2026-12-19

## State
- Game is complete and playable: 9 stages, bosses, cutscenes before every stage + epilogue, high scores, jukebox.
- The cart is **528K** SuperGame (was 272K): banks 2–32 switch at $8000, bank 33 fixed at $C000, banks 22–32 free.
- Published: GitHub Pages (Web workflow, on every push to main) and kona (jasonrowe.org/Atari7800/gammaforce/,
  `cc8af74`, via `../../js7800_astrocart/player/publish.sh <this repo>`: builds the last commit in a clean clone).
- `.venv` was recreated on 2026-12-19 (git-ignored). Repo-local `git config http.postBuffer 157286400`
  (pushes with the PDFs/GIF failed with HTTP 400 without it).

## Done on 2026-12-19
- Cutscenes (bfb0083, 47fe474): all five full pictures redrawn; palette animation (`ANIMS` in `gen_cutscenes.py`,
  `P_anim` in the player, clock bytes `cs_tick/cs_step/cs_hold` at $22EB-$22ED).
- Title (d0cba04): the ship bobbing either side of the logo. Glints on the sea were tried (99bcd5c) and removed (cc8af74).
- Portraits (e0f45dd, 5309164): Maya, Thorne, Gamma redrawn after the concept art.
- README (604ce10): the story's screenshots; title shot and gameplay GIF retaken (`make_gif.py` uses NOCUT for stages).
- Jukebox (444954d, 865ae9b): the ship and a line of six enemies dance to the meters; the line's halves mirror.
  Their code and lists live in RAM at $2740-$27FF (stage 5's and boss 4's arrays, free outside play).
- Briefings (23c2941): stages 2–5 and 7 open on a sector picture (`storyboard/panels/{neon_spires,iron_tide,
  scorched_sands,frozen_strait,tranquility}.png`) and a terrain/threat/target card, then Thorne's and Maya's pages.
  Each briefing has its own bank (17–21) with the briefing song copied at $8806 (as in bank 12); bank 12 keeps
  only a picture-less copy of scene 2 as the high score table's screen. 7800basic at 528K puts the incgraphic
  block of banks ≥17 at $8000 (over the code), so `gen_cutscenes.py` writes those banks' $A000 (picture, stripe)
  and $B000 (portraits) blocks itself (`own_blocks`) and echoes the real room before $A000.

## ROM free (bytes)
1: 101 · 2: 188 (title code: ~1266 before $B700) · 3: 699 · 4: 275 · 5: 651 · 6: 789 · 7: 258 · 8: 90 ·
9: 2474 · 10: 341 · 11: 950 · 12: 2388 · 13: 2955 · 14: 2680 · 15: 2334 · 16: 2147 ·
17–21: ~2.7–3.0K before their graphics (ignore 7800basic's "183" for them) · 22–32: empty · 33: 0.

## Backlog
- [ ] Confirm the web player (js7800_astrocart) on the 528K cart: title, a briefing (start at STAGE 2), high scores, jukebox.
- [ ] Jukebox, maybe: story art for the story tracks (their own banks hold the pictures; needs a 96-line layout).
- [ ] Portraits: blink / mouth flap while the text types (portrait DLs are in RAM at $1C00).
- [ ] Neon Spires picture: 15 objects in its busiest zone (others ≤13); fine on screen, could be simplified.
- [ ] Cutscenes: per-zone background gradients (more NMIs; risky, see d7fcb2a).
- [ ] Pre-existing: the last overscan line (243) is half-painted the picture's background in every cutscene.
- [ ] Pre-existing: "SCORCHED SANDS" (14 chars) in a briefing's header reaches the screen's right edge.

## Verify a cutscene change
1. `.venv/bin/python tools/cutscene7800.py check storyboard/panels/<name>.png`
2. `.venv/bin/python tools/gen_cutscenes.py && tools/build.sh`
3. Play script: `300 press P1 Button 1`, `310 release P1 Button 1`, `700 snap`, then a press/snap per page →
   `tools/play.sh script.txt out` (prologue on the release ROM; other scenes with `GF_DEFINES="STAGEnTEST"` and
   `ROM=build/gammaforce-test.a78`; briefings: STAGE2/3/4/5/7TEST). The high score table shows at frame 760 on the title.
4. Retake affected manual shots (`make_manual.py --shots` retakes all and gameplay ones drift: keep only the ones
   you meant to change), then `.venv/bin/python tools/make_manual.py` for the PDFs.
