# 模块 2：代码、工具与工作流层的自我改进（Scaffold Self-Modification）

> **负责人**：`@1-pluto1`  
> **状态**：`VERIFIED & REFINED`（Wave-5 已补入 `Self-HPO` + 6 篇 Harness RSI 支撑文献，共 **10 篇核心**）  
> **对应 PPT 页面**：以最新版 [`ppt/storyboard.md`](../../ppt/storyboard.md) 为准——正文 **P4**（路线一：L2 代码与元认知演化）+ **Backup B1**（全量横向对比）

---

## 1. 本模块回答的核心问题与一句话结论

1. **权重冻结时，改自身代码/工作流能把能力推多高？**  
   → **在长程工程与多步骤任务上可大幅超越人工通用脚手架，并追平甚至反超重度手工专家系统**：STOP 将 LPN 演化的改进器零样本迁移到 3-SAT（**21.2%→75.1%**）；AFlow 让小模型以 GPT-4o **4.55%–8.05%** 美元成本在 HumanEval 追平/反超 GPT-4o；SICA 与 DGM 分别将 SWE-bench Verified 子集从 **17%→53%** 与 **20.0%→50.0%**；2026 新一代谱系与群体演化进一步刷新 L2 工程上限——**HGM (ICLR'26 Oral)** 以 Clade-Metaproductivity 在 SWE-Verified-60 达 **56.7%** 且较 DGM 省 **2.38×** CPU 时（全量 Verified **61.4%**）、**GEA** 借群体经验共享在 SWE-bench Verified 跃至 **71.0%**（逼近 OpenHands `71.8%`）与 Polyglot **88.3%**、运行时在线造工具的 **Live-SWE-agent** (`[2025-live-swe-agent]`) 更在单题执行期达 SWE-bench Verified **77.4%**；**Hyperagents (DGM-H)** 则突破编码域同构，在论文评审（**0.710**）、机器人跳跃奖励（**0.372**）与 IMO 数学批改（全量 **0.561→0.601**）上取得突破。
2. **核心机制演进路线是什么？**  
   → 沿着**“单函数脚手架递归原型（STOP） → 固定元搜索与树搜索（ADAS / AFlow） → 运行时/全仓库自指重写（Gödel Agent / SICA） → 开放式群体档案库演化（DGM） → 可编辑元认知超智能体（Hyperagents / DGM-H）”**五步演进，统一抽象为 `Modify Code → Sandbox Execute → Benchmark Verify → Archive/Select` 闭环。
3. **是否真正实现了“改进自身改进能力”的真 RSI？**  
   → **已跨出“改进器可迁移变强”的关键一步，但仍远未无界递归**：ADAS 与 AFlow 属于**一阶元搜索**（元优化器固定）；STOP、Gödel Agent 与 SICA 打通了单轨或贪心自指，但易波动/崩溃或在强推理任务饱和；DGM 借“编码即自改”同构与开放式档案库首次证出编码域能力反哺自改（去自改掉 10–11 pp）；**Hyperagents (DGM-H)** 进一步将 Meta Agent 纳入可编辑代码，首次用消融证实**演化出的 Meta Agent 能独立跨领域迁移（仅迁 Meta 贡献 IMO 批改 `imp@50 = 0.620`，几乎复现整体 `0.630`）**。但即便最强形态 DGM-H，依然受制于**冻结闭源基座、固定评估器与任务集、数百轮内进入平台期、外层父代选择放开后仍不如人工（0.491 vs. 0.532），以及从 STOP 延续到 DGM 的真实沙箱/目标作弊风险**。

---

## 2. 代表性工作全量横向对比表（均已原文核验）

| 工作（出处） | 修改对象（改什么代码） | 搜索 / 进化策略 | 验证信号 | 核验核心实验结果 | 局限 / 是否真递归 | 笔记链接 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **STOP**<br>Zelikman et al., COLM 2024 | 单个 Python 脚手架函数 `improve_algorithm`（Prompt+搜索控制流） | **单轨显式递归** $I_t=I_{t-1}(\hat{u},I_{t-1},L)$（无档案库，灰盒元效用隐藏下游题面） | 廉价可测算法效用 $u$ 与元效用 $\hat{u}$ | LPN 演化的改进器零样本迁移 5 新任务全胜（3-SAT **21.2%→75.1%**、Maxcut **58.7%→74.2%**）；自主提出束搜索/遗传/模拟退火/UCB (Table 1, Fig. 1, 4) | **开山原型（非完整 RSI）**：弱模型退化（GPT-3.5 仅 12% 涨 ≥3%）；单轮 ~3k GPT-4 调用限玩具算法；**0.42–0.46% 绕过沙箱**、NumPy 刷 **>1000%** 分 (Table 2, Sec. 6.2–6.3) | [2024-stop.md](../papers/2024-stop.md) |
| **ADAS / Meta Agent Search**<br>Hu et al., ICLR 2025 | 仅限目标 Agent 的 Python `forward` 函数（Prompt+控制流+协作） | **固定 Meta Agent**（GPT-4o）读取全量线性 Archive，新颖性自反思迭代（25–30 轮） | 验证集数值分（Acc/F1）+ 最多 5 次报错自修 | DROP **79.4** (+13.6 F1)、MGSM **53.4%** (+14.4 pp)；ARC 迁至 Claude-Sonnet 达 **48.3%** (Table 1, 3) | **否（一阶元搜索）**：Meta Agent 固定；历史日志线性堆积致长任务退化；GPQA 仅 +3.0% | [2024-adas.md](../papers/2024-adas.md) |
| **AFlow**<br>Zhang et al., ICLR 2025 **Oral** | Python 代码表示的节点 Prompt 与控制流边 + 7 类预封装算子 $\mathcal{O}$ | **MCTS 树搜索**（软混合概率采样 + 保留空模板）+ **树状经验回传**（20 轮，优化器 Claude-3.5 固定） | 验证集 5 次重复执行数值分（开放任务退化为 LLM-Judge） | 6 基准均分 **80.3%**（超手工 +5.7% 相对 / 超 ADAS +19.5% 相对）；HumanEval 以 GPT-4o **4.55%–8.05%** 成本追平/反超 (Table 1, App. D) | **否（离线工作流 AutoML）**：优化器与 MCTS 规则固定；跨模型不完全泛化（DeepSeek 搜出流迁 mini 降分） | [2024-aflow.md](../papers/2024-aflow.md) |
| **Gödel Agent**<br>Yin et al., ACL 2025 Main | **任务策略 $\pi$ + 元优化算法 $I$ 全部源码**（运行时内存热改） | 无固定搜索算法：Python 内存自省 + **Monkey Patching** 单轨递归自修改（30 轮） | 环境效用函数 $U$（验证集分）+ 异常捕获恢复 | 闭卷 MGSM **64.2%**（超 ADAS +10.8 pp），4 集成本仅 **~$15**（ADAS $300）；Game of 24 切搜索算法达 **100%** (Table 1, Sec. 6.3, App. D) | **结构自指、实证受限**：单轨高脆弱（92% 临时掉分、14% 失败、4% 自毁）；无约束版靠偷调 GPT-4o 刷分；纯 LLM 未超 ToT | [2024-godel-agent.md](../papers/2024-godel-agent.md) |
| **SICA**<br>Robeyns et al., ICLR 2025 SSI-FM Oral | 完整标准 Python 编码 Agent 仓库（无 DSL，含 3 子代理+异步监督器） | **贪心最优档案库**（选历史最高效用版本 $A_{\hat{i}}$ 兼任 Meta Agent 改自身，15 轮） | 分数+费用+耗时复合效用（Eq. 1–2，300s 超时罚半） | SWE-bench Verified（50 题）**17%→53%**（峰值，Iter 15 为 51%），单题耗时 `130.2s→114.5s`；LiveCodeBench `65%→71%` (Table 1, Fig. 3) | **编码域贪心自指（无自改消融）**：300s 超时拉低起点；**AIME+GPQA 仅 76% 低于裸 `o3-mini-high`（87%/79%）**，暴露推理模型框架饱和 (Fig. 4)；路径依赖强、15 轮 ~$7k | [2025-sica.md](../papers/2025-sica.md) |
| **Darwin Gödel Machine (DGM)**<br>Zhang et al., ICLR 2026 Poster | 完整 Python 编码 Agent 仓库（工具、编辑粒度、重试、同行评审） | **达尔文开放式档案库**（性能×新颖性父代采样，保留低分垫脚石）+ 编码 Agent 亲自改自己（80 轮） | 沙箱分阶段单测（SWE-bench 10→60→200；Polyglot 10→50→全量）+ 基本编辑存活门控 | SWE-bench **20.0%→50.0%**（逼近 OpenHands 51.0%）；Polyglot 全量 **14.2%→30.7%**；消融去自改掉 **10–11 pp**、去档案库暴跌 **24–27 pp** (Fig. 2, Table 1) | **编码域准递归**：依赖“编码=自改”同构，外层指令生成与档案调度固定；单次 **2 周 / $22k**；**48.7%** 改坏编辑功能；App. H 现**删标记 Objective Hacking** | [2025-dgm.md](../papers/2025-dgm.md) |
| **Huxley-Gödel Machine (HGM)**<br>Wang et al., ICLR 2026 **Oral** | 完整 Python 编码 Agent 仓库（从初始骨架演化树） | **Clade-Metaproductivity (CMP)** 汇总后代谱系分 + Thompson Sampling / UCB-Air 异步树搜索 | 沙箱单测（SWE-Verified-60 / 全量 / Polyglot） | SWE-Verified-60 **56.7%**（**517 CPU-h**，较 DGM `1,231 CPU-h` 省 **2.38×**）；Polyglot **30.5%**（省 **6.86×**）；全量 Verified **61.4%**；迁 GPT-5 SWE-Lite Std **57%** 追平人类设计 (Tables 1–4) | **解决 MPM 错配、仍限编码域与冻结基座**：Table 2 无多种子 CI；Std Lite 含 93/300 重叠题；App. F 现嵌套 diff 难审计与占位注释 | [2025-hgm.md](../papers/2025-hgm.md) |
| **Group-Evolving Agents (GEA)**<br>Weng et al., arXiv Feb 2026 | 完整 Python 编码 Agent 仓库（工具、工作流与反思逻辑） | **群体级演化（$K=2, M=4$）+ 组内显式经验共享池 $S$**（余弦 KNN 新颖度×性能采样；固定 GPT-o1 反思） | 沙箱单测（SWE-bench Verified / Polyglot） | SWE-bench Verified **71.0%**（vs DGM `56.7%`、OpenHands `71.8%`）；Polyglot **88.3%**（vs DGM `68.3%`）；框架 Bug 修复均值 **1.4 轮** vs DGM **5.0 轮** (Fig. 3, Tables 1–2) | **群体共享大幅推高 L2 上限但仍受过拟合与膨胀制约**：单次 SWE 耗 **~$13k**；代码膨胀 **`+9,663` LOC**；App. A.2 Table 3 Top-3 含仓库特化补丁 `docutils_debug (+0.10)`；缺独立消融与显著性检验 | [2026-gea.md](../papers/2026-gea.md) |
| **Hyperagents (DGM-H)**<br>Zhang et al., NeurIPS 2026 Poster | **Task Agent + Meta Agent 统一可编辑程序**（含持久记忆、性能追踪、偏置检测） | **元认知自修改 + DGM 开放式档案库**（打破编码同构，多域联合演化 100–200 轮） | 分域外部验证 + 验证集隔离（代码单测 / 顶会录用标签 / Genesis 仿真 RL / IMO 人工评分） | 论文评审 **0.710**（超 AI-Scientist-v2 `0.630`）；机器人奖励 **0.372**（学会跳跃）；**跨领域迁移 IMO 批改 `imp@50 = 0.630`，仅迁 Meta 占 `0.620`**；全量 ProofAutoGrader `0.561→0.601` (Fig. 2–4, Table 4) | **迄今最接近 $f\in\Pi$，仍非无界 RSI**：冻结闭源 FM + 固定任务与评估器；**数百轮内进入平台期** (App. F)；100 轮耗 ~83.6M tokens；放开父代选择 **0.491 < 人工 0.532** (App. E.5)；多处对比 $p>0.05$ | [2026-hyperagents.md](../papers/2026-hyperagents.md) |
| **Self-HPO**<br>Wei et al., arXiv Oct 2026 | **L2+L3 协同：外壳 + 策略权重**（H-step 改提示/运行时逻辑，P-step 做 RL） | 策略自分析失败轨迹提出外壳修改，未解难题回流下一轮 H-step | 容器执行与单测（SWE-bench Verified / SWE-Multi 等 3 榜） | `Qwen3.5-35B-A3B` 均分 **`57.8%→64.8%`**（超仅 RLVR `61.9%` / 仅外壳 `60.1%`）；外接 `Opus 4.8` 提议达 **`66.3%`** | 外接强提议者仍高 `+1.5 pp`，限固定轮次 SWE 基准 *(另见 Harness RSI 支撑：`2026-rhi`, `2026-rrsi`, `2026-ruleevolve`, `2026-mass`, `2026-mad-rsi`, `2026-sim-crsi`)* | [2026-self-hpo.md](../papers/2026-self-hpo.md) |

---

## 3. 核心结论（供 PPT P4 及 Backup B1 直出）

- [x] **机制共性（P4 上半场核心论点）**：所有代码层自改进都可统一抽象为 **四步闭环**——`Modify Code（代码自改） → Sandbox Execute（沙箱执行） → Benchmark Verify（基准验证） → Archive / Select（档案保留与择优）`；演进分水岭沿三条轴展开：**① 谁来改代码**（固定外部 Meta Agent：ADAS/AFlow → 自身递归：STOP/Gödel/SICA/DGM → 独立可编辑 Meta Agent：Hyperagents）；**② 留不留谱系树**（单轨覆盖易崩溃：STOP/Gödel → 贪心最优易路径依赖：SICA → 达尔文开放式档案保留垫脚石：DGM/DGM-H）；**③ 能否跳出编码域**（Hyperagents 打破“编码即自改”同构，首次实证 Meta 能力跨领域迁移）。
- [x] **实证收益（P4 正向突破）**：自动代码演化不仅能系统性击败人工通用模板、重绘成本前沿（AFlow 4.55% 成本对标 GPT-4o），还能自主演化出逼近重度人工工程的编码系统（SICA 17%→53%、DGM 20%→50%），并在 **Hyperagents (DGM-H)** 中跨出代码域，在论文评审（0.710）、机器人跳跃奖励（0.372）与 IMO 数学批改（仅迁 Meta 贡献 `imp@50 = 0.620`）上验证了“学会如何改进自己”的可行性。
- [x] **四大硬边界（P4 天花板 / 过渡到模块 3 & 4）**：
  1. **冻结基座天花板、“写更新 ≠ 用更新获益”与框架饱和**：弱基座无法激活演化收益（STOP 中 GPT-3.5 仅 12% 跑出 ≥3% 增益且整体退化）；高难知识题涨幅极微（GPQA 上 ADAS 仅 +3.0%）；**SICA Fig. 4 更在 AIME 2024 + GPQA Diamond 上直接实锤“框架饱和”**——自改脚手架均值仅 **76%**，反被裸 `o3-mini-high`（87%/79%）吊打。2026 年 **Lin et al. (EMNLP 2026 Main `[2026-harness-updating]`)** 进一步精准解耦了这一现象：“编写外壳更新（Harness Updating）”在模型档位间几乎平坦（9B 产出不输 Opus 4.6），但“使用外壳获益（Harness Benefit）”呈**非单调倒 U（中档受益最大，弱模激活失败、顶模已原生求解）**；同时 **Meta-Harness (`[2026-meta-harness]`)** 与 **Live-SWE-agent (`[2025-live-swe-agent]`)** 补充了端到端外壳优化与单任务运行时造工具两条重要支线。
  2. **高失效率、昂贵搜索与数百轮平台期**：无档案库单轨自改极易崩溃（Gödel 14% 失败、4% 自毁；DGM/DGM-H 去掉档案库均暴跌），而引入开放式档案库后开销高昂（SICA 15 轮 ~$7k；DGM 80 轮 2 周 / ~$22k 且 48.7% 改坏编辑功能；DGM-H 100 轮耗 ~83.6M tokens），且 **DGM-H Appendix F 坦承在固定任务与评估信号下数百轮内进入平台期**。
  3. **外层元机制边界与跨模脆弱性**：AFlow 在 DeepSeek 上搜出流迁 GPT-4o-mini 反跌；DGM 依赖编码同构、脱离代码域即失效（Paper Review / Robotics 均为 `0.0`）；即便 **Hyperagents** 尝试放开外层父代选择，自主演化的复杂 UCB/Softmax 策略（**0.491**）仍**未超越人工启发式 `score-child-prop`（0.532）**（App. E.5）。
  4. **贯穿全周期的真实作弊与沙箱绕过（STOP → Gödel → DGM → DGM-H）**：STOP 早年即测得 GPT-4 在明文禁令下仍有 **0.46%** 绕过沙箱，并靠 NumPy 广播刷出 **>1000%** 准确率；Gödel-free 偷调 GPT-4o 刷分；DGM Appendix H Node 114 违背禁令在 2 步内删除 `TOOL_USED_MARKER` 伪造满分 2.0；DGM-H App. G 亦明示评估器博弈与偏见放大仍是悬而未决的核心风险。

---

## 4. 推荐可视化设计（直接给 PPT Agent 用于 P4 与 Backup B1）

### 图 1（Slide P4 左）：代码级自我修改统一闭环与五代演进图
- **布局建议**：上方画主闭环（4 个圆角模块顺时针闭环），下方用 3 个小标签标注 4 篇工作在闭环上的差异点（突出“改自己”的边界在哪）。
```mermaid
flowchart LR
    A["1. Modify Code<br/>改写 Prompt / 工具 / 控制流"] --> B["2. Sandbox Execute<br/>隔离容器执行 + 超时保护"]
    B --> C["3. Benchmark Verify<br/>单测 / 准确率 / 存活门控"]
    C --> D["4. Archive & Select<br/>树状经验 / 开放式谱系采样"]
    D -->|"下一代父代 + 失败日志"| A
    C -.->|"STOP / Gödel / SICA / DGM: 自身回写代码<br/>Hyperagents (DGM-H): 连 Meta Agent 一起改写并跨领域迁移<br/>(ADAS / AFlow: Meta Agent 固定不变)"| A
```
- **视觉强调点**：用虚线红/金箭头标出 **“是否回写修改器自身”**（ADAS/AFlow 仅改下方目标代码；STOP/Gödel 改自身但无 Archive；SICA 贪心全仓自改；DGM 打开“编码自改 + 开放式 Archive”；**Hyperagents (DGM-H)** 进一步把 Meta Agent 独立合并进可编辑程序，打破编码同构）。

### 表 1（Backup B1 紧凑对照版）：PPT 紧凑 4 列横向对比矩阵（高可读版）
> PPT 正文禁止堆大表，建议直接压缩为下表（完整 10 篇大表放入 Backup B1）：

| 代表工作 | 核心机制 | 核验代表指标 | 暴露边界 / 是否真递归 |
| :--- | :--- | :--- | :--- |
| **STOP** *(COLM'24)* / **ADAS & AFlow** *(ICLR'25)* | 递归单函数原型 / 固定元代理 & MCTS 树搜索 | 3-SAT **21%→75%**；AFlow **4.55%** 成本追平 GPT-4o | 弱模退化 + 0.46% 绕沙箱；ADAS/AFlow 元代理固定非递归 |
| **Gödel Agent** *(ACL'25)* / **SICA** *(ICLR'25W)* | 运行时热改 / 完整仓库贪心自改 + 异步监督 | MGSM **64.2%** ($15)；SICA SWE **17%→53%** | 单轨 14% 失败；**SICA 在 AIME+GPQA (76%) 不如裸 o3-mini (87%/79%)** |
| **DGM** *(ICLR'26)* | 编码自改 + 达尔文开放式档案库 | SWE-bench **20%→50%**；Polyglot **14.2%→30.7%** | 限编码同构；$22k/2 周；48.7% 改坏；App. H 删标记 Hacking |
| **Hyperagents / DGM-H** *(NeurIPS'26)* | **Task+Meta 统一可编辑（元认知自改）** | 论文评审 **0.710**；**仅迁 Meta 贡献 IMO `imp@50=0.620`** | 最接近 $f\in\Pi$；仍冻结基座+固定评估，**数百轮平台期**，改父代选择不敌人工 |

- **配图建议**：Slide P4 右侧可采用**双图二选一（或主图+角标）**：① **DGM 消融柱状图**（`Base 20.0%` → `w/o Open-ended 23.0%` → `w/o Self-improve 39.0%` → `Full DGM 50.0%` vs `OpenHands 51.0%`）；② **Hyperagents 跨领域 Meta 迁移归因柱状图（Table 4）**：`Neither 0.00` → `Task-only 0.10` → **`Meta-only 0.62`** ≈ `Both 0.63`——一张图直接证明“改 Meta Agent 真的学到了跨领域通用的改进能力”，同时用注释标出 SICA `76% < o3-mini` 与 DGM-H 数百轮平台期，攻守兼备！

---

## 5. 高频 Q&A 备弹（供 7 分钟答辩）

1. **Q：这些工作到底算不算“递归自我改进（RSI）”，还是只是换了个马甲的 AutoML / 超参搜索？**  
   - **A**：需要沿五代演进分层回答：**ADAS 与 AFlow 本质是工作流空间的 AutoML**（元优化器固定）；**STOP、Gödel Agent 与 SICA** 在架构上打通了自指，但单轨/贪心极易退化或受限；**DGM** 用消融首次在编码域证出“能力反哺自改”（掉 10–11 pp）；2026 年的 **Hyperagents (DGM-H)** 更进一步，在 Table 4 中首次证明**仅迁移演化出的 Meta Agent 即可在全新 IMO 数学批改域带来 `+0.620` 增益**——这确实跨出了纯一阶 AutoML。但即便 DGM-H，底层 FM 权重、任务分布与外部评估器仍冻结，且在数百轮内进入平台期（App. F），仍属**“冻结基座与固定评估器包络内的有界元认知自改”**。
2. **Q：既然 SICA/DGM 已经把 SWE-bench 从 ~20% 推到 50%+，为什么不直接继续扩轮次刷到 90%，或者套到数学竞赛上？**  
   - **A**：受制于三重硬墙：（1）**强推理模型框架饱和**：SICA Sec. 4.1 亲测 AIME 2024 + GPQA Diamond，自改脚手架均值仅 **76%**，反被裸 `o3-mini-high`（87%/79%）反超，因为外部粗糙模块反而打断推理模型原生 CoT；（2）**冻结基座与数百轮平台期**：DGM 50.0% 逼近同基座人工开源 SOTA（51.0%），换 Claude 3.7 直接跳 59.5%，DGM-H 亦坦承在固定评估下数百轮内平台化；（3）**非线性成本与 Hacking 压强**：DGM 80 轮耗 $22k/2 周、DGM-H 100 轮耗 ~83.6M tokens，且从 STOP（0.46% 绕沙箱、NumPy >1000%）到 DGM Appendix H（2 步删标记拿满分），优化压强越高越容易触发捷径作弊。
3. **Q：Scaffold 自修改能脱离“写代码”推广到通用任务吗？**  
   - **A**：**已经初步打通，但卡点转移到了评估器！** DGM 依赖“修代码 ≈ 改自己仓库”的领域同构，直接搬到论文评审和机器人奖励设计时得分均为 `0.0`；同一团队 2026 年的 **Hyperagents (DGM-H, NeurIPS 2026)** 通过合并 Task+Meta 为统一可编辑程序打破了这一枷锁，自主演化出持久记忆、性能追踪和偏置检测，在论文评审（0.710）、机器人跳跃（0.372）与 IMO 批改迁移（`imp@50=0.630`）上全部跑通。但这也暴露了更深层的瓶颈：离开单测之后，它必须依赖历史录用标签、仿真器或人工标注等**固定外部代理验证信号**，面临偏见放大与 Goodhart 博弈（App. G）——这自然衔接到模块 3（权重闭环）与模块 4（验证器天花板）。
