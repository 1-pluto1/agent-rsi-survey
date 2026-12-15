---
id: "2024-model-collapse"
title: "AI models collapse when trained on recursively generated data"
authors: "Ilia Shumailov, Zakhar Shumaylov, Yiren Zhao, Nicolas Papernot, Ross Anderson, Yarin Gal"
venue_year: "Nature 2024 (Vol. 631, Issue 8022, pp. 755–759)"
url: "https://doi.org/10.1038/s41586-024-07566-y"
module: "04-bottlenecks-and-critique"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2024-Model-Collapse：《AI models collapse when trained on recursively generated data》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 在缺乏外部真值过滤的封闭自产自销循环中，递归使用模型自身生成数据替代训练分布必然引发**模型坍缩（Model Collapse）**——先截断低概率长尾（Early Collapse），最终方差归零并偏离真实分布（Late Collapse）；即使保留并累积真实数据能“止跌”，也只能把误差锚定在有界常数，而**无法凭空产生无界自我超越**。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Data / Reward / Training Pipeline` | `Weights / Architecture`（跨代重训/微调模型权重所依赖的递归合成数据分布）
- **反馈/验证信号**：无外部客观验证器（纯无差别递归采样训练；补充对比 Gerstgrasser et al., COLM 2024 的“数据累积”设置）
- **递归程度判断**：多代权重递归闭环（Gen 0 → Gen $n$），但属于**负向退化闭环**而非正向改进闭环，揭示了无外部负熵注入时 L3 数据自循环的信息论极限。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **跨代数据混合框架（Generational Data Learning）**：第 $i+1$ 代采样分布建模为 $p_{i+1}=\alpha_i p_{\theta_{i+1}}+\beta_i p_i+\gamma_i p_0$（$\alpha_i+\beta_i+\gamma_i=1$），分别对应新模型合成数据、上一代数据与原始真实数据比例；理论主分析考察纯替代情形（$\beta_i=\gamma_i=0$），数值实验同时考察保留部分原始数据情形。
2. **三类逐代级联误差源**：
   - **统计近似误差（Statistical Approximation Error）**：有限样本量 $M$ 下，概率 $q \le 1/M$ 的长尾事件在重采样时极易漏采（期望次数 $\le 1$），离散马尔可夫链几乎必然被吸收到单一 $\delta$ 分布。
   - **函数表达误差（Functional Expressivity Error）**：有限容量神经网络无法无损拟合原始支撑集，导致支撑集外溢或支撑集内概率塌缩为零。
   - **函数优化近似误差（Functional Approximation Error）**：SGD 隐式偏差与训练目标局限在无限样本下仍引入结构性偏移。
3. **两阶段坍缩与高维高斯定理（Theorem 3.1）**：先经历**早期坍缩**（分布尾部稀有事件消失），后进入**晚期坍缩**（分布坍缩至低方差退化态）；对固定样本量递归无偏估计均值与协方差的高维高斯模型，证明 Wasserstein-2 距离期望发散且方差几乎必然归零：$\mathbb{E}[\mathbb{W}_2^2(\mathcal{N}(\mu_n,\Sigma_n),\mathcal{D}_0)]\to\infty,\;\Sigma_n\xrightarrow{\text{a.s.}}0\;(n\to\infty)$。
4. **关键边界补充——替代 vs. 累积（Gerstgrasser et al., COLM 2024, arXiv:2404.01413）**：若后续各代并非“覆盖替代”而是将合成数据与原始真实数据**累积拼接**，线性回归理论证明测试误差被严格限制在有限上界 $E_{\text{test}}^{\text{Accum}}(\hat{w}_n)=\frac{\sigma^2 d}{T-d-1}\sum_{i=1}^n\frac{1}{i^2}\le\frac{\sigma^2 d}{T-d-1}\cdot\frac{\pi^2}{6}$（相比纯替代的线性发散 $\propto n$ 与纯合成扩容“Replace-Multiple”的对数发散 $O(\log n)$）；但累积仅避免误差爆炸，并不带来超越原始分布的持续进化。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 / 理论模型 | 基线方法与分数 | 递归合成训练结果 | 退化 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| OPT-125m on WikiText-2（无原始数据保留，5 epochs，5 seeds） | 零样本 PPL = `115`；真实 WikiText-2 微调 Model 0 平均 PPL = `34` | 跨代纯生成数据微调（5-way beam search，64-token blocks） | 性能显著退化，损失约 `20–28` perplexity points；生成分布向高似然模态集中，同时出现真实模型绝不会生成的长错尾 | Nature 2024, Main Text & Fig. 1b |
| OPT-125m on WikiText-2（保留 10% 原始数据，10 epochs） | 同上（Model 0 PPL = `34`） | 每代随机混入 `10%` 原始真实样本 | 退化明显减缓，仅出现轻微性能下降，但分布长尾畸变仍逐步累积 | Nature 2024, Main Text & Fig. 1c |
| OPT-125m 生成退化定性示例（Perpendicular 建筑续写） | Gen 0：连贯讨论 St. John's Cathedral 等哥特建筑 | Gen 5：跑题罗列 100+ 种语言；Gen 9：坍缩为 `black/white/blue/red/yellow-tailed jackrabbits` 重复胡话 | 直观展示早期失真到晚期语义崩塌的全过程 | Nature 2024, Example 1 |
| 重复惩罚消融（OPT-125m，Repetition Penalty = `2.0`） | 无重复惩罚递归训练 | 强制施加 `2.0` 重复惩罚以排除“复读机”混淆 | 迫使模型选择更低分续写，反而使困惑度较原始水平**翻倍（double）**，证明坍缩并非表面复读导致 | Nature 2024, Ablation: Repetitions |
| 理论模型：高维高斯递归拟合（固定样本量） | 原始分布 $\mathcal{D}_0$（非零方差） | 第 $n$ 代递归无偏估计 $\mathcal{N}(\mu_n,\Sigma_n)$ | $\mathbb{E}[\mathbb{W}_2^2]\to\infty$ 且 $\Sigma_n\xrightarrow{\text{a.s.}}0$（即使无表达误差亦不可避免） | Nature 2024, Theorem 3.1 |
| **反方边界核验**：TinyStories 语言模型（Gerstgrasser et al., COLM 2024） | Llama-2 (126M) $t=1$ 验证交叉熵 `1.71`；GPT-2 (9M, $T=0.3$) $t=1$ 为 `1.82` | 替代（Replace）$t=4$：Llama-2 升至 `2.23 (+0.53)`，GPT-2 暴涨至 `5.82 (+4.00)`（$t=10$ 达 `9.85`）；**累积（Accumulate）**$t=4$：Llama-2 为 `1.59 (-0.12)`，GPT-2 为 `1.75 (-0.06)` | 确认“替代必坍缩、累积可止跌”；但纯合成扩容（Replace-Multiple）误差仍按 $O(\log n)$ 发散（GPT-2 9M $t=4$ 升至 `2.18 (+0.36)`），且 CelebA VAE 累积下仍丢失眼镜/配饰等次要流形维度 | Gerstgrasser et al., COLM 2024, Table 2, Sec. 2.3, Theorem 2 & App. E |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据（边界条件）**：该论文的严格坍缩定理针对“**无外部验证器筛选、直接替代分布**”的被动递归采样（Gerstgrasser et al. 2024 进一步证明保留真实数据累积即可打破误差发散）。这说明 RSI 并非在所有合成数据设置下都被物理封死——若闭环中同时具备**真实数据锚点**与**外部高保真验证器（如单测/编译器/物理环境）持续注入负熵与选择压力**，可避免经典的无筛选分布坍缩。
- **暴露的瓶颈 / 反方证据**：
  1. **开放域自循环致命伤**：在缺乏客观外部验证器的开放任务中，Agent 自产自训（self-generated trajectories / synthetic corpora）本质上就是封闭分布重采样，必然丢失长尾创造力与稀有边界情况处理能力。
  2. **“不坍缩”≠“会起飞”**：即便按 Gerstgrasser et al. (2024) 累积全部历史真实数据，理论上限只是把测试误差锁定在原始分布附近（$\le \frac{\sigma^2 d}{T-d-1}\cdot\frac{\pi^2}{6}$），说明单纯保留真实数据只能防退化，**仍需外部新信息或强探索机制**才能推动能力突破上限。
  3. **长尾脆弱性对 Self-Coding Agent 的直接打击**：代码修复与科研发现恰恰高度依赖“低概率长尾洞见”（罕见边界 bug、非常规算法思路），早期坍缩抹平尾部后，自我改进的探索空间会迅速枯竭。

## 6. 可复用图表素材
- **原图参考 1**：Shumailov et al. (*Nature* 2024), **Fig. 1a–c**（左：跨代自污染闭环示意图；中/右：OPT-125m 在 WikiText-2 上多代困惑度直方图漂移与均值上升曲线）——适合 P9 作为“封闭自循环熵减/长尾截断”视觉证据，建议重绘简化矢量对比图。
- **原图参考 2**：Shumailov et al. (*Nature* 2024), **Example 1**（Gen 0 → Gen 5 → Gen 9 文本崩塌对比卡片）与 Gerstgrasser et al. (COLM 2024), **Fig. 1 / Fig. 7**（Replace 线性发散 vs. Accumulate 有界上界对照）——适合 P9 或 Q5 备用页做辩证对比。

## 7. 可能的 Q&A 追问
- **Q**：Gerstgrasser et al. (COLM 2024) 不是反驳了 Model Collapse 吗？只要把新合成数据和原始真实数据一起“累积”训练，模型就不会坍缩，那是不是意味着 RSI 的数据瓶颈不存在了？
- **A**：这是一个非常精准的辨析，但恰恰强化而非推翻了我们的核心结论：
  1. **结论区分**：Gerstgrasser et al. (2024) 证明的是“数据累积能把误差锁定在有限上界（$\le \frac{\sigma^2 d}{T-d-1}\cdot\frac{\pi^2}{6}$），从而**避免灾难性退化**”，但它并没有证明无筛选合成数据能让模型**持续超越原始真实分布**；一旦脱离真实数据锚点（即使纯合成数据每代成倍扩容），误差仍按 $O(\log n)$ 发散，且在 CelebA VAE 实验中次要多样性维度（如眼镜/配饰）仍在流失。
  2. **对 RSI 的真实含义**：打破 Model Collapse 需要**外部负熵源**（真实环境交互或可验证反馈），而正如 Yue et al. (NeurIPS 2025) 所示，即便加上完美验证器，RLVR 仍面临 $pass@k$ 探索边界收缩的新形态瓶颈。
