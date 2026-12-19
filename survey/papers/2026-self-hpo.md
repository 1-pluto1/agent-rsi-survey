---
id: "2026-self-hpo"
title: "Self-Evolving Coding Agents via Harness-Policy Optimization"
authors: "Wei et al."
venue_year: "arXiv 2026 (2026.10.16)"
url: "https://arxiv.org/abs/2610.22791"
module: "02-scaffold-self-mod"
contributor: "1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026 Self-HPO：《Self-Evolving Coding Agents via Harness-Policy Optimization》

[原文 v1](https://arxiv.org/html/2610.22791v1)（2026-10-16，MSR / UVA / CMU）。已对照 arXiv API 与 HTML 原文核验。

## 1. 一句话核心结论

> Self-HPO 打通了此前割裂的 **L2（外壳优化 H-step）与 L3（策略 RL P-step）** 交替协同闭环：由演化中的 `Qwen3.5-35B-A3B` 自己分析失败轨迹改写外壳、再在新外壳下做 RL，三项编程基准均分从 **`57.8%` 升至 `64.8%`**，超过单改外壳（`60.1%`）与单改权重（`61.9%`），且联合增益大于两者之和。

## 2. 所在 RSI 层级与问题定位

- **修改对象**：**L2 + L3 联合闭环**（提示/运行时外壳逻辑 + 策略模型权重）。
- **反馈信号**：容器执行与代码测试结果；上一轮 P-step 未解出的难题动态组成下一轮 H-step 搜索集。
- **递归程度判断**：用当前策略充当自身外壳提议者并协同更新权重，缓解“移动靶错配”；但 RL 算法与外层交替调度仍固定。

## 3. 关键技术机制

1. **H-step（Failure-Conditioned Harness Search）**：当前策略分析自身失败轨迹，提出针对性的提示或可执行运行时逻辑修订，按搜索集得分择优。
2. **P-step（Policy Optimization）**：在选定新外壳下收集 on-policy 轨迹做 RL 更新权重；本轮未解决的难题自动构成下一轮 H-step 搜索集。
3. **双对照设置**：区分 `Setting 1`（外接强模型 `Opus 4.8` 提议外壳）与 `Setting 2`（完全自改进：策略自身充当提议者）。

## 4. 关键实验结果

| 实验设置（基座 `Qwen3.5-35B-A3B`，3 项编程基准） | SWE-bench Verified | SWE-Multi（300 题 OOD） | 第 3 基准 | 三榜均分 | 原文出处 |
| --- | :---: | :---: | :---: | :---: | --- |
| Base（初始） | `61.0±0.2` | `54.2±0.3` | `58.3±1.2` | **`57.8±0.4`** | Main Table (§3.2) |
| **Setting 2 自改进**：仅 RLVR（Peng et al., 2026） | `67.5±0.8` | `56.3±1.0` | `61.8±1.3` | `61.9±0.6` | Main Table |
| **Setting 2 自改进**：仅 Self-Harness | `65.2±1.5` | `54.3±0.7` | `60.7±0.9` | `60.1±0.6` | Main Table |
| **Setting 2 自改进：Self-HPO** | **`69.5±0.9`** | **`59.7±0.8`** | **`65.2±1.4`** | **`64.8±0.6`** | Main Table |
| **Setting 1 外部提议（Opus 4.8）**：SFT | `65.0±1.1` | `49.6±0.8` | `49.1±0.6` | `54.6±0.5` | Main Table |
| **Setting 1 外部提议（Opus 4.8）**：Meta-Harness | `69.1±1.9` | `56.5±0.9` | `64.8±1.4` | `63.5±0.8` | Main Table |
| **Setting 1 外部提议（Opus 4.8）：HPO** | **`71.6±0.9`** | **`61.4±0.7`** | **`66.0±0.5`** | **`66.3±0.4`** | Main Table |

*(注：作者同时分析报告了优化后两组件各自与基座配对仍保增益，联合增益超过单项之和，且同时抬升 `pass@1` 与 `pass@k`；第 3 基准列名未在本轮摘录中单列核对，引用时暂称“3 项编程基准第 3 项”。)*

## 5. 局限性与 RSI 启示

外接更强 `Opus 4.8` 时 HPO（`66.3%`）仍高于纯自改进 Self-HPO（`64.8%`），说明**提议者自身能力仍是上限来源**；同时整体仍局限于有明确单测反馈的软件修复基准，且交替 H/P 轮次需额外 RL 训练与搜索算力。它是当前 **L2+L3 协同演化**的代表性正面实证。

## 6. 可能的 Q&A 追问

- **问**：Self-HPO 的 `+7.0 pp` 是否说明单模型完全脱离外部强模型也能无限进化？
- **答**：同表对比显示引入外部 `Opus 4.8` 作外壳提议者仍高出 `+1.5 pp`（`66.3%` vs `64.8%`），且实验仅覆盖固定轮次的 SWE 代码修复基准，尚未证明跨代非饱和加速。
