---
id: "2025-rlvr-passk-limits"
title: "Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?"
authors: "Yang Yue (乐洋), Zhiqi Chen, Rui Lu, Andrew Zhao, Zhaokai Wang, Yang Yue (乐阳), Shiji Song, Gao Huang"
venue_year: "NeurIPS 2025 Oral; ICML 2025 AI4MATH Workshop Best Paper"
url: "https://arxiv.org/abs/2504.13837"
module: "04-bottlenecks-and-critique"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2025-RLVR-Passk-Limits：《Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 即便引入**完美确定性验证器**（数学真值/代码单元测试）进行大规模 RLVR 训练，当前强化学习也只是在基座模型既有分布内**锐化采样效率（拉高 `pass@1`）**，而**未能拓展真实推理能力边界**——随着采样预算 $k$ 增大，基座模型在数学、代码、视觉推理乃至近前沿模型上的 `pass@k` 反超 RL 模型，且训练步数越长，`pass@256` 越收缩、OOD 边际收益断崖式递减。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Weights / Architecture` | `Data / Reward / Training Pipeline`（L3 级可验证奖励强化学习 RLVR 权重更新闭环）
- **反馈/验证信号**：确定性外部验证器（数学精确答案比对、代码编译器与单元测试套、几何视觉真值答案）
- **递归程度判断**：大规模在线自采样强化学习（On-policy RLVR）——**核心反方证据表明：即使在 L3 强可验证域，当前单轮结果奖励 RLVR 仍未实现突破基座先验上限的真正自我进化**。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **用大 $k$ 值 `pass@k` 探测真实能力边界**：指出 `pass@1` 只反映平均采样效率，采用无偏低方差估计量 $\text{pass@}k = \mathbb{E}[1 - \binom{n-c_i}{k}/\binom{n}{k}]$（$k$ 高达 `128 / 256 / 1024`）系统对比零样本同 Prompt 下的 Base 模型与 RLVR 模型，并在数学/视觉难题上人工核查 CoT 合法性以排除蒙猜（代码任务天然无蒙猜）。
2. **跨模态、跨规模、跨算法的全面基准审计（Table 1）**：横跨三大域——数学（LLaMA-3.1-8B、Qwen2.5-7B/14B/32B-Base、Qwen2.5-Math-7B 搭配 SimpleRLZoo/Oat-Zero/DAPO）、代码（CodeR1-Zero-7B、DeepCoder-14B 于 LiveCodeBench v5 / HumanEval+ / MBPP+）、视觉推理（Qwen2.5-VL-7B / EasyR1 于 MathVista / MathVision），以及近前沿纯 RL 模型 Magistral-Medium-2506（AIME24/25），并在 VeRL 中受控对比 6 种主流 RLVR 算法（PPO、GRPO、Reinforce++、RLOO、ReMax、DAPO）。
3. **解空间子集验证与困惑度溯源（Sec. 4.1）**：统计 Base 与 RLVR 可解题目四象限，并用基座困惑度 $\text{PPL}_{\text{Base}}(\mathbf{Y}_{\text{RL}}\mid x)$ 检验 RL 输出路径是否已在基座采样先验内；同时引入**采样效率缺口** $\Delta_{\text{SE}} = \text{pass@256}_{\text{base}} - \text{pass@1}_{\text{RL}}$ 衡量算法距基座上界的距离。
4. **机理剖析——巨大动作空间 × 预训练先验双刃剑（Sec. 5）**：不同于 AlphaGo Zero 从零探索离散小动作空间，LLM 的词元动作空间指数级庞大，必须依赖预训练先验才能获得非零奖励；偏离先验的探索几乎必然输出无效序列而被负奖励压制，导致策略梯度不断向基座先验高概率区坍缩（仅**强教师蒸馏**能真正注入新推理模式、抬升整条 `pass@k` 曲线）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 / 维度 | 基座模型表现 | RLVR 训练模型表现 | 关键观察（边界收缩 / 收益递减 / OOD 分化） | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| 数学推理：Minerva（Qwen2.5-32B-Base vs. SimpleRLZoo） | 小 $k$ 落后；**$k=128$ 时反超 RL 模型约 `+9%`** | $k=1$ 显著领先基座，但大 $k$ 曲线变平被反超 | RLVR 提升低 $k$ 采样效率，却使 32B 模型在验证集上少解约 `9%` 的题（Oat-Zero/DAPO 在 AIME24 上小 $k$ 领先近 `30%` 同样被基座反超） | Sec. 3.1, Fig. 2 & Fig. 11 |
| 可解题目集合覆盖（Qwen2.5-7B-Base vs. SimpleRLZoo） | **AIME24 ($k=1024$)**：仅 Base 解出 `13.3%`；**MATH500 ($k=128$)**：仅 Base 解出 `3.6%` | **AIME24**：仅 RLVR 解出 **`0.0%`**（共同解出 `63.3%`）；**MATH500**：仅 RLVR 解出 `1.0%`（约 5 题，但 Base 在 $k=1024$ 全部解出） | RLVR 可解题集几乎是基座可解题集的**真子集**；难题（正确率 `<5%`）人工核验 CoT 合法率：GSM8K Base `24/25` vs. RL `23/25`，AIME24 Base `5/6` vs. RL `4/6` | Table 2, Table 5, Sec. 3.1 & App. C.2/C.7 |
| 代码生成 & 视觉推理 & 近前沿模型 | CodeR1 基座（Qwen2.5-7B-Instruct-1M）、DeepCoder 基座、Qwen2.5-VL-7B、Mistral-Medium-3-2505 | CodeR1-Zero-7B、DeepCoder-14B（LiveCodeBench v5 / HumanEval+ / MBPP+）、EasyR1、Magistral-Medium-2506 | 在无蒙猜的单元测试代码与多模态任务中完全复现同一规律；近前沿 Magistral-Medium 在 $k=1$ 比基座多解 AIME24 约 7 题、AIME25 约 8 题，但随 $k$ 增大差距持续收窄 | Sec. 3.2–3.3, Sec. 4.6, Fig. 3, Fig. 4, Fig. 9 & Table 6 |
| 6 种 RLVR 算法受控对比（Qwen2.5-7B, Omni-MATH & OOD MATH500） | Base：Train `9.9 / 67.2`，ID Test `10.2 / 69.1`，OOD MATH500 `34.5 / 96.2`（`pass@1 / pass@256`） | GRPO `25.1 / 68.3`；PPO `26.8 / 69.2`；RLOO `28.1 / 69.2`；Reinforce++ `28.0 / 69.7`；**DAPO** Train `31.4` 最高但 ID Test 仅 `26.5 / 67.0` | 6 种主流算法 $\Delta_{\text{SE}}$ 在 ID 测试集均**高于 40 个百分点**（GRPO `43.9` 至 RLOO 最优 `42.6`）；DAPO 每步多耗 **`3~6×`** 采样算力，训练集最高却在测试集 `pass@256` 掉得最狠 | Table 3, Sec. 4.3, Fig. 8 & App. C.5 |
| **训练步数动态：收益递减与训练/OOD 分化**（GRPO on Omni-MATH-Train） | Step 0（Base）：Train `9.9/67.2` \| ID Test `10.2/69.1` \| **OOD MATH500 `34.5/96.2`** | Step 150：`26.1/66.3` \| `25.1/68.3` \| `74.4/97.2`；Step 300：`33.6/65.3` \| `27.1/66.6` \| `75.4/96.0`；**Step 450**：Train **`42.5/64.3`** \| ID Test **`28.3/63.9`** \| **OOD `76.3/95.4`** | Step 150→450 算力增至 **3 倍**：训练集 `pass@1` 飙升 `+16.4`，但 ID 测试边际增益骤降至 `+2.0 → +1.2`、OOD 边际增益骤降至 `+1.0 → +0.9`，同时 ID `pass@256` **暴跌 `-5.2` 点**，OOD `pass@256` 跌破未训练基座！ | Table 4, Sec. 4.4 & Fig. 1 (right) |
| 蒸馏 vs. RLVR（Qwen2.5-Math-7B）& 熵匹配消融 | Qwen2.5-Math-7B-Base（AMC23 $T=0.6$ 熵 `0.47`） | Oat-Zero（RLVR，$T=0.6$ 熵降至 `0.22`）vs. **DeepSeek-R1-Distill-Qwen-7B** | 蒸馏显著抬升整条 `pass@k` 曲线超越基座；而即便调高 RLVR 采样温度（$T=0.9$）把输出熵拉回 `0.47` 与基座持平，其大 $k$ `pass@k` 仍落后基座 | Sec. 4.2, Sec. 4.5, Fig. 7, Fig. 18 & App. C.8 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据（未来突破方向）**：作者在 Sec. 5 明确指出，这并非宣判 RL 死刑，而是暴露了**当前单轮二值结果奖励 RLVR** 的局限；论文点出四条可能突破先验边界的演化路径：（1）程序级高层抽象探索（如 AlphaEvolve）、（2）由易到难的课程数据规模化（Curriculum）、（3）细粒度过程奖励（Process Reward）与（4）多轮与环境交互主动获取新经验的 Agentic RL。
- **暴露的瓶颈 / 反方证据**：
  1. **打破“有完美单测就能自动起飞”的幻想**：即便在数学和代码这两个拥有最强确定性验证器的领域，RLVR 仍被锁死在基座模型预训练覆盖的推理边界之内——它更像“分布锐化器（Distribution Sharpener）”而非“新知识发现器”。
  2. **同时击中两大瓶颈（探索萎缩 + 算力递减/OOD 过拟合）**：Table 4 直观呈现了 RSI 停滞曲线——随训练算力成倍追加，训练集 `pass@1` 持续高歌猛进，但测试集与 OOD 集收益迅速趋近于零，且系统探索边界（`pass@256`）单调塌缩。
  3. **纯调温无法挽回探索坍缩**：Fig. 18 证明即使把推理温度调高以恢复输出熵，丢失的解路径仍无法找回，说明 RL 已经在权重层面系统性剪枝了长尾推理分支。

## 6. 可复用图表素材
- **原图参考 1**：Yue et al. (NeurIPS 2025), **Fig. 1 (Left & Right)**（左：Base vs. RLVR 搜索树对比示意图——锐化已解路径却剪断长尾路径；右：训练步数增加时 `pass@1` 上升而 `pass@256` 下降的双曲线）——**P9 最佳视觉锚点**，直观解释“探索边界收缩”。
- **原图参考 2**：Yue et al. (NeurIPS 2025), **Table 2 & Table 4**（AIME24 `0.0%` 独解子集表 + Step 0→150→300→450 训练集/测试集/OOD 收益递减对照表）——直接用于 P9 量化卡片与 Q3 应答。

## 7. 可能的 Q&A 追问
- **Q**：既然 RLVR 像 DeepSeek-R1 一样把 AIME、LiveCodeBench 分数提高了那么多，为什么说它没有超越基座能力边界？这和 AlphaGo Zero 的自我对弈有什么本质区别？
- **A**：用 Yue et al. (NeurIPS 2025 Oral) 的实证与机理可以一针见血回答：
  1. **效率提升 ≠ 边界拓展**：RLVR 确实大幅提高了 `pass@1`（比如 MATH500 从 `34.5%` 提到 `76.3%`），但当允许基座模型多次采样时，基座在 Minerva 32B ($k=128$) 反超 RL 模型约 `9%`，在 AIME24 ($k=1024$) 上 RLVR 独解题目比例为 **`0.0%`**，说明 RL 只是把基座原本就能偶尔走出的正确路径概率调高，同时剪掉了其他长尾路径。
  2. **为何不同于 AlphaGo Zero**：围棋动作空间小且规则对称，可从零随机探索发现超越人类的定式；而 LLM 的词元空间指数级庞大，只能围绕预训练先验做局部策略梯度强化，偏离先验的探索几乎全拿 0 奖励而被压死——这也是为什么当前 L3 还没走出真正的 AlphaGo Zero 式无界起飞。
