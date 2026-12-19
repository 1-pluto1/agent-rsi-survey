---
id: "2025-agent-laboratory"
title: "Agent Laboratory: Using LLM Agents as Research Assistants"
authors: "Schmidgall et al."
venue_year: "arXiv 2025"
url: "https://arxiv.org/abs/2501.04227"
module: "03-training-and-search"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2025 Agent Laboratory：《Agent Laboratory: Using LLM Agents as Research Assistants》

[原始来源](https://arxiv.org/abs/2501.04227)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 用可插入人工反馈的科研流程，把纯自动运行与人机协作放在同一框架里比较。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：给定选题下的实验代码与报告。
- **反馈／验证信号**：程序执行结果、自动评审和人工反馈。
- **递归程度判断**：反馈可在单项目各阶段进入，固定框架负责组织流程。

## 3. 关键技术机制

1. 由人给出科研想法，分阶段执行文献调研、实验和报告写作。
2. 实验与论文生成各有迭代工具，支持独立运行和 co-pilot 两种模式。
3. 用自动评审和外部人工评审分别验证产出。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| 生成论文，外部人工评审总体分 | 自主模式 | co-pilot | 人工指导下总体分提高 0.58 分 | §4、Fig. 7 |
| 生成论文，自动评审与人类评审的整体均分 | 人类 3.8/10 | 自动 6.1/10 | 同类报告的口径差异表明自动评审可能偏乐观 | §4、Fig. 6 |

## 5. 局限性与 RSI 启示

人类提供方向以及阶段性反馈。自动及人工评分是两种测量，组间变化也可能受参与者时间和选题差异影响。

## 6. 可复用图表素材

Fig. 7 比较自主与 co-pilot；Fig. 6 比较评分器。

## 7. 可能的 Q&A 追问

- **问**：同一次研究中接入反馈算不算跨轮 RSI？
- **答**：可以作为人机协作改进的证据。它未测下一项目的改进器性能。
