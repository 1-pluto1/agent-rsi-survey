---
id: "2025-alphaevolve"
title: "AlphaEvolve: A coding agent for scientific and algorithmic discovery"
authors: "Alexander Novikov, Ngân Vũ, Marvin Eisenberger, Emilien Dupont, Po-Sen Huang, Adam Zsolt Wagner, Sergey Shirobokov, Borislav Kozlovskii, Francisco J. R. Ruiz, Abbas Mehrabian, M. Pawan Kumar, Abigail See, Swarat Chaudhuri, George Holland, Alex Davies, Sebastian Nowozin, Pushmeet Kohli, Matej Balog"
venue_year: "arXiv 2025 (Google DeepMind Technical White Paper, arXiv:2506.13131)"
url: "https://arxiv.org/abs/2506.13131"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2025-AlphaEvolve：《AlphaEvolve: A coding agent for scientific and algorithmic discovery》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> AlphaEvolve 通过“前沿 LLM 集成提出代码 Diff + 自动化评估器精确打分 + 进化数据库多目标筛选”，不仅在 56 年来首次打破 Strassen 的 $4\times 4$ 复矩阵乘法记录，还直接优化了自身基座 Gemini 的训练算子（提速 23%、整训省时 1%）、FlashAttention IR（提速 32%）与 TPU 硬件电路，展现了**强可验证环境下“AI 间接加速自身训练与算力栈”的现实路径**。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Tools / Workflow / Code Scaffold`（整文件跨函数算法代码、调度启发式、编译器 IR、硬件 Verilog RTL，以及辅助 Meta-Prompt）→ **间接作用于 `Training Pipeline / Infrastructure`**（优化 Gemini 训练算子与 TPU 硬件，但不在线更新 Gemini 模型权重）
- **反馈/验证信号**：用户定义的**确定性程序化评估器** `evaluate() -> dict[str, float]`（真实 TPU/GPU 实测耗时、数据中心模拟器、精确数学构造验证、电路功能等价验证），辅以级联评估（Evaluation Cascade）与可选 LLM 简洁度评分
- **递归程度判断**：**L2.5 进化式代码搜索 + 跨代“慢周期间接自改进”**。单次运行内 LLM 权重冻结，属于测试时算力（Test-Time Compute）进化搜索；但因其发现了更快的 Gemini 训练核函数、TPU 电路与 Borg 调度策略，客观上构成了“Gemini 驱动 AlphaEvolve → 优化下一代 Gemini 训练/硬件基础设施”的跨代正反馈闭环（原文 Section 6 诚实指出当前该闭环收益温和且周期以“月”计）。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **搜索/修改空间**：突破前作 FunSearch（仅限 10–20 行单 Python 函数）的局限，通过 `# EVOLVE-BLOCK-START/END` 标注任意编程语言的**整文件数百行多函数代码**，并支持不同抽象层选择：直接演化对象、演化构造函数，或**演化定制搜索算法本身**（Section 2.1, Table 1, Fig. 3）。
2. **双模型协同生成与 Meta-Prompt 协同进化**：组合低延迟的 **Gemini 2.0 Flash**（最大化探索吞吐）与高能力的 **Gemini 2.0 Pro**（提供关键突破性改写），以 `SEARCH/REPLACE` Diff 格式精准修改大代码文件；同时维护独立数据库对提示指令进行 **Meta-Prompt 进化**（Section 2.2–2.3）。
3. **级联评估与多目标验证**：通过 **Evaluation Cascade** 先在小规模/廉价测试上快速剪枝错误程序，再在加速器集群上并行实测复杂目标（单个候选可消耗高达约 100 compute-hours）；支持同时优化多个指标以促进结构多样性（Section 2.4）。
4. **异步进化数据库循环**：基于 `asyncio` 异步分布式流水线（Controller + LLM Samplers + Evaluation Nodes），采用融合 **MAP-Elites** 与 **岛屿种群模型（Island-based Population）** 的程序数据库持续平衡探索与利用，数千次 LLM 采样即可收敛（FunSearch 需数百万次）（Section 2.5–2.6, Table 1, Fig. 2）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 / 现实任务 | 基线方法与分数 | 本方法分数 | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **矩阵乘法张量分解（54 种规模 $\langle m,n,p \rangle$）** | 已知最优算法（含 Strassen 1969 对 $4\times 4$ 的 49 次标量乘法、AlphaTensor 等） | **38 项持平、14 项超越 SOTA、2 项落后**（$\langle 4,4,9\rangle$ 与 $\langle 6,6,6\rangle$）；$4\times 4$ 复矩阵乘法降至 **48 次** | **56 年来首次**在特征 0 域改进 Strassen 的 $4\times 4$ 矩阵乘法上界（经 15 轮跨组件演化变异，同时改写优化器、初始化、离散化损失与超参扫描） | Section 3.1, Table 2, Fig. 4, Appendix Table 3 |
| **50+ 个开放数学构造难题** | 各领域已知最优数学构造（分析、组合、数论、几何） | **~75% 复现已知最优，~20% 超越 SOTA**（如 11 维接吻数 592 → **593**；Erdős 最小重叠上界 0.380927 → **0.380924**） | 关键不在直接搜解，而在**演化“多阶段自适应搜索启发式程序”**，自动形成前期大步探索、后期精细打磨的流水线 | Section 3.2, Fig. 5, Appendix B |
| **Gemini 训练算子（Pallas 矩阵乘 Tiling 启发式）** | 专家手工设计 Tiling 启发式 | 平均算子提速 **+23%**，带动 Gemini 整体训练时间缩短 **1%** | 已部署至生产环境，将算子调优从“数月专家工程”压缩至“数天自动实验”，首次实现 **Gemini 经由 AlphaEvolve 优化自身训练流程** | Section 3.3.2, Fig. 7 |
| **FlashAttention 编译器 IR 优化（XLA）** | XLA 编译器生成的高度优化 GPU IR | FlashAttention 核提速 **+32%**，前后处理代码提速 **+15%** | 直接修改难读的编译器中间表示，通过随机输入数值校验 + 专家严格验证保正确性 | Section 3.3.4 |
| **Google Borg 集群调度 & TPU 电路设计** | 生产级 Borg 启发式 / 高度优化的 TPU Verilog RTL 算术电路 | Borg 持续回收全球集群 **0.7%** 闲置算力；简化下一代 TPU 矩阵乘单元 Verilog 电路（去除冗余位） | 代码解比深度 RL 更易解释、调试与上线；硬件改动由芯片工程师验证并集成入新一代 TPU | Section 3.3.1 & 3.3.3, Fig. 6 |
| **核心组件消融（矩阵分解 & 接吻数）** | 完整 AlphaEvolve | 去掉进化（重复采样初始程序）、去掉提示上下文、去掉 Meta-Prompt、去掉整文件演化、仅用小模型均显著退化 | 证明突破来自“强基座 LLM + 整文件 Diff + 进化数据库 + 自动评估”的系统协同，而非单纯多次采样 | Section 4, Fig. 8 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：展示了**不必直接在线改权重，也能通过优化训练内核、编译器、芯片电路与集群调度实现“基础设施层间接自改进”**；同时证明当验证器精确且自动化时，测试时进化算力能够持续发现超越人类专家数十年的原创算法（且无需担心 LLM 幻觉污染，因为评估器会直接否决错误代码）。
- **暴露的瓶颈 / 反方证据**：
  1. **硬边界：强依赖可自动评估的问题域**：论文 Section 6 明确指出最大局限在于“必须能编写自动评估函数 $h$”；凡涉及难以仿真的自然科学湿实验、开放式科研价值判断或人工评估任务，AlphaEvolve 均无能为力。
  2. **缺乏在线权重闭环与慢递归周期**：Gemini 权重在演化过程中保持冻结，无法在单次任务中“学会变得更会发现算法”；论文指出即便将基础设施加速或发现结果蒸馏回下一代基座，目前收益仍较温和（1% 训练提速、0.7% 集群回收），反馈周期长达**数月**，远非“快速智能爆炸”。
  3. **仍依赖人类专家的问题建模与算力边界**：开放数学难题多由陶哲轩（Terence Tao）等数学家协助形式化建模（Section 3.2），且矩阵分解在超越 $\langle 5,5,5\rangle$ 时受单 GPU 显存瓶颈制约（Appendix A）。

## 6. 可复用图表素材
- `assets/figures/2025-alphaevolve-fig2-pipeline.png`（说明：原图 Figure 2，AlphaEvolve 异步进化闭环架构，适合 P6 对比“进化代码/算子闭环 vs 在线 RL 权重闭环”）
- `assets/figures/2025-alphaevolve-fig8-ablations.png`（说明：原图 Figure 8，计算预算 vs 性能的消融曲线，适合 P7 展示测试时进化算力的爬坡与“无进化仅采样”的差距）

## 7. 可能的 Q&A 追问
- **Q**：AlphaEvolve 并没有改 Gemini 的权重，为什么算在 Module 3（训练与验证闭环）而不是单纯的 L2 工具优化？
- **A**：AlphaEvolve 正好处于 L2 与 L3 的桥梁位置：一方面它用冻结权重 + 自动验证器做大规模进化搜索（展示验证器如何压制幻觉、放大测试时算力），另一方面它优化的对象直接穿透到了 **AI 自身的训练核函数（Gemini 整训提速 1%）、FlashAttention IR（+32%）与 TPU 算术电路**，给出了“通过改训练基础设施间接递归提速下一代模型”的真实工业案例。
- **Q**：既然 Gemini 已经能帮自己把训练加速 1% 并设计 TPU 电路，这是不是递归自我改进起飞的起点？
- **A**：距离“递归起飞”还有两道硬约束：第一，当前增益是小幅线性提速（1% 训练时间、0.7% 集群算力）且迭代周期以“月”计，远未达到超线性正反馈阈值；第二，这类优化高度依赖人类提前搭建好精确的模拟器、硬件真机基准与形式化验证器，核心研究假设和架构范式突破仍由人类主导。
