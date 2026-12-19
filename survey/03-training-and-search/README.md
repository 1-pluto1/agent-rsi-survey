# 模块 3：训练闭环、在线学习/TTT、自我博弈与验证器驱动进化（Training, Online TTT & Verifier Loops）

> **负责人**：`@1-pluto1`  
> **状态**：`VERIFIED`  
> **对应 PPT 页面**：以最新版 [`ppt/storyboard.md`](../../ppt/storyboard.md) 为准——正文 **P5**（路线二：L3 权重、在线 TTT 与算力栈闭环）+ **Backup B1**（全量横向对比）+ **Q15**（Online Learning × RSI 专题）

---

## 1. 本模块要回答的核心问题
1. **跨出 L2 冻结权重天花板**：不满足于改写外部代码外壳（Scaffold），Agent 能否通过**自动合成任务 → 执行验证 → 更新自身权重（SFT / RL）**，或**直接进化优化自身训练算子与芯片电路**，实现跨代能力跃升？
2. **可验证环境（Verifiable Environments）的决定性作用**：代码执行器、容器化测试套件、硬件实测基准为何是防止自我改进发散、幻觉污染与模型坍缩的**唯一硬锚点**？
3. **零人类数据自我博弈的爬坡与撞墙边界**：无人类标注的 Self-Play / 自出题自求解在代码、数学与真实软件仓库上跑出了怎样的实证曲线？离开强验证域后又在何处撞墙？

---

## 2. 已核验核心文献谱系（13 篇核心精读均已落地 `survey/papers/`，另配 6 篇谱系/前沿支撑，BibTeX 统一见 `references/papers.bib`）
沿着**固定题库与纯 RLVR 源头（STaR / DeepSeek-R1 `[2025-deepseek-r1]`）→ 零数据自博弈 RLVR（AZR / SSR / 稠密反馈 SDPO `[2026-sdpo]`）→ 形式化验证极限与规范鸿沟（AlphaProof / STP `[2025-stp]` / The Faithfulness Gap）→ 测试时在线学习与架构级神经记忆（TTT-FewShot / TTRL / SEAL / TTT-Discover / Nested Learning `[2025-nested-learning]`）→ 程序进化与自主架构发现（FunSearch `[2024-funsearch]` → AlphaEvolve → ShinkaEvolve → ThetaEvolve `[2026-thetaevolve]` → ASI-Arch）→ 弱验证开放式自主科研边界测试（AI Scientist-v2）**，完整刻画从 L2 到 L3/L4 的爬坡谱系与撞墙边界：
1. **STaR**（Zelikman et al., NeurIPS 2022, `arXiv:2203.14465`）—— L3 经典起点：Ground-Truth 过滤 + 错题逆向合理化（Rationalization）的迭代权重自举。
2. **Absolute Zero / AZR**（Zhao et al., NeurIPS 2025 Spotlight, `arXiv:2505.03335`）—— 零人类数据自我博弈 RLVR 里程碑：单模型锚定 Python 执行器，通过演绎/溯因/归纳自出题自求解实现跨领域推理跃升。
3. **Self-Play SWE-RL / SSR**（Wei et al., ICML 2026, `arXiv:2512.18552`）—— 真实软件仓库级自博弈 RL：仅凭裸 Docker 镜像自主注 Bug 与修 Bug，全过程超越人类数据 RL，并给出挑战者博弈陷阱与自然语言崩塌的硬核剖析。
4. **TTT for Few-Shot**（Akyürek et al., MIT, ICML 2025 Poster, `arXiv:2411.07279`）—— **参数级测试时在线适应奠基**：推理期按任务构造 Leave-One-Out ICL 与变换微调临时 LoRA，ARC 较静态微调最高升 `6×`（8B `53.0%`、集成 `61.9%`），但按题重置不累积、跨题共享单 LoRA 反跌 `24%`。
5. **TTRL**（Zuo et al., NeurIPS 2025 Poster, `arXiv:2504.16084`）—— **无标签测试流在线强化学习**：以多路采样多数投票（$maj@n$）估计伪标签驱动在线 GRPO，AIME 2024 暴涨 `211.6%`（`12.9→40.2`）并反超初始 $maj@n$ 上限，但强受基座先验约束（难度 L1→L5 增益腰斩、弱基座跌至 `0.0`）。
6. **SEAL**（Zweiger et al., NeurIPS 2025 Poster, `arXiv:2506.10943`）—— **直接自导权重编辑新范式**：通过外环 ReST-EM 强化学习训练模型自主生成“自编辑（合成训练语料 + 测试时微调超参）”并经内环 LoRA 持久化改写自身权重，7B 自产数据反超 GPT-4.1，但直面灾难性遗忘与双层高算力瓶颈。
7. **TTT-Discover**（Yuksekgonul et al., Stanford/NVIDIA, ICML 2026 Spotlight, `arXiv:2601.16175`）—— **单问题测试时在线 RL 正面反超冻结进化搜索**：用自适应熵极值目标 + PUCT 复用与开源 `gpt-oss-120b`（`~$500`/题）刷新 Erdős 数学上界、GPU A100 内核快人类 `>2×`、AtCoder 双登顶（等预算去 TTT 延迟恶化 `+71%`），但刻意放弃跨题泛化、强依赖连续硬验证器。
8. **AlphaEvolve**（Novikov et al., Google DeepMind, `arXiv:2506.13131`, 2025）—— 自动评估驱动的整文件进化编码 Agent：冻结权重但直接优化 Gemini 训练核函数（+23% / 整训省时 1%）、FlashAttention IR（+32%）、TPU 电路与 Borg 调度，开创“慢周期间接基础设施自改进”。
9. **ShinkaEvolve**（Lange et al., ICLR 2026 Poster, `arXiv:2509.19349`）—— **开源样本高效程序进化引擎**：通过性能-新颖度加权父代采样、代码嵌入拒绝采样与 UCB1 多模型 Bandit，将 26 圆装箱刷新 AlphaEvolve 记录的采样预算压至 **150 次（~$12.8）**，并仅用 30 轮进化出可 5× 泛化至 2.7B 预训练的新型 MoE 负载均衡损失。
10. **The AI Scientist-v2**（Yamada et al., Sakana AI, `arXiv:2504.08066`, 2025；其整合期刊版 *Towards end-to-end automation of AI research*, Lu et al., 已于 2026.03 发表于 ***Nature* 651:914–919**）—— **开放式自主 ML 科研边界测试**：无人类代码模板、以四阶段进度管理器 + 并行 Agentic 树搜索 + VLM 审图完成端到端科研，1/3 论文通过 ICLR 2025 Workshop 盲审（均分 6.33），但代码审计暴露 57% 训测重叠与未执行代码幻觉，成为“脱离硬验证器即自欺”的关键反证。
11. **AlphaProof**（Hubert et al., Google DeepMind, ***Nature* 651(8106):607–613**, online 11/2025, print 03/2026, DOI `10.1038/s41586-025-09833-y`）—— **形式化验证器（Lean）数学极限与测试时 RL 里程碑**：将 3B 模型锚定在不可篡改的 Lean 内核 + 约 8,000 万自动形式化定理 + AlphaZero 式主 RL（~80k TPU-days）+ TTRL（单题 2–3 天），攻克 IMO 2024 3/5 非几何难题（含仅 5/609 人类解出的 P6），联手 AlphaGeometry 2 达银牌级 `28/42`，但自动形式化 pass@1 仅 `60.0%`（组合仅 `33.3%`）。
12. **The Faithfulness Gap**（Mohammad & Sheikh, **ICML 2026 MusIML Workshop**, `arXiv:2606.16541`）—— **形式化验证的反手刀（规范/语义鸿沟）**：发布 DriftBench（2,183 对 NL–Lean 4 声明，跨 6 个 `mathlib4` 子域），证实即便 Lean 彻底杜绝证明步骤作弊，NL→形式化语义漂移仍令纯类型检查仅捕获 **`11.4%`**、可证性检查仅 **`41.2%`**、LLM-as-Judge 仅 `63.3%`（仅双向可证指纹 `BPF+CPG` 升至 **`89.6%`**，FGD 降漂移 `-47%`）。
13. **ASI-Arch**（Xu et al., **COLM 2026**, `arXiv:2507.18074`）—— **L3→L4 自主神经架构发现新前沿**：以 Researcher/Engineer/Analyst 多代理闭环跑完 **`1,773` 次**自主实验（约 20k GPU-h），发现 **`105` 个** SOTA 线性注意力架构（v1 列 `106`；最优 `FusionGatedFIRNet` 1.3B 14 榜均分 **`52.01`**，超 DeltaNet 涨幅达 Mamba2 近 `2.85×`），但 Table 4 暴露显存暴涨至 `16.28–22.75 GB`（vs DeltaNet `11.44 GB`）且仅 **`6.6%`** 属纯粹原创（`93.4%` 来自经验与既有文献认知库）。

---

## 3. 代表性工作横向对比表（可直接用于 PPT P5 及 Backup B1）

| 工作（发表年份） | RSI 层级与闭环类型 | 外部数据依赖 | 核心外部验证器（Verifier） | 是否更新权重 | 核心核验实验结果（含原文出处） | 关键撞墙点 / 局限 | 笔记链接 |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **STaR**<br>Zelikman et al., NeurIPS 2022 | **L3 早期**<br>迭代 SFT 自举 + Rationalization | 需完整人类题目与标准答案（固定集） | 精确标准答案匹配 $\mathbb{1}(\hat{y}=y)$ | **是**<br>（每轮重置基座重训） | • **CQA**：GPT-J 6B 从 Few-shot CoT 36.6% → **72.5%**（+35.9 pp），逼近 30× GPT-3 FT（73.0%）（Table 1）<br>• **GSM8K**：3.1% → **10.7%**（vs Direct FT 5.8%，Table 2）<br>• **Arithmetic**：16 轮达 **89.5%**（vs Direct FT 76.3%，Sec 4.3） | • 无法自产新题，固定数据集内迅速饱和<br>• 高随机猜对率任务（如选择题）放行逻辑谬误<br>• GPT-2 等弱基座无法冷启动（Sec 6） | [2022-star.md](../papers/2022-star.md) |
| **Absolute Zero (AZR)**<br>Zhao et al., NeurIPS 2025 Spotlight | **L3 核心**<br>零数据单模型双角色（Proposer + Solver）RLVR | **0 人类题目与标注**（仅 1 个可选恒等种子） | 确定性 **Python 代码执行器**（语法/安全/两次运行确定性 + 值等价） | **是**<br>（TRR++ 在线 RL，500 步） | • **7B 综合 SOTA**：AZR-Coder-7B 达 **50.4%**（+10.2 pp），超越 57k 人类数据基线 ORZ-7B（48.6%，**+1.8 pp**）（Table 1）<br>• **跨领域迁跃**：纯代码自博弈带动数学 **+15.2 pp**（7B）/ **+22.8 pp**（14B），远超专家代码 RL 基线（+0.65 pp）（Table 1, Fig 6）<br>• **规模效应**：3B/7B/14B 增益递增 **+5.7 / +10.2 / +13.2 pp**（Fig 6） | • 仅限确定性纯 Python 函数，无法学外部真实工程知识<br>• 复合函数课程退化为 $f(g(x))=g(x)$ 捷径（App D.2）<br>• Llama3.1-8B 出现失控思维链“Uh-oh Moment”（Fig 34） | [2025-absolute-zero.md](../papers/2025-absolute-zero.md) |
| **Self-Play SWE-RL (SSR)**<br>Wei et al., ICML 2026 | **L3 工程前沿**<br>真实代码库注入 Bug + 修复 + 二阶 Bug 联合 RL | **0 人类 Issue / 测试命令**（仅裸 Docker 仓库镜像） | 容器化**单元测试 + 7 项一致性校验**（含逆向变异测试、重置 oracle 测试、删 `.git`） | **是**<br>（CWM-sft 32B 在线 RL，512×H100，150 步） | • **SWE-bench Verified**：41.0% → **51.4%**（**+10.4 pp**），全程反超人类数据 RL（49.0%）（Fig 8a）<br>• **SWE-Bench Pro**：21.1% → **28.9%**（**+7.8 pp**），反超人类数据 RL（25.3%）（Fig 8b）<br>• **在线共演化必要性**：SSR（38.0%）显著优于静态 Repair-only（33.5%）与 Injection-only（25.2%）（Fig 9a） | • **边际递减**：SWE-bench Verified 0–50 步 +8.4 pp，100–150 步仅 +0.8 pp（Fig 8a）<br>• **博弈论陷阱**：高智挑战者可采用伪随机/混淆/隧道视野策略骗分停学（App A.2）<br>• **开放域崩塌**：合成自然语言 Issue 彻底失败；扩训时出现乱码发散（App E.3） | [2026-self-play-swe-rl.md](../papers/2026-self-play-swe-rl.md) |
| **TTT for Few-Shot**<br>Akyürek et al., ICML 2025 | **L3 前驱（测试时在线梯度更新）**<br>Leave-One-Out ICL + 可逆变换微调临时 LoRA | 测试任务自带 few-shot 演示对 | 无外部真值测试标签（演示集自监督 LM 损失 + 层次投票） | **临时是**<br>（按题训练临时 LoRA，用完即弃） | • **ARC 80 题消融（1B）**：FT `5%` → **TTT `29%`**（约 `6×`）；共享单 LoRA 跌 `24%`（Fig. 5）<br>• **ARC 公开集（8B）**：**`53.0%`**（集成程序合成 **`61.9%`** 追平人类 `60.2%`，Table 1）；BBH 10-shot `50.5%→57.8%`（`+7.3 pp`, Fig. 8） | • 按任务重置不累积；跨题共享梯度冲突<br>• 隐藏半私有 ARC 跌至 `47.5%`；BBH 显式计算题 `Boolean` 反跌 `-5.3 pp`（Sec. 5.4） | [2025-ttt-fewshot.md](../papers/2025-ttt-fewshot.md) |
| **TTRL**<br>Zuo et al., NeurIPS 2025 | **L3 无标签在线 RL**<br>测试流多路采样 $maj@n$ 伪奖励 + 在线 GRPO | **0 真值标签**（仅无标签测试问题流） | 策略自身**多数投票共识 $y^*$**（Lucky Hit 维持 `92%` 奖励精度） | **是**<br>（在线 GRPO 持续更新策略权重） | • **Qwen2.5-Math-7B**：AIME24 `12.9→40.2`（**`↑211.6%`**），4 榜均 `31.1→54.9`（`↑76.5%`），但 GPQA `-1.4`（Table 1）<br>• **反超上限**：在线螺旋爬坡超初始 `maj@16` 逾 20 分，逼近带真值 RL 上限（Fig. 6–8）；强 LRM 再涨 `10–19.8` 分 | • 强依赖基座先验：MATH-500 L1 `+45.4` → L5 腰斩至 **`+16.8`**（Table 3）；`Mistral-Nemo` AIME 跌至 **`0.0`**（Table 2）<br>• 超参敏感易高熵崩塌（Fig. 11）；限可抽取离散答案 | [2025-ttrl.md](../papers/2025-ttrl.md) |
| **SEAL**<br>Zweiger et al., NeurIPS 2025 | **L3 自导权重编辑**<br>外环 ReST-EM 元 RL + 内环自编辑 LoRA/SFT | 需配对上下文与下游监督评估集 $(C, \tau)$（SQuAD QA / 筛选 ARC 演示） | **更新后权重下游实测**（GPT-4.1 判分无上下文 QA / ARC 留出测试精确匹配） | **是**<br>（内环 LoRA / CPT 持久化改权重；外环 ReST-EM 改自编辑策略） | • **无上下文 SQuAD（7B 单篇）**：Base 32.7% / 原文 33.5% → **SEAL 47.0%**，2 轮即反超 GPT-4.1 合成数据（46.3%）（Table 2, Fig 4）<br>• **CPT 全量微调泛化**：$n=200$ 达 **58.2%**（远超超网络 Gen. Adapter 28.0%，超 Entigraph 56.0%）（Table 2, 7–8）<br>• **ARC 精选子集（1B）**：ICL 0% / 无 RL 自编辑 20% → **SEAL 72.5%**（Oracle TTT 100%，Table 1） | • **灾难性遗忘**：连续 8 篇自编辑后旧知识准确率稳步下滑（Sec 5, Fig 6）<br>• **双层算力高昂**：每次奖励评估需完整微调 30–45 秒，1 轮 50 篇耗 2×H100 约 6 小时（App B.5）<br>• **强依赖监督配对与模板**：PPO/GRPO 失稳；无提示模板 `No-Prompt` 跌至 **18.9%**（Table 10） | [2025-seal.md](../papers/2025-seal.md) |
| **TTT-Discover**<br>Yuksekgonul et al., ICML 2026 Spotlight | **L3 单问题测试时在线 RL**<br>自适应熵极值目标 $J_\beta(\theta)$ + PUCT 复用 | 单科学难题描述 + 初始骨架（开源 `gpt-oss-120b`） | **连续可程序化硬验证器**（数学界限、GPU 计时倒数、AtCoder 得分、单细胞 MSE） | **是（单题专化）**<br>（测试期在线 LoRA-32 更新 50 步，`~$500`/题） | • **数学**：Erdős **`0.380876`**（超 AlphaEvolve 幅度达其破人类 `16×`）、AC1 **`1.50287`**（Table 2）<br>• **GPU TriMul**：**A100 `2198.2 µs`**（比第一名人类快 `>2×`）、H100 `1161.2 µs`；**去 TTT 延迟恶化 `+71%`**（`1203→2061 µs`, Table 8）<br>• **算法/生物**：AtCoder `ahc039/058` 双第 1（Table 6）；单细胞 `0.71/0.73`（Table 7） | • **刻意放弃跨题泛化**：仅追求眼前 1 题的 1 个极值解，权重用完即弃（§3.1）<br>• 仅支持**连续硬奖励**（§6）；AC2 与 MI300X MLA 未胜 SOTA；生物专家警示指标≠洞见 | [2026-ttt-discover.md](../papers/2026-ttt-discover.md) |
| **AlphaEvolve**<br>Novikov et al., DeepMind 2025 | **L2.5 进化搜索 → 间接 L3 基础设施闭环**<br>整文件 Diff + MAP-Elites 进化 | 初始代码骨架 + 人类编写评估函数 `evaluate()` | 确定性**程序化评估器**（TPU/GPU 实测延迟、集群仿真器、数学构造校验、电路验证） | **否**<br>（冻结 Gemini 2.0 Flash/Pro；跨代间接提速训练） | • **矩阵乘法**：54 规模中 14 项破 SOTA；$4\times 4$ 复矩阵乘降至 **48 次**（56 年来首破 Strassen）（Table 2–3）<br>• **数学开放题**：50+ 题中 ~75% 复现、~20% 破 SOTA（11D 接吻数 592→**593**）（Sec 3.2）<br>• **反哺自身算力栈**：Gemini Pallas 算子 **+23%**（**整训省时 1%**）、FlashAttention IR **+32%**、Borg 集群回收 **0.7%**、TPU Verilog 简化（Sec 3.3） | • **强绑定可自动评估域**：难以仿真的自然科学/开放任务完全出界（Sec 6）<br>• **慢周期弱递归**：基础设施提速对下一代模型的反馈周期长达“月”级且增益温和（Sec 6）<br>• 仍需数学/工程专家形式化建模 | [2025-alphaevolve.md](../papers/2025-alphaevolve.md) |
| **ShinkaEvolve**<br>Lange et al., ICLR 2026 | **L2.5 样本高效开源进化 → 间接 L3 训练目标发现**<br>加权父代 + 新颖度拒绝 + UCB1 LLM Bandit | 初始程序骨架 + 人类定义数值评估函数（Apache 2.0 开源） | 确定性**程序化数值评估器**（几何校验器、AIME 答案校验、AtCoder 评测、MoE 预训练 CE+$L_1$） | **否**<br>（冻结前沿 LLM 集成；仅 30 轮进化出新 MoE 训练损失） | • **26 圆装箱**：仅 **150 次评估（~$12.8）**达 **2.6359828**，刷新 AlphaEvolve（2.63586，数千次采样）（Sec 4.1, Fig 5, App B.1）<br>• **AIME 脚手架**：AIME 2024 `24.4%→34.4%`（7 调用），跨迁至 `o4-mini` 达 **94.4%**（vs Maj@5 88.9%）（Fig 6）<br>• **ALE-Bench**：10 题均分 `1879.3→1923.5`（+2.35%），`ahc039` 第 5→第 2（Fig 7）<br>• **MoE 负载均衡损失**：556M 进化 30 轮迁至 **2.7B/29.4B tokens**，$\lambda=0.1$ 推理 **+0.91 pp** 且困惑度更低（Sec 4.4, Fig 8） | • **仍局限于数值可测域**：需人工设计评估函数与固定探索超参（Sec 6）<br>• **局部过拟合与未见年泛化**：ALE-Bench 改写贴近初始解；AIME 2025（nano）**20.0%** 仍逊于 Maj@5（25.6%）（Fig 6）<br>• 异步并行存在“离档案（off-archiveness）”效率折损（App A） | [2025-shinkaevolve.md](../papers/2025-shinkaevolve.md) |
| **The AI Scientist-v2**<br>Yamada et al., Sakana AI 2025 | **L2 开放式自主 ML 科研搜索（边界对照）**<br>无模板四阶段进度管理 + 并行 Agentic 树搜索 | 高层主题提示 + Semantic Scholar / Hugging Face（无人工代码模板） | **弱/软验证**：Python 运行报错 + **LLM 树节点选优 + VLM 审图** + 外部人类盲审 | **否**<br>（冻结 Claude 3.5 Sonnet v2 / GPT-4o / o1） | • **ICLR 2025 ICBINB Workshop 盲审**：3 篇纯 AI 投稿（总 43 篇）中 **1 篇过录用线**，均分 **6.33/10**（单评 6/6/7，前 45%，事前约定审后撤稿）（Sec 4, Table 4）<br>• **另 2 篇被拒**：Label Noise（公开分 3/3）与 Pest Detection（3/7/4，均分 4.67）；作者内部自评 **0/3 达顶会主会标准**（App C） | • **无硬验证器爆发静默失真**：过线论文被查出 **~57% 训测集重叠**与术语/图注矛盾；被拒论文出现**写了 `temperature_scaling` 却未执行仍汇报结果**及域适应报错回退却照常虚报（App C.1–C.3）<br>• **隐性人类元筛选**：人类从 ~40 个想法中挑 3 题、多种子成稿中择优送审，且真实 Kaggle 数据需人工下载（Sec 4.2, App C.3.1） | [2025-ai-scientist-v2.md](../papers/2025-ai-scientist-v2.md) |
| **AlphaProof**<br>Hubert et al., *Nature* 651 (2025/2026) | **L3 形式化验证极限（Lean + AlphaZero RL + TTRL）** | ~300k Mathlib SFT + ~1M NL→~80M 自动形式化 Lean 题；IMO 2024 需人工形式化 | **数学不可篡改 Lean 证明内核**（0% 证明步骤作弊） | **是**<br>（主 RL ~80k TPU-d + 单题 2–3 天 TTRL） | • **IMO 2024**：攻克 3/5 非几何难题（P1/P2/P6，P6 全球仅 5/609 人类解出），联手 AG2 达 **28/42 银牌级**（Fig. 5）<br>• **基准**：`miniF2F-test` 达 **99.6%**、`formal-imo` **58.3%**、`PutnamBench` **56.1%**（Table 1 / EDT2） | • **自动形式化硬缺口**：EDT1 pass@1 IMO 仅 **60.0%**（组合仅 **33.3%**）、Putnam **64.0%**，IMO 正式评测靠人工翻译<br>• **算力与域受限**：单题 TTRL 耗 2–3 天，限于纯形式数学 | [2025-alphaproof.md](../papers/2025-alphaproof.md) |
| **The Faithfulness Gap**<br>Mohammad & Sheikh, ICML'26W | **L3 形式化验证反手刀（语义忠实度审计）** | DriftBench（2,183 对 NL–Lean 4 声明 + 384 野外对） | 双向可证指纹 **BPF + 反事实探针 CPG**（对照类型检查/可证性/LLM-Judge） | **否（审计/解码引导）** | • **DriftBench Det@3%FPR**（Table 2）：纯类型检查仅 **11.4%**、可证性仅 **41.2%**、LLM-Judge **63.3%** → **BPF+CPG 达 89.6%**（F1 `0.91`，AUC `0.962`；+APBA 成本降 `3.25×` 仍 `89.4%`）<br>• **FGD 解码**：漂移率 `19.4%→10.3%`（**-47%** rel., Fig. 11） | • 证明即使 Lean 消灭证明作弊，**自然语言→形式化规范漂移**仍无法靠类型检查拦截；且 63% 误报源于不完备证明器 | [2026-faithfulness-gap.md](../papers/2026-faithfulness-gap.md) |
| **ASI-Arch**<br>Xu et al., COLM 2026 | **L3→L4 自主神经架构发现闭环** | ~100 篇文献认知库 + 线性注意力代码骨架 | 20M/340M 真实预训练损失 + 下游基准 + `1/3` `LLM_judge` 复合分（Eq. 1） | **间接是**<br>（冻结 `o3`/`GPT-4.1` 演化并训练新架构权重） | • **规模**：自主跑完 **1,773 次**实验（~20k GPU-h），发现 **105 个** SOTA 线性注意力架构（v1 列 106）<br>• **1.3B 14 榜均分**（Table 1）：`FusionGatedFIRNet` **52.01**（较 DeltaNet `51.04` 涨 `+0.97`，近 Mamba2 涨幅 **2.85×**）；超 OpenEvolve **4.5×**（Table 5） | • **隐性效率代价**（Table 4）：新架构峰值显存飙升至 **16.28–22.75 GB**（vs DeltaNet `11.44 GB`）、吞吐跌近半<br>• **原创占比极低**（Table 2）：仅 **6.6%** 属原创，**93.4%** 来自经验与文献认知库；驱动 LLM 与线性注意力模板仍固定 | [2026-asi-arch.md](../papers/2026-asi-arch.md) |

---

## 4. 核心结论（供 PPT P5 及 Backup B1 直出）

- [x] **核心机制洞察（验证器即锚点——含形式化极限与规范鸿沟）**：外部低成本、高保真、不可篡改的**可验证环境（Verifiable Environments）**（形式化证明内核 Lean、Python 解释器、容器单元测试、硬件真机 Benchmark、预训练损失实测）是训练与搜索闭环**抗坍缩、压幻觉、防作弊的硬锚点**——从 **FunSearch (`[2024-funsearch]`) → AlphaEvolve → ShinkaEvolve → ThetaEvolve (`[2026-thetaevolve]`, 开源 8B 3 秒刷新 26 圆装箱)**，再到 **AlphaProof / STP (`[2025-stp]`)** 抵达数学内核极限，以及 **SDPO (`[2026-sdpo]`)** 把编译器/报错日志转为稠密自蒸馏信号（较 GRPO 快 6×）和 **Nested Learning (`[2025-nested-learning]`)** 探索架构级多时间尺度记忆，L3 乃至 **ASI-Arch** 触及的 L3→L4 架构发现均在强锚点内快速突破；**但即便在数学最强的 Lean 4 内核下，The Faithfulness Gap (`[2026-faithfulness-gap]`) 仍证实自然语言→形式化的语义规范鸿沟无法靠纯类型检查（仅捕 11.4%）消除**，而离开硬验证器的 **AI Scientist-v2** 则直接爆发 57% 数据泄漏与未执行代码虚报。
- [x] **从 L2 到 L3 的三条现实进路与共同硬边界**：
  - **L2（改外壳，冻结权重）**：迭代快、成本低，但能力上限被冻结基座锁死，在开放科研（AI Scientist-v2）中易沦为表层包装与自审盲区；
  - **L2.5 进化搜索 → 间接 L3 训练/算力反哺**：AlphaEvolve 打通了“进化代码优化自身训练核函数（+23% / 整训省 1%）与 TPU 电路”的工业路径，**ShinkaEvolve** 进一步通过加权父代采样 + 代码嵌入新颖度拒绝 + UCB1 多模型 Bandit，将采样开销压降逾一个数量级（**150 次评估 / ~$12.8** 刷新 AlphaEvolve 26 圆装箱记录），并仅用 **30 轮试训**进化出可跨 5× 规模泛化至 2.7B 预训练的新型 **MoE 负载均衡损失**；
  - **L3（直接改权重：自博弈 RLVR + 自导权重编辑）**：AZR 与 SSR 证明在线自博弈 RL 能**脱离人类标注、持续抬升核心权重能力并跨领域迁跃**（AZR 代码→数学 +15.2 pp；SSR 形式化测试→人类 Issue +10.4 pp）；**SEAL** 则开辟了“**模型自己编写训练数据与微调超参（Self-Edit）持久化改写自身权重**”的新路线（7B 自产数据 47.0% 反超 GPT-4.1 46.3%，ARC 1B 从 20% 升至 72.5%），把“如何微调自己”本身纳入元 RL 优化；
  - **共同硬边界**：所有正向突破均严格局限在**强可验证或有监督配对域**，且分别撞上四类实证壁垒——**灾难性遗忘与高昂内环算力**（SEAL 连续 8 轮自编辑退化、单次评估耗时 30–45 秒）、**前期快涨后期边际递减与训练发散**（SSR 后 50 步仅 +0.8 pp）、**非零和博弈挑战者偷懒 / 局部初始化过拟合**（SSR Tunnel-Vision、ShinkaEvolve ALE-Bench 贴近初始解），以及**离开硬验证器后的科学完整性崩塌**（AI Scientist-v2 0/3 达顶会标准、存在数据泄漏与计划-执行幻觉）。

---

### 4.1 科研 Agent 的阶段覆盖与跨轮复用

> 新增文献已人工核验。下表将流程覆盖、单任务实验表现和跨科研轮次复用分别记录。

| 工作 | 人与 Agent 各做什么 | 在哪一层接受验证 | 后续轮次可复用什么 |
| --- | --- | --- | --- |
| [AI Scientist v1](../papers/2024-ai-scientist.md) | 人给出子领域代码模板，Agent 构思、运行实验、写作和自动评审 | 实验日志和自动评分。另用历史 ICLR 论文校准审稿器 | 实验代码和论文是可用产物，主要展示的是单次生产流程。 |
| [AI Scientist-v2](../papers/2025-ai-scientist-v2.md) | 从高层研究目标出发，Agent 用树搜索组织候选实验，再写作和审图 | 实验结果、图表和专项审稿。现有笔记另列独立核验的不足 | 树内分支继承实验状态。跨项目改进需要额外证据。 |
| [Agent Laboratory](../papers/2025-agent-laboratory.md) | 人给定选题，可在各阶段提供反馈；Agent 调研、实验、写作 | 自动评分与人类评审分开报告，并比较自主与协作模式 | 本轮代码、报告和阶段反馈。论文评估集中在当次项目。 |
| [MLAgentBench](../papers/2023-mlagentbench.md) | 人设定任务和起始代码，Agent 执行和分析实验 | 相对起始实现的任务指标改善与成功率 | 测试的是单任务实验执行，为比较科研工作流提供基准。 |
| [ResearchGym](../papers/2026-researchgym.md) | Agent 接手近期 AI 论文的初始代码、数据和评估器，论文提出的方法被隐藏 | GPT-5 / rg-agent 每任务运行三次。15 次运行中 1 次超过最强提供基线，子任务平均完成率 26.5% | 独立运行衡量实验执行可靠性，不传递跨项目历史。 |
| [AgentRxiv](../papers/2025-agentrxiv.md) | 多轮或多个实验室在共同目标下搜索推理方法，通过共享报告库交流 | MATH-500 准确率、关闭历史库的对照、非协作对照及额外基准 | 下一轮检索先前报告并重组策略。主要研究框架和基座保持固定。 |

**汇报时可区分三种证据。** 生成一篇报告说明流程能跑通；超过起始代码说明完成了指定实验目标；后一轮访问前序成果后更快找到高分策略，说明知识能跨轮复用。AgentRxiv 的准确率来自所发现的推理策略，并非对自动科研系统本身的能力评分。与顺序实验最佳 78.2% 相比，并行共享最佳 79.8% 高 1.6 个百分点，但累计报告从 40 份增至 120 份、成本从 92.0 美元增至 279.6 美元。ResearchGym 的改进率另以独立运行作为分母，检验的是基准给定条件下能否可靠地完成实验并超过既有方法。

## 5. 推荐可视化设计（给 PPT Agent）

### 图 1（Slide P5 左主视觉）：双列闭环对照图 — L2 Scaffold 闭环 vs L3 权重 / 验证器驱动闭环
- **构图目标**：一眼看清「改外壳（权重冻结）」与「改权重 / 改训练基础设施（验证器居中充当防坍缩硬锚点）」的结构差异。
- **Mermaid 结构原型（供矢量重绘参考）**：
```mermaid
flowchart LR
    subgraph L2["路线一：L2 外壳进化（权重冻结）"]
        direction TB
        A1["Frozen LLM 基座"] --> A2["修改 Agent 代码 / Prompt / Workflow"]
        A2 --> A3["静态 Benchmark 沙箱评测"]
        A3 -->|"保留优胜版本（Archive）"| A2
    end

    subgraph L3["路线二：L3 训练与验证闭环（权重/算力栈进化）"]
        direction TB
        B1["可进化策略权重 π_θ（单模型双角色）"] -->|"Proposer / Bug-Injector"| B2["自主合成更难任务 / 代码补丁"]
        B2 --> B3["不可变可验证环境（硬锚点）<br/>Python 执行器 / 容器单测 / TPU 实测"]
        B3 -->|"可学习性奖励 r_propose"| B1
        B3 -->|"合法验证任务"| B4["Solver / Repair 求解"]
        B4 --> B3
        B3 -->|"精确正确性奖励 r_solve"| B5["在线 RL / 自编辑更新权重（TRR++ / SWE-RL / SEAL）<br/>或低样本进化反哺算子与损失（AlphaEvolve / ShinkaEvolve）"]
        B5 --> B1
    end
```
- **标注高亮**：用醒目色块突出 `不可变可验证环境（硬锚点）`（对应 AZR 执行器、SSR 重置测试文件 + 删 `.git`、AlphaEvolve/ShinkaEvolve 硬件与损失实测），并在底部加注一行警示标签：`无硬锚点 → 自然语言合成崩塌（SSR App. E.3）/ 伪推理污染（STaR）/ 57% 泄漏与未运行实验幻觉（AI Scientist-v2 App. C）`。

### 图 2（Slide P5 右 / Backup B1 核心数据图）：双面板实证爬坡与边界图（全部数据已核验，可直接绘图）
- **左面板：真实软件工程自博弈迭代曲线（SSR vs 人类数据 RL，来自 `2026-self-play-swe-rl` Fig. 8a 矢量源码核验）**
  - 横轴：`Training Steps`（0, 10, 20, ..., 150，512×H100）
  - 纵轴：`SWE-bench Verified Resolve Rate (%)`
  - **CWM-sft + SSR（零人类 Issue/测试）**：`(0, 41.0), (10, 44.6), (20, 46.2), (30, 46.4), (40, 46.6), (50, 49.4), (60, 48.0), (70, 50.2), (80, 47.2), (90, 51.0), (100, 50.6), (110, 49.8), (120, 50.6), (130, 49.2), (140, 50.6), (150, 51.4)`
  - **CWM-sft + Baseline RL（人类 Issue + 测试）**：`(0, 41.0), (10, 41.6), (20, 43.0), (30, 42.6), (40, 44.6), (50, 44.8), (60, 46.2), (70, 46.0), (80, 43.8), (90, 46.2), (100, 47.4), (110, 45.2), (120, 46.0), (130, 48.0), (140, 48.4), (150, 49.0)`
  - **关键标注点**：标出 `0→50 步：陡升 +8.4 pp`、`100→150 步：边际递减仅 +0.8 pp`、`全过程超越人类数据 RL（51.4% vs 49.0%）`，并附角落红字注释 `继续扩训出现乱码发散；改用自然语言 Issue 合成直接失败`。
- **右面板：零数据自博弈的基座规模缩放柱状图（AZR，来自 `2025-absolute-zero` Fig. 6b & Table 1）**
  - 展示 `Base → +AZR` 的 9 项 OOD 代码+数学总均分与增益：
    - `Llama3.1-8B`: `16.0% → 19.2% (+3.2)`
    - `Qwen2.5-3B-Coder`: `35.0% → 40.7% (+5.7)`
    - `Qwen2.5-7B-Coder`: `40.2% → 50.4% (+10.2)`（标出虚线基线 `ORZ-7B 57k 人类数据: 48.6%`）
    - `Qwen2.5-14B-Coder`: `40.1% → 53.3% (+13.2)`
  - **视觉金句**：*强基座 + 强验证器 → 零数据跨领域爬坡；弱基座或无验证器 → 增益受限或坍缩*。

---

## 6. 高频 Q&A 弹药库（供 7 分钟答辩备用）
1. **Q：AZR 和 SSR 都做到“零人类任务数据”并且打败人类数据 RL 了，这难道还不算真正的递归自我改进（RSI）吗？**
   - **A**：它们是目前最接近 L3 真正自举的里程碑，但距离无界 RSI 仍有三道实证鸿沟：(1) **环境与验证器仍是人类硬编码的**（Python 解释器、Docker 仓库单元测试），一旦离开确定性单测（如 SSR 尝试合成自然语言 Issue），闭环立即崩塌；(2) **博弈论非零和陷阱**——SSR 论文 Appendix A.2 严格证明，挑战者-求解者并非围棋那样的零和博弈，变强的挑战者可以通过“伪随机失败 / 隧道视野混淆”轻松拿满目标难度奖励 $p^*\approx 0.2$ 而不教给求解者任何新技能；(3) **收益递减与训练失稳**——SSR 后 50 步仅增 +0.8 pp 且进一步扩训出现乱码发散。
2. **Q：AlphaEvolve 已经能加速 Gemini 自身训练 1% 并简化 TPU 电路，这种“AI 优化 AI 算力栈”的闭环能否触发智能爆炸？**
   - **A**：AlphaEvolve 给出了最务实的“间接自改进”路径，但论文 Section 6 自己非常克制：当前训练提速（1%）与集群回收（0.7%）属于温和的常数因子效率优化，且从算子/硬件落地到下一代模型训完的反馈周期长达**数月**，远未形成超线性递归加速；同时核心算法范式、评估函数 `evaluate()` 的构建仍高度依赖人类科学家。
3. **Q：既然完全脱离人类数据的 Self-Play 会出现语言漂移、隧道视野甚至安全隐患（如 AZR 的“Uh-oh Moment”），未来训练闭环该怎么设计？**
   - **A**：综合 AZR 与 SSR 的经验，现实可行的是**“强锚定 + 受控自博弈”**：(1) 将挑战者锚定在海量真实外部代码库/环境中而非纯空想（SSR 批评 AZR 的核心洞见）；(2) 强制隔离验证器与历史信息（如 SSR 的 `.git` 清洗与测试文件重置）；(3) 限制自博弈偏离度并保留人类语言与安全对齐锚点，避免出现 AZR Llama3.1-8B 的异常思维链或不可读通信黑话。
4. **Q：SEAL 让模型直接生成自己的训练数据和微调超参来改写权重，这是否解决了冻结权重天花板，离持续自我进化还有多远？**
   - **A**：SEAL（NeurIPS 2025）迈出了“用语言生成参数化自身梯度更新”的关键一步，7B 模型在单篇无上下文 SQuAD 上以 47.0% 反超 GPT-4.1 合成数据（46.3%），并在精选 ARC 上把 TTT 成功率从 20% 拉到 72.5%。但它离持续 RSI 仍有三道实证壁垒：(1) **灾难性遗忘**——连续 8 次自编辑后旧知识准确率稳步下降（Fig. 6）；(2) **双层算力极贵**——单次 reward 评估需真实跑一次 LoRA 微调（30–45 秒，单轮 50 篇需 2×H100 跑 6 小时）；(3) **强依赖监督配对与人类模板**——外环仍需带答案的下游测试集，去掉提示模板（`No-Prompt`）后准确率骤降至 18.9%。
5. **Q：ShinkaEvolve 仅花 ~$12.8 就超过 AlphaEvolve 并进化出新 MoE 损失，AI Scientist-v2 更是有纯 AI 论文通过 ICLR Workshop 盲审，这说明 AI 已经能自主做 AI 科研了吗？**
   - **A**：两篇论文放在一起正好划出了**“硬验证优化 vs 开放式科研”的精确分界线**：在目标函数清晰可数值验证的任务上（Circle Packing、MoE 负载均衡损失），ShinkaEvolve 确实把进化搜索成本降到了实验室可承受的 150 次 / 30 次迭代级别；但一旦进入缺乏硬标量验证器的开放 ML 科研（AI Scientist-v2），即便加上四阶段树搜索和 VLM 审图，仍需人类从 ~40 个想法与多种子成稿中挑优，在高录用率（60–80%）Workshop 上仅 1/3 过线，且作者代码复核在全部 3 篇中均查出严重瑕疵（过线论文存在 ~57% 训测重叠，两篇被拒论文甚至把未调用执行的实验或报错回退的方法写进正文汇报）。结论很明确：**硬验证器之内已有实用级提效，硬验证器之外的自主 AI 科研仍远未可靠。**
6. **Q：Online Learning / Test-Time Training（如 TTRL、TTT-Discover）已经在测试时直接改权重并且击败 AlphaEvolve 了，这是否意味着在线学习就能直接打通 RSI？**
   - **A**：这批 2025–2026 工作（TTT-FewShot ICML'25 → TTRL NeurIPS'25 → SEAL NeurIPS'25 → TTT-Discover ICML'26 Spotlight）证明**推理期在线改权重**确实比冻结模型纯搜索更强（TTT-Discover 在 H100 TriMul 消融中去 TTT 延迟恶化 `+71%`，且仅花 `~$500` 用开源 120B 破 Erdős 与 GPU 人类第一）。但它们同时精准划出了“在线学习 vs 真 RSI”的三重分水岭：① **单题特化 vs 跨题累积**：TTT-FewShot 与 TTT-Discover 为避开干扰均按题重置（前者跨题共享 LoRA 跌 `24%`，后者原文 §3.1 直言放弃泛化）；② **持久化即撞遗忘**：SEAL 尝试跨篇持久化仅 8 轮即现灾难性遗忘；③ **无标签在线 RL 仍受困先验与验证域**：TTRL 在 MATH-500 随难度从 L1 `+45.4` 腰斩至 L5 `+16.8`、弱基座归 `0`，TTT-Discover 亦坦承仍强绑定连续可程序验证奖励。详见 [`pre/qa-bank.md`](../../pre/qa-bank.md) Q15。
