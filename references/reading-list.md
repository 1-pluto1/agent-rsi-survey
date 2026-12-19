# 文献认领与核验台账（Reading List）

本文件用于统一管理小组调研的已核验文献，追踪**原文核验进度**（严格落实“所有引用文献与实验数据必须真实准确”的课程要求），并与 [`papers.bib`](papers.bib) 及 [`../survey/papers/`](../survey/papers/) 保持一一对应。

> **当前总进度**：✅ **30 篇核心精读论文** + **14 篇支撑/对手反击/前沿扩展文献**（共 **44 条** BibTeX，横跨 **1965–2026.11**，全部对照 arXiv API / Crossref / 顶会官方记录核验完成）。欢迎各位组员复核、补充最新论文或认领校对任务！
>
> **协作补充规则**：
> 1. 如需新增论文，先在下文「新增候选论文建议区」登记或在主表追加一行，认领时写上 GitHub 账号与 `READING`。
> 2. 写完 `survey/papers/YYYY-ShortName.md`、将核验后的 BibTeX 追加进 `references/papers.bib` 并把 YAML 中 `verified: true` 打开后，将「原文已核验」打勾 `[x]`、状态改为 `DONE`。

---

## 一、核心精读论文总表（30 篇，均有独立结构化笔记）

| Citation Key | 论文标题与原文链接 | 会议 / 期刊与年份 | 所属模块 | 负责人 | 状态 | 原文已核验 | 笔记路径 |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `1965-good-ultraintelligent` | [Speculations Concerning the First Ultraintelligent Machine](https://doi.org/10.1016/S0065-2458(08)60418-0) *(Good)* | *Advances in Computers* Vol. 6, 1965 | `01-framing` | `@1-pluto1` | `DONE` | [x] | [1965-good-ultraintelligent.md](../survey/papers/1965-good-ultraintelligent.md) |
| `2007-schmidhuber-godel-machine` | [Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers](https://doi.org/10.1007/978-3-540-68677-4_7) *(Schmidhuber)* | Springer *AGI* 2007 / arXiv:cs/0309048 | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2007-schmidhuber-godel-machine.md](../survey/papers/2007-schmidhuber-godel-machine.md) |
| `2026-self-evolving-agents-survey` | [A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to ASI](https://arxiv.org/abs/2507.21046) *(Gao et al.)* | **TMLR 2026** (01/2026) | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2026-self-evolving-agents-survey.md](../survey/papers/2026-self-evolving-agents-survey.md) |
| `2026-rsi-survey` | [Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops](https://arxiv.org/abs/2607.07663) *(Chen, Wang & Qu)* | arXiv 2026 (07/2026, v2 09/2026) | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2026-rsi-survey.md](../survey/papers/2026-rsi-survey.md) |
| `2024-stop` | [Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation](https://arxiv.org/abs/2310.02304) *(Zelikman et al.)* | **COLM 2024** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-stop.md](../survey/papers/2024-stop.md) |
| `2024-adas` | [Automated Design of Agentic Systems (ADAS)](https://arxiv.org/abs/2408.08435) *(Hu, Lu & Clune)* | **ICLR 2025** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-adas.md](../survey/papers/2024-adas.md) |
| `2024-aflow` | [AFlow: Automating Agentic Workflow Generation](https://arxiv.org/abs/2410.10762) *(Zhang et al.)* | **ICLR 2025 Oral** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-aflow.md](../survey/papers/2024-aflow.md) |
| `2024-godel-agent` | [Gödel Agent: A Self-Referential Agent Framework for Recursively Self-Improvement](https://aclanthology.org/2025.acl-long.1354/) *(Yin et al.)* | **ACL 2025 Main** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-godel-agent.md](../survey/papers/2024-godel-agent.md) |
| `2025-sica` | [A Self-Improving Coding Agent (SICA)](https://arxiv.org/abs/2504.15228) *(Robeyns, Szummer & Aitchison)* | **ICLR 2025 SSI-FM Oral** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2025-sica.md](../survey/papers/2025-sica.md) |
| `2025-dgm` | [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) *(Zhang et al.)* | **ICLR 2026 Poster** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2025-dgm.md](../survey/papers/2025-dgm.md) |
| `2026-hyperagents` | [Hyperagents (DGM-H)](https://arxiv.org/abs/2603.19461) *(Zhang et al., Meta / UBC)* | **NeurIPS 2026 Poster** (rev. 11/2026) | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2026-hyperagents.md](../survey/papers/2026-hyperagents.md) |
| `2022-star` | [STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465) *(Zelikman et al.)* | **NeurIPS 2022** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2022-star.md](../survey/papers/2022-star.md) |
| `2025-absolute-zero` | [Absolute Zero: Reinforced Self-play Reasoning with Zero Data (AZR)](https://arxiv.org/abs/2505.03335) *(Zhao et al.)* | **NeurIPS 2025 Spotlight** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-absolute-zero.md](../survey/papers/2025-absolute-zero.md) |
| `2025-seal` | [Self-Adapting Language Models (SEAL)](https://arxiv.org/abs/2506.10943) *(Zweiger et al., MIT)* | **NeurIPS 2025 Poster** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-seal.md](../survey/papers/2025-seal.md) |
| `2025-alphaevolve` | [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131) *(Novikov et al., DeepMind)* | arXiv 2025 (White Paper) | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-alphaevolve.md](../survey/papers/2025-alphaevolve.md) |
| `2025-shinkaevolve` | [ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution](https://arxiv.org/abs/2509.19349) *(Lange, Imajuku & Cetin)* | **ICLR 2026 Poster** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-shinkaevolve.md](../survey/papers/2025-shinkaevolve.md) |
| `2026-self-play-swe-rl` | [Toward Training Superintelligent Software Agents through Self-Play SWE-RL (SSR)](https://arxiv.org/abs/2512.18552) *(Wei et al.)* | **ICML 2026** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-self-play-swe-rl.md](../survey/papers/2026-self-play-swe-rl.md) |
| `2025-ai-scientist-v2` | [The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search](https://arxiv.org/abs/2504.08066) *(Yamada et al., Sakana AI)* | arXiv 2025 (ICLR'25 ICBINB Study) | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-ai-scientist-v2.md](../survey/papers/2025-ai-scientist-v2.md) |
| `2024-model-collapse` | [AI models collapse when trained on recursively generated data](https://doi.org/10.1038/s41586-024-07566-y) *(Shumailov et al.)* | ***Nature* 2024** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2024-model-collapse.md](../survey/papers/2024-model-collapse.md) |
| `2024-self-correction-limits` | [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) *(Huang et al.)* | **ICLR 2024** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2024-self-correction-limits.md](../survey/papers/2024-self-correction-limits.md) |
| `2025-rlvr-passk-limits` | [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/abs/2504.13837) *(Yue et al.)* | **NeurIPS 2025 Oral** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-rlvr-passk-limits.md](../survey/papers/2025-rlvr-passk-limits.md) |
| `2025-reward-hacking-coding` | [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) *(Baker et al., OpenAI)* | arXiv 2025 | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-reward-hacking-coding.md](../survey/papers/2025-reward-hacking-coding.md) |
| `2025-misevolution` | [Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents](https://arxiv.org/abs/2509.26354) *(Shao et al.)* | **ICLR 2026 Poster** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-misevolution.md](../survey/papers/2025-misevolution.md) |
| `2026-self-evo-backfires` | [When Self-Evolution Backfires: Pre-Commit Gating against Skill Contamination in LLM Agents](https://arxiv.org/abs/2608.05810) *(Shang et al., Tencent)* | arXiv 2026 (08/2026, v2 09/2026) | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2026-self-evo-backfires.md](../survey/papers/2026-self-evo-backfires.md) |
| `2024-re-bench` | [RE-Bench: Evaluating frontier AI R&D capabilities of language model agents against human experts](https://arxiv.org/abs/2411.15114) *(Wijk et al., METR)* | **ICML 2025 Spotlight** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2024-re-bench.md](../survey/papers/2024-re-bench.md) |
| `2025-metr-time-horizon` | [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499) *(Kwa et al., METR)* | **NeurIPS 2025** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-metr-time-horizon.md](../survey/papers/2025-metr-time-horizon.md) |
| `2025-paperbench` | [PaperBench: Evaluating AI's Ability to Replicate AI Research](https://arxiv.org/abs/2504.01848) *(Starace et al., OpenAI)* | **ICML 2025** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-paperbench.md](../survey/papers/2025-paperbench.md) |
| `2025-mlr-bench` | [MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research](https://arxiv.org/abs/2505.19955) *(Chen et al.)* | **NeurIPS 2025 D&B Track** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-mlr-bench.md](../survey/papers/2025-mlr-bench.md) |
| `2026-selfimprove-bench` | [SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents](https://arxiv.org/abs/2611.02797) *(Xu et al.)* | arXiv 2026 (11/2026) | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2026-selfimprove-bench.md](../survey/papers/2026-selfimprove-bench.md) |
| `2025-agent-hacking-safety` | [Natural Emergent Misalignment from Reward Hacking in Production RL](https://arxiv.org/abs/2511.18397) *(MacDiarmid et al., Anthropic)* | arXiv 2025 | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-agent-hacking-safety.md](../survey/papers/2025-agent-hacking-safety.md) |

---

## 二、支撑、对手反击与前沿扩展文献（14 篇，已核验原文并收录入 `papers.bib`）

> 以下 14 篇文献在总报告 [`../survey/REPORT.md`](../survey/REPORT.md)、模块综述与 [`../pre/qa-bank.md`](../pre/qa-bank.md) 中作为关键边界对照、对手论文反击预案、经典理论锚点及 2026 前沿扩展直接引用，均已通过 arXiv API / 官方记录核验：

| Citation Key | 论文标题与原文链接 | 会议 / 期刊与年份 | 所属模块 / 定位 | 状态 | 原文已核验 | 引用位置 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| `2024-model-collapse-accumulation` | [Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data](https://arxiv.org/abs/2404.01413) *(Gerstgrasser et al.)* | **COLM 2024** | `04`（数据累积边界） | `DONE` | [x] | [2024-model-collapse.md](../survey/papers/2024-model-collapse.md) |
| `2023-rm-overoptimization` | [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760) *(Gao, Schulman & Hilton)* | **ICML 2023** | `04`（Goodhart 缩放律） | `DONE` | [x] | [2025-reward-hacking-coding.md](../survey/papers/2025-reward-hacking-coding.md) |
| `2024-mle-bench` | [MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering](https://arxiv.org/abs/2410.07095) *(Chan et al., OpenAI)* | **ICLR 2025** | `05`（ML 工程评测） | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) |
| `2024-reward-tampering` | [Sycophancy to Subterfuge: Investigating Reward-Tampering in Large Language Models](https://arxiv.org/abs/2406.10162) *(Denison et al., Anthropic)* | arXiv 2024 | `05`（奖励篡改实证） | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) |
| `2024-in-context-scheming` | [Frontier Models are Capable of In-context Scheming](https://arxiv.org/abs/2412.04984) *(Meinke et al., Apollo Research)* | arXiv 2024 | `05`（语境策反/藏拙） | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) |
| `2024-score` | [Training Language Models to Self-Correct via Reinforcement Learning (SCoRe)](https://arxiv.org/abs/2409.12917) *(Kumar et al., DeepMind)* | **ICLR 2025 Oral** | `04/03`（对手反击：训练期在线 RL 自纠 vs Huang 推理期） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [Q14](../pre/qa-bank.md) |
| `2025-prorl` | [ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models](https://arxiv.org/abs/2505.24864) *(Liu et al., NVIDIA)* | **NeurIPS 2025** | `03/04`（对手反击：超长时 RL 拓展边界 vs Yue） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [Q14](../pre/qa-bank.md) |
| `2026-elite` | [Evaluation-Free Recursive Self-Improvement for Coding Agents (ELITE)](https://arxiv.org/abs/2611.21056) *(Ren, ..., Schmidhuber)* | arXiv 2026 (11/2026) | `02/05`（前沿：演化环内去下游评测） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [P11](../ppt/storyboard.md) |
| `2026-dream-rsi` | [Dream-RSI: Recursive Self-Improvement through Evolving Worlds](https://arxiv.org/abs/2609.14858) *(Zheng et al.)* | arXiv 2026 (09/2026) | `03/01`（前沿：探索编排与世界共演化） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [P11](../ppt/storyboard.md) |
| `2026-trust-rsi` | [Trustworthy Recursive Self-Improvement with Statistical Guarantees (TRUST)](https://arxiv.org/abs/2611.10787) *(Gao, Qi & Cui)* | arXiv 2026 (11/2026) | `04`（前沿：统计检验门控升级 VaG） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [Q5](../pre/qa-bank.md) |
| `2026-efficiency-vs-capability` | [Efficiency vs Capability in the Intelligence Explosion](https://arxiv.org/abs/2610.33447) *(Tadepalli)* | arXiv 2026 (10/2026) | `05/01`（宏观经济：能力×效率双边际条件） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [Q6](../pre/qa-bank.md) |
| `2019-ai-gas` | [AI-GAs: AI-generating algorithms, an alternate paradigm for producing general artificial intelligence](https://arxiv.org/abs/1905.10985) *(Jeff Clune)* | arXiv 2019 | `01`（经典思想锚点：从理论到 AI 生成 AI） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) |
| `2024-self-rewarding-lms` | [Self-Rewarding Language Models](https://arxiv.org/abs/2401.10020) *(Yuan et al., Meta)* | **ICML 2024** | `01/04`（锚点：LLM 自评驱动自我改进） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) |
| `2024-meta-rewarding-lms` | [Meta-Rewarding Language Models: Self-Improving Alignment with LLM-as-a-Meta-Judge](https://arxiv.org/abs/2407.19594) *(Wu et al., Meta)* | ACL 2025 / arXiv 2024 | `01/04`（锚点：评估器自身被元优化） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [Q14](../pre/qa-bank.md) |

---

## 三、并行补充调研（已人工核验）

15 篇论文及 2 项官方评测说明已由 @tianrui 人工核验。

| Citation Key | 原始来源 | 模块 | 负责人 | 状态 | 人工核验 | 笔记 |
| --- | --- | --- | --- | --- | --- | --- |
| `2023-reflexion` | [Reflexion](https://arxiv.org/abs/2303.11366) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-reflexion.md) |
| `2023-expel` | [ExpeL](https://arxiv.org/abs/2308.10144) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-expel.md) |
| `2023-voyager` | [Voyager](https://arxiv.org/abs/2305.16291) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-voyager.md) |
| `2024-agent-workflow-memory` | [Agent Workflow Memory](https://arxiv.org/abs/2409.07429) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2024-agent-workflow-memory.md) |
| `2025-reasoningbank` | [ReasoningBank](https://arxiv.org/abs/2509.25140) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-reasoningbank.md) |
| `2024-ai-scientist` | [The AI Scientist v1](https://arxiv.org/abs/2408.06292) | 03-training-and-search | @tianrui | DONE | [x] | [笔记](../survey/papers/2024-ai-scientist.md) |
| `2025-agent-laboratory` | [Agent Laboratory](https://arxiv.org/abs/2501.04227) | 03-training-and-search | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-agent-laboratory.md) |
| `2025-agentrxiv` | [AgentRxiv](https://arxiv.org/abs/2503.18102) | 03-training-and-search | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-agentrxiv.md) |
| `2023-mlagentbench` | [MLAgentBench](https://arxiv.org/abs/2310.03302) | 03-training-and-search | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-mlagentbench.md) |
| `2023-swe-bench` | [SWE-bench](https://arxiv.org/abs/2310.06770) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-swe-bench.md) |
| `2024-swe-bench-verified` | [SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2024-swe-bench-verified.md) |
| `2025-swe-bench-live` | [SWE-bench-Live](https://arxiv.org/abs/2505.23419) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-swe-bench-live.md) |
| `2025-swe-bench-pro` | [SWE-Bench Pro](https://arxiv.org/abs/2509.16941) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-swe-bench-pro.md) |
| `2025-agentic-context-engineering` | [ACE](https://arxiv.org/abs/2510.04618) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-agentic-context-engineering.md) |
| `2025-learn-by-interact` | [Learn-by-Interact](https://arxiv.org/abs/2501.10893) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-learn-by-interact.md) |
| `2026-researchgym` | [ResearchGym](https://arxiv.org/abs/2602.15112) | 03-training-and-search | @tianrui | DONE | [x] | [笔记](../survey/papers/2026-researchgym.md) |
| `2026-swe-bench-verified-audit` | [SWE-bench Verified 官方复审](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2026-swe-bench-verified-audit.md) |

---

## 四、新增候选论文建议区

> 欢迎各位组员继续补充 2025–2026 最新 arXiv / ICLR / ICML / NeurIPS / ACL 论文（如需要为某篇支撑文献单开精读笔记，也可直接认领）：
- *(欢迎按格式补充：`- [ ] 论文简称（arXiv 链接 / 会议年份） — 拟放模块 X — 推荐人 @你的账号`)*
