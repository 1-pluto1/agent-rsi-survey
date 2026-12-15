---
id: "2025-shinkaevolve"
title: "ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution"
authors: "Robert Tjarko Lange, Yuki Imajuku, Edoardo Cetin"
venue_year: "ICLR 2026 Poster (arXiv:2509.19349)"
url: "https://arxiv.org/abs/2509.19349"
module: "03-training-and-search"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2025-ShinkaEvolve：《ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> ShinkaEvolve 通过“**性能-新颖度加权父代采样 + 代码嵌入新颖度拒绝采样 + UCB1 相对增益多模型 Bandit 调度**”三项核心机制，将进化式代码发现的样本效率提升至新高度：仅用 **150 次程序评估（约 $12.8 API 成本）**即在 26 圆装箱问题上刷新 AlphaEvolve 的 SOTA（半径和达 **2.6359828**），并能跨领域进化出 AIME 数学 Agent 脚手架、AtCoder 竞赛第 2 名算法及**泛化至 2.7B 大模型预训练的新型 MoE 负载均衡损失函数**。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：`Tools / Workflow / Code Scaffold`（通用数学/组合优化程序、AIME Agent 脚手架代码）+ **间接作用于 `Training Pipeline`**（进化发现新型 MoE 路由器负载均衡损失函数并用于 2.7B LLM 预训练，但进化过程中变异 LLM 权重保持冻结）
- **反馈/验证信号**：强确定性程序化评估器——几何约束与半径和校验器（Circle Packing）、AIME 数学题精确答案验证（3 次独立运行均值）、ALE-Bench 公开/私有测试集得分（C++ 编译执行）、MoE 预训练交叉熵与 $L_1$ 负载不均衡联合指标 $r = -(L_{\text{CE}} + L_{\text{imb}})$
- **递归程度判断**：**L2.5 样本高效进化搜索 → 间接 L3 训练目标发现（开源民主化版 AlphaEvolve）**。进化器自身通过在线 **Meta-Scratchpad** 与 **UCB1 LLM Bandit** 在搜索过程内自适应调整变异策略，但不更新底层 LLM 权重；MoE 损失函数实验展示了仅 30 次迭代即可反哺更大规模（5× 活跃参数）模型预训练的潜力。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **岛屿种群与性能-新颖度加权父代采样**：维护多岛屿精英档案（定期迁移但不迁移各岛最优解以保多样性）；父代选择引入结合适应度 Sigmoid 缩放 $s_i = \sigma(\lambda(F(P_i) - \alpha_0))$ 与后代惩罚新颖度 $h_i = \frac{1}{1+N(P_i)}$ 的加权采样 $w_i = s_i \cdot h_i$（亦支持幂律采样），平衡探索与利用（Sec. 3.1, Fig. 2）。
2. **多模态代码变异与新颖度拒绝采样**：支持 Diff 补丁（`SEARCH/REPLACE`）、整文件重写（保护 `# EVOLVE-BLOCK` 不可变区）及跨档案交叉重组（Crossover）；先用代码嵌入（`text-embedding-3-small`）计算与岛内历史代码的余弦相似度，若超过阈值 $\eta=0.95$ 则触发 LLM-as-a-novelty-judge 审核并拒绝重复变异，避免浪费昂贵的评估预算（Sec. 3.2, Fig. 3）。
3. **面向非平稳搜索的 UCB1 Bandit 多模型调度**：动态维护多个前沿模型（如 `claude-sonnet-4`、`o4-mini`、`gpt-4.1`、`gemini-2.5-pro` 等）的选择概率，采用相对基线改进的指数奖励 $r_i^u = \exp(\max(r_i - r_i^b, 0)) - 1$（$r_i^b$ 为父代与初始程序分数最大值）并进行在线归一化，激励擅长提出高风险高回报突破性改写的模型（Sec. 3.3）。
4. **周期性 Meta-Scratchpad 在线经验蒸馏**：每隔 $T$ 代由元总结 Agent 复盘近期评估结果，提炼出“个体摘要 + 全局洞见 + 可执行改写建议”并追加到后续变异 Prompt 中，实现进化经验的跨代扩散（Sec. 3.3, Fig. 4）。

## 4. 关键实验结果（务必注明 Benchmark、基线与原文图表出处）
| 评测基准 / 现实任务 | 基线方法与分数 | ShinkaEvolve 分数 | 提升 / 关键观察 | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| **26 圆单位正方形装箱（Circle Packing, $n=26$）** | 历史人类 SOTA `2.634`；AlphaEvolve `2.635`（`2.63586275`，需数千次评估）；OpenEvolve / LLM4AD（需数千次采样） | **2.6359831**（$10^{-6}$ 松弛校验）→ 精确调整后 **2.6359828**；从零精确校验复现 **2.6359777** | **仅用 150 次评估**（累计 API 成本约 **$12.8**，Fig. 5 矢量右轴核验）即超越 AlphaEvolve，样本效率提升逾一个数量级；发现“黄金角螺旋初始化 + SLSQP/模拟退火混合 + 停滞重升温”算法 | Sec. 4.1, Fig. 1, Fig. 5, Fig. 10–11, App. B.1 |
| **AIME 数学推理 Agent 脚手架进化（75 代，≤10 次 LLM 调用/题）** | `gpt-4.1-nano` on AIME 2024: Base `24.4%` / Majority@5 `32.2%`<br>AIME 2023: Base `18.4%` / Maj@5 `21.8%`<br>AIME 2025: Base `11.1%` / **Maj@5 `25.6%`** | **AIME 2024: 34.4%**（7 次调用帕累托最优）<br>**AIME 2023: 23.0%**<br>**AIME 2025: 20.0%** | 进化出“3 专家生成 + 3 审稿批评 + 1 主编综合”三阶段脚手架；跨模型迁移至 AIME 2024：`gpt-4.1-mini`（`44.4%→65.6%`）、`gpt-4.1`（`46.7%→65.6%`）、`o4-mini`（`80.0%→94.4%`），均超 Maj@5；但在未见过的 AIME 2025（nano 基座）上虽高于 Base（+8.9 pp），仍低于 Maj@5（25.6%） | Sec. 4.2, Fig. 6（矢量图精确核验）, App. B.2 |
| **ALE-Bench LITE 启发式算法竞赛（10 道 AtCoder C++ 题，50 代）** | ALE-Agent Best 10 题均分 **`1879.3`**（`ahc039` 排名第 5，得分 `2880`） | Public Top-1 **`1923.5`**（**+2.35%**）；Public Top-5 `1927.9`（App. B.3 正文记 `1927.0`）；Private Max `1932.1` | 公开/私有集差距极小（无明显测试过拟合）；`ahc039` 升至 **`3140`（榜单第 2 名）**；但作者指出多数改写仍局限在初始解的局部算法框架内 | Sec. 4.3, Fig. 7（矢量核验）, App. B.3 |
| **MoE 负载均衡损失发现（556M/82M 进化 30 轮 → 2.7B/404M 预训练 29.36B tokens）** | Qwen3 同款 Global-batch LBL（2.7B MoE，7 项推理均分 / 困惑度）：<br>$\lambda=0.001$: `36.70%` / `1.4382`<br>$\lambda=0.01$: `36.20%` / `1.4435`<br>$\lambda=0.1$: `35.67%` / `1.4545` | **ShinkaEvolve LBL**：<br>$\lambda=0.001$: **`37.02%`** / **`1.4378`**<br>$\lambda=0.01$: **`36.83%`** / **`1.4407`**<br>$\lambda=0.1$: **`36.58%`**（+0.91 pp） / **`1.4519`** | 仅 30 次预训练迭代（App. Table 5 配置 20 代）即发现带路由熵加权的死专家下界惩罚项 $\frac{0.1}{L}\sum_\ell s(P_\ell)\sum_i \max(0, \tau - f_{\ell,i})$，5× 扩尺后在全部 $\lambda$ 下同时改善困惑度与下游推理 | Sec. 4.4, Eq. 1, Fig. 8（矢量核验）, Fig. 14, App. B.4, Table 4–5 |
| **核心组件消融（Circle Packing, 150 评估）** | Best-of-N / Hill Climbing；单模型 `GPT-5-nano` / 固定均匀集成；无新颖度拒绝采样 | 加权采样 > 爬山 > Best-of-N；UCB1 Bandit > 固定集成 > 单模型；嵌入拒绝采样（$\eta=0.95$）显著优于无拒绝 | 证明样本效率跃升来自三项组件协同；其中代码嵌入相似度拒绝采样贡献显著，额外叠加 LLM-as-a-novelty-judge 仅带来边际增益 | Sec. 5, Fig. 9 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：大幅压低了“验证器驱动代码进化”的算力与资金门槛（Apache 2.0 开源、Circle Packing 仅 150 次采样 / ~$12.8），证明即使在预训练级高昂评估预算下（仅 30 次迭代），进化搜索也能发现可跨 5× 规模泛化的**新型底层训练损失函数（MoE LBL）**，让“AI 自动改进下一代 AI 训练目标”不再是封闭巨头的专属。
- **暴露的瓶颈 / 反方证据**：
  1. **强绑定可数值化目标与人工评估器**：Section 6 明确承认任务目标函数与评估脚本仍高度依赖人类专家手工设计，框架严格局限于具备清晰数值指标的问题域，尚无法自主提出新目标实现真开放式进化。
  2. **局部初始化过拟合与未见分布泛化局限**：在 ALE-Bench 上发现的改写（如缓存与邻域算子）往往停留在初始 ALE-Agent 算法结构附近（Sec. 4.3）；在未见过的 AIME 2025（`gpt-4.1-nano`）上进化脚手架（20.0%）仍落后于简单的 Majority@5（25.6%）（Fig. 6）。
  3. **静态搜索配置与异步“离档案”权衡**：探索-利用超参（如 $\lambda$、阈值 $\eta$）需手工固定配置；完全异步并行虽提高吞吐，但会导致新提案基于过期档案生成（off-archiveness）而损耗样本效率（Sec. 6, App. A）。
  4. **MoE 跨架构/超长训泛化待验**：进化与验证 MoE 架构高度相似且最大仅 2.7B / 30B tokens（App. B.4），前沿万亿级长训收益尚需验证。

## 6. 可复用图表素材
- `assets/figures/2025-shinkaevolve-fig1-efficiency.png`（说明：原图 Figure 1 & Figure 5，150 次评估 / ~$12.8 刷新 AlphaEvolve 26 圆装箱记录的效率对比，适合 P7 展示进化搜索降本增效）
- `assets/figures/2025-shinkaevolve-fig8-moe.png`（说明：原图 Figure 8，30 轮进化出的 MoE LBL 迁移至 2.7B 模型的困惑度与 7 项推理基准对比，适合 P6/P7 衔接 AlphaEvolve 算子优化）

## 7. 可能的 Q&A 追问
- **Q**：ShinkaEvolve 为什么能把 AlphaEvolve 需要数千次采样的任务压缩到 150 次（仅 ~$12.8）？核心差别是什么？
- **A**：AlphaEvolve 侧重异步高吞吐与双模型规模采样，而 ShinkaEvolve 针对“每次评估都极贵”的场景做了三层定向降耗：(1) 用结合后代惩罚的加权父代采样防止过早陷入局部最优；(2) 在执行评估前先用代码嵌入相似度（$\eta=0.95$）拦截近重复代码提案；(3) 用相对父代改进的指数 UCB1 Bandit 动态把调用预算倾斜给当前阶段最能产出突破性补丁的 LLM，再配合周期性 Meta-Scratchpad 蒸馏经验。
- **Q**：ShinkaEvolve 进化出的 MoE 负载均衡损失已经泛化到 2.7B 模型，这是否意味着 LLM 已经能自主改进自己的架构和训练算法？
- **A**：这是一次强有力的概念验证——它仅用 30 次 556M 小模型试训就找到了具备清晰数学直觉的死专家保护正则项，并在 5× 规模模型上稳定优于 Qwen3 所用基线。但它依然需要人类事先构建小尺度代理训练环境、定义精确的 `CE + L1 imbalance` 适应度函数，且未在大跨度架构迁移或万亿 token 级训练上验证，距离完全自主的 L3/L4 算法创新仍有距离。
