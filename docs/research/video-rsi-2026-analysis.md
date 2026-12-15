# Video Generation RSI：2026 研究分析与 H3-rsi 源码定位

**更新日期：2026-10-23。** 本文将原研究材料整理为独立分析：先界定 L1–L5，再比较代表性方法，最后依据本地源码和冻结实验记录评估 H3-rsi。分级是本文的分析框架，不是学界统一标准，也不是不同论文分数可直接比较的排行榜。

**结论：H3-rsi 已实现受约束的 Prompt/Memory 级 Harness 演进，可定位为 L4 原型；当前源码还提供 Train-only 的经验检索与对比提案能力，但已有实验不等于验证了这些新能力的收益。自动修改工作流代码、连续多代可泛化提升及 Model–Harness 联合训练仍需后续实验。**

本地核对范围是 `D:/fredcode/rsi-1st-impl-design/rsi_harness`（源码 HEAD `1d4773b9c48698db6ec8793870118a28afd5ab14`），实验档案来自本仓库（核对时 HEAD `b7f124d9496b5be4c6c23413a0b2dd2120760f0f`）。这是源码阅读与档案分析，没有重新运行生成、训练或 GPU 实验。外部重点候选已对照论文或官方仓库；其余阅读线索保留为初筛清单，不宣称完成全部复现或穷尽 2026 年工作。

## 1. L1–L5：优化对象与跨任务持久性

| 等级 | 核心机制 | 是否具有长期自进化 |
|---|---|---|
| L1 | Self-Refinement：Critic 评价后重新生成 | 否 |
| L2 | Test-Time Optimization：多轮搜索、比较、改写 | 通常否 |
| L3 | Persistent Memory / Skill Learning：保存经验供未来任务使用 | 部分 |
| L4 | Harness / Policy Evolution：修改未来任务所使用的代码、策略或工作流 | 是 |
| L5 | Recursive Model-Harness Co-Evolution：Harness、Reward、训练策略或模型共同持续迭代 | 更强的 RSI 目标 |

表格保留原定义，但需补充三个使用条件：

- **等级不是严格的功能包含关系。** 实现 L4 外层 Harness 搜索，不意味着生产过程中一定有 L1 式 Critic→重生成内循环。
- **视频内状态不等于跨任务经验。** 同一作品中记住红伞、角色位置或上一段末帧，只支持连续生产；只有被后续新任务复用的经验/技能才支持 L3 的长期学习解释。
- **L4 的“是”指机制目标。** 要证明持续进化，还需持久变更、独立评估、版本继承和多代结果；仅能编辑代码或保存一段 Memory 不足以证明泛化收益。L5 也不要求任意放开 Judge 自修改，固定独立评估仍是重要约束。

因此，比较时至少记录：修改什么、何时修改、是否跨任务保存、怎样验证、哪些部分固定，以及生成/视觉 token/训练预算是否可比。

## 2. 研究范围与代表性工作

### 2.1 视频生成与生产 Agent 初筛清单

下面保留原材料中的 14 项阅读线索；“公开实现”列沿用原材料的线索状态，不代表本次全部重新核实。L3/L4 重点候选的机制在下一节进一步核查；其他行的会议归属、完整代码与实验条件不作为本次逐项复现结论。RL 是更新方式，不应仅凭使用 RL 就自动归入 L4/L5。

| 工作 | 核心优化对象 | 级别 | 公开实现 |
|---|---|---|---|
| [CineForge](https://arxiv.org/abs/2608.29621) · 2026.08 | 跨故事 Production Policy、CaseMemory、策略补丁 | **L4** | 暂未核实完整代码 |
| [VideoWeaver](https://arxiv.org/abs/2606.08091) · 2026.06 | Composition Skills、Skill Creator、自演进评估 | **L3–L4** | [代码](https://github.com/JianhuiWei7/VideoWeaver) |
| [SAGE](https://arxiv.org/abs/2608.17468) · 2026.08 | 分镜导演规则、知识归因和技能演进 | **L3–L4** | [数据集](https://github.com/creDreams/PROSE) |
| [VideoGen-Agent](https://arxiv.org/abs/2609.24997) · 2026.09 | 多工具 Agent Policy、SFT + RL | **RL** | 演示公开，训练代码待发布 |
| [MVAgent](https://arxiv.org/abs/2609.30609) · 2026.09 | Shot-level RL、连续性状态、条件构造 | **RL** | 未核实完整代码 |
| [VISTA](https://arxiv.org/abs/2510.15831) · 2025 预印本／2026 会议线索 | Prompt、Multi-Agent Critic、候选选择 | **L2** | [项目页](https://g-vista.github.io/) |
| [VQQA](https://arxiv.org/abs/2603.12310) · 2026.03 | VLM Question/Answer、语义反馈、Prompt | **L2** | [项目页](https://yiwen-song.github.io/vqqa/) |
| [Co-Director](https://arxiv.org/abs/2604.24842) · 2026.04 | 多臂老虎机策略搜索、分层 Agent | **L2 / RL** | [项目页](https://co-director-agent.github.io/) |
| [A²RD](https://arxiv.org/abs/2605.06924) · 2026.05 | 长视频 Memory、分段生成与闭环修复 | **L2／状态记忆** | [说明与演示](https://github.com/dxlong2000/AARD) |
| [CANVAS](https://arxiv.org/abs/2604.13452) · 2026.04 | 角色、场景、道具的视觉连续性记忆 | **状态记忆，不据此判 L3** | 研究项目 |
| [ViMax](https://arxiv.org/abs/2606.07649) · 2026.06 | 完整视频生产 Agent 工作流 | **L1–L2** | [完整工程仓库](https://github.com/HKUDS/ViMax) |
| [ScriptAgent](https://arxiv.org/abs/2601.17737) · 2026.01 | Script / Director / Critic 协作 | **L1–L2** | 论文；代码未核实 |
| [One Sentence, One Drama](https://arxiv.org/abs/2605.22144) · 2026.05 | 剧本辩论、多阶段 Reviewer、视频修复 | **L1–L2** | 论文；代码未核实 |
| [GenMAC](https://arxiv.org/abs/2412.04440) · 2024 预印本／2026 会议线索 | Design–Generate–Redesign，多 Agent 修复 | **L2** | [推理代码](https://github.com/Karine-Huang/GenMAC) |

### 2.2 视频理解与通用 Harness 演进

| 工作 | 可借鉴机制 | 本文定位 | 任务边界 |
| --- | --- | --- | --- |
| [VideoHarness-RSI](https://arxiv.org/abs/2608.24302)／[官方仓库](https://github.com/Tencent/VideoHarness-RSI) | 冻结 VLM，搜索可执行上下文构建程序 | L4：可执行 Harness 演进 | 视频理解，不直接证明生成质量收益 |
| [Video-RSI](https://arxiv.org/abs/2609.37950)／[官方仓库](https://github.com/bingjunluo/Video-RSI) | 主动回看训练视频、检验失败解释，再做成本感知修订 | L4：证据获取与使用策略演进 | 视频理解；需改造成生成阶段诊断 |
| [ModularRSI](https://arxiv.org/abs/2609.14857)／[官方仓库](https://github.com/IQuestLab/ModularRSI) | 同任务成功/失败对比、跨任务归纳、受限模块修改与集成 | L4：模块化 Harness 演进 | 编程/终端任务，不是视频生成 Benchmark |
| [HELIX](https://arxiv.org/abs/2608.13951)／[官方仓库](https://github.com/HKUDS/HELIX) | 可追溯组件变更和验证轨迹，产出后续训练数据 | L4 基础设施，面向 L5 | 已报告代码修复的一轮演进，不能据此声称完成多代联合训练 |

### 2.3 L3/L4 候选的实际借鉴点

**CineForge：跨故事的阶段策略演进。** 论文把生产轨迹归纳为复发模式和阶段补丁，再经过结构 replay 与配对评估保留更新。适合借鉴“从一次失败中抽象可复用的阶段策略”，而不是把某个故事的具体解法直接存成经验。作者报告 CineScope 指标 4.024→4.380；这个指标不能与 H3-rsi 的 R_project 比较，也不构成统一最强结论。[论文](https://arxiv.org/abs/2608.29621)

**VideoWeaver：可复用组合技能。** 重点是让 Agent 为任务组合基础工具，并用执行轨迹与成片反馈修订类别级组合/创建技能。H3-rsi 的生产顺序目前固定，适合先借鉴技能接口与过程评审，而不是直接把自然语言 Memory 当作可执行 Skill。论文提供 16 类、285 个案例的基准；官方仓库公开技能与优化相关实现，但有代码不等于本地已复现。[论文](https://arxiv.org/abs/2606.08091)／[代码](https://github.com/JianhuiWei7/VideoWeaver)

**SAGE：规则级归因和检索。** 将导演规则与每个叙事组的采用记录绑定，用局部反馈更新具体规则，再按场景路由。与 H3-rsi 的模块级 Prompt diff 和经验记录相比，其借鉴点是更细的规则使用链；重点也在分镜，不是端到端视频生成模型联合训练。[论文](https://arxiv.org/abs/2608.17468)／[PROSE 数据集](https://github.com/creDreams/PROSE)

**VideoHarness-RSI / Video-RSI：把可执行观测策略作为候选。** 前者优化冻结 VLM 的上下文构建程序，后者进一步通过主动调查寻找当前 Trace 没有取得的证据。迁移到生成任务时，可把变异范围限制在参考资产选择、失败诊断和观测采样；需要重新建立生成质量与成本的配对评价，不能挪用理解准确率作为生成收益。

**ModularRSI：有范围的模块演进。** 五个功能模块和成功/失败对比提供了更清晰的修改归因。H3-rsi 已有文本组件隔离及可选对比提案，但没有自动编辑这些 Python 功能模块；两者不能仅因都叫“模块化”而视为等价。

**HELIX：为训练准备可验证的兄弟轨迹。** 与 H3-rsi 保存候选、状态和输出一样重视干预身份；其额外借鉴点是明确的训练数据产物和组件接口。形成训练数据、实际训练 checkpoint、再证明下一轮 Harness 演进有收益，是三个不同阶段。

**A²RD / CANVAS：连续性基础设施。** 两者分别强调长视频逐段闭环和视觉分镜的角色/背景/场景连续性。它们与 StoryState 有工程相似性，但作品内记忆不足以单独证明跨作品 L3/L4。A²RD 还有任务内修复，而 H3-rsi 当前失败的事实检查不会自动触发重生成。[A²RD](https://arxiv.org/abs/2605.06924)／[CANVAS](https://arxiv.org/abs/2604.13452)

### 2.4 RL、评审与生产基础层

[VideoGen-Agent](https://arxiv.org/abs/2609.24997) 通过 SFT 和 Agentic RL 学习工具决策；[MVAgent](https://arxiv.org/abs/2609.30609) 把候选比较和策略优化下沉到镜头级。它们为未来的 credit assignment 提供参考，但“训练过工具策略”不等于已经具备无人干预的多代 RSI。

[VISTA](https://arxiv.org/abs/2510.15831) 的候选比较与多维 Critic 更适合作为任务内优化参考。其他原材料阅读线索包括 [VQQA](https://arxiv.org/abs/2603.12310)、[Co-Director](https://arxiv.org/abs/2604.24842)、[DirectorBench](https://arxiv.org/abs/2605.30090)、[VideoReward/VideoAlign](https://github.com/KlingAIResearch/VideoAlign)、[ViMax](https://github.com/HKUDS/ViMax)、[MovieAgent](https://arxiv.org/abs/2503.07314)、[VideoAgent](https://arxiv.org/abs/2410.10076)、[CineWeaver](https://arxiv.org/abs/2607.26529) 与 [GRPO 综述](https://arxiv.org/abs/2603.06623)。这些方向可支持生产、评价或训练基础设施，不应全部列为已经完成跨任务 RSI 的系统。

## 3. H3-rsi：本地源码已经能核实什么

### 3.1 实验档案与实现工程各自承担什么

**本仓库主要承载实验与展示材料，但本地已经具备可阅读的实现工程，不能再把“公开档案没有打包全部源码”写成“无法核实内部逻辑”。** 核查入口是兄弟目录 [`rsi_harness`](../../../rsi-1st-impl-design/rsi_harness/docs/README.md)。本节结论来自实际源码；它不等于确认公开 GitHub 已同步全部文件、外部服务权重或运行环境，也不等于完成从零复现。

| 能力 / 边界 | 源码入口 | 可直接核实的行为 |
| --- | --- | --- |
| 候选可修改范围 | [codec.py](../../../rsi-1st-impl-design/rsi_harness/optimization/codec.py#L27) | 编码五个 Agent Prompt 与 Memory；decode 从 base 深拷贝，仅覆盖这六个文本字段 |
| 固定生产流程 | [pipeline.py](../../../rsi-1st-impl-design/rsi_harness/agents/pipeline.py#L61) | Script→Storyboard→Director→H3→Critic→Editor；没有通用的 Critic→自动重生成循环 |
| 共享 Memory 的实际注入 | [base.py](../../../rsi-1st-impl-design/rsi_harness/agents/base.py#L30) | Memory 追加到 Agent system prompt；它不是任意代码执行接口 |
| 短片 / 项目搜索适配 | [gepa_adapter.py](../../../rsi-1st-impl-design/rsi_harness/optimization/gepa_adapter.py#L69)、[project_adapter.py](../../../rsi-1st-impl-design/rsi_harness/optimization/project_adapter.py#L123) | 执行候选、记录结果、构造仅来自 Train 的反思材料 |
| 片段 Reward | [builder.py](../../../rsi-1st-impl-design/rsi_harness/reward/builder.py#L31) | 分别计算 video/story/editing/human 轴，按冻结配置聚合；不把文字计划分数等同于成片质量 |
| 状态与交接 | [producer.py](../../../rsi-1st-impl-design/rsi_harness/longform/producer.py#L64)、[models.py](../../../rsi-1st-impl-design/rsi_harness/longform/models.py#L185) | 已确认事实进入下段 brief；拒绝更新会移除旧值；每个五段项目沿用一个 Harness |
| 项目评价 | [evaluator.py](../../../rsi-1st-impl-design/rsi_harness/longform/evaluator.py#L176)、[ProjectScorePolicy](../../../rsi-1st-impl-design/rsi_harness/optimization/project_adapter.py#L26) | 汇总 C/F/P/H，再按冻结搜索或报告权重算分；不是单个 Judge 看完整电影 |
| 经验记录、导入与对比提案 | [experience.py](../../../rsi-1st-impl-design/rsi_harness/optimization/experience.py#L26) | 可选 off/experience/contrastive；配对 Train 观测、检索经验、额外 probes、导出快照并检查已知 held-out 来源重叠 |
| 基线与恢复 | [LongformRunConfig](../../../rsi-1st-impl-design/rsi_harness/longform/optimize.py#L115)、[使用说明](../../../rsi-1st-impl-design/rsi_harness/docs/05_longform.md#选择搜索基线与目标-store) | 新 run 可继承 store champion，或使用配置基线及独立 store；启动拒绝已知不匹配，恢复保留原 base |
| Gate 与版本登记 | [gate](../../../rsi-1st-impl-design/rsi_harness/longform/optimize.py#L191)、[_promote](../../../rsi-1st-impl-design/rsi_harness/longform/optimize.py#L860)、[registry.py](../../../rsi-1st-impl-design/rsi_harness/registry.py#L107) | 独立 Gate 与 champion-store 更新分开；登记前再次比较当前 champion 和 run base 的内容哈希 |

候选 Codec 的核心限制是：

```python
config = base.model_copy(deep=True)
config.prompts = {**base.prompts, **{key: candidate[key] for key in PROMPT_COMPONENTS}}
config.memory = parse_memory(candidate["memory"])
```

因此，当前搜索会改变未来任务所使用的可复用指令，但不会通过该接口编辑 Python 控制流、工具路由、ProjectSpec、Judge、Reward 权重或模型参数。这支持 **Prompt-level L4** 定位，不支持 Code-level L4 或 L5 的已完成声明。

### 3.2 三种“记忆”必须区分

| 层次 | 保存什么 | 何时变化 | 是否等于长期能力学习 |
| --- | --- | --- | --- |
| `StoryState` | 当前作品的事实、withheld 项与末帧引用 | 五段生产过程中 | 否，主要是作品内上下文 |
| Harness `memory` | 追加到所有 Agent 的自然语言启发式 | 外层候选搜索 / 版本继承 | 可跨任务持久化，但仍需独立验证收益 |
| Improvement experience | 带父/子候选、来源、分数和修改记录的经验 | 可选经验模式的 Train 评测与提案过程 | 有导出/导入和检索机制；不等于已有多代收益证据 |

`experience.py` 的证据类型约束 `split: train`，`load_snapshot()` 排除已知 held-out 来源重叠；对比模式会额外试验 probes，再独立评估组合提案。这比“只有一份没有来源的共享 Memory”更完整。但当前检索仍是受限记录检索，候选仍受六文本 Codec 约束，不是任意知识图谱或代码自修改。来源检查也不能保证发现未知语义近重复任务。

### 3.3 五段生产与外层搜索的边界

```mermaid
flowchart TD
  parent["父候选 Harness"] --> mutate["GEPA / 可选经验提案：修改受限文本组件"]
  mutate --> project["完整项目评测：同一 Harness 生成五段"]
  project --> state["逐段更新 StoryState 与首帧参考；Harness 不变"]
  state --> score["拼接后汇总 C/F/P/H"]
  score --> select["Train 比较；Validation 选择 winner"]
  select --> heldout["独立 Promotion：winner vs 冻结 base"]
  heldout --> gate{"Gate 是否通过？"}
  gate -->|"否"| retain["保留原 champion；不自动重新搜索"]
  gate -->|"是"| store{"store champion 仍匹配 base？"}
  store -->|"是"| promote["登记该 winner 为新 champion"]
  store -->|"否"| blocked["记录 Gate 接受与 store_note；不覆盖"]
```

生产 Agent 生成的是脚本、分镜和 H3 输入，不会在五段循环中自行修改 Harness。反思、候选筛选、持久晋升是另一个层级。也不能从存在 Critic Agent 推断当前实现会自动修复同一条视频。

## 4. 已有实验支持到什么程度

| Run | 实际变化与独立结果 | Champion 结果 | 能支持的结论 |
| --- | --- | --- | --- |
| `101214_1strun` | winner `4ddd73aa`；Promotion R_clip 0.6107→0.6528 | 成功登记 `gepa-base.1` | 文本 Harness 搜索可在该 held-out 任务集产生收益 |
| `101416_1strun` | winner `c1912a62`；Promotion R_project 0.792667→0.824728，Gate 记录 +0.03206 | Gate 通过，旧 run 的 base/store 不匹配阻止更新 | 相对该冻结 base 的项目级收益成立；不能称成功替换当时 champion |
| `101704_1strun` | winner `1d079e4c` 仅改 Memory；Promotion 均值 +0.004785，tea-farm seed 0 回退 −0.07474 | Gate 拒绝，无新 champion | 拒绝退化候选的控制机制有效；不能把候选计为已晋升能力 |

来源：[单片段 Gate](../../promotion/decision.json)、[101416 Gate](../../longform/101416_1strun/promotion/decision.json)、[101704 Gate](../../longform/101704_1strun/promotion/decision.json)、[运行与 Harness 索引](../examples/README.md)。`101704` 同时不满足均值增益 0.02；保存的 reason 明确列出 tea-farm 回退。

当前新增的 `base_source` 启动保护可以防止已知配置错配继续消耗预算，但不会改写旧实验结论。`101416` 的 Prompt/Storyboard 与旧 Memory 后来组合为新的冻结 `gepa-base.2`，有[采用记录](../../longform/101704_1strun/base.yaml)；这种组合继承不等于已经完成无人干预的 Champion₀→Champion₁→Champion₂ 多代自动递归实验。

同样，源码存在 `experience/contrastive` 不等于上述三次冻结档案都启用了它，更不能把档案中的提升归因到没有对应配置与轨迹的功能。

## 5. 分数与视觉效果的证据边界

```text
R_clip = 0.60 video + 0.25 story + 0.15 editing
C = mean(R_clip)
S_project = 0.70 C + 0.30 H
R_project = 0.40 C + 0.20 F + 0.20 P + 0.20 H
```

以上是展示运行的冻结口径；公式假设组件均存在且 loop penalty 为零，缺失值重归一化以该 run 的 policy 为准。`F` 检查新声明事实是否被视觉确认，`P` 检查先前确认事实在后续指定场景中是否兑现；`H` 只是相邻边界帧的像素相似度。Story/editing 有文本代理成分，不能代替时序运动、因果叙事与整片人工评价。[定义与源码](../walkthrough/07-data-splits-and-scores.md)

[tea-farm 的失败例子](../examples/11-tea-farm-longform-production.md) 表明：停留在相似的梯田画面不能证明完成制茶剧情；更高的其他项目 Validation 平均 S 也不等于这条视频改善。[town-fair](../examples/11-town-fair-longform-production.md) 同样有后段场景漂移、动作未完成和音频跳变。需要把每条视频、seed、候选 hash 和评分来源关联起来。

## 6. 与其他 L3/L4 路线的异同

| 对比维度 | H3-rsi 当前实现 | 可借鉴的外部路线 | 尚缺的验证 |
| --- | --- | --- | --- |
| 跨任务策略 | 可持久化 Prompt/Memory；可选 Train-only 经验快照 | CineForge 的阶段补丁；SAGE 的规则归因 | 新故事、多代、同预算泛化 |
| 技能与流程 | 固定五 Agent 顺序；六文本 Codec | VideoWeaver 的组合技能；HELIX 的显式组件接口 | 真正可执行的流程/工具候选及合法性检查 |
| 失败解释 | 片段反馈、状态检查、可选真实帧和对比 probes | Video-RSI 的主动调查；ModularRSI 的跨任务对比 | 区分生成失败、Judge 误判与系统性策略缺陷 |
| 独立评估 | Train/Validation/Promotion/Test 与版本检查 | 配对 replay、预算匹配、跨域评估 | 更大样本、多 seed、Judge 可靠性与人类一致性 |
| 模型更新 | 展示运行冻结 H3/Agent/Judge；没有据此完成模型训练 | VideoGen-Agent、MVAgent、HELIX 的训练方向 | 可验证数据集、训练 checkpoint 和四组合独立 Gate |

更适合 H3-rsi 的路线是复用这些研究中的具体机制，而不是根据一个总分宣布取代哪套系统。新第 18 页给出[简明对照与分阶段计划](../walkthrough/18-rsi-levels-comparison-and-roadmap.md)。

## 7. 后续工作计划与完成条件

下面是建议计划，不是已完成能力或已经排期的承诺。

| 阶段 | 工作内容 | 交付物与完成条件 |
| --- | --- | --- |
| P0：把现有 L4 机制跑稳 | 在 DGX 分别验证 champion 继承与独立 store；冻结配置与数据；核查 reflection 失败及预算记账 | base/winner/champion 哈希与指针一致；新 run 不在已知错配下启动；所有拒绝与未更新原因可追溯 |
| P1：量化经验收益 | 比较 off、experience、contrastive；固定提案/生成总预算，probes 计入成本；新故事、多 seed | 配对效果、置信区间、任务级退化率、人评与请求成本；证明迁移而非只记住 Train |
| P2：阶段/规则归因 | 绑定脚本/分镜/参考资产决策到 failure record；用局部与动作检查补充 F/P/H | 可审计的规则采用链和局部失效原因；对照完整动作与静帧存在，报告 Judge 误差 |
| P3：受约束可执行 L4 | 从参考帧选择、工具路由或预算分配中先开放一个模块；其余固定 | 有类型接口、隔离执行、离线 replay、回归 Gate 和回滚；再在未见任务证明收益 |
| P4：多代递归 | 让真实晋升后的 champion 成为下一 run 的冻结 base，保留整条谱系；逐代使用未见的 Promotion/Test 作品，避免反复使用同一小型留出集产生选择泄漏 | 至少两次连续成功 store 晋升，以及独立 Test/成本报告；失败候选不算新一代 |
| P5：Model–Harness 联合研究 | 先明确训练 Agent Policy 还是 H3 生成器，再导出可验证轨迹并接入 verl-omni | 训练 checkpoint、数据谱系、四组合消融及整套系统的独立 Promotion；之后再声称 L5 证据 |

四组合设计采用已有[联合优化计划](../walkthrough/15-joint-optimization.md)：

```text
(H0, θ0): 原 Harness + 原模型
(H1, θ0): 只改 Harness
(H0, θ1): 只改模型
(H1, θ1): 联合配置
```

固定独立 Judge、评估协议与资源预算，先在 Validation 选择，再在新 Promotion 集验证完整系统版本。若未来研究 Reward/Judge 更新，应另设固定参考评价和版本对照，不能让候选通过修改裁判获得不可解释的提升。

## 8. 证据阅读入口

- [源码接口与合同总览](../../../rsi-1st-impl-design/rsi_harness/docs/README.md)：理解本地实现，不把“有代码”当成“实验已经成功”。
- [H3-rsi 主 README](../../README.md)、[运行索引](../examples/README.md)：核对候选、split、seed 和 champion 结果。
- [评分](../walkthrough/07-data-splits-and-scores.md)、[搜索边界](../walkthrough/05-search-boundary.md)：核对评价对象与允许修改的范围。
- [第 18 页：分级、对比与计划](../walkthrough/18-rsi-levels-comparison-and-roadmap.md)：面向项目介绍的精简版本。

论文与项目的链接随相关分析给出；原聊天内部引用 ID、提问记录和研究进度播报不再作为正文或证据来源。
