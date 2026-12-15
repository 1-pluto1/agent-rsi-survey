---
id: "2024-aflow"
title: "AFlow: Automating Agentic Workflow Generation"
authors: "Jiayi Zhang, Jinyu Xiang, Zhaoyang Yu, Fengwei Teng, Xiong-Hui Chen, Jiaqi Chen, Mingchen Zhuge, Xin Cheng, Sirui Hong, Jinlin Wang, Bingnan Zheng, Bang Liu, Yuyu Luo, Chenglin Wu"
venue_year: "ICLR 2025 Oral (arXiv:2410.10762)"
url: "https://arxiv.org/abs/2410.10762"
module: "02-scaffold-self-mod"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2024-AFlow：《AFlow: Automating Agentic Workflow Generation》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 将 Agent 工作流建模为由代码连接 LLM 节点与预定义算子（Operators）的图空间，并用改进版**蒙特卡洛树搜索（MCTS）+ 树状经验回传**驱动优化器 LLM 迭代改写代码工作流；在 6 大基准上平均超越人工基线 **5.7%**（绝对 +4.3 pp）、超越 ADAS **19.5%**（绝对 +13.1 pp），并让小模型以 GPT-4o 仅 **4.55%–8.05%** 的推理成本追平甚至反超 GPT-4o。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Tools / Workflow / Code Scaffold`（具体为 Python 代码表示的节点 Prompt 与控制流边，结合预封装算子集 $\mathcal{O}$）
- **反馈/验证信号**：验证集 5 次重复执行的数值指标（Solve Rate / pass@1 / F1）+ 树状路径修改日志与错误样例；开放式任务（Appendix F）则退化为 `LLM-as-a-Judge`（GPT-4o）
- **递归程度判断**：**非真递归（高效离线工作流搜索）**。优化器 LLM（Claude-3.5-sonnet）、MCTS 选择公式与算子原语均由人类固定设计，搜索过程只改进“工作流产物”，不改进“搜索算法或优化器本身”。

## 3. 关键技术机制（MCTS 驱动的代码工作流搜索，Section 3–4）
1. **结构化代码工作流 + 算子压缩搜索空间**：将工作流定义为节点 $N(M,\tau,P,F)$ 与 Python 代码边 $E$；为抑制代码空间组合爆炸，固定模型/温度/格式，并封装 7 类常用人造算子 $\mathcal{O}$（`Generate`、`Format`、`Review & Revise`、`Ensemble`、`Test`、`Programmer`、`Custom`）（Section 3.1–3.2, Figure 2）。
2. **软混合概率选择（Soft Mixed Probability Selection）**：MCTS 的每个树节点代表一个完整工作流。按 $P_{\text{mixed}}(i)=\lambda\frac{1}{n}+(1-\lambda)\text{softmax}(\alpha(s_i-s_{\max}))$（$\lambda=0.2,\alpha=0.4$）在 Top-k 节点与**空白初始模板 $W_0$** 中采样，兼顾高分利用与跳出局部最优（Section 4, Eq. 3）。
3. **基于树状经验的 LLM 单步扩展**：与 ADAS 把全部历史塞进上下文不同，AFlow 只向优化器提供当前父节点的**结构化树状经验**（历次单步改动 diff、成败方向、预测与真值日志），每次只做一个针对性改动（增删算子或微调 Prompt）（Section 4, Figure 6, Appendix B.2）。
4. **稳健执行评估与早停回传**：每个候选工作流在按高方差筛选出的验证集（总数据 20%）上执行 **5 次** 取均值以降低采样噪声，结果与修改摘要反向传播至父节点；最多迭代 20 轮并支持连续多轮无提升时早停（Section 4, Algorithm 1）。

## 4. 关键实验结果（优化器固定为 Claude-3.5-sonnet，主表执行器为 GPT-4o-mini，20 轮搜索）
| 评测基准 | 基线方法与分数 | 本方法分数（AFlow） | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **6 基准综合均值**（QA/代码/数学，GPT-4o-mini） | CoT-SC (76.0%) / IO (72.8%) / ADAS (67.2%) | **80.3%** | 较最优手工基线相对 **+5.7%**（+4.3 pp），较 ADAS 相对 **+19.5%**（+13.1 pp） | Table 1, Sec. 5.2 |
| **HumanEval / MBPP**（代码，pass@1） | HumanEval: CoT-SC (91.6%)；MBPP: CoT-SC (73.6%), ADAS (53.4%) | **94.7%** / **83.4%** | 代码类强可验证任务提升最大（MBPP **+9.8 pp**），自动演化出“生成单测+执行修复”流程 | Table 1, Sec. 5.2 |
| **MATH lv5\***（617 道高难数学，Solve Rate） | MultiPersona (50.8%) / ADAS (35.4%) | **56.2%** | 高难推理较手工基线 **+5.4 pp**，显著克服 ADAS 退化 | Table 1 |
| **HotpotQA / DROP / GSM8K** | HotpotQA: MultiPersona (69.2)；DROP: CoT-SC (78.8)；GSM8K: MultiPersona (92.8) | **73.5** / **80.6** / **93.5** | GSM8K 基线已近饱和（IO 92.7% → AFlow 93.5%，仅 +0.8 pp） | Table 1 |
| **HumanEval 成本帕累托前沿**（小模反超强模） | GPT-4o IO: 93.89% (**$0.6371**)<br>GPT-4o CoT-SC: 94.70% ($5.0345) | DeepSeek-V2.5 + AFlow(mini): **93.90% ($0.0291)**<br>DeepSeek + AFlow(DS): **94.66% ($0.0377)**<br>GPT-4o-mini + AFlow(mini): **94.70% ($0.0513)** | 仅用 GPT-4o IO **4.55%** 的美元成本追平其分数；用 **5.92% / 8.05%** 成本反超 GPT-4o IO | Fig. 4, Appendix D |
| **无算子消融**（GSM8K，去掉人工 Operators） | 手工基线最高 92.8%；完整 AFlow 93.5% | **93.1%**（仅用基础 Custom 节点） | 无人工算子仍可自发演化出集成结构，但搜索效率与最终上限略降 | Sec. 5.2, Fig. 5 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：
  1. **结构化经验显著突破上下文退化**：通过 MCTS 树状经验替代 ADAS 的扁平日志，在 20 轮内就能稳定搜出超越人类复杂工程（MedPrompt、MultiPersona）的代码工作流，且证明“好的工作流编排能释放小模型巨大潜能”（以 4.55%–8.05% 成本对标旗舰模型）。
  2. **去先验探索能力**：即使移除预定义 Operators，AFlow 仍能在 GSM8K 上自发构造类似 Ensemble 的多路集成代码（Figure 5）。
- **暴露的瓶颈 / 反方证据**：
  1. **强依赖外部数值验证器**：主实验全部建立在具备明确真值/单测的封闭推理基准上；扩展到开放任务（小说/科研点子生成，Appendix F）时必须引入 GPT-4o 作为 `LLM-as-a-Judge`，且仅做了 8 轮小规模案例检验（1–10 题），缺乏抗 Judge 刷榜的机制。
  2. **跨模型不完全泛化（工作流与基座耦合）**：Table 2 显示，在 DeepSeek-V2.5 上搜出的最优工作流（`Ours*`）迁移到 GPT-4o-mini 时 HumanEval 从 94.7% 跌至 **90.8%**，反而不如手工 CoT-SC（91.6%），说明最优 Scaffold 高度适配特定基座的缺陷分布。
  3. **优化器与元策略不可变**：AFlow 本质是把“Agent 工作流设计”转化为离线离散超参/结构搜索（AutoML），搜索到第 20 轮即早停收敛，不存在“改进器自身能力随轮次递归增强”的正反馈。
  4. **高饱和任务边际收益递减**：在 GSM8K 上直接 IO 已有 92.7%，经 20 轮 MCTS 仅提升至 93.5%（+0.8 pp），体现出纯工作流层优化在基座能力边界上的递减规律。

## 6. 可复用图表素材
- `assets/figures/2024-aflow-fig3.png`（说明：原论文 Figure 3，AFlow 的 Selection → LLM Expansion → Execution Evaluation → Backpropagation 四步 MCTS 闭环图，适合放在 P4 展示结构化工作流搜索机制）
- `assets/figures/2024-aflow-fig4.png`（说明：原论文 Figure 4，HumanEval 成本-性能帕累托前沿图，适合放在 P5 直观展示“小模型+自动工作流以 <10% 成本反超 GPT-4o”）

## 7. 可能的 Q&A 追问
- **Q**：AFlow 为什么比 ADAS 平均高出 19.5%（绝对 13.1 pp）？是不是说明 MCTS 比自由代码生成更好？
- **A**：论文 Appendix B.2 给出了精准归因：ADAS 把所有历史工作流的完整代码线性堆进 Prompt，随轮次增加信息噪声迅速淹没优化器（在多跳 QA 上反而把问题越拆越复杂）；AFlow 用 **MCTS 树状经验（只记录局部 diff 与成败）+ 预定义 Operators 压缩搜索空间**，大幅提升了有限预算内的搜索效率——但这同时也印证了当前代码搜索高度依赖人类设计的搜索脚手架。
- **Q**：AFlow 能让小模型以 4.55% 成本追平 GPT-4o，这是否意味着不需要训练更强的基座模型了？
- **A**：并非如此。首先该 4.55% 对比的是 GPT-4o 的裸 `IO` 基线（93.89%）；当把同样的 AFlow 工作流套在 GPT-4o 上时，分数进一步升至 **96.20%**（Table 2, Appendix D），且优化器本身仍需动用旗舰模型 Claude-3.5-sonnet。工作流进化是在“榨干冻结基座的潜能”，而非打破基座的知识与推理天花板。
