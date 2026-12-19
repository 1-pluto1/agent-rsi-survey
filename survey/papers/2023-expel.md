---
id: "2023-expel"
title: "ExpeL: LLM Agents Are Experiential Learners"
authors: "Zhao et al."
venue_year: "arXiv 2023"
url: "https://arxiv.org/abs/2308.10144"
module: "01-framing"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2023 ExpeL：《ExpeL: LLM Agents Are Experiential Learners》

[原始来源](https://arxiv.org/abs/2308.10144)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 把跨任务的通用规则和检索到的成功轨迹一起放进上下文，能让 Agent 在新任务上利用过去经验。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：自然语言经验规则和成功轨迹示例。
- **反馈／验证信号**：各环境给出的任务是否完成等反馈。
- **递归程度判断**：从训练任务积累经验，推理时检索或注入；基础动作模型保持固定。

## 3. 关键技术机制

1. 先收集成功和失败轨迹，包括对失败任务的额外尝试。
2. 用成败配对和成功轨迹批次提炼规则，对已有规则执行新增、编辑或删除。
3. 评测时给 ReAct 动作模型加入规则和检索出的相关成功示例。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| ALFWorld，任务成功率 | Reflexion 第三轮 54% | ExpeL 59% | 来自 ExpeL 自己的对照。ExpeL 在所留出的评测题上按单次尝试计分 | §4、Fig. 5 |
| ALFWorld，单组件消融 | 仅规则 50% | 仅轨迹 55% | 同基准下轨迹组件更强 | §4、Fig. 5 |
| HotpotQA，单组件消融 | 仅轨迹 31% | 仅规则 36% | 组件效果随任务而变 | §4、Fig. 5 |

## 5. 局限性与 RSI 启示

原文 Appendix D.1 称采用四折验证，并描述一半数据学习、另一半评测、再交换。ALFWorld 使用此前 ReAct 和 Reflexion 所用的 134 道可解任务。ExpeL 的 59% 对 Reflexion 第三轮 54% 属于该文 Fig. 5 的对照，Reflexion 原论文另有更长的同题累计曲线。比较时要记录学习划分、评测题重试机会及构建经验库的成本。

## 6. 可复用图表素材

Fig. 1 的经验收集、提炼和检索；Fig. 5 的组件比较。

## 7. 可能的 Q&A 追问

- **问**：59% 对 54% 能直接归因给规则提炼吗？
- **答**：不能从跨协议对照单独归因。看论文中只保留规则或只保留轨迹的消融。
