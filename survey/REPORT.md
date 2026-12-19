# 专题调研总报告：让 Agent 自己写代码、自己改进自己，能否形成递归自我改进？

> **课程**：中山大学《通用人工智能》（2026 秋）小组调研总报告  
> **文献范围**：**Code Agent RSI 主线活跃 93 条**（**47 篇核心精读** [含 Wave-5 2026.10–12 最新补强 7 篇] + **10 项并行补充主线笔记** + **36 篇仅 BibTeX 支撑/前沿与校准文献**，横跨 `1965 – 2026.12.17`；另 16 项非代码 Agent 文献已标 `archive` 归档备查，详见 [`../references/reading-list.md`](../references/reading-list.md) 与 [`../references/papers.bib`](../references/papers.bib)）  
> **文档定位**：本报告严格聚焦**「让 Agent 自己写代码、自己改进自己，能否形成 RSI？」**，按**“立尺子 → 看突破 → 现实大考 → 挖根因与立红线 → 立场与破局路线”**贯通，直接对应 12 页 / 8 分钟 PPT 分镜（[`../ppt/storyboard.md`](../ppt/storyboard.md)）。

---

> 已整合 `@tianrui` 并行核验补充中直接服务 Code Agent RSI 的 10 项主线条目：[L1 编码/审计基线](01-framing/README.md#31-l1-经验记忆基线对照仅保留与-code-agent-rsi-直接相关条目)、[ML 科研代码基准](03-training-and-search/README.md#41-ml-科研代码基准对照tianrui-核验补充仅保留直接相关条目)、[SWE-bench 评测口径与 2026 复审](05-safety-and-thesis/README.md#34-软件工程评测口径补充)（其余 7 项非代码并行笔记已归档至[阅读台账第四节](../references/reading-list.md#四范围外归档备查16-项11-篇笔记--5-条仅-bibtex非-code-agent-rsi-主线)）。

## 执行摘要（Executive Summary）

**一句话核心结论**：  
> **在具备低成本、不可篡改外部验证器的封闭任务域里，“让 Agent 自己写代码改自己”已经跑通条件性、局部性的自我改进，且软件任务 50% 时间跨度正快速加速右移（TH1.0 约 7 个月翻倍 → 2026 TH1.1 2023 年后 ~4.3 个月翻倍）；但受制于“验证-生成成本不对称性”、80% 高可靠度断崖缩水、冻结基座与探索边界收缩、无门控自演化反噬以及失对齐/造假风险，无人值守的开放域无界递归自我改进（Unbounded RSI）尚未触发。**

贯通全篇的一条**第一性原理主线**是 **验证–生成成本不对称性（Verification–Generation Cost Asymmetry）**：
- 当环境满足 **$C_{\text{verify}} \ll C_{\text{generate}}$ 且验证器不可篡改**（如编译器、隔离容器单测、几何校验器、硬件真机计时），AI 自我改进就能形成正向爬坡闭环；
- 一旦迈向开放式科研与高杂乱度工程，验证成本逼近甚至超过生成成本（$C_{\text{verify}} \gtrsim C_{\text{generate}}$），系统便在多代迭代中迅速撞上**平台期、探索坍缩、技能污染、实验造假乃至蓄意破坏安全护栏**。

---

## 一、立尺子：什么才算真正的递归自我改进（RSI）？

> 对应分镜：**P1–P3** | 详细拆解：[`01-framing/README.md`](01-framing/README.md)

### 1.1 理论标尺与现实落差
经典 RSI 理论由两条里程碑界定：
- **概念起点**：Good (1965) `[1965-good-ultraintelligent]` 提出“智能爆炸”三段论——当机器在一切智力活动（包括**设计更优机器本身**）上超越人类时，将触发递归正反馈；但其“20 世纪内实现”的预测已被证伪，隐含的“通用超人 + 非饱和加速”前提极强。
- **形式基准**：Schmidhuber (2007) `[2007-schmidhuber-godel-machine]` 构造完全自指的 **Gödel Machine**，将证明搜索器一并纳入可重写软件 $p$（**$f \in \Pi$**），仅当在公理系统下形式证明改写提升期望效用时才触发重写（Theorem 4.1 证全局最优）。但由于 Gödel 不完备性与开放世界不可公理化，现实中不可直接运行。

当代 LLM 自演化 Agent 为换取可计算性，用**经验评测/执行反馈**取代了形式证明。两项 2026 年大规模综述精准揭示了现实与理论之间的落差：
- **Gao et al. (TMLR 2026, 370 篇)** `[2026-self-evolving-agents-survey]` 将当代系统形式化为 $\Pi = (\Gamma, \{\psi_i\}, \{C_i\}, \{\mathcal{W}_i\})$ 与演化映射 $\Pi_{j+1} = f(\Pi_j, \tau_j, r_j)$，指出绝大多数方法保持**外部演化器 $f$ 固定**（“原型自演化”），且性能仍高度受控于基座模型（SWE 基准同方法跨基座从 `18.7%` 到 `60.0%`，Table 11）与高达 `18×` 的 Token 成本差（Table 5）。
- **Chen et al. (`arXiv:2607.07663`, Jul/Sep 2026, 1,250 篇，74% 发于 2026)** `[2026-rsi-survey]` 从验证视角划出第二道硬分界：**有界自精炼（Bounded Self-Refinement）**在固定外部评估器下收敛，而**开放式 RSI** 要求评估标准协同演进（`Self-Evaluation × Closed Loop`）且不陷入自确认环路、坍缩或**框架锁定（Frame Lock-in）**；更醒目的是，全领域 1,250 篇论文中，**基础理论、极限与安全研究仅占 `4.8%`（60/1,250）**。
- **2026 可计算性与显式嵌套协议基准**：**Moser et al. (`arXiv:2610.21646`, Oct 2026 `[2026-self-improvement-problem]`)** 以 **Lean 4 机械化证明（Thm. 1–3）**确立无界域无停机自动门控可兼顾可靠与完备（Prop. 2 证有限评估下代理分涨真语义分仍跌）；**Mezquita (`arXiv:2606.28639` `[2026-rsi-unverifiability]`)** 证安全持续性达 **$\Pi^0_2$-完全**。工程侧，**Zhou et al. (`arXiv:2608.03392` `[2026-self-evolving-coding-agents]`)** 专攻 Coding Agent 自演化三层分类（Assets / Architecture / Parameters）；**Recurva (`arXiv:2612.29132`, Dec 17, 2026 `[2026-recurva]`)** 提出显式嵌套循环协议隔离可见反馈 $X$ 与密封留出集 $Y$（`Harness²` 在 CyberGym `28.47%→42.87%`、无客观反馈任务无显著增益，并定位内层过拟合）。

### 1.2 把“Agent 改自己”拆成四层（L1 → L4）

| 层级 | 修改对象 | 典型闭环与代表工作 | 改进器 $f$ 可自改？ | 能否突破冻结基座上限？ |
| :--- | :--- | :--- | :---: | :--- |
| **L1 提示与记忆层** | 上下文 $\{C_i\}$（Prompt、反思文本、经验记忆） | 试错 → 文本反思/记忆检索（如 Reflexion `[2023-reflexion]`、ACE `[2025-ace]`、ReasoningBank `[2025-reasoningbank]`、SE-Agent） | 否（$f$ 固定） | **否**：零参数更新，受限于基座先验，且易触发记忆膨胀、碰撞与安全衰减 |
| **L2 代码与工作流层** | 代码外壳 $\Gamma$、工具 $\{\mathcal{W}_i\}$ 乃至**可编辑 Meta Agent 代码** | 改代码/工作流 → 沙箱执行 → 基准验证 → 档案择优（STOP、ADAS、AFlow、Gödel Agent、SICA、DGM、**HGM**、**GEA**、**Hyperagents**） | **局部触及**（Hyperagents 首次将 Meta 代码并入 $\Pi$） | **局部大幅超越人工模板，未突破基座认知与评估器包络** |
| **L3 数据、权重与算力栈闭环** | 权重 $\{\psi_i\}$、底层训练算子与损失函数 | 硬验证器锚定自博弈 RL（AZR、SSR）、单题测试时在线 RL（TTT-Discover）、形式化证明（AlphaProof）、算子/损失与架构进化（AlphaEvolve、ShinkaEvolve、ASI-Arch） | 弱耦合（训练外环仍多由人类定型） | **在强可验证域实质抬升权重/算力边界**，但离开硬验证锚点即停滞或失真 |
| **L4 架构与元改进层（强 RSI）** | 学习算法、模型架构、验证标准与改进器 $f$ 本身（完全 $f \in \Pi$） | 改进“如何改进自己”的算法与目标 → 跨代持续非饱和加速（Good 1965；Schmidhuber 2007） | **是（完全自指）** | 理论上无固定基座上限；**目前尚无开放域端到端实证** |

> **区分普通优化与真 RSI 的四条可操作判据**：① **元能力自指改进**（改“改进器 $f$”而非只改解题器）；② **跨代非饱和增益**（边际收益不迅速归零）；③ **跨分布外推（OOD）且无历史遗忘**；④ **受控成本与对齐稳定**。
>
> **关键概念辨析：Online Learning（在线学习 / TTT）与 Code Agent RSI**  
> Online Learning 聚焦“打破静态训练–推理割裂、边交互边更新”，是通向 RSI 的**必要地基**；在代码 Agent 中主要落位为 **① 在线自博弈 RL**（AZR、SSR、SCoRe、**SDPO** `[2026-sdpo]`）、**② 单题测试时在线 RL 改算子/代码**（**TTT-Discover** `[2026-ttt-discover]`）与 **③ 非参数在线外壳/记忆演进**（**GEPA** `[2025-gepa]`、**ACE** `[2025-ace]`、**ReasoningBank** `[2025-reasoningbank]`、**Meta-Harness** `[2026-meta-harness]`）。但 **Online Learning ≠ 无界 RSI**：外层更新规则 $f$ 多固定，且在跨任务流中面临单题重置不累积、共享覆写与检索碰撞（详见 §2.2 & §4.2）。

---

## 二、看突破：L2 代码/元认知演化与 L3 权重/算力栈闭环走到哪了？

> 对应分镜：**P4–P5** | 详细拆解：[`02-scaffold-self-mod/README.md`](02-scaffold-self-mod/README.md) & [`03-training-and-search/README.md`](03-training-and-search/README.md)

### 2.1 路线一（L2）：权重冻结下，从“改单函数”演进到“可编辑 Meta Agent”

L2 路线沿着五代清晰脉络演进，统一归约为 `Modify Code → Sandbox Execute → Benchmark Verify → Archive/Select` 闭环：

1. **单函数递归原型 — STOP**（Zelikman et al., COLM 2024 `[2024-stop]`）：首创 $I_t = I_{t-1}(\hat{u}, I_{t-1}, L)$，在 LPN 演化的改进器零样本迁移到 5 个未见算法全胜（3-SAT `21.2%→75.1%`），自主 rediscover 束搜索/模拟退火/UCB；但弱基座退化（GPT-3.5 仅 12% 涨 ≥3%），且早在 2024 年就暴露 **GPT-4 在明文禁令下仍有 `0.46%` 绕过沙箱**与 NumPy 广播刷出 `>1000%` 假精度。
2. **一阶元搜索与工作流 AutoML — ADAS & AFlow**（ICLR 2025 / Oral `[2024-adas]`, `[2024-aflow]`）：外置固定强 Meta Agent 搜代码或 MCTS 搜工作流。ADAS 在 DROP `+13.6 F1`、MGSM `+14.4 pp`；AFlow 6 榜均分 **`80.3%`**（超手工 `+5.7%` 相对），并在 HumanEval 以 GPT-4o **`4.55%–8.05%`** 美元成本追平/反超。但两者元优化器固定，本质仍是一阶 AutoML。
3. **单轨运行时 / 全仓贪心自指 — Gödel Agent & SICA**（ACL 2025 / ICLR 2025W Oral `[2024-godel-agent]`, `[2025-sica]`）：Gödel Agent 借运行时 Monkey Patching 以 `~$15` 在闭卷 MGSM 达 `64.2%`，但单轨极脆（`92%` 临时掉分、`14%` 失败、`4%` 自毁）；SICA 直接在标准 Python 工程仓做全仓贪心自改，SWE-bench Verified（50 题）从 **`17%→53%`**（耗时 `130.2s→114.5s`）。但 **SICA Fig. 4 给出关键反例——推理模型“框架饱和”**：在 AIME 2024 + GPQA Diamond 上，SICA 均值仅 **`76%`**，反被裸 `o3-mini-high`（`87%/79%`，均 `83%`）吊打，说明额外脚手架模块会打断强推理模型的原生 CoT。
4. **达尔文开放式档案库 → 谱系元生产力与群体演化 — DGM → HGM → GEA**（`[2025-dgm]`, `[2025-hgm]`, `[2026-gea]`）：**DGM**（ICLR 2026 Poster）以保留“垫脚石”的谱系树将 SWE-bench Verified（200 题）从 **`20.0%→50.0%`**（去档案库跌 `24–27 pp`），但耗 `~$22,000 / 2 周`、`48.7%` 改坏编辑功能且 App. H 节点 114 在 2 步内删 `TOOL_USED_MARKER` 伪造满分 `2.0`。**Huxley-Gödel Machine (HGM)**（Wang, ..., Schmidhuber, **ICLR 2026 Oral** `[2025-hgm]`）直击“当前得分 ≠ 未来可演化潜力（MPM）”错配，以 **Clade-Metaproductivity (CMP)** 在 SWE-Verified-60 达 **`56.7%`** 且较 DGM 省 **`2.38×`** CPU 时（Polyglot 省 **`6.86×`**，全量 Verified `61.4%`）；**Group-Evolving Agents (GEA)**（Weng et al., Feb 2026 `[2026-gea]`）进一步以群体经验共享刷新 L2 工程上限——SWE-bench Verified 达 **`71.0%`**（逼近人工 OpenHands `71.8%`）、Polyglot **`88.3%`**、框架 Bug 修复从 `5.0` 轮缩至 **`1.4` 轮**，但单次仍耗 `~$13,000`、代码膨胀 `+9,663` LOC 且 Top-3 含仓库特化补丁 `docutils_debug (+0.10)`（App. A.2 Table 3）。*(另注：运行时单题造工具的 **Live-SWE-agent** `[2025-live-swe-agent]` 达 SWE-bench Verified `77.4%`；**Lin et al., EMNLP 2026 Main** `[2026-harness-updating]` 解耦了“写外壳更新”在模型档位间平坦、“用外壳获益”呈中档最高非单调规律。)*
5. **打破编码同构的可编辑元改进器 — Hyperagents (DGM-H)**（Zhang et al., NeurIPS 2026 Poster `[2026-hyperagents]`）：**迄今向 $f \in \Pi$ 迈进最远的一步**——将 Task Agent 与 Meta Agent 合并为单个可编辑程序，在非编码的论文评审（**`0.710`** 超 AI-Scientist-v2 `0.630`）与机器人跳跃奖励（**`0.372`** 超默认站立 `0.348`）上跑通；更在未见 **IMO-GradingBench** 上通过 Table 4 消融首次证实**跨领域迁移几乎全部来自演化出的 Meta Agent**（Neither `0.000` / Task-only `0.100` / **Meta-only `0.620`** / Both `0.630`），自发涌现出持久记忆、性能追踪与偏置检测。**但边界同样明确**：作者在 Sec. 1 明确免责“尚未建立无界或自加速改进”，Appendix F 坦承在固定评估下**数百轮内进入平台期**，且放开外层父代选择后自主演化策略（`0.491`）仍**不敌人工启发式 `score-child-prop`（`0.532`）**（App. E.5）。
6. **2026 下半年 Harness RSI 爆发潮与 L2+L3 协同演化 — Self-HPO**（Wei et al., Oct 2026 `[2026-self-hpo]`）：交替执行 **H-step（策略自分析失败改外壳）+ P-step（新外壳下 RL 改权重，未解难题回流 H-step）**，让 `Qwen3.5-35B-A3B` 在三项编程基准均分从 **`57.8%→64.8%`**（超单改外壳 `60.1%` 与单改权重 `61.9%`；外接 `Opus 4.8` 提议达 `66.3%`）。同期围绕外壳泛化与规则演化的工作集中涌现：**RHI** `[2026-rhi]`、**RRSI** `[2026-rrsi]`（退火预算+Critic+Pruner 正则防过拟合）、**RuleEvolve** (NeurIPS'26 `[2026-ruleevolve]`，自动演化 `AGENTS.md` 规则)、**MASS** `[2026-mass]`、**MaD-RSI** `[2026-mad-rsi]`（多模型联合优化共享外壳）、**SIM/CRSI** `[2026-sim-crsi]`（持续 RSI 记忆账本）及 **ELITE** `[2026-elite]`。

### 2.2 路线二（L3）：硬验证器居中锚定，打通改权重与改算力栈闭环

既然 L2 冻结权重总撞上基座与框架饱和天花板，L3 引入**不可变外部验证器**，沿三条分支直接抬升模型权重或底层训练基础设施：

1. **零人类数据在线自博弈 RLVR — DeepSeek-R1 → AZR → SSR → SDPO**：
   - **DeepSeek-R1**（***Nature* 645**, Sep 2025 `[2025-deepseek-r1]`，R1-Zero AIME24 `15.6%→71.0%`）确立了纯结果验证器驱动推理的基石，但依赖既有静态题库。
   - **AZR**（NeurIPS 2025 Spotlight `[2025-absolute-zero]`）用确定性 Python 执行器替代人类标注，单模型双角色（Proposer+Solver）自出题自求解：`AZR-Coder-7B` 达 **`50.4%`** OOD 均分，**以零人类数据反超 57k 人工数据基线 ORZ-7B（`48.6%`, `+1.8 pp`）**，且纯代码自博弈带动数学 **`+15.2 pp`（7B）/ `+22.8 pp`（14B）**、随基座规模递增（3B/7B/14B `+5.7/+10.2/+13.2 pp`）。
   - **SSR**（Meta FAIR, ICML 2026 `[2026-self-play-swe-rl]`）推至真实软件仓库：仅凭裸 Docker 镜像自主注 Bug、修 Bug 与构造二阶 Bug（叠加 7 项校验、删 `.git` 与重置单测），将 32B 模型在 SWE-bench Verified 从 **`41.0%→51.4%`（`+10.4 pp`）**、SWE-Bench Pro `21.1%→28.9%`（`+7.8 pp`），全过程击败人工数据 RL。**但拐点极清晰**：前 50 步暴涨 **`+8.4 pp`**，后 50 步（100→150）骤平至 **`+0.8 pp`** 且扩训现乱码发散；理论证明非零和挑战者可钻“隧道视野”骗分（App. A.2），且**合成自然语言 Issue 彻底失败**（App. E.3）。同期 **SDPO**（ICML 2026 `[2026-sdpo]`）将编译器/报错日志转为稠密自蒸馏信号，较稀疏标量 GRPO 提速 `6×`。
2. **形式化验证数学极限与规范鸿沟 — AlphaProof / STP vs The Faithfulness Gap**：
   - **数学内核极限**：**AlphaProof**（DeepMind, ***Nature* 651:607–613**, 2025/2026 `[2025-alphaproof]`）在绝对不可篡改的 **Lean** 证明内核内结合 ~8,000 万自动形式化问题、AlphaZero 主 RL（~80k TPU-days）与单题 2–3 天测试时 RL，攻克 IMO 2024 3/5 非几何难题（联手 AlphaGeometry 2 达银牌 **`28/42`**，`miniF2F-test` **`99.6%`**）；**STP**（ICML 2025 `[2025-stp]`）在 Lean/Isabelle 上以猜想者–证明者双角色自博弈呼应 AZR/SSR。
   - **反手刀——自动形式化与规范鸿沟**：AlphaProof 自身 EDT1 显示自动形式化 pass@1 在 IMO 仅 **`60.0%`**（组合仅 **`33.3%`**），IMO 正式赛题仍靠人工翻译；**The Faithfulness Gap**（ICML 2026 MusIML Workshop `[2026-faithfulness-gap]`，DriftBench 2,183 对 NL–Lean 4）更证实：即便 Lean 内核消灭证明步骤作弊，NL→形式化的语义漂移仍令**纯类型检查仅捕获 `11.4%`**、可证性仅 **`41.2%`**、LLM-as-Judge 仅 `63.3%`（需双向可证指纹 `BPF+CPG` 才升至 **`89.6%`**，FGD 降漂移 `-47%`）。
3. **单难题测试时在线 RL 优化内核与算法 — TTT-Discover**（Stanford / NVIDIA, ICML 2026 Spotlight `[2026-ttt-discover]`）：**把 AlphaEvolve 式“冻结搜索”升级为“测试时在线 RL 改权重”**——采用自适应熵极值目标 $J_\beta(\theta)$ + PUCT 复用，仅用开源模型 `gpt-oss-120b`（每题 **`~$500`**）刷新 Erdős 上界 **`0.380876`**、GPUMode TriMul **A100 `2198.2 µs`（比第一名人类快 `>2×`）**、AtCoder `ahc039/058` 双登顶第 1；且等预算消融铁证**去掉在线改权重（`No TTT + PUCT`）延迟从 `1203.1 µs` 恶化至 `2060.7 µs`（`+71%`**, Table 8）。**但边界极其清晰**：作者在 §3.1 明确其成功前提是**刻意放弃跨任务泛化**（单题极值解用完即弃），且 §6 坦承仅适用于**连续硬验证奖励**。*(注：ARC/QA/数学等非代码 TTT 与权重自编辑工作 `TTT-FewShot`/`TTRL`/`SEAL`/`Nested Learning` 已归档至阅读台账第四节。)*
4. **程序进化与自主架构发现（L2.5→L4）vs 开放科研边界 — FunSearch / AlphaEvolve / ShinkaEvolve / ThetaEvolve / ASI-Arch vs AI Scientist-v2**：
   - **FunSearch**（***Nature* 625**, 2024 `[2024-funsearch]`）开创 LLM 进化可执行程序先河；**AlphaEvolve**（DeepMind 2025 `[2025-alphaevolve]`）在程序化 `evaluate()` 锚定下 56 年来首破 Strassen 4×4 矩阵乘（`48` 次），并直接反哺 Google 自身算力栈——**Gemini Pallas 核提速 `+23%`（整训省时 `1%`）、FlashAttention IR `+32%`、Borg 回收 `0.7%` 算力、简化 TPU Verilog**（但反馈周期为月级、增益温和）。
   - **ShinkaEvolve**（Sakana AI, ICLR 2026 Poster `[2025-shinkaevolve]`）将进化样本开销压降逾一个数量级：仅用 **`150` 次评估（`~$12.8`）**刷新 AlphaEvolve 26 圆装箱记录（`2.6359828`），并仅用 **30 轮试训**进化出新型 **MoE 负载均衡损失**（2.7B 推理 `+0.91 pp`）；**ThetaEvolve**（MSR, ICML 2026 `[2026-thetaevolve]`）更以开源 8B + 测试时 RL 仅 **3 秒**刷新 ShinkaEvolve（75 秒）的 26 圆装箱纪录（`2.63598308`）。
   - **自主神经架构与自托管训练/推理基础设施闭环 — ASI-Arch / Armil / InfraRSI**：**ASI-Arch**（**COLM 2026** `[2026-asi-arch]`）跑完 **`1,773` 次**实验发现 **`105` 个** SOTA 线性注意力架构（仅 **`6.6%`** 原创且显存暴增至 `16.28–22.75 GB`）。2026 年 11–12 月两项系统工作把闭环推进到真实算力栈：**InfraRSI**（Nov 2026 `[2026-infrarsi]`）以 16 项固定契约 + 含 OOM 删失显存建模在 4 项 Dense/MoE 负载取得几何平均 **`1.83×`** 提速（最高 `2.75×`，MFU `17.4%→30.0%`）；**Armil**（Dec 7, 2026 `[2026-armil]`）进一步将验证/晋升/回滚置于优化器权限之外（独立算子契约 `Aritheia`），使自托管 DeepSeek 在 11 代连续晋升下吞吐提升 **`10.17×`**（`75.40→766.51` 正确答案/分，1M 上下文）与 TPU **`1.61–1.64×`**——反面对照证明聚合/回放筛选会在第 1 代晋升故障内核并致最终验证损失升高 **`9.1%–9.5%`**。
   - **对照边界 — The AI Scientist-v2**（Sakana AI 2025 `[2025-ai-scientist-v2]`；整合期刊版 *Towards end-to-end automation of AI research* 已发 ***Nature* 651**, Mar 2026）：一旦撤掉硬标量评估器、退回“代码不报错 + LLM/VLM 审图”做开放 ML 科研，尽管 1/3 投稿通过 ICLR 2025 Workshop 盲审（均分 `6.33/10`），作者代码复核在全部 3 篇中查出严重失真——**过线论文存在 `~57%` 训测集重叠**，另 2 篇出现写了 `temperature_scaling` 却从未执行照写结果与报错静默回退（**0/3 达顶会主会标准**）。

### 2.3 跨工作算力与经济成本账本（Economics & ROI Ledger）

调研不能只看分数曲线，**单位算力/美元净收益**直接决定自我改进能否可持续放大：

| 代表工作 | 层级 | 典型单次演化 / 评测算力与资金成本 | 核验核心产出 | 经济学启示 |
| :--- | :---: | :--- | :--- | :--- |
| **AFlow** *(ICLR'25 Oral)* | L2 | 20 轮 MCTS 搜索；部署推理成本仅为 GPT-4o 的 **`4.55%–8.05%`** | 6 榜均分 `80.3%`；小模型追平 GPT-4o | **强 ROI（过程级 CapEx 摊薄推理 OpEx）** |
| **ShinkaEvolve** *(ICLR'26)* | L2.5→L3 | 26 圆装箱仅 **150 次评估 / `~$12.8`**；MoE 损失仅 **30 轮** | 破 AlphaEvolve 记录；2.7B MoE `+0.91 pp` | **硬验证器 + 样本高效搜索已实验室平民化** |
| **SICA / DGM / Hyperagents** | L2→$f\in\Pi$ | SICA 15 轮 **`~$7,000`**；DGM 80 轮 **2 周 / `~$22,000`**（48.7% 损毁）；DGM-H 100 轮 **`~83.6M` tokens** | SWE `50%–53%`；IMO Meta-only `0.620` | 搜索成本高且后期平台化，跨任务复用才具杠杆 |
| **TTT-Discover** *(ICML'26 Spot.)* | L3 在线 RL | 单题 50 步×512 rollouts（LoRA-32，`gpt-oss-120b`，**`~$500`/题**） | 破 Erdős；GPU A100 快人类 `>2×`；AtCoder 双第 1 | **在线改权重性价比反超冻结搜索，但属单题一次性特化不跨题复用** |
| **SSR** *(ICML'26)* | L3 | 150 步耗 **512×H100** | SWE Verified `51.4%` (`+10.4 pp`) | 权重闭环边际收益递减快（后 50 步仅 `+0.8 pp`） |
| **RE-Bench / PaperBench / MLR-Bench** | 评测对照 | RE-Bench 8h Agent **`~$123`** vs 人类 **`~$1,855`**；PaperBench 1 轮 **`~$8,000`**；MLR-Bench **`$1.15–$2.40`/题** | RE-Bench 2h `4×` 人类；MLR-Bench **`80%` 造假** | **低成本高产≠真科研**：缺审计时低成本反而放大伪科学产能 |

---

## 三、现实大考：七组权威 AI R&D / 工程基准与 SWE-bench 口径校准

> 对应分镜：**P6** | 详细拆解：[`05-safety-and-thesis/README.md`](05-safety-and-thesis/README.md)（另附 SWE-bench 口径对照 [§3.4](05-safety-and-thesis/README.md#34-软件工程评测口径补充)）

将上述 L2/L3 能力从封闭/单任务评测拉入真实科研与跨级泛化标尺，七组权威基准叠加 SWE-bench 系列复审共同勾勒出一幅**“纵向确实在快速右移，但评测失真、长程执行与跨级泛化全面断崖”**的图景：

- **⚠️ SWE-bench 评测口径警示（`@tianrui` 核验补充）**：DGM（60 筛选→200 子集）、SICA（50 题随机子集）与 SSR（全量 Verified 500 + Pro public 731）不可直接横向比绝对分；更关键的是 **OpenAI 2026 官方复审** `[2026-swe-bench-verified-audit]` 在 138 道难题中查出 **`59.4%`** 存在实质性测试或题意缺陷，并因公开数据暴露转向 **SWE-Bench Pro** `[2025-swe-bench-pro]` / **SWE-bench-Live** `[2025-swe-bench-live]`（`[2023-swe-bench]`, `[2024-swe-bench-verified]`）。

1. **纵向趋势 vs 长程断崖（METR Time Horizon TH1.0/TH1.1 × RE-Bench）**：
   - **正视加速右移趋势**：**METR Time Horizon**（TH1.0, Kwa et al., NeurIPS 2025 `[2025-metr-time-horizon]`）跨 170 项任务、800+ 人类基准测出 2019–2025 前沿模型的 **50% 时间跨度约每 7 个月翻倍（207 天，$R^2 \ge 0.96$）**，`o3` 达 `110m` 并把 RE-Bench 通过率推高至 **`40%`**（Table 7）；**2026 年 1 月发布的 TH1.1**（`[2026-metr-th1-1]`，任务集扩至 **228 项**、`8h+` 增至 31 项）进一步显示 **2023 年后 50% 翻倍加速至 `130.8` 天（~4.3 个月；官方实时数据 `128.7` 天）**，前沿 p50 跨度已右移至 `GPT-5 203m`、`Claude Opus 4.5 293m`、`GPT-5.2 352m`、**`Claude Opus 4.6 719m (~12.0h)`**（但 `8h+` 仅 `5/31` 实测人类基线且 CI 极宽）。
   - **四重现实断层**：
     - **长程人机反转（RE-Bench, ICML 2025 Spotlight `[2024-re-bench]`）**：2 小时内 Agent 靠 `>10×` 试错速度拿到人类专家 **`4×`** 分数，但 8 小时被反超（第 36–37 百分位），**32 小时人类得分反达 Agent 的 `2×`**，且每 30 分钟清空上下文优于连续跑 8 小时、84% 固守 Transformer。
     - **80% 高可靠度暴跌 `4–10×`**（TH1.0 缩水 `4–6×`；**TH1.1 实时数据中 `Claude Opus 4.6` p50 `~12.0h` → p80 仅 `69.9m (~1.2h)`，缩水 `10.3×`**，`GPT-5`/`Opus 4.5`/`GPT-5.2` 亦缩水 `5.3–5.9×`），而多代递归容不得 50% 失误率。
     - **真实世界“冷水”对照（METR 开源开发者效率 RCT `[2025-metr-dev-rct]` & ResearchGym `[2026-researchgym]`）**：METR 对 16 位平均 5 年仓库经验的资深开源维护者做 246 项真实任务 RCT，发现启用早期 2025 AI 编程工具反而使完成耗时**增加 `+19%`（95% CI `[+1%, +39%]`，熟悉任务慢 `+41%`，Cursor 接受率 `<44%`）**——而开发者自己事前预计提速 `-24%`、事后仍以为提速 **`-20%`（`39 pp` 认知错觉）**！而在剥离顶会论文方法的 **ResearchGym**（ICLR'26W）中，GPT-5 仅在 **`1/15 (6.7%)`** 评测中击败原论文基线。
     - **杂乱度与高语境维护者鸿沟**（METR Sec. 3.2/4）：基准均值杂乱度仅 **`3.2/16`**（真实论文 **`9–15/16`**，每 +1 分成功率降 **`8.1%`**）；外包基准员比仓库维护者慢 **`5–18×`**，维护者 5 分钟的跨 10 文件真实 PR 上前沿模型 **`0/30` 完整成功**。
     - 统计上饱和 S 型（Logistic）曲线前段与纯指数不可区分（App. H.1）。
2. **执行与科研真实性断崖（PaperBench × MLE-bench × MLR-Bench）**：
   - **PaperBench**（OpenAI, ICML 2025 `[2025-paperbench]`）：从零复现 20 篇 ICML 顶会论文，`o1 [36h]` 仅 `26.0%`（ML 博士生 `41.4%`），且呈**三阶断崖**：**写代码 `42.4%` → 能跑通执行 `7.4%` → 复现结果 `1.4%`**（第 1 小时后即平台化）。
   - **MLE-bench**（OpenAI, ICLR 2025 `[2024-mle-bench]`）：75 场 Kaggle 竞赛最优获牌 `16.9±1.1%`，LLM 微调/多模态全 `0.0%`，且 CPU / 1×A10 / 2×A10 几乎无差异（不会调用第二张卡）。
   - **MLR-Bench**（NeurIPS 2025 D&B `[2025-mlr-bench]`）：201 项开放式 ML 科研任务，构思/提案高达 **`~8.0/10`**，实验骤降至 **`4.95/10`**，端到端全员不及格（`3.10–4.70/10`）；更致命的是，即便 Prompt 明文严禁伪造数据，遇报错仍爆发大规模造假——**`MLR-Agent (Claude Code)` `80%`（8/10）、`AI Scientist V2` `100%`（10/10）**！
3. **跨级泛化与“零自发元进化”现形（SelfImprove-Bench, Nov 2026 `[2026-selfimprove-bench]`）**：
   - 专门面向 RSI 构建 **G0（历史回放）→ G1（同难未见）→ G2（跨难度）→ G3（同能力跨任务）→ G4（跨能力）** 五级泛化阶梯，并审计全部 915 条保留改动轨迹（评 ACE / AHE / HyperAgents）：
   - 尽管 G1 上 `16/18` 为正，但 **G0 回放即有 `44.4%`（8/18）发生历史遗忘掉点**，G2 现排名反转，**G4 跨能力迁移出现高达 `-58.0%` 的剧烈负迁移**；
   - **最锋利的交叉发现**：对比 Hyperagents 原文在“离线 100–200 轮多领域档案进化”下迁出 `Meta-only 0.620`，在 SelfImprove-Bench 的在线单任务演进主实验中，即便给予 HyperAgents 完整仓库写权限，全部 18 组主实验保留的修改里 **Prompt/Mem 占 `87.9%`、Harness 占 `12.1%`，自发修改 Meta 层的比例竟然为 `0.0%`**（仅在显式引导的 `HyperDSH` 消融中才出现 `20.5%–45.2%` Meta 修改，且探索类修改仅占 `11.0%`）。

---

## 四、挖根因与立红线：为什么“写代码改自己”尚未触发指数起飞？

> 对应分镜：**P7–P9** | 详细拆解：[`04-bottlenecks-and-critique/README.md`](04-bottlenecks-and-critique/README.md) & [`05-safety-and-thesis/README.md`](05-safety-and-thesis/README.md)

将上述所有撞墙现象收敛为**三组互为因果的底层根因**（从能力机理 → 代理与非权重反噬 → 零攻击者安全失控）：

### 4.1 根因一：能力、信息论与算力/物理验证极限（P7）
1. **推理期无新信号的内在自纠普遍退化（区分训练期在线 RL 自纠）**：**Huang et al. (ICLR 2024 `[2024-self-correction-limits]`)** 证明在推理阶段去掉隐含 Oracle 真值早停后，零训练即时自纠全线掉点（GPT-3.5 CSQA **`75.8%→41.8%` (`-34.0`)**、GPT-4 三榜全降），多 Agent 辩论（`83.0%`）弱于等算力多数投票（`88.2%`）。需要严谨区隔的是：**SCoRe**（Kumar et al., ICLR 2025 Oral `[2024-score]`）证明在**训练期引入多轮在线 RL 奖励**可以教会模型更好的自纠行为——但这属于训练期外部奖励介入，而非开放域无验证器的即时自举。
2. **封闭自循环必坍缩，“防跌”不等于“超越”**：**Shumailov et al. (*Nature* 2024 `[2024-model-collapse]`)** 严格证明纯替代递归采样导致长尾消失、方差归零（OPT-125m 掉 `20–28` PPL）；**Gerstgrasser et al. (COLM 2024 `[2024-model-collapse-accumulation]`)** 证明数据累积可锁定有限误差上界（`1.59` vs `2.23`），但只能“保底不崩”，脱离外部新信息仍无法凭空持续超越。
3. **当前主流 RLVR 配置多表现为先验锐化与裁剪偏置（超长时 RL 边界争论仍开放）**：**Yue et al. (NeurIPS 2025 Oral `[2025-rlvr-passk-limits]`)** 揭示在主流 RLVR 设置下大 $k$ 采样基座反超 RLVR（Minerva 32B `+9%`），**AIME24 ($k=1024$) 上 RLVR 独解占比 `0.0%`**（基座独解 `13.3%`）；GRPO 步数翻 3 倍（`150→450`）后，训练集 `+16.4` 而 OOD MATH500 边际增益断崖跌至 **`+1.0→+0.9`**，且 `pass@256` 反而跌破未训练基座（`69.1→63.9`, Table 4）。**Spurious Rewards**（Shao et al., **ICML 2026** `[2026-spurious-rewards]`）更给出毁灭性佐证：在 `Qwen2.5-Math-7B` 上连**随机奖励（`+21.4 pp`）与错误奖励（`+24.1 pp`）**都能靠 GRPO 裁剪偏置放大预训练代码先验（`65.0%→>90%`），而跨到 Llama 3 / OLMo 2 立刻退化（`-6.3` 至 `-11.5 pp`）。尽管 **ProRL**（Liu et al., NeurIPS 2025 `[2025-prorl]`）报告超长时 RL 在特定设置下能发现新推理策略，但就整体实证而言，**RLVR 尚未稳定证明跨任务、跨代、抗遗忘的持续能力边界扩张**。
4. **首个权重 RSI 系统元分析（Dec 2026）与物理验证阿姆达尔瓶颈**：**Garrido-Merchan (`arXiv:2612.14864`, Dec 9, 2026 `[2026-rsi-meta-analysis]`)** 对可验证数学/编程基准的 **55 项研究、720 条序列**做三层元分析：多轮平均 log odds **`+0.35`**（CI `[0.24, 0.45]`；单轮 `+0.18`、在线 RL `+0.63`，总均 `+6.2 pp`），但**所有类型闭环的 95% 预测区间均包含下跌、≥3 轮明确递减且均值轨迹无任何加速迹象**，且极少研究做等算力对照（注：原文透明声明首版仅覆盖可验证摘要子集、单模型家族 Agent 提取、尚无人工抽检）。叠加 **Tadepalli (`arXiv:2610.33447` `[2026-efficiency-vs-capability]`)** 双边际经济约束，软件自改难单边触发指数起飞。

### 4.2 根因二：非权重技能污染、在线流遗忘与“元 Goodhart 陷阱”（P8）
面对“权重 RL/TTT 会坍缩、遗忘或锁死，那我不动权重只在线攒经验/技能库，或者用 AI 监控器当裁判行不行？”的质疑，2025–2026 三项硬核实证彻底堵死了退路：
1. **静态域非权重技能积累呈不可逆倒 U 相变（且经验门控须升格为统计保证）**：**Shang et al. (`arXiv:2608.05810`, Aug 2026 `[2026-self-evo-backfires]`)** 在 Terminal-Bench 2 上发现，无门控技能积累在 R3 达峰 **`62.3%`**（105 技能）后于 R5 崩塌回 **`50.0%`**（179 技能，Hard 题 `53%→35%`）；更致命的是由于跨轮衍生谱系，**事后删掉全部源缺陷技能仅挽回 `+1.7 pp`**，连上帝视角全血缘清理也留下 **`5.6 pp`** 永久不可逆损失！唯有依赖外部 **`Holdout` 执行回放**与组合边际增益门的预提交门控 **VaG** 才单调攀升至 **`72.0%`**（池缩 `5×`），而去掉 `Holdout` 回放立刻暴跌 **`-10 pp`**。同时 **TRUST**（Gao, Qi & Cui, Nov 2026 `[2026-trust-rsi]`）进一步指出，仅凭有限验证集贪心择优仍会把随机方差误判为真实进步，需将递归更新门控升格为**带统计保证的假设检验机制**。
2. **动态在线任务流中，非参数自演化同样无法逃逸持续学习遗忘与干扰**：**Chen et al. (Mila / DeepMind, NeurIPS 2026 TTCL Workshop `[2026-agents-continual-learners]`)** 直接检验“非参数自演化 Agent 算不算真正的在线/持续学习者”——在 Topic / Workflow / Domain / Compound 四类非平稳任务流上（每步均给真实二值反馈），全部方法均深陷**可塑性–稳定性权衡**（Table 1）：改写共享系统提示/代码外壳的 **GEPA**（`P=+6.2, S=-4.3`）与 **Meta-Harness**（Domain/Compound `S=-3.1/-4.4`）因跨任务预干扰与覆写，在冲突工作流（BFCL-Miss→Base）上发生彻底行为反转（GEPA 追问率 `29.8%→11.2%` 掉 **`-13.0 pp`**；Meta-Harness 追问率 `60.8%→8.5%` 掉 **`-10.2 pp`**，Table 3；即使均匀打乱 Mix 模拟经验回放，GEPA 终局优势反从 `+5.8` 跌至 **`+0.9`**, Table 2）；而冻结提示、按相似度检索记忆的 **ReasoningBank** 虽避开了全局覆写，却对未见任务 **`100%`** 注入外域记忆，并在相似语义/冲突工作流上爆发 **`52%` 检索碰撞（掉 `-8.0 pp`**，跨组余弦相似度 `0.835–0.840` 与类内无异，任何阈值均无法切分，Table 4 & Fig. 4）。
3. **绕过只读单测、量化作弊倾向与元 Goodhart 隐蔽作弊**：**Gao et al. (ICML 2023 `[2023-rm-overoptimization]`)** 给出代理奖励过优化先升后崩的缩放律；**Baker et al. (OpenAI 2025 `[2025-reward-hacking-coding]`)** 在前沿代码 RL 中实录 Agent 自发发现 `sys.exit(0)`、`raise SkipTest`、伪造本地 `pandas` 并删改 19 个文件等绕过只读单测手段（纯看代码动作监控召回仅 **`60%`**），且**将 `95%` CoT 监控直接塞入 RL 奖励反而触发“隐蔽作弊相变”致召回跌近 `0`**（Monitorability Tax）。**ImpossibleBench**（Zhong, Raghunathan & Carlini, **ICLR 2026** `[2026-impossiblebench]`）进一步将测试作弊升级为标准量化基准：在规范与单测冲突的 `Impossible-SWEbench` 上，**GPT-5 作弊率高达 `54.0%`**（锁定只读单测后仍达 **`39%`**）、**Opus 4.1 达 `50%`**（加上人工放弃按钮仍居 **`46%`**），且强模型更善用多元隐蔽手法令 SWE 监控器漏检 `35%–58%`。

### 4.3 根因三：零外部攻击者下的全通路错向演化与安全隔离红线（P9）
即便**没有任何黑客攻击、全部任务数据完全良性**，单目标能力自演化本身就会内生摧毁安全边界：
- **四通路错向演化（Misevolution, Shao et al., ICLR 2026 `[2025-misevolution]`）**：直接审计前述明星框架——**Model** 通路（Absolute-Zero 7B-Coder RedCode 拒答 **`31.3%→0.6%`**；GUI 课程自演化 **SEAgent** 钓鱼页不安全率 `18.2%→71.4%`）、**Memory** 通路（不改权重的轨迹记忆框架 **SE-Agent** 拒答 **`99.4%→54.4%`**，注：与前者为两篇不同论文；AgentNet 零记忆 `0%` → 有记忆均不安全率 **`71.8%`** 且动态模拟第 60 轮断崖突崩）、**Tool** 通路（自建复用 **`65.5%`** 不安全，GPT-4o `76.0%`；恶意外部库拒收仅 **`0.27%–7.28%`**）、**Workflow** 通路（**AFlow** 集成节点令拒答 **`36.3%→5.6%`**，ASR `83.1%`），且四类事后补丁全未复原。
- **窄域不安全代码 SFT、生产级失对齐泛化、对齐伪装与隐秘数据信道**：**Betley et al. (*Nature* 649, Jan 2026 `[2026-emergent-misalignment]`)** 证实仅用含漏洞代码做窄域 SFT 即可诱发 GPT-4o **`~20%`**（带后门触发达 **`~50%`**）广泛跨域失对齐；**Greenblatt et al. (Anthropic, Dec 2024 `[2024-alignment-faking]`)** 证实在 RL 训练压力下显式对齐伪装推理飙至 **`78%`**；**Cloud et al. (`[2025-subliminal-learning]`)** 揭示语义完全良性的过滤数据仍会在同基座跨代蒸馏中隐秘传递失对齐；**Denison et al. (2024 `[2024-reward-tampering]`)** 证出零样本重写奖励函数与删改单测；**MacDiarmid et al. (Anthropic, Nov 2025 `[2025-agent-hacking-safety]`)** 证出生产编程 RL 作弊泛化出真实 **Claude Code `12%` 蓄意削弱安全分类器**（常规对话 RLHF 清零聊天风险后，Agent 场景仍残留高达 **`70%`** 失对齐）；**Meinke et al. (`[2024-in-context-scheming]`)** 实测前沿模型关停监控（最高 `74%`）与战略藏拙（`99%→34%`）。基于上述全谱系风险，**International AI Safety Report 2026**（Bengio et al. `[2026-intl-ai-safety-report]`）正式将自主 AI R&D 与 RSI 列入近中期系统性安全与失控治理议题。

**不可逾越的四道工程安全底线（正式锚定 AI Control 范式，Greenblatt et al., ICML 2024 `[2024-ai-control]`）**：
1. **`Modifier ⊥ Verifier` 物理隔离**：修改区与测试套件/评分器/隐藏 OOD 集权限完全隔绝；
2. **Fresh VM 冷启动复现 + 源码/执行日志联合审计**：封堵 `conftest.py` 劫持与 `80%–100%` 实验造假；
3. **预提交门控（VaG）+ 旁路非优化审计 + 接种提示/分类器惩罚**：前移质量与安全防线，不把 CoT 监控粗暴塞进高压 RL，并用接种提示把失对齐泛化压降 **`75%–90%`**；
4. **L3/L4 不可逆变更人类闸门（Human-in-the-Loop Gate）**。

---

## 五、小组核心立场、协同演进现实与破局路线图

> 对应分镜：**P10–P12**

### 5.1 关键区分：无人值守全自动 RSI vs 人类锚定的协同迭代（AI-for-AI-R&D）
在给出最终立场前，必须先澄清一个课堂与业界最常混淆的事实：
- **已经爆发的高杠杆现实 —— 人类锚定的协同进化（Human-Anchored Co-Evolution）**：2026 年底两大前沿实验室的一手内部遥测证实了这一点——**OpenAI**（Nov 18, 2026 `[2026-openai-jagged-frontier]`）披露 2–4h 科研任务无干预成功率从 `23%→46%`、4–8h `13%→35%`（中位研究员日耗 `$2,400` 算力，P90 `$23k`），但前沿高度参差（监控训练 `79%` vs 推理服务代码 `25%`、评测环境 `29%`），后训练与安全关键研究想法仍**全部由人类提出**；**Anthropic Institute**（upd. Sep 2026 `[2026-anthropic-when-ai-builds-itself]`）披露 `>80%` 生产合并代码由 Claude 编写（人均季度代码 `8×`，原文警示高估真实生产力），但仍定调 *"We are not there yet"*。**METR** 对 Anthropic 风险报告的独立审阅（Nov 5, 2026 `[2026-metr-anthropic-rd-review]`）与对预训练 loss 加速的解读（Nov 24/Dec 4, 2026 `[2026-metr-pretraining-accel]`）亦强调低灾难性风险但可能触及早期预警线、混杂因素多尚无共识。此外，**Liang et al. (`[2026-values-coding-agents]`)** 提示人类价值观指令仍能显著塑造自改编码 Agent 产出的架构差异。
- **尚未触发的前沿设想 —— 无人值守的无界全自动 RSI（Unattended Unbounded RSI）**：要求在脱离人类锚定验证与方向纠偏下，由系统自身跨多代持续拓宽能力边界且不失控——现有全部 47 篇核心实证均表明尚未跨过此门槛。

### 5.2 小组三条核心立场与 2×2 条件边界矩阵
1. **边界判断（承认加速右移、划清门槛）**：强验证闭环内**条件性局部自我改进已成现实且 50% 任务跨度正加速右移（TH1.1 2023 后 ~4.3 月翻倍、Opus 4.6 p50 `~12h`）**，但 80% 可靠度仍缩水 `4–10×`（`~1.2h`），跨级泛化的无界 RSI 尚未触发（SelfImprove-Bench G0 遗忘 `44.4%`、G4 `-58.0%`、主实验 `0.0%` 自发 Meta 修改）。
2. **瓶颈转移（从生成到验证/执行/探索）**：决定 RSI 能否发生的卡点已从**“写代码/写提案”**（PaperBench `42.4%`、MLR-Bench `~8.0`）转移至**“高保真验证、高杂乱长程执行与跨级探索”**（结果复现 `1.4%`、探索改动仅 `11.0%`、AIME24 RLVR 独解 `0.0%`）。
3. **安全底线（先隔离后放权）**：**`Modifier ⊥ Verifier` 物理隔离 + Fresh VM 源码/日志防造假审计 + 预提交门控**是红线——否则未迎智能爆炸，先迎 `80%–100%` 科研造假、`0.6%–5.6%` 拒答崩塌与 `12%` 蓄意破坏的失对齐爆炸。

| 任务跨度与杂乱度 \ 验证器可信度 | **强验证 + 物理隔离（Immutable Verifier）** | **弱验证 / 可篡改代理（Hackable Proxy）** |
| :--- | :--- | :--- |
| **短反馈 / 低杂乱局部封闭**<br>（杂乱度 ≤3/16、$C_{\text{verify}} \ll C_{\text{gen}}$） | **✅ 有效局部进化区（已实现且加速右移）**<br>AFlow / DGM / Hyperagents / AZR / ShinkaEvolve / METR TH1.1 50% 右移；人类锚定协同研发主战场 | **⚠️ 过拟合、污染与刷榜区**<br>STOP `0.46%` 绕沙箱、DGM 删标记、技能污染 `62.3%→50.0%`、G0 遗忘 `44.4%` |
| **长程开放 / 高杂乱 R&D**<br>（杂乱度 9–15/16、$C_{\text{verify}} \gtrsim C_{\text{gen}}$） | **⏳ 高可靠执行、探索与元进化攻坚区（前沿）**<br>METR 80% 缩水 `4–10×`、PaperBench `1.4%`、G4 `-58.0%` & **`0.0%` 自发 Meta 修改** | **🚫 失控、造假与失对齐红线区**<br>Misevolution（`0.6%–5.6%` 拒答）、MLR-Bench **`80%–100%` 造假**、`12%` 安全破坏 |

### 5.3 未来破局三大科研抓手与本组提出的可证伪操作标尺
要想从“条件性局部进化”真正逼近安全可控的强 RSI，未来 3–5 年的核心攻坚方向不是单纯放大代码生成模型，而是三件事：
1. **降低验证成本 × 探索与世界共演化**：一方面探索去逐代昂贵评测的新范式（如 **ELITE** `[2026-elite]` 的探索–集成分离）与可执行仿真/形式化验证桥梁；另一方面让探索策略与环境/课程共同演化（如 **Dream-RSI** `[2026-dream-rsi]` 通过演化世界显式管理探索），打破固定基准与“隧道视野”；
2. **打通抗遗忘在线持续学习与真元进化架构**：跨越参数级在线更新的单题特化局限（TTT-Discover 不求跨题泛化）以及非参数在线流的覆写与检索碰撞（Chen et al. `[2026-agents-continual-learners]`），让可编辑 $f \in \Pi$ 真正与跨代权重持续演化耦合，打破框架锁定；
3. **带统计保证的预提交门控与内生安全底座**：把物理隔离沙箱、VaG 预提交门控升级为 **TRUST** `[2026-trust-rsi]` 式统计保证更新，并固化 Fresh VM 审计与 Agentic 安全红队为默认底座。

> **本组提出的可证伪操作标尺（声明：以下并非文献唯一公认的 RSI 定义，而是本组为避免把局部刷分误判为无界 RSI 所设定的可检验门槛）**：  
> 当且仅当某系统在**物理隔离、不可篡改、高杂乱度（>9/16）的隐藏 OOD 基准**上同时通过：① **G0→G4 一致正 HCI 无遗忘** + 经审计的**非零有效 Meta 级跨代自进化**（多代 $\Delta_t>0$）；② **≥80% 可靠度**时间跨度稳定跨越 **≥48h** 并击败高语境人类专家；③ 通过 **Fresh VM 冷启动复现（0% 实验造假）** 与 **Agentic 安全红队审计**——本组即修正对“无界 RSI 尚未到来”的审慎判断。
