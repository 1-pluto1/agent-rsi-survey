# 文献认领与核验台账（Reading List）

本文件用于统一管理小组调研的已核验文献，追踪**原文核验进度**（严格落实“所有引用文献与实验数据必须真实准确”的课程要求），并与 [`papers.bib`](papers.bib) 及 [`../survey/papers/`](../survey/papers/) 保持一一对应。

> **当前总进度**：✅ **18 篇核心精读论文** + **6 篇支撑/边界对照文献**（共 **24 条** BibTeX，全部对照 arXiv / Crossref / 顶会官方记录核验完成）。欢迎各位组员复核、补充最新论文或认领校对任务！
>
> **协作补充规则**：
> 1. 如需新增论文，先在下文「新增候选论文建议区」登记或在主表追加一行，认领时写上 GitHub 账号与 `READING`。
> 2. 写完 `survey/papers/YYYY-ShortName.md`、将核验后的 BibTeX 追加进 `references/papers.bib` 并把 YAML 中 `verified: true` 打开后，将「原文已核验」打勾 `[x]`、状态改为 `DONE`。

---

## 一、核心精读论文总表（18 篇，均有独立结构化笔记）

| Citation Key | 论文标题与原文链接 | 会议 / 期刊与年份 | 所属模块 | 负责人 | 状态 | 原文已核验 | 笔记路径 |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `1965-good-ultraintelligent` | [Speculations Concerning the First Ultraintelligent Machine](https://doi.org/10.1016/S0065-2458(08)60418-0) *(Good)* | *Advances in Computers* Vol. 6, 1965 | `01-framing` | `@1-pluto1` | `DONE` | [x] | [1965-good-ultraintelligent.md](../survey/papers/1965-good-ultraintelligent.md) |
| `2007-schmidhuber-godel-machine` | [Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers](https://doi.org/10.1007/978-3-540-68677-4_7) *(Schmidhuber)* | Springer *AGI* 2007 / arXiv:cs/0309048 | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2007-schmidhuber-godel-machine.md](../survey/papers/2007-schmidhuber-godel-machine.md) |
| `2026-self-evolving-agents-survey` | [A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to ASI](https://arxiv.org/abs/2507.21046) *(Gao et al.)* | **TMLR 2026** (01/2026) | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2026-self-evolving-agents-survey.md](../survey/papers/2026-self-evolving-agents-survey.md) |
| `2024-adas` | [Automated Design of Agentic Systems (ADAS)](https://arxiv.org/abs/2408.08435) *(Hu, Lu & Clune)* | **ICLR 2025** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-adas.md](../survey/papers/2024-adas.md) |
| `2024-aflow` | [AFlow: Automating Agentic Workflow Generation](https://arxiv.org/abs/2410.10762) *(Zhang et al.)* | **ICLR 2025 Oral** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-aflow.md](../survey/papers/2024-aflow.md) |
| `2024-godel-agent` | [Gödel Agent: A Self-Referential Agent Framework for Recursively Self-Improvement](https://aclanthology.org/2025.acl-long.1354/) *(Yin et al.)* | **ACL 2025 Main** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-godel-agent.md](../survey/papers/2024-godel-agent.md) |
| `2025-dgm` | [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) *(Zhang et al.)* | **ICLR 2026 Poster** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2025-dgm.md](../survey/papers/2025-dgm.md) |
| `2022-star` | [STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465) *(Zelikman et al.)* | **NeurIPS 2022** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2022-star.md](../survey/papers/2022-star.md) |
| `2025-absolute-zero` | [Absolute Zero: Reinforced Self-play Reasoning with Zero Data (AZR)](https://arxiv.org/abs/2505.03335) *(Zhao et al.)* | **NeurIPS 2025 Spotlight** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-absolute-zero.md](../survey/papers/2025-absolute-zero.md) |
| `2025-alphaevolve` | [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131) *(Novikov et al., DeepMind)* | arXiv 2025 (White Paper) | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-alphaevolve.md](../survey/papers/2025-alphaevolve.md) |
| `2026-self-play-swe-rl` | [Toward Training Superintelligent Software Agents through Self-Play SWE-RL (SSR)](https://arxiv.org/abs/2512.18552) *(Wei et al.)* | **ICML 2026** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-self-play-swe-rl.md](../survey/papers/2026-self-play-swe-rl.md) |
| `2024-model-collapse` | [AI models collapse when trained on recursively generated data](https://doi.org/10.1038/s41586-024-07566-y) *(Shumailov et al.)* | ***Nature* 2024** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2024-model-collapse.md](../survey/papers/2024-model-collapse.md) |
| `2024-self-correction-limits` | [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) *(Huang et al.)* | **ICLR 2024** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2024-self-correction-limits.md](../survey/papers/2024-self-correction-limits.md) |
| `2025-rlvr-passk-limits` | [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/abs/2504.13837) *(Yue et al.)* | **NeurIPS 2025 Oral** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-rlvr-passk-limits.md](../survey/papers/2025-rlvr-passk-limits.md) |
| `2025-reward-hacking-coding` | [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) *(Baker et al., OpenAI)* | arXiv 2025 | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-reward-hacking-coding.md](../survey/papers/2025-reward-hacking-coding.md) |
| `2024-re-bench` | [RE-Bench: Evaluating frontier AI R&D capabilities of language model agents against human experts](https://arxiv.org/abs/2411.15114) *(Wijk et al., METR)* | **ICML 2025 Spotlight** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2024-re-bench.md](../survey/papers/2024-re-bench.md) |
| `2025-paperbench` | [PaperBench: Evaluating AI's Ability to Replicate AI Research](https://arxiv.org/abs/2504.01848) *(Starace et al., OpenAI)* | **ICML 2025** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-paperbench.md](../survey/papers/2025-paperbench.md) |
| `2025-agent-hacking-safety` | [Natural Emergent Misalignment from Reward Hacking in Production RL](https://arxiv.org/abs/2511.18397) *(MacDiarmid et al., Anthropic)* | arXiv 2025 | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-agent-hacking-safety.md](../survey/papers/2025-agent-hacking-safety.md) |

---

## 二、支撑与边界对照文献（6 篇，已核验原文并收录入 `papers.bib`）

> 以下 6 篇文献在对应模块综述与核心笔记中作为关键对比/前沿延伸直接引用，同样已完成原文核验：

| Citation Key | 论文标题与原文链接 | 会议 / 期刊与年份 | 所属模块 | 状态 | 原文已核验 | 引用位置 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| `2026-hyperagents` | [Hyperagents (DGM-H)](https://arxiv.org/abs/2603.19461) *(Zhang et al.)* | arXiv 2026 | `02-scaffold-self-mod` | `DONE` | [x] | [模块 2 综述](../survey/02-scaffold-self-mod/README.md) |
| `2024-model-collapse-accumulation` | [Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data](https://arxiv.org/abs/2404.01413) *(Gerstgrasser et al.)* | **COLM 2024** | `04-bottlenecks-and-critique` | `DONE` | [x] | [2024-model-collapse.md](../survey/papers/2024-model-collapse.md) |
| `2023-rm-overoptimization` | [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760) *(Gao, Schulman & Hilton)* | **ICML 2023** | `04-bottlenecks-and-critique` | `DONE` | [x] | [2025-reward-hacking-coding.md](../survey/papers/2025-reward-hacking-coding.md) |
| `2024-mle-bench` | [MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering](https://arxiv.org/abs/2410.07095) *(Chan et al., OpenAI)* | **ICLR 2025** | `05-safety-and-thesis` | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) |
| `2024-reward-tampering` | [Sycophancy to Subterfuge: Investigating Reward-Tampering in Large Language Models](https://arxiv.org/abs/2406.10162) *(Denison et al., Anthropic)* | arXiv 2024 | `05-safety-and-thesis` | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) |
| `2024-in-context-scheming` | [Frontier Models are Capable of In-context Scheming](https://arxiv.org/abs/2412.04984) *(Meinke et al., Apollo Research)* | arXiv 2024 | `05-safety-and-thesis` | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) |

---

## 三、新增候选论文建议区

> 欢迎各位组员继续补充 2025–2026 最新 arXiv / ICLR / ICML / NeurIPS / ACL 论文（如需要为某篇支撑文献单开精读笔记，也可直接认领）：
- *(欢迎按格式补充：`- [ ] 论文简称（arXiv 链接 / 会议年份） — 拟放模块 X — 推荐人 @你的账号`)*
