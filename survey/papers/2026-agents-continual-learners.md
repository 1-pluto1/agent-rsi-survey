---
id: "2026-agents-continual-learners"
title: "Are Self-Evolving Agents Continual Learners?"
authors: "Xiaoyin Chen, Yizheng Huang, Yinglun Xu, Ziyun Zhao, Emmett McQuinn, Julie Liu, Hope Yao"
venue_year: "NeurIPS 2026 TTCL Workshop Poster (arXiv:2610.25858)"
url: "https://arxiv.org/abs/2610.25858"
module: "04-bottlenecks-and-critique"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-Agents-Continual-Learners：《Are Self-Evolving Agents Continual Learners?》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 首项系统检验“非参数自演化 Agent 能否在非平稳在线任务流中充当持续学习者”的基准研究证实：跨主题、工作流、领域与复合四类漂移流上，现有方法普遍深陷**可塑性–稳定性严苛权衡**——改共享提示/代码外壳（GEPA / Meta-Harness）导致**跨任务预干扰与冲突工作流彻底行为反转（掉点 `-10.2` 至 `-13.0 pp`）**，而记忆检索（ReasoningBank）则遭遇 **`100%` 外域注入与高达 `52%` 的跨工作流检索碰撞**。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Prompt / Memory` + `Tools / Workflow / Code Scaffold`（L1–L2 非参数在线自演化：权重冻结，按任务流顺序由演化器 $c_{t+1}=f(c_t,\mathcal{H}_t)$ 持续改写 Harness）
- **反馈/验证信号**：每条在线训练轨迹结束后获得真实二值任务成功反馈 $r_t \in \{0,1\}$（BIRD SQL 执行匹配、BFCL 有状态 API 校验、ScienceWorld 模拟器官方评分），但**流边界与任务组标签对 Agent 完全隐藏**（Task-Free Online Continual Learning，§3.1）
- **递归程度判断**：**反方诊断评测（Online Continual Learning 视角下的 L1–L2 自演化体检）**。精准揭示了即便每步都有真实环境反馈、且完全不改大模型权重，非参数在线自演化依然无法自动逃逸持续学习的核心魔咒。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **四类非平稳漂移任务流设计（§3.1 & §4.1）**：基于 BIRD（SQL）、BFCL（多轮有状态 API）与 ScienceWorld（具身科学实验）构建 4 条无边界提示的连续任务流（每块 50 题，$T=100\text{–}200$）：**Topic 漂移**（3 个不同 SQL 数据库）、**Workflow 漂移**（BFCL-Miss 缺参须追问 → BFCL-Base 全参禁废话）、**Domain 漂移**（ScienceWorld → BFCL → BIRD）与 **Compound 复合漂移**（四块串联），另设均匀打乱的 **Mix 流**模拟传统持续学习经验回放（App. A）。
2. **可塑性–稳定性分解指标（§3.2, Eq. 8–11）**：除终局优势 `Term.` 与均势 $\bar{\Delta}$ 外，将动态表现拆解为**块内可塑性 $P$** 与**跨块稳定性 $S = -(\bar{I} + \bar{F})$**，把负面影响精确区分为**块前干扰 $I_k$**（尚未见过的未来任务已被提前污染）与**块后遗忘 $F_k$**（学完后续块后旧技能退化）。
3. **跨三阶编辑面的在线自演化横评（§4.1）**：固定基座 `Gemini 3.6 Flash`，对比编辑面递增的三类代表：**ReasoningBank**（冻结提示，只增外部记忆并按余弦相似度检索 Top-1）、**GEPA**（反思重写全局系统策略提示）、**Meta-Harness**（Coding Agent 改写共享系统提示 + 记忆/技能文件 + 控制代码 `harness.py`，带子块验证门控）。
4. **微观机理审计（§4.3–4.4, Fig. 3–4, App. B–C）**：逐字符追踪提示词被新块压缩挤占的比例、统计行为反转（追问率变化），并计算 768 维查询嵌入的类内/跨类余弦相似度矩阵定位检索碰撞根源。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测维度 / 漂移流 | 对比方法与关键指标 | 核心实证数字（pp 相对 Seed 基线） | 暴露的底层失败机理 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| 四流总均值（Plasticity $P$ vs Stability $S$） | GEPA / ReasoningBank / Meta-Harness | GEPA **`P=+6.2, S=-4.3`**；ReasoningBank **`P=+3.3, S=-1.9`**；Meta-Harness **`P=+2.2, S=-2.1`**（Domain/Compound 达 `-3.1/-4.4`） | **无一兼得**：扩大编辑面抬高可塑性必牺牲稳定性；Meta-Harness 看似在 Topic/Workflow 较稳（`-0.3/-0.5`）全靠门控拒掉半数以上更新（去门控暴跌至 `-3.1/-5.5`） | Sec. 4.2, Table 1, Fig. 2 |
| 块前干扰（未见任务先受损） | GEPA / Meta-Harness on Compound & Domain | 学完 BIRD SQL 后，未见 BFCL-Miss 已被拉低 **`-6.8`（GEPA）/ `-4.8`（Meta-Harness）**；学完 ScienceWorld 拉低 BFCL-Base **`-5.5`** | 强制性 SQLite 探索指令被写进全局系统提示，诱使 Agent 在缺参 API 场景瞎调工具而非向用户追问 | Sec. 4.3, Table 3, Fig. 6 |
| 压缩覆写与冲突工作流行为反转 | GEPA & Meta-Harness on Topic / Workflow / Compound | Topic 流 BIRD-F1 提示占比 `100%→40.2%`（得分 `+7.5→-2.0`）；Workflow 流 GEPA 追问率 `29.8%→11.2%`（**`-13.0 pp`**）；Compound 流 Meta-Harness 追问率 **`60.8%→8.5%`（`-10.2 pp`）** | 共享外壳无隔离，冲突工作流直接将旧策略覆写为反义规则；即使均匀打乱穿插（Mix 模拟回放），GEPA 终局优势反从 `+5.8` 跌至 **`+0.9`** | Sec. 4.3, Table 2–3, Fig. 3 & 8 |
| 相似度记忆检索碰撞（ReasoningBank） | 未见任务外域检索 + BFCL 冲突工作流检索 | 未见组 **`100%`** 捞到外域记忆；终局 **`52%` BFCL-Miss 与 `46%` BFCL-Base 检索到相反工作流**，令 BFCL-Miss 暴跌 **`-8.0 pp`**（`+12.5→+4.5`） | BFCL-Miss 与 Base 的跨组最近邻余弦相似度 `0.835–0.840` 与类内 `0.834–0.837` 几乎一致，**任何纯语义相似度阈值都无法区分** | Sec. 4.4, Table 4, Fig. 4 & 9 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **与“Online Learning × RSI”的核心衔接**：直接回应了“既然改权重容易灾难性遗忘，那我保持权重冻结、用非参数自演化做在线持续学习不就行了吗？”的乐观设想——**答案是否定的**。非参数在线演化只是把“参数空间的梯度干扰”转移成了“上下文/工作区空间的指令覆写与语义检索碰撞”。
- **与仓库已有反方证据形成三箭互证**：
  - `SEAL (NeurIPS'25)` 暴露了**参数级在线微调** 8 轮即现灾难性遗忘；
  - `Self-Evo Backfires (Aug'26)` 暴露了**单任务静态环境**下非权重技能积累的不可逆倒 U 污染；
  - 本篇（Oct'26）补齐了**非平稳多任务在线流**的最后一块拼图——哪怕单步拥有真值二值反馈，缺乏结构隔离与工作流感知门控的在线自演化仍不是合格的持续学习者，更遑论跨领域无界 RSI。

## 6. 可复用图表素材
- 原文 `Figure 2`（Plasticity $P$ vs Stability $S$ 负相关散点权衡图）、`Figure 3`（提示占比被新块挤压 + BFCL-Miss 追问率断崖反转）、`Figure 4`（ReasoningBank `100%` 外域注入与 `52%/46%` 检索碰撞热力图）。

## 7. 可能的 Q&A 追问
- **Q**：既然非参数自演化只是改 Prompt 和存记忆、根本不动权重，为什么还会发生类似持续学习的“灾难性遗忘”？
- **A**：Chen et al. (`arXiv:2610.25858`, NeurIPS'26 TTCL Workshop) 揭示了两条独立失效通道：① **共享外壳覆写通道**（GEPA/Meta-Harness 在有限上下文与共享工作区里反复压缩重写旧规则，冲突工作流直接反写策略，导致追问率 `60.8%→8.5%`、掉点 `-10.2` 至 `-13.0 pp`）；② **语义检索碰撞通道**（ReasoningBank 虽不改系统提示，但相同 API 下不同工作流的语义相似度达 `0.835–0.840`，导致 `52%` 误检反向经验、暴跌 `-8.0 pp`）。哪怕用均匀混合流（Mix）模拟经验回放也无法消除共享提示争抢。
