---
id: "2025-reasoningbank"
title: "ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory"
authors: "Ouyang et al."
venue_year: "arXiv 2025"
url: "https://arxiv.org/abs/2509.25140"
module: "01-framing"
contributor: "tianrui"
verified: true
ppt_priority: "medium"
---

# 2025 ReasoningBank：《ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory》

[原始来源](https://arxiv.org/abs/2509.25140)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 把成功和失败轨迹提炼为可检索的推理策略，能带来跨任务收益，但是否有益取决于如何处理失败经验。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：带标题、描述和内容的推理记忆条目。
- **反馈／验证信号**：LLM 对轨迹成败的判断以及基准提供的最终评测。
- **递归程度判断**：在线检索，并将新条目追加到库中；MaTTS 另增加测试时轨迹或推理预算。

## 3. 关键技术机制

1. 从任务流中的过往条目检索策略，把它们交给执行 Agent。
2. 对成功轨迹提取可复用策略，从失败轨迹提取应避免的做法。
3. MaTTS 另行比较并行轨迹和顺序反思，采用各论文报告的采样口径。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| WebArena 684 题，Gemini 2.5 Flash，任务成功率 | 无记忆 40.5%；AWM 44.1% | 48.8% | 相对无记忆 +8.3 个百分点 | Table 1 |
| WebArena Shopping，Gemini 2.5 Flash | ReasoningBank 仅成功轨迹 46.5% | 加入失败轨迹 49.7% | +3.2 个百分点；同样加入失败轨迹的 AWM 从 44.4% 下降到 42.2% | Fig. 7 |
| WebArena 684 题，Gemini 2.5 Flash | ReasoningBank 48.8% | 加 MaTTS 51.8% | 每题并行采样 k=5，表中报告 pass@1 | Table 1 |
| 论文推理开销实验，每任务平均总 token | 无记忆 50,847.4；AWM 59,372.8 | ReasoningBank 53,054.5 | 较无记忆约 +4.3%，统计含评判与记忆提取 | Appendix C.2、Table 5 |

## 5. 局限性与 RSI 启示

失败轨迹对不同记忆设计可能有相反影响。动作步数下降可以和每题总 token 上升同时出现。Table 5 分开计量生成、评判和提取，只适用于表列的 ReasoningBank 配置，MaTTS 的总预算需单列。该文在线任务流也需要与固定记忆库实验区分。

## 6. 可复用图表素材

Fig. 7 适合展示同样加入失败轨迹，两个方法的收益方向各异。

## 7. 可能的 Q&A 追问

- **问**：额外采样和记忆本身的收益怎么区分？
- **答**：Table 1 分别报告无记忆、ReasoningBank 与加 MaTTS 三组。比较方法时要标注各组推理预算。
