# 长程视频 RSI（多项目 v1）运行报告

- 运行记录：[`longform_example/1013101_1st/`](https://github.com/HaFred/rsi-1st-impl-design/tree/5c3d12e054f9824dd38387794948f1548fe64e46/benchmarks/longform_example/1013101_1st)（`report.json`、`summary.json`、`search.json`、`calibration.json`、`promotion/decision.json`，已进版本库）；逐项目产物 `projects/*/`（outcome.json、trajectory、`timeline.mp4` 等）与 `videos/` 仍在 `outputs/longform_rsi/101318_1strun/`
- 优化器：`rsi_harness/longform/optimize.py`（CLI：`rsi_harness.cli longform-optimize`），配置 `configs/longform_gepa_h800.yaml`
- 项目集：10 个五段 `ProjectSpec`，train 2 / validation 2 / promotion 4 / test 2（`benchmarks/longform_*_5clip_v1.yaml`）
- 服务：H3 fl2va TP2 `:30010`（GPU 6,7）、production `:8000`、reflection Qwen3.5-9B `:8001`、Jev `:8085`、UnifiedReward-2B 裁判 `:8090`（GPU 5）
- 物理 H3 请求：**145**（search 83 / promotion 43 / test 19），单片段约 52–59 s，单项目约 5 min
- 结论：晋升 **通过**，champion = `gepa-base.1`（只改了 `memory` 组件）

## 1. 摘要

| 阶段 | 结果 |
| --- | --- |
| 校准（仅 train） | 回环阈值 0.9246（由 train base 的 t2va 段首末帧相似度 0.8746 / 0.7572 + 0.05 推出，裁剪到 \([0.6,0.95]\)） |
| 搜索（train 反思 / validation 选择） | 9 个候选；base validation 0.7239 → best 0.7335（+0.0096）；改动组件仅 `memory` |
| 晋升（4 个 promotion 项目，base 与 best 各评一次） | **接受**：均值 +0.1143，4/4 项目提升，无项目回退 > 0.05；晋升为 `gepa-base.1` |
| 测试（2 个 test 项目，只进报告） | base 0.3596（1 个无效）vs best 0.6097 |

**一句话：**搜索只找到一个很小的 validation 增益（+0.0096），但它在 4 个未见过的 promotion 项目上稳定地带来 +0.1143。增益几乎全部来自 `state_confirmed_rate`（promotion：0.50 → 0.875），而片段画质分（`segment_score_mean`）**没有**提升（0.630 → 0.633）。也就是说，这次晋升买到的是"已提交的连续性事实在后续片段里被视觉证据确认得更频繁"，不是更好看的画面。

## 2. yaml 定义

`benchmarks/longform_*_5clip_v1.yaml` 每个文件是一个 `ProjectSpec`，schema 只在代码里定义：[`rsi_harness/longform/models.py`](https://github.com/HaFred/rsi-1st-impl-design/blob/5c3d12e054f9824dd38387794948f1548fe64e46/rsi_harness/longform/models.py) 的 `ProjectSpec`（及其子模型 `ProjectTarget`、`ContinuityContract`、`SegmentSpec`、`StitchSpec`、`SplitPolicy`），由 `ProjectSpec.from_yaml()` 用 `yaml.safe_load` 读入后经 pydantic 校验。所有模型都是 `extra="forbid"`：写错或多写一个字段名会直接报错，而不是被忽略。读取方只有 `rsi_harness.cli longform`（单项目 pilot）与 `longform-optimize`（按配置里的 `projects` glob 读全部文件）；JSONL 的 `load_tasks()` 不读这些文件。

### 2.1 顶层字段

| 字段 | 类型 | 必填 | 含义与用途 |
| --- | --- | --- | --- |
| `schema_version` | 字面量 `1` | 是 | schema 版本，目前只接受 1 |
| `project_id` | str | 是 | 项目唯一 ID；`longform-optimize` 要求全部项目不重复 |
| `title` | str | 是 | 作品名，写进每段 brief 的首行与反思摘要 |
| `kind` | str | 是 | 分类标签（`longform-continuity` / `longform-continuity-pilot`），只做记录 |
| `source_dataset` | str | 否，默认 `""` | 动作来源（`original` 或 `benchmarks/tasks_gepa_v1.jsonl`），只做记录 |
| `target` | `ProjectTarget` | 是 | 每段 H3 生成参数，见 2.2 |
| `continuity_contract` | `ContinuityContract` | 是 | 跨段共享的世界设定，见 2.2 |
| `segments` | list[`SegmentSpec`] | 是，≥ 1 | 按文件顺序执行的段落，见 2.3 |
| `stitch` | `StitchSpec` | 是 | 拼接规范，见 2.2 |
| `split_policy` | `SplitPolicy` | 是 | `status` 决定项目所属任务集；`rule` 是隔离说明，只做记录 |

### 2.2 `target` / `continuity_contract` / `stitch` / `split_policy`

| 字段 | 类型 | 约束 | 含义 |
| --- | --- | --- | --- |
| `target.task_type` | 字面量 `t2va` | 默认 `t2va` | 项目声明的任务类型；第 2–5 段由 producer 带首帧 keyframe 改走 fl2va |
| `target.short_edge` | int | | 短边像素（768） |
| `target.aspect_ratio` | str | | 如 `"16:9"`，交给服务决定实际画布 |
| `target.duration_seconds` | float | 4.0–15.0 | 单段请求时长 |
| `target.frame_rate` | float | | 帧率（24.0），也是拼接输出帧率 |
| `target.num_inference_steps` | int | > 0 | 采样步数 |
| `target.expected_frames` | int | > 0，且必须等于 \(\lceil \text{duration} \times \text{fps} \rceil\) 按 17n+5 上对齐的结果 | 校验产物帧数（5 s × 24 fps → 124） |
| `continuity_contract.project_world` | str | 必填 | 世界设定，写进每段 brief 与反思用的项目摘要 |
| `continuity_contract.recurring_motifs` | list[str] | 默认 `[]` | 反复出现的母题，目前只做记录 |
| `continuity_contract.audio_policy` | str | 默认 `""` | 非空时作为 "音频：…" 写进每段 brief |
| `continuity_contract.visual_policy` | str | 默认 `""` | 非空时作为 "画面：…" 写进每段 brief |
| `stitch.order` | list[str] | 必须与 `segments` 的 `segment_id` 顺序完全一致 | 拼接顺序 |
| `stitch.video_transition` | 字面量 `cut` | 默认 `cut` | 画面只支持硬切 |
| `stitch.audio_crossfade_seconds` | float | 0.0–1.0 | 相邻段音频 crossfade（0.12） |
| `stitch.loudness_target_lufs` | float \| null | −40 到 −10，默认 −23 | 拼接前把每段的 EBU R128 integrated loudness 拉到该值（线性增益 ±20 dB 内，再限幅到 −1 dBFS）；`null` 关闭 |
| `stitch.output` | str | 默认 `timeline.mp4` | 项目目录下的成片文件名 |
| `split_policy.status` | str | `longform-optimize` 只接受 `train` / `validation` / `promotion` / `test` | 项目级切分 |
| `split_policy.rule` | str | 默认 `""` | 隔离规则的文字说明 |

`longform-optimize` 还额外要求：`target` 的 `short_edge`、`aspect_ratio`、`duration_seconds`、`frame_rate`、`num_inference_steps` 与评测政策（`run_config` 指向的 `evaluation_policy.generation`）逐项相等；`segments` 数等于配置的 `clips_per_project`（5）；四个任务集都至少有一个项目。

### 2.3 `segments[]`（`SegmentSpec`）

| 字段 | 类型 | 必填 | 含义与用途 |
| --- | --- | --- | --- |
| `index` | int ≥ 1 | 是 | 段序号；必须按文件顺序为 1..n |
| `segment_id` | str | 是 | 段 ID，项目内唯一；也是 `segments/NN_<id>/` 目录名 |
| `source_task_id` | str | 是 | 动作来源（`original` 或 `tasks_gepa_v1` 的 task_id），只做记录 |
| `purpose` | str | 是 | 本段叙事目标，作为 "本段目标：…" 写进 brief |
| `prompt` | str | 是 | 本段画面要求；写进 brief，**裁判也用它（而非 Director 改写后的文本）比对画面** |
| `depends_on` | list[str] | 否 | 上游段 ID，只能引用文件中更早的段；运行时上游未提交则本段记 `blocked` |
| `state_commit` | 映射 str → str | 否 | 本段声明要提交到 `StoryState` 的事实（`键: 值`） |
| `evidence` | 映射 str → str | 否 | 每个 `state_commit` 事实对应的英文 yes/no 视觉问题；P(yes) ≥ 0.5 才提交，否则记为 `withheld` |
| `payoff` | 映射 str → str | 否 | 检查**上游已提交**事实是否仍可见的 yes/no 问题，计入 `payoff_rate` |

### 2.4 跨字段规则与 YAML 写法

`SegmentSpec` / `ProjectSpec` 的校验器另外强制：

1. `evidence` 的键集合必须**等于** `state_commit` 的键集合（每个事实恰好一个问题）。
2. `payoff` 的键必须是更早段落已在 `state_commit` 中声明过的事实。
3. `segment_id` 不重复，`index` 为 1..n，`stitch.order` 与段顺序一致，`depends_on` 只指向更早的段。

`state_commit` 可以写成 YAML 流式列表 `[lantern: carried, weather: storm_coming]`（每项一个单键映射），也可以写成普通映射，加载时都归一化为 `{lantern: carried, weather: storm_coming}`；键重复会报错。值必须是字符串：YAML 会把未加引号的 `on`/`off`/`yes`/`no` 解析成布尔值，这类值会被拒绝，需加引号。

最小示例（取自 `longform_lighthouse_storm_5clip_v1.yaml`，省略后 3 段）：

```yaml
schema_version: 1
project_id: lighthouse-storm-5clip-v1
title: 海边灯塔起风
kind: longform-continuity
source_dataset: original
target: {task_type: t2va, short_edge: 768, aspect_ratio: "16:9", duration_seconds: 5.0,
         frame_rate: 24.0, num_inference_steps: 10, expected_frames: 124}
continuity_contract:
  project_world: "暴风雨将至的黄昏海岸与一座白色灯塔……"
  recurring_motifs: [brass_lantern, lighthouse_beam, rough_sea]
  audio_policy: "保留海浪、风雨和动作声；拼接处短 crossfade。"
  visual_policy: "统一 16:9、24 fps……"
segments:
  - index: 1
    segment_id: keeper-climb
    source_task_id: original
    purpose: "建立灯塔、守塔人、铜提灯与将至的风暴。"
    prompt: "黄昏的海边灯塔下，一位留白胡子的守塔人提着一盏铜色提灯走上……"
    state_commit: [lantern: carried, weather: storm_coming]
    evidence:
      lantern: "Is a person carrying a lantern?"
      weather: "Are there dark storm clouds or rough waves?"
  - index: 2
    segment_id: lamp-room
    source_task_id: original
    purpose: "点亮灯塔，让光束成为后续段落的共享事实。"
    prompt: "灯塔顶部的灯室里，守塔人点亮巨大的透镜灯……"
    depends_on: [keeper-climb]
    state_commit: [beacon: lit]
    evidence:
      beacon: "Is a bright lighthouse lamp shining?"
    payoff:
      lantern: "Is a lantern visible in the image?"
stitch: {order: [keeper-climb, lamp-room, ...], video_transition: cut, audio_crossfade_seconds: 0.12, output: timeline.mp4}
split_policy: {status: train, rule: "longform-v1 按项目切分：本作品只属于 train……"}
```

每个文件的 SHA-256 写入 run 的 `manifest.json`；改动任何字节后该 run 拒绝 `--resume`。

## 3. 机制（本次实际执行路径）

1. **校准**：只用 train 项目的 base run 定回环阈值，权重保持默认并冻结（`calibrated: true` 仅表示阈值来自 base run；报告标注 **not multi-project calibrated**）。
2. **搜索**：GEPA（pareto + round_robin，`reflection_minibatch_size: 1`）在 train 上反思、在 validation 上选择；每个 (candidate, project) 只生成一次并缓存 `outcome.json`。
3. **晋升 Gate**（固定阈值）：best 在全部 promotion 项目有效、均值差 ≥ 0.02、且无单项目回退 > 0.05。
4. **测试报告**：base 与 best 在 test 项目各评一次，只写报告，不反馈搜索。

项目分数 \(= 0.4\cdot\text{segment\_score\_mean} + 0.2\cdot\text{state\_confirmed\_rate} + 0.2\cdot\text{payoff\_rate} + 0.2\cdot\text{visual\_handoff\_mean} - \text{回环惩罚}\)，无效项目记 0。

## 4. 运行时间线（含一次计划内中断与续跑）

| 时间（UTC） | 事件 |
| --- | --- |
| 10-13 10:07 | 启动；完成 train 两项目（校准用） |
| 10-13 11:28 | 搜索结束：9 个候选，best = `b872a696…` |
| 10-13 11:33–11:42 | promotion base 通过 3/4 项目 |
| 10-13 11:45 | 按运维要求停止：SIGINT 控制器、快照 `interrupted_summary.json`、释放 GPU 6/7 |
| 10-14 01:45 | 重启 H3（TP2，`--tp-size 2`，`performance_mode memory`，GPU 6/7），`--resume` 续跑 |
| 10-14 01:55 | 预算上限调整被记录（promotion 40→60，test 20→25），搜索从缓存复用 |
| 10-14 02:41 | promotion 通过 → 晋升 → test 完成，`report.json` 落盘 |

续跑没有重新计费：搜索阶段的 83 次请求与 21 份已保存的长程任务执行结果全部复用，promotion 里被打断的第 4 个长程任务的 3 次已提交请求保持计费、目录重建。

## 5. 搜索结果

- 候选数 9（其中 4 个在 validation 上评分完整；其余因预算止损在部分项目上未评完，`missing_evaluations: 18`）。
- validation 均分：base 0.7239 → best 0.7335；在 train 上 best（1 项被评）0.7946 vs base 0.7757。
- **改动组件：只有 `memory`**（script / storyboard / director 未被改到）。base 的 `memory` 是空字符串，champion 把它写成 12 行制作守则，例如：

```text
Maintain consistent lighting, color palette, and resolution across all generated video segments ...
Ensure audio transitions use crossfades and maintain consistent volume levels to prevent disruptive audio jumps.
Verify that all established continuity facts from previous segments are visually represented in the current segment prompt.
Balance shot sizes to conclude segments with medium or wide shots to facilitate smoother transitions between clips.
```

需要注意：这些条目与我加在项目 YAML `visual_policy` 里的建议（"以中景/全景收尾"、"保持色调与节奏"）高度重合，因此其中一部分增益可能只是"把已有约束再写进 memory"，而不是模型获得了新能力。

## 6. 晋升判定（promotion 集，4 个长程任务）

| 项目 | base | best | Δ | base `state` | best `state` |
| --- | --- | --- | --- | --- | --- |
| desert-caravan | 0.7186 | 0.7813 | +0.0627 | 0.833 | 0.833 |
| harbor-dawn | 0.3683 | 0.6887 | **+0.3204** | 0.333 | 1.000 |
| science-fair | 0.6987 | 0.7112 | +0.0125 | 0.333 | 0.833 |
| tea-farm | 0.7570 | 0.8186 | +0.0617 | 0.500 | 0.833 |
| **均值** | **0.6356** | **0.7500** | **+0.1143** | 0.500 | 0.875 |

- 四个项目全部提升，无回退；`gepa-base.1` 已写入 `outputs/.rsi_store_longform` 并设为 champion。
- 提升主要来自连续性事实被确认：harbor-dawn 的 `state_confirmed_rate` 0.33 → 1.00，science-fair 0.33 → 0.83。
- 同期的 `segment_score_mean` 基本不动（0.630 → 0.633），`audio_jump_db_max` 反而 28.7 → 22.4 dB（仍是 16–25 dB 量级）。

## 7. 测试集（只进报告）

| 项目 | base | best | 说明 |
| --- | --- | --- | --- |
| subway-musician | 0.7192 | 0.8076 | 两个 arm 都有效；`state` 0.667 → 0.833，`payoff` 0.75 → 1.00 |
| autumn-orchard | **无效（0.0）** | 0.4117 | base 在第 3 段 `pie` 被判无效（`malformed video judge frames`），第 4 段因此被阻塞（3/5 段）；best 5/5 有效但 `state` 仅 0.167 |
| 均值 | 0.3596 | 0.6097 | 该 0.25 的差距**主要由 base 的无效项造成**，不宜当作均匀增益 |

![base（上）与 champion（下）在 subway-musician 测试项目上的采样帧：2 s / 12 s / 23 s](../assets/longform_v1_rsi_test_subway_base_vs_best.jpg)

## 8. 发现与风险

1. **裁判（UnifiedReward-2B）是状态确认的瓶颈。** 多项目统计里最常被否定的证据问题：`pie` 的 p(yes) 均值 0.0017、`harvest` 0.0、`route` 0.128、`clay_bowl` 0.206、`ladder` 0.211、`apples` 0.289、`dog`（payoff）0.357、`tea` 0.468。被否定的问题不会进入下游上下文，`state_confirmed_rate` 与 `payoff_rate` 因此被这类问题压住。这是评分口径问题，不是生成问题。
2. **回环惩罚在这次几乎不起作用。** t2va 片段的首末帧相似度天然就有 0.8746 / 0.7572，推出的阈值 0.9246 已接近上限；champion 的 `keyframe_return_max` 反而升到 0.93（promotion）与 0.954（autumn-orchard），惩罚只有 ~0.01 量级。用首末帧相似度检测"回环"的分辨率不足，需要换成末帧是否回到首帧场景内容或运动方向的判据。
3. **音频跳变没有被解决。** 各项目 `audio_jump_db_max` 在 15–45 dB（tea-farm base 达 45.3 dB），champion 没有改善这一项。当前硬切 + 0.12 s crossfade 的拼接策略对响度不连续不够。
4. **无效运行仍会出现。** base 在 autumn-orchard 上因裁判返回畸形输出丢失整段（已用 `skip_frames` 规避继承首帧的旧问题，但仍会命中）。无效项目记 0 会显著放大 arm 间差异，建议对无效情况单独报告而不是并入均值。
5. **搜索覆盖很薄。** 83 次请求只够校准 + validation + 8 轮提案，9 个被评测的候选里只有 4 个在 validation 上评完；pareto 选择建立在部分评测上。winner 是唯一的 memory-only 候选，但 `prompts.*` 并没有"没被搜索"：8 个子候选里 7 个改动了 `script`(×3)/`storyboard`(×2)/`director`(×2)，只是都没在 minibatch 上严格胜过父候选（或虽被接受但 validation 更低）。所以是"没有 prompt 候选胜出"，不是"prompt 从未被改写"。
6. **口径与噪声。** 单一 seed、`reflection_minibatch_size: 1`、权重是默认值未经多项目校准（报告已标注 not multi-project calibrated）；promotion 的 +0.11 与 validation 的 +0.01 之间的落差，也说明 validation 上 2 个长程任务不足以区分候选。

## 9. 复现

```bash
cd ~/fred/fred_design/RSI_1st_impl
export RSI_FFMPEG=/tmp/ffmpeg-7.0.2-amd64-static/ffmpeg RSI_FFPROBE=/tmp/ffmpeg-7.0.2-amd64-static/ffprobe

# 单项目 5 段 smoke（发 5 次 H3）
.venv-gepa/bin/python -m rsi_harness.cli longform --project benchmarks/longform_town_fair_5clip_v1.yaml

# 多项目长程 RSI（本次运行当时的命令；记录已迁到 longform_example/1013101_1st/，视频仍在原处）
.venv-gepa/bin/python -m rsi_harness.cli longform-optimize \
  --config configs/longform_gepa_h800.yaml --run-dir outputs/longform_rsi/101318_1strun

# 中断后续跑（复用候选缓存；只有 H3 预算上限允许变化）。新 run 的记录在
# benchmarks/longform_example/<run>/，--run-dir 指向那里；本 run 迁移后已不能续跑
.venv-gepa/bin/python -m rsi_harness.cli longform-optimize \
  --config configs/longform_gepa_h800.yaml --run-dir benchmarks/longform_example/<run> --resume

# 汇总（只读 outcome.json，不发请求）
python3 scripts/longform_report.py --run-dir benchmarks/longform_example/1013101_1st
```

结果文件：`readme.md`（run 目录总览：终止条件、项目分片、阶段结果、视频索引）、`videos.json` + `outputs/longform_rsi/101318_1strun/videos/<候选>/`（按 base/champion/其他候选分目录的成片链接）、`report.json`（全程）、`summary.json`（按 split/arm 的指标与问题级统计）、`search.json`（候选与验证分）、`calibration.json`（阈值与冻结政策）、`promotion/decision.json`（Gate 明细）；单项目记录 `outputs/longform_rsi/101318_1strun/projects/<hash>/`，拼接成片在其中的 `timeline.mp4`。

终止条件在 readme 与 `report.json` 的 `termination` 字段中记录：`completed`（全流程跑完）、`search_budget`（搜索预算不足以再做一次完整迭代）、`max_metric_calls`、`gepa_done`（GEPA 自行收敛）、`wall_time`、`stop_file`（`touch STOP`）、`phase_budget`、`service_failure`、`manual_interrupt`。本次为 `completed`，搜索阶段触发 `search_budget`（83/100 已用，剩余 17 < 每次迭代 20）。

过程日志：`logs/longform_rsi_101318.log`（本次运行的控制台输出，含搜索结果与 Gate 判定）、`logs/longform_stop_1125.log`（11:45 UTC 的停止与 GPU 6/7 释放记录）、`logs/longform_question_check.log` / `.json` 与 `logs/longform_question_check_harbor.json`（启动前的裁判恒真问题核查，第 8 节第 1 条的数据来源）。

## 10. 下一步建议

已合并到 [`longform_example/1013101_1st/plan.md`](https://github.com/HaFred/rsi-1st-impl-design/blob/5c3d12e054f9824dd38387794948f1548fe64e46/benchmarks/longform_example/1013101_1st/plan.md)，包括本页第 7、11 节的发现（评分口径、回环判据与首尾 keyframe、音频拼接、搜索覆盖、多 seed 与权重校准），本页不再单列。

## 11. Base Harness 与 Best Harness 对照

| Harness | 候选 hash | Harness 文件 | 说明 |
| --- | --- | --- | --- |
| Base | d16c2e959f5b | `longform_example/1013101_1st/base.yaml` | 未修改的 base harness（与 run_config 的 `base_harness` 相同） |
| Best | b872a696718f | `longform_example/1013101_1st/best.yaml`；`longform_example/1013101_1st/candidates/b872a696718f78927b283d56633579288cdaa3acefe0d5e42c35727af57b4362/harness.yaml` | 本次搜索选出的候选；改动组件 ['memory'] |
| Champion | b872a696718f | `outputs/.rsi_store_longform/harness_store/gepa-base.1.yaml` | Gate 接受后写入 store 的版本 `gepa-base.1`（内容即 Best） |

成对评测（同一项目、同一 seed，base 与 best 各生成一次；S = 项目分数，R = 逐段 total R 的均值）：

| 分片 | 项目 | Base S | Best S | Base R | Best R | Base 成片 | Best 成片 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| promotion | desert-caravan-5clip-v1 | 0.719 | 0.781 | 0.639 | 0.634 | `outputs/longform_rsi/101318_1strun/videos/base/promotion_desert-caravan-5clip-v1.mp4` | `outputs/longform_rsi/101318_1strun/videos/best/promotion_desert-caravan-5clip-v1.mp4` |
| promotion | harbor-dawn-5clip-v1 | 0.368 | 0.689 | 0.641 | 0.650 | `outputs/longform_rsi/101318_1strun/videos/base/promotion_harbor-dawn-5clip-v1.mp4` | `outputs/longform_rsi/101318_1strun/videos/best/promotion_harbor-dawn-5clip-v1.mp4` |
| promotion | science-fair-5clip-v1 | 0.699 | 0.711 | 0.589 | 0.610 | `outputs/longform_rsi/101318_1strun/videos/base/promotion_science-fair-5clip-v1.mp4` | `outputs/longform_rsi/101318_1strun/videos/best/promotion_science-fair-5clip-v1.mp4` |
| promotion | tea-farm-5clip-v1 | 0.757 | 0.819 | 0.651 | 0.637 | `outputs/longform_rsi/101318_1strun/videos/base/promotion_tea-farm-5clip-v1.mp4` | `outputs/longform_rsi/101318_1strun/videos/best/promotion_tea-farm-5clip-v1.mp4` |
| test | autumn-orchard-5clip-v1 | 0.000（无效） | 0.412 | 0.647 | 0.652 | —（未拼接） | `outputs/longform_rsi/101318_1strun/videos/best/test_autumn-orchard-5clip-v1.mp4` |
| test | subway-musician-5clip-v1 | 0.719 | 0.808 | 0.598 | 0.612 | `outputs/longform_rsi/101318_1strun/videos/base/test_subway-musician-5clip-v1.mp4` | `outputs/longform_rsi/101318_1strun/videos/best/test_subway-musician-5clip-v1.mp4` |

上表汇总（R 与各轴先在项目内按片段平均，再与 S 一样按项目平均）：

| 指标 | Base | Best | Δ |
| --- | --- | --- | --- |
| S（项目分数） | 0.5436 | 0.7032 | 0.1596 |
| R（逐段 total R） | 0.6272 | 0.6326 | 0.0054 |
| video 轴（UnifiedReward） | 0.5066 | 0.5202 | 0.0135 |
| story 轴（Jev） | 0.7481 | 0.7452 | -0.0029 |
| editing 轴 | 0.9083 | 0.8950 | -0.0133 |

## 12. 讨论：harness 改进后 R/S 是否上升？是否真实反映视频质量？

**结论：S 明显上升，R 基本没动。S 的上升主要来自"剧情事实被画面兑现"和一次 base 无效运行，而不是画面质量；在能目测核对的项目上，这部分提升是真的，但整体样本太小、单 seed，不能当作 harness 普遍更好的证据。**

1. **R（逐段 total R = 0.60·video + 0.25·story + 0.15·editing）几乎不变。** 6 个成对项目上 R 只从 0.627 升到 0.633（+0.005）：video 轴 +0.014，story 轴 −0.003，editing 轴 −0.013。逐项目的 R 差值在 −0.014 到 +0.022 之间、正负都有，均值 +0.005、标准差约 0.013，落在单次生成的随机波动内。也就是说，在短片段裁判看来，Best harness 生成的每个 5 s 片段并没有更好看。

2. **S（项目分数）从 0.544 升到 0.703（+0.160），但来源要拆开看：**

   | 来源 | 对平均 S 增量的贡献 | 是否反映真实改进 |
   | --- | --- | --- |
   | autumn-orchard 的 base 运行无效（第 3 段裁判返回畸形输出，第 4 段被阻塞，整项目记 0） | +0.069（约 43%） | 否：这是裁判的偶发故障，与 harness 无关 |
   | `state_confirmed_rate`（提交的连续性事实被 2B 裁判确认） | +0.056（约 35%） | 部分是：见下面 harbor-dawn 的目测 |
   | `payoff_rate`（上游事实在后续段落仍可见） | +0.042（约 26%） | 部分是；其中 harbor-dawn 的 +0.033 是评分口径放大的结果（见第 4 点） |
   | R（`segment_score_mean`） | +0.002（约 1%） | — |
   | 回环惩罚 | −0.008 | Best 的回环反而更严重（science-fair 首末帧相似度 0.70 → 0.96，被罚 0.096） |

3. **在能核对的项目上，"事实被确认"与画面一致。** harbor-dawn 的 base 里，码头没有出现橙色浮标（P(yes)=0.24），"卸鱼"一段没有鱼筐（0.17），"拍卖"一段只有一个人对着镜头说话，没有人群围着鱼筐（0.001）；Best 里浮标（0.999）、满筐的鱼（0.92）、围着鱼筐的人群（0.95）都出现了。下图上排为 base、下排为 Best，取 5 段各自的中间帧：

   ![harbor-dawn：base（上）与 Best（下），每段中间帧](../assets/longform_v1_rsi_promotion_harbor_base_vs_best.jpg)

   所以对 harbor-dawn 自己而言，它的 S 从 0.368 升到 0.689（+0.32），对应的是**剧情和跨段连续性真的更好**，不是裁判被骗；这个判断不能外推到 6 个长程任务的平均 S 增量（+0.160）——后者有约 43% 来自 autumn-orchard 的无效运行，与剧情无关。不过 base 与 Best 的导演提示同样在 5/5 段里写了浮标、鱼、人群，差别出在生成结果而不是提示措辞上。改动只在 `memory`，单 seed 下无法区分是 memory 起了作用，还是这次采样运气更好。

4. **评分口径放大了差距。** 当上游事实没被确认时，下游根本不会问 payoff 问题（harbor-dawn base 为 "0/0"）；`payoff_rate` 缺失时按 0 计，又额外扣掉 0.2。于是同一个"浮标没出现"被扣了两次：一次在 state，一次在 payoff。harbor-dawn 的 +0.32 里有 0.2 来自这里。

5. **S 不衡量、而观众会注意到的质量问题，Best 并没有改善：**
   - 回环：promotion 上 `keyframe_return_max` 均值从 0.86 升到 0.93，片段更倾向于回到交接帧附近结束；
   - 音频跳变：promotion 均值 28.7 → 22.4 dB，主要因为 tea-farm 从 45.3 降到 23.1；science-fair、desert-caravan 反而变差。各项目仍在 16–25 dB，切点处听感依然明显；
   - 画面质量：video 轴只 +0.014，且是逐帧打分，看不到时序上的问题。

**怎么读这次的晋升：** Gate 用的是 S，所以它判定 Best 更好，规则上没有问题；但"Best 生成的视频质量更高"这句话目前**不成立**。更准确的说法是：在 4 个 promotion 项目和 1 个可比的 test 项目上，Best 的成片更常把剧本要求的道具和事件拍出来；而且这个差距可能被单 seed 噪声和 payoff 的口径放大了。要让 S 的上升可以当作质量信号，至少需要：多 seed 重复；把无效运行单列，不按 0 并进均值；payoff 缺失时不计分，而不是记 0；再加一个独立于 2B 裁判的人工或更大模型的抽查。
