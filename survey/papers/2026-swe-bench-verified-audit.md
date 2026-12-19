---
id: "2026-swe-bench-verified-audit"
title: "Why we no longer evaluate SWE-bench Verified"
authors: "OpenAI"
venue_year: "OpenAI 官方技术说明 2026"
url: "https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/"
module: "05-safety-and-thesis"
contributor: "tianrui"
verified: true
ppt_priority: "medium"
---

# 2026 SWE-bench Verified 复审：评测可靠性与公开数据暴露

[原文](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)，2026 年 2 月 23 日。已由组员人工对照原文核验。

## 1. 一句话核心结论

> OpenAI 在选取的 Verified 难题子集中发现测试或题意质量问题，同时报告了公开任务数据暴露的迹象，因而改用 SWE-Bench Pro public 跟踪模型发布评测。

## 2. 评测对象与 RSI 层级

- **测量对象**：用于软件修复 Agent 的固定公开题集质量，以及模型接触过已公开题目和解答的可能性。
- **验证信号**：工程师独立复审题意和测试设定；技术说明另报告模型输出中出现的任务特定信息。
- **递归程度判断**：这是评测质量审计，可用于限定 DGM、SICA、SSR 所引用历史分数的解释范围。

## 3. 审计与基准选择

1. 从 Verified 的 500 道题中，选择 OpenAI o3 在 64 次独立运行中不能稳定解决的 138 道，每题由至少六位有经验的工程师独立审查，再复审被标记的问题。
2. 检查题意是否支持测试真正要求的行为，并记录测试误拒功能上正确解法等问题。
3. 分开报告测试质量与数据暴露的证据。OpenAI 推荐 Pro public 作为当前发布评测替代，并指出它仍存在数据污染风险。

## 4. 关键评测结果

| 评测基准和指标 | 对照 | 本次结果 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| Verified 非随机抽取的 138 道难题，工程师审计 | 500 题是来源总体 | 审计子集的 59.4% 有实质性测试设计或题意问题 | 抽到的题占总体 27.6%，59.4% 只适用于本次选中的难题 | Too narrow and too wide tests |
| Verified 公开任务数据暴露 | 缺乏训练数据的完整独立记录 | 技术说明报告在所测模型上观察到任务特定信息记忆的迹象 | 作为数据暴露风险证据使用；文章未据此测得所有模型的训练集覆盖率 | Contamination、Discussion |

## 5. 局限与 RSI 启示

138 道题按 o3 表现筛选，59.4% 不能外推成全部 500 题的问题比例。历史论文在固定任务和相同配置下的组内变化仍可报告，但需用独立的新题或其他基准验证迁移，避免把 Verified 上的高分直接当成现实修复能力或递归能力。

## 6. 可复用图表素材

可根据审计小节绘制 500 题中选取 138 题，再统计子集内问题比例的分母示意图。

## 7. 可能的 Q&A 追问

- **问**：能否说 Verified 约六成题出错？
- **答**：59.4% 对应 o3 较难稳定解决而入选的 138 道题。报告未以随机抽样方式估计全量题的问题比例。
