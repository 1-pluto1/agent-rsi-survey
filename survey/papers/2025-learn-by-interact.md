---
id: "2025-learn-by-interact"
title: "Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments"
authors: "Su et al."
venue_year: "arXiv 2025"
url: "https://arxiv.org/abs/2501.10893"
module: "01-framing"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2025 Learn-by-interact：《Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments》

[原文 v1](https://arxiv.org/html/2501.10893v1)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 同一批由环境交互反向构造的合成轨迹，既可作为固定权重模型的上下文示例，也可供监督微调。WebArena 的同规模跨站点实验对这两条使用路径分别报告了迁移结果。

## 2. 所在 RSI 层级与问题定位

- **修改对象**：上下文学习分支将检索出的任务—轨迹示例放入上下文（L1）。监督微调分支使用动作预测样本更新模型权重（L3）。
- **反馈／验证信号**：根据实际得到的环境状态回推任务指令，以去重和 LLM 委员会检查筛选训练示例。评测成功由各基准单独判定。
- **递归程度判断**：自动生成环境相关的适应数据；论文比较固定的合成、检索和训练流程，未检验这些流程是否由系统自身跨代改进。

## 3. 关键技术机制

1. 基于现有文档等资源提出初始任务，让 Agent 在实验环境中交互。再按实际到达的状态反推与子轨迹匹配的指令，提高可用样本比例。
2. 用重复状态过滤及 LLM 委员会的一致性检查筛掉低质量样本。
3. 在上下文学习分支中，结合当前观测的匹配和模型生成检索查询选取示例。监督微调分支则将同类样本整理成动作预测训练对。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | Learn-by-interact 结果 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| WebArena，Claude-3.5-Sonnet，解决率，固定权重 ICL | 无适应 35.8%，同表 LATS 41.3% | 48.0% | 较无适应 +12.2 个百分点，较同表 LATS +6.7 个百分点 | §3.4–3.5，Table 2 |
| WebArena，Claude-3.5-Sonnet，检索消融，解决率 | 仅观测检索 42.5%，仅模型检索 44.8% | 两者结合 48.0% | 较仅模型检索 +3.2 个百分点 | §4.2，Table 4 |
| WebArena CMS 留出测试，Claude-3.5-Sonnet，固定权重 ICL | 无适应 26.0%；同规模且包含 CMS 的合成数据 29.2% | 排除 CMS 的合成数据 28.3% | 较无适应 +2.3 个百分点，较包含 CMS −0.9 个百分点 | Appendix H，Table 7 |
| WebArena CMS 留出测试，Codestral-22B，SFT 分支 | 无适应 3.3%；同规模且包含 CMS 的合成数据 17.6% | 排除 CMS 的合成数据 12.6% | 较无适应 +9.3 个百分点，较包含 CMS −5.0 个百分点 | Appendix H，Table 7 |

## 5. 局限性与 RSI 启示

CMS 留出检验适合说明跨站点迁移，仍处在同一 WebArena 任务框架中。ICL 会额外检索及生成查询，监督微调另有数据构建和训练开销。两组 CMS 结果各用不同基座，因此不能以分差归因于是否修改权重。作者在 §3.4 将 WebArena 的模糊匹配评委换成 Claude-3.5-Sonnet，所以适合同表对照，与其他论文的 WebArena 数字并列时应注明评分差异。数据合成与筛选需要较多 LLM 调用，并依赖可用环境文档。

## 6. 可复用图表素材

Algorithm 1 和 2 展示反向构造及检索。Appendix H 的 Table 7 可展示相同合成数据规模下的跨站点迁移。

## 7. 可能的 Q&A 追问

- **问**：如何确定跨站点提升来自经验而非仅仅增加样本量？
- **答**：Appendix H 将涵盖 CMS 的全站合成数据下采样到与排除 CMS 的数据同规模。两种数据各自在同一基座、同一路径下比较。
