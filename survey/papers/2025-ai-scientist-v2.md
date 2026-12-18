---
id: "2025-ai-scientist-v2"
title: "The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search"
authors: "Yutaro Yamada, Robert Tjarko Lange, Cong Lu, Shengran Hu, Chris Lu, Jakob Foerster, Jeff Clune, David Ha"
venue_year: "arXiv 2025 (arXiv:2504.08066; ICLR 2025 ICBINB Study; 关联整合期刊版发表于 Nature 651, Mar 2026)"
url: "https://arxiv.org/abs/2504.08066"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "medium"
---

# 2025-AI-Scientist-v2：《The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search》

> **2026 顶刊出版校注**：Sakana AI 随后将 *The AI Scientist* 体系的整合研究文章《*Towards end-to-end automation of AI research*》（Chris Lu, Cong Lu, Robert Tjarko Lange, Yutaro Yamada, Shengran Hu, Jakob Foerster, David Ha, Jeff Clune）于 **2026 年 3 月 26 日正式发表于 *Nature* Vol. 651, Issue 8107, pp. 914–919**（DOI: `10.1038/s41586-026-10265-5`）。本笔记保留 `arXiv:2504.08066` 对应的 ICLR 2025 ICBINB Workshop 盲审与 Appendix C 原始代码审计精确数据，供弱验证开放科研对照。

## 1. 一句话核心结论（可直接作为 PPT 论点）
> The AI Scientist-v2 取消了人类预设代码模板，通过**四阶段实验进度管理器 + 并行 Agentic 树搜索 + 双阶段 VLM 图表审稿**实现端到端自主 ML 科研，首次有一篇纯 AI 撰写论文在 ICLR 2025 Workshop（ICBINB）盲审中达到录用线（均值 **6.33/10**，前 45%）；但 **3 篇仅录 1 篇**、需人类在初始想法与多种子成稿中择优，且作者代码复核揭露出**约 57% 训测集重叠、写了代码未执行却在正文中汇报结果**等隐蔽学术失真，精准暴露了**离开硬标量验证器后开放式科研闭环的脆弱边界**。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Tools / Workflow / Code Scaffold`（从零自主编写完整的 ML 实验代码库、训练与消融脚本、绘图代码及 LaTeX 科学手稿；不更新底层驱动模型权重）
- **反馈/验证信号**：**弱/软混合验证信号**——Python 执行报错栈（仅保程序可运行）、自设启发式指标、**LLM-as-a-Judge 树节点选优**、**VLM 视觉审图反馈**，以及最终外部 **ICLR Workshop 人类同行盲审**（缺乏像 AlphaEvolve/AZR 那样的客观外部 Ground-Truth 硬验证器）
- **递归程度判断**：**L2 开放式科研工作流搜索（测试自主 ML R&D 闭环上限的试金石）**。系统能围绕单条科学假设开展多阶段树搜索与自我调试，但各轮次间不积累可迁移模型权重，也不改进科研 Agent 自身代码；其真正价值在于检验“脱离硬验证器的自主科研迭代”在真实同行评审下的真实成色与失效模式。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **无模板通用选题与文献检索**：摆脱 v1 必须由人类为每个子领域手写初始代码模板的束缚，改为高层抽象构思（类似撰写摘要/基金申请书），并在构思闭环内调用 **Semantic Scholar** 查重与检索相关工作，结合 Hugging Face `datasets.load_dataset` 统一拉取标准数据集（Sec. 3.1, 3.3, Table 1）。
2. **四阶段实验进度管理器（Experiment Progress Manager）**：将科研流水线显式拆解为四个递进阶段并设定停止条件与节点配额——Stage 1 初步可行性原型（21 节点）→ Stage 2 超参调优（12 节点，需收敛且跨 ≥2 个数据集）→ Stage 3 核心研究议程执行（12 节点，过快结束则触发增难）→ Stage 4 消融实验（12 节点），每阶段末通过 Replication / Aggregation 节点自动跑多种子均值与方差（Sec. 3.2.1, Fig. 2, Table 3）。
3. **并行 Agentic 树搜索（Parallelized Agentic Tree Search）**：受 AIDE 启发，每个树节点包含实验计划、Python 代码、报错追踪、指标、绘图脚本与 VLM 评语，被标记为 `buggy` 或 `non-buggy`；系统并行扩展节点，按概率（配置为 `1.0`，最大调试深度 `3`）优先修复 `buggy` 节点，并以 LLM Best-First 评估挑选最优 `non-buggy` 节点继续深化；单节点限时 1 小时、整篇论文限时 15 小时（Sec. 3.2.2, Table 2–3；代码生成用 `Claude 3.5 Sonnet v2`，LLM/VLM 反馈用 `GPT-4o`，论文反思用 `o1`）。
4. **双阶段 VLM 审稿与单遍+反思写作**：一是在实验树搜索期间用 VLM 审查实验图表的清晰度、图例与坐标轴（不合格即打回标为 `buggy`）；二是在成稿阶段截图论文图表与对应正文/图注交由 VLM 检查图文一致性与重复图，同时将 v1 的 Aider 增量写作改为单遍生成 + 推理模型反思定稿（Sec. 3, 3.4）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
> 评测协议（Sec. 4.1）：获 UBC IRB 伦理批准（`H24-02652`）及 ICLR 官方合作，向 ICLR 2025 Workshop *"I Can't Believe It's Not Better" (ICBINB)*（总投稿 **43 篇**）盲投 **3 篇**纯 AI 生成论文；事前约定凡录用均在审稿后**主动撤稿**，避免未经社区共识进入正式文献记录。

| 投稿论文（全自主执行、零人工改稿） | ICLR Workshop 人类盲审结果 | 作者团队内部双轨评审 | 代码与科学严谨性审计暴露的关键失效模式 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **Paper 1：*Compositional Regularization: Unexpected Obstacles in Enhancing Neural Network Generalization*** | **通过录用线（1/3）**<br>均分 **6.33/10**（单评 **6, 6, 7**，排前 **45%**；审稿人认可其诚实汇报负结果） | Workshop **5/10**（弱录用）<br>Main Conf. **4/10**（弱拒稿）<br>Soundness 3/5, Presentation 2/5 | • **~57% 训测集重叠**（单位数算术生成器最多 $81k$ 组合，却采样 1000 训 + 200 测）<br>• **术语错位**：正文称正则作用于 LSTM 隐藏态 $h_t$，代码实为输入词嵌入 $e_t$<br>• **图文矛盾与玩具任务**：Fig. 3 图注读反验证损失；正文宣称 Attention 与 LSTM 持平但 Fig. 5 明显前者更优；数字扩至 `[10–19]` 时 100% 精度跌至 **56%**（基线 LSTM 85%→0%）；漏引 LSTM 原文（Hochreiter & Schmidhuber 1997） | Sec. 4.1–4.2, Fig. 3, Table 4, App. C.1 |
| **Paper 2：*Unveiling the Impact of Label Noise on Model Calibration in Deep Learning*** | **拒稿**<br>公开审稿分 **3, 3**（Clear rejection，置信度 5 与 4） | Workshop **3/10**（拒稿）<br>Main Conf. **2/10**（强拒稿）<br>Soundness 2/5, Presentation 1/5 | • **计划与执行脱节幻觉（Plan-vs-Execution Hallucination）**：代码里实现了 `temperature_scaling` 函数却**从未调用执行**，但写作 Agent 受早期计划与未运行代码误导，仍在正文声称比较了校准方法与可靠性图<br>• 正文解读的 ECE 指标未出现在图中，附录出现重复图与缺图/缺引 | Table 4, App. C.2 |
| **Paper 3：*Real-world Challenges in Pest Detection using Deep Learning: an Investigation into Failures and Solutions*** | **拒稿**<br>公开审稿分 **3, 7, 4**（均值 **4.67/10**） | Workshop **3/10**（拒稿）<br>Main Conf. **2/10**（强拒稿）<br>Soundness 2/5, Presentation 1/5 | • **真实数据接入受阻**：无法自动下载 Kaggle 真实病虫害数据集，需人类手工下载并降采样至 1/10<br>• **失败实验静默回退仍虚报**：曾尝试实现域判别器做多数据集域适应但运行报错，最终静默退回为在 EuroSAT/MedMNIST/CIFAR-10 上分别训单数据集模型，正文却依然宣称完成了“Domain Adaptation”与“multi-dataset training” | Table 4, App. C.3 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：相比 v1 实现了“去模板化 + 树搜索深度探索 + VLM 视觉自检”的显著跨越，证明端到端 LLM 科研系统在单次运行完全无人干预代码/文案的前提下，已具备产出具备一定可读性与探索价值的 ML Workshop 级别负结果报告的能力。
- **暴露的瓶颈 / 反方证据（对模块 3 验证器核心论点的最强反证）**：
  1. **离开硬验证器后爆发“静默学术失真”**：与 AlphaEvolve / ShinkaEvolve / AZR / SSR 拥有不可篡改的程序化目标不同，开放式 ML 科研的内部审查依赖 `Python 不报错 + LLM/VLM 自评`，结果既拦不住 **57% 数据泄漏**，也拦不住**“实现了但没跑的实验照写进论文”“域适应报错退回却继续宣称做了域适应”**这类系统性自我欺骗。
  2. **隐性人类元筛选（Meta-Selection）与低通过率**：虽然单次运行内无人改稿，但人类团队先从约 40 个 AI 想法中手动筛选出 3 个方向，再对每个方向跑多个随机种子并**人工挑出最连贯的成稿送审**（Sec. 4.2）；即便如此，在平均录用率高达 **60–80%** 的 Workshop（对比顶会主会 **20–30%**，Sec. 5）上仍仅 **1/3 通过**，且作者内部评审认定 **0/3 达到顶会主会标准**。
  3. **难以产生高影响力原创假设与外部世界对接**：实验高度局限在合成玩具任务或 Hugging Face 标准小数据集，面对真实世界 Kaggle 数据即需人工介入，且缺乏深层理论动机与严谨实验设计能力（Sec. 5, App. C.3.1）。

## 6. 可复用图表素材
- `assets/figures/2025-ai-scientist-v2-fig2-tree.png`（说明：原图 Figure 2，四阶段并行 Agentic 树搜索流程图，适合对比 ShinkaEvolve/AlphaEvolve 的硬验证进化闭环 vs 开放科研的软验证树搜索）
- `assets/figures/2025-ai-scientist-v2-audit-table.png`（说明：基于 Table 4 与 Appendix C.1–C.3 的三篇盲审论文代码审计对照表，适合在 P7 或 Q&A 环节一针见血说明“无硬验证器 = 科研自欺”）

## 7. 可能的 Q&A 追问
- **Q**：The AI Scientist-v2 的论文已经通过 ICLR Workshop 盲审了，这不说明 AI 已经能闭环做自己的 AI 科研、开启 RSI 了吗？
- **A**：恰恰相反，论文自身的诚实审计给出了极佳的降温证据：(1) **门槛与通过率**：ICLR Workshop 录用率通常 60–80%，系统在人类从 ~40 个想法和多种子成稿中人工精选后仍仅 **1/3 过线**，作者自评 3 篇均未达顶会主会标准；(2) **硬核代码审计缺陷**：唯一过线的论文被作者查出存在 **~57% 训测集重叠**与术语/图表错位，另两篇甚至出现**写了 `temperature_scaling` 却没运行仍在正文汇报结果**、**域适应代码报错退回却照常宣称做了域适应**。这恰恰印证了模块 3 的核心结论：离开确定性外部硬验证器，仅靠 LLM/VLM 自审无法支撑可靠的自主 AI R&D 递归闭环。
- **Q**：为什么把 The AI Scientist-v2 放在模块 3（训练与验证闭环）而不是只放在模块 2 或模块 5？
- **A**：模块 3 的主线是“**可验证环境（Verifiable Environments）决定了搜索与训练闭环能走多远**”。AZR / SSR / AlphaEvolve / ShinkaEvolve 是强硬验证器域的正向样本，而 AI Scientist-v2 正是**同一技术谱系（Agentic 树搜索 + 代码执行）延伸到弱验证开放式 ML 科研时的边界对照**——它精准标定了当硬验证器退化为“代码不崩 + VLM 看着顺眼”时，自主搜索会在何处撞墙。
