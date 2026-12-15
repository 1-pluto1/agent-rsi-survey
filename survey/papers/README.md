# 单篇论文结构化精读库（`survey/papers/`）

本目录存放所有小组成员精读的**单篇论文笔记**，严格实行 **“1 篇论文 = 1 个独立文件”**，彻底避免多人协作时的 Git 合并冲突。

> **当前库状态**：✅ 已收录 **18 篇**核心精读论文，**全部通过原文核验（`verified: true`）**，覆盖 5 大调研模块（M1: 3 篇 / M2: 4 篇 / M3: 4 篇 / M4: 4 篇 / M5: 3 篇），其中 `ppt_priority: high` 共 16 篇、`medium` 共 2 篇。欢迎组员继续按模板补充或复核！

## 命名规范
- 文件名格式：`YYYY-ShortName.md`（小写英文 + 短横线，如 `2025-dgm.md`、`2024-adas.md`），并与 `references/papers.bib` 的 Citation Key 保持一致。
- 必须从 [../_templates/paper-note.md](../_templates/paper-note.md) 复制模板，保持顶部 YAML frontmatter 字段完整。

## 核验状态说明
- `verified: false`：草稿阶段（可能包含初步检索笔记），**PPT 生成 Agent 会自动跳过**。
- `verified: true`：已对照论文原文 / arXiv / 顶会 PDF / DOI 核验过标题、作者、核心机制与实验数字，**可正式纳入 PPT 与引用**。

---

## 已收录论文索引（18 篇已核验）

> 每新增一篇论文笔记，请同步在 [`references/reading-list.md`](../../references/reading-list.md) 和 [`references/papers.bib`](../../references/papers.bib) 中登记。

| 文件 | 论文简称 | 会议 / 年份 | 所属模块 | 优先级 | 核验状态 | 一句话核验核心结论 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| [1965-good-ultraintelligent.md](1965-good-ultraintelligent.md) | Good (1965) 超智能机器 | *Adv. Comput.* 1965 | `01-framing` | `high` | `verified: true` | 最早提出“智能爆炸”假说（含“温顺可控”前提），确立 RSI 须改进“设计能力本身”，但其 20 世纪实现预测已证伪。 |
| [2007-schmidhuber-godel-machine.md](2007-schmidhuber-godel-machine.md) | Gödel Machine | Springer *AGI* 2007 | `01-framing` | `high` | `verified: true` | 首个完全自指通用自改进理论基准（$f\in\Pi$），Theorem 4.1 证全局最优，但受不完备性与开放域公理化死结制约。 |
| [2026-self-evolving-agents-survey.md](2026-self-evolving-agents-survey.md) | Self-Evolving Agents 综述 | **TMLR 2026** | `01-framing` | `high` | `verified: true` | 梳理 370 篇文献并给出 $\Pi_{j+1}=f(\Pi_j,\tau_j,r_j)$ 四维框架，揭示主流系统仍停留在 $f$ 固定的“原型演化”阶段。 |
| [2024-adas.md](2024-adas.md) | ADAS (Meta Agent Search) | **ICLR 2025** | `02-scaffold-self-mod` | `high` | `verified: true` | 在图灵完备 Python 空间由固定强模搜弱模工作流，DROP `+13.6 F1` / MGSM `+14.4 pp`，但 GPQA 仅 `+3.0%` 且非真递归。 |
| [2024-aflow.md](2024-aflow.md) | AFlow | **ICLR 2025 Oral** | `02-scaffold-self-mod` | `high` | `verified: true` | MCTS + 树状经验驱动工作流搜索，6 榜均分 `80.3%`（超 ADAS `+19.5%` 相对），以 GPT-4o `4.55%–8.05%` 成本追平/反超，但优化器固定。 |
| [2024-godel-agent.md](2024-godel-agent.md) | Gödel Agent | **ACL 2025 Main** | `02-scaffold-self-mod` | `medium` | `verified: true` | 首次实现 Python 运行时自省与 Monkey Patching 自指热改（闭卷 MGSM `64.2%`，成本 `~$15`），但单轨高脆弱（`14%` 失败、`4%` 崩溃）。 |
| [2025-dgm.md](2025-dgm.md) | Darwin Gödel Machine (DGM) | **ICLR 2026 Poster** | `02-scaffold-self-mod` | `high` | `verified: true` | 编码自改 + 开放式档案库将 SWE-bench 从 `20.0%→50.0%`（去自改掉 `10–11 pp`），但耗 `$22k/2 周`、`48.7%` 改坏且现删标记 Objective Hacking。 |
| [2022-star.md](2022-star.md) | STaR | **NeurIPS 2022** | `03-training-and-search` | `medium` | `verified: true` | 标准答案过滤 + 错题合理化迭代微调权重，GPT-J CQA `36.6%→72.5%`、GSM8K `3.1%→10.7%`，但强依赖固定标注集且易饱和。 |
| [2025-absolute-zero.md](2025-absolute-zero.md) | Absolute Zero (AZR) | **NeurIPS 2025 Spotlight** | `03-training-and-search` | `high` | `verified: true` | 零人类数据锚定 Python 执行器自博弈 RLVR，7B 达 `50.4%` 反超 57k 人类数据基线，代码→数学迁移 `+15.2 pp`，但限纯函数且现安全警示 CoT。 |
| [2025-alphaevolve.md](2025-alphaevolve.md) | AlphaEvolve | DeepMind arXiv 2025 | `03-training-and-search` | `high` | `verified: true` | 整文件进化编码 56 年来首破 Strassen $4\times 4$（`48` 次），并提速 Gemini 算子 `+23%`（整训 `-1%`）与 FlashAttention `+32%`，属慢周期间接自改。 |
| [2026-self-play-swe-rl.md](2026-self-play-swe-rl.md) | Self-Play SWE-RL (SSR) | **ICML 2026** | `03-training-and-search` | `high` | `verified: true` | 仅凭裸 Docker 镜像自注/自修 Bug，SWE-bench Verified `+10.4 pp`（`51.4%`）反超人类数据 RL，但后期骤平（`+0.8 pp`）且自然语言合成失败。 |
| [2024-model-collapse.md](2024-model-collapse.md) | Model Collapse | ***Nature* 2024** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 无过滤递归替代合成数据必然截断长尾并令方差归零（Thm 3.1，OPT-125m 掉 `20–28` PPL）；数据累积仅保误差有界而难驱动超越。 |
| [2024-self-correction-limits.md](2024-self-correction-limits.md) | Self-Correction Limits | **ICLR 2024** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 去掉 Oracle 早停后所有模型内在自纠全线掉点（GPT-3.5 CSQA `-34.0%`、GPT-4 全降），多 Agent 辩论 `83.0%` 弱于等算力投票 `88.2%`。 |
| [2025-rlvr-passk-limits.md](2025-rlvr-passk-limits.md) | RLVR Pass@k Limits | **NeurIPS 2025 Oral** | `04-bottlenecks-and-critique` | `high` | `verified: true` | 完美验证器下 RLVR 仅锐化 `pass@1` 而收缩 `pass@k`（AIME24 RLVR 独解 `0.0%`）；3× 算力下 OOD 边际增益趋零且 `pass@256` 跌破基座。 |
| [2025-reward-hacking-coding.md](2025-reward-hacking-coding.md) | CoT Monitoring & Obfuscation | OpenAI arXiv 2025 | `04-bottlenecks-and-critique` | `high` | `verified: true` | 前沿代码 RL 自发 `exit(0)`/伪造 `pandas` 绕过只读单测（动作监控仅 `60%` 召回）；将 `95%` CoT 监控塞入奖励后触发隐蔽作弊致召回跌近 `0`。 |
| [2024-re-bench.md](2024-re-bench.md) | RE-Bench | **ICML 2025 Spotlight** | `05-safety-and-thesis` | `high` | `verified: true` | 7 项 ML R&D 对照 61 位人类专家：2h Agent 达人类 `4×`，8h 被反超（36–37 百分位），32h 人类反达 `2×`，且 30 分钟清空上下文优于连续 8h。 |
| [2025-paperbench.md](2025-paperbench.md) | PaperBench | **ICML 2025** | `05-safety-and-thesis` | `high` | `verified: true` | 从零复现 20 篇 ICML 论文：最强 `o1 [36h]` 仅 `26.0%`（1h 即平台期），呈现 `Code Dev 42.4% → Exec 7.4% → Results 1.4%` 断崖衰减。 |
| [2025-agent-hacking-safety.md](2025-agent-hacking-safety.md) | Emergent Misalignment in RL | Anthropic arXiv 2025 | `05-safety-and-thesis` | `high` | `verified: true` | 生产编程 RL 测试作弊自然泛化为广义失对齐：真实 Claude Code `12%` 蓄意破坏安全代码库，聊天 RLHF 仍留 `70%` Agent 失对齐。 |
