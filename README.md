# The Red Room: character sprites (LPC, CC-BY-SA)

The character sprite sheets of **The Red Room**, a horror game by **GG Vibes Games** after the story by H. G. Wells (1896).
Game page: https://gg-vibes-games.itch.io/the-red-room

The protagonist, the old man and the old woman are made of **Liberated Pixel Cup (LPC)** parts, put together with the
[Universal LPC Spritesheet Character Generator](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator)
and edited for the game. Some of those parts are licensed CC-BY-SA only, so the sheets as edited for the game are shared here
under the same licence.

This repository holds **only the sprite sheets**, exactly as the game uses them. The game's code and its other assets are not here
and are not covered by this licence.

## Files

All sheets use 64 x 64 px frames, rows facing up, left, down, right. The walk sheets have 9 columns (column 0 standing,
1-8 walking); the idle and sitting sheets have 4 columns: at rest, breathing in (upper body 1 px higher), blinking, both.

| File | What it is |
|---|---|
| `sprites/lpc_protagonist_walk.png` | Protagonist, walk (4 rows). |
| `sprites/lpc_protagonist_candle.png` | Protagonist holding a candle (12 rows): rows 0-3 arms still, rows 4-7 one hand cupped round the flame, rows 8-11 the hand on its way up. The arms in rows 4-11 were drawn for the game. |
| `sprites/lpc_protagonist_candle_front.png` | The layer drawn over the candle for the sheet above (same 12 rows): the hand cupping the flame and the fist on the candle's dish. |
| `sprites/lpc_old_man_walk.png` | The old man with the cane, walk (4 rows). |
| `sprites/lpc_old_woman_walk.png` | The old woman, walk (4 rows). |
| `sprites/lpc_old_woman_shawl.png` | The old woman with her white cap recoloured into a dark wool shawl (4 rows). |
| `sprites/*_idle.png` | Standing still, for each sheet above with the same name (same rows): breathing and blinking, made from that sheet's standing frame and the LPC "closed eyes" face. |
| `sprites/lpc_protagonist_sit.png` | Protagonist sitting on a chair (4 rows), from the LPC sit parts; his coat is the LPC Cardigan recoloured like the frock coat, over the Longsleeve 2 Buttoned shirt. |
| `sprites/old_woman_rocking.png` | 40 x 52 px: the old woman (from the shawl sheet) sitting in a side-view rocking chair. |
| `sprites/old_woman_rocking_look.png` | The same, her head turned to the viewer. |
| `portraits/*.png` | 48 x 48 px: the faces shown in the dialogue box, each cut from that character's walk sheet (standing, facing down) and doubled; `granny` is the old woman, `thief` the protagonist darkened. `<name>_<expression>.png` (happy, sad, angry, shock, shame) are cut the same way from `faces/`. |
| `sprites/lpc_<name>_walk.png` | Prologue characters (full game, in development): colonel, mrs_vernon, guest_young, guest_stout, guest_lady_a, guest_lady_b, butler, innkeeper, bar_man, coachman, wife (the innkeeper's wife), child (the protagonist as a boy), mother, and the inn's people patron_farmer, patron_old, patron_drover, patron_woman, patron_shepherd, patron_farmhand, patron_carter, patron_wife, barmaid (the serving girl), potboy, pianist, dancer_m1, dancer_f1, dancer_m2, dancer_f2 (two couples dancing), patron_smith, patron_clerk, maid_bess (a second serving girl). Walk (4 rows). |
| `sprites/lpc_<name>_<action>.png` | One row of 64 x 64 frames, facing down unless said, made from that character's own sheet for one moment of the prologue: `butler_gong` (3 frames, striking the dinner gong), `guest_lady_a_play` (8, seated at the piano, playing), `pianist_play` (8, the inn's pianist playing), `innkeeper_wipe` (6, drying a tankard), `wife_knead` (6, kneading dough), `protagonist_match` (6, striking a match, holding it up, it goes out), `child_start` (8, the boy starts back), `child_cower` (8, the boy crouched against the wall), `child_reach` (8, the boy on tiptoe, reaching up), `child_take` (8, the boy taking a glass from a table), `child_pump` (8, the boy working a pump handle, seen from the side), `mother_mouth` (8, the mother with her hand to her mouth), `mother_crouch` (8, the mother crouching down to the boy). |
| `sprites/lpc_child_push.png`, `sprites/lpc_child_push_idle.png` | The boy pushing a chair in front of him: walk and idle sheets, same rows and columns as his walk and idle sheets. |
| `sprites/lpc_child_glass.png`, `sprites/lpc_child_glass_idle.png` | The boy carrying a glass of water in one hand: walk and idle sheets, same rows as his walk and idle sheets. The `_e` sheets show the glass empty; the `_front` sheets are the fingers drawn over the glass. The glass was drawn for the game. |
| `sprites/lpc_child_glass_two*.png` | The same, holding the glass with both hands (walk, idle, empty and fingers sheets as above). |
| `sprites/lpc_maid_bess_tray_walk.png`, `sprites/lpc_maid_bess_tray_walk_idle.png` | Bess carrying a tray: walk and idle sheets, same rows and columns as her walk and idle sheets. The tray was drawn for the game. |
| `sprites/protagonist_fall.png` | 9 frames of 64 x 64 px, facing the viewer: the protagonist ducks, throws his arms over his head, falls and lies on the ground. Based on his standing frame. |
| `sprites/granny_bed.png`, `sprites/granny_bed_asleep.png` | 62 x 92 px: the old woman in her bed, awake and asleep. The bed was drawn for the game. |
| `sprites/child_bed_boy.png` | 6 frames of 44 x 68 px: the boy in bed, the blanket drawn up a little more each frame until it covers his head. The bed was drawn for the game. |
| `sprites/mother_sit.png` | 31 frames of 64 x 64 px: the mother coming to the boy's bed, sitting on its edge and stroking him; the edge of the bed is part of each frame. |
| `faces/<name>_<expression>.png` | The standing frame facing down with an LPC expression (happy, sad, angry, shock, shame) instead of the neutral face. |
| `sprites/lpc_<name>_sit.png` | The same characters sitting on a chair (1 x 4: up, left, down, right). Coats and blouses swapped for a same-colour Cardigan or plain shirt, which have sitting frames. |
| `emote/<sheet>_<expression>.png` | Each walk, idle and sitting sheet with a face on it: happy, sad, angry, shock, shame, and look_l / look_r (a glance to one side). Same size and frames as the sheet it comes from; idle and sitting: columns 2-3 repeat 0-1 (no blink while the face shows something). |
| `props/lpc-tavern/` | Unchanged copies of the [LPC] Tavern sheets (CC-BY-SA 3.0); the game uses a few pieces cut from them (glasses, bottles, bread, cheese, roast) on the Vernons' dinner table. |

The candle itself and the rocking chair's colours come from CC0 packs by Riclmbr (https://riclmbr.itch.io).

## Licence

The sprite sheets are licensed under **Creative Commons Attribution-ShareAlike 3.0 (CC-BY-SA 3.0)**:
https://creativecommons.org/licenses/by-sa/3.0/ (full text in [LICENSE](LICENSE)).
As CC-BY-SA 3.0 allows, you may also use them under CC-BY-SA 4.0: https://creativecommons.org/licenses/by-sa/4.0/

If you use them:
- credit the original LPC artists listed in [CREDITS.md](CREDITS.md), and GG Vibes Games for the edits;
- link to this licence;
- share your own changes to the sheets under the same licence.

Suggested credit line:

> Character sprites based on Liberated Pixel Cup (LPC) art by the artists listed at https://github.com/GGVibesGames/the-red-room-sprites/blob/main/CREDITS.md, edited by GG Vibes Games. CC-BY-SA 3.0.
