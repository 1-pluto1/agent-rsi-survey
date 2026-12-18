---
id: "2026-self-improvement-problem"
title: "The Self-Improvement Problem"
authors: "Brian B. Moser, Stanislav Frolov, Tobias C. Nauen, Federico Raue, Andreas Dengel"
venue_year: "arXiv 2026 (15 Oct 2026, arXiv:2610.21646)"
url: "https://arxiv.org/abs/2610.21646"
module: "01-framing"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-Self-Improvement-Problem：《The Self-Improvement Problem》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> **把“验证器天花板”从经验口号升格为可计算性定理（含 Lean 4 机械化验证）**：DFKI / RPTU 团队证明，在无界通用自改进设定下，一旦候选更新可自指地依赖评估门控，**任何必停机（total computable）的自动化门控——无论判定式（Theorem 1）、搜索式（Theorem 2）、有界误差随机式（Proposition 1）、隐藏/有状态式（Sec. 5）还是多智能体流水线（Appendix A）——都不可能同时保证可靠性（Soundness）与非保守性（Completeness）**；即便退回“有界评估 + 有限提案预算”的可判定区间用穷举仿真恢复单轮保证（Theorem 3），**无对抗、无自指的连续更新链仍可每轮严格抬升有界代理分（`0→k`），同时令真实语义分单调下滑（`2k→k`，Proposition 2）**。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：面向所有以“可计算自动门控”把关的程序化自改进环路（统一把 Agent 建模为程序编号/Gödel 数 $p\in\mathbb{N}$、部分可计算行为 $\varphi_p$，覆盖代码补丁、Prompt 重写、权重检查点与工具策略；Sec. 1–2）。
- **反馈/验证信号**：抽象对比**不可计算的真实语义目标 $J:\mathbb{N}\to\mathcal{S}$**（Eq. 2）与**必停机的代理门控**——包括判定器 $V:\mathbb{N}\times\mathbb{N}\to\{0,1\}$（Eq. 3，对应奖励模型、单测套件、静态分析器或 LLM 审稿人）与搜索器 $S:\mathbb{N}\times\mathbb{N}\to\mathbb{N}\cup\{\bot\}$（Def. 4，可读取提案枚举器代码索引 $e$）。
- **递归程度判断**：**纯理论边界刻画（无实验系统）**。不否定特定受限场景下的自改进可行性（Sec. 8），而是划定“无界通用自指区间（保证坍缩）”与“显式有界预算区间（单轮代理保证可恢复，但跨轮漂移仍在）”的数学分界线。

## 3. 关键技术机制与形式化定理体系（Sections 2–8 & Appendices A–B）
1. **对角线自指攻击：判定与搜索双双失效（Thm. 1–2, Fig. 1–2）**：
   - **Kleene 递归定理（Eq. 1）**：对任意全可计算 $f:\mathbb{N}\to\mathbb{N}$，存在不动点 $e$ 使 $\varphi_e = \varphi_{f(e)}$。
   - **Theorem 1（无可靠且完备的判定器，Sec. 3）**：对极简语义分 $J(p)=\mathbf{1}[\varphi_p(0)\downarrow=1]$（Eq. 4），构造“被批准则输出 $0$、被拒绝则输出 $1$”的对角候选 $q$（Eqs. 5–6），迫使任意全可计算 $V$ 必然违反 **Soundness**（$V(p,q)=1\Rightarrow J(q)>J(p)$）或 **Completeness**（$J(q)>J(p)\Rightarrow V(p,q)=1$）。**Remark（一般性）**：仅需 $J$ 满足 **外延性（extensionality）** 与 **可达可比性（attainable comparability，$\exists \psi_{\mathrm{lo}},\psi_{\mathrm{hi}},\,J(\psi_{\mathrm{lo}})<J(\psi_{\mathrm{hi}})$）**，定理即对任意严格偏序目标成立；作者坦承判定版接近关系形式的 Rice 定理，但给出的是**构造性“以门控为神谕”的 Evaluator Hacking 见证**。
   - **Theorem 2（无可靠且弱完备的搜索器，Sec. 4）**：即使把逐项判定放宽为“只要提案枚举器 $E_e$ 中存在改进就返回其中一个”（Def. 3–4），**且允许搜索器直接读取 $E_e$ 的源代码索引 $e$**，枚举器仍可借助 Kleene 不动点构造 $E_{e^\star}(p,0)=q_{e^\star}$（Eqs. 8–9），当 $S(p,e^\star)=q$ 时令 $q$ 输出 $0$，否则输出 $1$ 且其余提案均为 $p$，迫使 $S$ 失败。
2. **防御变体均无法绕过普遍不可能界（Sec. 5 & Appendix A）**：
   - **随机门控（Proposition 1）**：即便允许抛硬币且错误率有界（$J(q)>J(p)$ 时接受率 $\ge 2/3$，否则 $\le 1/3$，每条硬币路径均停机），由 **König 引理** 可枚举有限决策树并精确计算接受概率 $\alpha(p,q)$，按 $\ge 1/2$ 去随机化回全可计算 $V'$，直接与 Thm. 1 矛盾（文内亦引用 de Leeuw et al., 1956 将条件弱化至以概率 1 停机；并指出以 $\ge 2/3$ 输出固定值的随机搜索器同理被 Thm. 2 排除）。
   - **隐藏门控（Hidden）与有状态门控（Stateful）**：隐藏代码只阻断*特定攻击者*构造对角程序，**不改变普遍保证为假**，且在查询交互、接收/拒绝结果与日志泄漏下会退化；对跨轮有状态门控，固定任意可达状态 $s$ 得到 $V_s(p,q)=V(p,q,s)$，Thm. 1 逐状态成立。唯独**人类监督（Human oversight）**不属于全可计算程序，落在定理约束之外。
   - **多智能体流水线（Appendix A, Eqs. 13–16）**：将 $\mathcal{A}=(P,R,O,\Pi)$ 经编译器 $\mathsf{Comp}$ 归约为单程序（Eq. 13），只要在可控性假设（Eq. 14）下，提案者能通过**直接查询、结果反馈或审稿记录泄漏**（Sec. A.3）条件化于门控，对角通道即原样保留（仅当候选生成与门控完全独立时失效，Sec. A.5）。
3. **显式有界恢复单轮可判定性（Thm. 3 & Prop. 3）**：
   - 定义时间上界 $T$ 下的有界得分 $J_T(p)$（Def. 5, Eq. 10）；固定评估步数 $T$、提案预算 $B$ 与生成步数上界 $T_E$（Remark 指出三者可推广为任意全可计算函数 $T(p,e), B(p,e), T_E(p,e)$），穷举仿真器 $S_{T,B,T_E}$ 必停机且对 $J_T$ 同时满足 **Soundness** 与预算内 **Weak Completeness**（**Theorem 3**, Sec. 6）。*为何对角线断裂（Sec. 8）？* 因为在候选 $q$ 内模拟需遍历 $B$ 个候选、各耗时至多 $T$ 步的 $S_{T,B,T_E}$ 必然超过 $T$ 步，迫使 $J_T(q)=0$。
   - **交互式环境扩展（Appendix B, Proposition 3）**：仅有有限视界 $H$ 尚不足以保证可计算性；唯有同时满足**有限动作集 $A$（含默认动作 $a_0$）、有限观测集 $O$、有限视界 $H$、单步算力上限 $T_{\mathrm{step}}$、以及有理数值的可计算转移概率 $\mu$ 与奖励 $r$** 五项前提，交互得分 $J^{\mathrm{int}}:\mathbb{N}\to\mathbb{Q}$ 才可精确比较（若为一般可计算实数，严格不等式 $J^{\mathrm{int}}(q)>J^{\mathrm{int}}(p)$ 因相等性不可判定而失效，仅剩带已知间隔的单侧保证）。
4. **跨轮代理漂移反例（Sec. 7, Eqs. 11–12, Proposition 2）**：
   - 将单输入分数推广到 $n=2k$（$k\ge 1$）个任务：$J^{(n)}(p)$（Eq. 11）与限时分 $J_T^{(n)}(p)$（Eq. 12）。构造程序序列 $p_0,\dots,p_k$：对 $x<i$ 立即输出 $1$；对 $i\le x<n-i$ **空转 $T+1$ 步后**输出 $1$；对 $x\ge n-i$ 输出 $0$。则每轮满足 $J_T^{(n)}(p_i)=i$ 且 $J^{(n)}(p_i)=n-i$——**完全无需自指或对抗者**，每轮更新都以“丢失更多慢速正确解”换取“新增一个快速正确解”，在 Thm. 3 的可判定区间内持续通过完美有界门控。

## 4. 核心定理与边界对照表（纯理论论文，无实证 Benchmark 表）
| 结论 / 结果 | 门控与环境设定 | 保证能否同时成立（Sound + Complete） | 核心机制 / 关键定量构造 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **Theorem 1** | 无界程序 + 判定器 $V(p,q)$ | **否** | Kleene 不动点构造“批则 0、拒则 1”的自指候选 $q$；一般性仅需外延性与可达可比性 | Sec. 3, Eqs. (4)–(6) |
| **Theorem 2** | 无界程序 + 搜索器 $S(p,e)$（可读枚举器代码） | **否**（Sound + Weak Complete） | 枚举器将对角候选放在 $E_{e^\star}(p,0)$，其余全为 $p$，迫使 $S$ 必然出错 | Sec. 4, Eqs. (7)–(9), Fig. 2 |
| **Proposition 1** | 无界程序 + 有界误差随机门控（错误率 $\le 1/3$） | **否** | König 引理枚举有限硬币树，按接受率 $\ge 1/2$ 去随机化归约为 Thm. 1 | Sec. 5 |
| **Theorem 3** | 有界步数 $T$ + 有限预算 $B$ + 生成上界 $T_E$ | **是（仅相对 $J_T$）** | 穷举仿真必停机；候选内部跑门控必超 $T$ 步，打断对角线 | Sec. 6, Def. 5, Eq. (10), Sec. 8 |
| **Proposition 2** | $n=2k$ 任务有界门控下的多轮更新链 | **跨轮漂移不可防** | 零对抗、零自指：$J_T^{(n)}$ 从 **`0→k`** 严格递增，真实 $J^{(n)}$ 从 **`2k→k`** 严格递减 | Sec. 7, Eqs. (11)–(12) |
| **Proposition 3** | 有限视界交互式环境 $J^{\mathrm{int}}$ | **仅在 5 项强前提下成立** | 需有限 $A,O,H$ + 单步上限 $T_{\mathrm{step}}$ + **有理数** $\mu,r$，否则严格比较不可判定 | Sec. 8, App. B |
| **App. A 归约** | 多智能体流水线 $\mathcal{A}=(P,R,O,\Pi)$ | **否**（存在反馈通道时） | 编译为单程序 $\mathsf{Comp}(e)$，查询/结果/日志泄漏均重现对角通道 | App. A.1–A.5, Eqs. (13)–(16) |

**Lean 4 形式化核验边界（开源仓库 [`Brian-Moser/SelfImprovementProof`](https://github.com/Brian-Moser/SelfImprovementProof)，Lean `v4.29.0`）**：
- **已机械化证明**：`Theorem1.lean`（Thm. 1）、`Theorem2.lean`（Thm. 2）、`Theorem3.lean`（Thm. 3，对提案预算 $B$ 归纳验证具体穷举器）。
- **未纳入 Lean 证明**：Proposition 1（随机门控）、Proposition 2（多轮漂移）、Proposition 3（交互环境）与 Appendix A（多智能体归约）。
- **公理化边界**：`Defs.lean` 通过抽象 `ComputationModel` **公理化**了通用部分可计算函数 $\varphi$、输出 0/1 的停机程序、**Kleene 递归定理**与两条 $s$-$m$-$n$ 构造原则（仓库 README 明确说明该经典递归论底座尚未用 Mathlib `Computability.Partrec` 消去）。

## 5. 局限性与对“能否形成真 RSI”及 VaG / TRUST / Gödel Machines 的启示
- **对本综述核心论点的强化（支持“结构性边界”判断）**：
  1. **与统计型 Reward Hacking 的本质区别（Sec. 9）**：Skalse et al. (2022)、Goodhart 定律讨论的是**代理指标设定有误（misspecified）导致的统计偏差**；本文证明即便门控试图**精确追踪真实语义 $J$**，只要行为无界且可自指依赖门控，结构性不可判定仍不可消除——光靠“把 Reward Model 训得更好”无法闭合这一缺口。
  2. **对 Gödel Machines 的精准定位（Sec. 8–9）**：Schmidhuber (2003/2007) 属于“**携带证明的更新（proof-carrying updates）**”，天然满足单侧 Soundness（安全），但对 Thm. 1 的 $J$，真改进集合 $\{(p,q): J(q)>J(p)\}$ **不是可计算枚举集（c.e.）**——因为见证 $J(p)=0$ 属于 **$\Pi_1$ 事实**——而任何固定证明系统的可接受集必为 c.e.，因此**Gödel Machine 在数学上必然漏掉无穷多真实改进**。
  3. **本综述延伸推论：对 VaG（`2026-self-evo-backfires`）与 TRUST（`2026-trust-rsi`）的含义** *(注：Moser et al. 原文未直接引用或评测 VaG 与 TRUST，以下为框架映射)*：VaG 的外部 Holdout 执行回放与 TRUST 的统计显著性门控均工作在 **Theorem 3 的有界可判定区间**内，分别治标“跨轮缺陷记忆污染”与“有限样本随机方差”；但 **Proposition 2** 表明，只要代理评估仍受限于固定超时/固定任务分布，**即使单轮门控完美无误且统计显著，连续接受的更新链仍可能悄悄侵蚀预算之外的长期真实能力**。这直接印证了 Moser et al. 给出的两条工程铁律：**① 定期用更大预算重评（Sec. 7）；② 保留环路之外的人类/外部锚定（Sec. 5, Sec. 10）**。
- **暴露的局限 / 使用时严禁过度外推之处（Sec. 8）**：
  1. **最坏情况普遍界**：Thm. 1–2 否定的是“对所有候选和生成器都一致成立的万能门控”，**不证明特定受限工程系统无法实现有效自改进**。
  2. **技术工具本身并非新发明**：作者在 Sec. 1 明确声明所用对角化、$s$-$m$-$n$ 与 Kleene 递归定理皆为经典工具，贡献在于面向现代 ML 验证门控 RSI 环路的统一形式化。
  3. **自适应漂移速率仍是开放问题（Sec. 7, Sec. 10）**：Proposition 2 仅构造了静态固定预算 $T$ 下的漂移反例；当提案者**主动适应重评时间表**时，漂移能以多快速度累积尚未给出定量上界。
  4. **现实 LLM 并非显式构造 Kleene 不动点**：虽然多智能体结果反馈与日志泄漏提供了隐式预测门控的通道（App. A.3），但定理刻画的是“对抗能力上界”，而非声称当前 LLM 已在权重中实现精确对角程序。

## 6. 可复用图表素材
- 原文 `Figure 1`（判定/搜索环路中的自指结构：提案枚举器 $E_e$ 生成行为依赖门控 $S$ 决策的候选 $q$）：极适合放 **PPT P2/P3** 或 **P7（验证器天花板）**，一图讲清“为何不是 Reward Model 不够强，而是自指结构破产”。
- 原文 `Figure 2`（Theorem 2 的对角线构造图）：适合 **Q&A / Backup**，当老师追问“改成搜索+看源码能不能绕开”时直接亮图。
- **建议自绘双栏示意图（基于 Thm. 3 vs. Prop. 2）**：左栏展示“无界自指区 → 保证坍缩”，右栏展示“有界预算区 $J_T^{(n)}: 0\to k$ 上升、真实 $J^{(n)}: 2k\to k$ 同步下跌”的剪刀差曲线，直连模块 4 实证相变。

## 7. 可能的 Q&A 追问
- **Q**：既然 Theorem 1 只是 Rice 定理在“双程序改进关系”上的换皮，这篇论文真正的新贡献在哪里？
- **A**：作者在 Sec. 3 的 *Remark (Relation to Rice's theorem)* 里非常诚实地自己回答了三点：① **构造性自指**：不只是说“不可判定”，而是构造出“被批就坏、被拒就好”的 Evaluator Hacking 见证，且直接归约推广到多智能体流水线（App. A）；② **削弱到搜索仍失败（Thm. 2）**：Rice 定理管不到“只求找一个改进且允许读取生成器源代码”的搜索任务，但 Thm. 2 证明它一样不可能；③ **给出恢复与残留漏洞**：Thm. 3 标出“显式可计算预算”如何打断对角线，Prop. 2 则首次揭示**恢复单轮可判定性后，零对抗的多轮代理漂移依然存在**，并配了 Lean 4 机械化校验（Thms. 1–3）。
- **Q**：只要不让提议 Agent 看到评估器代码、再加随机性或换一个更强的评审 Agent，能不能突破这个不可能定理？
- **A**：**都不行（至少在保证层面不行）**：① **随机性**被 Proposition 1 彻底封死（有界误差概率门控可经 König 引理去随机化归约为 Thm. 1）；② **隐藏代码**只是增加特定攻击者的难度，既不修复普遍保证，也会在反复接收/拒绝反馈和日志泄漏中被学习逼近（Sec. 5, App. A.3）；③ **加评审 Agent（多智能体）**则被 Appendix A 通过编译器 $\mathsf{Comp}$ 归约回单程序。唯一真正跳出定理范围的是**把决策锚定在全可计算环路之外（人类监督 / 物理现实反馈）**，或**显式接受有界预算与定期扩容重评**。
