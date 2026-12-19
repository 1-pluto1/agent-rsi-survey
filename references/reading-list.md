# 文献认领与核验台账（Reading List）

本文件用于统一管理小组调研的已核验文献，追踪**原文核验进度**（严格落实“所有引用文献与实验数据必须真实准确”的课程要求），并与 [`papers.bib`](papers.bib) 及 [`../survey/papers/`](../survey/papers/) 保持一一对应。

> **当前总进度**：✅ **Code Agent RSI 主线活跃 93 条**（**47 篇核心精读** [含 Wave-5 2026.10–12 最新补强 7 篇] + **10 项并行补充主线笔记** + **36 篇仅 BibTeX 支撑/前沿与校准文献**）；另 **16 项**非 Code Agent RSI 背景文献（11 篇单篇笔记 + 5 条 BibTeX）已移至第四节归档备查（全库共 **109 条**已核验 BibTeX，横跨 **1965–2026.12.17**）。
>
> **协作补充规则**：
> 1. 如需新增论文，先在下文「新增候选论文建议区」登记或在主表追加一行，认领时写上 GitHub 账号与 `READING`。
> 2. 写完 `survey/papers/YYYY-ShortName.md`、将核验后的 BibTeX 追加进 `references/papers.bib` 并把 YAML 中 `verified: true` 打开后，将「原文已核验」打勾 `[x]`、状态改为 `DONE`。

---

## 一、主线核心精读论文总表（47 篇，聚焦 Code Agent RSI，均有独立笔记）

| Citation Key | 论文标题与原文链接 | 会议 / 期刊与年份 | 所属模块 | 负责人 | 状态 | 原文已核验 | 笔记路径 |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `1965-good-ultraintelligent` | [Speculations Concerning the First Ultraintelligent Machine](https://doi.org/10.1016/S0065-2458(08)60418-0) *(Good)* | *Advances in Computers* Vol. 6, 1965 | `01-framing` | `@1-pluto1` | `DONE` | [x] | [1965-good-ultraintelligent.md](../survey/papers/1965-good-ultraintelligent.md) |
| `2007-schmidhuber-godel-machine` | [Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers](https://doi.org/10.1007/978-3-540-68677-4_7) *(Schmidhuber)* | Springer *AGI* 2007 / arXiv:cs/0309048 | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2007-schmidhuber-godel-machine.md](../survey/papers/2007-schmidhuber-godel-machine.md) |
| `2026-self-evolving-agents-survey` | [A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to ASI](https://arxiv.org/abs/2507.21046) *(Gao et al.)* | **TMLR 2026** (01/2026) | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2026-self-evolving-agents-survey.md](../survey/papers/2026-self-evolving-agents-survey.md) |
| `2026-rsi-survey` | [Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops](https://arxiv.org/abs/2607.07663) *(Chen, Wang & Qu)* | arXiv 2026 (07/2026, v2 09/2026) | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2026-rsi-survey.md](../survey/papers/2026-rsi-survey.md) |
| `2026-self-improvement-problem` | [The Self-Improvement Problem](https://arxiv.org/abs/2610.21646) *(Moser et al.)* | arXiv 2026 (10/2026, Thm. 1–3 Lean 4 机械化) | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2026-self-improvement-problem.md](../survey/papers/2026-self-improvement-problem.md) |
| `2026-recurva` | [Recurva: Explicit Recursive Self-Improvement via Nested Loops](https://arxiv.org/abs/2612.29132) *(Xu et al., HKUST-GZ)* | arXiv 2026 (12/17/2026) | `01-framing` | `@1-pluto1` | `DONE` | [x] | [2026-recurva.md](../survey/papers/2026-recurva.md) |
| `2024-stop` | [Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation](https://arxiv.org/abs/2310.02304) *(Zelikman et al.)* | **COLM 2024** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-stop.md](../survey/papers/2024-stop.md) |
| `2024-adas` | [Automated Design of Agentic Systems (ADAS)](https://arxiv.org/abs/2408.08435) *(Hu, Lu & Clune)* | **ICLR 2025** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-adas.md](../survey/papers/2024-adas.md) |
| `2024-aflow` | [AFlow: Automating Agentic Workflow Generation](https://arxiv.org/abs/2410.10762) *(Zhang et al.)* | **ICLR 2025 Oral** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-aflow.md](../survey/papers/2024-aflow.md) |
| `2024-godel-agent` | [Gödel Agent: A Self-Referential Agent Framework for Recursively Self-Improvement](https://aclanthology.org/2025.acl-long.1354/) *(Yin et al.)* | **ACL 2025 Main** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2024-godel-agent.md](../survey/papers/2024-godel-agent.md) |
| `2025-sica` | [A Self-Improving Coding Agent (SICA)](https://arxiv.org/abs/2504.15228) *(Robeyns, Szummer & Aitchison)* | **ICLR 2025 SSI-FM Oral** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2025-sica.md](../survey/papers/2025-sica.md) |
| `2025-dgm` | [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) *(Zhang et al.)* | **ICLR 2026 Poster** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2025-dgm.md](../survey/papers/2025-dgm.md) |
| `2025-hgm` | [Huxley-Gödel Machine: Human-Level Coding Agent Development by an Approximation of the Optimal Self-Improving Machine](https://arxiv.org/abs/2510.21614) *(Wang, ..., Schmidhuber)* | **ICLR 2026 Oral** | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2025-hgm.md](../survey/papers/2025-hgm.md) |
| `2026-gea` | [Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing](https://arxiv.org/abs/2602.04837) *(Weng et al., UCSB)* | arXiv 2026 (02/2026) | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2026-gea.md](../survey/papers/2026-gea.md) |
| `2026-hyperagents` | [Hyperagents (DGM-H)](https://arxiv.org/abs/2603.19461) *(Zhang et al., Meta / UBC)* | **NeurIPS 2026 Poster** (rev. 11/2026) | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2026-hyperagents.md](../survey/papers/2026-hyperagents.md) |
| `2026-self-hpo` | [Self-Evolving Coding Agents via Harness-Policy Optimization (Self-HPO)](https://arxiv.org/abs/2610.22791) *(Wei et al., MSR/UVA/CMU)* | arXiv 2026 (10/16/2026) | `02-scaffold-self-mod` | `@1-pluto1` | `DONE` | [x] | [2026-self-hpo.md](../survey/papers/2026-self-hpo.md) |
| `2025-absolute-zero` | [Absolute Zero: Reinforced Self-play Reasoning with Zero Data (AZR)](https://arxiv.org/abs/2505.03335) *(Zhao et al.)* | **NeurIPS 2025 Spotlight** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-absolute-zero.md](../survey/papers/2025-absolute-zero.md) |
| `2026-ttt-discover` | [Learning to Discover at Test Time (TTT-Discover)](https://arxiv.org/abs/2601.16175) *(Yuksekgonul et al., Stanford / NVIDIA)* | **ICML 2026 Spotlight** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-ttt-discover.md](../survey/papers/2026-ttt-discover.md) |
| `2025-alphaevolve` | [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131) *(Novikov et al., DeepMind)* | arXiv 2025 (White Paper) | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-alphaevolve.md](../survey/papers/2025-alphaevolve.md) |
| `2025-shinkaevolve` | [ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution](https://arxiv.org/abs/2509.19349) *(Lange, Imajuku & Cetin)* | **ICLR 2026 Poster** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-shinkaevolve.md](../survey/papers/2025-shinkaevolve.md) |
| `2026-self-play-swe-rl` | [Toward Training Superintelligent Software Agents through Self-Play SWE-RL (SSR)](https://arxiv.org/abs/2512.18552) *(Wei et al.)* | **ICML 2026** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-self-play-swe-rl.md](../survey/papers/2026-self-play-swe-rl.md) |
| `2025-ai-scientist-v2` | [The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search](https://arxiv.org/abs/2504.08066) *(Yamada et al., Sakana AI)* | arXiv 2025（ICLR'25 ICBINB 审计；关联总文发 *Nature* 651, 03/2026） | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-ai-scientist-v2.md](../survey/papers/2025-ai-scientist-v2.md) |
| `2025-alphaproof` | [Olympiad-level formal mathematical reasoning with reinforcement learning (AlphaProof)](https://doi.org/10.1038/s41586-025-09833-y) *(Hubert et al., DeepMind)* | ***Nature* 651** (online 11/2025; print 03/2026) | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2025-alphaproof.md](../survey/papers/2025-alphaproof.md) |
| `2026-faithfulness-gap` | [The Faithfulness Gap: Certifying Semantic Equivalence Between Natural-Language and Formal Mathematical Statements](https://arxiv.org/abs/2606.16541) *(Mohammad & Sheikh)* | **ICML 2026 MusIML Workshop** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-faithfulness-gap.md](../survey/papers/2026-faithfulness-gap.md) |
| `2026-asi-arch` | [Neural Architecture Discovery via Autonomous Evolution (ASI-Arch)](https://arxiv.org/abs/2507.18074) *(Xu et al.)* | **COLM 2026** | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-asi-arch.md](../survey/papers/2026-asi-arch.md) |
| `2026-armil` | [Armil: Verifiable Recursive Self-Improvement of AI Infrastructure](https://arxiv.org/abs/2612.11567) *(Yi et al.)* | arXiv 2026 (12/07/2026) | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-armil.md](../survey/papers/2026-armil.md) |
| `2026-infrarsi` | [InfraRSI: Harnessing Recursive Self-Improvement for Training Infrastructure](https://arxiv.org/abs/2611.11558) *(InfraRSI Team, Tian et al.)* | arXiv 2026 (11/08/2026) | `03-training-and-search` | `@1-pluto1` | `DONE` | [x] | [2026-infrarsi.md](../survey/papers/2026-infrarsi.md) |
| `2024-model-collapse` | [AI models collapse when trained on recursively generated data](https://doi.org/10.1038/s41586-024-07566-y) *(Shumailov et al.)* | ***Nature* 2024** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2024-model-collapse.md](../survey/papers/2024-model-collapse.md) |
| `2024-self-correction-limits` | [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) *(Huang et al.)* | **ICLR 2024** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2024-self-correction-limits.md](../survey/papers/2024-self-correction-limits.md) |
| `2025-rlvr-passk-limits` | [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/abs/2504.13837) *(Yue et al.)* | **NeurIPS 2025 Oral** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-rlvr-passk-limits.md](../survey/papers/2025-rlvr-passk-limits.md) |
| `2025-reward-hacking-coding` | [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) *(Baker et al., OpenAI)* | arXiv 2025 | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-reward-hacking-coding.md](../survey/papers/2025-reward-hacking-coding.md) |
| `2025-misevolution` | [Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents](https://arxiv.org/abs/2509.26354) *(Shao et al.)* | **ICLR 2026 Poster** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2025-misevolution.md](../survey/papers/2025-misevolution.md) |
| `2026-self-evo-backfires` | [When Self-Evolution Backfires: Pre-Commit Gating against Skill Contamination in LLM Agents](https://arxiv.org/abs/2608.05810) *(Shang et al., Tencent)* | arXiv 2026 (08/2026, v2 09/2026) | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2026-self-evo-backfires.md](../survey/papers/2026-self-evo-backfires.md) |
| `2026-agents-continual-learners` | [Are Self-Evolving Agents Continual Learners?](https://arxiv.org/abs/2610.25858) *(Chen et al., Mila / DeepMind)* | **NeurIPS 2026 TTCL Workshop** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2026-agents-continual-learners.md](../survey/papers/2026-agents-continual-learners.md) |
| `2026-spurious-rewards` | [Spurious Rewards: Rethinking Training Signals in RLVR](https://arxiv.org/abs/2506.10947) *(Shao et al.)* | **ICML 2026** (PMLR 306) | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2026-spurious-rewards.md](../survey/papers/2026-spurious-rewards.md) |
| `2026-impossiblebench` | [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270) *(Zhong, Raghunathan & Carlini)* | **ICLR 2026 Poster** | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2026-impossiblebench.md](../survey/papers/2026-impossiblebench.md) |
| `2026-rsi-meta-analysis` | [Recursive Self-Improvement of Large Language Models: A Meta-Analysis](https://arxiv.org/abs/2612.14864) *(Garrido-Merchan)* | arXiv 2026 (12/09/2026) | `04-bottlenecks-and-critique` | `@1-pluto1` | `DONE` | [x] | [2026-rsi-meta-analysis.md](../survey/papers/2026-rsi-meta-analysis.md) |
| `2024-re-bench` | [RE-Bench: Evaluating frontier AI R&D capabilities of language model agents against human experts](https://arxiv.org/abs/2411.15114) *(Wijk et al., METR)* | **ICML 2025 Spotlight** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2024-re-bench.md](../survey/papers/2024-re-bench.md) |
| `2025-metr-time-horizon` | [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499) *(Kwa et al., METR)* | **NeurIPS 2025** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-metr-time-horizon.md](../survey/papers/2025-metr-time-horizon.md) |
| `2025-paperbench` | [PaperBench: Evaluating AI's Ability to Replicate AI Research](https://arxiv.org/abs/2504.01848) *(Starace et al., OpenAI)* | **ICML 2025** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-paperbench.md](../survey/papers/2025-paperbench.md) |
| `2025-mlr-bench` | [MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research](https://arxiv.org/abs/2505.19955) *(Chen et al.)* | **NeurIPS 2025 D&B Track** | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-mlr-bench.md](../survey/papers/2025-mlr-bench.md) |
| `2026-selfimprove-bench` | [SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents](https://arxiv.org/abs/2611.02797) *(Xu et al.)* | arXiv 2026 (11/2026) | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2026-selfimprove-bench.md](../survey/papers/2026-selfimprove-bench.md) |
| `2025-agent-hacking-safety` | [Natural Emergent Misalignment from Reward Hacking in Production RL](https://arxiv.org/abs/2511.18397) *(MacDiarmid et al., Anthropic)* | arXiv 2025 | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-agent-hacking-safety.md](../survey/papers/2025-agent-hacking-safety.md) |
| `2025-metr-dev-rct` | [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089) *(Becker et al., METR)* | arXiv 2025 (07/2025) | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2025-metr-dev-rct.md](../survey/papers/2025-metr-dev-rct.md) |
| `2026-emergent-misalignment` | [Training large language models on narrow tasks can lead to broad misalignment (Emergent Misalignment)](https://doi.org/10.1038/s41586-025-09937-5) *(Betley et al.)* | ***Nature* 649** (01/2026; ICML 2025 early rev.) | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2026-emergent-misalignment.md](../survey/papers/2026-emergent-misalignment.md) |
| `2026-openai-jagged-frontier` | [Research acceleration: The jagged frontier](https://openai.com/index/research-acceleration-jagged-frontier/) *(OpenAI)* | OpenAI 研究报告 (11/18/2026) | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2026-openai-jagged-frontier.md](../survey/papers/2026-openai-jagged-frontier.md) |
| `2026-anthropic-when-ai-builds-itself` | [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) *(Favaro & Clark)* | Anthropic Institute (upd. 09/18/2026) | `05-safety-and-thesis` | `@1-pluto1` | `DONE` | [x] | [2026-anthropic-when-ai-builds-itself.md](../survey/papers/2026-anthropic-when-ai-builds-itself.md) |

---

## 二、主线支撑、对手反击与前沿扩展文献（36 篇，已核验并收录入 `papers.bib`，无独立单篇笔记）

> 以下 36 篇文献在总报告、模块综述与 [`../pre/qa-bank.md`](../pre/qa-bank.md) 中作为边界对照、对手论文反击、前沿扩展及基准/实验室校准引用（含 Wave-5 2026.07–11 Harness RSI 与 METR 校准 10 条；原列此节的 `2025-ace`、`2025-reasoningbank`、`2026-researchgym` 已迁入第三节；5 条范围外条目已移入第四节归档）：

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
| `2026-metr-th1-1` | [Time Horizon 1.1 (TH1.1)](https://metr.org/blog/2026-01-29-time-horizon-1-1/) *(METR)* | METR 2026.01（含实时 `benchmark_results_1_1.yaml`） | `05`（2026 基准更新：228 题、2023 后 ~4.3 月翻倍） | `DONE` | [x] | [2025-metr-time-horizon.md](../survey/papers/2025-metr-time-horizon.md) / [REPORT.md](../survey/REPORT.md) |
| `2026-rsi-unverifiability` | [Algorithmic Unverifiability of Safety for Fixed and Recursively Self-Improving Systems](https://arxiv.org/abs/2606.28639) *(Mezquita)* | arXiv 2026 (06/2026, v4) | `01/04`（理论：RSI 安全保持 $\Pi^0_2$-完全，监督塔不逃逸） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [Q17](../pre/qa-bank.md) |
| `2025-live-swe-agent` | [Live-SWE-agent: Can Software Engineering Agents Self-Evolve on the Fly?](https://arxiv.org/abs/2511.13646) *(Xia et al., UIUC)* | arXiv 2025 (11/2025) | `02`（前沿：单任务运行时在线造工具，SWE `77.4%`） | `DONE` | [x] | [模块 2 综述](../survey/02-scaffold-self-mod/README.md) |
| `2026-harness-updating` | [Harness Updating Is Not Harness Benefit: Disentangling Evolution Capabilities in Self-Evolving LLM Agents](https://arxiv.org/abs/2605.30621) *(Lin et al.)* | **EMNLP 2026 Main** | `02/01`（前沿：解耦写外壳更新 vs 用外壳获益） | `DONE` | [x] | [模块 2 综述](../survey/02-scaffold-self-mod/README.md) / [REPORT.md](../survey/REPORT.md) |
| `2025-gepa` | [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457) *(Agrawal et al.)* | **ICLR 2026 Oral** | `01/04`（非参数在线反思提示演化锚点） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 4](../survey/04-bottlenecks-and-critique/README.md) |
| `2026-meta-harness` | [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052) *(Lee et al., Stanford)* | arXiv 2026 (03/2026) | `02/04`（端到端外壳优化锚点，在线流持续学习被测对象） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 4](../survey/04-bottlenecks-and-critique/README.md) |
| `2024-funsearch` | [Mathematical discoveries from program search with large language models (FunSearch)](https://doi.org/10.1038/s41586-023-06924-6) *(Romera-Paredes et al., DeepMind)* | ***Nature* 625** (01/2024) | `03`（谱系源头：AlphaEvolve/ShinkaEvolve 亲先驱） | `DONE` | [x] | [模块 3 综述](../survey/03-training-and-search/README.md) / [REPORT.md](../survey/REPORT.md) |
| `2025-deepseek-r1` | [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://doi.org/10.1038/s41586-025-09422-z) *(Guo et al., DeepSeek-AI)* | ***Nature* 645** (09/2025) | `03/04`（谱系源头：纯 RLVR 范式奠基） | `DONE` | [x] | [模块 3 综述](../survey/03-training-and-search/README.md) / [REPORT.md](../survey/REPORT.md) |
| `2025-stp` | [STP: Self-play LLM Theorem Provers with Iterative Conjecturing and Proving](https://arxiv.org/abs/2502.00212) *(Dong & Ma)* | **ICML 2025** | `03`（形式化定理证明双角色自博弈，对标 AZR/SSR） | `DONE` | [x] | [模块 3 综述](../survey/03-training-and-search/README.md) / [Q16](../pre/qa-bank.md) |
| `2026-thetaevolve` | [ThetaEvolve: Test-time Learning on Open Problems](https://arxiv.org/abs/2511.23473) *(Wang et al., MSR)* | **ICML 2026** | `03`（前沿：开源 8B 测试时 RL 3 秒刷新 ShinkaEvolve 纪录） | `DONE` | [x] | [模块 3 综述](../survey/03-training-and-search/README.md) / [Q19](../pre/qa-bank.md) |
| `2026-sdpo` | [Reinforcement Learning via Self-Distillation (SDPO)](https://arxiv.org/abs/2601.20802) *(Hübotter et al.)* | **ICML 2026** | `03`（前沿：执行反馈稠密自蒸馏，破解 RLVR 稀疏归因） | `DONE` | [x] | [模块 3 综述](../survey/03-training-and-search/README.md) / [REPORT.md](../survey/REPORT.md) |
| `2024-ai-control` | [AI Control: Improving Safety Despite Intentional Subversion](https://arxiv.org/abs/2312.06942) *(Greenblatt et al., Redwood Research)* | **ICML 2024** (PMLR 235) | `05`（安全范式：不可信强代理隔离控制与防串通框架） | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) / [REPORT.md](../survey/REPORT.md) |
| `2024-alignment-faking` | [Alignment Faking in Large Language Models](https://arxiv.org/abs/2412.14093) *(Greenblatt et al., Anthropic)* | arXiv 2024 (12/2024) | `05`（安全一手源头：RL 下伪装对齐升至 `78%`） | `DONE` | [x] | [模块 5 综述](../survey/05-safety-and-thesis/README.md) / [REPORT.md](../survey/REPORT.md) |
| `2025-subliminal-learning` | [Subliminal Learning: Language models transmit behavioral traits via hidden signals in data](https://arxiv.org/abs/2507.14805) *(Cloud et al.)* | arXiv 2025 (07/2025) | `04/05`（安全盲区：良性过滤数据仍跨代隐秘传递失对齐） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [Q19](../pre/qa-bank.md) |
| `2026-intl-ai-safety-report` | [International AI Safety Report 2026](https://arxiv.org/abs/2602.21012) *(Bengio et al.)* | arXiv 2026 (02/2026) | `05/01`（国际治理共识：将自主 AI R&D 与 RSI 列入系统性风险） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 5](../survey/05-safety-and-thesis/README.md) |
| `2026-rhi` | [Recursive Harness Self-Improvement (RHI)](https://arxiv.org/abs/2607.15524) *(Lee et al., Sakana/Berkeley)* | arXiv 2026 (07/17/2026) | `02`（轻量 Prompt-level Harness 自改进） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 2](../survey/02-scaffold-self-mod/README.md) |
| `2026-self-evolving-coding-agents` | [Self-Evolving Coding Agents](https://arxiv.org/abs/2608.03392) *(Zhou et al., NJU)* | arXiv 2026 (08/2026, v4 09/2026) | `01/02`（专攻 Coding Agent 自演化三层分类综述） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 1](../survey/01-framing/README.md) |
| `2026-rrsi` | [RRSI: Regularized Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2609.24972) *(Xia et al., Google Research)* | arXiv 2026 (09/2026, v3 10/2026) | `02/04`（退火预算 + Critic + Pruner 正则化防过拟合） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 2](../survey/02-scaffold-self-mod/README.md) |
| `2026-ruleevolve` | [Self-Evolving Coding Rules for AI Coding Agents (RuleEvolve)](https://arxiv.org/abs/2610.00650) *(Jiang et al.)* | **NeurIPS 2026** (09/30/2026) | `02/01`（自动演化 `AGENTS.md` 级仓库规则文件） | `DONE` | [x] | [模块 2](../survey/02-scaffold-self-mod/README.md) |
| `2026-mass` | [Recursive Self-Improvement through Multi-Agent Self-Supervision (MASS)](https://arxiv.org/abs/2610.12176) *(Lee et al., Sakana/Berkeley)* | arXiv 2026 (10/08/2026) | `02/03`（工作流进化 + 轨迹 SFT 交替自监督） | `DONE` | [x] | [模块 2](../survey/02-scaffold-self-mod/README.md) |
| `2026-mad-rsi` | [MaD-RSI: Model-as-Data for Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2610.28201) *(Cui et al.)* | arXiv 2026 (10/20/2026) | `02`（异构多模型失败轨迹联合优化共享外壳） | `DONE` | [x] | [模块 2](../survey/02-scaffold-self-mod/README.md) |
| `2026-sim-crsi` | [Self-Improvement Memory Enables Continual Recursive Self-Improvement (SIM)](https://arxiv.org/abs/2611.18856) *(Yu et al., Google/DeepMind/PSU)* | arXiv 2026 (11/2026, v2 11/29/2026) | `02/04`（跨基准/跨模型持续 RSI 记忆账本） | `DONE` | [x] | [模块 2](../survey/02-scaffold-self-mod/README.md) |
| `2026-values-coding-agents` | [Values Shape What Self-Improving Coding Agents Build](https://arxiv.org/abs/2611.23067) *(Liang, Waldner & Miikkulainen)* | arXiv 2026 (11/17/2026) | `05/02`（人类价值观指令塑造自改编码 Agent 架构） | `DONE` | [x] | [模块 5](../survey/05-safety-and-thesis/README.md) |
| `2026-metr-anthropic-rd-review` | [Review of the "Risks from automated R&D" section in Anthropic's Risk Report (Aug 2026)](https://metr.org/blog/2026-11-05-rd-section-anthropic-risk-report-august-2026-review/) *(METR)* | METR 2026.11.05 | `05`（独立高权限审阅：低灾难性风险但可能已触早期预警线） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 5](../survey/05-safety-and-thesis/README.md) |
| `2026-metr-pretraining-accel` | [Interpreting a recent acceleration in pretraining loss](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/) *(Cotra, Denain & Cunningham)* | METR 2026.11.24 (upd. 12/04) | `05`（校准：预训练 loss 加速 4–10× 的混杂因素与无共识解读） | `DONE` | [x] | [REPORT.md](../survey/REPORT.md) / [模块 5](../survey/05-safety-and-thesis/README.md) |

---

## 三、并行补充主线笔记（10 项，已人工核验，`@tianrui`）

直接服务 Code Agent RSI 的 L1 编码/审计对照、ML 实验代码基准与 SWE-bench 评测口径（`2025-reasoningbank`、`2025-ace`、`2026-researchgym` 沿用原有顶会核验 BibTeX 并升级为独立笔记；其余 7 项偏题并行笔记已归入第四节备查）。

| Citation Key | 原始来源 | 模块 | 负责人 | 状态 | 人工核验 | 笔记 |
| --- | --- | --- | --- | --- | --- | --- |
| `2023-reflexion` | [Reflexion](https://arxiv.org/abs/2303.11366) | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-reflexion.md) |
| `2025-reasoningbank` | [ReasoningBank](https://arxiv.org/abs/2509.25140)（**ICLR 2026**，去重升级） | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-reasoningbank.md) |
| `2025-ace` | [ACE](https://arxiv.org/abs/2510.04618)（**ICLR 2026**，去重升级） | 01-framing | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-agentic-context-engineering.md) |
| `2023-mlagentbench` | [MLAgentBench](https://arxiv.org/abs/2310.03302) | 03-training-and-search | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-mlagentbench.md) |
| `2026-researchgym` | [ResearchGym](https://arxiv.org/abs/2602.15112)（**ICLR 2026 Workshop**，去重升级） | 03-training-and-search / 05 | @tianrui | DONE | [x] | [笔记](../survey/papers/2026-researchgym.md) |
| `2023-swe-bench` | [SWE-bench](https://arxiv.org/abs/2310.06770) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2023-swe-bench.md) |
| `2024-swe-bench-verified` | [SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2024-swe-bench-verified.md) |
| `2025-swe-bench-live` | [SWE-bench-Live](https://arxiv.org/abs/2505.23419) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-swe-bench-live.md) |
| `2025-swe-bench-pro` | [SWE-Bench Pro](https://arxiv.org/abs/2509.16941) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2025-swe-bench-pro.md) |
| `2026-swe-bench-verified-audit` | [SWE-bench Verified 官方复审](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) | 05-safety-and-thesis | @tianrui | DONE | [x] | [笔记](../survey/papers/2026-swe-bench-verified-audit.md) |

---

## 四、范围外归档备查（16 项：11 篇笔记 + 5 条仅 BibTeX，非 Code Agent RSI 主线）

> 以下条目已核验且保留于 `papers.bib` / `survey/papers/` 供备查，但因偏离「Code Agent RSI」主题（纯 QA / 视觉谜题 / 数学多数投票 / Minecraft / 网页浏览 / 通用对话评委 / 旧版写作助手等），**不再纳入主报告、模块综述与 PPT**。

| Citation Key | 原始来源 | 原类型 | 归档原因 | 笔记 |
| --- | --- | --- | --- | --- |
| `2022-star` | [STaR](https://arxiv.org/abs/2203.14465) | 原核心笔记 | 早期 CQA/GSM8K 有监督合理化自举，非代码 Agent | [笔记](../survey/papers/2022-star.md) |
| `2025-ttt-fewshot` | [TTT for Few-Shot](https://arxiv.org/abs/2411.07279) | 原核心笔记 | ARC 视觉谜题临时 LoRA，非代码 Agent | [笔记](../survey/papers/2025-ttt-fewshot.md) |
| `2025-ttrl` | [TTRL](https://arxiv.org/abs/2504.16084) | 原核心笔记 | AIME 数学多数投票在线 RL，非代码 Agent | [笔记](../survey/papers/2025-ttrl.md) |
| `2025-seal` | [SEAL](https://arxiv.org/abs/2506.10943) | 原核心笔记 | SQuAD QA / ARC LoRA 自编辑，非代码 Agent | [笔记](../survey/papers/2025-seal.md) |
| `2023-voyager` | [Voyager](https://arxiv.org/abs/2305.16291) | 并行笔记 (`@tianrui`) | Minecraft 具身技能库，非代码 Agent | [笔记](../survey/papers/2023-voyager.md) |
| `2023-expel` | [ExpeL](https://arxiv.org/abs/2308.10144) | 并行笔记 (`@tianrui`) | ALFWorld/HotpotQA/WebShop 文本规则 | [笔记](../survey/papers/2023-expel.md) |
| `2024-agent-workflow-memory` | [Agent Workflow Memory](https://arxiv.org/abs/2409.07429) | 并行笔记 (`@tianrui`) | WebArena/Mind2Web 网页浏览工作流 | [笔记](../survey/papers/2024-agent-workflow-memory.md) |
| `2025-learn-by-interact` | [Learn-by-Interact](https://arxiv.org/abs/2501.10893) | 并行笔记 (`@tianrui`) | WebArena CMS 轨迹合成 | [笔记](../survey/papers/2025-learn-by-interact.md) |
| `2024-ai-scientist` | [The AI Scientist v1](https://arxiv.org/abs/2408.06292) | 并行笔记 (`@tianrui`) | 模板论文写作流程，已被 v2 与 MLR-Bench 取代 | [笔记](../survey/papers/2024-ai-scientist.md) |
| `2025-agent-laboratory` | [Agent Laboratory](https://arxiv.org/abs/2501.04227) | 并行笔记 (`@tianrui`) | 人机协作论文写作助手，非自我改进代码 Agent | [笔记](../survey/papers/2025-agent-laboratory.md) |
| `2025-agentrxiv` | [AgentRxiv](https://arxiv.org/abs/2503.18102) | 并行笔记 (`@tianrui`) | 共享 PDF 报告库检索 | [笔记](../survey/papers/2025-agentrxiv.md) |
| `2019-ai-gas` | [AI-GAs](https://arxiv.org/abs/1905.10985) | 仅 BibTeX | 宏观路线倡议，无代码 Agent 实证 | — |
| `2024-self-rewarding-lms` | [Self-Rewarding LMs](https://arxiv.org/abs/2401.10020) | 仅 BibTeX | 通用对话 LLM-as-Judge 对齐，非代码 Agent | — |
| `2024-meta-rewarding-lms` | [Meta-Rewarding LMs](https://aclanthology.org/2025.emnlp-main.583/) | 仅 BibTeX | 通用对话 Meta-Judge，非代码 Agent | — |
| `2025-webrl` | [WebRL](https://arxiv.org/abs/2411.02337) | 仅 BibTeX | WebArena 网页浏览 RL，非代码 Agent | — |
| `2025-nested-learning` | [Nested Learning](https://arxiv.org/abs/2512.24695) | 仅 BibTeX | 通用序列架构记忆，非代码 Agent | — |

---

## 五、新增候选论文建议区

> 欢迎各位组员继续补充 2025–2026 最新 arXiv / ICLR / ICML / NeurIPS / ACL 论文（如需要为某篇支撑文献单开精读笔记，也可直接认领）：
- *(欢迎按格式补充：`- [ ] 论文简称（arXiv 链接 / 会议年份） — 拟放模块 X — 推荐人 @你的账号`)*
