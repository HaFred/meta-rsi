# meta-rsi — Meta Recursive Self-Improvement Search Middleware for MiniMax-H3 Video Generation and Infra-level RSI

<p align="center">
  <a href="docs/README.md">Docs</a> ·
  <a href="meta-rsi-接入jiuwen.md">JiuwenSwarm Design</a> ·
  <a href="docs/walkthrough/README.md">Walkthrough</a> ·
  <a href="docs/experiments/README.md">Experiments</a> ·
  <a href="docs/examples/README.md">Worked Examples</a> ·
  <a href="docs/reference/benchmarks.md">Benchmarks</a> ·
  <a href="docs/research/video-rsi-2026-analysis.md">Research Analysis</a> ·
  <a href="docs/README_CN.md">中文摘要</a>
</p>

**meta-rsi** (previously known as `H3-RSI`) is a **Meta Recursive Self-Improvement (RSI) Search Middleware** designed to sit above frozen or evolving target stacks—separating bounded candidate mutation, disjoint-split scoring, independent held-out Promotion gating, and verifiable champion lineage.

It spans two complementary RSI tracks:

- **MiniMax-H3 Video Generation (archived end-to-end evidence here; [verl-omni RFC #748](https://github.com/verl-project/verl-omni/issues/748)):** Holding MiniMax-H3 and all production, reflection, and judge models **frozen**, an outer [GEPA](https://github.com/gepa-ai/gepa) search loop iteratively rewrites reusable harness prompts and shared memory, ranks candidates on Validation, and gates promotion on held-out tasks. This repository archives **three real H3 runs**—one single-clip run (`101214_1strun`) and two five-clip longform runs (`101416_1strun` and `101704_1strun`)—with source task specs, recovered ledgers, animated previews, and full step-by-step traces.
- **Infra-level RSI & Joint Co-Evolution:** Extending the same meta-search middleware contract—bounded edits, reproducible evaluation harnesses, regression guards, and gated champion promotion—to infrastructure-level RL training stacks (such as [`verl-rsi`](https://github.com/verl-project/verl-rsi) / [`verl-omni`](https://github.com/verl-project/verl-omni) for train–rollout consistency and throughput optimization) and future harness–model joint optimization ([Parallel Optimization](docs/walkthrough/15-joint-optimization.md) · [L1–L5 Roadmap](docs/walkthrough/18-rsi-levels-comparison-and-roadmap.md)).

---

## Longform Visual Showcase (`101416_1strun`)

The four animated WebP previews below play complete five-segment [`town-fair`](benchmarks/longform_town_fair_5clip_v1.yaml) timelines (~25.83 s each: `umbrella-arrival` → `kite-park` → `fountain-arrival` → `bakery-prep` → `potter-opening`). Click any preview to open the source MP4 with audio.

> [!NOTE]
> **Reading these previews accurately:**
> - All four videos are **Train productions** from `101416_1strun`, not held-out Promotion movies.
> - **Seeds:** Base (`d16c2e95`), Storyboard (`3252791a`), and Final Winner (`c1912a62`) are Train **seed 1**; Round 1 Script (`c863aae2`) is Train **seed 0** (all resolved by byte identity against the 149 indexed timelines).
> - **Validation scores shown below are means across the 4 Validation projects, not scores of these town-fair videos.** Remaining visual/audio defects (scene drift in later segments, audio jumps) remain visible alongside the gains.

| Stage | Harness | Seed | Mean Val `S_project` / `R_project` | Full 5-Segment Preview (Click for MP4 + Audio) |
| --- | --- | ---: | --- | --- |
| **Base** | `d16c2e95` | 1 | 0.7293 / 0.7645 | <a href="docs/assets/media4.mp4"><img src="docs/previews/town-fair_d16c2e95_base.webp" width="360" alt="Base harness d16c2e95: complete five-segment town-fair timeline"></a> |
| **1. Script rewrite** (Round 1) | `c863aae2` | 0 | 0.7437 / 0.7698 | <a href="docs/assets/media5.mp4"><img src="docs/previews/town-fair_c863aae2_script.webp" width="360" alt="Script rewrite c863aae2: complete five-segment town-fair timeline"></a> |
| **2. Storyboard rewrite** (Round 7) | `3252791a` | 1 | 0.7477 / 0.7834 | <a href="docs/assets/media6.mp4"><img src="docs/previews/town-fair_3252791a_storyboard.webp" width="360" alt="Storyboard rewrite 3252791a: complete five-segment town-fair timeline"></a> |
| **3. Script rewrite again** (Round 57 · **Winner**) | `c1912a62` | 1 | **0.7516** / 0.7672 | <a href="docs/assets/media7.mp4"><img src="docs/previews/town-fair_c1912a62_script-again.webp" width="360" alt="Final winner c1912a62: complete five-segment town-fair timeline"></a> |

<details>
<summary>Per-case Promotion &amp; Test R_project breakdown (101416_1strun)</summary>

Winner `c1912a62` improves 6 of 8 Promotion cases (`mean_delta = +0.03206`, worst regression `−0.02498`, within the `0.05` cap) and both report-only Test cases:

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

</details>

<details>
<summary>Selected segment comparison (kite-park) &amp; byte-level preview provenance</summary>

The `kite-park` segment asks for a child in a green jacket catching a falling paper kite. Both clips below are complete second segments (Train seed 1):

| Requested action | Base `d16c2e95` | Winner `c1912a62` |
| --- | --- | --- |
| Child holding a kite (`kite-park`) | <a href="docs/assets/media4.mp4#t=5.166667,10.333333"><img src="docs/previews/town-fair_d16c2e95_kite-park.webp" width="330" alt="Base town-fair kite-park"></a> | <a href="docs/assets/media7.mp4#t=5.166667,10.333333"><img src="docs/previews/town-fair_c1912a62_kite-park.webp" width="330" alt="Final winner town-fair kite-park"></a> |

Full byte-proof hashes (`sha256(timeline.mp4) == sha256(mediaN.mp4)`), `ProjectSpec` check mechanics, budget breakdown (716 H3 calls), and known limitations are documented in [Longform Run `101416_1strun`](docs/experiments/longform-101416.md) and [preview provenance](docs/previews/provenance.json).

</details>

---

## MiniMax-H3 Results at a Glance

Scores use different evaluation units and policies across single-clip and five-clip runs; always compare **base vs. winner within the same run**.

| Run | Unit | Active Duration · H3 Calls | Base → Winner (Changed) | Validation (Search) | Promotion Gate (Held-Out) | Champion Store |
| --- | --- | --- | --- | --- | --- | --- |
| [**`101214_1strun`**](docs/experiments/single-clip-101214.md) | 1 clip (5 s `t2va`) | ~2 h 34 min · 65 calls | `d16c2e95` → `4ddd73aa` (`script`, `director`) | `R_clip`: 0.6588 → **0.6749** (+0.0161) | **ACCEPTED** (`R_clip`: 0.6107 → **0.6528**, +0.0421; Test +0.0488) | Promoted to **`gepa-base.1`** |
| [**`101416_1strun`**](docs/experiments/longform-101416.md) | 5 clips (25.8 s stitched) | 12 h 33 min<sup>1</sup> · 716 calls | `d16c2e95` → `c1912a62` (`script`, `storyboard`) | `S_project`: 0.7293 → **0.7516** (+0.0223) | **ACCEPTED** (`R_project`: 0.7927 → **0.8247**, +0.03206; Test +0.0078) | **Unchanged** (expected base `gepa-base` ≠ store `gepa-base.1`) |
| [**`101704_1strun`**](docs/experiments/longform-101704.md) | 5 clips (25.8 s stitched) | 18 h 58 min · 1,050 calls | `531468a1` (`gepa-base.2`) → `1d079e4c` (`memory` only) | `S_project`: 0.7502 → **0.7551** (+0.0048) | **REJECTED** (`R_project`: 0.8019 → 0.8067, +0.0048; `tea-farm` seed 0 −0.0747) | **Unchanged** (gate rejected candidate) |

<sub><sup>1</sup> Net active-session wall time (45,172 s lower bound) across 4 processes, excluding 25 h 36 min of inter-session downtime. See the [run & timing index](docs/examples/README.md#how-search-and-promotion-relate).</sub>

---

## How the Middleware Works

Across both harness-level and infra-level RSI, `meta-rsi` enforces a strict separation between **candidate execution** and **outer search & gating**. In the archived MiniMax-H3 video runs, every evaluation executes one candidate harness end to end with **frozen H3, production LLM, reflection LLM, and judge services**. For five-clip longform runs, one case is a complete sequential project (`t2va` for segment 1, then `fl2va` conditioned on the preceding segment's last frame and visually confirmed `StoryState` for segments 2–5, stitched by FFmpeg into a 620-frame / ~25.83 s `timeline.mp4`).

```mermaid
flowchart LR
    SPEC["<b>Fixed Source Inputs</b><br/>benchmarks/ YAML & JSONL<br/>4 disjoint splits"]

    subgraph PROD["Sequential Production (Frozen Models)"]
        direction LR
        H["<b>Candidate Harness</b><br/>5 agent prompts + memory"]
        S1["Clip 1<br/>(t2va)"]
        S2["Clips 2–5<br/>(fl2va + StoryState)"]
        ST["FFmpeg Stitch<br/>timeline.mp4"]
        H --> S1 --> S2 --> ST
    end

    subgraph LOOP["GEPA Search & Independent Gate"]
        direction TB
        TR["<b>Train</b><br/>reflection feedback &<br/>parent/child S compare"]
        VA["<b>Validation</b><br/>select search winner"]
        PR["<b>Promotion Gate</b><br/>paired base vs. winner R<br/>& regression bounds"]
        CH["<b>Champion Store</b><br/>promote only if gate passes<br/>& base hash matches"]
        TR --> VA --> PR --> CH
    end

    SPEC --> PROD
    ST -- "R_clip / C, F, P, H" --> TR
    TR -. "propose edited text component" .-> H
```

### Metrics & Split Roles

- **Single-clip metrics:** `R_clip = 0.60 video + 0.25 story + 0.15 editing`; `S_clip` applies the axis-regression penalty to `R_clip` during search.
- **Five-clip project metrics:** `C = mean(R_clip)`, `F` = confirmed-state rate, `P` = pass rate on executed payoff checks, `H` = mean boundary-frame similarity.
  - **Search objective:** `S_project = 0.70 C + 0.30 H` (drives Train comparisons and Validation winner selection).
  - **Report & Promotion gate metric:** `R_project = 0.40 C + 0.20 F + 0.20 P + 0.20 H` (renormalizing missing metrics; loop penalty disabled).
- **Four disjoint splits:** **Train** supplies reflection feedback; **Validation** selects the winner; **Promotion** independently gates acceptance against the frozen base; **Test** is report-only.

See [Four Data Splits and the S / R Scores](docs/walkthrough/07-data-splits-and-scores.md) for exact formulas and source-code references, or [中文摘要](docs/README_CN.md) for a concise Chinese summary.

---

## Documentation

Start with the [Documentation Hub](docs/README.md) for guided reading paths, or jump straight to a section:

| Section | Links |
| --- | --- |
| **Design & Middleware** | [Meta-RSI 接入 JiuwenSwarm 设计 (ZH)](meta-rsi-接入jiuwen.md) · [Jiuwen 现状核对](docs/jiuwen/jiuwen_proof.md) · [PROSE Middleware Contract](docs/jiuwen/prose-middleware.md) |
| **Start & Walkthrough** | [Docs Hub](docs/README.md) · [18-Chapter Design Walkthrough](docs/walkthrough/README.md) · [Service Topology](docs/walkthrough/04-service-topology.md) · [GEPA Loops](docs/walkthrough/06-gepa-loops.md) · [Splits & S/R Scores](docs/walkthrough/07-data-splits-and-scores.md) |
| **Experiment Reports** | [Experiments Overview](docs/experiments/README.md) · [Single-Clip `101214_1strun` (Promoted)](docs/experiments/single-clip-101214.md) · [Longform `101416_1strun` (Gate Passed)](docs/experiments/longform-101416.md) · [Longform `101704_1strun` (Rejected)](docs/experiments/longform-101704.md) · [五段长程实验报告 (ZH)](docs/experiments/longform-v1-rsi-report-zh.md) |
| **Worked Examples** | [Run, Harness & Timing Index](docs/examples/README.md) · [Single-Clip Prompt Lifecycle](docs/examples/08-script-rewrite-prompt-lifecycle.md) · [Town-Fair 5-Clip Trace](docs/examples/11-town-fair-longform-production.md) · [Tea-Farm Rejection Trace](docs/examples/11-tea-farm-longform-production.md) |
| **Reference & Research** | [Benchmarks & `ProjectSpec` Schema](docs/reference/benchmarks.md) · [2026 Video RSI Analysis & Roadmap (ZH)](docs/research/video-rsi-2026-analysis.md) · [Scoring & Promotion Summary (ZH)](docs/README_CN.md) |

---

## Repository Layout

```text
meta-rsi/
├── README.md                  # Top-level overview & results summary (this file)
├── meta-rsi-接入jiuwen.md     # Meta-RSI × JiuwenSwarm integration design (ZH)
├── docs/                      # All documentation, walkthroughs, reports, examples & media
│   ├── README.md              # Documentation hub & reading paths
│   ├── jiuwen/                # JiuwenSwarm evidence audit & PROSE middleware contract
│   ├── walkthrough/           # 18-chapter architecture, protocol & lineage walkthrough
│   ├── experiments/           # Full reports for 101214, 101416, and 101704
│   ├── examples/              # End-to-end worked traces, harness YAMLs & run timings
│   ├── reference/             # Benchmark dataset & ProjectSpec / JSONL field reference
│   ├── research/              # 2026 Video Generation RSI comparative analysis (L1–L5)
│   ├── assets/                # Extracted figures & longform MP4 videos
│   └── previews/              # Animated WebP previews & provenance.json
├── benchmarks/                # Frozen source tasks (tasks_gepa_v1.jsonl + 12 YAML specs + checksums)
├── longform/                  # Frozen byte-identical run archives for 101416_1strun & 101704_1strun
└── evaluations/, candidates/, champion/, promotion/, *.json, *.yaml
                               # Frozen root artifacts for single-clip run 101214_1strun
```
