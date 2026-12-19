---
id: "2024-agent-workflow-memory"
title: "Agent Workflow Memory"
authors: "Wang et al."
venue_year: "arXiv 2024"
url: "https://arxiv.org/abs/2409.07429"
module: "01-framing"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2024 Agent Workflow Memory：《Agent Workflow Memory》

[原始来源](https://arxiv.org/abs/2409.07429)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 从过往网页任务中归纳可复用的工作流，能提高浏览任务成功率，也能缩短成功轨迹。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：供 Agent 在上下文中使用的工作流；论文另评估了会改变动作空间的变体。
- **反馈／验证信号**：网页任务执行结果，在线和离线路径采用各自的经验来源。
- **递归程度判断**：在线设置会随任务流更新记忆，工作流提炼程序保持固定。

## 3. 关键技术机制

1. 把任务轨迹归纳为通用步骤，减少对某个网页实例的依赖。
2. 离线从训练样例提炼，在线从先前测试查询的经验归纳；两种协议分别报告。
3. 把归纳的步骤放入后续 Agent 上下文，主要实验维持浏览框架和动作接口。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| WebArena，GPT-4，在线整题成功率 | BrowserGym（HTML 与 AX 树）23.5%；仅 AX 树 15.0% | 35.5% | 较标准 BrowserGym +12.0 个百分点，较相同 AX 树输入的对照 +20.5 个百分点 | §3.1、Table 1 |
| WebArena，GPT-4，成功任务平均步数 | BrowserGym ax-tree 7.9 步 | 5.9 步 | 少 2.0 步；步数基线是 ax-tree 版本 | §3.1、Table 1 |
| Mind2Web，GPT-4，跨网站 Step SR／整题 SR | MindAct* 30.1%／2.0% | 在线 AWM 33.9%／1.6% | 步骤 +3.8 个百分点，整题 −0.4 个百分点 | §3.2、Table 4 |
| Mind2Web，GPT-4，跨领域 Step SR／整题 SR | MindAct* 18.6%／1.0% | 在线 AWM 35.5%／1.7% | 步骤 +16.9 个百分点，整题 +0.7 个百分点 | §3.2、Table 4 |

## 5. 局限性与 RSI 启示

WebArena 仅报告在线 AWM，按网站分组并流式归纳工作流。Mind2Web 按步骤和整题报告成功率，在线 AWM 的跨网站步骤成功率上升时，整题表现略降。MindAct* 沿用原文 Table 4 的对照标记。

## 6. 可复用图表素材

Tables 1、4 分别展示执行与跨划分评测。

## 7. 可能的 Q&A 追问

- **问**：工作流复用等于自动改写 Agent 吗？
- **答**：主结果使用归纳的工作流引导同一执行框架。论文另列动作空间变体，比较时需要标明。
