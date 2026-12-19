---
id: "2023-mlagentbench"
title: "MLAgentBench: Evaluating Language Agents on Machine Learning Experimentation"
authors: "Huang et al."
venue_year: "arXiv 2023"
url: "https://arxiv.org/abs/2310.03302"
module: "03-training-and-search"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2023 MLAgentBench：《MLAgentBench: Evaluating Language Agents on Machine Learning Experimentation》

[原始来源](https://arxiv.org/abs/2310.03302)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 用明确的起始代码、任务目标和外部评估，测 Agent 是否真能改进机器学习实验结果。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：固定目标下的实验脚本和结果。
- **反馈／验证信号**：每任务的指定指标与相对起始代码表现。
- **递归程度判断**：测单任务内的实验改进，可以作为跨轮研究系统的执行侧参照。

## 3. 关键技术机制

1. 13 个 ML 任务提供任务目标、起始文件与评估器。
2. 以 ReAct 风格 Agent 读取实验状态，规划、编辑、运行、分析。
3. 对多个基座重复试验，单独报告达到阈值的比例和有效提交上的改进幅度。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| 13 项任务，各任务每模型 8 次，成功率以相对起始代码提升 10% 为阈值 | 同一框架 GPT-4-turbo 26.0% | Claude 3 Opus 37.5% | 比较的是基座在同一研究框架中的改进成功率 | §4、Table 3 |
| 同一 13 项任务，Claude 3 Opus | AutoGPT 33.7% | 论文 Agent 37.5% | 固定基座后比较研究框架 | Table 5 |

## 5. 局限性与 RSI 启示

任务范围是执行指定实验目标。平均成功率掩盖任务差异，且更长运行并非每个模型都受益。若要评估科研链的传承，需要另看是否使用前序项目成果。

## 6. 可复用图表素材

Fig. 1 展示任务结构；Tables 3、5 区分换基座和换框架。

## 7. 可能的 Q&A 追问

- **问**：它和 PaperBench 待测目标有什么差别？
- **答**：MLAgentBench 要提高起始实现的指定指标，PaperBench 评估执行既有研究复现要求。
