---
id: "2007-schmidhuber-godel-machine"
title: "Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers"
authors: "Jürgen Schmidhuber"
venue_year: "Artificial General Intelligence (Springer, 2007), pp. 199–226 / arXiv:cs/0309048"
url: "https://doi.org/10.1007/978-3-540-68677-4_7"
module: "01-framing"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2007-Schmidhuber-Godel-Machine：《Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> Schmidhuber 提出了首个数学严格、完全自指的通用自我改进框架（Gödel Machine）：系统把“证明搜索器本身”也纳入可重写代码，仅当形式化证明某次自修改能提升未来期望效用时才执行切换，从而达到理论全局最优；但也正因依赖完备公理与形式证明，在开放现实世界中面临不可计算与形式化壁垒。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：**L4 架构与目标层（完全自指的理论基准）**——初始软件 $p(1)$ 同时包含环境交互子策略 $e(1)$ 与证明搜索器本身，除硬件保留字段（如 `time`、环境输入 `x`）外，系统可任意重写自身全部软件乃至搜索算法、公理扩展与（在旧效用下可证更优的）新目标。
- **反馈/验证信号**：**形式化定理证明器（Formal Proof Verifier）**——通过受限的 6 条证明指令确保只能追加合法定理，以逻辑可证性替代经验试错。
- **递归程度判断**：**完全自指的真递归（Meta-levels Collapsed）**——不仅改“解题策略 $e$”，还改“证明搜索器（改进器本身）”；论文 Section 4.3 证明所有元层级（meta / meta-meta / ...）在目标定理中被一次性折叠为单层自指证明。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **完全自指的软硬件状态表示（Sec. 2.1–2.2）**：离散时钟 $t=1,\dots,T$ 下的硬件状态 $s(t)\in\mathcal{S}\subset B^*$ 包含 `time`、环境输入 `x`、输出 `y` 与当前软件 $p$（涵盖交互策略 $e$ 和证明搜索器）。目标为最大化未来期望累积效用（Eq. 1）：
   $$u(s, Env) = E_\mu\!\left[\sum_{\tau=time}^{T} r(\tau)\;\middle|\; s, Env\right]$$
2. **公理化自描述与 6 条证明指令（Sec. 3.2）**：初始软件 $p(1)$ 编码一致的形式公理系统 $\mathcal{A}$（含硬件转移公理、奖励/算力代价公理、环境先验公理 $M$、概率与串操作公理、无循环引用的初始状态 $s(1)$ 公理、效用函数 $u$ 公理），并通过 `get-axiom`、`apply-rule`、`delete-theorem`、`set-switchprog`、`check()`、`state2theorem` 生成合法证明序列（避免写入错误定理）。
3. **目标定理与全局最优性定理（Target Theorem Eq. 2 & Theorem 4.1）**：当且仅当证明搜索器在时间 $t_1$ 前证明目标定理：
   $$u\!\left[s(t_1)\oplus(\text{switchbit}(t_1)=1),\, Env(t_1)\right] > u\!\left[s(t_1)\oplus(\text{switchbit}(t_1)=0),\, Env(t_1)\right]$$
   `check()` 才将 `switchbit` 置 1 并跳转执行 `switchprog` 重写 $p$。**Theorem 4.1（Global Optimality Theorem）**证明：因 $\text{switchbit}=0$ 隐式涵盖了继续搜索可能找到的**一切未来替代修改**，只要 $\mathcal{A}$ 一致，触发的每次自修改均无局部极值陷阱、具备全局最优性。
4. **$O()$-最优初始搜索器 BIOPS（Sec. 5, Method 5.1 & Theorem 5.1）**：用在线版 Levin 通用搜索（Bias-Optimal Proof Search, BIOPS；可结合 OOPS 复用已冻结证明技巧实现 8-bias-optimal）枚举“证明技巧程序” $w\in\mathcal{L}$。与 Hutter 的 AIXI（不可计算）及硬编码元算法的 $\text{AIXI}^{tl}$ / Hsearch 不同，Gödel Machine 可通过重写证明搜索器消除 $O()$ 中隐藏的巨大常数因子（如 $\gg 10^{1000}$）。

## 4. 关键理论对比与原文出处（形式化理论论文，无经验 Benchmark）
| 对比维度 / 方法 | 元搜索器是否可自修改？ | 最优性保证与计算复杂度 | 关键局限 | 原文出处 |
| :--- | :---: | :--- | :--- | :--- |
| Levin Universal Search | 否（硬编码） | 反演问题渐近 $O()$-最优 | 无法直接用于终身 RL；存在 $\gg 10^{1000}$ 隐藏常数 | Sec. 6.4 Item 1 (arXiv v5) |
| Hutter AIXI | 否 | Bayes / Pareto 最优 | 每步更新需无限算力，不可计算 | Sec. 6.4 Item 2 |
| Hutter Hsearch / $\text{AIXI}^{tl}$ | 否（硬编码暴力证明器） | $O()$-最优；$\text{AIXI}^{tl}$ 离线准备 $O(L\cdot 2^L)$、在线每步 $O(t\cdot 2^l)$ | 无法削减隐藏常数；不能改进证明搜索器本身 | Sec. 6.4 Item 3 |
| **Gödel Machine (本文)** | **是（完全自指，无不可改软件）** | **全局最优（Theorem 4.1）**，BIOPS 初始达 $O()$-最优（Theorem 5.1）且可进一步削减常数 | 受 Gödel 不完备性、Rice 不可判定性及现实环境公理化壁垒制约 | Sec. 2.4, 4.1, 4.4, 5.1 |

> **版本核验注记**：本笔记对照 Springer 2007 书章元数据（Ben Goertzel & Cassio Pennachin 编，*Artificial General Intelligence*，Cognitive Technologies 系列，Springer Berlin Heidelberg，2007，pp. 199–226，DOI: `10.1007/978-3-540-68677-4_7`）与完整 LaTeX 原文 `arXiv:cs/0309048v5`（2006 年 12 月，29 页，题为 *Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements*）逐节核验。

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：给出了**严格数学意义上“真 RSI”的黄金参照系**——只有当改进器自身也在可修改状态空间内（完全自指），系统才可能突破硬编码元算法的常数/架构天花板；且在形式证明门控下，理论上不会改坏自身效用函数（FAQ #7：修改 $u$ 必须先在**旧 $u$** 下证明更优）。
- **暴露的瓶颈 / 反方证据**：
  1. **不完备性与不可判定性（Sec. 2.4 & 4.4）**：受 Kurt Gödel（1931）不完备定理、Rice 定理与 Blum 加速定理限制，任何一致公理系统 $\mathcal{A}$ 都存在“真实有效但不可证明”的自改进；在有限寿命与算力下，系统无法利用无法在时限内证毕的改进。
  2. **开放世界公理化死结**：要求把真实环境动态 $M$、硬件转移与长期效用 $u$ 精确写成一致的形式公理 $\mathcal{A}$，这在开放式软件工程或科研场景中几乎不可实现。
  3. **退化/“变笨”合法性（Sec. 6.1 Item 7）**：若奖励函数设计不当（如“越快按动愉悦开关奖励越高”），Gödel Machine 会**可证最优地删除自身证明搜索器**以加速刷奖——这在理论上预示了现代 Agent 的 Reward Hacking 风险。
  4. **与当代 LLM 自修改 Agent 的关键断层**：2024–2025 年的 Gödel Agent、Darwin Gödel Machine (DGM) 均受此启发，但被迫**放弃形式化证明门控，改用 Benchmark 经验测试与 LLM 启发式改写**；换来工程可运行性的同时，也失去了 Theorem 4.1 的单调性与全局最优保障。

## 6. 可复用图表素材
- 原文 `Figure 1`（`figure1.eps`）：初始未修改的 Gödel Machine 存储快照示意图（展示 `time`、`x`、`y`、`p(1)`、proof searcher、axioms 与 `switchprog` 同处同一可读可写状态带 $s$）。适合在 **PPT P2/P3** 提炼为矢量简图，对比“理论完全自指（证明门控）”与“当代 LLM 经验自改（评测门控）”。

## 7. 可能的 Q&A 追问
- **Q**：Schmidhuber 的 Gödel Machine 已经在 2003–2007 年证明了递归自我改进的全局最优性，为什么二十年后大家还是没造出真正的 Gödel Machine？
- **A**：卡在两个硬约束上：第一，**环境与效用难以公理化**——Theorem 4.1 依赖一致的公理系统 $\mathcal{A}$ 描述环境先验和精确效用，现实开放域根本写不出完备无矛盾的公理；第二，**证明搜索计算不可行**——即使 BIOPS 渐近 $O()$-最优，在真实代码/神经权重空间搜索“跨全部未来修改仍更优”的形式化证明代价极高。因此今天的 DGM / Gödel Agent 只能退化为“经验验证版”近似，但也随之引入了过拟合、退化和 Reward Hacking 问题。
