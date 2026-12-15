# Meta-RSI 接入 JiuwenSwarm - 设计

本文是设计草案，证据核对日期为 2026-12-02（香港时间）。视频Design Harness 优化是首个验收场景，基础设施优化是同一接入层要交付的第二项能力。 


## 0. 现状：JiuwenSwarm 当下RSI痛点
### 0.1 两个痛点：RSI无法一键启动，视频Designer缺乏RSI能力
1. RSI ❌：结构单一，仅提供harness（prompt）级别RSI和产物RSI，无法优化视频design的harness以及生成过程；入口过度抽象，启动harness RSI后仍然无法进行操作。
![alt text](docs/assets/image-1.png)
2. 视频designer ✅：目前在**任务-工作**或是**任务-设计**中可直接接入。
![alt text](docs/assets/designer_task_run.png)
![alt text](docs/assets/image.png)
    * 任务-工作：LLM agent，通过渲染代码生成视频；
    * 任务-设计：LLM agent + DiT agent，通过视频扩散模型生成视频。
    
---

<table align="center">
  <tr>
    <td align="center"><a href="docs/assets/jiuwendesigner_10s_output.mp4"><img src="docs/assets/jiuwendesigner_10s_output.webp" width="640" alt="JiuwenDesign 生成的 10 秒 JiuwenSwarm 宣传片预览"></a></td>
  </tr>
  <tr>
    <td align="center">JiuwenDesign 生成的 10 秒 JiuwenSwarm 宣传片预览</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/jiuwendesigner_10s_output_lastframe.webp" width="640" alt="JiuwenSwarm 宣传片最后一帧"></td>
  </tr>
</table>

3. **⚠️ 缺少持续改进闭环**，对于各插件：用户提交需求，JiuwenDesign 生成视频，用户按项目要求评价成片。Meta-RSI 用这些反馈提出改动，通过独立评测后，新版本可用于下一次制作。

   ```mermaid
   flowchart TB
       subgraph Production["当前项目 · 视频生成"]
           Brief["用户需求<br/>品牌风格 · 画面要求 · 表达重点"]
           Designer["JiuwenDesign Harness<br/>创作大纲 → 分镜 → 镜头 → 合成"]
           Video["交付成片"]
           Brief --> Designer --> Video
       end

       subgraph Improvement["跨项目 · Meta-RSI 持续改进"]
           Feedback["用户评价成片<br/>哪些镜头符合要求，哪些需要调整？"]
           Search["GEPA 搜索候选<br/>改进分镜提示词、项目记忆或生成策略"]
           Review{"独立评测<br/>同预算对比当前版本"}
           Upgrade["晋升新版本"]
           Keep["保留当前版本"]
           Feedback --> Search --> Review
           Review -->|确认改善| Upgrade
           Review -->|证据不足| Keep
       end

       Video --> Feedback
       Upgrade -->|下一次制作加载新版本| Designer

       classDef production fill:#e7f0ff,stroke:#2563ab,color:#102a43
       classDef search fill:#eee7ff,stroke:#6d28d9,stroke-width:2px,color:#291452
       classDef decision fill:#fff2d8,stroke:#a65e14,color:#482600
       classDef release fill:#ddf6e9,stroke:#158052,color:#0d3b28
       class Brief,Designer,Video production
       class Feedback,Search search
       class Review decision
       class Upgrade release
   ```

   **例如**，广告团队可以为同一客户持续制作宣传片，并对品牌风格、画面要求和表达重点给出反馈。经过验证的改进可在后续产品迭代中复用。

### 0.2 Jiuwenswarm现状观察核对（Dec 2, 2026）
[See here](docs/jiuwen_proof/README.md).

### 0.3 Meta-RSI 性能现状

已记录的五段长程实验在部分项目上提高了连续性事实通过率，画质轴变化很小。只有在同预算下观察到可复现的改善，才扩大搜索自由度。 [五段长程实验](benchmarks/longform_v1_rsi_report_zh.md) 

#### 0.3.1 Meta-RSI for Video Designer
Previews are 640 px wide at 8 fps, without audio or overlaid labels; [preview provenance](https://github.com/HaFred/H3-rsi/blob/92a478834f02c89f8b7b6dde3d40810b3a29cf49/slides_md/previews/provenance.json) records the encoding and media hashes. Segments play in order: `umbrella-arrival` → `kite-park` → `fountain-arrival` → `bakery-prep` → `potter-opening`. The [world setting and segment requirements](https://github.com/HaFred/H3-rsi/blob/92a478834f02c89f8b7b6dde3d40810b3a29cf49/slides_md/17-findings-and-pilot-prompts.md#town-fair-manually-constructed-five-segment-production-pilot) explain the intended actions. **Scores beside the four previews are means over four Validation projects, not scores for these town-fair videos.**

**Base** - `d16c2e95`, Train seed 1 preview; mean Validation S_project 0.7293 / R_project 0.7645

<a href="docs/assets/town-fair/assets/media4.mp4"><img src="docs/assets/town-fair/previews/town-fair_d16c2e95_base.webp" width="640" alt="Base harness d16c2e95: complete five-segment town-fair timeline"></a>

**1. Script rewrite** - `c863aae2` (round 1), Train seed 0 preview; mean Validation S_project 0.7436 / R_project 0.7698

<a href="docs/assets/town-fair/assets/media5.mp4"><img src="docs/assets/town-fair/previews/town-fair_c863aae2_script.webp" width="640" alt="Script rewrite c863aae2: complete five-segment town-fair timeline"></a>

**2. Storyboard rewrite** - `3252791a` (round 7), Train seed 1 preview; mean Validation S_project 0.7477 / R_project 0.7834

<a href="docs/assets/town-fair/assets/media6.mp4"><img src="docs/assets/town-fair/previews/town-fair_3252791a_storyboard.webp" width="640" alt="Storyboard rewrite 3252791a: complete five-segment town-fair timeline"></a>

**3. Script rewrite again** - `c1912a62` (round 57), Train seed 1 preview; mean Validation S_project 0.7516 / R_project 0.7672

<a href="docs/assets/town-fair/assets/media7.mp4"><img src="docs/assets/town-fair/previews/town-fair_c1912a62_script-again.webp" width="640" alt="Further script rewrite c1912a62: complete five-segment town-fair timeline"></a>

Each preview maps to one complete project, rather than independently selected clips. `c1912a62` is the search winner by mean Validation S_project; `3252791a` has the highest Validation R_project among these four. The independent gate result above concerns the final `c1912a62` winner on held-out projects, not any intermediate rewrite's Train video.

| Stage | Harness SHA prefix | Train seed | Source MP4 |
| --- | --- | ---: | --- |
| Base | `d16c2e95` | 1 | [media4.mp4](docs/assets/town-fair/assets/media4.mp4) |
| Script rewrite | `c863aae2` | 0 | [media5.mp4](docs/assets/town-fair/assets/media5.mp4) |
| Storyboard rewrite | `3252791a` | 1 | [media6.mp4](docs/assets/town-fair/assets/media6.mp4) |
| Script rewrite again | `c1912a62` | 1 | [media7.mp4](docs/assets/town-fair/assets/media7.mp4) |

<details>
<summary>Selected action, fixed visual checks and the detailed production comparison</summary>

The `kite-park` requirement asks for a child in a green jacket catching a falling paper kite. The comparison below shows the base and final winner's complete second segments, not selected stills. The winner shows a colorful kite in the child's hands, while the base has no clearly visible kite there. This supports inspecting the requested prop/action, but does not by itself prove the full catching motion or establish a judge probability.

| Requested action | Base `d16c2e95` | Winner `c1912a62` |
| --- | --- | --- |
| Child holding a kite, `kite-park` | <a href="docs/assets/town-fair/assets/media4.mp4#t=5.166667,10.333333"><img src="docs/assets/town-fair/previews/town-fair_d16c2e95_kite-park.webp" width="330" alt="Base town-fair kite-park: no clearly visible kite in the child's hands"></a> | <a href="docs/assets/town-fair/assets/media7.mp4#t=5.166667,10.333333"><img src="docs/assets/town-fair/previews/town-fair_c1912a62_kite-park.webp" width="330" alt="Final winner town-fair kite-park: child holding a colorful kite"></a> |

The [worked comparison](https://github.com/HaFred/H3-rsi/blob/92a478834f02c89f8b7b6dde3d40810b3a29cf49/slides_md/subdocs_examples/11-town-fair-longform-production.md#5-expanded-segment-by-segment-comparison) covers **base versus the first Script rewrite `c863aae2`**, not the final winner. For those displayed productions, S_project is **0.72352 → 0.72819** and R_project **0.65242 → 0.80776**; confirmed updates rise **5/11 → 9/11**, and executed payoffs **3/5 → 6/6**. These are individual Train production scores at different seeds. They cannot substitute for Validation means or held-out gate scores.

| Fixed ProjectSpec field | Town-fair example | Role in this run |
| --- | --- | --- |
| `prompt` + `state_commit` | Segment 2 requests the child/kite action and proposes `kite: recovered` | Requirements drive generation; a declaration is not visual proof. |
| `evidence.<fact>` | `kite`: “Is a child in a green jacket holding a kite?” | At P(yes) ≥ 0.5 the proposed fact enters confirmed state; otherwise it is withheld and an older confirmed value for that key is removed. |
| `payoff.<fact>` | Segment 3 checks whether the earlier red umbrella remains visible | Runs only when the key is in upstream confirmed state; pass/fail contributes to P without updating state. Skipped checks are excluded from its denominator. |
| Project evaluation | F summarizes confirmed updates; P summarizes executed payoff checks | Both have weight 0.20 in R_project. Neither directly enters S_project, though changed state can affect later generation. |
| Train feedback → reflection | Weak segment scores, evidence and transition diagnostics | Guides harness changes. Questions stay fixed; Validation selects and held-out Promotion gates the winner. |

For the recovered base/first-rewrite pair, evidence/payoff judging samples the middle and last frames and takes the maximum P(yes), not a whole-video probability. A failed check alone does not invalidate or regenerate a segment. Passing a prop-presence check also does not prove continuous visibility, exact identity or successful motion. See the [ProjectSpec reference](benchmarks/README.md#projectspec-field-reference).

</details>

#### 0.3.2 Meta-RSI for Omni-RSI

 Bundle | Task | Confirmed against fresh stock | Chain |
|---|---|---|---|
| `releases/t1_minicpmo_4_5_lora_step_gepa` | `t3_minicpmo_thinker_whole_step_throughput_phases` | training step 1.547x | iterations 3, 16; 10 switches; the candidate's settings overrides were dropped by the ablation |
| `releases/t4_minicpmo_4_5_serving_gepa` | `t4_minicpmo_inference_throughput` | worst metric: 1.219x of stock | 3 patches, 2 switches |

## 1. 决策

**核心创新是把 GEPA（Genetic-Pareto）的演化搜索做成Jiuwenswarm上可拓展的 RSI middleware。** 
搜索按评测案例或评分轴保留各有优势的候选，再从 Pareto 前沿抽样父代。一个候选即使总分暂未领先，只要在部分案例上有优势并通过宿主准入，仍有机会成为下一轮改动的起点。这让互补的候选谱系都能继续探索。 [GEPA 论文](https://arxiv.org/abs/2507.19457v2) · [共享前沿实现](https://github.com/SamitHuang/omni_rsi/blob/e94cc42044581f19181dd4bc061f36b07f759cfd/rsi/orchestrator/gepa/frontier.py)

**以 H3-RSI 的 middleware 重构为入口，赋予 JiuwenSwarm 基础设施 RSI（Infra RSI）能力，并替换视频 Harness 优化的执行路径。** 同一工作台可提交两类任务。视频任务由 H3-RSI 评估提示词与生成策略，交付成片、评测和可启用的版本。基础设施任务由 OmniRSI 评估已登记训练栈的代码与配置候选，交付正确性、性能证据及可审阅的发布包。JiuwenSwarm 负责授权、任务、运行状态和结果呈现。

本仓 `3e8ccfd` 已让 H3-RSI 短片与长程控制器通过 `rsi.orchestrator.gepa` 共享候选选择和状态转换。OmniRSI PR #5 的契约以制品引用、分数和排序表达候选，两类宿主据此复用同一搜索核心，并各自定义候选格式、合法变异与验证规则。H3-RSI 可以逐步开放 director、共享记忆与结构化生产策略。OmniRSI 可以探索任务授权范围内的代码差异和训练配置。此次重构补齐 JiuwenSwarm 的任务绑定、恢复、事件与证据交付。 [H3-RSI 接入提交](https://github.com/HaFred/rsi-1st-impl-design/commit/3e8ccfd8593dd38cb80e74618518ab6e6027d2fb) · [OmniRSI PR #5](https://github.com/SamitHuang/omni_rsi/pull/5)

## 2. 设计，职责与接入点

### 核心架构 · 一个搜索中间件，两条执行路径

**Meta-RSI 为两类 Provider 共享 GEPA 搜索。** JiuwenSwarm 统一受理任务，H3-RSI 和 OmniRSI 分别执行和验证各自的候选。

```mermaid
flowchart TB
    UI["JiuwenSwarm RSI 工作台"]
    G["Meta-RSI · 共享 GEPA middleware<br/>Pareto 候选前沿 · 父代选择 · 搜索状态"]
    V["H3-RSI 视频 Provider"]
    I["OmniRSI 基础设施 Provider"]
    A["成片 · 配对评测 · 视频版本"]
    B["正确性 · 性能证据 · 发布包"]
    UI --> V
    UI --> I
    V <-->|候选与分数 / 父代选择| G
    I <-->|候选与分数 / 父代选择| G
    V --> A
    I --> B
    classDef core fill:#512da8,stroke:#a78bfa,stroke-width:4px,color:#fff
    class G core
```

### Meta-RSI（H3-RSI）接入jiuwen后状态机
首个视频交付是能提交实验、核对 Gate 结果、启用和回滚版本。首个基础设施交付是从同一工作台启动经审批的训练栈优化，查看候选与拒绝原因，并在独立复测通过后取回发布包。两条路径都以**可恢复、可复算、可继续改进**为验收目标。

![H3-RSI 视频 Provider 从接单、搜索和恢复，到独立晋升与启用的流程](docs/assets/h3_rsi_provider_workflow.gif)

### 组件职责

| 层 | 负责 | 接入方式 |
| --- | --- | --- |
| JiuwenSwarm | 身份、项目和任务所有权，输入校验，任务队列，Web 事件、报告与制品交付 | 沿 `RsiEngineAdapter` 接两类 Provider。在创建时冻结能力类型和 Provider 标识，由运行、恢复、报告和下载统一解析。旧任务按其历史场景解析。现有 `ARTIFACT:PROGRAM` 是可参考的制品适配接缝，基础设施任务使用显式登记的 OmniRSI Provider。 [适配器接口](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7bdbc53174cc49128488ff8e2e45bf967db7828f/jiuwenswarm/agents/harness/common/rsi/adapter.py) · [Provider 装配](https://github.com/openJiuwen-ai/jiuwenswarm/blob/7bdbc53174cc49128488ff8e2e45bf967db7828f/jiuwenswarm/agents/harness/common/rsi/provider_factory.py) |
| H3-RSI 视频 Provider | 工作负载解析、候选 codec、预算、服务预检、生产与评分、恢复、Gate 和证据 | 接入 `HarnessProviderContract`，用独立运行进程委托现有 `LoadedRun`、`LongformRSI`、`SharedRunner`、`MiddlewareStore`。先接长程入口，并保留短片回归。服务使用授权的配置与资产引用，部署在 Linux GPU 侧。 [长程控制器](rsi_harness/longform/optimize.py) · [共享运行器](rsi_harness/optimization/middleware_runner.py) |
| OmniRSI 基础设施 Provider（拟接入） | 任务与机器预检、代码和配置候选、隔离执行、可信验证、资源账本与发布包 | 将工作台任务映射到已登记的 OmniRSI task、机器 profile 和基线引用。用该 Provider 固定的 OmniRSI 版本受理、恢复和读取结果。在工作台投影其运行状态、验证判定和制品引用。 [OmniRSI 任务与运行接口](https://github.com/verl-project/verl-rsi/blob/4622aff0282694eabd08be9760717868a47f16e9/docs/quickstart.md) |
| OmniRSI GEPA | `ask/tell`、候选父代、有限数值分数与排序、可验证的状态转换 | 沿用已安装 wheel 的 `Candidate`、`ScoreSchema`、`SearchSession`、`prepare_transition`、`apply_transition`。引擎只接收不透明 artifact ref、分数和身份摘要。候选内容、媒体、Judge、预算与上线由宿主负责。 [共享契约](https://github.com/SamitHuang/omni_rsi/blob/e94cc42044581f19181dd4bc061f36b07f759cfd/docs/SHARED_SEARCH.md) |

当前 H3-RSI shared 路径通过选择父代和受限变异探索前沿，关闭候选合并。后续新增可变组件、变异或合并能力时，由各宿主定义合法操作并通过自己的验证门。 [视频 middleware 合同](docs/PROSE_MIDDLEWARE.md) · [OmniRSI 宿主集成](https://github.com/SamitHuang/omni_rsi/pull/6)

两类 Provider 共用版本化的任务请求、状态事件、证据索引与制品定位。各 Provider 调用自己的控制器，固定已安装的引擎版本与评测身份，独立持久化账本和 checkpoint。真实运行由各自的受控作业服务执行。入站请求只引用服务器已登记的模板、基准、数据与运行配置，未知 Provider 或能力不匹配时明确拒绝。用户文件和媒体引用先校验归属、内容摘要与允许范围。访问凭据留在运行端，日志、事件和导出包只保存脱敏标识。

基础设施首个验收任务使用已验证的 OmniRSI 运行入口。启用共享 GEPA 的宿主版本需通过集成验证和依赖锁定。 [OmniRSI 宿主 PR #6](https://github.com/SamitHuang/omni_rsi/pull/6)
