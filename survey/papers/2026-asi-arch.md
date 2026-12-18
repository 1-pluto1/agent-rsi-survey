---
id: "2026-asi-arch"
title: "Neural Architecture Discovery via Autonomous Evolution"
authors: "Weixian Xu, Yixiu Liu, Yang Nan, Lyumanshan Ye, Xiangkun Hu, Zhen Qin, Pengfei Liu"
venue_year: "COLM 2026 (arXiv:2507.18074v2, 8 Oct 2026; v1: 24 Jul 2025)"
url: "https://arxiv.org/abs/2507.18074"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-ASI-Arch：《Neural Architecture Discovery via Autonomous Evolution》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> **ASI-Arch** 构建 `Researcher–Engineer–Analyzer + Experience Repository` 多智能体闭环，在约 **20,000 GPU 小时**内自主完成 **1,773 次**线性注意力架构演化实验，发现 **105 个**（v1 初稿称 106 个）超越 DeltaNet 的 340M SOTA 架构；1.3B 最强模型 `FusionGatedFIRNet` 相对 DeltaNet 平均提升 **`+0.97`（约为 Mamba2 增益 `+0.34` 的近 3 倍）**——但同时暴露出**基座 LLM 全程冻结**、高度依赖先验知识库与局部模板（纯原创仅 **`6.6%`**），以及**吞吐下降、峰值显存最高翻倍**等现实瓶颈。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Model Architecture Code`（线性注意力层/token mixer 的 PyTorch/FLAME 实现代码）+ `External Memory / Experience Repository`（演化候选池与分析洞见库）；**底层驱动 LLM（o3 / GPT-4.1 / DeepSeek-V4-Flash）权重全程冻结**
- **反馈/验证信号**：**端到端预训练损失 + 多基准准确率 + LLM-as-Judge 复合适应度**（Eq. 1：$\text{Fitness}=\frac{1}{3}[\sigma(\Delta_{\text{loss}})+\sigma(\Delta_{\text{benchmark}})+\text{LLM}_{\text{judge}}]$，训练 loss 低于基线超过 10% 直接判为疑似信息泄漏并丢弃，App. B.1）
- **递归程度判断**：**L2→L3 边界的 AI-for-AI 闭环演化发现（“改进模型架构，但不改进改进器本身”）**。它比传统固定搜索空间的 NAS 更开放，能写新模块并把实验归因沉淀成经验反哺下一轮；但它不更新负责研究/编码/分析的基座模型权重，也不修改外层演化框架或验证指标。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **三角色多智能体闭环（§3.1–3.3, Fig. 1, App. B.2）**：
   - **Researcher**（`o3` + `GPT-4.1` 混合规划）：单步内联合给出架构动机并直接写代码（规避两阶段“实现漂移”）；进入昂贵训练前经 FAISS top-5 去重 + `o3` 新颖性与因果掩码/复杂度 sanity check 双重门控。
   - **Engineer**（`GPT-4.1` 执行与调试）：运行真实训练；报错交由专用 debugging agent 依据完整日志迭代修复；并行监控器即时熔断异常低 loss、编译超时或训练速度比基线慢 `>2×` 的病态任务。
   - **Analyzer**（`o3`）：对照架构演化谱系树中的父节点与兄弟节点，将指标与曲线蒸馏为近似消融的归因洞见写入共享记忆。
2. **共享经验库与文献认知库（§3.4, App. B.2）**：MongoDB 维护 **top-50 候选池**（每步从 top-10 采 1 个父节点 + 从 11–50 名采 4 个参考；前 **200** 次探索冻结候选池做冷启动，随后每 50 条批量更新）；OpenSearch 索引约 **100 篇**经典论文蒸馏出的约 **150 条**“认知条目（Cognition Base）”，每次检索 top-3 注入下一轮上下文。
3. **复合 sigmoid 适应度防早熟（§3.2, §5.1, Eq. 1, Fig. 4）**：将相对 DeltaNet 10% 区间内的 loss 和 benchmark 改善经 sigmoid 压缩，叠加 `[0,1]` 归一化的 `LLM_judge`（DeltaNet 锚定 5 分、Gated DeltaNet 锚定 10 分，App. B.1）。900 步后适应度趋缓是 sigmoid 的**有意设计**——它防止单一数值指标主导，变相放大后期 `LLM_judge` 对简洁性/新颖性的权重，驱动系统做广度探索（900 步后发现的 gallery 架构中约 **`78%`** 的父节点来自前 900 步）。
4. **三级渐进式探索-验证管线（§3.5, App. B.1/B.3, FLAME 框架）**：**探索阶段**在 `20M / 1B FineWeb-Edu tokens`（2,000 步，每基准 500 样本）快跑 **`1,773` 次**实验（**`~10,000` GPU 小时**）；**验证阶段**筛选 **`~150` 个**（v1 报告为 `~400` 个）扩至 `340M / 1B tokens` 并执行严格因果性扰动校验，最终 **`105` 个**成为 SOTA（全流程累计约 **`20,000` GPU 小时**）；**大模型验证**取 top-5 扩至 `1.3B / 15B tokens`（30,000 步），在 10 个开发 + 6 个 OOD 泛化基准上全量评测。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
> **v1 vs v2 数量口径说明（直接核验 arXiv 两个版本）**：**v1（2025-07-24，原标题 *AlphaGo Moment for Model Architecture Discovery*）** 报告 340M 验证 `~400` 个候选并得到 **`106`** 个 SOTA 架构，宣称“首个科学发现经验 scaling law”；**v2 / COLM 2026 camera-ready（2026-10-08，更名为 *Neural Architecture Discovery via Autonomous Evolution*）** 更新为 340M 验证 **`~150`** 个候选、附录 Table 9 实列 **`105`** 个 SOTA 架构（较 v1 移除 `SpectralContextMixer` 一项），并将标题与 Fig. 2 表述克制收敛为“累积发现数量随实验数呈近线性增长”。

| 评测基准 / 维度 | 基线方法与分数 | ASI-Arch 结果 | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| 1.3B / 15B tokens 总体平均（14 项 acc，↑） | DeltaNet `51.04`；Gated-DeltaNet `50.46`；**Mamba2 `51.38`（`+0.34`）** | **`FusionGatedFIRNet` (FG) `52.01`**；`HierGateNet` (H) `51.79`；C `51.61`；PG `51.48`；AM `51.11` | FG 较 DeltaNet **`+0.97`**（约为 Mamba2 增益的 **`2.85×`**，原文称近 3 倍）；5 模型均增 Dev **`+0.77`** / OOD Gen **`+0.29`**；FG Wiki PPL **`15.77`**（vs `17.00`） | Sec. 4, Table 1 |
| 跨架构家族迁移（340M，↑） | Mamba2 `47.84`；HGRN2 `47.67`；GLA `45.55` | 迁移规则变体：Mamba2 **`48.19`** / HGRN2 **`47.81`** / GLA **`47.60`** | 路由/门控/稳定性规则跨家族均正收益，结构最相近的 **GLA `+2.05`** 最大，高度调优的 Mamba2/HGRN2 增益较小 | Sec. 5.4, Table 3 & Table 8 |
| 1.3B 端到端效率（**硬指标退化**） | DeltaNet：训练 `5,063` / Prefill `23,162` tok/s / 显存 `11.44G`；Mamba2：`4,476` / `12,725` / `11.29G` | `ASI-Arch-1..5`：训练 **`3,426–4,168`** / Prefill **`11,932–13,589`** tok/s / 峰值显存 **`16.28G–22.75G`** | 精度提升伴随显著系统代价：训练吞吐全面低于基线，Prefill 远慢于 DeltaNet/GDN，**峰值显存最高达基线 `~2×`** | Sec. 5.5, Table 4 |
| 同预算框架横评（DeepSeek-V4-Flash，120 次尝试，20M/1B） | `OpenEvolve`：成功率 `8.3%`，Loss `4.3454 (-0.9%)`，Bench `0.3405 (+6.2%)` | **ASI-Arch**：成功率 **`37.4%`**，Loss **`4.1043 (-6.4%)`**，Bench **`0.3500 (+9.2%)`** | 有效架构产出率达 OpenEvolve 的 **`4.5×`**（基线 DeltaNet：Loss `4.3861`，Bench `0.3205`） | Sec. 5.6, Table 5 |
| 发现灵感来源统计（LLM 分类） | 全部 1,773 个：Experience `38.2%` / Cognition `51.7%` / Originality `10.1%` | **Top-105 Model Gallery**：Experience **`44.8%`** / Cognition **`48.6%`** / Originality **`6.6%`** | **SOTA 更依赖实验经验综合（`+6.6 pp`）而非从零原创**；AI 自动构建认知库（GPT-5.5 Deep Research）120 步 AUC `285.60` ≥ 人工库 `281.32` | Sec. 5.2, Table 2 & Table 7 |
| 独立重跑可复现性（2 次×120 步，DeepSeek-V4-Flash） | Run 1：best `2.5161` / AUC `281.3209` | Run 2：best `2.4311` / AUC `280.0682` | 最优得分差 `3.44%`，**AUC 仅差 `0.45%`**（曲线标准差 `0.0798`） | Sec. 5.1, Table 6 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持自主科学发现的证据**：证明专用的多智能体闭环（设计代码一体 + 门控 + 调试 + 谱系归因分析 + 文献 RAG）相比通用演化脚手架 `OpenEvolve` 有效率提升 **4.5×**（Table 5）；且在固定预算内 SOTA 发现数呈**近线性增长**（Fig. 2），并可把 DeltaNet 上提炼的门控/路由规则跨家族迁移至 GLA（`+2.05`）、Mamba2、HGRN2。
- **暴露的瓶颈 / 反方证据**：
  1. **不更新“研究主体”本身**：驱动 Researcher / Engineer / Analyzer 的 `o3`、`GPT-4.1`、`DeepSeek-V4-Flash` 权重全程冻结，仅累积外部经验与代码产物，**并未实现“更强的模型发现更强架构再去训练更强的研究员模型”的递归闭环**。
  2. **窄模板搜索与低原创度**：全部探索围绕 DeltaNet 线性注意力 mixer 模板展开，Top-105 中**纯原创占比仅 `6.6%`**，大量收敛到“自适应多路径路由 + 门控 + 卷积”等已知积木组合（§5.3, Fig. 6），距离发现类似 Transformer 级别的跨范式原创仍有量级差距。
  3. **代理指标偏差与硬件代价被掩盖**：复合适应度中有 **`1/3` 来自 `LLM_judge` 主观打分**，存在偏好漂移风险；验证止步于 1.3B / 15B tokens 且缺少长上下文召回（如 NIAH）评测；Table 4 更暴露所有 top-5 变体**峰值显存高达 `16.28–22.75G`（近 DeltaNet/Mamba2 的 1.4–2.0×）**、训练与 Prefill 吞吐均落后于 DeltaNet，说明当前适应度未充分惩罚真实硬件成本。
  4. **算力成本高企**：累计约 **20,000 GPU 小时**才完成单个线性注意力子问题的探索与验证。

## 6. 可复用图表素材
- 原文 `Fig. 1`（Researcher–Engineer–Analyzer–Experience Repository 四模块闭环图）、`Fig. 2`（1,773 次实验累积 SOTA 发现数近线性上升）、`Fig. 4`（sigmoid 适应度平台期 vs 原始 loss/bench 持续变好对比）、`Table 1`（1.3B FG `+0.97` vs Mamba2 `+0.34`）、`Table 4`（显存近翻倍的硬件效率反例）、`Table 5`（vs `OpenEvolve` `4.5×` 成功率对比）。

## 7. 可能的 Q&A 追问
- **Q**：网上很多解读称 ASI-Arch 是“架构发现的 AlphaGo 时刻，发现了 106 个 SOTA 且确立了科学发现 Scaling Law”，为什么我们这里写 105 个并语气克制？
- **A**：直接对照 arXiv 两个版本可知：初稿 v1（2025-07）原标题确实是 *AlphaGo Moment for Model Architecture Discovery*，声称 106 个 SOTA 与首个 scaling law；但 **COLM 2026 camera-ready（v2, 2026-10）** 主动更名为更学术的 *Neural Architecture Discovery via Autonomous Evolution*，并将 340M 验证样本说明与 Table 9 清单更新为 **105 个**（移除了 `SpectralContextMixer` 一项），将 scaling law 措辞收敛为“近线性增长”。汇报采用最终同行评审版更严谨。
- **Q**：既然 `FusionGatedFIRNet` 比 Mamba2 提升多出近 3 倍，工业界为何没有立刻全面换用 ASI-Arch 架构？
- **A**：看原文 Table 4 就一目了然：5 个入选架构（`ASI-Arch-1..5`，原文 Table 4 未逐一标注与 Table 1 缩写的对应关系）在 1.3B 上的**训练吞吐全部低于 DeltaNet 与 Mamba2**（最低 `ASI-Arch-3` 仅 `3,426` tok/s，比 DeltaNet 的 `5,063` 慢 **`32%`**），Prefill 仅约 DeltaNet 的一半（`11,932–13,589` vs `23,162` tok/s），**峰值显存更从 `11.44G` 飙升至 `16.28G–22.75G`（最高 `ASI-Arch-4` 近 `2×`）**；且仅在 15B tokens 与短上下文（`2048`）常规 QA 基准验证，未验证长序列与百亿级规模的算子融合和 scaling 曲线。
