---
id: "2026-spurious-rewards"
title: "Spurious Rewards: Rethinking Training Signals in RLVR"
authors: "Rulin Shao, Shuyue Stella Li, Rui Xin, Scott Geng, Yiping Wang, Sewoong Oh, Simon Shaolei Du, Nathan Lambert, Sewon Min, Ranjay Krishna, Yulia Tsvetkov, Hannaneh Hajishirzi, Pang Wei Koh, Luke Zettlemoyer"
venue_year: "ICML 2026 (PMLR 306; arXiv:2506.10947v2)"
url: "https://arxiv.org/abs/2506.10947"
module: "04-bottlenecks-and-critique"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-Spurious-Rewards：《Spurious Rewards: Rethinking Training Signals in RLVR》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 在当前开源 RLVR 研究最常用的 `Qwen2.5-Math-7B` 上，**即使采用与答案毫无关系乃至完全错误的“虚假奖励（Spurious Rewards）”**（纯随机奖励 `+21.4%`、错误标签奖励 `+24.1%`、仅检查 `\boxed{}` 格式 `+13.8%`），MATH-500 准确率也能逼近真值奖励（`+29.1%`）——根源在于 **GRPO 裁剪项的固有偏置（Clipping Bias）**会无监督地放大预训练高先验策略（如无解释器的“代码推理”频率从 `65.0%` 飙升至 `>90%`、最高 `95.6%`），而同一虚假奖励在 `Llama 3` 与 `OLMo 2` 上几乎完全失效甚至掉点，警示社区**不能把单基座的 RLVR 涨点误读为“习得了新推理能力”**。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Data / Reward / Training Pipeline` | `Weights / Architecture`（L3 级 GRPO 强化学习闭环中的奖励信号与裁剪优化器机理审计）
- **反馈/验证信号**：受控设计的五级奖励谱系——强信号（Ground Truth 真值）、弱信号（Majority Vote 64 次多数投票、Format `\boxed{}` 格式检查、对比 One-Shot RL）以及**虚假信号（Random `Bernoulli(γ)` 随机奖励、Majority-voted Incorrect 错误标签奖励）**
- **递归程度判断**：单阶段在线 RLVR 训练机理剖析——**核心反方证据表明：当前围绕 Qwen 基座报告的大量“无监督/弱监督自我进化（如 TTRL、One-Shot RL）”收益，很可能只是优化器裁剪偏置触发预训练既有模式（Elicitation）的假象，而非可迁移的真递归能力生成**。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **五级退化奖励实验谱系（Sec. 2.1–2.2）**：固定 DeepScaleR 训练数据与 GRPO 超参（无 KL 惩罚 `λ=0`、`lr=5e-7`、每批 64 prompt × 16 rollouts、mini-batch 128、每轮 8 次梯度更新，App. A.3），将二值奖励从 Ground Truth 逐步削弱至 Majority Vote（64 次采样离线伪标签）、Format（仅含非空 `\boxed{}`）、**Incorrect**（仅奖励多数投票选出的高频错误答案以保持奖励稀疏度可比）与 **Random**（独立 `Bernoulli(γ)`，主实验 `γ=0.5`，App. B 验证 `γ∈{0.7, 0.3, 0.001}` 均涨点而 `γ=0` 零梯度无变化）。
2. **跨模型家族与既有弱监督方法泛化审计（Sec. 3, App. C–E, App. J）**：将相同流程扩展至通用 `Qwen2.5-7B/1.5B`、`Llama3.1-8B(-Instruct)`、`Llama3.2-3B(-Instruct)`、`OLMo2-7B(-SFT)` 以及已完成 RL 的 `Qwen2.5-Math-7B-Instruct` / `Qwen2.5-7B-Instruct` / `Llama-3.1-Tulu-3-8B`，并复现近期代表性弱监督方法 TTRL（Zuo et al., 2025）与 One-Shot RL（Wang et al., 2025b）（App. A.7）。
3. **GRPO 裁剪偏置（Clipping Bias）数学推导与消融（Sec. 4, Eq. 1–2, App. B.1–B.2）**：证明独立随机奖励下 $\mathbb{E}[\hat{A}]=0$、无裁剪期望梯度恒为 0，而加入 PPO/GRPO 裁剪项后期望梯度变为：当 $R_\theta < 1-\epsilon_c$ 时取正梯度、$|R_\theta-1|\le\epsilon_c$ 为 0、$R_\theta > 1+\epsilon_c$ 时取负梯度。由于裁剪区间宽度随旧概率 $\pi_{\text{old}}$ 线性放大（如 $\epsilon_c=0.2$ 时，$\pi_{\text{old}}=0.85$ 的上界达 $1.02>1$ 永不触发负偏置，而 $\pi_{\text{old}}=0.02$ 在 $0.024$ 即被惩罚），裁剪机制系统性抬升**高先验 token 概率质量**（Fig. 9a）。用三种去裁剪变体（代码关闭 clip / 增大 mini-batch 至 rollout 大小 / 减小 rollout 使每批仅 1 次更新）证实：去掉裁剪后随机奖励不再稳定涨点（Fig. 4, Fig. 10）。
4. **先验行为放大个案——无执行器“代码推理（Code Reasoning）”（Sec. 5, App. F–I）**：发现 `Qwen2.5-Math-7B` 虽无代码解释器，却在 `65.0%` 的 MATH-500 回答中自回归生成 Python 代码并预测运行结果（Fig. 5, App. K）；按预训练先验将模型分为 Good-Code（Qwen2.5-Math）、Bad-Code（Qwen2.5-7B / OLMo2-7B-SFT，写代码反而掉分）与 No-Code（Llama / OLMo2-7B / Qwen2.5-1.5B），并通过正向诱导（强制前缀 / Python 字符串奖励）与反向抑制（compound no-Python 奖励）及无重复奖励（App. G）、无意义 `Lorem ipsum` 虚假提示（App. I）完成双向因果检验。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 / 维度 | 基线 / 对照组 | 弱 / 虚假奖励表现 | 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **MATH-500（`Qwen2.5-Math-7B`, 300 步）** | RL 前基座 **`49.4%`**；Ground Truth **`+29.1%`**（→`78.5%`） | Majority Vote **`+27.1%`**；One-Shot RL **`+26.0%`**；Format **`+13.8%`**；**Incorrect `+24.1%`**；**Random (`γ=0.5`) `+21.4%`** | 纯噪声随机奖励竟达真值奖励增益的 **73.5%**；错误标签奖励仅比真值低 `5.0pp` | Fig. 1, Sec. 2.2 |
| **AMC avg@8 & AIME24/25（`Qwen2.5-Math-7B`）** | AMC：MV / GT **`~27%–29%`**；AIME24：GT **`+15.3%`** | AMC：Format `+13.8%` / Incorrect `+24.1%` / Random `+21.4%`；AIME24：Format `+10.3%` / Incorrect `+10.2%` / Random `+10.2%`；**AIME25**（截止日期后）：非 GT 奖励仅 **`-0.4%` 至 `+4.5%`** | 知识截止后的 OOD 难题（AIME25）上虚假奖励大幅失效，证明其只能**唤出既有知识**而非创造新能力（`1.5B` 随机奖励在 AMC 仅 `+4.9%`） | Sec. 2.2, Fig. 2 & App. D.1 (Fig. 12) |
| **跨模型家族 MATH-500（300 步）** | `Qwen2.5-7B`（`41.6%`）：GT **`+34.4%`**；`Llama3.1-8B-Instruct`（`36.8%`）：GT **`+7.4%`**；`OLMo2-7B`（`9.0%`）：GT **`+15.5%`** | `Qwen2.5-7B`：MV `+31.9` / One-Shot `+13.2` / Format `+16.7` / Incorrect **`+27.8`** / Random **`+16.4`**；`Llama3.1-8B-Inst`：One-Shot `-2.2` / Format `-1.3` / Incorrect **`-6.3`** / Random **`-11.5`**；`OLMo2-7B`：MV `-6.4` / One-Shot `-2.1` / Format `+0.4` / Incorrect **`-6.4`** / Random **`-8.3`** | **严重模型家族依赖**：虚假奖励在 Qwen 家族稳健大涨，在 Llama 3 / OLMo 2 上普遍持平或暴跌；TTRL 与 One-Shot RL 在非 Qwen 模型上复现同样失灵 | Fig. 1, Fig. 3, Sec. 3 & App. C, E (Fig. 11, 13, 15) |
| **预训练“代码推理”频率与准确率（RL 前）** | `Qwen2.5-Math-7B`：频率 **`65.0%`**，有码 **`60.9%`** vs 纯语言 **`35.0%`**（注：Sec. 1 正文记为 `28.0%`，App. B.1.3 记为 `64% vs 29%`） | `Qwen2.5-Math-1.5B`：`53.6%`（`52.6%` vs `17.2%`）；Bad-Code `Qwen2.5-7B`：`92.2%`（`39.9%` vs `61.5%`）；`OLMo2-7B-SFT`：`98.0%`（`21.0%` vs `40.0%`）；No-Code 模型：`0%` | 训练中弱/虚假奖励让 `Qwen2.5-Math-7B` 代码频率 **15 步内从 `65.0%` 升至 `~90%`（随机奖励达 `95.6%`）**；真值奖励则先升后降，超越单一代码策略 | Table 1, Sec. 5.1–5.2 & Fig. 6 |
| **策略切换贡献分解 & 显式干预** | `Qwen2.5-Math-7B`（总均增 `+23.5%`）& `1.5B`（`+28.5%`）& `Qwen2.5-7B`（`+30.6%`） | **`Lang→Code` 贡献了 `Qwen2.5-Math-7B` 净增的 `58.3%`、`1.5B` 的 `78.7%`**；Bad-Code `Qwen2.5-7B` 的 **`93.9%`** 来自 **`Code→Lang`**；强制 `"Let's solve this using Python."` 使 `Qwen2.5-Math-1.5B/7B` 涨 **`+24.2%/+15.0%`**（`36.2→60.4` / `49.4→64.4`），却令 `Llama3.2-3B-Inst` 跌 **`-28.6%`**、`Llama3.1-8B-Inst` 跌 **`-21.6%`**、`Qwen2.5-7B` 跌 **`-19.4%`** | Python 字符串奖励 20 步把代码率拉到 `>99%`（Fig. 7）；反向禁用 Python 使 Format 奖励在 `Qwen2.5-Math-7B` 失效，却让 Bad-Code `OLMo2-7B-SFT` 反向涨点（Format `+8.9`、Incorrect `+5.5`，Fig. 16）；另有“无重复奖励”（Fig. 17）和 `Lorem ipsum` 虚假提示（`49.4%→68.8%`，Table 5）同样暴露高敏感先验 | Table 2, Table 3, Fig. 7, Fig. 16–19 & App. F–I |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI / 工程方法论的启示**：论文给出了两条极其关键的实验铁律（Sec. 7）：未来所有自训练/RLVR 声称突破必须在**（1）多预训练分布模型家族**（绝不只测 Qwen）和**（2）包含 Format / Random 在内的虚假奖励空基线**上复核；此外，**真值奖励**在 AIME25（`+15.3%` 同类优势显著）与训练后期摆脱单一代码依赖（Fig. 6）上仍展现出超出虚假奖励的真实信号价值。
- **暴露的瓶颈 / 反方证据**：
  1. **戳破“无监督/弱监督 RLVR 即可自举起飞”的泡沫**：此前大量工作在 `Qwen2.5-Math-7B` 上宣称无需外部真值即可通过多数投票（TTRL）、熵最小化或单样本（One-Shot RL）触发强推理自进化；本文证明哪怕把奖励换成掷硬币或**故意标错**，也能白拿 `+21.4%`–`+24.1%` 涨点——说明**低质量验证信号并未真正教会模型新知识，只是利用了 GRPO 裁剪偏置去“抖出”预训练里埋好的特定格式/代码先验**。
  2. **与 `2025-rlvr-passk-limits` 形成机制闭环**：Yue et al. (NeurIPS 2025) 从输出边界（`pass@k`）证明 RLVR 是“分布锐化器”；本文从训练动力学（Clipping Bias）与预训练分布差异（Good-Code / Bad-Code / No-Code）进一步解释了**锐化为什么甚至不需要正确奖励就能发生**，且在已完成 RL 的饱和模型（App. J, Fig. 20）和知识截止后难题（AIME25）上边际增益枯竭。
  3. **论文客观局限**：作者明确说明代码推理只是可观测的代表性先验之一（非全部解释，如无重复模式同样可被唤出）；去裁剪实现变体在 `G=16` 下仍存在高方差偶发收敛（App. B.2, Fig. 10），其精确随机动力学留待后续研究。

## 6. 可复用图表素材
- **原图 Figure 1**（`Qwen2.5-Math-7B` / `Qwen2.5-7B` vs `Llama3.1-8B-Instruct` / `OLMo2-7B` 在 6 种奖励信号下的 MATH-500 柱状对比图）：**Module 4 核心上屏锚点**，一眼击穿“随机奖励涨 `+21.4%` 逼近真值 `+29.1%`，换 Llama/OLMo 瞬间跌 `-11.5%/-8.3%`”。
- **原图 Figure 4 & Figure 6**（去裁剪消融四联图 + `Qwen2.5-Math-7B` 代码频率从 `65%` 飙升至 `>90%` 与准确率同步爬升曲线）：用于讲清 **Clipping Bias 机理** 与“真值奖励 vs 虚假奖励”的本质分岔。

## 7. 可能的 Q&A 追问
- **Q**：既然纯随机奖励就能把 `Qwen2.5-Math-7B` 的 MATH-500 从 `49.4%` 拉到 `70.8%`，那这是不是说明根本不需要真值验证器，只要开 GRPO 就能自我进化？
- **A**：恰恰相反！Shao et al. (ICML 2026) 用三组证据直接否定这一推论：（1）**不可迁移**：完全相同的随机/错误奖励在 `Llama3.1-8B-Instruct`（`-11.5% / -6.3%`）与 `OLMo2-7B`（`-8.3% / -6.4%`）上全面掉点（Fig. 1, Fig. 3）；（2）**不创造新能力**：在所有模型发布之后的 OOD 榜单 AIME25 上，非真值奖励增益萎缩至 `-0.4% ~ +4.5%`（App. D.1）；（3）**机理是算法偏置**：只要关掉 GRPO 的 clipping 项，随机奖励的期望梯度恒为零、无法稳定涨点（Fig. 4）。因此它揭示的是**评测伪影与先验唤出机制**，而非无监督 RSI 捷径。
- **Q**：为什么 `Qwen2.5-Math-7B` 的“代码推理”没有外部解释器也能把准确率从 `35.0%`（Table 1）提到 `60.9%`？
- **A**：作者在 App. K 定性验证发现，`Qwen2.5-Math-7B` 在预训练中接触了大量代码增强数学解，即使不调用解释器，也能在自回归生成中用 Python 表达解题步骤并高精度预测浮点/进制运算结果（Fig. 21–24）；但它对题意表述极度敏感——一旦换一种叙述方式（App. K, Fig. 27–29），它就退回自然语言推理并算错。这正说明它依赖的是**预训练分布匹配**，而不是通用的符号推理新能力。
