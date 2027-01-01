# Fighter Bomber (C64) — G1 Optimization Loop Guide

This document describes the profile-guided optimization loop, safety guards, and measured baseline hotspots for `G1` (the 3D flight engine).

## 1. The Optimization Loop

1. **Identify a hotspot:**
   - `make profile` — Per-stage cycle breakdown across all 5 flight scenarios (`runway_f111`, `air30k_tornado`, `bridge_f4e`, `tactical_mig27`, `external_f111`)
   - `make hotspots` — VICE hardware flat-profile (`prof flat 25`) for exact leaf-function cycle counts (`bridge_f4e` frame 5 by default; `make hotspots SCENARIO=external_f111 FRAME=5` for the external view)
2. **Add a unit test (recommended for math/projection/raster routines):**
   - Add a vector suite in `tests/unit_harness.py` targeting the routine address
   - Run `make unit-test` to establish baseline cycles/call
3. **Implement the optimization safely (zero address shifts!):**
   - Add a toggle flag in `src/g1/opt_flags.inc` (forced to `0` when `BYTE_EXACT_REF=1`)
   - Wrap in-place edits with `PATCH_ASSERT_AT` and `PATCH_PAD_TO` from `src/include/patch_macros.inc`:
     ```asm
     .if OPT_MY_CHANGE
         PATCH_ASSERT_AT $1d8c
         ; ... optimized 6502 code ...
         PATCH_PAD_TO    $1e49
     .else
         ; ... original byte-exact code ...
     .endif
     ```
   - `PATCH_PAD_TO` fails assembly if your code overflows, and pads if smaller—so **no downstream address, jump table, or self-modifying code target ever shifts**.
4. **Verify correctness & measure speedup:**
   - `make unit-test` — Exact register/memory equivalence + cycles/call vs `reference/`
   - `make test` — Full-frame deterministic test across 5 flight scenarios and 8 external-view sweeps (covering all 4 aircraft, scripted bank+pitch in `air30k_tornado`, and mission mode + weapon select/fire + F3 external / F7 satellite / F1 cockpit views in `tactical_mig27`):
     - Checks 3D viewport bitmaps (frames 1, 5, 7, 10) at `$8711` (race-free, before IRQ flip)
     - Checks player aircraft struct (`$7F40–$7F8F`, 80 bytes) at frame 10
     - Generates 3-panel visual diff PNGs (`build/diffs/<scenario>_frame_XX_diff.png`) on any pixel mismatch
     - Reports exact cycles/frame, PAL FPS, and `% speedup` vs baseline
     - Also runs 4 external-view pose sweeps (`poses_f111`, `poses_tornado`, `poses_f4e`, `poses_mig27`): 26 camera angles / zooms / aircraft attitudes per aircraft, every frame pixel-checked. `external_f111` alone only ever shows one aircraft pose, because the stick does not move the external camera
     - Also runs 4 held-pose sweeps (`hold_f111`, `hold_tornado`, `hold_f4e`, `hold_mig27`): 10 poses held for 4 frames each, so frames replayed by the span cache (Loop 50) are pixel-checked in both buffers. The last pose removes the aircraft without moving anything, which must not replay the old picture
     - Compares only what can reach the screen: the 14 rows of the 3D view in both buffers, plus the sprite images at `$5E00–$5FFF` outside the external view (which has all sprites off). `$6E00–$6FFF` is vertex workspace and is free to change. The satellite view is compared in full
     - Quick external-view iteration: `python3 tests/bench_and_verify.py --scenario external_f111 --scenario poses_f111` (after `make flights`); run the full `make test` before committing
   - `make baseline` rebuilds the original code and records from that, so it never captures optimized output
   - `make test-hud` — HUD flicker test. Raster interrupts reuse the HUD sprites several times per TV frame, and a late write flashes a wrong row, which `make test` cannot see. Traces every sprite register write in all 4 cockpits and checks each displayed row of sprites 0–6 in every TV frame (not X positions, colors or sprite 7). Run it after touching interrupt code, `sei` sections or sprite setup. A rare glitch needs more TV frames: `python3 tests/test_hud_flicker.py --frames 60`
   - `make test-events` — What the benchmark scenarios never reach: aerobatics in all 4 aircraft, random flight states, stall, ceiling, take-off, 5 kinds of landing, crash, ejecting, all 7 weapons, enemy fighter, missiles, mission report and menu. Flies 26 scripted scenarios in the original and in the optimized build with the same input, random numbers and frame times, and compares game state, 3D picture, panel and colours after every round (about 40 s). Each scenario also checks that its event happened. Run it after any change, also to code that looks cold. One scenario: `python3 tests/test_events.py --scenario landing_safe`. Differences that are not errors are listed with their reasons in `IGNORE` in `tests/test_events.py`
   - `make test-d64` — End-to-end 1541 D64 smoke test (`boot.prg` -> `$CD00/$CE00` streaming load of `g1.` -> 0 byte diffs -> 2 rendered frames -> external view -> mission report -> mission-end menu -> REFLY -> external view -> loader and startup code still intact -> mission end loads `s1.` and `m1.` with 0 byte diffs)
   - `make bench` — Unpinned real-time PAL FPS benchmark
   - `make verify` — Proves `BYTE_EXACT_REF=1` still matches all 11 reference segments byte-for-byte

## 2. Measured Baseline Hotspots (Unmodified G1)

### Per-Stage Breakdown (`make profile`)
| Stage | `runway_f111` (F-111F) | `air30k_tornado` (Tornado) | `bridge_f4e` (F-4E) | Role |
|---|---:|---:|---:|---|
| `render: $ca5f` | 289,160 (65.8%) | 377,361 (83.0%) | 344,472 (73.1%) | Horizon clear/fill (`$8794`/`$45e4`) + 3×3 3D terrain quadtree (`$b6d5`/`$cb2a`) |
| `render: $336b` | 90,874 (20.7%) | 34 (0.0%) | 64,163 (13.6%) | 3D buildings / bridge / runway objects |
| `render: $a63d` | 29,910 (6.8%) | 29,931 (6.6%) | 28,032 (5.9%) | Cockpit instruments / HUD overlay |
| `update ($85c8)` | 17,546 (4.0%) | 13,327 (2.9%) | 14,488 (3.1%) | Flight physics & controls |
| `render: $e56a/$ba29` | 7,045 (1.6%) | 27,539 (6.1%) | 13,246 (2.8%) | HUD / F-4E overlay |
| **Total** | **438,842 (2.25 FPS)** | **458,752 (2.15 FPS)** | **471,261 (2.09 FPS)** | |

### Top Leaf Functions in `bridge_f4e` (`make hotspots`, 474,022 cyc)
1. **`$cc44`** — 39,312 self cyc (9.8%): 3D culling / projection math inside `$ca5f`
2. **`$1d8c`** — 25,930 self cyc (6.5%): Multicolor bitmap horizontal polygon span filler
3. **`$b6d5`** — 23,389 self cyc (5.9% self, recursive terrain engine)
4. **`$45e4`** — 20,980 self cyc (5.2%, under `$8794` 65,491 incl.): Horizon clear/sky-ground fill
5. **`$b3f7`** — 18,075 self cyc (4.5%): Terrain geometry / projection inner loop
6. **`$b854`** — 10,934 self cyc (2.7%)
7. **`$22d0`** — 10,824 self cyc (2.7%): 2D line / rasterizer inner loop
8. **`$b2a7`** — 10,385 self cyc (2.6%)
9. **`$3811`** — 8,808 self cyc (2.2%): CIA1 keyboard/joystick matrix poll
10. **`$9feb`**, **`$b73a`**, **`$b766`**, **`$b5c0`**, **`$ae61`**, **`$9f60`** — ~48,000 combined self cyc

## 3. Memory & Zero-Page Budget Notes (5-Scenario `make audit-mem`)

- **Do NOT touch `$75CC–$7F3F` or `$4A80–$4BFF`!** Hardware `memmap` + static analysis proved:
  - `$7000–$7F3F` (which holds `L_797f` init code and enemy shapes at startup) is cleared by `$B8C5` and reused as runtime 3D workspace during flight.
  - `$4A80–$4BFF` (which holds the dead dev disk-saver `SAVE "G1"/"G2"` and Tornado init at startup) is overwritten with dynamic VIC-II sprite data by `$428E` during view switches (`tactical_mig27` now exercises this automatically!). Loop 50 borrows it during the external view only, see section 4.
- **Confirmed untouched RAM across all 4 planes, mission mode, views, and weapons:**
  - `$02FC–$0429` (free since Loops 53 and 54, see sections 7 and 8; Loop 55 uses `$0300–$03EC` and `$03F0–$041F`, and Loop 56 `$0420–$0429`, which leaves 7 B; `$042A–$0451` and `$0530–$058E` are the depth-sort tree)
  - `$07CA–$07FF` (**54 B** never touched at startup or flight; note `$07C8–$07C9` ARE used by Mission Mode `$DEB2`)
  - `$FECB–$FEFE` (**52 B**, tail of `g1_hi`, free since Loop 60)
  - The complete list of free blocks is in [open_items.md](open_items.md), section 1.
  - `$8129–$8164` (60 B), `$8166–$81A1` (60 B), `$822E–$82AE` (129 B) — post-init untouched (still verify static refs before claiming!)
  - `$BB80–$BC34` (181 B) — mission-end / tape `"REWIND TO SIDE 2"` region (only used on mission exit)
- **Zero Page:** nothing is known to be free. `$2d`, `$82` (Loop 55) and `$3d` (Loop 56) were the last. `make audit-mem` also reports `$4e $c7 $c9 $ca $cb` as untouched, but `$c6–$cb` are scratch of the line clipper (`$ADA1`, lines that leave the picture) and `$4e/$4f` hold an object address. `$1e/$1f` point to the pilot's record in the original; the edge routines overwrite them, see section 18.
  (Always verify static references for non-tested edge modes like pause/crash/debrief before claiming a ZP byte permanently.)
- **Resident loader (`$CD00–$CFFF`):** Free in standalone flight `.prg`s, **must remain untouched** for full `.d64` mission transitions. The mission-end menu reaches it by falling through: `$BAF1`/`$BAFC` -> `$BB3A` -> `$BB78` -> `$BB80 jmp $CD00`. Searching for callers of `$BB80` finds nothing, so do not conclude from that that it is unused. `make test-d64` checks it.

## 4. Aircraft Span Cache (Loop 50, `OPT_EXT_SPAN_CACHE`)

In the external view, drawing the aircraft costs 130,000–260,000 cycles (about 190,000 on average over random poses), and most frames repeat the previous picture exactly. The cache (`src/g1/ext_span_cache.asm`) records the spans, lines and dots of one pose and replays them.

| Frame | What happens | Cost |
|---|---|---|
| 1st with a new pose | normal drawing, pose remembered | + ~750 cycles per frame |
| 2nd with that pose | normal drawing, recorded | + 16,000–72,000 cycles (average ~38,000); about 12,000 since Loop 63, see section 17 |
| 3rd onwards | replayed | 22,000–121,000 cycles (average ~60,000) instead of the normal drawing; the first replay already pays for the recording |

- **Pose key (29 bytes):** position relative to the camera, aircraft attitude, camera matrix, landing gear, wing sweep. It is only used for model number 0 (`$37`); a lost aircraft has model `$0C` and keeps its last position, so the key alone cannot tell them apart.
- **No gain while the aircraft or camera turns**, or while the wings sweep, because the pose changes every frame.
- **Memory:** code at `$D7B0` (RAM under I/O, `$01=$34`), entry code at `$4728`, list in the cockpit's sprite images (`$4A82–$4BFF`, `$5E00–$5F7F`), which the external view does not show. `$4271` redraws those sprites on every return to the cockpit, and in doing so clears the cache's valid flag at `$4A81`.
- **Rules for code at `$D7B0`:** it may only run in the external view, whose interrupt handlers preserve `$01`. It must leave through `$4733`: switching `$01` to `$35` from inside makes it disappear under its own feet.
- A list that does not fit (about 1 pose in 100) is drawn normally.

## 5. Span Filler Loop (Loop 51, `OPT_EXT_SPAN_LOOP`)

Most polygon scanlines are narrow (0–3 full cells between the ends), so the work around a span costs as much as filling it. The filler at `$1D8C` no longer returns after each scanline: it ends with a `jmp` (`SPAN_NEXT`) into a step routine, which advances the edges and runs on into the filler until the character row is finished.

- **Step routines** (`st_dith`, `st_solid`, `st_right`, `st_vd`, `st_vs`, page `$1D`) are chosen once per trapezoid. Solid polygons (about 80% of scanlines) skip the fill toggle, and vertical left edges skip their addition.
- **Calling the filler:** A must hold x1 (`$F8`), and `SPAN_NEXT` must be set first. For a single scanline use `span_one` (`$1A57`), which returns.
- **Span cache:** replay points `SPAN_NEXT` at its own code and must put the high byte back to `$1D` afterwards.
- **Space:** the original scanline loop at `$1A57–$1A91` was unreachable and now holds helpers.
- **Gain:** about 8,000 of 199,000 cycles when drawing a turning aircraft, or 2% of the frame.

## 6. Axis-Aligned Faces in the Backface Test (Loop 52, `OPT_CULL_AXIS`)

Loop 46 made the backface test faster for aircraft but slower for runways, bridges and buildings. It dropped the original shortcut for faces whose normal lies along one axis, so those went from about 70 to 340–525 cycles each. Loop 52 puts the shortcut back.

- **Idea:** with only one normal component N, the sign of N·P is sign(N) xor sign(P) on that axis, and the other two axes need not be computed. It needs |P| >= `$100`; closer faces take the general path, which may round P to 0.
- **Where:** `cull_1axis` just before `$1CFC`, then `C1_PART2` (`$01A5–$01CF`) and `C1_PART3` (`$4704–$4713`). The last two are copied there by `boot_cull_copy` (`$7395`), called once from `g1_entry`.
- **Moved entry points:** `$1A92`, `$1B47` and `$1C3C` start 4, 9 and 51 bytes earlier than before, to collect the padding in one place. Use the labels `scan_1a92`, `left_init_1b47` and `right_init_1c3c`.

Average cycles per frame:

| Scenario | Before Loop 46 | Loop 51 | Loop 52 |
|---|---|---|---|
| `runway_f111` | 204,940 | 207,570 | 203,485 |
| `bridge_f4e` | 178,692 | 180,670 | 179,649 |
| `tactical_mig27` | 379,632 | 382,180 | 379,560 |
| `air30k_tornado` | 140,833 | 140,802 | 140,803 |

The bridge keeps about 1,000 cycles of the loss: its faces with two normal components still cost about 100 cycles more each than before Loop 46, and Loop 47 added some setup time. External scenarios pay 200–500 cycles (about 0.1%) for the extra check.

**Standalone `.prg` size:** the unpacker in `src/flight/flight_prg.asm` runs at `$CD00` and used to overwrite the end of the packed data once the file grew past that address. It now sits at the end of the file, and assembly fails if the packed data reaches `$CD00`.

## 7. Depth-Sort Tree (Loop 53, `OPT_RAM_SORT_TREE`)

Objects are sorted by distance in a binary tree and drawn farthest first. The original used 9-byte nodes with 16-bit child pointers and set up two empty child nodes per object, 342 bytes in all. The tree now uses seven byte arrays, one-byte child indices and index 0 for "no child" (133 bytes plus root and counter).

- **Size limit:** 19 objects per frame, 11 entity slots and 8 scenery records (`$0452–$04C1`). The original had a latent fault at exactly 19, where the last empty node overlapped the first scenery record; the new layout does not.
- **Entry points:** `TREE_RESET`, `TREE_INSERT` and `TREE_DRAW` in `src/g1/free_ram.inc`. `$326B` (clear everything) and `$3295` (reset per frame) are now the same routine.
- **Freed:** `$33C2–$3477` (182 B), `$02FC–$03CA` (207 B, extended to `$0429` by Loop 54) and `$715F–$717F` (33 B). The last two became usable because the startup clear at `$B8B0` now works from a table and skips them.
- **Speed:** 230–2,160 cycles less per frame, depending on the number of objects.
- **Tests:** suite `sort_tree` in `make unit-test` compares the drawing order of 120 trees with the original.

## 8. Object List for Collisions (Loop 54, `OPT_RAM_HIT_LIST`)

When an aircraft flies low, `$973C` runs the map program of its square and lists the solid objects at `$04C2`, 11 bytes each. The original reserved 209 bytes: 18 records plus one that is never kept, because filling it drops the oldest.

- **Records needed:** 9. Checked with the original code for all 225 squares on the 3 maps, in free flight and with the targets of all 8 missions (table at `$ABAF` in the mission module), with random object states.
- **New size:** 110 bytes, 9 records plus the one that is never kept. Only the three size constants in `$96F5–$9707` changed, so the overflow rule still works.
- **Freed:** 99 bytes. The object and distance arrays of the depth-sort tree moved to `$0530–$058E` and its links to `$042A–$0451`, which extends the free block at `$02FC` to 302 bytes and includes the whole page `$0300`.
- **Speed:** unchanged.
- **Tests:** suite `hit_list` in `make unit-test` compares 229 lists with the original and checks the number of records. If the maps or missions are ever changed, the limit of 9 must be checked again.

## 9. Road Pieces Outside the View (Loop 55, `OPT_ROAD_STICKY`)

Roads are chains of map opcodes `$60 $00`–`$60 $0E`. Each one moves a point by one road piece in one of 8 directions and draws the segment if it can be visible. Most segments are not: on the bridge 70 of 72 were skipped in the measured frame, at about 330 cycles each.

- **Idea:** a segment is skipped when both ends lie outside the same side of the view. After one skipped segment, the next point only has to be checked against that one side. If it is outside too, the next segment is skipped by the same rule, so the result is exact. Such a step costs about half as much.
- **Any doubt goes to the full test:** the short checks compare only the upper 16 of 24 bits and treat ties as "not outside". The step is then undone and repeated with the full test.
- **Step vectors:** the 8 directions are combined from the two vectors at `$05A3+$3F` and `$05A3+$E1` into a table at `$03F0–$041F` (808 cycles). This happens only when the view has rotated: `$B19D` clears `ROAD_VALID` (`$82`) whenever it rewrites the vectors. Sub-program `$02` also changes the low bytes and always takes the full path.
- **Where:** steps and checks at `$0300–$03EE`, copied there by `boot_cull_copy`; table and setup code at `$33C2–$3472`. Jump targets are switched by their low byte only, so the steps must stay within one page.
- **While steps are skipped, point 1 (`$A0–$A8`) is out of date.** Nothing reads it before it is written again. Overwriting it with random values at every skipped step and at the end of every chain changed nothing in 20 flights.
- **Tests:** suite `road_walk` in `make unit-test` runs 330 chains, many of them exactly on the sides of the view or at the far limit, and compares end point and visible segments with the original.

Average cycles per frame:

| Scenario | `make test`, Loop 54 | `make test`, Loop 55 | `make bench`, Loop 54 | `make bench`, Loop 55 |
|---|---|---|---|---|
| `bridge_f4e` | 179,061 | 163,270 | 189,635 | 174,031 |
| `external_f111` | 208,064 | 196,630 | 210,898 | 199,703 |
| `air30k_tornado` | 140,574 | 132,988 | 149,105 | 140,707 |
| `runway_f111` | 202,278 | 202,122 | 202,439 | 202,268 |

## 10. Fill Rows Only When Needed (Loop 56, `OPT_LAZY_ROW_FILL`)

Close to a runway, the rows below the horizon were first filled with the ground color and then covered completely by the runway surface: 5 of 7 filled rows in the measured runway frame.

- **Idea:** the horizon fill only notes how many rows at the bottom of the picture still need the ground color (`LF_ROWS`, `$3d`). A row is filled when a polygon enters it (`lf_enter`). A polygon that covers whole rows over the full width drops them instead (`vf_end`).
- **Full rows are not painted twice either:** `vf_end` also records the color of a row it covers. If the row already has that color from an earlier frame, it is left alone.
- **Everything else fills the remaining rows first** (`lf_all`): lines (`$0420`), dots (`$7172`), the end of the scenery before the objects are drawn (`$86CA`), and the view drawn at `$DDAC–$DE66`, which calls the horizon itself.
- **New code that draws into the picture before `$86CA` must call `lf_all` first** and mark its row in `dp_state`.
- **Cost:** about 150–500 cycles per frame where no row can be saved, because every line and dot checks the counter and waiting rows are filled one by one.
- **Space:** 106 B of the free RAM, which left 29 B that are always visible.
- **Crash after a mission (fixed after Loop 60):** two of the new routines were at `$715F–$717F`. The mission report draws over this area, so choosing REFLY MISSION after a report crashed. They are now at `$0D1B`, which Loop 58 freed. Without Loop 58 (`OPT_VM_SHORT_CALL = 0`) the fault is still there, because no other block was large enough.
- **Tests:** suite `frame_fill` in `make unit-test` draws 240 pictures over each other, with random horizons, polygons, clipped lines and dots, and compares every byte with the original. It found all 12 faults planted in the new code, and the stale dots below when that fix was taken out.

Average cycles per frame. The dot fix below comes before this loop and is included in both columns:

| Scenario | `make test`, before | `make test`, Loop 56 |
|---|---|---|
| `runway_f111` | 201,673 | 196,039 |
| `tactical_mig27` | 375,148 | 367,797 |
| `hold_mig27` | 283,790 | 278,288 |
| `poses_mig27` | 410,677 | 408,159 |
| `bridge_f4e` | 163,222 | 163,484 |
| `external_f111` | 196,630 | 196,773 |
| `air30k_tornado` | 132,989 | 133,203 |
| `poses_f111` | 306,785 | 307,231 |

**Stale dots (fixed before this loop):** dots drawn at `$B129` (distant aircraft, explosions, map dots) did not mark their row as changed, so since Loop 44 they could stay on the screen in later frames. `$B139` now marks the row of every dot. No scenario of `make test` draws such a dot; `frame_fill` does.

## 11. Index for the Map Programs (Loop 57, `OPT_TILE_INDEX`)

The scenery of each map square is a small program. `$EA00–$F467` holds 64 of them, their sub-programs and a 256-entry pointer table.

- **Idea:** many squares share a program, and the programs are stored in order. So the table only needs the low byte of each program; the high byte follows from the number of the program (`TILE_FIND`).
- **Source:** the programs are now in `src/g1/tile_programs.asm` with labels, packed against `$F468`. They can be moved and edited; the raw bytes are only used when the flag is off.
- **Freed:** 116 B in one block.

## 12. One-Byte Calls (Loop 58, `OPT_VM_SHORT_CALL`)

All original opcodes are even. The most frequent one, `$60 nn` (call a sub-program), is now a single odd byte.

- **Opcode loop:** rewritten at `$BD02`. The table of handlers moved from `$0D1B` to a page boundary (`$EB00`), which also makes every dispatch faster.
- **Freed:** the old table at `$0D1B–$0D8E` (116 B) and the second byte of every call in the map programs.

## 13. One-Byte Vector Operations (Loop 59, `OPT_VM_SHORT_OPS`)

The 39 most frequent combinations of operation and operand in the map programs get a code of their own (`$AF–$FB`, odd). `vm_short_key` maps a code back to the original pair.

- **Opcode `$42 nn` keeps its two bytes:** the game overwrites `nn` in place when an object is destroyed.
- **Free codes:** `$FD` and `$FF`.
- **Freed:** together with Loops 57 and 58 one block of 745 B, `$EC20–$EF08`.

**Tests for Loops 57–59:** suite `tile_programs` in `make unit-test` runs the programs of all 256 squares twice, the second time with changed object numbers. All 1,343 operations decode to the original ones, and the object lists of all missions on all maps are the same. `road_walk` and `hit_list` also run the new code. The suites found all 14 faults planted in it.

## 14. Generated Code Is Built Once (Loop 60, `OPT_RAM_BOOT_SETUP`)

Three pieces of generated code (`$0100`, `$0161`, `$07CA`) were rebuilt at every flight start, although nothing destroys them. They are now built once by `boot_fast_code`, which lies in memory that the flight overwrites.

- **Freed:** the setup code at `$FECB`, `$B40B`, `$B7B6`, `$CCCE` and `$B8F1`, and an unused table at `$BF2B–$BF5C`.
- **Limit:** 52 B are left for more startup code, `$7598–$75CB`.

Average cycles per frame in `make test` for Loops 57–60 together. The speedup is a side effect of the faster dispatch:

| Scenario | Loop 56 | Loop 60 |
|---|---|---|
| `runway_f111` | 196,039 | 195,264 |
| `air30k_tornado` | 133,203 | 131,352 |
| `bridge_f4e` | 163,484 | 160,593 |
| `tactical_mig27` | 367,797 | 368,345 |
| `external_f111` | 196,773 | 195,184 |
| `poses_f111` | 307,231 | 304,996 |
| `hold_mig27` | 278,288 | 277,255 |

## 15. Drawing Visible Road Segments (Loop 61, `OPT_ROAD_DRAW`)

At 30,000 ft most road pieces are visible, and roads took 70% of the measured frame. A drawn piece went through the general path for polygon corners, at about 590 cycles per projected point.

- **Direct projection:** `src/g1/road_draw.asm` reads a road point from where it already is (`$97–$9F` or `$A0–$A8`). The general path first copied it to `$20–$28`, added offsets that are always zero for roads, and stored the result in the polygon buffers. Nothing reads those after a road: overwriting them with random values after every chain changed nothing in 20 flights.
- **First piece of a visible stretch:** both ends are projected directly.
- **Cheaper exchange:** each point is used by two pieces. If both ends lie in 0–255, only the two low bytes are exchanged (`RD_BIG`).
- **General path kept** for pieces with an end behind the viewer (`rw_general`).
- **Limit:** the original keeps the difference of the two ends in 16 bits. Road pieces are at most 23,296 units long along one axis, so this never overflows. Longer pieces would look different from the original.
- **Space:** 197 B at `$EC20`; 18 B became free at `$3CB0`.
- **Tests:** suite `road_draw` in `make unit-test` compares every line and dot of 400 chains with the original, many of them close to or behind the viewer, or drawn in the satellite view, which leaves nothing out.

Average cycles per frame in `make test`:

| Scenario | Loop 60 | Loop 61 |
|---|---|---|
| `air30k_tornado` | 131,352 | 119,077 |
| `bridge_f4e` | 160,593 | 160,190 |
| `external_f111` | 195,184 | 195,216 |
| `hold_tornado` | 250,551 | 243,942 |
| `runway_f111` | 195,264 | 195,263 |
| `tactical_mig27` | 368,345 | 361,795 |

## 16. Projecting Aircraft Corners With 16 Bits (Loop 62, `OPT_PROJ16`)

The general path adds and divides 24-bit numbers, although all but a few corners of an aircraft fit in 16 bits.

- **Fast path:** `src/g1/proj16.asm` (`pj_fast`) handles one corner in about 410 cycles instead of about 530, with the same tables and the same rounding.
- **Check once per polygon:** the part position `$20–$28` is written in too many places to check it there. The corner loop at `$15A1` therefore starts with `pj_check`, which tests the position and patches the call at `$15BA` to `pj_fast` for the other corners.
- **General path kept:** a corner that overflows, lies behind the viewer, or has a result of 256 or more starts again at `$A1EC`.
- **Corners at the center:** on the runway more than half of the corners end up exactly at the center of the screen. The old path had a shortcut for them, and without one the runway became 1.5% slower. `pj_ctr` (`$0D3C`) recognizes them before any division.
- **Space:** 506 B at `$ECE5`, 75 B at `$0D3C`, 36 B at `$BF2B`. X and Y have their own copies of the division. Sharing one would save roughly 100 B and cost about 20 cycles per corner.
- **Tests:** suites `corner_loop` and `corner_front` in `make unit-test`. Beyond them, about 180,000 random corners gave the same results as the original.
- **Flight files:** the packed data no longer fit below `$CD00`. The scenario block moved to the end of the file, and `tools/pack_flight.py` now searches for the cheapest sequence of matches instead of always taking the longest. That saves about 750 B and takes about 5 s. The disk image still uses the old method.

Average cycles per frame in `make test`:

| Scenario | Loop 61 | Loop 62 |
|---|---|---|
| `runway_f111` | 195,263 | 191,778 |
| `air30k_tornado` | 119,077 | 119,078 |
| `bridge_f4e` | 160,190 | 156,602 |
| `tactical_mig27` | 361,795 | 356,559 |
| `external_f111` | 195,216 | 192,724 |
| `poses_f111` | 304,990 | 299,238 |
| `poses_tornado` | 310,948 | 303,324 |
| `poses_f4e` | 298,875 | 292,013 |
| `poses_mig27` | 406,604 | 398,055 |
| `hold_f111` | 236,506 | 234,291 |
| `hold_tornado` | 243,942 | 240,676 |
| `hold_f4e` | 224,635 | 221,734 |
| `hold_mig27` | 277,255 | 273,827 |

## 17. Recording Edges Instead of Spans (Loop 63, `OPT_EXT_EDGE_LIST`)

The slowest frames of the external view were the ones in which the cache (section 4) records a picture. In turns the aircraft often keeps its pose for just two frames, so many recordings were never replayed: 25 of 40 in a test with short stick movements.

- **Recording later does not help:** a replay saves about four times what a recording costs. Waiting one more frame, or until the stick is centered for two frames, made calm flight 5–9% slower on average.
- **Cheaper recording instead:** the polygon filler works in traps, that is, some lines with one slope per side. `src/g1/ext_edge_list.asm` stores those (about 70 records per picture) instead of a difference for each of the 200–300 spans. Recording costs about 12,000 extra cycles instead of about 30,000.
- **Replay:** the records go back into the filler at `$1AC2`. While replaying, the `jmp` at `$1B37` that ends every trap leads back to the list. Short traps have more overhead than single spans had, so a replay takes about 6,500 cycles longer (about 4% of these frames, the fastest ones in the external view).
- **Hooks while recording:** `$1CFC` (polygon), `$1AC2` (trap), `$1A57` (single line), `$AE61` (line), `$B139` (dot). The records are written through `$5F/$60`, which belong to the slope division.
- **List size:** 450–550 B on average, with room for 766 B. A picture that does not fit is drawn normally, as before. Of 344 test poses, 8 that did not fit before now do, and none the other way round.
- **Memory:** 14 B less code at `$D7B0`, no change in `g1_lo`.
- **Line numbers in `$de`:** the view uses 88–199. The first version assumed 72–183, which went wrong only for polygons starting in the top 16 lines. No simulated flight showed it, `hold_f111` and `hold_tornado` did.
- **Tests:** besides `make test`, 3,441 frames in simulated flights and held poses had the same picture and the same row marks as the build before.

Simulated turns with short stick movements, 40 frames each, CPU cycles of the slowest frame:

| Aircraft | Loop 62 | Loop 63 |
|---|---|---|
| Tornado | 355,533 | 328,322 |
| F-4E | 358,330 | 337,562 |
| F-111F | 387,644 | 351,308 |

`make test`, cycles per frame. Where the cache neither records nor replays, nothing changes:

| Scenario | Average, Loop 62 | Average, Loop 63 | Slowest, Loop 62 | Slowest, Loop 63 |
|---|---|---|---|---|
| `tactical_mig27` | 356,559 | 352,189 | 770,494 | 751,204 |
| `external_f111` | 192,724 | 197,076 | 313,852 | 300,303 |
| `hold_f111` | 234,291 | 230,207 | 410,126 | 368,110 |
| `hold_tornado` | 240,676 | 237,716 | 414,853 | 379,846 |
| `hold_f4e` | 221,734 | 219,109 | 404,987 | 367,179 |
| `hold_mig27` | 273,827 | 272,887 | 508,415 | 468,789 |

## 18. Pitfalls Found While Surveying RAM

- **RAM that a flight leaves alone may still be overwritten by the screens after it.** The mission report and the mission-end menu draw over `$715F–$717F`, and REFLY MISSION starts the next flight without loading anything. `make test-d64` now goes through both screens and compares most of the code placed at startup. Anything new that is copied to RAM at startup must be added to `FAST_CODE` in `tests/test_d64.py`.

- **"Untouched" in a flight is not free.** The counter of Loop 56 was first at `$C7`, which `make audit-mem` reports as untouched and which passed `make test`. The line clipper saves coordinates there when a line leaves the picture; only random flights showed it. Search the code for indexed accesses that reach the address, too (`sta $c6,x`).

- **Padding that is executed must be `$EA`.** `PATCH_PAD_TO addr, $00` after code that runs on fills the gap with `BRK`, which enters the raster interrupt handler at the wrong time. Loop 37 did this at `$3A91`: with a weapon selected, two `BRK`s per frame broke the HUD in about 7% of TV frames, on all four aircraft. Pixel and state comparisons do not see it; `make test-hud` does.
- **A variable can live between frames without any test noticing.** `make test-events` found five faults that all other tests had passed, some for dozens of loops:
  - **Enemy fighter (since Loop 30):** the game hung as soon as one appeared. The object spawner used `.byte $2c` (BIT abs) to skip a `jsr`, but that skips 2 bytes and a `jsr` has 3. Use the trick only for 2-byte instructions.
  - **Pilot's record (since the edge routines of Loops 11–20):** `$1e/$1f` hold its address from the start of a flight to the menu after it, but the edge routines use them as scratch. Missions flown and kills went to `$06ff` + n, the menu and the missile probability used wrong values. `OPT_KEEP_PILOT_REC` sets the pointer again where it is needed.
  - **Lock box of Sidewinder and Aphid:** its X position `$54` is kept from frame to frame, but the horizon code uses it as scratch, so the weapon locked on late or not at all. It is now in `LOCK_X`.
  - **Target box of Maverick, Kerry and bombs:** missing from the picture or in the wrong place, because our `$b166` destroys Y and the original keeps it.
  - **Touchdown:** the "on the ground" flag `$d7` was set one frame early, so a landing with gear up crashed one frame early.

  Before using a byte as scratch, ask not only "does this frame need it?" but "does the next one?".
- **One known difference in the picture:** if the horizon enters the window exactly at its lower left corner, the original adds a stray polygon corner (`$458e` stores x as y) and draws a column of one pixel at the left edge, the optimized build none. About 3 of 6,000 random attitudes in the main view; the artificial horizon uses the same routine.
- **VICE `memmapshow` is incomplete for code:** it marks only the first byte of each instruction, and it does not record instruction fetches at `$A000` and above. `make audit-mem` relies on it, so check any area it reports as unused in another way. Data reads and writes are recorded correctly.
