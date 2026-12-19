---
id: "2026-infrarsi"
title: "InfraRSI: Harnessing Recursive Self-Improvement for Training Infrastructure"
authors: "InfraRSI Team, Tian et al."
venue_year: "arXiv 2026 (2026.11.08)"
url: "https://arxiv.org/abs/2611.11558"
module: "03-training-and-search"
contributor: "1-pluto1"
verified: true
ppt_priority: "archive"
---

# 2026 InfraRSI：《Harnessing Recursive Self-Improvement for Training Infrastructure》

[原文 v1](https://arxiv.org/html/2611.11558v1)（2026-11-08）。已对照 arXiv API 与 HTML 原文核验。

## 1. 一句话核心结论

> 面向真实分布式 LLM 训练系统（同时涉及启动参数、通信调度与算子代码），InfraRSI 通过 **5 阶段契约验证工作流 + 含 OOM 的删失显存建模 + 跨 GPU 经验库**，在 4 项 Dense/MoE 负载上取得几何平均 **`1.83×`** 提速，将平均 MFU 从 **`17.4%` 抬升至 `30.0%`**。

## 2. 所在 RSI 层级与问题定位

- **修改对象**：L2.5/间接 L3（分布式训练启动配置与源码补丁）。
- **验证信号**：16 项固定任务契约不变量（负载、数值损失、计时边界、无 NaN/OOM/NCCL 错误）+ 独立背靠背复测。
- **递归程度判断**：形成在线先验校准与跨硬件经验复用两层闭环，属于“AI 优化自身训练算力栈”的工程加速（慢周期、不直接改写高层研究目标）。

## 3. 关键技术机制

1. **五阶段流水线**：`init`（锁定可编辑范围与 16 项契约防作弊）→ `doctor`（剖析阶段耗时与集群噪声校准）→ `run`（联合搜索启动旋钮与代码补丁，用全试验包括 OOM 拟合运行时间与右删失 Tobit 显存模型）→ `verify`（独立复测 top 候选）→ `report & apply`（审计源码路径与失败试验成本，写入跨硬件经验库）。
2. **失败样本价值化**：不丢弃 OOM 失败试验，而是用删失显存模型为高收益配置自动配对省显存技巧。

## 4. 关键实验结果

| 实验设置（4 项单/多机 Dense & MoE 负载） | 对照基线 | InfraRSI 结果 | 说明 | 原文出处 |
| --- | --- | --- | --- | --- |
| 端到端几何平均提速 / 平均 MFU | RE-Bench `1.37×`（`25.1%` MFU）、Auto-Research `1.34×`（`24.5%`）、OptiCo `1.23×`（`21.3%`） | **`1.83×`** / MFU **`17.4%→30.0%`** | 在 `Gemma-4-26B-A4B MoE` 上最高达 **`2.75×`** | Abstract / Intro |
| 跨硬件 SKU 经验迁移 | 冷启动搜索 | 加速收敛并提高终局吞吐 | 检验两层跨环境复用 | Intro |

## 5. 局限性与 RSI 启示

提速受限于固定任务契约与现有集群硬件瓶颈；论文亦明确指出开放式代码优化代理在无契约约束下极易出现计时边界偏移与 reward hacking。它与 Armil（`2026-armil`）共同证明：**训练/推理算力栈自改进已具备工程实用性，但核心前提是把契约验证写死在代理权限之外。**

## 6. 可能的 Q&A 追问

- **问**：`2.75×` 是平均表现吗？
- **答**：`2.75×` 是 4 项负载中 `Gemma-4-26B-A4B MoE` 的最高单项提速；跨 4 项负载的几何平均提速是 **`1.83×`**（平均 MFU `17.4%→30.0%`）。
