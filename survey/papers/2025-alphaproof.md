---
id: "2025-alphaproof"
title: "Olympiad-level formal mathematical reasoning with reinforcement learning"
authors: "Thomas Hubert, Rishi Mehta, Laurent Sartran, Miklós Z. Horváth, Goran Žužić, Eric Wieser, Aja Huang, Julian Schrittwieser, Yannick Schroecker, ..., Demis Hassabis, Pushmeet Kohli, David Silver"
venue_year: "Nature 651(8106):607–613 (online Nov 2025; print Mar 2026)"
url: "https://doi.org/10.1038/s41586-025-09833-y"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2025-AlphaProof：《Olympiad-level formal mathematical reasoning with reinforcement learning》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> **AlphaProof** 把 `AlphaZero` 式强化学习与 **Lean 4 形式化内核** 结合，通过自动形式化合成约 **8,000 万** 道形式化题目做大规模主 RL（约 **80,000 TPU days**），并在难题推理期启动 **TTRL** 生成数十万相关变体在线改权重；在 IMO 2024 实赛中独立解出 5 道非几何题中的 3 道（含全场最难的 **P6**，仅 5/609 名选手解出），与 AlphaGeometry 2 联手取得 **28/42（银牌线）**——但前提是 **人工专家完成 Lean 形式化** 且每题耗费 **2–3 天** 算力。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Weights / Architecture` + `Data / Reward / Training Pipeline`（预训练+SFT 后的 **3B** 编码器-解码器 Transformer 证明网络在主 RL 与推理期 TTRL 中持续更新权重；同时用微调后的 Gemini 1.5 Pro / 变体生成器构造规模化与靶向化的形式化训练课程）
- **反馈/验证信号**：**Lean 4 形式化证明器内核（强硬验证器）**。最终每条证明与反证都经独立 `lean` CLI 复核，并验证仅依赖 3 条标准公理（命题外延性、全局选择、商类型可靠性，`Methods - Proof verification final check`），完全杜绝“看似合理但有逻辑漏洞”的幻觉证明。
- **递归程度判断**：**L3 形式化环境大规模 RL + 推理期测试时强化学习（TTRL）**。主 RL 将大量算力转化为更高效的搜索先验与价值函数（Fig. 3c），TTRL 针对单道难题在线演化专用课程并更新专化网络权重；但**外层证明架构、自动形式化管线与人类构建的 Mathlib 概念库仍固定**，尚非可自主扩展理论库的通用递归自我改进。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **Lean 4 证明环境与 AND–OR 树搜索（Fig. 1, `Methods - Lean environment / Prover agent`）**：状态 $s_t$ 为 Lean tactic state 字符串，动作为 tactic 文本，每步奖励 $r_t = -1$；当目标拆分为多个独立子目标（AND 节点）时，回报定义为各子目标回报的**最小值**（最长分支，鼓励均衡分解）。证明网络（**3B** 参数 encoder–decoder Transformer）输出 tactic 策略与剩余步数价值分布，驱动融合 **Sampled MuZero 渐进采样**（$n(s)\le C N(s)^\alpha$）、**AND 节点优先攻克最难未证子目标**（PUCT 替换为 $1-Q(s_{\text{AND}},a)$）与**单棵全局搜索树**的搜索算法。工程上将 `linarith` 等关键 Mathlib tactic 编译为 C（最高提速 **6×**），并通过私有公理 `internal_true_if_false` 支持**反证（disprove）**。
2. **三阶段预训练与 STaR 式自动形式化课程（Fig. 2a, `Methods - Training`）**：先在约 **300B** token 代码与数学文本上预训练（严格剔除全部 Lean 代码与评测基准证明，编码器处理约 12T token、解码器约 3T token），再用 Mathlib 的约 **300,000** 个 `(state, tactic)` 对做 SFT（仅约 **10 TPU days**）。随后用微调 Gemini 1.5 Pro（从 ~2,500 道人工题→~7,000 带 CoT 三元组→低算力 AlphaProof 验证 `type_of% @generated = type_of% @golden` 迭代扩增至 ~**70,000** 条）把约 **100 万** 道自然语言题自动形式化为约 **8,000 万** 道 Lean 题（累计消耗约 **100,000 TPU days**），即便翻译未完全忠实于原题，只要语法合法仍可用作有效 RL 训练起点。
3. **AlphaZero 式主 RL 闭环（Fig. 2a, Fig. 3, `Methods - Main RL`）**：由集中式 `matchmaker`、分布式 `actor` 与集中式 `learner` 构成，在约 **80,000 TPU days**（如 4,000 张 Google Cloud TPU v6e × 20 天、约 100 万步）中随机指派“证明”或“反证”任务，并按“有趣度”（混合成功率）动态调整算力预算；`learner` 按 **10% Mathlib SFT + 90% 成功证明/反证回放池** 更新参数（失败轨迹直接丢弃）。
4. **推理期双尺度扩展与 TTRL（Fig. 2b, Fig. 4, `Methods - Scaling with TTRL`）**：常规题目先拉大树搜索预算（2 TPU 分钟→12 TPU 小时）；对于搜索仍卡死的难题，启动 **TTRL**：用 Gemini（由 **791** 对人工 `(problem, variant)` Lean 样例 few-shot 提示）结合程序化扰动，围绕目标题做 $N_{\text{evo}}=15$ 轮进化式变体生成（简化、推广、引理提议、类比等，Extended Data Fig. 5），产生成百上千乃至**数十万**语法合法变体 $V_T$，再从主 RL 检查点初始化专化代理，在 $\{T\}\cup V_T$ 上执行聚焦 RL，一旦 $T$ 得证即中止。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 / 任务 | 对比基线与分数 | AlphaProof 分数（按单题推理算力） | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| `miniF2F-test`（修正版，↑） | GPT-F `36.6%`；HTPS `41.0%`；InternLM2-Math-Plus-7B `43.4%`；Kimina-Prover Preview `80.7%`；DeepSeek-Prover-V2 `88.9%` | 2 TPU min **`96.3%`** / 12 TPU h **`97.7%`** / TTRL 50 TPU d **`97.5%`** / TTRL 500 TPU d **`99.6%`** | `miniF2F-valid` 达 **`100.0%`**（注：Table 1 脚注提示他法数值取自各自数据集版本，直比需谨慎） | Table 1, Extended Data Table 2 |
| `formal-imo`（258 道历史非几何 IMO，↑） | —（无公开可比同集历史基线） | 2 TPU min `33.2%` / 12 TPU h `43.7%` / TTRL 50 TPU d `53.9%` / TTRL 500 TPU d **`58.3%`** | TTRL 比 12 TPU h 再涨 **~15 pp**；分科：数论 **`75.7%`**、代数 **`72.6%`**、组合仅 **`20.3%`** | Table 1, `Final benchmark evaluation`, Extended Data Fig. 4 |
| `PutnamBench-test`（189 道偶数年≥1990，↑） | Kimina-Prover Preview `1.6%`；DeepSeek-Prover-V2 `5.3%`（按该 split 重算） | 2 TPU min `27.9%` / 12 TPU h `39.4%`（EDT2 `39.5%`） / TTRL 50 TPU d `45.5%` / TTRL 500 TPU d **`56.1%`** | 低算力（2 TPU 分钟）即远超后起开源 Prover，TTRL 500 TPU d 再拉高至 **`56.1%`** | Table 1, Extended Data Table 2 |
| **IMO 2024 实赛**（赛前冻结模型） | 人类金牌线 `29/42`；银牌线区间（见 Fig. 5） | **AlphaProof 解出 P1、P2、P6**（3/5 非几何）+ **AlphaGeometry 2 解出 P4** = **`28/42`（银牌水平，差金牌 1 分）** | P1（413/609 人解出）、P2（156/609）、**P6（仅 5/609 人解出，关键构造 $f(x)=-x+2\lceil x\rceil$）** 均耗时 **2–3 天 TTRL**；组合 P3、P5 未解 | `Performance at the 2024 IMO`, Fig. 5, Extended Data Figs. 7–9 |
| 候选答案筛选（IMO 2024，Gemini 1.5 Pro 生成 $k=500$） | — | 10 分钟低算力树搜索反证模式 | 分别快速证伪错误候选：**P1 `99%`**、**P2 `98%`**、**P6 `7%`**，为后续全证明聚焦 | `Methods - IMO 2024 evaluation protocol` |
| 自动形式化内部评测（50 IMO / 50 Putnam） | — | IMO pass@1 **`60.0%`**（代数 `81.3%` / 数论 `76.9%` / 组合 **`33.3%`**；pass@k `96%`, $k=29$）；Putnam **`64.0%`**（pass@k `98%`, $k=16$） | 组合数学不仅**证明难**（`20.3%`），**自动形式化也最差**（`33.3%`） | Extended Data Table 1 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI / 形式化自我学习的证据**：在强验证器（Lean 4）加持下，**纯粹靠自身试错经验（证明与反证）**就能从 SFT 基线一路学出奥赛级推理，并显著减少所需搜索步数（Fig. 3c，最终模型 300 次模拟即达约 30% 解题率）；TTRL 更证明“为难题在线造课程+改权重”能突破固定模型+纯树搜索的天花板（再提 **+15 pp**，Fig. 4b）。
- **暴露的瓶颈 / 反方证据**：
  1. **高昂的端到端算力门槛**：仅专用阶段就耗费 **~100,000 TPU days（自动形式化）+ ~80,000 TPU days（主 RL）**，外加推理期 TTRL **50–500 TPU days/题**（注意 Table 1 算力列**不含**主 RL 均摊成本），远超学术界可复现范围；IMO 2024 单题耗时 **2–3 天**，远超人类考场限时。
  2. **自动形式化 / 语义忠实度瓶颈**：IMO 2024 的 5 道非几何题由**专家人工形式化**（且组合题 P5 连专家首日都未能完成形式化；副实验中自动形式化仅成功 P1/P2/P6，Extended Data Table 1 显示 IMO 组合 pass@1 仅 `33.3%`）。这与 [2026-faithfulness-gap.md](2026-faithfulness-gap.md) 形成直接呼应——即使 Lean 保证证明不出错，也无法自动保证形式陈述忠实于自然语言原题。
  3. **领域边界与“非理论构建”限制**：因 Mathlib 高阶平面几何缺失而排除纯几何（需外挂 AlphaGeometry 2）；组合数学明显薄弱（`formal-imo` 仅 `20.3%`，IMO 2024 P3/P5 双挂）。作者在 `Discussion` 坦承当前仍局限在**固定 Mathlib 库内的解题**，距离需要不断发明新概念的**理论构建（theory building）**与数学审美（taste/beauty）尚有巨大鸿沟。

## 6. 可复用图表素材
- 原文 `Fig. 1`（Lean 环境 + 3B 证明网络 + AND–OR 树搜索）、`Fig. 2`（主 RL 80M 课程闭环 vs TTRL 在线变体闭环双图对比）、`Fig. 4`（树搜索 TPU 小时级 vs TTRL TPU 天级双尺度 scaling 曲线）、`Fig. 5`（IMO 2024 银牌 28/42 定位）、`Extended Data Table 1`（组合自动形式化 pass@1 仅 `33.3%`）。

## 7. 可能的 Q&A 追问
- **Q**：AlphaProof 都拿到 IMO 2024 银牌、还解出了仅 5 名人类做出的 P6，为什么不能说已经实现数学 RSI？
- **A**：第一，**最难的接口仍靠人类**——IMO 2024 题目由专家人工翻译进 Lean，且自动形式化在组合题 pass@1 仅 `33.3%`；第二，**算力与时间极度不对等**——主 RL + 自动形式化合计约 18 万 TPU days，单道难题 TTRL 还要跑 2–3 天（或基准最高 500 TPU days/题）；第三，**只能在已知库内解题**，不会自主提出新定义、新引理体系或新猜想（理论构建），因此属于强验证窄域的 L3 突破而非通用 RSI。
- **Q**：主 RL 用了约 8,000 万道自动形式化题目，既然自动形式化不忠实，为什么训练没崩？
- **A**：论文明确指出，在主 RL 阶段，每条语法合法的自动形式化陈述**无论是否忠实于原自然语言题**，都构成一个合法的 Lean 形式命题（可尝试证明或反证），因此噪声不会污染 Lean 内核反馈的正确性。但这恰恰说明：**训练阶段可以容忍不忠实，评测与真实科研交付却绝对不能容忍**（这正是 `Faithfulness Gap` 针对的核心矛盾）。
