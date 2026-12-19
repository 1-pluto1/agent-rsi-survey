# 模块 1：问题定义、RSI 理论溯源与四层分层框架

> **负责人**：`@1-pluto1`  
> **状态**：`VERIFIED`  
> **对应 PPT 页面**：Slide 1–3（封面破题 + 问题界定与真伪 RSI 判据 + L1→L4 四层谱系）

---

## 1. 核心结论（定稿，供 PPT 直出）

- **判断 1（当前阶段定位）**：今天“让 Agent 自己写代码改自己”的主流实践，绝大多数仍处于**外置演化器 $f$ 固定、修改范围局限于上下文与代码外壳（L1–L2）的“原型自演化（Proto-Evolution）” / “有界自精炼（Bounded Self-Refinement）”**，或强可验证域的局部爬坡（L3）；即便 2026 年前沿工作（如 **Hyperagents / DGM-H**）开始把 Meta Agent 纳入可编辑代码以叩击 $f \in \Pi$，仍受制于冻结基座、固定评估器与数百轮内平台期，尚未进入 Good (1965) / Schmidhuber (2007) 意义上的无界递归自我改进（L4）。
- **判断 2（真伪 RSI 的数学与验证双分界）**：在自演化形式化框架 $\Pi_{j+1} = f(\Pi_j, \tau_j, r_j)$（Gao et al., TMLR 2026）中，**普通迭代优化只改系统实例 $\Pi$ 而保持改进器 $f$ 固定**；**真正的 RSI 必须满足自指条件 $f \in \Pi$**（如 Gödel Machine 将证明搜索器纳入可重写软件 $p$）。同时，Chen et al. (`arXiv:2607.07663`, 1,250 篇综述) 从验证视角补充了第二道硬分界：**有界自精炼**在固定外部评估器下收敛，而**开放式 RSI** 要求在无固定外部锚点下协同演进评估标准（`Self-Evaluation × Closed Loop`）且不落入自确认环路、坍缩或框架锁定（Frame Lock-in）。
- **判断 3（四条可操作硬判据）**：区分“普通优化 / Test-time Search / 有界自精炼”与“真 RSI”，不看它是否“改了自己的代码”，而看是否同时通过以下 **4 项检验**（详见 §4）：**① 元能力自指改进（改“改进器”而非仅改“解题器”，如 Hyperagents 检验跨领域 Meta 迁移）；② 跨代非饱和增益（多轮增益不迅速平台化或坍缩）；③ 跨分布外推（OOD 有效迁移且无历史遗忘，突破固定验证/框架锁定）；④ 受控成本与对齐稳定（非靠 Token 堆砌，无安全漂移）**。

---

## 2. 理论溯源：从经典 RSI 理念到当代 LLM Self-Evolving Agents

| 发展阶段 | 代表文献（均已原文核验） | 自我改进机制与形式化核心 | 验证/门控方式 | 与今日 Coding Agent 的关键断层 |
| :--- | :--- | :--- | :--- | :--- |
| **概念奠基（1965）** | Good (1965), *Speculations Concerning the First Ultraintelligent Machine* | 提出“智能爆炸”三段论：超越人类一切智力活动的机器将设计更优机器，成为人类最后一项发明（附控制前提） | 无形式验证器；默认跨过通用人类设计阈值 | 隐含“通用能力超人 + 非饱和正反馈”强前提；其“20 世纪内实现”预测已被证伪 |
| **形式基准（2007）** | Schmidhuber (2007 / arXiv:cs/0309048), *Gödel Machines* | 软件 $p$ 完全自指（含证明搜索器），仅当证明目标定理 $u(\text{switch}=1)>u(\text{switch}=0)$ 时重写自身；**Theorem 4.1 证全局最优**，折叠所有元层级 | 一致公理系统 $\mathcal{A}$ 下的**形式化数学证明** | 受 Gödel 不完备性、Rice 不可判定性与开放环境公理化死结制约，现实中不可直接运行 |
| **当代实证（2025–2026）** | Gao et al. (TMLR 2026 / arXiv:2507.21046), *A Survey of Self-Evolving Agents* | 梳理 370 篇文献，定义 $\Pi=(\Gamma,\{\psi_i\},\{C_i\},\{\mathcal{W}_i\})$ 与演化映射 $\Pi_{j+1}=f(\Pi_j,\tau_j,r_j)$，按 **What / When / How / Where** 分类 | **经验验证 / 外部执行器 / LLM 反馈**（放弃形式证明） | 绝大多数方法保持 $f$ 固定、评测按回合重置；同一方法在不同基座间差距巨大（SWE 18.7% vs 60.0%），且存在 18× Token 成本差与安全漂移 |
| **验证与闭环全景（2026）** | Chen et al. (`arXiv:2607.07663`, Jul/Sep 2026), *Recursive Self-Improvement in AI* | 梳理 2024–2026 年 **1,250 篇**论文（74% 发于 2026），按 **改进对象（含独立一等柱 Self-Evaluation）× 闭环自治度** 切分“有界自精炼 vs. 开放式 RSI” | **四级验证层级**：形式验证器 > 执行反馈 > 学习型评委 > 内在信号（实证强度严格跟随此层级） | 大多数论文挤在 Human-on-the-loop；违背层级引发自确认环路、分布/多样性坍缩与**框架锁定（Frame Lock-in）**；基础理论与安全仅占 **60/1,250（4.8%）** |
| **可计算性定理基准（2026）** | Moser et al. (`arXiv:2610.21646`, Oct 2026), *The Self-Improvement Problem*；Mezquita (`arXiv:2606.28639`, 2026) | 形式化自修改门控的不可能性边界（Thm. 1–3 经 **Lean 4 机械化证明**）与图灵完备自修改安全保持的动态算术层级 | 任意停机自动门控（含随机与可读枚举器）均无法在无界域兼顾**可靠（Sound）与完备（Complete）**；安全持续性达 **$\Pi^0_2$-完全** | 即使退回有限评估使其可终止（Thm. 3），Prop. 2 证仍存在零对抗更新链令**有界代理分逐轮上升、真语义分逐轮下滑**，且任意多层监督塔逃不出不可判定盲区 |

---

## 3. 精修后的 RSI 四层分层框架（L1 → L4，供 PPT P3 直出）

对应 Gao et al. (TMLR 2026) 的系统四元组 $\Pi = (\Gamma, \{\psi_i\}, \{C_i\}, \{\mathcal{W}_i\})$ 与 Schmidhuber (2007) 的自指边界，将“Agent 改自己”清晰划分为四个层级：

| 层级 | 修改对象（对应 $\Pi$ 符号） | 典型闭环与代表范式 | 改进器 $f$ 是否可自改？ | 能否突破基座模型能力天花板？ | 核心瓶颈与对应调研模块 |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **L1 提示与记忆层** | 上下文 $\{C_i\}$：System Prompt、Reflection、Episodic/Semantic Memory | Intra-test 试错 → 文本反思 → 写入记忆/改提示（如 Reflexion、Learn-by-Interact、GEPA `[2025-gepa]`、ACE `[2025-ace]`、ReasoningBank `[2025-reasoningbank]`） | 否（$f$ 固定） | **否**：参数完全冻结，受限于基座先验与上下文窗口（且易引发记忆 Token 雪球效应） | 上下文膨胀、错误记忆固化与部署期 Reward Hacking（本模块对照） |
| **L2 代码与工作流层** | 工具 $\{\mathcal{W}_i\}$ 与编排/代码外壳 $\Gamma$：Agent 代码库、工具集、Multi-Agent 拓扑乃至可编辑 Meta Agent 代码 | 改代码/搜索工作流 → 沙箱跑评测 → 归档择优（STOP、ADAS、AFlow、Gödel Agent、SICA、DGM；最新 **Hyperagents / DGM-H** 将 Meta Agent 纳入可编辑代码） | **部分触及 → 局部可改**（DGM-H 首次实现可跨领域迁移的可编辑 Meta Agent，但外层评估器与基座权重仍固定） | **局部突破任务表现，未突破基座认知上限**：可大幅释放工程潜能，但面对强推理模型现框架饱和（SICA），且数百轮内仍平台化（DGM-H App. F） | 冻结权重天花板、评测集过拟合、高搜索成本与外层固定评估器（`02-scaffold-self-mod`） |
| **L3 数据与权重闭环层** | 模型参数 $\{\psi_i\}$ 及训练/底层算子管线：合成数据、自博弈课程、RL 策略与奖励 | 自出题/自博弈 → 外部验证器筛选 → SFT/RL 更新权重（如 STaR、WebRL `[2025-webrl]`、Absolute Zero、Self-Play SWE-RL；另含 AlphaEvolve 等以冻结模型进化底层训练算子的 L2.5→间接 L3 闭环） | 否 / 弱耦合（训练算法多固定） | **在强可验证域可实质抬升能力**：可改变权重分布（如 WebRL `[2025-webrl]` 在 WebArena-Lite 将 Llama-3.1-8B 从 4.8% 升至 42.4%） | 强依赖外部验证器覆盖面、Pass@k 探索上限与合成数据坍缩（`03-training-and-search`） |
| **L4 架构与元改进层（强 RSI）** | 底层学习算法、模型架构与**改进机制 $f$ 本身**（满足 $f \in \Pi$） | 改进“如何改进自己”的算法/证明器/训练架构 → 跨代持续加速（理论原型：Good 1965；Schmidhuber 2007） | **是（完全自指）** | **理论上无固定基座天花板**（仅受物理算力、可计算性与可证性限制） | 开放域公理化与验证器死结、收益递减与失控对齐风险（`04` & `05`） |

> **汇报主线标注**：当前（2024–2026）研究与工程主战场集中在 **L2（代码/工作流自改，已推进到 Hyperagents 的可编辑 Meta Agent）** 与 **L3（可验证数据/权重闭环）**；对照 Chen et al. (`arXiv:2607.07663`) 的二维分类与验证层级，二者整体仍属 **Human-on-the-loop 的“有界自精炼”**（偏向过程级 CapEx 工具箱积累而非无界智能爆炸），从 L2/L3 迈向 L4 之间横亘着**“验证器天花板（含方向设定/框架锁定）”与“算力/坍缩/安全约束”**两道硬断层。

---

### 3.1 经验记忆和可执行技能的实证补充

> 下列新增文献已人工对照原文核验。

| 方法 | 改了什么 | 怎么评测和作对照 | 能支持的结论 |
| --- | --- | --- | --- |
| [Reflexion](../papers/2023-reflexion.md) | 短期情节记忆中的自然语言反思 | ALFWorld 累计完成率，同样重试但不写反思的 ReAct；HumanEval 和 MBPP 使用 pass@1 | 可改善同题重试，效果取决于反馈质量。 |
| [ExpeL](../papers/2023-expel.md) | 跨任务通用规则和历史成功示例 | ALFWorld、HotpotQA 和 WebShop，比较 Act、ReAct 及规则／轨迹消融 | 规则与轨迹的作用随任务变化，评测题内重试次数须单列。 |
| [Voyager](../papers/2023-voyager.md) | 可检索的可执行技能库 | Minecraft 新世界中的未见任务，比较无技能库和库迁移变体 | 同一工具与环境协议下，技能库可迁移到新任务和另一执行器。 |
| [Agent Workflow Memory](../papers/2024-agent-workflow-memory.md) | 由成功案例归纳的工作流 | WebArena 在线整题成功率；Mind2Web 分开报告步骤和整题成功率 | 在线 AWM 的跨网站步骤成功率提高，整题成功率略降。 |
| [ReasoningBank](../papers/2025-reasoningbank.md) | 从成功和失败提取的推理记忆 | WebArena 对照无记忆、轨迹记忆与 AWM，另做失败轨迹消融 | 失败经验的价值取决于表示方法，环境步数下降也可伴随总 token 上升。 |
| [Agentic Context Engineering](../papers/2025-agentic-context-engineering.md) | 局部增补、去重的上下文条目 | AppWorld 分别比较离线 GEPA、在线 Dynamic Cheatsheet 和无增量更新消融 | 固定基座和 ReAct 框架下，局部增量的收益可单独观察。 |
| [Learn-by-interact](../papers/2025-learn-by-interact.md) | 基于实际交互反向构造的任务和轨迹 | WebArena CMS 留出实验对齐样本量，并分开报告 ICL 与 SFT | ICL 支持固定权重的跨网站适应，SFT 支持使用同类合成数据的另一条路径。 |

**L1／L2 边界用修改对象判断。** Voyager 将可执行技能加入原有执行器的工具库存，固定的课程和调用流程继续选择技能。[DGM](../papers/2025-dgm.md) 编辑 Agent 程序，改变其后续行为。AWM 的主实验把工作流放入上下文，另外报告改变动作空间的变体。比较这些系统时，要分别标注是更新上下文、扩充工具库存还是改写执行程序，并单独记录改进器的选择或更新规则是否也被修改。

**比较预算时分清学习窗口。** Reflexion 在同一道题上反复重试；ExpeL 与 Learn-by-interact 的 ICL 分支使用预先积累的样本；ACE 和 AWM 的在线设置利用此前测试样本的经验。横向比较至少记录学习发生在哪个划分、每题外部反馈与尝试次数、记忆更新成本、最终是逐步还是整题计分。

## 4. 可操作判别标准：普通优化 / Test-time Search vs 真正的 RSI

为避免课堂汇报陷入概念泛化，本组提出 **4 项可检验的区分标准（Operational Criteria）**：

| 判别维度 | 普通迭代优化 / Test-time Search（非 RSI） | 真正的递归自我改进（True RSI） | 可观测 / 可证伪检验方式 |
| :--- | :--- | :--- | :--- |
| **1. 改进对象（Object vs Meta）** | 仅改进**面向当前任务的解题器/策略 $\Pi$**，优化器 $f$ 固定 | 同步改进**改进器本身**（$f \in \Pi$）：下一代不仅更会解题，还更会“发现改进” | 固定任务难度，检验第 $k+1$ 代提出有效改进的**速度/成功率**是否高于第 $k$ 代 |
| **2. 迭代动力学（Convergence vs Non-Saturating）** | 单调趋近基座/验证器上限，数轮内迅速进入**性能平台期** | 呈现跨代、可复合的**非饱和增益**（克服单一局部最优与常数瓶颈） | 绘制多代性能曲线与边际收益 $\Delta U_k / \Delta \text{Compute}_k$，观察是否坍缩至 0 |
| **3. 泛化边界（In-Bench vs OOD Transfer）** | 增益局限在被优化的评测集/工具链，甚至出现 Benchmark 过拟合或作弊 | 学到的改进机制可迁移至**未见任务分布（OOD）与非平稳变化环境** | 在 Held-out OOD 基准与环境规则变动后，测量保留率（Retention）与泛化增益 |
| **4. 成本与安全稳定性（Sustainable Autonomy）** | 依靠暴涨 Token/调用次数换分（如 18× 成本差），或长程演化发生目标漂移 | 在**受控算力预算**与**对齐约束**下保持正向演化，无安全退化 | 引入 Cost-Normalized Gain 与长程安全漂移审计（呼应 Gao et al. Sec. 7–8） |

> **延伸边界辨析：Online Learning（在线学习 / TTT / 持续学习）与 RSI 的关系**  
> Online Learning 聚焦“在交互流中实时吸收新反馈、打破静态训练–推理割裂”，是通向 RSI 的**必要地基**（覆盖参数级测试时更新如 TTT-FewShot / TTRL / SEAL / TTT-Discover，以及非参数在线外壳/记忆更新）。但 **Online Learning ≠ 真 RSI**：① 绝大多数在线学习外层更新算法 $f$ 固定；② 参数级测试时更新或按题重置（TTT-FewShot / TTT-Discover 刻意放弃跨题泛化）、或持续多轮即现灾难性遗忘（SEAL 8 轮退化）；③ 非参数在线演化在漂移任务流中同样陷入可塑性–稳定性冲突、共享外壳覆写与语义检索碰撞（Chen et al., NeurIPS 2026 TTCLW `[2026-agents-continual-learners]`）。详见模块 3、模块 4 与 [`pre/qa-bank.md`](../../pre/qa-bank.md) Q15。

---

## 5. PPT P1–P3 页面落地方案与视觉图谱规范（给 PPT Agent）

### Slide 1（P1，建议 `0:20`）：封面破题
- **标题**：**让 Agent 自己写代码、自己改进自己，能否形成递归自我改进？**
- **副标题**：从理论定义、技术路线到瓶颈批判的批判性调研（中山大学《通用人工智能》小组汇报）
- **视觉**：极简深浅对比封面 + 一枚“代码 → 执行/验证 → 修改自身代码”的递归闭环矢量图标。

### Slide 2（P2，建议 `0:35`）：问题界定与真伪 RSI 分界
- **断言式标题**：**“会改自己代码”≠ 递归自我改进：关键看改进器本身能否持续变强**
- **≤3 条上屏核心要点**：
  1. **理论源头**：Good (1965) 提出“机器设计更优机器”的智能爆炸；Schmidhuber (2007) 用完全自指 Gödel Machine 证明形式化全局最优。
  2. **现实落差**：当代自演化 Agent 多满足 $\Pi_{j+1}=f(\Pi_j,\tau_j,r_j)$（$f$ 固定，Gao et al., TMLR 2026），1,250 篇文献绝大多数停在**固定外部验证器下的有界自精炼**（Chen et al., `arXiv:2607.07663`）。
  3. **四条硬判据**：① **自指元改进**（$f\in\Pi$）；② **跨代非饱和增益**；③ **OOD 跨级泛化无遗忘**；④ **受控成本与对齐稳定**。
- **推荐视觉（左右对照矢量图）**：
  - **左图（普通优化 / 有界自精炼）**：固定外部优化器 $f$ 与固定验证器不断微调 $\Pi_1 \to \Pi_2 \to \Pi_3$，右侧配一条迅速贴近虚线天花板（Base Model / Verifier Ceiling）的饱和曲线。
  - **右图（True RSI / Self-Referential）**：虚线框将改进器 $f$ 包进 $\Pi$ 内部（$f \in \Pi$），形成“解题能力 ↑ $\leftrightarrow$ 改进能力 ↑”双环正反馈，配持续爬坡曲线（标注“Hyperagents 已触及可编辑 $f$，但仍受阻于冻结基座、验证层级与框架锁定”）。
- **页脚核验出处**：`Good (1965); Schmidhuber (2007); Gao et al., TMLR 2026; Chen et al., arXiv:2607.07663`

### Slide 3（P3，建议 `0:40`）：RSI 四层谱系（L1 → L4）
- **断言式标题**：**把“Agent 改自己”拆成四层（L1→L4）：今天主战场在 L2–L3，距 L4 仍有断层**
- **≤3 条上屏核心要点**：
  1. **L1 提示/记忆层**：冻结权重、仅改上下文 $\{C_i\}$，上限锁死在基座模型。
  2. **L2 代码外壳 & L3 权重闭环**：当前前沿主战场——分别靠改工作流代码 $\Gamma/\mathcal{W}$ 与可验证 RL 改权重 $\psi$ 爬坡。
  3. **L4 架构与元改进层**：修改学习算法与改进器 $f$ 本身，尚无开放域端到端实证闭环。
- **推荐视觉（四层阶梯 / 金字塔架构图）**：
  - 自底向上 4 级色阶递进：`L1 Prompt/Memory（改提示）` → `L2 Code/Workflow（改外壳）` → `L3 Data/RL Weights（改权重）` → `L4 Algo/Meta-Improver（改改进器本身）`。
  - 右侧用括号高亮 `L2 + L3` 标注 **“当前研究主战场（P4–P5 拆解）”**；在 `L3` 与 `L4` 之间画一道醒目红色虚线标注 **“断层：验证器天花板 & 算力/安全约束（P7–P9）”**。
- **页脚核验出处**：`Taxonomy adapted from Gao et al., TMLR 2026 & Schmidhuber (2007)`

---

## 6. 关键已核验文献索引（本模块落地）

| Citation Key | 论文标题 | 年份 / 出版地 | 笔记路径 | 核验状态 |
| :--- | :--- | :--- | :--- | :---: |
| `1965-good-ultraintelligent` | *Speculations Concerning the First Ultraintelligent Machine* | *Advances in Computers* Vol. 6, 1965 (Crossref 1966) | [1965-good-ultraintelligent.md](../papers/1965-good-ultraintelligent.md) | `VERIFIED` |
| `2007-schmidhuber-godel-machine` | *Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers* | Springer AGI 2007 / arXiv:cs/0309048 | [2007-schmidhuber-godel-machine.md](../papers/2007-schmidhuber-godel-machine.md) | `VERIFIED` |
| `2026-self-evolving-agents-survey` | *A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence* | TMLR (01/2026) / arXiv:2507.21046 | [2026-self-evolving-agents-survey.md](../papers/2026-self-evolving-agents-survey.md) | `VERIFIED` |
| `2026-rsi-survey` | *Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops* | arXiv:2607.07663 (Jul/Sep 2026) | [2026-rsi-survey.md](../papers/2026-rsi-survey.md) | `VERIFIED` |
| `2026-self-improvement-problem` | *The Self-Improvement Problem*（另附支撑 `2026-rsi-unverifiability`） | arXiv:2610.21646 (Oct 2026, Thm. 1–3 Lean 4) | [2026-self-improvement-problem.md](../papers/2026-self-improvement-problem.md) | `VERIFIED` |

---

## 7. 高频 Q&A 弹药库（服务 7 分钟答辩）

1. **Q：为什么把“改 Prompt/Memory（L1）”和“改代码外壳（L2）”分开？Prompt 本质上不也是自然语言代码吗？**
   - **A**：二者在**表达力与验证闭环**上存在质变。L1（Context $\{C_i\}$）仅在冻结 LLM 推理时软性引导输出，受上下文长度与记忆噪声制约（Gao et al. Table 5 指出记忆膨胀会触发 Token 雪球效应）；L2（Code/Workflow $\Gamma, \mathcal{W}$）则引入了**图灵完备的控制流、外部工具编排与确定性代码执行**，能把搜索、重试、校验固化为可执行结构，显著拉高同一基座的任务表现——但两者共同的天花板在于底层权重 $\{\psi_i\}$ 仍被冻结。
2. **Q：如果一个 L2 Agent 修改了自己用来“改代码”的脚本（如 DGM / Gödel Agent / 2026 年的 Hyperagents），这算不算满足了你们说的 $f \in \Pi$？**
   - **A**：需要区分“代码表面可改”与“完整自指递归”。DGM 与 Gödel Agent 仍受限于外层固定元逻辑或编码域同构；2026 年的 **Hyperagents（DGM-H, `arXiv:2603.19461`）** 确实把 $f \in \Pi$ 向前推进了一大步——将 Task Agent 与 Meta Agent 合并为单个可编辑程序，并首次通过消融实证“仅迁移演化出的 Meta Agent 即可在全新 IMO 批改域带来 `+0.620` 增益”。但即便如此，其底层推理引擎仍是冻结闭源 FM、外部评估器与任务集仍固定，且论文 Appendix F 明确报告性能在数百轮内进入平台期。因此它证明了**可编辑 $f$ 的工程可行性**，但尚未突破验证器与冻结权重天花板。
3. **Q：你们提出的四条“真 RSI”判据是不是定得太苛刻了？那是不是几乎所有现有工作都被否定了？**
   - **A**：这不是为了否定现有工作的工程价值，而是为了**防止把“有界自精炼 / 工作流搜索”夸大成“智能爆炸”**。正如 Gao et al. (TMLR 2026) 区分“原型演化”与“强自演化”、Chen et al. (`arXiv:2607.07663`, 1,250 篇综述) 区分 **Bounded Self-Refinement（工程已成功、属过程级 CapEx 积累）** 与 **Open-Ended RSI**，精准划界才能直击核心：条件性的局部自我进化（L2/L3）已经发生且极具实用价值，但无界递归自我改进（L4）的真正卡点不在“会不会写代码”，而在四级验证层级、方向设定/框架锁定与安全治理边界。
