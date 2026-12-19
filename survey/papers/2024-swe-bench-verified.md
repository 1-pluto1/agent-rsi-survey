---
id: "2024-swe-bench-verified"
title: "Introducing SWE-bench Verified"
authors: "Chowdhury et al."
venue_year: "OpenAI 官方技术说明 2024"
url: "https://openai.com/index/introducing-swe-bench-verified/"
module: "05-safety-and-thesis"
contributor: "tianrui"
verified: true
ppt_priority: "low"
---

# 2024 SWE-bench Verified：《Introducing SWE-bench Verified》

[原始来源](https://openai.com/index/introducing-swe-bench-verified/)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 从原版筛出 500 条人工检查过的任务，降低题意不清和测试误拒合理修复造成的误差。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：固定题集，无 Agent 更新。
- **反馈／验证信号**：修复测试与回归测试；开发者先检查题意和测试范围。
- **递归程度判断**：单次任务评测，可作为论文中初始、后续 Agent 的共同标尺。

## 3. 关键技术机制

1. 多名有 Python 经验的开发者独立标注题意、测试适用性和难度。
2. 筛掉严重歧义或可能误拒正确补丁的题目，形成固定 500 题。
3. 提供标准化容器评测，减少环境部署带来的差异。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| 同一 GPT-4o / Agentless 组合，resolve rate | 原版 SWE-bench 16% | Verified 33.2% | Agent 相同、评测集改变；两数展示评测口径影响 | 官方说明 Performance on SWE-bench Verified |

## 5. 局限性与 RSI 启示

静态公开子集仍可能受模型训练数据、题库熟悉度和仓库分布影响。人工筛选主要解决可解性和测试公平性。

## 6. 可复用图表素材

官方难度分布图适合解释筛选如何改变所评估的任务。

## 7. 可能的 Q&A 追问

- **问**：Verified 的 33.2% 是否说明模型进步？
- **答**：官方比较固定了 Agent 组合，改变的是评测题集。
