---
id: "2025-swe-bench-pro"
title: "SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?"
authors: "Deng et al."
venue_year: "arXiv 2025"
url: "https://arxiv.org/abs/2509.16941"
module: "05-safety-and-thesis"
contributor: "tianrui"
verified: true
ppt_priority: "medium"
---

# 2025 SWE-Bench Pro：《SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?》

[原始来源](https://arxiv.org/abs/2509.16941)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 用更多语言和较复杂的真实改动评估软件工程能力，明确区分公开、商业和未公开留出划分。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：固定版本中的三类明确划分。
- **反馈／验证信号**：人工检查题意和修复测试，单次 resolve rate。
- **递归程度判断**：衡量给定任务和输入条件下的修复；跨划分结果需分开。

## 3. 关键技术机制

1. 汇集 41 个仓库的 1,865 道题，公开 731、商业 276、留出 858。
2. 人工补充问题描述、需求与接口信息，检查测试范围和执行稳定性。
3. 主要结果用 SWE-Agent，单次尝试并规定工具回合上限。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| SWE-Agent + GPT-5 (high)，单次 resolve rate | 公开集 41.8% | 商业集 15.7% | 同一模型的不同划分，留出集未在此表评估 | §5、Tables 1–2 |
| 公开集，GPT-5 (high)，附加预算约束的题意实验 | 仅 problem statement 8.40% | 附加 requirements 和 interface 25.9% | 两组均限制 50 个工具回合与 2 美元，预算口径与公开主表不同 | §6、Table 3 |

## 5. 局限性与 RSI 启示

复杂任务与隐藏划分能补充 Verified，但给了多少需求信息会明显影响成绩。论文主表的商业集成绩不能代替 858 道留出题的绩效。

## 6. 可复用图表素材

Tables 1–3 可分别说明数据划分和输入规范的影响。

## 7. 可能的 Q&A 追问

- **问**：SSR 用了 Pro，评估覆盖了全部 1,865 题吗？
- **答**：SSR §3.1 报告使用公开的 731 题。引用时写 Pro public。
