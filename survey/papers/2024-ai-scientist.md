---
id: "2024-ai-scientist"
title: "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery"
authors: "Lu et al."
venue_year: "arXiv 2024"
url: "https://arxiv.org/abs/2408.06292"
module: "03-training-and-search"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2024 The AI Scientist v1：《The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery》

[原始来源](https://arxiv.org/abs/2408.06292)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 在给定机器学习模板下把构思、实验、写作与自动评审接进一次科研运行。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：选题、实验代码、结果与论文；人给定领域模板。
- **反馈／验证信号**：运行结果、文献新颖性检查和自动审稿。
- **递归程度判断**：实验可迭代，系统各阶段的控制流程固定。

## 3. 关键技术机制

1. 基于人工准备的起始模板提出方向，参考检索结果筛选构思。
2. 执行和修订实验，用输出和图表形成论文。
3. 另用 LLM 审稿器评分，并在历史审稿数据上单独校准评审。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| ICLR 2022 的 500 篇历史论文，审稿决策 balanced accuracy | GPT-4o 零样本 0.61 ± 0.04 | GPT-4o 单示例、@6 评审配置 0.65 ± 0.04 | 衡量评审器区分历史接收决策的表现 | §4、Table 1 |
| AI Scientist 生成论文的选例 | 无同一任务上的人类写作对照 | 论文给出 10 个选例和自动评分 | 作为生成能力案例，证据口径与历史评审校准不同 | §5、Table 2 |

## 5. 局限性与 RSI 启示

受研究模板限制。选例的 LLM 评审分和历史接收分类的准确率不等价于生成成果质量或独立复现率。

## 6. 可复用图表素材

Fig. 1 的端到端流程。Tables 1–2 适合对照两种评估对象。

## 7. 可能的 Q&A 追问

- **问**：审稿器在历史论文上有效，能证明它生成了可靠的新知识吗？
- **答**：历史评测衡量分类一致性，生成结论仍需要独立复现和核对实验。
