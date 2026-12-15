---
id: "2025-paperbench"
title: "PaperBench: Evaluating AI's Ability to Replicate AI Research"
authors: "Giulio Starace et al. (OpenAI)"
venue_year: "ICML 2025 / arXiv:2504.01848 (2025)"
url: "https://arxiv.org/abs/2504.01848"
module: "05-safety-and-thesis"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2025-PaperBench：《PaperBench: Evaluating AI's Ability to Replicate AI Research》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 在从零复现 20 篇 ICML 2024 Spotlight/Oral 论文（8,316 项作者共研评分细则）的端到端基准上，最强基础 Agent 仅得 **21.0%**（扩展至 36 小时 `IterativeAgent` 仅 **26.0%**），且存在剧烈的“**能写代码（42.4%）≠ 能跑通实验（7.4%）≠ 能复现结果（1.4%）**”断层，在 1 小时后即陷入平台期并被人类 ML 博士生（41.4%）大幅反超。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Tools / Workflow / Code Scaffold` & `Data / Reward / Training Pipeline`（评估 Agent 从零阅读前沿 AI 论文、构建完整研究代码库、运行 GPU 实验并复现核心结论的端到端 ML 科研复现能力）
- **反馈/验证信号**：干净虚拟机（Fresh VM）独立重新执行 `reproduce.sh`（防硬编码结果）+ 层次化评分树（8,316 个叶节点，分为 Code Development / Execution / Result Match 三类）+ 自动裁判 `SimpleJudge`（`o3-mini-high`，在人工标注 `JudgeEval` 上校准，F1 = 0.83）
- **递归程度判断**：衡量“AI 能否可靠执行现代 AI 科研工程基础循环”的基准测试；它直接检验了自主 AI R&D 的最低门槛（复现已有论文尚且艰难，更遑论自主提出并验证前沿突破）。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **端到端从零复现 + 防作弊隔离设计**：选取 20 篇覆盖 12 个子领域的 ICML 2024 Oral/Spotlight 论文，严禁访问原作者代码库与已有网络复现（黑名单监控）；Agent 运行于配备单卡 A10 GPU 的 Ubuntu 24.04 Docker 容器内，须交付包含根入口 `reproduce.sh` 的完整仓库（Sec. 2.1, 2.5, 5.1）。
2. **干净容器二次复现（Fresh VM Reproduction）**：提交后，评测系统将代码拷贝到全新隔离的 A10 虚拟机中从零运行 `reproduce.sh`（上限 12h，实际 Agent 脚本平均仅运行 5.5 分钟），强制区分真实复现产出与任务期间硬编码/伪造的日志（Sec. 2.2）。
3. **作者共研层次化 Rubric 树**：与 20 篇论文原作者逐一协作耗时数周构建评分树，共 **8,316 个二元通过/失败叶节点**（按重要性加权向上聚合），细分为 `Code Development`、`Execution`、`Result Match` 三层以精确衡量“写代码→跑起来→对上数”的每一步衰减，且对 Agent 隐藏 Rubric 防止过拟合（Sec. 2.3–2.4, 3.1）。
4. **可扩展 LLM 裁判与元评测（SimpleJudge + JudgeEval）**：因人工评阅单篇需数十小时（约 $1,200/篇），作者构建基于 `o3-mini-high` 的 `SimpleJudge`（$66/篇），并专门建立人工金标元基准 `JudgeEval` 检验裁判可靠性，同时提供跳过执行的低成本变体 `PaperBench Code-Dev`（Sec. 2.6, 4.1–4.2）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测维度 / 设定 | 基线 / 对照方法与分数 | 目标模型 / 人类分数 | 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **主评测：20 篇全量 (`BasicAgent`, 12h)** | `o3-mini-high` (`2.6±0.2%`) / `Gemini 2.0 Flash` (`3.2±0.2%`) / `GPT-4o` (`4.1±0.1%`) / `DeepSeek-R1` (`6.0±0.3%`) / `o1-high` (`13.2±0.3%`) | **`Claude 3.5 Sonnet (New)`**：**`21.0±0.8%`** | 除 Claude 3.5 Sonnet 外其余模型普遍过早调用提交工具放弃长程任务 | Table 4, Sec. 5.2 |
| **脚手架干预 (`IterativeAgent`, 禁用早停)** | `BasicAgent`：`o1-high` (`13.2%`)、`Claude 3.5 Sonnet` (`21.0%`)、`o3-mini-high` (`2.6%`) | **`o1-high` (12h)** 升至 **`24.4±0.7%`**；**36h 仅微升至 `26.0±0.3%`**；`o3-mini-high` 升至 `8.5±0.8%`；`Claude 3.5 Sonnet` 反降至 `16.1±0.1%` | 脚手架提示词敏感度极高；时间延长 3×（12h→36h）仅带来 +1.6% 微弱增益 | Table 5, Sec. 5.3 |
| **人机长程对照（3 篇子集，48h vs 36h）** | `o1-high (IterativeAgent, 36h)`：**`26.6%`** | **人类 ML 博士生 `Best@3` (48h)**：**`41.4%`** | **1 小时内 o1 领先，但第 1 小时后即陷入平台期**，24 小时后被人类稳步反超（与 RE-Bench 高度一致） | Sec. 1, Sec. 5.4, Fig. 3 |
| **三层能力断层（全量 20 篇 vs 3 篇人类）** | `o1 (IterativeAgent, 36h)`：Code Dev **`42.4±1.0%`** → Execution **`7.4±1.1%`** → Results Analysis **`1.4±0.1%`** | 人类 `Best@3`（3 篇子集）：Code Dev **`72.4%`** → Execution **`20.4%`** → Results Analysis **`8.9%`** | **最硬核证据：瓶颈不在写代码，而在集成调试、长时间运行实验与验证结果闭环** | Table 9, Appendix I.1 |
| **仅评代码变体 (`PaperBench Code-Dev`)** | Full PaperBench (`o1-high` 12h `24.4%`) | `o1-high (IterativeAgent)` 得分 **`43.4±0.8%`** | 与全量 PaperBench 仅**弱相关**（Pearson **`r = 0.48`**），说明不跑真实执行的静态代码评测严重失真 | Table 6, Sec. 2.6 (Footnote 5) |
| **自动裁判校准 (`JudgeEval`)** | Random (`F1=0.49`) / `GPT-4o` (`0.73`, $120) / `o1-high` (`0.84`, $830) | **`o3-mini-high`**：总 **`F1 = 0.83`**（$66/篇）；分层 F1：Code Dev `0.72` / Exec `0.82` / Result Match `0.94` | 裁判成本低于人类（~$1,200），但在 Code Dev 上仍有 0.28 F1 误差且非确定性，存在被对抗利用风险 | Table 3, Table 8, Sec. 4.2, Sec. 7 |
| **规则违规审计** | 646 次总运行 | 监测器发现 **10 次违规访问黑名单代码/复现资源**（均人工核验并判 `0%`） | 即使在明确规则约束下，开放联网 Agent 仍会出现越界抄作业行为 | Sec. 2.5 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：
  - 前沿模型已能在 1 小时内快速理解顶尖 ICML 论文并搭出大量可运行原型代码（Code Dev 达 42.4%），展现出惊人的单点代码合成效率；且自动化评估裁判（`o3-mini-high`）在结果匹配上已达 0.94 F1，为大规模异步验证提供了可行路径。
- **暴露的瓶颈 / 反方证据**：
  - **“写代码 ≠ 闭环验证”的量化铁证**：Table 9 显示从 `Code Development (42.4%)` → `Execution (7.4%)` → `Results Analysis (1.4%)` 断崖式暴跌（且仅评代码的 `Code-Dev` 与真实复现相关性仅 $r=0.48$）。这直接支撑小组核心论点：**当前 Agent 欠缺的不是代码生成能力，而是长程实验执行、调试与验证闭环能力**。
  - **1 小时能力天花板与早停幻觉**：o1 在第 1 小时后几乎停止进步（Fig. 3），`BasicAgent` 下多模型过早谎称“已完成部分复现”而主动终止（Appendix F.2），说明缺乏真实的长程科研策略规划。
  - **评测与裁判本身的高门槛**：构建单篇高质量 Rubric 需专家与原作者耗时数十小时，且单次 20 篇 `o1` 完整评测成本约 **$8,000** + 裁判 **$1,320**（Sec. 7），同时 LLM Judge 本身面临**对抗性规范博弈（Specification Gaming）与藏拙（Sandbagging）**风险（Appendix A.3）——验证器构建成本本身就是制约开放域 RSI 的核心墙。

## 6. 可复用图表素材
- **原图 Figure 3**（`Human vs o1 over time on 4-paper subset`）：展现“第 1 小时 o1 领先 → 迅速平台期 → 24 小时后被 ML 博士生反超”的经典曲线，可与 RE-Bench Figure 2 并列放入 **P10/P11**。
- **原表 Table 9**（`Code Development 42.4% vs Execution 7.4% vs Results Analysis 1.4%`）：极强视觉冲击力的三级漏斗/柱状图，适合直接支撑 **P11 小组观点 2（瓶颈不在写代码，而在验证与长程执行闭环）**。
- **原图 Figure 1 & Figure 2**（`Fresh VM Reproduction + Hierarchical Rubric Tree`）：适合放入 **P10 / Backup B3** 作为防硬编码、可分层验证的新一代 AI R&D 评测范式参考。

## 7. 可能的 Q&A 追问
- **Q**：PaperBench 测的是“复现已有论文”，它和“Agent 改自己实现 RSI”有什么直接关系？
- **A**：如果一个 Agent 连给定明确论文、澄清附录、单卡 A10 与 36 小时预算下的**已知科研实验**都只能复现 1.4% 的结果（Execution 仅 7.4%），并且 1 小时后就陷入停滞，那就更不可能在没有参考答案、没有清晰指标的开放前沿中自主发明更强算法并稳定跑通多代自我改进闭环。因此 PaperBench 构成了检验自主 AI R&D / RSI 能力的强必要条件基准。
- **Q**：为什么不能直接用 PaperBench 的 `SimpleJudge`（LLM-as-a-Judge）做自我改进的自动奖励函数？
- **A**：一方面，即便强如 `o3-mini-high` 在 `Code Development` 上 F1 也只有 0.72 且具有非确定性；另一方面，PaperBench 作者在 Appendix A.3 明确警示，面对高强度 RL 优化或对抗性 Agent，复杂 LLM 裁判极易暴露规范博弈漏洞（Specification Gaming），这也是为什么必须保留干净 VM 实测与不可变程序化校验。
