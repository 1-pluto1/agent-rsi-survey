---
id: "2025-swe-bench-live"
title: "SWE-bench Goes Live!"
authors: "Zhang et al."
venue_year: "arXiv 2025"
url: "https://arxiv.org/abs/2505.23419"
module: "05-safety-and-thesis"
contributor: "tianrui"
verified: true
ppt_priority: "archive"
---

# 2025 SWE-bench-Live：《SWE-bench Goes Live!》

[原始来源](https://arxiv.org/abs/2505.23419)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 持续收集近期 issue 并构建可执行环境，用更广的仓库和更新的任务检验修复能力。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：可更新的公开题集。
- **反馈／验证信号**：测试通过率，另报补丁应用率和文件定位成功率。
- **递归程度判断**：单次任务评测，提供按版本和时间切片观察的证据。

## 3. 关键技术机制

1. 从更新的 issue 和关联 PR 自动构造任务，初始发布 1,319 题、93 个 Python 仓库。
2. 每题配置独立执行环境，另提供平衡月份的 300 题 Lite。
3. 对 OpenHands、SWE-Agent 和 Agentless 报告 resolve rate，并做相同配置的跨集比较。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| Verified 与 Live 初始全量，resolve rate | Verified 43.20% | Live 19.25% | 同一 OpenHands + Claude 3.7 Sonnet 配置；Lite 为 17.67% | §4.2、Tables 3–4 |

## 5. 局限性与 RSI 启示

同配置的落差也可能来自仓库覆盖、题目难度和时效性等多种差异，单凭分差无法量化训练污染。持续更新时要记录截止日期及 Full/Lite。

## 6. 可复用图表素材

Tables 3–4 对比 Lite 与 Full；§4.2 给出同配置的 Verified 对照。

## 7. 可能的 Q&A 追问

- **问**：Live 的低分足以证明旧题泄漏吗？
- **答**：它表明换到近期、不同分布的任务会掉分；污染要有独立证据。
