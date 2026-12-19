---
id: "2026-anthropic-when-ai-builds-itself"
title: "When AI builds itself"
authors: "Favaro and Clark (The Anthropic Institute)"
venue_year: "Anthropic Institute 报告 2026 (upd. 2026.09.18)"
url: "https://www.anthropic.com/institute/recursive-self-improvement"
module: "05-safety-and-thesis"
contributor: "1-pluto1"
verified: true
ppt_priority: "medium"
---

# 2026 Anthropic Institute：《When AI builds itself》

[官方原文](https://www.anthropic.com/institute/recursive-self-improvement)（Marina Favaro & Jack Clark，更新于 2026-09-18）。已直接抓取官方页面核验。

## 1. 一句话核心结论

> Anthropic 披露截至 2026 年 5 月其合并进主干代码库的代码超 **`80%`** 由 Claude 编写、人均季度代码交付达 2021–2025 的 **`8×`**，但作者同时明确提醒该行数指标**“几乎肯定高估了真实生产力增益”**，并定调：**“我们尚未抵达（RSI），且它并非必然。”**

## 2. 评测对象与 RSI 层级

- **测量对象**：前沿实验室内部工程代码产出占比与研发周期变化（辅以 METR 趋势解读）。
- **递归程度判断**：属于**人类监督主导的 AI 辅助工程加速**，非自主设计下一代模型的无界 RSI。

## 3. 关键核验数据与作者自我限定

| 观测指标（口径） | 报告数据 | 作者自身限定 |
| --- | --- | --- |
| 合并至主干生产代码库中归因于 Claude 的代码行占比（2026.05） | **`>80%`**（2025.02 Claude Code 发布前为低个位数） | 比员工自报（`≥90%` 含脚本/实验代码）更保守，仅计生产主干合并行 |
| 工程师人均季度交付代码量（2026 Q2 vs 2021–2025） | **`8×`** | 原文直言该数值 *"almost certainly an overstatement of the true productivity gain"*（行数≠有效研发突破） |
| 总体判断与治理警示 | *"We are not there yet, and recursive self-improvement is not inevitable."* | 若实现全自主 RSI，将放大安全/监控/失控风险 |

## 4. 局限性与 RSI 启示

代码行占比高与 METR Dev RCT（`+19%` 减速）并不矛盾——两者测量的不是同一人群、工具代际与分母（资深外部开源维护者使用早期 2025 工具 vs 内部高算力 Claude 生态与 2026 模型）。应与 `2026-openai-jagged-frontier`、`2026-metr-anthropic-rd-review` 与 `2025-metr-dev-rct` 并置解读，绝不将“80% 代码由 AI 写”等同于“80% 研发已全自动”。

## 5. 可能的 Q&A 追问

- **问**：Anthropic 说 `80%+` 合并代码是 Claude 写的，且代码量 `8×`，这算不算 RSI 已经实现？
- **答**：原文自己就否定了这一推论——既提示 `8×` 行数指标几乎肯定高估真实生产力，又明确指出 *"We are not there yet"*。
