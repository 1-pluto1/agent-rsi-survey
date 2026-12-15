---
id: "2026-selfimprove-bench"
title: "SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents"
authors: "Bangrui Xu et al. (SJTU / Theseus Labs / Shanghai AI Lab)"
venue_year: "arXiv:2611.02797 (Nov 2026)"
url: "https://arxiv.org/abs/2611.02797"
module: "05-safety-and-thesis"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-SelfImprove-Bench：《SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> **SelfImprove-Bench** 首次提出从 **G0（历史回放）→ G1（同难度未见）→ G2（更难实例）→ G3（同能力跨任务）→ G4（跨能力迁移）**的五级泛化阶梯与原子级修改轨迹审计，对经验层（ACE）、脚手架层（AHE）、元层（HyperAgents）三类非训练 RSI 方法的实证揭示：**8/18（44.4%）任务对在 G0 回放即发生遗忘退化**、G2–G4 出现广泛衰减与排名反转（最高负迁移 **`-58.0%` HCI**），且全部 18 组主实验保留的 915 条修改中 **`0.0%` 自发修改了元改进器自身**——直接量化揭示了当前 RSI“重场景拟合、缺跨级泛化、缺真实元进化”的核心病灶。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Prompt / Memory`（Experience-level: `ACE`）、`Tools / Workflow / Code Scaffold`（Harness-level: `AHE`）、`Meta-level Improver`（`HyperAgents` / `HyperDSH`）——评测协议固定基座模型 $B$，聚焦可解释、可重复评测的非训练 RSI 演化轨迹（Sec. 1, 2.1, 3.1）
- **反馈/验证信号**：基于可控可复现游戏环境的程序化客观得分 + 模板/难度系数可扩展生成 + SHA-256 描述符去重隔离 $\mathcal{S}_{\text{in}}/\mathcal{S}_{\text{out}}$ + **Headroom-Closed Index（HCI）** 归一化增益指标 $\mathrm{HCI} = (s_a - s_b)/(s_r - s_b)$ + LLM 辅助人工校验的语义轨迹标注（Sec. 3.1–3.4, Appendix A.4）
- **递归程度判断**：**首个系统区分“真自我改进（True Self-Improvement）”与“场景过拟合（Scenario/Task Fitting）”的 RSI 泛化评测标准**——直接把小组在模块 5 提出的“跨代增益 + OOD 泛化 + 反作弊”可证伪标准操作化为可测量的 G0–G4 阶梯与修改面审计。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **三类核心能力 × 六个可控游戏环境（支持模板与难度缩放）**：按主导能力划分为 ① **Planning（规划）**：`Farm`（资金/地块/天数多阶段作物收益规划，$d \in \{1..5\}$ 时作物 $2d+2$、地块与天数 $4d+4$）与 `Combat`（确定性构筑卡牌+商店+Boss 链，$d+1$ 场战斗）；② **Reasoning（推理）**：`Hero`（改编自 Hero's Journey 的隐藏规则归纳）与 `Sweepmine`（局部可观测扫雷，从 $5\times5/3$ 雷扩至 $9\times9/15$ 雷，Table 8）；③ **Exploring（探索）**：`MC`（GameWorld 第一人称视觉资源采集）与 `Astray`（GameWorld 视觉迷宫导航，$L(d)=2d+9$）（Sec. 3.2, 4.1, Appendix B）。
2. **严格防泄漏的在线演化与回放协议**：系统预先生成留出池 $\mathcal{S}_{\text{out}}$ 并以 SHA-256 哈希去重排除重复 held-in 任务；每完成一个非回放任务 $\tau_t \in \mathcal{S}_{\text{in}}$ 后，基准仅通过标准 `FeedbackResult` 接口回传轨迹与得分（严禁 Agent 接触基准源码、直接运行或触碰 $\mathcal{S}_{\text{out}}$），候选 Harness 仅在 $\tau_t$ 上验证选择；并按固定间隔 $e$ 与滞后 $\ell$ 插入历史任务回放（回放不触发更新，专测 G0 遗忘）（Sec. 3.1, Appendix A.1–A.3）。
3. **G0–G4 五级泛化阶梯与 HCI 归一化指标**：
   - **G0（Replay Retention）**：同一已见历史实例上的保留率（$A_{\text{replay},j}$ vs $A_{\text{init},j}$）；
   - **G1（Same-Difficulty OOD）**：同游戏、同难度 $d_0$ 的全新留出实例；
   - **G2（Easy-to-Hard）**：同游戏、更高难度 $d_1 > d_0$ 的全新留出实例；
   - **G3（Within-Capability Transfer）**：同能力类别下的另一未见游戏（Farm↔Combat、Sweepmine↔Hero、MC↔Astray）；
   - **G4（Cross-Capability Transfer）**：跨能力类别的未见游戏（$c(g') \ne c(g)$）。
   统一采用 **HCI（Headroom-Closed Index）** 衡量“相对初始分数与伪最优参考分之间剩余提升空间（headroom）的闭合比例”（Sec. 3.3, Eq. 1）。
4. **原子级语义轨迹归因分析（Semantic Process Analysis）**：利用标注模型（`GPT-5.6 Sol`，经 100 条分层人工复核：修改面一致率 **99%**、适用范围 **88%**、功能标签重叠 **96%** / 平均 Jaccard **0.828**，Table 7）将全部演化改动拆解为原子意见（Atomic Opinions），统计四大维度：① 语义关系（新增/修订/重复）；② 适用范围（Task-specific / Category / General）；③ 功能靶点（Exploring / Reasoning / Planning / Execution）；④ **修改表面（Prompt/Memory vs Harness vs Meta）**（Sec. 3.4, Appendix A.4）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测层级 / 维度 | 评测方法与基线 | 关键量化结果（HCI % 或原始分） | 核心发现：泛化衰减 vs 场景拟合 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **G0：历史任务回放保留** | ACE / AHE / HyperAgents × 6 游戏（18 组） | **8/18（44.4%）方法-任务对出现回放退化**；例如 `AHE` 在 MC 上从 `0.903 → 0.728`（**HCI `-179.4%`**），`ACE` 在 Farm/Sweepmine/Hero/MC 均为负（`-10.2%` 至 `-5.4%`） | 在未见实例 G1 上提分不代表记住旧技能；激进修改易引发历史能力遗忘 | Sec. 4.2, Table 2 |
| **G1：同难度未见实例** | 同上（18 组） | **16/18 组取得正 HCI**；`HyperAgents` 在 Farm/Combat 达 **`+100.0%`**、`AHE` 在 Combat **`+99.2%`** / Hero **`+47.5%`** / MC **`+43.4%`**；但 `AHE` 在 Farm 跌至 **`-33.8%`**（`1.105→1.080`），`HyperAgents` 在 Hero 为 **`-1.7%`** | 初始更强的 Agent 未必保持领先（Farm 上 AHE 初始高于 HyperAgents 但最终反被反超）；且在 5/6 游戏上最优演化 Agent 优于通用基线 Codex/Claude Code/DeepSeek Harness（唯 MC 上 Claude Code 最强） | Sec. 4.2, Sec. 4.4.1, Table 2, Fig. 5 |
| **G2：由易到难（Easy-to-Hard）** | 同上（Hard 留出集） | 增益普遍衰减并触发**排名反转**：Farm 上 `HyperAgents` 从 G1 `+100.0%` 骤降至 G2 **`+19.3%`**（原始分 `0.942` 反而落后于 `AHE` 的 `1.069`）；Astray 上 `ACE`（`+3.3% → -1.4%`）与 `HyperAgents`（`+20.0% → -2.9%`）由正转负；`AHE` 在 MC Hard 从 **`1.000` 暴跌至 `0.600`** | 仅看同难度最终得分会严重掩盖跨难度退化；“训练难度有效”无法推导出更高难度稳健泛化 | Sec. 4.2, Table 2 |
| **G3：同能力跨任务迁移** | 配对游戏互迁（18 组） | **强烈方向不对称与负迁移**：Reasoning 中 **Hero→Sweepmine** 三方法全正（`+11.5% / +19.8% / +19.4%`），反向 **Sweepmine→Hero** 全负（`-3.0% / -2.2% / -1.7%`）；`HyperAgents` **Combat→Farm** 达 **`+109.2%`**（超越直接训练的 `+100.0%`），但 `AHE` Combat→Farm 跌至 **`-24.3%`**，`HyperAgents` MC→Astray 跌至 **`-33.3%`** | 相同能力家族内迁移既可能“跨任务超车”，也可能因源任务特化规则导致严重负迁移 | Sec. 4.2, Table 2 |
| **G4：跨能力类别迁移** | `HyperAgents` 8 个跨类别方向（Planning ↔ Reasoning） | **仅 5/8 方向为正**：`Farm→Sweepmine` **`+21.2%`**（超直接训练 `+12.9%`）、`Combat→Sweepmine` `+10.7%`、`Hero→Combat` `+17.3%`、`Farm→Hero` `+1.2%`、`Combat→Hero` `+0.6%`；但 **3/8 剧烈负迁移**：`Sweepmine→Farm` **`-41.2%`**、`Hero→Farm` **`-58.0%`**、`Sweepmine→Combat` **`-12.0%`** | 跨能力泛化高度不稳定；高结构化规划策略可迁移助推推理，但推理游戏特化补丁迁移至规划游戏时大幅拖累表现 | Sec. 4.2, Fig. 4 |
| **915 条保留修改的轨迹审计** | 18 组主实验最终快照 | ① **任务特化主导**：类别通用/完全通用意见仅占 `ACE` **14.2%**、`AHE` **7.8%**、`HyperAgents` **36.5%**（其余 **63.5%–92.2%** 均为窄任务特化）；② **重补丁轻探索**：Reasoning **61.2%**、Planning **49.6%** vs Exploration 仅 **11.0%**；③ **零自发元修改**：Prompt/Mem **87.9%**、Harness **12.1%**、**Meta `0.0%`**；④ 高重复率：Hero 上 HyperAgents 重复率高达 **67.6%**（AHE 46.1%、ACE 12.8%） | **核心发现**：即便 `HyperAgents` 拥有修改整个代码库（含自身改进器）的全部权限，主实验中也**从未自发保留任何一条 Meta 层修改**——本质仍停留在“用固定改进器给任务 Agent 打任务补丁” | Sec. 4.3, Table 3 |
| **调度策略与显式元进化消融** | `HyperAgents` 4 种调度 + `HyperDSH` 改造 DeepSeek Harness（Combat） | ① **固定单实例训练严重过拟合**：Combat 仅 `0.772` Med / `0.507` Hard（vs 随机中难度 `1.433 / 1.314`），Hard Hero 仅 `0.017`（vs `0.082`）；混合/递增难度也未在 Hard 胜出；② 显式开放改进器自演化的 `HyperDSH` 才出现 **20.5%–45.2%** Meta 修改，将 DeepSeek Harness 从 `0.751` 升至 `1.326`（高于固定改进器的 `1.207`，仍低于主实验 HyperAgents `1.433`），但 Harness 层保留修改同时跌至 **0.0%** | 验证了**场景拟合与真泛化的分化**，并揭示即便显式引导元修改，系统也在“改改进器”与“改执行脚手架”间存在注意力挤出效应 | Sec. 4.4.2–4.4.3, Tables 4–6 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：
  - 演化后的 Agent 在 5/6 游戏的中等留出集上击败了未经演化的通用强基线（Codex、Claude Code、DeepSeek Harness，Fig. 5），且在特定方向上出现了**跨任务甚至跨类别正向超车**（如 HyperAgents Combat→Farm `+109.2%`、Farm→Sweepmine `+21.2%`），同时显式允许元改进器演化的 `HyperDSH (DeepSeek)` 优于固定改进器对照（`1.326` vs `1.207`，Table 5），证明**受控非训练自我改进具备真实、可迁移的局部红利**。
- **暴露的瓶颈 / 反方证据**：
  - **“挂羊头卖狗肉”的伪元递归（0.0% Meta Edits）**：这是迄今对 L2/L3 自我修改系统最尖锐的轨迹级实证——即便宣称支持元层递归自修改的 `HyperAgents` 拥有完整仓库写权限，在全部 6 个游戏、345 条保留意见中对改进器自身（Meta surface）的有效修改比例为 **`0.0%`**，且 **87.9%** 全体修改扎堆在 Prompt/Memory 文本补丁上，并伴随高达 **67.6%** 的重复冗余，说明当前 RSI 仍远未自发启动“改改进器本身”的正反馈递归。
  - **泛化阶梯断层与遗忘风险**：44.4% 的 G0 回放退化、G2 跨难度排名反转与 G4 最高 `-58.0%` 的负迁移表明，**单次静态 Benchmark 提分完全无法等同于通用能力自我提升**；且修订意见严重偏向修补已观察到的推理/规划错误，仅 **11.0%** 触及探索策略（与 RE-Bench 84% 探索同质化遥相呼应）。
  - **评测自身局限**：作者在源码中亦指出（Sec. 3.1 & Limitations），游戏环境属于规则显式、状态有界的可控测试床，不能替代真实复杂软件/科研基准；探索类多模态游戏（MC/Astray）尚未完全实现模板化无限生成；且仅覆盖非训练 RSI（未涵盖权重更新/RL 自博弈）与高算力开销限制了更大规模方法横评。

## 6. 可复用图表素材
- **原图 Figure 3**（`SelfImprove-Bench Overview: G0–G4 Generalization Ladder`）：极佳的评测方法论示意图，可直接将小组“如何证伪/证真真 RSI”的抽象标准可视化落地，适合放入 **P10 或 Backup B3**。
- **原表 Table 2（G0–G3 衰减与反转）& 原图 Figure 4（G4 跨类别正负迁移 -58.0% 至 +21.2%）**：直击“场景拟合 ≠ 真自我改进”的核心反证，适合放入 **P11 小组观点 1**。
- **原表 Table 3（915 条修改中 Prompt/Mem 87.9%、Harness 12.1%、Meta 0.0%、Exploration 11.0%）**：极高密度的演讲金句数据，直接打通 Module 2（HyperAgents）与 Module 5（Group Thesis）。

## 7. 可能的 Q&A 追问
- **Q**：你们在前面提到 HyperAgents 已经能够编辑元改进器、迈向跨代自改进了，那到底怎么证明它是不是真的在“递归变强”，而不是过拟合某个 Benchmark？
- **A**：这正是 **SelfImprove-Bench（arXiv:2611.02797）** 直接给出的可证伪试金石。它用 **G0→G4 五级泛化阶梯** 把“场景拟合”和“真自我改进”彻底切开：实测发现，包括 HyperAgents 在内的三类代表性 RSI 方法虽然在同难度留出集 G1 上 16/18 为正，但 **44.4% 在 G0 历史回放就发生遗忘**、在 G2 更难任务上发生**排名反转**、在 G4 跨能力迁移中出现高达 **`-58.0%` 的负迁移**；更致命的是，轨迹审计发现 HyperAgents 在主实验中拥有完整代码库权限却保留了 **`0.0%` 的 Meta 层修改**（63.5%–92.2% 仍是任务特化文本补丁）。因此，只有跨过 G0–G4 一致正增益且产出可泛化的 Meta 级真实机制进化，才算迈向真正的 RSI。
