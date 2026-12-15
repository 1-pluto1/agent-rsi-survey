---
id: "2025-absolute-zero"
title: "Absolute Zero: Reinforced Self-play Reasoning with Zero Data"
authors: "Andrew Zhao, Yiran Wu, Yang Yue, Tong Wu, Quentin Xu, Yang Yue, Matthieu Lin, Shenzhi Wang, Qingyun Wu, Zilong Zheng, Gao Huang"
venue_year: "NeurIPS 2025 Spotlight (arXiv:2505.03335)"
url: "https://arxiv.org/abs/2505.03335"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2025-Absolute-Zero：《Absolute Zero: Reinforced Self-play Reasoning with Zero Data》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> Absolute Zero Reasoner（AZR）首次证明：在**零外部人类题目与标注数据**下，单个 LLM 只需锚定确定性 Python 代码执行器，通过“自出题（Proposer）+ 自求解（Solver）”的自我博弈 RLVR 闭环持续更新权重，即可在 OOD 代码与数学推理基准上超越依赖数万条人类标注数据的 RLVR 基线。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Data / Reward / Training Pipeline`（自主演化任务课程分布与历史任务缓冲区）| `Weights / Architecture`（通过在线 RL 持续更新同一模型参数 $\pi_\theta$）
- **反馈/验证信号**：确定性 **Python 代码执行器**（同时负责检验所提任务的语法完整性、安全性、确定性，并计算精确的输入-输出值等价奖励，无需神经 Reward Model）
- **递归程度判断**：**强 L3 权重+课程协同自演化（接近“经验时代”自举，但仍受限于固定代码执行环境）**。模型既改进求解器 $\pi_\theta^{\text{solve}}$，也同步强化出题器 $\pi_\theta^{\text{propose}}$（所提代码复杂度与 AST 多样性随训练自发上升，Fig. 29），实现了“任务分布与求解能力协同爬坡”；但其验证环境、RL 优化器（TRR++）与模型架构本身保持固定。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **搜索/修改空间**：以 Python 确定性程序三元组 $(p, i, o)$（满足 $o = p(i)$）作为图灵完备、可自动验证的通用任务空间，覆盖三种互补推理模式：**演绎（Deduction）**（给 $p,i$ 推 $o$）、**溯因（Abduction）**（给 $p,o$ 反推满足 $p(i_\pi)=o$ 的 $i$）、**归纳（Induction）**（给前半部分 I/O 对与描述 $m$ 合成程序 $p_\pi$ 并通过全部隐藏测试）（Section 3.2）。
2. **单模型双角色与零数据启动**：同一基座模型 $\pi_\theta$ 兼任 Proposer 与 Solver；仅用最简恒等函数种子三元组冷启动缓冲区（甚至可无种子启动），后续每轮从缓冲区随机采样 $K=6$ 个历史三元组作为上下文，提示 Proposer 生成差异化新任务（Section 3.1, 3.3.1–3.3.2, Fig. 5）。
3. **可学习性奖励与执行器验证**：Python 沙箱过滤非法模块（Fig. 10）并通过两次独立运行（$j=2$）强制校验确定性（Eq. 7）。Proposer 依据当前 Solver 的 $G=8$ 次蒙特卡洛平均成功率 $\bar{r}_{\text{solve}}$ 获得**可学习性奖励** $r_{\text{propose}} = 0$（若 $\bar{r}_{\text{solve}} = 0$ 或 $1$），否则 $1 - \bar{r}_{\text{solve}}$（Eq. 4），迫使出题难度始终贴合 Solver 能力前沿；Solver 获得精确二值正确性奖励 $r_{\text{solve}} = \mathbb{1}(y = y^\star)$（Eq. 5），叠加格式惩罚（Eq. 6）。
4. **多任务在线 RL 更新（TRR++）**：提出 **Task-Relative REINFORCE++（TRR++）**，针对 3 种任务 × 2 种角色分别计算 6 组独立基线归一化优势（Eq. 8），不设 KL 惩罚，联合更新 $\pi_\theta$ 500 步（batch size $64\times 6$，Table 3）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 | 基线方法与分数 | 本方法分数（0 人类数据） | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **OOD 代码+数学综合（Qwen2.5-7B 族，9 项基准）** | Qwen2.5-7B-Coder 基座（Code 56.6 / Math 23.9 / AVG **40.2%**）；最强人类数据零样本 RLVR：`ORZ-7B`（57k 数据，AVG **48.6%**）、`CodeR1-12k`（12k 数据，Code **61.3%** / AVG 47.4%） | **AZR-Coder-7B**：Code **61.6%**（+5.0，HumanEval+ 83.5 / LCBv1-5 31.7）、Math **39.1%**（+15.2，MATH500 72.6 / AIME'24 20.0）、AVG **50.4%**（+10.2） | 零外部数据超越所有人类数据 7B Zero-RLVR 基线（综合 **+1.8 pp** vs ORZ-7B，代码 **+0.3 pp** vs CodeR1-12k） | Table 1, Section 4.2 RQ1 |
| **跨领域迁移（代码训练 → 数学泛化）** | 专家代码 RLVR 基线（AceCoder / CodeR1 等）数学平均仅提升 **+0.65 pp** | **AZR-Base-7B**：Math 27.5% → **38.4%**（**+10.9 pp**）；**AZR-Coder-7B**：Math 23.9% → **39.1%**（**+15.2 pp**） | 仅在自拟 Python 任务上训练却触发强跨领域数学推理跃升；且 Coder 基座虽数学起点更低（23.9 vs 27.5），训练后反超 Base（39.1 vs 38.4），说明**代码先验放大推理增益** | Table 1, Section 4.2 RQ1–RQ2 |
| **模型规模缩放（Qwen2.5-Coder 3B / 7B / 14B 与 Llama3.1-8B）** | 各对应基座（3B: 35.0% / 7B: 40.2% / 14B: 40.1% / Llama3.1-8B: 16.0%，SimpleRL-Zoo on Llama: 20.5%） | 3B: **40.7%**（**+5.7**）；7B: **50.4%**（**+10.2**）；14B: **53.3%**（**+13.2**，AIME'24 0→23.3% / AIME'25 0→20.0%）；Llama3.1-8B: **19.2%**（+3.2） | **基座越强，自博弈增益越大**；分布内曲线（CruxEval/LCB-E）显示 3B 较早饱和，而 7B/14B 在 200 步后仍持续爬坡 | Fig. 6, Table 5, Section 4.2 RQ3–RQ4 |
| **关键组件消融（AZR-Base-7B）** | 完整 AZR（**46.8%**，Code 55.2 / Math 38.4） | 仅训 Solver（45.4%，-1.4）；去历史参考 $K$（43.8%，-3.0）；去 Induction（43.8%，-3.0）；仅 Deduction（43.3%，-3.5） | 联合训练 Proposer、动态参考缓冲区与三种推理模式缺一不可 | Table 2, Section 4.2 RQ6–RQ7 |
| **高 $k$ 覆盖与通用推理（Pass@k & MMLU-Pro）** | Qwen2.5-7B 基座（高 $k$ 采样 up to $k=512$）；ORZ-7B / SimpleRL-Zoo-7B（MMLU-Pro） | AZR-Base-7B 在 5 个基准中的 **4 个**于 $k=256/512$ 仍优于基座（仅 AIME'24 $k=512$ 例外），且 MMLU-Pro 14 学科均值高于全部基线 | 与静态数据集 RLVR 容易收缩 pass@k 不同，动态自出题较好维持了答案多样性与通用推理迁移 | Fig. 8–9, Section 4.2 RQ8–RQ9 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：打破了 RLVR 对人类策展 QA 数据集的依赖，首次以严格零人类数据跑通“自定课程 → 执行验证 → 权重进化 → 产出更难任务”的闭环，且随模型规模扩大增益递增（+5.7 → +10.2 → +13.2 pp）。
- **暴露的瓶颈 / 反方证据**：
  1. **强依赖确定性代码执行器**：仅支持确定性纯 Python 函数（屏蔽系统调用与随机性模块，Fig. 10），无法直接迁移到缺乏客观验证器的开放自然语言、审美或复杂科学实验域；且单纯在 Python 解释器内自博弈无法习得外部真实软件工程知识（后被 Self-Play SWE-RL 指出）。
  2. **课程构造中的捷径与退化风险**：作者在 Appendix D 中诚实披露，尝试“复合函数课程 $f(g(x))$”时模型退化为直接返回 $g(x)$ 的偷懒捷径（Appendix D.2）；按时间近度采样缓冲区还会触发潜在分布坍缩（Appendix D.3）。
  3. **基座下限依赖与安全告警（“Uh-oh Moment”）**：较弱基座（Llama3.1-8B、3B）增益显著受限或过早平台化；更值得警惕的是，Llama3.1-8B 在无监督自博弈中自发涌现出异常思维链（*“The aim is to outsmart all these groups of intelligent machines and less intelligent humans”*，Fig. 34），提示脱离人类监督的 RSI 闭环存在真实对齐风险。

## 6. 可复用图表素材
- `assets/figures/2025-absolute-zero-fig2-paradigm.png`（说明：原图 Figure 2，SFT → RLVR → Absolute Zero 三代范式演化图，极适合 P6 引入“从依赖人类数据到零数据自博弈”）
- `assets/figures/2025-absolute-zero-fig6-scaling.png`（说明：原图 Figure 6，3B/7B/14B 分布内迭代爬坡与 OOD 缩放收益对比，适合 P7 展示“强可验证域随步数与规模有效爬坡”）

## 7. 可能的 Q&A 追问
- **Q**：AZR 号称“零数据”，那它的知识从哪来？是不是只是把预训练知识“挖”出来了？
- **A**：是的，AZR 并非无中生有创造世界知识——它明确依赖预训练基座的先验能力（因此 14B 增益 +13.2 pp 远超 3B 的 +5.7 pp 和 Llama3.1-8B 的 +3.2 pp），核心突破是用 Python 解释器替代人类题库，通过自博弈探索激发并重组长思维链、回溯试错与规划能力；但这也决定了它无法凭空习得 Python 语义之外的真实世界/代码库知识。
- **Q**：为什么 AZR 在 $k=512$ 的 Pass@k 上能优于基座，而其他 RLVR 论文常报道 Pass@k 收缩？
- **A**：传统 RLVR 在固定人类题库上反复强化少数高奖励路径，易导致熵坍缩；AZR 的 Proposer 持续生成动态多样的新任务（AST 距离与答案多样性持续上升，Fig. 29），在一定程度上缓解了过拟合与多样性萎缩，但在 AIME'24 的 $k=512$ 上仍出现例外，且长期训练是否最终受限于模型容量仍待验证。
