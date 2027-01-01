# Fighter Bomber (C64) — Disassembly & Performance Optimization

This is a fun little, probably somewhat controversial idea:

- Take a classic C64 game (*Fighter Bomber*, Activision / Vektor Grafix, 1989).
- Use AI tools to completely disassemble it & reassemble it (clean, cracktro-free, 11/11 segments byte-exact to the unpacked original).
- Build a verification harness to preserve every gameplay feature and guarantee pixel-by-pixel identical output.
- And then let an agent run loose to reclaim RAM and optimize the 3D engine for real stock 1 MHz PAL 6510 hardware.

Unlike *Stunt Car Racer* (whose clock is frame-based), *Fighter Bomber*'s simulation clock is **timer-based** (driven by the 50 Hz PAL raster IRQ, saturating at `$FF` ticks per frame). Because the original 1989 engine runs around ~2 FPS, its delta-time frequently saturates and plays in slow motion; at 5–8+ FPS the optimized build flies at true real-time speed and dramatically smoother.

### Side-by-Side Comparison Video

Original 1989 build (left) vs. Optimized build (right), captured at 50 fps in cycle-accurate PAL `x64sc` with live FPS readout across 5 scripted flights (`air30k_tornado`, `bridge_f4e`, `runway_f111`, `tactical_mig27`, `external_f111`):

- [fighter_bomber_comparison.mp4](build/fighter_bomber_comparison.mp4) (H.264 MP4)
- [fighter_bomber_comparison.mov](build/fighter_bomber_comparison.mov) (QuickTime MOV)

> **Note:** Because *Fighter Bomber* is copyrighted software, this repository does not distribute the game binary or disassembly. A self-contained Python 3 BPS patcher (similar to [`Dornbi/scracer`](https://github.com/Dornbi/scracer)) will be added here so you can patch your own original `.d64` disk image locally.

## Goal

Make the original 1989 C64 version run noticeably faster on real 6510 hardware while keeping the game 100% faithful to the original:

- **Pixel-identical rendering**: `0` differing pixels across all 13 deterministic PAL verification scenarios (all 4 aircraft, runway, 30,000 ft banking/pitching, bridge, tactical mission with view switches & weapons, external view, 4 × 26-pose external sweeps, and 4 × 10 held-pose sweeps).
- **Bit-exact physics & state**: `0` differing bytes in player aircraft state (`$7F40–$7F8F`), routine-level 6502 unit tests (`make unit-test`), full HUD sprite-multiplex flicker checks across all 4 cockpits (`make test-hud`), and 26 scripted event scenarios covering aerobatics, stall, ceiling, take-off, 5 landing types, crash, eject, all 7 weapons, enemy fighters, missiles, and mission debrief (`make test-events`).
- **Zero features cut**: clean cracktro-free 1541 `.d64` booting straight into the original title screen, credits/music, `S1` (pilot & aircraft selection), `M1` (mission briefing, map & loadout), `G1` (3D flight & combat engine), REFLY MISSION, and mission-end transitions back to `S1`/`M1` (`make test-d64`).
- **Byte-exact reference toggle**: assembling with `-D BYTE_EXACT_REF=1` still reproduces all 11 original unpacked game segments 100% byte-for-byte (`make verify`).

## Results after Loop 63

Measured with VICE's hardware cycle stopwatch in PAL `x64sc` (`985,248` Hz, fixed deterministic delta-time, `0` pixel diffs and `0` state diffs across every scenario):

### Core Flight Scenarios

| Scenario | Aircraft & Scene | Original (cyc/f) | Optimized (cyc/f) | Speedup | PAL FPS |
| :-- | :-- | --: | --: | --: | --: |
| `runway_f111` | F-111F — cockpit on runway | 438,815 | **191,778** | **-56.30%** (2.29×) | **5.14** |
| `air30k_tornado` | Tornado IDS — 30,000 ft bank & pitch | 458,835 | **119,078** | **-74.05%** (3.85×) | **8.27** |
| `bridge_f4e` | F-4E Phantom II — low over bridge | 471,297 | **156,602** | **-66.77%** (3.01×) | **6.29** |
| `tactical_mig27` | MiG-27 — tactical mission, views & fire | 639,605 | **352,189** | **-44.94%** (1.82×) | **2.80** |
| `external_f111` | F-111F — F3 external view over bridge | 475,734 | **197,076** | **-58.57%** (2.41×) | **5.00** |

### External-View Pose & Hold Sweeps

| Scenario | Coverage | Original (cyc/f) | Optimized (cyc/f) | Speedup | PAL FPS |
| :-- | :-- | --: | --: | --: | --: |
| `poses_f111` | F-111F — 26 unique poses (no cache hit) | 456,743 | **299,238** | -34.48% | 3.29 |
| `poses_tornado` | Tornado IDS — 26 unique poses | 494,016 | **303,324** | -38.60% | 3.25 |
| `poses_f4e` | F-4E Phantom II — 26 unique poses | 451,867 | **292,013** | -35.38% | 3.37 |
| `poses_mig27` | MiG-27 — 26 unique poses | 558,979 | **398,055** | -28.79% | 2.48 |
| `hold_f111` | F-111F — 10 held poses × 4 frames | 440,782 | **230,207** | -47.77% | 4.28 |
| `hold_tornado` | Tornado IDS — 10 held poses × 4 frames | 494,209 | **237,716** | -51.90% | 4.14 |
| `hold_f4e` | F-4E Phantom II — 10 held poses × 4 frames | 429,288 | **219,109** | -48.96% | 4.50 |
| `hold_mig27` | MiG-27 — 10 held poses × 4 frames | 516,661 | **272,887** | -47.18% | 3.61 |

The optimization workflow alternates between **RAM reclamation** (LZ77+RLE cockpit packing under `$D000`, compacting cold mission/UI/world code, shrinking the depth-sort tree & collision FIFO, and compacting map programs to free over 3 KB of contiguous RAM) and **6510 algorithmic/structural rewrites** (native 6502 road/river/tree terrain walker bypassing the 3D bytecode VM, direct road-segment drawing, dirty-page horizon clearing & lazy row fills, unrolled stack-page span ladder & edge-stepping polygon filler, 16-bit aircraft corner projection, delta HUD updates, and an edge-list aircraft cache in RAM under I/O for the external view).

---

## Documentation

- [docs/optimization_loop.md](docs/optimization_loop.md) — Optimization loop workflow, verification suites, baseline hotspots, RAM/ZP map, detailed design notes for the major structural loops, and pitfalls discovered.
- [docs/open_items.md](docs/open_items.md) — Current performance & RAM snapshot, remaining bit-exact and opt-in fast-mode optimization headroom, and completed hardening checklist.
