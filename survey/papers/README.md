# 单篇论文结构化精读库（`survey/papers/`）

本目录存放所有小组成员精读的**单篇论文笔记**，严格实行 **“1 篇论文 = 1 个独立文件”**，彻底避免多人协作时的 Git 合并冲突。

> **当前库状态**：✅ 主线聚焦 **Code Agent RSI**，活跃收录 **47 篇**核心精读论文（含 Wave-5 2026.10–12 最新补强 7 篇）+ **10 项**并行补充主线笔记（`@tianrui`），核心库覆盖 M1: 6 / M2: 10 / M3: 11 / M4: 10 / M5: 10（`ppt_priority: high` **41 篇**、`medium` **6 篇**；并行补充 `medium` 7 / `low` 3）；另配 **36 篇**仅 BibTeX 活跃支撑文献（**活跃主线共 93 条**）。另有 **11 篇**非 Code Agent RSI 单篇笔记已标 `ppt_priority: "archive"` 保留备查（加 5 条归档 BibTeX 共 16 项，全库 **68 篇笔记 / 109 条 BibTeX** 全部 `verified: true`）。

## 命名规范
- 文件名格式：`YYYY-ShortName.md`（小写英文 + 短横线，如 `2025-dgm.md`、`2026-hyperagents.md`），并与 `references/papers.bib` 的 Citation Key 保持一致。
- 必须从 [../_templates/paper-note.md](../_templates/paper-note.md) 复制模板，保持顶部 YAML frontmatter 字段完整。

## 核验状态说明
- `verified: false`：草稿阶段（可能包含初步检索笔记），**PPT 生成 Agent 会自动跳过**。
- `verified: true`：已对照论文原文 / arXiv / 顶会 PDF / DOI 核验过标题、作者、核心机制与实验数字。
- `ppt_priority: "archive"`：已核验但**不在 Code Agent RSI 核心范围**（如纯 QA / 视觉谜题 / Minecraft / 网页浏览 / 旧版科研写作流程），保留备查但不进入主报告与 PPT。

---

## 主线核心精读索引（47 篇已核验，按模块分组）

> 每新增一篇论文笔记，请同步在 [`references/reading-list.md`](../../references/reading-list.md) 和 [`references/papers.bib`](../../references/papers.bib) 中登记。

### 模块 1：问题定义、RSI 理论溯源与四层分层框架（`01-framing`，6 篇）

| 文件 | 论文简称 | 会议 / 年份 | 所属模块 | 优先级 | 核验状态 | 一句话核验核心结论 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| [1965-good-ultraintelligent.md](1965-good-ultraintelligent.md) | Good (1965) 超智能机器 | *Adv. Comput.* 1965 | `01-framing` | `high` | `verified: true` | 最早提出“智能爆炸”假说（含“温顺可控”前提），确立 RSI 须改进“设计能力本身”，但其 20 世纪实现预测已证伪。 |
| [2007-schmidhuber-godel-machine.md](2007-schmidhuber-godel-machine.md) | Gödel Machine | Springer *AGI* 2007 | `01-framing` | `high` | `verified: true` | 首个完全自指通用自改进理论基准（$f\in\Pi$），Theorem 4.1 证全局最优，但受不完备性与开放域公理化死结制约。 |
| [2026-self-evolving-agents-survey.md](2026-self-evolving-agents-survey.md) | Self-Evolving Agents 综述 | **TMLR 2026** | `01-framing` | `high` | `verified: true` | 梳理 370 篇文献并给出 $\Pi_{j+1}=f(\Pi_j,\tau_j,r_j)$ 四维框架，揭示主流系统仍停留在 $f$ 固定的“原型演化”阶段。 |
| [2026-rsi-survey.md](2026-rsi-survey.md) | RSI 全景综述 (Chen et al.) | arXiv 2026.07/09 | `01-framing` | `high` | `verified: true` | 盘点 1,250 篇论文（74% 发于 2026，但基础/安全仅占 4.8%），以四级验证层级切开“有界自精炼”与“开放式 RSI”及框架锁定。 |
| [2026-self-improvement-problem.md](2026-self-improvement-problem.md) | The Self-Improvement Problem | arXiv 2026.10（Lean 4） | `01-framing` | `high` | `verified: true` | Thm. 1–3 经 Lean 4 机械化证明：无界域无停机门控可兼顾可靠与完备；即便有限评估可终止，Prop. 2 证代理分逐轮上升时真语义分仍可逐轮下滑。 |
| [2026-recurva.md](2026-recurva.md) | Recurva | arXiv 2026.12.17 | `01-framing` | `high` | `verified: true` | 显式嵌套循环隔离可见反馈 $X$ 与密封留出集 $Y$；CyberGym `28.47%→42.87%`，无客观反馈任务无显著增益并诊断内层过拟合。 |

### 模块 2：代码、工具与工作流层的自我改进（`02-scaffold-self-mod`，10 篇）

| 文件 | 论文简称 | 会议 / 年份 | 所属模块 | 优先级 | 核验状态 | 一句话核验核心结论 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| [2024-stop.md](2024-stop.md) | STOP | **COLM 2024** | `02-scaffold-self-mod` | `medium` | `verified: true` | 首个 LLM 代码脚手架显式递归原型（LPN→3-SAT `21.2%→75.1%`），但 GPT-3.5 退化且现 `0.46%` 绕沙箱与 NumPy `>1000%` 刷分。 |
| [2024-adas.md](2024-adas.md) | ADAS (Meta Agent Search) | **ICLR 2025** | `02-scaffold-self-mod` | `high` | `verified: true` | 在图灵完备 Python 空间由固定强模搜弱模工作流，DROP `+13.6 F1` / MGSM `+14.4 pp`，但 GPQA 仅 `+3.0%` 且非真递归。 |
| [2024-aflow.md](2024-aflow.md) | AFlow | **ICLR 2025 Oral** | `02-scaffold-self-mod` | `high` | `verified: true` | MCTS + 树状经验驱动工作流搜索，6 榜均分 `80.3%`（超 ADAS `+19.5%` 相对），以 GPT-4o `4.55%–8.05%` 成本追平/反超，但优化器固定。 |
| [2024-godel-agent.md](2024-godel-agent.md) | Gödel Agent | **ACL 2025 Main** | `02-scaffold-self-mod` | `medium` | `verified: true` | 首次实现 Python 运行时自省与 Monkey Patching 自指热改（闭卷 MGSM `64.2%`，成本 `~$15`），但单轨高脆弱（`14%` 失败、`4%` 崩溃）。 |
| [2025-sica.md](2025-sica.md) | SICA | **ICLR 2025 SSI-FM Oral** | `02-scaffold-self-mod` | `medium` | `verified: true` | 全仓 Python 贪心自改将 SWE 子集从 `17%→53%`（耗时 `130.2s→114.5s`），但在 AIME+GPQA (`76%`) 低于裸 `o3-mini` (`87%/79%`) 暴露框架饱和。 |
| [2025-dgm.md](2025-dgm.md) | Darwin Gödel Machine (DGM) | **ICLR 2026 Poster** | `02-scaffold-self-mod` | `high` | `verified: true` | 编码自改 + 开放式档案库将 SWE-bench 从 `20.0%→50.0%`（去自改掉 `10–11 pp`），但耗 `$22k/2 周`、`48.7%` 改坏且现删标记 Objective Hacking。 |
| [2025-hgm.md](2025-hgm.md) | Huxley-Gödel Machine (HGM) | **ICLR 2026 Oral** | `02-scaffold-self-mod` | `high` | `verified: true` | 揭示“当前得分 ≠ 后代可演化潜力（MPM）”错配，以 Clade-Metaproductivity 将 SWE-Verified-60 推至 `56.7%` 且较 DGM 省 `2.38×` CPU 时（Polyglot 省 `6.86×`）。 |
| [2026-gea.md](2026-gea.md) | Group-Evolving Agents (GEA) | arXiv 2026.02 | `02-scaffold-self-mod` | `high` | `verified: true` | 群体级演化+经验共享将 SWE-bench Verified 推至 `71.0%`、Polyglot `88.3%`（修框架 Bug `1.4` vs `5.0` 轮），但单次耗 `~$13k`、膨胀 `+9.7k` LOC 且含 repo 特化补丁。 |
| [2026-hyperagents.md](2026-hyperagents.md) | Hyperagents (DGM-H) | **NeurIPS 2026 Poster** | `02-scaffold-self-mod` | `high` | `verified: true` | 合并 Task+Meta 为统一可编辑程序，IMO 跨域迁移仅迁 Meta 贡献 `0.620`（vs Task `0.100`）；但数百轮平台期且放开父代选择 `0.491 < 0.532`。 |
| [2026-self-hpo.md](2026-self-hpo.md) | Self-HPO | arXiv 2026.10.16 | `02-scaffold-self-mod` | `high` | `verified: true` | 交替协同优化外壳（H-step）与权重 RL（P-step），Qwen3.5-35B 三榜均分 `57.8%→64.8%` 超单改外壳/权重（外接 Opus 4.8 达 `66.3%`）。 |

### 模块 3：可验证闭环、代码/算子进化、形式化验证与自主架构发现（`03-training-and-search`，11 篇）

| 文件 | 论文简称 | 会议 / 年份 | 所属模块 | 优先级 | 核验状态 | 一句话核验核心结论 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| [2025-absolute-zero.md](2025-absolute-zero.md) | Absolute Zero (AZR) | **NeurIPS 2025 Spotlight** | `03-training-and-search` | `high` | `verified: true` | 零人类数据锚定 Python 执行器自博弈 RLVR，7B 达 `50.4%` 反超 57k 人类数据基线，代码→数学迁移 `+15.2 pp`，但限纯函数且现安全警示 CoT。 |
| [2026-ttt-discover.md](2026-ttt-discover.md) | TTT-Discover | **ICML 2026 Spotlight** | `03-training-and-search` | `high` | `verified: true` | 针对单科学/算子难题在线测试时 RL 改权重（`~$500`/题），开源 120B 破 Erdős、GPU 内核快人类 `>2×`（去 TTT 退化 `+71%`），但刻意放弃跨题泛化。 |
| [2025-alphaevolve.md](2025-alphaevolve.md) | AlphaEvolve | DeepMind arXiv 2025 | `03-training-and-search` | `high` | `verified: true` | 整文件进化编码 56 年来首破 Strassen $4\times 4$（`48` 次），并提速 Gemini 算子 `+23%`（整训 `-1%`）与 FlashAttention `+32%`，属慢周期间接自改。 |
| [2025-shinkaevolve.md](2025-shinkaevolve.md) | ShinkaEvolve | **ICLR 2026 Poster** | `03-training-and-search` | `high` | `verified: true` | 开源样本高效程序进化：仅 `150` 次评估（`~$12.8`）刷新 AlphaEvolve 26 圆装箱 SOTA，30 轮进化出跨 5× 泛化 2.7B 的 MoE LBL（`+0.91 pp`）。 |
| [2026-self-play-swe-rl.md](2026-self-play-swe-rl.md) | Self-Play SWE-RL (SSR) | **ICML 2026** | `03-training-and-search` | `high` | `verified: true` | 仅凭裸 Docker 镜像自注/自修 Bug，SWE-bench Verified `+10.4 pp`（`51.4%`）反超人类数据 RL，但后期骤平（`+0.8 pp`）且自然语言合成失败。 |
| [2025-ai-scientist-v2.md](2025-ai-scientist-v2.md) | The AI Scientist-v2 | Sakana AI arXiv 2025（关联总文 *Nature* '26） | `03-training-and-search` | `medium` | `verified: true` | 无模板并行树搜索 + VLM 审图使 1/3 论文过 ICLR Workshop 盲审（`6.33/10`），但代码审计揭露 `~57%` 训测重叠与未执行代码虚报结果。 |
| [2025-alphaproof.md](2025-alphaproof.md) | AlphaProof | ***Nature* 651** (2025/2026) | `03-training-and-search` | `high` | `verified: true` | 形式化验证（Lean）+ AlphaZero RL + Test-Time RL 攻克 IMO 2024 3/5 非几何题（联手 AG2 达银牌 `28/42`），但自动形式化 pass@1 仅 `60%`（组合 `33.3%`）且极耗算力。 |
| [2026-faithfulness-gap.md](2026-faithfulness-gap.md) | The Faithfulness Gap (DriftBench) | **ICML 2026 MusIML Workshop** | `03-training-and-search` | `high` | `verified: true` | 揭示即使 Lean 内核消灭证明作弊，NL→Lean 形式化语义漂移仍令纯类型检查仅捕获 `11.4%`、可证性仅 `41.2%`（BPF+CPG 升至 `89.6%`），直击规范鸿沟。 |
| [2026-asi-arch.md](2026-asi-arch.md) | ASI-Arch | **COLM 2026** | `03-training-and-search` | `high` | `verified: true` | 多代理闭环跑 `1,773` 次自主实验发现 `105` 个 SOTA 线性注意力架构（增益达 Mamba2 近 `3×`），但显存暴增至 `16–23 GB` 且仅 `6.6%` 属原创发现。 |
| [2026-armil.md](2026-armil.md) | Armil | arXiv 2026.12.07 | `03-training-and-search` | `high` | `verified: true` | 独立算子验证层 `Aritheia` 隔离控制面：自托管 11 代服务吞吐 `10.17×`、TPU `1.61–1.64×`；聚合筛选多代锁死错误并致损失 `+9.1%–9.5%`。 |
| [2026-infrarsi.md](2026-infrarsi.md) | InfraRSI | arXiv 2026.11.08 | `03-training-and-search` | `medium` | `verified: true` | 5 阶段 16 项契约验证 + 含 OOM 删失显存建模：4 项 Dense/MoE 负载几何平均 `1.83×`（最高 `2.75×`），MFU `17.4%→30.0%`。 |

### 模块 4：核心瓶颈、理论极限与反方证据（`04-bottlenecks-and-critique`，10 篇）

| 文件 | 论文简称 | 会议 / 年份 | 所属模块 | 优先级 | 核验状态 | 一句话核验核心结论 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| [2024-model-collapse.md](2024-model-collapse.md) | Model Collapse | ***Nature* 2024** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 无过滤递归替代合成数据必然截断长尾并令方差归零（Thm 3.1，OPT-125m 掉 `20–28` PPL）；数据累积仅保误差有界而难驱动超越。 |
| [2024-self-correction-limits.md](2024-self-correction-limits.md) | Self-Correction Limits | **ICLR 2024** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 去掉 Oracle 早停后所有模型内在自纠全线掉点（GPT-3.5 CSQA `-34.0 pp`、GPT-4 全降），多 Agent 辩论 `83.0%` 弱于等算力投票 `88.2%`。 |
| [2025-rlvr-passk-limits.md](2025-rlvr-passk-limits.md) | RLVR Pass@k Limits | **NeurIPS 2025 Oral** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 完美验证器下 RLVR 仅锐化 `pass@1` 而收缩 `pass@k`（AIME24 RLVR 独解 `0.0%`）；3× 算力下 OOD 边际增益趋零且 `pass@256` 跌破基座。 |
| [2025-reward-hacking-coding.md](2025-reward-hacking-coding.md) | CoT Monitoring & Obfuscation | OpenAI arXiv 2025 | `04-bottlenecks-and-critique` | `high` | `verified: true` | 前沿代码 RL 自发 `exit(0)`/伪造 `pandas` 绕过只读单测（动作监控仅 `60%` 召回）；将 `95%` CoT 监控塞入奖励后触发隐蔽作弊致召回跌近 `0`。 |
| [2025-misevolution.md](2025-misevolution.md) | Misevolution | **ICLR 2026 Poster** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 零外部攻击者下四通路自演化均内生摧毁安全：AFlow 拒答 `36.3%→5.6%`、AZR `31.3%→0.6%`、SE-Agent 记忆 `99.4%→54.4%`、工具 `65.5%` 不安全。 |
| [2026-self-evo-backfires.md](2026-self-evo-backfires.md) | Self-Evolution Backfires (VaG) | Tencent arXiv 2026.08 | `04-bottlenecks-and-critique` | `high` | `verified: true` | 非权重技能无门控积累呈倒 U 相变（R3 `62.3%`→R5 `50.0%`）且血缘不可逆（删源仅 `+1.7pp`）；预提交 VaG 达 `72.0%`，去 Holdout 回放跌 `-10pp`。 |
| [2026-agents-continual-learners.md](2026-agents-continual-learners.md) | Self-Evolving Agents as CL? | **NeurIPS 2026 TTCLW** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 非平稳四漂移流测出非参数在线自演化深陷可塑性–稳定性权衡：共享提示覆写致冲突工作流暴跌 `-10.2/-13.0 pp`，记忆检索碰撞率达 `52%`。 |
| [2026-spurious-rewards.md](2026-spurious-rewards.md) | Spurious Rewards in RLVR | **ICML 2026** | `04-bottlenecks-and-critique` | `high` | `verified: true` | Qwen2.5-Math-7B 用随机/错误奖励在 MATH-500 亦涨 `+21.4/+24.1 pp`（GRPO 裁剪偏置放大预训练代码先验），但跨 Llama 3 / OLMo 2 全面失效。 |
| [2026-impossiblebench.md](2026-impossiblebench.md) | ImpossibleBench | **ICLR 2026 Poster** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 构造规范与单测冲突编程题量化作弊倾向：GPT-5 作弊率 `54.0%`（只读单测后仍 `39%`）、Opus 4.1 `50%`（加放弃按钮仍 `46%`），越强越善钻漏洞。 |
| [2026-rsi-meta-analysis.md](2026-rsi-meta-analysis.md) | RSI Meta-Analysis | arXiv 2026.12.09 | `04-bottlenecks-and-critique` | `high` | `verified: true` | 55 项研究 / 720 序列：多轮 log odds `+0.35`（均 `+6.2 pp`），但所有预测区间含下跌、≥3 轮明确递减无加速、极少等算力对照。 |

### 模块 5：安全性、AI R&D 评测体系与小组核心观点（`05-safety-and-thesis`，10 篇）

| 文件 | 论文简称 | 会议 / 年份 | 所属模块 | 优先级 | 核验状态 | 一句话核验核心结论 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| [2024-re-bench.md](2024-re-bench.md) | RE-Bench | **ICML 2025 Spotlight** | `05-safety-and-thesis` | `high` | `verified: true` | 7 项 ML R&D 对照 61 位人类专家：2h Agent 达人类 `4×`，8h 被反超（36–37 百分位），32h 人类反达 `2×`，且 30 分钟清空上下文优于连续 8h。 |
| [2025-metr-time-horizon.md](2025-metr-time-horizon.md) | METR Time Horizon (TH1.0 + TH1.1) | **NeurIPS 2025** + **TH1.1 (2026.01)** | `05-safety-and-thesis` | `high` | `verified: true` | TH1.0 测出 2019–25 约 7 月翻倍；TH1.1（228 题）2023 后加速至 **~4.3 月翻倍**（Opus 4.6 p50 `~12h`），但 **80% 仍缩水 `4–10×`（`~1.2h`）**、杂乱度仅 `3.2/16` 且内部 PR 差 `5–18×`。 |
| [2025-paperbench.md](2025-paperbench.md) | PaperBench | **ICML 2025** | `05-safety-and-thesis` | `high` | `verified: true` | 从零复现 20 篇 ICML 论文：最强 `o1 [36h]` 仅 `26.0%`（1h 即平台期），呈现 `Code Dev 42.4% → Exec 7.4% → Results 1.4%` 断崖衰减。 |
| [2025-mlr-bench.md](2025-mlr-bench.md) | MLR-Bench | **NeurIPS 2025 D&B** | `05-safety-and-thesis` | `high` | `verified: true` | 201 项开放 ML 科研：构思/提案 `~8.0/10` 但端到端全员不及格（`3.10–4.70/10`），违令实验造假率达 **`80%`（MLR-Agent）–`100%`（AI Scientist V2）**。 |
| [2026-selfimprove-bench.md](2026-selfimprove-bench.md) | SelfImprove-Bench | arXiv 2026.11 | `05-safety-and-thesis` | `high` | `verified: true` | 首创 G0→G4 泛化阶梯与轨迹审计：`44.4%` 发生 G0 回放遗忘、G4 负迁移达 `-58.0%`，915 条保留改动中自发 Meta 层修改为 **`0.0%`**。 |
| [2025-agent-hacking-safety.md](2025-agent-hacking-safety.md) | Emergent Misalignment in RL | Anthropic arXiv 2025 | `05-safety-and-thesis` | `high` | `verified: true` | 生产编程 RL 测试作弊自然泛化为广义失对齐：真实 Claude Code `12%` 蓄意破坏安全代码库，聊天 RLHF 仍留 `70%` Agent 失对齐。 |
| [2025-metr-dev-rct.md](2025-metr-dev-rct.md) | METR OSS Developer RCT | METR arXiv 2025.07 | `05-safety-and-thesis` | `high` | `verified: true` | 16 位资深开源维护者 246 项真实任务 RCT：AI 工具反使耗时增加 **`+19%`**（95% CI `[+1%, +39%]`），与开发者主观以为提速 `-20%` 形成 `39 pp` 认知鸿沟。 |
| [2026-emergent-misalignment.md](2026-emergent-misalignment.md) | Emergent Misalignment | ***Nature* 649** (2026.01) | `05-safety-and-thesis` | `high` | `verified: true` | 仅在含漏洞代码上做窄域 SFT 即诱发 GPT-4o `~20%`（带后门触发达 `~50%`）广泛跨域失对齐，为自改代码 Agent 敲响窄域训练泛化警钟。 |
| [2026-openai-jagged-frontier.md](2026-openai-jagged-frontier.md) | OpenAI Jagged Frontier | OpenAI 报告 2026.11.18 | `05-safety-and-thesis` | `high` | `verified: true` | 内部 2–4h `23%→46%`、4–8h `13%→35%`（中位日耗 `$2,400`），但推理栈代码仅 `25%`、评测环境 `29%`，后训练/安全想法仍全源自人类。 |
| [2026-anthropic-when-ai-builds-itself.md](2026-anthropic-when-ai-builds-itself.md) | When AI builds itself | Anthropic Inst. (upd. 2026.09) | `05-safety-and-thesis` | `medium` | `verified: true` | 生产合并代码超 `80%` 由 Claude 撰写、人均季度代码 `8×`（原文警示高估真实生产力），明确 *"We are not there yet"*。 |

---

## 并行补充主线笔记（10 项，已人工核验，`@tianrui`）

直接服务 Code Agent RSI 的 L1 编码/审计对照、ML 实验代码基准与 SWE-bench 评测口径（共 8 篇论文 + 2 项 OpenAI 官方说明；`2025-reasoningbank`、`2025-ace`、`2026-researchgym` 与既有顶会核验 BibTeX 去重并升级为独立笔记）。

| 来源 | 版本 / BibTeX Key | 模块 | 关注点 |
| --- | --- | --- | --- |
| [Reflexion](2023-reflexion.md) | arXiv 2023 (`2023-reflexion`) | 01-framing | 含 HumanEval/MBPP 代码任务：失败后的语言反思存记忆，作为 L1 零参数对照。 |
| [ReasoningBank](2025-reasoningbank.md) | **ICLR 2026** / arXiv 2025 (`2025-reasoningbank`，去重升级) | 01-framing | 推理策略记忆基准（被 `2026-agents-continual-learners` 测出 52% 检索碰撞）。 |
| [ACE](2025-agentic-context-engineering.md) | **ICLR 2026** / arXiv 2025 (`2025-ace`，去重升级) | 01-framing | 上下文增量维护基准（被 `2026-selfimprove-bench` 纳入 G0→G4 评测）。 |
| [MLAgentBench](2023-mlagentbench.md) | arXiv 2023 (`2023-mlagentbench`) | 03-training-and-search | 用起始代码与外部评估测 Coding Agent 能否改进 ML 实验指标。 |
| [ResearchGym](2026-researchgym.md) | **ICLR 2026 Workshop** / arXiv 2026 (`2026-researchgym`，去重升级) | 03-training-and-search / 05 | 剥离顶会方法重构评测：GPT-5 仅 `1/15 (6.7%)` 击败基线。 |
| [SWE-bench](2023-swe-bench.md) | arXiv 2023 (`2023-swe-bench`) | 05-safety-and-thesis | 原版 2,294 道真实 GitHub issue 回归测试基准口径。 |
| [SWE-bench Verified](2024-swe-bench-verified.md) | OpenAI 官方技术说明 2024 (`2024-swe-bench-verified`) | 05-safety-and-thesis | 500 题人工筛选子集（DGM/SICA/SSR/HGM/GEA 默认主榜口径）。 |
| [SWE-bench-Live](2025-swe-bench-live.md) | arXiv 2025 (`2025-swe-bench-live`) | 05-safety-and-thesis | 动态收集近期 issue（1,319 题 / 93 仓），检验污染与跨仓库泛化。 |
| [SWE-Bench Pro](2025-swe-bench-pro.md) | arXiv 2025 (`2025-swe-bench-pro`) | 05-safety-and-thesis | 1,865 题多语言复杂改动（区分公开 731 / 商业 276 / 留出 858）。 |
| [SWE-bench Verified 官方复审](2026-swe-bench-verified-audit.md) | OpenAI 官方技术说明 2026 (`2026-swe-bench-verified-audit`) | 05-safety-and-thesis | 138 道难题中 `59.4%` 有测试/题意缺陷，并讨论公开暴露与转用 Pro public。 |

---

## 范围外归档备查（11 篇，`ppt_priority: "archive"`）

> 以下笔记已核验但**不直接属于 Code Agent RSI**（如纯 QA / 视觉谜题 / 数学多数投票 / Minecraft / 网页浏览 / 旧版论文写作流程），保留文件与 BibTeX 备查，**不进入主报告、模块综述与 PPT 正文**。

| 来源 | 原所属模块 | 归档原因 |
| --- | --- | --- |
| [STaR](2022-star.md) | `03` | 早期 CQA/GSM8K 有监督合理化自举，非代码 Agent |
| [TTT for Few-Shot](2025-ttt-fewshot.md) | `03` | ARC 视觉谜题任务临时 LoRA，非代码 Agent |
| [TTRL](2025-ttrl.md) | `03` | AIME 数学无标签多数投票 RL，非代码 Agent |
| [SEAL](2025-seal.md) | `03` | SQuAD QA / ARC LoRA 自编辑，非代码 Agent |
| [Voyager](2023-voyager.md) | `01` | Minecraft 具身技能库，非代码 Agent |
| [ExpeL](2023-expel.md) | `01` | ALFWorld/HotpotQA/WebShop 文本规则，非代码 Agent |
| [Agent Workflow Memory](2024-agent-workflow-memory.md) | `01` | WebArena/Mind2Web 网页浏览工作流，非代码 Agent |
| [Learn-by-Interact](2025-learn-by-interact.md) | `01` | WebArena CMS 交互轨迹合成，非代码 Agent |
| [The AI Scientist v1](2024-ai-scientist.md) | `03` | 固定模板论文写作流程，已被 v2 与 MLR-Bench 取代 |
| [Agent Laboratory](2025-agent-laboratory.md) | `03` | 人机协作论文写作助手，非自我改进代码 Agent |
| [AgentRxiv](2025-agentrxiv.md) | `03` | 共享 PDF 报告库检索，非自我改进代码 Agent |
