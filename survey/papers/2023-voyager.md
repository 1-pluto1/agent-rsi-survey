---
id: "2023-voyager"
title: "Voyager: An Open-Ended Embodied Agent with Large Language Models"
authors: "Wang et al."
venue_year: "arXiv 2023"
url: "https://arxiv.org/abs/2305.16291"
module: "01-framing"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2023 Voyager：《Voyager: An Open-Ended Embodied Agent with Large Language Models》

[原始来源](https://arxiv.org/abs/2305.16291)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 在 Minecraft 中把通过反馈验证的行为保存成可执行技能，并在新任务中检索和组合。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：由可执行代码组成的持久技能库。
- **反馈／验证信号**：游戏状态、运行错误以及模型自检。
- **递归程度判断**：技能会持续积累和调用，生成与检索的外部流程和模型权重保持固定。

## 3. 关键技术机制

1. 自动课程根据当前进度选择探索目标。
2. Agent 生成和修订可执行程序，结合游戏执行结果判断是否完成。
3. 成功程序存入技能库，后续按任务检索并组合调用。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| Minecraft 探索，160 次提示迭代内的独特物品 | 论文比较 AutoGPT、ReAct、Reflexion 等 | Voyager 发现 63 种 | 相对文中对照约 3.3 倍 | §3.3、Fig. 1 |
| 新 Minecraft 世界，4 项未见任务，各 3 次，50 次提示上限 | 无技能库 Voyager 钻石镐 2/3，其余三项 3/3；ReAct、Reflexion、AutoGPT 四项均 0/3 | 完整 Voyager 四项均 3/3；金剑平均提示轮数 30 → 18 | 有无技能库比较可见成功或效率变化。AutoGPT 加库后四项中三项至少成功 1 次 | §3.3、Table 2 / Fig. 8 |

## 5. 局限性与 RSI 启示

评测换地图并清空物品栏，游戏和工具接口保持固定。无库版本三项同样达到 3/3，技能库的独立贡献应依据有无库对照和移植结果判断。技能以代码形式写入可调用工具库存，课程、生成与取用流程仍固定，这为区分扩充工具库存和改写 Agent 的执行或改进机制提供了例子。

## 6. 可复用图表素材

Fig. 1 的探索比较；方法总览图可说明课程、技能库和反馈如何衔接。

## 7. 可能的 Q&A 追问

- **问**：技能是代码，为什么还能和经验记忆放在一起比较？
- **答**：看代码进入哪里。Voyager 的代码作为可检索技能被执行，DGM 的变更可以进入 Agent 自身程序。
