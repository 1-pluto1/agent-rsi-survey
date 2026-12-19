---
id: "2023-swe-bench"
title: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
authors: "Jimenez et al."
venue_year: "arXiv 2023"
url: "https://arxiv.org/abs/2310.06770"
module: "05-safety-and-thesis"
contributor: "tianrui"
verified: true
ppt_priority: "low"
---

# 2023 SWE-bench：《SWE-bench: Can Language Models Resolve Real-World GitHub Issues?》

[原始来源](https://arxiv.org/abs/2310.06770)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 用真实 GitHub issue、出题时的仓库快照与回归测试，评估模型能否提交可通过测试的修复。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：固定题集，无在线更新的 Agent 状态。
- **反馈／验证信号**：FAIL_TO_PASS 和 PASS_TO_PASS 用例共同判分。
- **递归程度判断**：衡量单次 issue 修复能力，可用于自改前后对照。

## 3. 关键技术机制

1. 从真实 issue 及其关联 PR 构造任务，给定问题描述和旧仓库版本。
2. 运行修复测试与原有回归测试；二者都通过才把该实例记为 resolved。
3. 原论文包括 BM25 文件检索与 oracle 文件上下文等输入条件；采用论文原有设置解释历史分数。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| 原版 2,294 题，BM25 检索条件下的 resolve rate | 论文比较 Claude 2、GPT 系列与 SWE-Llama | Claude 2 在 27k 上下文条件下 1.96% | 原始基准发布时的结果 | Table 2 |

## 5. 局限性与 RSI 启示

原始 Python 题集覆盖 12 个仓库，测试与 issue 描述的质量会影响可解性。写综述时同时记录版本、工具框架和预算。

## 6. 可复用图表素材

Table 1 的任务规模统计；Table 2 的原版结果。

## 7. 可能的 Q&A 追问

- **问**：Resolved 的分母是什么？
- **答**：全部纳入评测的实例数；未能生成可应用补丁也属于未解决。
