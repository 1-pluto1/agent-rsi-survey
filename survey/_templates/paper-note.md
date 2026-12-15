---
id: "YYYY-shortname"          # 与文件名、papers.bib 中的 citation key 保持一致
title: "论文完整标题"
authors: "First Author et al."
venue_year: "Venue / arXiv YYYY"
url: "https://arxiv.org/abs/XXXX.XXXXX"
module: "02-scaffold-self-mod" # 所属模块: 01-framing / 02-scaffold-self-mod / 03-training-and-search / 04-bottlenecks-and-critique / 05-safety-and-thesis
contributor: "@github-handle"
verified: false               # 人工核对原文标题、机制与数据后再改为 true
ppt_priority: "medium"        # high（核心上屏）| medium（对比表引用）| low（背景/Q&A备用）
---

# YYYY-ShortName：《论文标题》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 用 1 句话总结：这篇工作让 Agent 改了自己的什么、怎么改、最关键的发现是什么？

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Prompt / Memory` | `Tools / Workflow / Code Scaffold` | `Data / Reward / Training Pipeline` | `Weights / Architecture`（保留适用项）
- **反馈/验证信号**：单元测试 / 编译器 / Benchmark 分数 / 形式化证明器 / LLM-as-a-Judge / 其他
- **递归程度判断**：单轮优化 / 有限迭代 / 是否同时提升了“改进器自身的能力”？

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **搜索/修改空间**：...
2. **生成与修改策略**：...
3. **验证与选择机制**：...
4. **闭环迭代方式**：...

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 | 基线方法与分数 | 本方法分数 | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| 示例：Benchmark A | Baseline (xx.x%) | Method (xx.x%) | +x.x%（是否出现迭代饱和？） | Table X / Fig. Y |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：...
- **暴露的瓶颈 / 反方证据**：例如是否依赖强验证器、是否依赖人类先验/基座模型上限、是否出现 reward hacking 或性能平台期？

## 6. 可复用图表素材
- `assets/figures/YYYY-shortname-xxx.png`（说明：原图 Figure X，适合放在第几页展示什么）

## 7. 可能的 Q&A 追问
- **Q**：...
- **A**：...
