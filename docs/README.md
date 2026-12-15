# meta-rsi Documentation

Welcome to the **meta-rsi** documentation—covering the **Meta Recursive Self-Improvement Search Middleware** across **MiniMax-H3 video generation** (archived frozen-model GEPA harness search runs) and **infra-level RSI** positioning and roadmap.

Start at the top for a guided reading path, or jump directly to the experiment, worked trace, or schema reference you need.

## Guided Reading Paths

- **New to meta-rsi (10 min):** [Repository Overview](../README.md) → [Experiments Overview](experiments/README.md) → [Splits & Scores](walkthrough/07-data-splits-and-scores.md)
- **System design & GEPA protocol:** [Design Walkthrough Chapters 01–07](walkthrough/README.md) → [Service Topology](walkthrough/04-service-topology.md) → [Search Boundary](walkthrough/05-search-boundary.md) → [GEPA Loops](walkthrough/06-gepa-loops.md)
- **Auditing actual traces & media provenance:** [Run, Harness & Timing Index](examples/README.md) → [Town-Fair 5-Clip Trace](examples/11-town-fair-longform-production.md) → [Tea-Farm Rejection Trace](examples/11-tea-farm-longform-production.md)
- **JiuwenSwarm middleware integration:** [Meta-RSI 接入 JiuwenSwarm 设计](../meta-rsi-接入jiuwen.md) → [Jiuwen 现状核对](jiuwen/jiuwen_proof.md) → [PROSE Middleware Contract](jiuwen/prose-middleware.md)
- **Research positioning (L1–L5) & next steps:** [RSI Levels & Roadmap](walkthrough/18-rsi-levels-comparison-and-roadmap.md) → [2026 Video RSI Analysis (ZH)](research/video-rsi-2026-analysis.md)

---

## Middleware & JiuwenSwarm Integration

| Page | Description |
| --- | --- |
| [Meta-RSI 接入 JiuwenSwarm 设计 (ZH)](../meta-rsi-接入jiuwen.md) | Architecture, pain points, shared GEPA middleware state machine, and H3-RSI + OmniRSI dual-provider integration plan |
| [JiuwenSwarm 现状核对 (ZH)](jiuwen/jiuwen_proof.md) | Evidence audit table for JiuwenDesign, default Harness RSI, local recovery failures, and OmniRSI baselines |
| [PROSE Search Middleware](jiuwen/prose-middleware.md) | Shared GEPA / greedy search engine contract, pinned `omni-rsi` core digest, checkpoint/resume semantics, and verification |

---

## Design Walkthrough

An 18-chapter top-down walkthrough covering architecture, evaluation protocol, short-clip and longform evidence, joint-optimization design, and roadmap.

| Section | Chapters |
| --- | --- |
| **Walkthrough Index** | [All 18 Chapters & Conversion Notes](walkthrough/README.md) |
| **Architecture & Protocol (01–07)** | [01 Overview](walkthrough/01-overview.md) · [02 RSI Definition](walkthrough/02-rsi-definition.md) · [03 Harness Workflow](walkthrough/03-harness-workflow.md) · [04 Service Topology](walkthrough/04-service-topology.md) · [05 Search Boundary](walkthrough/05-search-boundary.md) · [06 GEPA Loops](walkthrough/06-gepa-loops.md) · [07 Data Splits & S/R Scores](walkthrough/07-data-splits-and-scores.md) |
| **Single-Clip Evidence (08–10)** | [08 Short-Clip Results](walkthrough/08-short-clip-results.md) · [09 Short-Clip Videos](walkthrough/09-short-clip-videos.md) · [10 Prompt Propagation](walkthrough/10-prompt-propagation.md) |
| **Longform Evidence (11–14)** | [11 Long-Form Production](walkthrough/11-long-form-production.md) · [12 Town-Fair Lineage](walkthrough/12-town-fair-lineage.md) · [13 Town-Fair Videos](walkthrough/13-town-fair-videos.md) · [14 Long-Form Optimization](walkthrough/14-long-form-optimization.md) |
| **Roadmap & Positioning (15–18)** | [15 Joint Optimization](walkthrough/15-joint-optimization.md) · [16 Evidence & Roadmap](walkthrough/16-evidence-and-roadmap.md) · [17 Findings & Pilot Prompts](walkthrough/17-findings-and-pilot-prompts.md) · [18 RSI Levels & Comparisons](walkthrough/18-rsi-levels-comparison-and-roadmap.md) |

---

## Experiment Reports

Full reports, per-case score tables, artifact inventories, and caveats for all three archived runs.

| Page | Run | Outcome & Scope |
| --- | --- | --- |
| [Experiments Overview](experiments/README.md) | All 3 runs | Side-by-side comparison of splits, durations, budgets, promotion gates, and champion store outcomes |
| [Single-Clip RSI](experiments/single-clip-101214.md) | `101214_1strun` | **Promoted (`gepa-base.1`)** — 13-iteration GEPA trace, clip previews, prompt diffs, validity guard, and repro commands |
| [Longform RSI: Gate Accepted](experiments/longform-101416.md) | `101416_1strun` | **Gate passed (+0.03206), store unchanged** — 5-clip sequential search, per-case Promotion/Test tables, byte-proof video mapping, and recovered archive inventory |
| [Longform RSI: Gate Rejected](experiments/longform-101704.md) | `101704_1strun` | **Gate rejected** — memory-only winner starting from `gepa-base.2`, figure caption corrections, and exact frame/video mappings |
| [五段长程实验报告 (ZH)](experiments/longform-v1-rsi-report-zh.md) | Longform v1 | Chinese longform v1 report with Promotion (`harbor-dawn`) and Test (`subway-musician`) base-vs-best visual comparisons |

---

## Worked Examples

End-to-end unpacked productions showing exact system prompts, agent outputs, H3 request payloads, `StoryState` transitions, and per-segment previews.

| Page | Run | What It Shows |
| --- | --- | --- |
| [Run, Harness & Timing Index](examples/README.md) | All 3 runs | Master table of candidate SHA prefixes, reflection failures, 4-session timing reconstruction for `101416`, and `gepa-base.2` bridge |
| [Single-Clip Script Rewrite Lifecycle](examples/08-script-rewrite-prompt-lifecycle.md) | `101214_1strun` | Base vs. Script rewrite on `train-001`: prompts, Script/Storyboard/Director outputs, H3 payloads, and video scores |
| [Five-Clip Town-Fair Production](examples/11-town-fair-longform-production.md) | `101416_1strun` | Base (`d16c2e95`, seed 1) vs. Round 1 Script rewrite (`c863aae2`, seed 0), plus byte-identity proofs for all 4 lineage MP4s |
| [Five-Clip Tea-Farm Production](examples/11-tea-farm-longform-production.md) | `101704_1strun` | Base (`531468a1`) vs. rejected Memory rewrite (`1d079e4c`) on Promotion seed 0 — illustrating how the gate catches real regressions |

---

## Reference, Research & Chinese Docs

| Page | Description |
| --- | --- |
| [Benchmarks & Schema Reference](reference/benchmarks.md) | Source case data (`tasks_gepa_v1.jsonl` + 12 five-clip YAML specs), complete JSONL & `ProjectSpec` field references, and SHA-256 integrity links |
| [2026 Video RSI Analysis (ZH)](research/video-rsi-2026-analysis.md) | Detailed Chinese comparative analysis of L1–L5 video generation RSI works, local codebase audit, evidence boundaries, and P0–P5 roadmap |
| [Scoring & Promotion Summary (ZH)](README_CN.md) | Concise Chinese overview of `R_clip` / `S_clip` / `R_project` / `S_project` and the four-split evaluation protocol |
| [Media Provenance](previews/provenance.json) | FFmpeg parameters, source hashes, and resolved case/seed identities for the animated WebP previews |
