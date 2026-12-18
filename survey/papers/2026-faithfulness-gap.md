---
id: "2026-faithfulness-gap"
title: "The Faithfulness Gap: Certifying Semantic Equivalence Between Natural-Language and Formal Mathematical Statements"
authors: "Noor Islam S. Mohammad, Tamim Sheikh"
venue_year: "ICML 2026 MusIML Workshop (arXiv:2606.16541v1, 15 Jun 2026)"
url: "https://arxiv.org/abs/2606.16541"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-Faithfulness-Gap：《The Faithfulness Gap: Certifying Semantic Equivalence Between Natural-Language and Formal Mathematical Statements》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 即便接入 **Lean 4** 强验证器，自动形式化仍存在致命的**忠实度鸿沟（Faithfulness Gap）**——语句可过类型检查甚至完全可证，却悄悄编码了另一个定理（如极值定理量词颠倒为平凡真命题）；作者提出无参考答案的 **双向可证性指纹（BPF）+ 反事实探针（CPG）**，在 **DriftBench** 上以 **`3.0%` FPR** 检出 **`89.6%`** 的语义漂移（远超仅类型检查 **`11.4%`**、可证性 **`41.2%`** 与 LLM-judge **`63.3%`**），并用 **FGD** 将漂移生成率从 `19.4%` 降至 `10.3%`（**相对降 `47%`**）。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Verification / Reward / Decoding Pipeline`（在自然语言→Lean 4 自动形式化接口层新增语义等价认证器与奖励引导解码，不修改底层定理证明器内核或基座模型权重）
- **反馈/验证信号**：**Lean 4 + mathlib4 双向蕴含预言机**（`exact?` + `aesop` + mathlib 策略组合，单查询限时 $\tau=30\text{s}$）+ LLM 生成并经机械对照构建的语义探针
- **递归程度判断**：**强验证系统的规约层防线（Specification Verification Infrastructure）**。它本身不是自改进 Agent，而是直接揭示并部分修补“AlphaProof 类形式化 RSI 循环中最薄弱的人机接口”：验证器只能证明 `Proof ⇒ Formal Statement`，无法保证 `Formal Statement ⇔ NL Intent`。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **忠实度形式化与四类语义漂移（§3, Def. 3.1–3.2, Fig. 2, Appendix A）**：用解释分布 $\mathcal{D}_N$ 替代单一金标准，定义 $\varepsilon$-忠实度为 $\Pr_{I\sim\mathcal{D}_N}[\mathcal{T}\vdash F\leftrightarrow I]\ge 1-\varepsilon$。在 400 条前沿自动形式化输出预研中，**`19%`** 存在漂移，其中 **`94%`** 归入四类经典漂移：**量词漂移 $\Delta_\forall$**、**假设缺失/篡改 $\Delta_H$**、**结论漂移 $\Delta_C$**、**类型强转漂移 $\Delta_T$**。以极值定理为例（Appendix A），丢掉非空假设的 `evt_B` 与颠倒量词变为平凡真命题的 `evt_C` 都能通过类型检查，且下游 prover 能顺利闭环 `evt_C` 而不报错。
2. **双向可证性指纹 BPF（§4, Def. 4.1, Prop. 4.2, Fig. 3）**：在环境理论 $\mathcal{T}$ 中用探针集合 $\mathcal{P}$ 的前向指纹 $\Phi_F^+(\mathcal{P})=\{P:\mathcal{T}\vdash F\to P\}$（推出什么）与后向指纹 $\Phi_F^-(\mathcal{P})=\{P:\mathcal{T}\vdash P\to F\}$（什么能推出它）刻画候选 $F$，与自然语言 $N$ 预测的指纹比对。Proposition 4.2 证明**双向缺一不可**：仅前向漏检“严格加强”，仅后向漏检“严格弱化”。*（注：原文 Algorithm 1 在 $\ell(P)=-$ 分支存在笔误，将 `P→F` 印为 `F→P`。）*
3. **反事实探针生成 CPG 与连续等价谱（§5–§6, Fig. 4–5）**：对每类漂移 $D$ **机械扰动** $N$ 构造无歧义的单轴漂移孪生 $N^D$（避免 LLM 自由改写引入多轴混杂），再让 LLM 针对 $(N, N^D)$ 对比生成专杀该漂移的探针（$\mathcal{Q}_D(P)\propto \Pr[N\vdash P]\Pr[N^D\nvdash P]$），用不到一半预算（$k\approx 12$ vs 朴素 $k=32$）追平朴素采样。进一步定义连续得分 **Equivalence Spectrum** $\mathcal{E}(F,N)\in[0,1]$（$\Delta_T$ 权重 `1.5×`，Appendix E），标定三档决策带：Accept（$\ge 0.93$）、Review（$[0.78, 0.93)$）、Reject（$<0.78$）。
4. **自适应预算路由 APBA 与忠实度引导解码 FGD（§7, §9, Fig. 6, Fig. 9）**：APBA 按各漂移类的期望信息增益 $\mathrm{IG}(D)$ 贪心分配探针预算（Theorem 7.1 给出理论压缩比 $\gamma\approx 3.2$）；FGD 则在生成期采样 $m$ 个候选，以低预算 $\mathcal{E}$（每类 $k=8$）重排，若全落入 Review/Reject 带（如 $\mathcal{E}<0.78$），把最显著的见证探针作为上下文修复提示反馈给自动形式化器。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
> **DriftBench 基准（§10, Table 1）**：论文正文声明包含 **`2,183`** 对受控标注的 NL/Lean 4 样本，覆盖 **6 个 `mathlib4` 子领域**（Analysis、Algebra、Topology、Number Theory、Combinatorics、Category Theory），另附 **`384`** 对真实 LLM 自动形式化输出的 **wild split**（双专家标注一致性 $\kappa=0.81$）。*（原表核验备注：Table 1 各单元格相加为 $932+284+348+267+156+145=\mathbf{2,132}$，与正文 `2,183` 相差 51 条，引用时建议注明以正文声明与原表为准。）*

| 评测维度 / 方法 | F1 | Det@3%FPR（漂移检出率） | FPR | 相对开销 | 关键观察 / 原文出处 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Typecheck only`（仅类型检查） | `0.27` | **`11.4%`** (`0.114`) | `0.020` | `1×` | 对 $\Delta_\forall$/$\Delta_H$/$\Delta_C$ 几乎失明（检出率 `0.07/0.05/0.04`，Table 3） |
| `Provability`（类型检查+策略可证） | `0.42` | **`41.2%`** (`0.412`) | `0.030` | `18×` | **核验提示**：Abstract 笼统写作“41.2% for typecheck”，实际对应 Table 2 本行 |
| `BLEU-ref`（对金标准重合度） | `0.55` | `30.1%` (`0.301`) | `0.030` | `1×` | 依赖参考答案且对逻辑等价改写敏感（Table 2） |
| `Back-translation`（回译对比） | `0.66` | `58.9%` (`0.589`) | `0.030` | `4×` | 仍漏检逾 4 成语义漂移（Table 2） |
| `LLM-judge`（前沿大模型直判） | `0.71` | **`63.3%`** (`0.633`) | `0.030` | `2×` | AUC `0.879`（Fig. 7）；wild split $\kappa=0.58$（§11.3） |
| `BPF-naive`（通用探针） | `0.85` | `83.2%` (`0.832`) | `0.031` | `22×` | AUC `0.938`（Fig. 7） |
| **`BPF + CPG`**（反事实探针） | **`0.91`** | **`89.6%`** (`0.896`) | **`0.030`** | `26×` | AUC **`0.962`**；将 LLM-judge 残差错误降约 **`72%`**；分项 $\Delta_\forall$ **`0.94`** / $\Delta_H$ **`0.93`** / $\Delta_C$ **`0.91`** / $\Delta_T$ **`0.66`**（Table 2–3） |
| **`BPF + CPG + APBA`**（自适应预算） | **`0.91`** | **`89.4%`** (`0.894`) | `0.031` | **`8×`** | **降耗 `3.25×`**（墙钟 `26×→8×`）；$\rho=0.87$ 处仅需 $k\approx 9$ 探针 vs 均匀 $k\approx 28$（**`3.1×`**，Fig. 9） |

- **关键消融（Table 4, F1）**：完整 `BPF+CPG` **`0.91`** → 去掉双向匹配（仅前向）暴跌至 **`0.80`（`-0.11`）**；去掉假设丢弃探针 **`0.82`（`-0.09`）**；去掉 CPG **`0.85`（`-0.06`）**；仅 `k=8` 掉至 `0.83`，叠加 APBA 回升至 **`0.89`**。
- **wild split 与跨系统泛化（§11.3, §12）**：384 对真实输出上 `BPF+CPG` 与人类一致性 **$\kappa=0.77$**（逼近人类间 `0.81`，远胜 LLM-judge `0.58`）；误报中 **`63%`** 源于 Lean 策略预言机不完备（30s 超时返回 `?`，经验失效率 $\eta(30\text{s})\approx 0.07$，§8.3）。Isabelle/HOL 初步迁移 F1 = **`0.88`**（vs Lean 4 `0.91`）。
- **FGD 下游降漂移（§9, §11.6, Fig. 11）**：基线自动形式化器漂移率 **`19.4%`** → $m=4$ 时降至 **`10.3%`**（**相对降 `47%`**），$m=8$ 降至 **`8.7%`**（纯重排饱和在 `~14%`，主要增益来自见证探针触发的 re-prompt 修复）。

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持改进形式化管线的证据**：用理论界（Theorem 8.1 漂移检出 $k\ge \alpha(D)^{-1}\log(1/\delta)$ 与 Theorem 8.2 PAC-Faithfulness $k\ge \alpha_0^{-1}\log(1/\delta\varepsilon)$）和受控基准证明，**不依赖金标准参考答案**也能把自动形式化语义错位的检出率从 `11.4%`/`41.2%` 提升至 `89.6%`，并在解码期砍掉近一半漂移输出。
- **暴露的瓶颈 / 反方证据（直击形式化 RSI 的根部缺口）**：
  1. **连 Lean 4 也消除不了“规约鸿沟”**：形式证明器只能验证**内部逻辑自洽**，不能验证**自然语言意图是否被忠实翻译**。这从第一性原理上解释了为何强验证 RSI（如 AlphaProof 在 IMO 2024）在关键评测与真实数学任务上仍不得不依赖人类专家做形式化，否则“刷高可证率”会系统性偏爱被弱化、量词颠倒或平凡化的假命题（`evt_C` 型隐式 reward hacking）。
  2. **仍残留不可忽视的漏检与“惯例漂移”**：即使叠加 `BPF+CPG+FGD`，在 `m=4` / `m=8` 下仍有 **`10.3%`** / **`8.7%`** 的漂移输出；而**惯例漂移（convention drift）**（如把群写成幺半群，Appendix C Case 3）在可证性上完全不可见，只能靠额外的类型签名结构比对（Appendix B，wild split 补回 `+0.04` F1）。
  3. **类型强转难、预言机不完备与算力开销**：$\Delta_T$ 可见证率仅 $\alpha(\Delta_T)\approx 0.31$（检出率仅 `0.66`）；`63%` 假阳性来自 tactic 预算不完备；即便有 APBA 加速 `3.2×`，开销仍为仅类型检查的 **`8×`**（且依赖 LLM 探针标注本身无系统偏差，作者在 §12 明确警示 BPF **只能作人工审核分诊工具，不能当成免审金标准**）。

## 6. 可复用图表素材
- 原文 `Fig. 1`（BPF+CPG+APBA+FGD 完整闭环架构）、`Fig. 2`（四类语义漂移图示）、`Table 2`（Typecheck `11.4%` vs Provability `41.2%` vs LLM-judge `63.3%` vs BPF+CPG `89.6%` 铁证）、`Fig. 7`（ROC 曲线，AUC `0.962`）、`Fig. 11`（FGD 将漂移率从 `19.4%` 压至 `10.3%`/`8.7%`）。

## 7. 可能的 Q&A 追问
- **Q**：既然论文摘要写了“typecheck 41.2%”，为什么我们报告表里写了 `Typecheck only 11.4%`、`Provability 41.2%`？
- **A**：这是精读原文 Table 2 核出的口径差异。原文 Table 2 明确将基线拆成两行：`Typecheck only` 的 Det@3%FPR 为 **`0.114`（11.4%，FPR `0.020`）**，`Provability`（要求策略可证）为 **`0.412`（41.2%，FPR `0.030`）**。摘要把 `41.2%` 笼统归为 "typecheck"，在学术汇报中按 Table 2 精确拆开更严谨。
- **Q**：如果把 BPF+FGD 接进类似 AlphaProof 的闭环，就能让 AI 完全无人值守做数学研究了吗？
- **A**：还不行。第一，BPF 依赖的自然语言探针及其真伪标签仍由 LLM 生成，并未彻底消除“以不可信信号验证不可信输出”的递归误差；第二，FGD 后仍有约 `9%–10%` 漂移率且对 $\Delta_T$ 和惯例漂移脆弱；第三，在开放科研里“人类想要验证的问题本身”往往伴随概念演化与隐含约定，比 `mathlib4` 现有子领域的单句定理更具歧义性。
