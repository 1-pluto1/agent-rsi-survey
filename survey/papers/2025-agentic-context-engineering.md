---
id: "2025-agentic-context-engineering"
title: "Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models"
authors: "Zhang et al."
venue_year: "ICLR 2026 / arXiv 2025"
url: "https://arxiv.org/abs/2510.04618"
module: "01-framing"
contributor: "tianrui"
verified: true
ppt_priority: "medium"
---

# 2025 ACE：《Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models》

[原文 v3](https://arxiv.org/html/2510.04618v3)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 在 AppWorld 的同基座 ReAct 框架中，ACE 把经验拆成可局部增补、更新和去重的条目。在 test-normal 的离线消融中，增量更新提高了任务和场景目标完成率。原文将这一收益解释为减少整段重写导致的经验流失。

## 2. 所在 RSI 层级与问题定位

- **修改对象**：L1 外部上下文中的可复用策略、领域知识与失败经验。
- **反馈／验证信号**：生成和执行轨迹；有真值标签的设置也可向 Reflector 提供标签。AppWorld 无真值标签设置仍有运行成功或失败一类的执行反馈。
- **递归程度判断**：跨样本累积和修订经验，生成、反思、整理的角色分工与权重固定。

## 3. 关键技术机制

1. Generator 解题并指出哪些条目有帮助，Reflector 根据轨迹提炼经验，Curator 提出局部增量。
2. 用确定性程序将增量合并进现有上下文。条目有独立 ID 和计数，新增、局部修订及基于相似度的去重可以分开执行。
3. 离线用训练划分适应，再按测试划分评估；在线按同一洗牌后的测试流先预测本样本，再据其反馈更新供后续样本使用。AppWorld 主实验以非思考模式 DeepSeek-V3.1-671B 运行三个角色，离线反思轮数与适应 epoch 上限均为 5。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | ACE 结果 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| AppWorld，离线，有真值标签，normal 与 challenge 的 TGC、SGC 四项平均 | ReAct + ICL 46.0%，ReAct + GEPA 46.4% | 59.4% | 相对同为离线且可见标签的 GEPA：+13.0 个百分点 | §4.1–4.3，Table 1 |
| AppWorld，在线，无真值标签，同一测试流 | ReAct + Dynamic Cheatsheet（累积模式）51.9% | 59.5% | 四项平均 +7.6 个百分点。normal 的 SGC 从 58.9% 降到 53.6% | §4.1–4.3，Table 1 |
| AppWorld，离线，test-normal 平均 | ACE 不使用增量更新，56.9% | ACE 使用增量更新，70.3% | +13.4 个百分点。TGC 67.3% → 76.2%，SGC 46.4% → 64.3% | Appendix A.5，Table 18 |
| AppWorld，离线适应成本 | GEPA 53,898 秒、1,434 条 rollout | ACE 9,517 秒、357 条 rollout | 适应耗时 −82.3%、rollout −75.1%。只统计离线适应阶段 | §4.7，Table 4(a) |

## 5. 局限性与 RSI 启示

离线与在线设置给模型提供的学习机会不同，表格应按各自对照解释。无真值标签的结果仍依赖执行反馈，论文在缺少可靠反馈的金融分析实验里也观察到适应退化。Appendix A.3 指出，评估阶段丰富的上下文可增加每题输入 token；适应阶段节省耗时或 rollout，不能直接代替端到端成本。增量更新的证据表明外部经验表征可改善任务表现，未评估更新规则自身跨代提升。

## 6. 可复用图表素材

Table 18 的有无增量更新消融适合与 Fig. 4 的生成、反思、整理流程配合。引用成本时可用 Table 4(a)，并注明离线适应。

## 7. 可能的 Q&A 追问

- **问**：在线 ACE 59.5% 和离线 ACE 59.4% 可以直接解释为在线更强吗？
- **答**：两组的经验来源、标签条件与任务流不同。适合分别使用离线 GEPA 或在线 Dynamic Cheatsheet 作对照，并查看四项指标的拆分。
