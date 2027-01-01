# Fighter Bomber (C64) — Open Items & Optimization Roadmap

*Snapshot as of Loop 63 (`OPT_EXT_EDGE_LIST`).*

## 1. Current Status Snapshot

### Verified Performance (`make test`, `fixed_dt=True`, 13/13 PASS — `0 px, 0 state`)
| Scenario | Original Ref | Current | PAL FPS | Speedup | Notes |
|---|---:|---:|---:|---:|---|
| `runway_f111` | 438,815 | **191,778** | **5.14** | +56.30% | Cockpit on runway |
| `air30k_tornado` | 458,835 | **119,078** | **8.27** | +74.05% | Cockpit 30k ft + bank/pitch (3.85×) |
| `bridge_f4e` | 471,297 | **156,602** | **6.29** | +66.77% | Cockpit over bridge |
| `tactical_mig27` | 639,605 | **352,189** | **2.80** | +44.94% | Mission mode + view switches + fire |
| `external_f111` | 475,734 | **197,076** | **5.00** | +58.57% | F3 external view over bridge (span cache active) |
| `poses_f111` | 456,743 | **299,238** | **3.29** | +34.48% | 26 unique external poses (no cache hit) |
| `poses_tornado` | 494,016 | **303,324** | **3.25** | +38.60% | 26 unique external poses |
| `poses_f4e` | 451,867 | **292,013** | **3.37** | +35.38% | 26 unique external poses |
| `poses_mig27` | 558,979 | **398,055** | **2.48** | +28.79% | 26 unique external poses |
| `hold_f111` | 440,782 | **230,207** | **4.28** | +47.77% | 10 held poses × 4 frames (min `73,410`) |
| `hold_tornado` | 494,209 | **237,716** | **4.14** | +51.90% | 10 held poses × 4 frames |
| `hold_f4e` | 429,288 | **219,109** | **4.50** | +48.96% | 10 held poses × 4 frames (min `71,876`) |
| `hold_mig27` | 516,661 | **272,887** | **3.61** | +47.18% | 10 held poses × 4 frames |

### Current Free RAM Budget (`src/g1/free_ram.inc`) — **312 B remaining**
- **Always-visible (`$01=$35`): `245 B`** (898 B after Loop 61)
  - `$FECB–$FEFE` (`52 B`) and `$EF02–$EF08` (`7 B`), both in `g1_hi`, so code there is assembled separately from `g1_lo`.
  - `$CCCE–$CCE5` (`24 B`), `$B40B–$B41E` (`20 B`), `$B7B6–$B7C7` and `$3CB0–$3CC1` (`18 B` each), `$EAF2–$EAFF` and `$BF4F–$BF5C` (`14 B` each), `$CB70–$CB7C` (`13 B`), `$B8F1–$B8FB` (`11 B`), `$3D2C–$3D35` (`10 B`), `$0D87–$0D8E` (`8 B`)
  - Fragments inside the loaded image: `$3473–$3477` and `$B6D5–$B6D9` (`5 B` each), `$B6CF–$B6D2` (`4 B`), `$BD19–$BD1A` (`2 B`), `$C2CE` (`1 B`).
  - Not part of the loaded image, so code for them must be copied in at startup: `$02FC–$02FF` (`4 B`), `$03ED–$03EF` (`3 B`), `$07FA–$07FF` (`6 B`), `$4714–$4715` (`2 B`). `$058F–$0592` (`4 B`) is cleared at flight start. There are 52 B left for more startup code (`$7598–$75CB`).
  - `$715F–$717F` is free during a flight only: the mission report overwrites it, and it is cleared at flight start.
- **Under I/O (`$01=$34`): `67 B`**
  - `$DABD–$DAFF` (remainder of Loop 36's `848 B` `$D7B0–$DAFF` pool after the span cache code, `781 B`); only usable in the external view.
- **The other structural arenas are full:** `$9900–$9A21` (1 B spare), `$C1EE–$C34C` (1 B spare), `$4724–$473F` (0 B spare).
- **Zero page:** nothing known to be free (see section 3 of [optimization_loop.md](optimization_loop.md)).

---

## 2. Immediate Housekeeping & Pending Verification

- [x] **Commit Loops 50–52** (`88a232e`, `1d48ccf`, `dc37184`). `make verify`, `make unit-test`, `make test`, `make bench` and `make test-d64` pass; no orphaned `x64sc`.
- [x] **HUD flicker check on Loops 50–52:** no wrong rows in 1,500–2,300 TV frames per loop across all 4 cockpits (`make test-hud`, see section 6).
- [x] **HUD fault with a weapon selected (since Loop 37):** executed `BRK` padding at `$3A91` broke the HUD in about 7% of TV frames. Fixed, and `make test-hud` now also runs with a weapon selected.
- [x] **Cockpit/object regression from Loops 46–51:** caused by Loop 46, which dropped the original backface shortcut for axis-aligned faces. Loop 52 restores it (see section 6 of [optimization_loop.md](optimization_loop.md)):
  - `runway_f111`: `204,940 -> 207,570 -> 203,485`
  - `bridge_f4e`: `178,692 -> 180,670 -> 179,649`
  - `tactical_mig27`: `379,632 -> 382,180 -> 379,560`
- [ ] **Remaining `bridge_f4e` gap (`+957` cyc, low priority):** faces with two normal components cost about 100 cycles more each than before Loop 46, and Loop 47 added some setup time.
- [x] **Stale dots (since Loop 44):** a distant aircraft drawn as a single dot could leave dots behind in later frames. Fixed in `06f50fd`; the unit suite `frame_fill` now covers it.
- [x] **Crash after REFLY MISSION (since Loop 56):** the mission report overwrote code at `$715F–$717F`, so the next flight crashed. Fixed by moving the code to `$0D1B`; `make test-d64` now goes through the report and the menu.
- [x] **Clean up documentation:** scenario counts in [docs/optimization_loop.md](optimization_loop.md), `F3` note for `make run-external` in [README.md](../README.md).
- [ ] **Flag consistency:**
  - Document remaining implicit flag dependencies in [src/g1/opt_flags.inc](../src/g1/opt_flags.inc) (e.g. `OPT_STRUCT_DELTA_HUD_8794 -> OPT_FAST_HUD_8794_8973_9AC5`, `OPT_STRUCT_TERRAIN_WALKER -> OPT_RAM_COMPACT_3200_3FFF`, `OPT_STRUCT_PROJ_CACHE_LUT -> OPT_RAM_COMPACT_8F54_9AC4`, `OPT_STRUCT_DIRTY_CLEAR_SPAN -> OPT_RAM_COMPACT_BF00_C4FF`) so single-flag bisection always builds cleanly.

---

## 3. RAM Reclamation Wave 2 (Prerequisite for Wave 2 Structural Optimizations)

Loops 53 and 54 raised the always-visible space from 8 B to 529 B, and Loops 55 and 56 used it up. Loops 57–60 raised it again from 29 B to **1,077 B**, 745 B of it in one block. Loop 61 used 197 B of that block and Loop 62 another 617 B in three places, **281 B** are left. The largest single piece is 52 B, so the next structural optimization needs more RAM first.

- [x] **Smaller depth-sort tree** (Loop 53, section 7 of [optimization_loop.md](optimization_loop.md)).
- [x] **Shorter object list for collisions** (Loop 54, section 8 of [optimization_loop.md](optimization_loop.md)).
- [x] **Map programs** (Loops 57–59, sections 11–13 of [optimization_loop.md](optimization_loop.md)): shorter pointer table, one-byte calls and one-byte vector operations.
- [x] **One-time setup of generated code** (Loop 60, section 14 of [optimization_loop.md](optimization_loop.md)).
- [ ] **Object programs (`$F468–$FECA`, 2,659 B):** about 150 three-byte operations `$4C`/`$4E` and 31 calls could be shortened in the same way. Needs a full list of the programs and everything that points into them.
- [ ] **Smaller polygon vertex buffers (`$0200–$02FB`), at most 70 B.** Seven arrays with two halves of 18 entries; 8-corner faces need up to 13 after clipping. Would extend the `$02FC` block, but touches about 60 instructions in the polygon code, and rounding while clipping may need more than 13.
- **Ruled out:** code that must run at every flight start (`$851E`, `$B8B0`, `$E7E2`, …): the mission-end menu's REFLY MISSION runs it again without loading from disk. Packing the menu and debrief code and texts: 1,345 B become about 1,120 B, less the memory to unpack them into.

- [ ] **Compact remaining cold code regions (with VICE equivalence fuzz tests for every compacted cold routine).** Low yield: sharing repeated code across all cold regions would save only about 210 B, scattered over some 60 places, and there are almost no duplicated tables. Only worth it if nothing else is left.
  - `$4000–$44CE` — instrument/panel setup and cold UI helpers
  - `$8516–$8793` — main-loop init, pause, and view/mission setup glue
  - `$C500–$C9F0` — cold world/mission/text/debrief helpers
  - `$E000–$E9FF` — high-RAM cold init & scenario placement tables (note `$E92B` bridge start, etc.)
- [ ] **Offload cold routines to RAM under I/O (`$D000–$DAFF`)** or compress remaining cold text/tables (while strictly preserving all protected live regions):
  - **DO NOT TOUCH:** `$0200–$07C9` (live BSS), `$4A80–$4BFF` & `$5E00–$5F7F` (cockpit sprites; borrowed by Loop 50 in external view only), `$4C00–$82AE` (workspace + entity pool + flight trail), `$BB3A–$BC7A` (mission-end menu & loader fallthrough), `$CD00–$CFFF` (resident D64 loader), `$DB00–$DBFF` (View 1 RLE + Mission Report debrief text).

---

## 4. Bit-Exact Structural Optimization Wave 2 (`0 px / 0 state` diff)

Estimated remaining bit-exact headroom: **~10–25%** across scenarios (target: `air30k_tornado` **~7.8–8.5 FPS**, `bridge_f4e` **~6.2–6.6 FPS**, `runway_f111` **~5.2–5.6 FPS**, `external_f111` **~5.5–6.2 FPS** cached / `poses_*` **~3.8–4.5 FPS**).

- [x] **3D VM bypass Part 2** (Loop 55, section 9 of [optimization_loop.md](optimization_loop.md)): `-15.8k` cyc/frame on the bridge, `-11.4k` in the external view, `-7.6k` at 30,000 ft. The time was not in the interpreter itself but in road pieces outside the view.
- [x] **Faster opcode dispatch** (Loop 58): aligned handler table and a shorter opcode loop. Loops 57–60 together save 0.4–1.8% of the cycles per frame (`tactical_mig27` unchanged).
- [x] **Visible road segments** (Loop 61, section 15 of [optimization_loop.md](optimization_loop.md)): `-12.3k` cyc/frame at 30,000 ft. The rest of the road cost is spread over division, steps and line drawing, without a single large item.
- **Dropped (2026-12-16): refresh the scenery in portions during external-view turns (approximate).** Too little gain for the lag and memory it costs. The idea was to redraw half of the map squares from the last frame's lines. Simulated after Loop 63 (48 turning frames per scene, savings on the slowest quarter, not built):
  - `6.2%` at 30,000 ft (Tornado), where lines move at most 1 px per frame; `2.4%` (F-4E) and `3.3%` (F-111) low over the ground, where only the squares that draw nothing can wait. The earlier estimate of 10% was too high.
  - Needs room for code and a line list, which is not free today.
  - The squares that draw nothing (2,000 to 16,000 cycles each) are really inside the view; what stands on them is too far away or outside the picture. So an exact test for whole squares finds nothing to skip.
  - The first line of a frame looks expensive (up to 21,000 cycles) because the ground rows are filled at that moment (Loop 56). Clipping a road that passes under the viewer costs roughly 4,000 to 6,000 cycles.
- **Where the slowest quarter of external-view turns spends its time** (F-111 / Tornado, after Loop 63): drawing spans 19% / 17%, projecting corners `$15a1` 9% / 7%; then nothing above about 6%: frame logic `$85c8` 6% / 6%, multiplications `$9f68` 5% / 5%, backface test `$30ef` (124 faces) 5% / 5%, part matrices `$2cb8` 4% / 5%.
- [ ] **Uncached 3D aircraft model pipeline (`poses_*`: `307k–411k` cyc / `2.4–3.2 FPS`):**
  - Whenever the aircraft banks/pitches, sweeps wings, or the camera orbits, Loop 50's span cache cannot replay and full 3D aircraft rendering dominates (`$336B` / `$BCBE` / `$2C0E` / `$2B8D` / `$0D8F` / `$197D` / `$1D8C`).
  - Optimize vertex transformation/reuse, backface culling, and polygon scanline rasterization for multi-face aircraft models.
  - [x] Projecting corners (Loop 62, section 16 of [optimization_loop.md](optimization_loop.md)): `-5.8k` to `-8.5k` cyc/frame in `poses_*`.
  - Measured after Loop 61, share of a frame for F-111 / MiG-27: filling and edges 30% / 28%, interpreter 10% / 9%, building corners 6% / 9%, backface test 7% / 6%, clipping 6% / 6%. No large single item.
- [x] **Cheaper recording in the span cache** (Loop 63, section 17 of [optimization_loop.md](optimization_loop.md)): the slowest frames in simulated external-view turns are 6–9% shorter.
- [ ] **Faster span-cache replay (`$4728` / `$D7B0`), low priority:** replays are already the fastest frames of the external view.
  - Since Loop 63 a replay costs about 6,500 cycles more than before. Short traps (5 lines or fewer, about 70%) have the most overhead.
- [x] **Fill rows only when needed** (Loop 56, section 10 of [optimization_loop.md](optimization_loop.md)): `-5.6k` cyc/frame on the runway, `-7.4k` in `tactical_mig27`; `+0.1k` to `+0.5k` where no runway is close.
- **Polygon edge steps and projection, measured for Loop 56, low priority:** polygons take about 54,000 cycles of a runway frame and projection about 21,000 (64 calls). No single step stands out any more; each remaining idea (division special cases, dispatch, projection setup) is worth less than 1% of a frame. About 32,000 cycles of a frame are lost to the video chip and cannot be saved.
- [ ] **Fill only the changed quarters of a row:** of the rows the horizon fill still clears, 59–62% of the quarters already have the right color on the bridge and in the external view, 33% at 30,000 ft. At most about 5,000 cycles, less the cost of tracking quarters.
- [ ] **Tactical / view-switch peak-frame cleanup (`$9EE6`, `$35DA`, `$E68B`, `$C827`):**
  - `tactical_mig27` still hits `807.8k` cyc peak frame during view switches & text/RLE redraws.

---

## 5. Non-Pixel-Perfect / "Fast Mode" Optimizations (Group 2 — Opt-In Flags)

Must be gated behind opt-in flags (keeping `BYTE_EXACT_REF=1` 11/11 and the bit-exact build intact) with screenshot/tolerance checks added to `tests/bench_and_verify.py`.
Projected headroom: **+25–45% further** (`air30k_tornado` **~9.5–11+ FPS**, `bridge_f4e` **~8.0–9.5 FPS**, `runway_f111` **~6.8–8.0 FPS**).

- [ ] **`OPT_FAST_LOD` — Terrain LOD / far-tile culling:** Skip distant road/tree/detail sub-tiles beyond a Z threshold (`-20k to -40k` cyc).
- [ ] **`OPT_FAST_RECIP16` — 16-bit `1/Z` reciprocal LUT:** Replace exact 24/16-bit division with table lookup + multiply (`-12k to -25k` cyc, ±1 px tolerance).
- [ ] **`OPT_FAST_CLIP16` — Single-pass 16-bit clipper & byte-aligned far polygons:** Simplifies clipping and sub-byte mask work on distant faces (`-6k to -12k` cyc).
- [ ] **`OPT_FAST_NOVBL` — VBlank-free swap + 25 Hz SID/keyboard poll:** Reduces fixed IRQ/SID/wait overhead (`-5k to -12k` cyc; verify no tearing or input lag).
- [ ] **`OPT_FAST_HALF_RES` (optional) — Reduced viewport or 2×1 scanline doubling:** Halves fill work at the cost of vertical resolution (`-15k to -25k` cyc).

---

## 6. Testing & Verification Hardening

- [x] **Automate high-G aerobatic physics regression test:** part of `make test-events` ([tests/test_events.py](../tests/test_events.py)): 200 rounds of dives, pull-ups, turns and rolls in each aircraft, 260 random flight states, stall, ceiling. With the fault fixed in `8fe0bd3` put back, 19 of 26 scenarios fail.
- [x] **Automate the HUD flicker test:** `make test-hud` ([tests/test_hud_flicker.py](../tests/test_hud_flicker.py)) checks every displayed HUD sprite row in all 4 cockpits. It fails on the build before `33678bf` (7–12 bad TV frames per cockpit, line `$64`) and passes on the original game.
- [x] **Expand cold-gameplay feature coverage:** `make test-events` also flies take-off, landings, crash, ejecting, all weapons, enemy fighter and missiles, mission report and menu. It found five faults, among them a hang whenever an enemy fighter appeared; all are fixed (see section 18 of [optimization_loop.md](optimization_loop.md)).
- [ ] **Optional crack-text removal build flag (`S1` `$C3EE`):** `src/s1/s1_lo.asm` currently preserves the F4CG crack string verbatim for `BYTE_EXACT_REF=1`; if desired for a clean release D64, gate the replacement string behind a flag (off when `BYTE_EXACT_REF=1`).
