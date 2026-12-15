---
id: "2026-self-evo-backfires"
title: "When Self-Evolution Backfires: Pre-Commit Gating against Skill Contamination in LLM Agents"
authors: "Linfang Shang, Ming Xu, Yiding Sun, Tianle Xia, Lingxiang Hu, Lan Xu, Ning Zheng"
venue_year: "arXiv 2026 (Tencent, Aug 2026, v2 Sep 2026)"
url: "https://arxiv.org/abs/2608.05810"
module: "04-bottlenecks-and-critique"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-Self-Evo-Backfires：《When Self-Evolution Backfires: Pre-Commit Gating against Skill Contamination in LLM Agents》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 即便冻结模型权重、仅让 Agent 从自身完成任务的轨迹中蒸馏可复用自然语言技能（Skill Distillation），**无门控的自我演化也并非单调提升，而是存在陡峭的“能力–污染相变（Capability–Contamination Phase Transition）”**：在 Terminal-Bench 2 上无条件积累于第 3 轮达峰（`62%`，105 技能）后于第 5 轮崩塌回 `50%`（179 技能，Hard 题从 `53%` 跌回 `35%`）；更致命的是，缺陷技能一旦进入上下文就会在后续轮次衍生出“受污染子代技能”，导致**结构性不可逆**——事后删除全部 8 个罪魁源技能仅挽回 `1.7pp / 12.3pp`（连上帝视角全血缘清理仍永久损失 `5.6pp`），证明**基于外部确定性验证器的预提交门控（Verifier-as-Gatekeeper, VaG）**是维持正向演化的结构性前提而非可选项。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Prompt / Memory` | `Tools / Workflow / Code Scaffold`（L1–L2 非权重经验/技能库自演化：$M_r = M_{r-1} \cup G(S_r)$，技能以含触发条件与操作指导的结构化自然语言形式注入系统提示词，覆盖 Voyager / ExpeL / AWM / ACE / AHE 共享范式）
- **反馈/验证信号**：Terminal-Bench 2（Harbor Docker 容器内**确定性外部校验器**，零 LLM 打分）；VaG 门控内部结合确定性 Schema 校验 + 独立 14 题 `Holdout` 子集确定性 A-B 回放 + 单次 LLM 语义审查
- **递归程度判断**：5 轮滚动式自主蒸馏闭环（$S_r \sim \pi(\cdot \mid M_{r-1})$）——**核心反方证据揭示：当自演化输出重新成为下一轮自蒸馏的上下文输入时，无验证门控的递归会形成“跨轮污染链”，将早期收益连本带利吐回；而唯一能将其拉回单调增长的 VaG 机制，本身又重度依赖高保真外部 `Holdout` 执行回放验证器（去掉即暴跌 `-10pp`）**。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **三层技能污染分类学与相变形式化（Sec. Methodology, Eq. 1–4）**：将技能集 $A$ 在留出集 $\mathcal{D}_{\text{holdout}}$ 上的注入增益定义为 $g(A,\tau)=R(M\cup A,\tau)-R(M,\tau)$，区分三类污染：
   - **个体污染（Individual）**：单条技能单独注入即拉低成功率，$g(\{s\},\tau) < 0$；
   - **组合污染（Combinatorial）**：两条技能单独无害（$g(\{s_a\})\ge 0,\; g(\{s_b\})\ge 0$），联合注入却因建议冲突而掉点（$g(\{s_a, s_b\},\tau) < 0$）——**任何逐条独立审查都无法发现**；
   - **系统污染（Systemic）**：宏观表现为倒 U 型非单调曲线，越过临界池大小 $k^* = \arg\max_k P(k)$ 后新增技能的净边际收益由正转负。
2. **跨轮谱系传播与结构性不可逆定理（Eq. 5）**：由于第 $r$ 轮技能是在活体技能池 $M_{r-1}$ 上下文中蒸馏生成（$S_r \sim \pi(\cdot\mid M_{r-1})$），缺陷源技能 $s$ 的错误推理会被后续轮次衍生技能 $\text{desc}(s)$ 继承而不显式引用 $s$；因此事后删源严格劣于全血缘清除：$R(M_r \setminus \{s\}) < R(M_r \setminus (\{s\} \cup \text{desc}(s)))$，且真实系统缺乏血缘溯源记录，使**事后补救存在无法靠更强检测器弥合的恢复缺口**。
3. **预提交验证门控——Verifier-as-Gatekeeper (VaG) 渐进信任层级（Fig. 2, Eq. 6–7）**：建立 `Cold ≺ Warm ≺ Hot` 三层准入制度（新蒸馏技能默认进 `Cold` 对 Agent 不可见，仅 `Hot` 注入运行时上下文）：
   - **Gate 1（`Cold → Warm`，个体无害性合取门）**：$G_{\text{C}\to\text{W}}(s) = \nu_{\text{struct}} \land \nu_{\text{exec}} \land \nu_{\text{sem}}$，串联三大异质审查器——`SchemaCritic`（确定性格式校验，0 次 LLM 调用）、`ExecCritic`（在 14 题 `Holdout` 上单技能 A-B 回放，要求 $R(M\cup\{s\})\ge R(M)$，0 次 LLM 调用）、`AgentCritic`（单次 LLM 语义检查编造事实/自相矛盾/不安全操作）。前两道低成本闸门过滤掉绝大多数候选。
   - **Gate 2（`Warm → Hot`，组合安全性边际增益贪心选择）**：针对非全局单调的联合效用 $f(H)=\mathbb{E}_{\tau\sim\mathcal{D}_{\text{holdout}}}[R(\text{agent}\oplus H,\tau)]$（$k=3$ 次回放均值），在 Gate 1 放行的少量 Warm 候选（$|W|\le 15$）上逐一贪心加入使联合性能**严格提升**的技能，直接拦截组合冲突（每轮至多 $|W|-1\le 14$ 次联合回放）。
4. **跨模型与跨基准无再演化迁移检验（Sec. Experiments）**：严格划分 Terminal-Bench 2 三 disjoint 子集——`Event-50`（驱动 5 轮演化）、`Holdout-14`（仅用于门控回放）、`Test-25`（全流程不可见）；主干模型 `Hy3` 演化冻结 R5 Hot 池后，零重新演化直接迁移至 4 个异构底座（DeepSeek-V4-Pro、GPT-5.4、Claude Sonnet 4.5、Qwen3.6-35B-A3B）及 InterCode NL2Bash（200 题）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 实验维度 / 配置 | 基线 / 对照分数 | VaG / 核心实验结果 | 关键观察（相变 / 不可逆 / 验证器依赖） | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **主实验：Terminal-Bench 2（Event-50, 5 轮演化, $k=3$, `Hy3`）** | `Seed`（3 手写技能）：**`46%`**（Hard `35%`, `0.35M` tok）；**`Ungated`（无门控）**：R1 `48%`（35 技能）→ R2 `60%`（68 技能，Hard 达峰 `53%`）→ **R3 达峰 `62%`（105 技能, `1.30M` tok）** → R4 `52%`（141 技能）→ **R5 塌缩回 `50%`（179 技能，Hard 跌回 `35%`！）** | **`VaG`（预提交门控）**：R1 `52%`（5）→ R2 `58%`（15）→ R3 `62%`（25）→ R4 `68%`（30）→ **R5 `72%`（37 技能, `0.94M` tok）**，Hard 题飙升至 **`59%`** | 实证捕捉陡峭**能力–污染倒 U 相变**：无门控演化 R5 比 R1 仅高 `2pp` 却膨胀 5 倍技能库；VaG 实现 5 轮**单调增长**，比 Ungated R5 高 **`+22pp`**、比 Ungated 峰值 R3 高 **`+10pp`**（超越“Oracle 早停”），且技能池缩小约 **`5×`**（`37` vs `179`）、单次推理 Token 反而更省 | Table 1 & Fig. 3 |
| **事后回滚不可逆分解（Event-50, R3 峰值 → R5 崩塌）** | Ungated 峰值（R3）：**`62.3%`**；Ungated 崩塌态（R5）：**`50.0%`**（净跌 **`-12.3pp`**） | **仅删 8 个污染源技能（Source-only Rollback）**：仅回升至 **`51.7%`（仅挽回 `+1.7pp`，Table 1 取整 `50%→52%` 约 `17%` 跌幅）**；**上帝视角全血缘清理（Oracle Cleanup）**：仅回升至 **`56.7%`（`+6.7pp`）**，仍残留 **`5.6pp` 永久不可逆损失**；VaG（`72.0%`）超 Oracle **`+15.3pp`** | **铁证“先放行后清理”行不通**：单条 R3 `git-conflict` 缺陷技能在 R4 衍生出 merge/rebase 两条子代技能，删源后仍在 `Test-25` 的 7 道 git 题里持续搞砸 4 道 | Sec. Post-hoc Rollback Analysis, Table 1 & Fig. 4 |
| **VaG 组件消融（Event-50, R5）** | Full VaG：**`72%`**（37 技能） | `− Schema validation`：`70%`（`-2pp`, 37）；`− Semantic check`：`68%`（`-4pp`, 40）；**`− Marginal-gain gate`：`64%`（`-8pp`, 池膨胀至 `58`）**；**`− Holdout replay`：`62%`（`-10pp`, 池增至 `45`）** | 三大审查器互补不可替代；**去掉 `Marginal-gain` 池涨至 58 却暴跌 `-8pp`** 直接证实**组合污染**；**去掉 `Holdout` 执行回放暴跌 `-10pp`（最大跌幅）**，证明缺乏外部可执行验证器时纯格式/LLM 语义审查远不足以守门 | Table 2 |
| **跨模型迁移（未见 `Test-25`，冻结 `Hy3` R5 Hot 池，零再演化）** | 各底座 `Seed`：`Hy3` `32%`、`DeepSeek-V4-Pro` `32%`、`GPT-5.4` `44%`、`Claude Sonnet 4.5` `48%`、`Qwen3.6-35B-A3B` `36%` | 冻结 VaG Hot 池全线正向涨点（**`+8` 至 `+16pp`**）：`Hy3` `44% (+12)`、`DeepSeek-V4-Pro` `40% (+8)`、`GPT-5.4` **`56% (+12)`**、`Claude Sonnet 4.5` **`56% (+8)`**、`Qwen3.6-35B-A3B` **`52% (+16)`** | 经门控沉淀的 37 条技能具备跨模型通用工程知识，而非过拟合原底座或 `Event-50` 的噪声伪影；更强底座能从中榨出更高绝对收益 | Table 3 |
| **跨基准迁移（`InterCode NL2Bash`, 200 题，冻结 R5 池）** | `Seed`（3 技能）：`57.5%`；`Ungated (R5)`（179 技能）：`65.5%`（`+8.0pp`） | **`VaG (R5)`（37 技能）：`69.0%`（`+11.5pp`）** | 门控池以约 `1/5` 体积继续胜出；单步短任务中 Ungated 未跌破 Seed，反衬**长程多步任务（TB2 Hard 题）才是污染链引爆最惨烈的重灾区** | Table 4 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据（工程破局启示）**：VaG 证明在存在确定性沙箱验证器的受限工程域（Shell / 终端运维），通过“冷/温/热三层预提交门控 + 异质审查器 + 组合边际增益贪心筛选”，不仅能消除非权重技能演化的倒 U 崩塌，还能沉淀出紧凑（`5×` 更小）、可跨 5 个异构大模型和跨基准迁移的通用技能资产。
- **暴露的瓶颈 / 反方证据**：
  1. **证伪“不动权重、只积累经验/技能就能稳步自举”的直觉**：这是 L1/L2 层级的“**上下文版 Model Collapse / 自演化反噬**”——哪怕每条技能都源自 Agent 自己跑通的轨迹、且没有任何外部攻击者，无门控积累也会在临界规模 $k^*$ 后因组合冲突与跨轮血缘污染发生**不可逆塌缩**。
  2. **彻底堵死“先跑通再事后回滚”的侥幸心理**：Fig. 4 量化拆解表明，一旦缺陷进入递归蒸馏循环，连具备完美溯源记录的 Oracle 全血缘清理都无法恢复将近一半的性能跌幅（`5.6pp / 12.3pp`），这意味着长程 RSI 闭环对门控的容错率极低。
  3. **VaG 的成功反过来坐实了“验证器天花板”**：Table 2 消融明确显示，VaG 最大的性能护城河正是**外部确定性沙箱的 `Holdout` 执行回放**（去掉即掉 `-10pp`，跌回与无门控峰值持平的 `62%`），且当前仅在 50+14+25 题可控终端沙箱、5 轮预算内验证（论文坦承 Event-50 属蒸馏集上限且 $n=50$ 的 95% Wilson CI 宽约 `30pp`，Test-25 上 Hy3 绝对值仅 `44%`）；一旦走向缺乏廉价确定性 `Holdout` 回放环境的开放域任务，如何构建低成本、无过拟合的预提交门控仍是核心悬案。

## 6. 可复用图表素材
- **原图参考 1**：Shang et al. (2026), **Fig. 3 & Table 1**（Terminal-Bench 2 Event-50 五轮曲线：红线 Ungated 在 R3 `62%` 达峰后崩塌至 `50%` vs. 蓝线 VaG 单调攀升至 `72%` 且技能池缩小 `5×`）——极适合 **P9** 与 Yue et al. 收益递减图并列，直观展示“非权重自演化也会反噬崩塌”。
- **原图参考 2**：Shang et al. (2026), **Fig. 4**（不可逆性柱状拆解图：Peak `62.3%` → R5 `50.0%` → 删源 `51.7%` → Oracle 全血缘 `56.7%` → VaG `72.0%`）——**Backup Slide B2/B3 与 Q&A** 封神证据！

## 7. 可能的 Q&A 追问
- **Q**：既然 L3 改权重容易坍缩或破坏安全，那我们不改模型权重，只像 Voyager / ExpeL / ACE 那样不断积累自然语言技能库和经验记忆，是不是就能安全、单调地自我改进？
- **A**：不能。Shang et al. (arXiv Aug 2026) 在 Terminal-Bench 2 上直接证伪了“技能积累越多越强”的直觉：
  1. **存在陡峭的能力–污染倒 U 相变**：哪怕每条技能都来自 Agent 自己完成的轨迹，无门控积累在 R3 达到 `62%`（105 技能）后，R5 崩塌回 `50%`（179 技能，Hard 题从 `53%` 掉回 `35%`，Table 1）。
  2. **污染通过跨轮衍生谱系结构性不可逆**：事后删除全部 8 个罪魁源技能仅挽回 `1.7pp`（`50.0%→51.7%`），即便用上帝视角连带删掉全部衍生子代（Oracle Cleanup）也仍留有 `5.6pp` 永久跌幅（Fig. 4）。
  3. **仍逃不开外部验证器依赖**：唯有采用预提交门控 VaG 才能单调升至 `72%`，而消融证实去掉外部 `Holdout` 沙箱执行回放会立刻暴跌 `-10pp`（Table 2），去掉组合边际增益门暴跌 `-8pp`——这说明**非权重 RSI 同样受制于高保真外部验证器的可得性**。
