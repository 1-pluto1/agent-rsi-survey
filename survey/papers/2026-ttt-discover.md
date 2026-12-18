---
id: "2026-ttt-discover"
title: "Learning to Discover at Test Time"
authors: "Mert Yuksekgonul, Daniel Koceja, Xinhao Li, Federico Bianchi, Jed McCaleb, Xiaolong Wang, Jan Kautz, Yejin Choi, James Zou, Carlos Guestrin, Yu Sun"
venue_year: "ICML 2026 Spotlight (arXiv:2601.16175)"
url: "https://arxiv.org/abs/2601.16175"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-TTT-Discover：《Learning to Discover at Test Time》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> **TTT-Discover** 将 `AlphaEvolve` 式的“冻结模型搜索代码”升级为**针对单个科学难题的测试时在线 RL 改权重**，仅凭开源模型 `gpt-oss-120b`（每题约 **`~$500`**）在数学 Erdős 问题、GPU 内核（A100 比第一名人类快 **>2×**）与 AtCoder 算法竞赛上连破 SOTA；但作者直言其本质是**放弃跨任务泛化、只为眼前一题做极值专化**，凸显了“单点在线学习”与“通用递归自我改进”的清晰分界。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Weights / Architecture` + `Code / Algorithm Artifacts`（在测试期对单个科学问题在线更新开源模型 LoRA 权重 `rank=32`，同时演化候选数学构造/GPU Triton 核/C++ 算法代码）
- **反馈/验证信号**：**严格连续且可程序化计算的硬验证器**（数学界限校验、硬件真机 GPU 耗时倒数、AtCoder 本地测试得分、单细胞 MSE 倒数；无效或超时直接奖励归 `0`，Table 1）
- **递归程度判断**：**L3 单问题在线测试时强化学习（Instance-Specific Online RL）**。以强消融直接证明“测试期在线更新权重 > 同预算冻结搜索（`No TTT` / `OpenEvolve` / `Best-of-25600`）”；但策略用完即弃、不跨问题泛化，外层优化规则固定。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **单问题测试时在线 RL 闭环（Algorithm 1, §3）**：不同于标准 RL 追求“平均期望回报与跨题泛化”，科学发现只追求“在当前单题撞出 1 个突破 SOTA 的极值解”。模型在线迭代 50 步（每步 512 rollouts、8 组×64，总计 25,600 采样，LoRA rank 32 仅做 1 步同策略梯度更新，成本约 **`~$500`/题**，§3.3）。
2. **自适应熵加权极值目标 $J_\beta(\theta)$（§3.2）**：用指数加权优势 $w_{\beta(s)}(a) \propto e^{\beta(s) R(s,a)}$ 叠加 KL 惩罚，并按起始状态自适应调节 $\beta(s)$（约束 KL 散度），把梯度集中到少数顶尖突破解而非平庸均值解。
3. **基于最大值的 PUCT 状态复用（§3.2）**：维护历史候选解缓冲区，用 $Q(s)$ 取**子代最大奖励**（而非均值）的 PUCT 策略挑选热启动状态，既延伸有效搜索步长，又靠探索项避免过早锁死局部最优。
4. **跨四大硬验证科学领域直面人类与闭源 AI 纪录（§4）**：全部尝试题目均完整报告（不挑好结果报），并邀请领域专家与竞赛主办方独立审阅源码。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测领域 / 任务 | 顶级人类 / 闭源 AI 基线 | TTT-Discover (`gpt-oss-120b`) | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| 数学：Erdős 最小重叠 (↓) & AC1 (↓) | Erdős: 人类 `0.380927` / AlphaEvolve `0.380924`；AC1: AlphaEvolve V2 `1.50317` | **Erdős `0.380876`；AC1 `1.50287`**（正文 `1.50286`） | Erdős 超越 AlphaEvolve 幅度是 AlphaEvolve 超人类的 **`16×`**（发现 600 段非对称构造）；但 **AC2 `0.9591` 未破 AlphaEvolve V2 `0.9610`** | Sec. 4.1, Table 2 |
| GPU 内核：GPUMode TriMul (↓, $\mu$s) | 人类第 1 名：A100 `4531.5` / H100 `1371.1`；同预算 `Best-of-25600` H100 `5390.3` | **A100 `2198.2` / H100 `1161.2`** / B200 `914.2` / MI300X `1555.7` | 仅用 H100 计时训练，A100 竟比第一名人类**快 >2×（省时 >50%）**，四卡全胜人类第 1（>15%）；但 **MI300X MLA-Decode 未显著胜人类第 1** | Sec. 4.2, Table 4–5 |
| H100 TriMul 关键消融（等预算 25,600） | `No TTT + PUCT` (`2060.70 µs`)；`Naive RL` (`5328.73 µs`)；`Best-of-N` (`5352.36 µs`) | **Full TTT-Discover (`1203.10 µs`)** | **铁证“在线改权重 > 冻结搜索”**：去掉在线梯度更新延迟恶化 **`+71%`**；去掉熵目标退至 `1985.67 µs`；去状态复用退至 `5274.03 µs` | Sec. 4.5, Table 8 |
| 算法竞赛 AtCoder (`ahc039` / `ahc058`, ↑) | 人类第 1：`566,997` / `847,674,723`；ShinkaEvolve `ahc039` 第 2 (`558,026`) | **`567,062` / `848,414,228`（双双第 1）** | 单开源模型双登顶，超越多闭源前沿集成的 ShinkaEvolve 与 ALE-Agent | Sec. 4.3, Table 6 |
| 单细胞 RNA-seq 去噪 (OpenProblems, ↑) | 人类 SOTA `MAGIC` (`0.64 / 0.64`)；`OpenEvolve` (`0.70 / 0.71`) | **PBMC `0.71` / Tabula `0.73`** | 指标登顶，但 MIT 评审专家（Prof. Eric Sun）警示：**基准分数提升不必然等于新生物学发现** | Sec. 4.4, Table 7 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI / Online Learning 的证据**：以严密等预算消融（Table 8）击破“冻结大模型靠提示搜索就够了”的假设，证明**推理期在线改权重**能让开源模型以 `$500` 级别成本反超闭源巨模搜索，直接反哺 AI 基础设施（GPU 算子优化）与科学发现。
- **暴露的瓶颈 / 反方证据**：
  1. **刻意牺牲泛化换单点极值**：作者在 Abstract 与 §3.1 明确点破，TTT-Discover 的权重更新**只服务于眼前这一道题**，无跨任务持续累积（策略用完即弃），因此属于“单点特化在线发现”而非通用 RSI。
  2. **强依赖连续硬标量验证器**：§6 `Future Work` 坦承当前仅适用于**连续可验证奖励**，面对稀疏/二值奖励或不可验证的开放科研问题尚无解。
  3. **代理指标与硬件噪声约束**：单细胞生物专家点评与原文免责声明直指“刷高代理指标 ≠ 真实科学洞见”；跨硬件训练（H200→MI300X MLA-Decode）因环境噪声未能显著超越顶级人类（Table 5）。

## 6. 可复用图表素材
- 原文 `Figure 1`（TriMul 在线步骤 0→49 奖励分布持续右移 vs Best-of-N 停滞）、`Table 2 / 4 / 6`（跨四领域横评）、`Table 8`（`Full 1203 µs` vs `No TTT 2060 µs` 等预算消融铁证）。

## 7. 可能的 Q&A 追问
- **Q**：TTT-Discover 用开源模型在线改权重直接击败 AlphaEvolve 和人类第一，这算不算已经实现了 L3→L4 的 RSI？
- **A**：它是迄今最强有力的**L3 强验证域在线学习突破**，但作者自己就在 §3.1 划清了边界：它的成功恰恰来自**放弃跨题泛化和持续累积**（只为当前一道连续可打分题烧 `$500` 做一次性极值特化，跑完就扔）。一旦进入稀疏奖励、非平稳多任务流或不可程序验证的开放科研，这套机制仍无法自动外推。
