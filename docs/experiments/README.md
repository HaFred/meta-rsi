# Experiment Reports

[Docs Home](../README.md) · [Walkthrough](../walkthrough/README.md) · [Worked Examples](../examples/README.md) · [Benchmarks](../reference/benchmarks.md)

This section documents all three real MiniMax-H3 RSI runs archived in this repository. Every run keeps H3 and all production, reflection, and judge models frozen, and evaluates candidates on disjoint **Train / Validation / Promotion / Test** splits.

## Side-by-Side Summary

| Dimension | [`101214_1strun`](single-clip-101214.md) | [`101416_1strun`](longform-101416.md) | [`101704_1strun`](longform-101704.md) |
| --- | --- | --- | --- |
| **Evaluation unit** | Single 5 s `t2va` clip | Five-segment 25.83 s stitched project (`t2va` + 4× `fl2va`) | Five-segment 25.83 s stitched project (`t2va` + 4× `fl2va`) |
| **Splits (Train / Val / Promo / Test)** | 4 / 2 / 6 / 4 tasks (seed 0) | 2 / 4 / 4 / 2 projects (Train & Promo: seeds 0,1; Val & Test: seed 0) | 2 / 4 / 4 / 2 projects (Train & Promo: seeds 0,1; Val & Test: seed 0) |
| **Active wall time** | ~2 h 34 min | 12 h 33 min across 4 sessions (excl. 25 h 36 min downtime) | 18 h 58 min 20 s |
| **H3 requests (Search / Promo / Test)** | 65 (45 / 12 / 8) | 716 (615 / 80 / 21) | 1,050 (950 / 80 / 20) |
| **Base → Winner** | `d16c2e95` → `4ddd73aa` | `d16c2e95` → `c1912a62` | `531468a1` (`gepa-base.2`) → `1d079e4c` |
| **Changed components** | `script`, `director` | `script`, `storyboard` | `memory` only |
| **Validation (search)** | `R_clip`: 0.6588 → 0.6749 (+0.0161) | `S_project`: 0.729348 → 0.751625 (+0.022277) | `S_project`: 0.750215 → 0.755050 (+0.004835) |
| **Validation (`R_project`)** | — | 0.764495 → 0.767205 (+0.002710) | 0.810290 → 0.723665 (−0.086625) |
| **Promotion (held-out)** | `R_clip`: 0.6107 → **0.6528** (+0.0421) | `R_project`: 0.792667 → **0.824728** (+0.03206) | `R_project`: 0.801887 → 0.806673 (+0.004785) |
| **Test (report only)** | `R_clip`: 0.5905 → **0.6393** (+0.0488) | `R_project`: 0.715060 → **0.722860** (+0.007800) | `R_project`: 0.775430 → 0.787240 (+0.011810) |
| **Promotion gate verdict** | **Accepted** | **Accepted** | **Rejected** (`mean_delta < 0.02`; `tea-farm` seed 0 −0.07474) |
| **Champion store outcome** | Promoted to **`gepa-base.1`** | **Unchanged** (expected `gepa-base` ≠ store `gepa-base.1`) | **Unchanged** (rejected by gate) |
| **Frozen archive path** | Repository root ([`manifest.json`](../../manifest.json)) | [`longform/101416_1strun/`](../../longform/101416_1strun/report.json) | [`longform/101704_1strun/`](../../longform/101704_1strun/manifest.json) |

## Individual Reports

1. **[Single-Clip RSI: `101214_1strun`](single-clip-101214.md)** — Full RFC #748 walkthrough of the promoted single-clip run: served model stack, side-by-side clip progression, `script` + `director` prompt diffs, 13-iteration GEPA table, validity guard event, and reproduction commands.
2. **[Longform RSI: `101416_1strun`](longform-101416.md)** — Recovered five-clip search run whose winner (`c1912a62`) passed the independent Promotion gate (`+0.03206`) without updating the champion store due to expected-base mismatch. Includes full Promotion/Test tables, town-fair video mapping & byte-proof hashes, `kite-park` inspection, budget accounting, and archive guide.
3. **[Longform RSI: `101704_1strun`](longform-101704.md)** — Completed five-clip run starting from `gepa-base.2` (`531468a1`) whose memory-only search winner (`1d079e4c`) was rejected by Promotion. Includes the frozen artifact index, figure caption corrections, and exact video/frame provenance mappings.

For cross-run harness lineage, reflection failure diagnostics, and session-by-session wall-time reconstruction, see the [Run, Harness & Timing Index](../examples/README.md).
