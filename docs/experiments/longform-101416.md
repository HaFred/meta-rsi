# Longform RSI: `101416_1strun` (Gate Accepted, Store Unchanged)

[Docs Home](../README.md) · [Experiments Overview](README.md) · [Town-Fair Worked Trace](../examples/11-town-fair-longform-production.md) · [Timing Evidence](../examples/assets/run-context/run-timings.json)

Run **`101416_1strun`** searches a harness by generating and scoring complete five-clip projects. Its final winner, **`c1912a62`**, improves mean Validation search score and **passes the independent Promotion gate** (`+0.03206` mean `R_project`). The champion store nevertheless stays unchanged because its current champion (`gepa-base.1`) did not match this run's expected base (`gepa-base`).

**Net run duration: 12 h 32 min 52 s** of recorded active-session wall time (**45,172 s**, lower bound) across **four processes**, with **25 h 36 min** of inter-session downtime excluded. The report's `1,256.2 s` (`20 min 56 s`) covers only the final cache-replay session. See the [session table and timing calculation](../examples/README.md#how-search-and-promotion-relate).

---

## 1. What One Evaluation Generates

One case is **one five-segment project × one seed**, generated with one candidate harness throughout. Segment 1 uses H3 `t2va`; segments 2–5 use `fl2va`, conditioned on the preceding segment's last frame. Visually confirmed facts enter a persistent per-project `StoryState` and constrain later segments. Once all five segments are committed, FFmpeg stitches them into `timeline.mp4`. Each requested 5 s segment has 124 frames at 24 fps; five segments give **620 frames, about 25.83 s**.

```text
candidate harness + project brief
  → clip 1 (t2va)
  → last frame + confirmed state → clip 2 (fl2va)
  → last frame + confirmed state → clip 3 (fl2va)
  → last frame + confirmed state → clip 4 (fl2va)
  → last frame + confirmed state → clip 5 (fl2va)
  → stitched timeline + project metrics
  → Train feedback → GEPA proposes another harness candidate
```

GEPA compares complete sequential projects rather than picking five independent clip winners and concatenating them. The project score aggregates segment quality, confirmed state, payoff checks, and boundary similarity; it is not a single judge grading the whole stitched movie.

H3 and the served production/reflection/judge models stay frozen. The run starts from [`gepa-base`, candidate `d16c2e95`](../../longform/101416_1strun/base.yaml). The selected [`c1912a62` harness](../../longform/101416_1strun/best.yaml) changes **Script and Storyboard system prompts** relative to that base. Director, Critic, and Editor prompts remain unchanged, and shared memory is empty in both snapshots. The [worked town-fair comparison](../examples/11-town-fair-longform-production.md) expands the base and first Script rewrite `c863aae2` into their actual agent outputs, H3 requests, state transitions, and stitching.

---

## 2. Search and Independent Results

Two project scores serve different purposes (full formulas in the [score reference](../walkthrough/07-data-splits-and-scores.md)):

- **`S_project = 0.70 C + 0.30 H`** drives Train acceptance, Validation ranking, and winner selection.
- **`R_project = 0.40 C + 0.20 F + 0.20 P + 0.20 H`** is the project reward/report score and the independent Promotion metric when all components are present.

Here `C = mean(R_clip)`, with `R_clip = 0.60 video + 0.25 story + 0.15 editing`; `F` is the confirmed-state rate, `P` the pass rate over eligible payoff checks actually executed, and `H` the mean similarity of adjacent last/first frames. The frozen [policy](../../longform/101416_1strun/calibration.json) renormalizes missing metrics and disables the loop penalty.

| Split | Evaluation cases per harness | Metric | Base `d16c2e95` | Winner `c1912a62` | Δ |
| --- | --- | --- | ---: | ---: | ---: |
| Validation | 4 projects × seed 0 | `S_project` | 0.729348 | 0.751625 | +0.022277 |
| Validation | same 4 cases | `R_project` | 0.764495 | 0.767205 | +0.002710 |
| Promotion | 4 projects × seeds 0,1 = 8 cases | `R_project` | 0.792667 | 0.824728 | +0.032061 |
| Test (report only) | 2 projects × seed 0 | `R_project` | 0.715060 | 0.722860 | +0.007800 |

Sources: recovered [`search.json`](../../longform/101416_1strun/search.json), [`report.json`](../../longform/101416_1strun/report.json), [`promotion/decision.json`](../../longform/101416_1strun/promotion/decision.json), and [`videos.json`](../../longform/101416_1strun/videos.json). Validation `R_project` means are computed from the four indexed projects' C/F/P/H under the frozen policy. The gate records `mean_delta = 0.03206`; subtracting the displayed rounded Promotion means gives `0.032061`.

The recovered search archive contains **22 distinct candidates** (including base); **9** have full Validation scores. Train uses 2 projects × seeds 0,1 (4 project cases per parent/child comparison).

### Displayed Town-Fair Lineage

| Harness | Rewrite in the lineage | Mean Validation `S_project` | Mean Validation `R_project` |
| --- | --- | ---: | ---: |
| `d16c2e95` | Base | 0.729348 | 0.764495 |
| `c863aae2` | Round 1: Script | 0.743650 | 0.769800 |
| `3252791a` | Round 7: Storyboard | 0.747713 | 0.783390 |
| `c1912a62` | Round 57: Script again (selected winner) | 0.751625 | 0.767205 |

The final edit increases `S_project` while reducing Validation `R_project` relative to `3252791a`. Because winner selection uses `S_project`, the search winner need not have the highest Validation `R_project`.

### Promotion Gate & Per-Case Breakdown

**Promotion required** mean `R_project` gain ≥ 0.02, no project×seed regression beyond 0.05, and no loss of validity. The winner passes: mean gain **+0.03206**, worst case **−0.02498**, with all 8 Promotion cases and both Test timelines valid in both arms.

**Gate accepted; champion store unchanged.** The saved store note records that the current champion was `gepa-base.1`, whereas this run's expected base was `gepa-base`. The accepted verdict was recorded, but the store update was not applied. Gate acceptance must not be reported as a successful champion replacement.

| Split | Project | Seed | Base `d16c2e95` | Winner `c1912a62` | Δ |
| --- | --- | ---: | ---: | ---: | ---: |
| Promotion | `desert-caravan` | 0 | 0.81588 | 0.81996 | +0.00408 |
| Promotion | `desert-caravan` | 1 | 0.81374 | 0.86180 | +0.04806 |
| Promotion | `harbor-dawn` | 0 | 0.84378 | 0.82008 | -0.02370 |
| Promotion | `harbor-dawn` | 1 | 0.73784 | 0.86494 | +0.12710 |
| Promotion | `science-fair` | 0 | 0.74774 | 0.82600 | +0.07826 |
| Promotion | `science-fair` | 1 | 0.73876 | 0.75238 | +0.01362 |
| Promotion | `tea-farm` | 0 | 0.82538 | 0.85942 | +0.03404 |
| Promotion | `tea-farm` | 1 | 0.81822 | 0.79324 | -0.02498 |
| Test | `autumn-orchard` | 0 | 0.75014 | 0.75182 | +0.00168 |
| Test | `subway-musician` | 0 | 0.67998 | 0.69390 | +0.01392 |

---

## 3. Five-Clip Visual Evidence and Video Mapping

The four animated WebP previews play complete five-segment [`town-fair`](../../benchmarks/longform_town_fair_5clip_v1.yaml) timelines (~25.83 s each: `umbrella-arrival` → `kite-park` → `fountain-arrival` → `bakery-prep` → `potter-opening`; see [pilot prompts](../walkthrough/17-findings-and-pilot-prompts.md#town-fair-manually-constructed-five-segment-production-pilot)). Click a preview for the source MP4 with sound.

- All four videos are **Train productions** from `101416_1strun`, not held-out Promotion movies.
- Base (`d16c2e95`), Storyboard (`3252791a`), and Final Winner (`c1912a62`) are Train **seed 1**; Round 1 Script (`c863aae2`) is Train **seed 0**. All four identities were resolved by exact SHA-256 byte identity against the 149 stitched timelines (see [§8.1](../examples/11-town-fair-longform-production.md#81-resolve-the-two-original-production-identities) and [§8.2](../examples/11-town-fair-longform-production.md#82-storyboard-and-final-winner-identities) of the worked example).
- **Scores beside the previews are means over four Validation projects, not scores of these town-fair videos.** Previews are 640 px wide at 8 fps without audio or overlaid labels ([preview provenance](../previews/provenance.json)).

### Full-Timeline Previews

**Base** — `d16c2e95`, Train seed 1; mean Validation `S_project` 0.7293 / `R_project` 0.7645 ([media4.mp4](../assets/media4.mp4))

<a href="../assets/media4.mp4"><img src="../previews/town-fair_d16c2e95_base.webp" width="640" alt="Base harness d16c2e95: complete five-segment town-fair timeline"></a>

**1. Script rewrite** — `c863aae2` (Round 1), Train seed 0; mean Validation `S_project` 0.7436 / `R_project` 0.7698 ([media5.mp4](../assets/media5.mp4))

<a href="../assets/media5.mp4"><img src="../previews/town-fair_c863aae2_script.webp" width="640" alt="Script rewrite c863aae2: complete five-segment town-fair timeline"></a>

**2. Storyboard rewrite** — `3252791a` (Round 7), Train seed 1; mean Validation `S_project` 0.7477 / `R_project` 0.7834 ([media6.mp4](../assets/media6.mp4))

<a href="../assets/media6.mp4"><img src="../previews/town-fair_3252791a_storyboard.webp" width="640" alt="Storyboard rewrite 3252791a: complete five-segment town-fair timeline"></a>

**3. Script rewrite again** — `c1912a62` (Round 57, Winner), Train seed 1; mean Validation `S_project` 0.7516 / `R_project` 0.7672 ([media7.mp4](../assets/media7.mp4))

<a href="../assets/media7.mp4"><img src="../previews/town-fair_c1912a62_script-again.webp" width="640" alt="Further script rewrite c1912a62: complete five-segment town-fair timeline"></a>

### Byte-Identity Proof

| Stage | Harness | Case ID | Seed | Project directory | `sha256(timeline.mp4)` = `sha256(mediaN.mp4)` |
| --- | --- | --- | ---: | --- | --- |
| Base | `d16c2e95` | `train:town-fair-5clip-v1:seed1` | 1 | `e51364b4275d90a511b9599c4827e8ec6a7c09cda5804d81853712d1a561386b` | `629240f030c92c314e700d874f39f976805b3ade93caaa79eccd38c8fa5917a7` |
| Script rewrite | `c863aae2` | `train:town-fair-5clip-v1:seed0` | 0 | `51e22c0d5bb51b4d9a29ba3d6f01054e4d405a4ceb52c83e7d1ef0abfb49d96d` | `9905483d9076add66ee1f8bbf980416700eccf2f76c874a94ec59e10f436f99d` |
| Storyboard rewrite | `3252791a` | `train:town-fair-5clip-v1:seed1` | 1 | `e17b3a0dc1ceeb5e722a67ba0a36eb066123aaa742959d48b5833b259abb4585` | `561588f7ac43b59101a1a175843511d3d7a71dbc7a2f47d08f9b8668ac342c3c` |
| Script rewrite again | `c1912a62` | `train:town-fair-5clip-v1:seed1` | 1 | `b068f9914c4e79d03497ebb4c6bbb96fe13a29ac15232ce0d6f4e9347f2ea667` | `4637eb7034927e08fab07e03efbe66b8ea6588255cb517ad8dfa6ec4318e8700` |

Rejected alternatives under `outputs/longform_rsi/101416_1strun/projects/`: base seed 0 `0a3c683f…` hashes to `8159671e…f1941`; script rewrite seed 1 `37320791…` to `6a9dd098…18d6`; storyboard seed 0 `bbb388da…` to `16456132…4247e8c5`; final winner seed 0 `634dd89b…` to `dd2e52c1…42da2d6c`. As an independent non-byte check, all four seed-0 projects have per-segment `harness_hash == artifact.harness_hash`, while all four seed-1 projects differ (`6840390c…`, `7856b9f7…`, `09417f66…`, `0e7800c1…`) because `policy.apply(config, seed=1)` alters the hashed config.

### `kite-park` Segment Inspection & Fixed Visual Checks

The `kite-park` requirement asks for a child in a green jacket catching a falling paper kite. Both previews below show the complete second segment (Train seed 1). The winner shows a colorful kite in the child's hands, while the base has no clearly visible kite there. This supports inspecting the requested prop/action, without alone proving the full catching motion or a judge probability.

| Requested action | Base `d16c2e95` | Winner `c1912a62` |
| --- | --- | --- |
| Child holding a kite (`kite-park`) | <a href="../assets/media4.mp4#t=5.166667,10.333333"><img src="../previews/town-fair_d16c2e95_kite-park.webp" width="330" alt="Base town-fair kite-park: no clearly visible kite in the child's hands"></a> | <a href="../assets/media7.mp4#t=5.166667,10.333333"><img src="../previews/town-fair_c1912a62_kite-park.webp" width="330" alt="Final winner town-fair kite-park: child holding a colorful kite"></a> |

The [worked segment-by-segment comparison](../examples/11-town-fair-longform-production.md#5-expanded-segment-by-segment-comparison) covers **base versus the first Script rewrite `c863aae2`** (not the final winner). For those displayed productions, `S_project` is **0.72352 → 0.72819** and `R_project` **0.65242 → 0.80776**; confirmed updates rise **5/11 → 9/11**, and executed payoffs **3/5 → 6/6**.

| Fixed `ProjectSpec` field | Town-fair example | Role in this run |
| --- | --- | --- |
| `prompt` + `state_commit` | Segment 2 requests the child/kite action and proposes `kite: recovered` | Requirements drive generation; a declaration is not visual proof. |
| `evidence.<fact>` | `kite`: "Is a child in a green jacket holding a kite?" | At `P(yes) ≥ 0.5` the fact enters confirmed state; otherwise it is withheld and any older confirmed value is removed. |
| `payoff.<fact>` | Segment 3 checks whether the earlier red umbrella remains visible | Runs only when the key is in upstream confirmed state; pass/fail contributes to `P` without updating state. Skipped checks are excluded from its denominator. |
| Project evaluation | `F` summarizes confirmed updates; `P` summarizes executed payoffs | Both carry weight `0.20` in `R_project`. Neither directly enters `S_project`, though changed state can affect later generation. |
| Train feedback → reflection | Weak segment scores, evidence and transition diagnostics | Guides harness edits. Questions stay fixed; Validation selects and held-out Promotion gates the winner. |

Evidence/payoff judging samples the middle and last frames and takes the maximum `P(yes)`, not a whole-video probability. A failed check alone does not invalidate or regenerate a segment. See the [ProjectSpec reference](../reference/benchmarks.md#projectspec-field-reference).

---

## 4. Cost, Scope, Limitations & Archive Inventory

The recovered [budget ledger](../../longform/101416_1strun/budget.json) records **716 actual H3 generation requests**: Search **615/1,000**, Promotion **80/120**, Test **21/50** (counting attempted segment generations including failed/incomplete attempts, not completed movies or text/judge calls).

**Known limits:** `story`/`editing` assess generated text plans, `H` can be high due to last-frame conditioning, and payoff checks are skipped when upstream facts are unconfirmed. The recovered town-fair pair still shows later bakery/pottery scenes drifting toward the cyclist/fountain composition, fails the bowl check in both arms, and shows a worse maximum audio jump in the rewrite (**14.24 → 33.98 dB**).

### Frozen Archive Files (`longform/101416_1strun/`)

Copied byte-for-byte from the sibling implementation checkout's `benchmarks/longform_example/101416_1strun/`; [`provenance.json`](../../longform/101416_1strun/provenance.json) records source locations and SHA-256 hashes.

| File | Contents |
| --- | --- |
| [`provenance.json`](../../longform/101416_1strun/provenance.json) | Source checkout path and byte-identical SHA-256 hashes |
| [`base.yaml`](../../longform/101416_1strun/base.yaml) / [`best.yaml`](../../longform/101416_1strun/best.yaml) | Frozen baseline (`d16c2e95`) and final Script/Storyboard rewrite (`c1912a62`); memory empty in both |
| [`search.json`](../../longform/101416_1strun/search.json) | 22 candidate configurations; 9 full Validation scores; selected `c1912a62` |
| [`report.json`](../../longform/101416_1strun/report.json) | Recovered completed result, Promotion and Test outcomes (`1,256.2 s` covers session 4 only) |
| [`promotion/decision.json`](../../longform/101416_1strun/promotion/decision.json) | Gate accepted at `mean_delta = +0.03206`; champion store unchanged due to base mismatch |
| [`calibration.json`](../../longform/101416_1strun/calibration.json) | Frozen search/report weights and disabled loop penalty |
| [`budget.json`](../../longform/101416_1strun/budget.json) | 615 Search + 80 Promotion + 21 Test = 716 H3 requests |
| [`videos.json`](../../longform/101416_1strun/videos.json) | Original output locations and per-project component metrics (server `outputs/...` paths are provenance only) |
