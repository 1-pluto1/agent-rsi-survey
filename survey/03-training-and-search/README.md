# 模块 3：训练闭环、在线学习/TTT、自我博弈与验证器驱动进化（Training, Online TTT & Verifier Loops）

> **负责人**：`@1-pluto1`（并行补充对照：`@tianrui`）  
> **状态**：`VERIFIED & REFINED`（Wave-5 已补入 `Armil` 与 `InfraRSI`，共 **11 核心 + 2 补充**；非代码条目已归档备查）  
> **对应 PPT 页面**：以最新版 [`ppt/storyboard.md`](../../ppt/storyboard.md) 为准——正文 **P5**（路线二：L3 可验证闭环与代码/算子/架构进化）+ **Backup B1**（全量横向对比）+ **Q15 / Q16**

---

## 1. 本模块要回答的核心问题
1. **跨出 L2 冻结权重天花板**：不满足于改写外部代码外壳（Scaffold），Agent 能否通过**自动合成任务 → 执行验证 → 更新自身权重（SFT / RL）**，或**直接进化优化自身训练算子与芯片电路**，实现跨代能力跃升？
2. **可验证环境（Verifiable Environments）的决定性作用**：代码执行器、容器化测试套件、硬件实测基准为何是防止自我改进发散、幻觉污染与模型坍缩的**唯一硬锚点**？
3. **零人类数据自我博弈的爬坡与撞墙边界**：无人类标注的 Self-Play / 自出题自求解在代码、数学与真实软件仓库上跑出了怎样的实证曲线？离开强验证域后又在何处撞墙？

---

## 2. 已核验主线文献谱系（11 篇核心精读均已落地 `survey/papers/`，另配 2 篇补充与 5 篇支撑，BibTeX 统一见 `references/papers.bib`）
沿着**纯 RLVR 源头（DeepSeek-R1 `[2025-deepseek-r1]`）→ 零数据代码/仓库自博弈 RLVR（AZR / SSR / 稠密反馈 SDPO `[2026-sdpo]`）→ 形式化验证极限与规范鸿沟（AlphaProof / STP `[2025-stp]` / The Faithfulness Gap）→ 程序/算子进化、单题测试时在线 RL 与自主架构发现（FunSearch `[2024-funsearch]` → AlphaEvolve → ShinkaEvolve → ThetaEvolve `[2026-thetaevolve]` → TTT-Discover → ASI-Arch）→ 弱验证自主 ML 科研边界对照（AI Scientist-v2）**，刻画从 L2 到 L3/L4 的爬坡谱系与撞墙边界（非代码通用 LLM 条目 `STaR`、`TTT-FewShot`、`TTRL`、`SEAL`、`Nested Learning` 已移至 [`references/reading-list.md` 第四节](../../references/reading-list.md) 归档）：
1. **Absolute Zero / AZR**（Zhao et al., NeurIPS 2025 Spotlight, `arXiv:2505.03335`）—— 零人类数据自我博弈 RLVR 里程碑：单模型锚定 Python 执行器，自出题自求解实现跨领域推理跃升。
2. **Self-Play SWE-RL / SSR**（Wei et al., ICML 2026, `arXiv:2512.18552`）—— 真实软件仓库级自博弈 RL：仅凭裸 Docker 镜像自主注 Bug 与修 Bug，全过程超越人类数据 RL。
3. **TTT-Discover**（Yuksekgonul et al., Stanford/NVIDIA, ICML 2026 Spotlight, `arXiv:2601.16175`）—— **单难题测试时在线 RL 优化 GPU 内核与算法代码**：开源 `gpt-oss-120b`（`~$500`/题）刷新 Erdős 上界、GPU A100 内核快人类 `>2×`、AtCoder 双登顶（等预算去 TTT 延迟恶化 `+71%`），但刻意放弃跨题泛化、强依赖连续硬验证器。
4. **AlphaEvolve**（Novikov et al., Google DeepMind, `arXiv:2506.13131`, 2025）—— 自动评估驱动的整文件进化编码 Agent：优化 Gemini 训练核（+23% / 整训省时 1%）、FlashAttention IR（+32%）、TPU 电路与 Borg 调度。
5. **ShinkaEvolve**（Lange et al., ICLR 2026 Poster, `arXiv:2509.19349`）—— **开源样本高效程序进化**：仅 **150 次评估（~$12.8）**刷新 AlphaEvolve 26 圆装箱记录，30 轮进化出跨 5× 泛化至 2.7B 的 MoE 负载均衡损失。
6. **The AI Scientist-v2**（Yamada et al., Sakana AI, `arXiv:2504.08066`, 2025；整合期刊版 *Nature* 651:914–919, 2026.03）—— **弱验证自主 ML 科研对照**：无人类代码模板 + 树搜索 + VLM 审图，1/3 过 Workshop 盲审（均分 6.33），但代码审计暴露 `~57%` 训测重叠与未执行代码虚报。
7. **AlphaProof**（Hubert et al., Google DeepMind, ***Nature* 651(8106):607–613**, 2025/2026）—— **形式化证明代码（Lean）验证极限**：Lean 内核 + AlphaZero 主 RL（~80k TPU-d）+ TTRL 攻克 IMO 2024 3/5 非几何题（联手 AG2 银牌 `28/42`），但自动形式化 pass@1 仅 `60.0%`（组合 `33.3%`）。
8. **The Faithfulness Gap**（Mohammad & Sheikh, **ICML 2026 MusIML Workshop**, `arXiv:2606.16541`）—— **形式化验证反手刀（规范/语义鸿沟）**：DriftBench 2,183 对 NL–Lean 4 证实纯类型检查仅捕获 **`11.4%`** 语义漂移、可证性仅 **`41.2%`**（`BPF+CPG` 升至 **`89.6%`**）。
9. **ASI-Arch**（Xu et al., **COLM 2026**, `arXiv:2507.18074`）—— **L3→L4 自主神经架构代码发现**：跑完 **`1,773` 次**实验（~20k GPU-h）发现 **`105` 个**线性注意力架构，但显存暴增至 `16.28–22.75 GB` 且仅 **`6.6%`** 属原创发现。
10. **Armil**（Yi et al., `arXiv:2612.11567`, **2026.12.07**）—— **可验证自托管推理/训练栈 RSI**：独立算子契约验证层 `Aritheia` 隔离控制面，使自托管 DeepSeek 在 11 代晋升下吞吐 **`10.17×`**、TPU **`1.61–1.64×`**；对照聚合筛选会锁死错误内核并致验证损失升高 **`9.1%–9.5%`**。
11. **InfraRSI**（InfraRSI Team, Tian et al., `arXiv:2611.11558`, **2026.11.08**）—— **分布式训练栈契约 RSI**：5 阶段 16 项不变量 + 含 OOM 删失显存建模，4 项 Dense/MoE 负载几何平均 **`1.83×`**（最高 `2.75×`），MFU `17.4%→30.0%`。

---

## 3. 代表性工作横向对比表（可直接用于 PPT P5 及 Backup B1）

| 工作（发表年份） | RSI 层级与闭环类型 | 外部数据依赖 | 核心外部验证器（Verifier） | 是否更新权重 | 核心核验实验结果（含原文出处） | 关键撞墙点 / 局限 | 笔记链接 |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **Absolute Zero (AZR)**<br>Zhao et al., NeurIPS 2025 Spotlight | **L3 核心**<br>零数据单模型双角色（Proposer + Solver）RLVR | **0 人类题目与标注**（仅 1 个可选恒等种子） | 确定性 **Python 代码执行器**（语法/安全/两次运行确定性 + 值等价） | **是**<br>（TRR++ 在线 RL，500 步） | • **7B 综合 SOTA**：AZR-Coder-7B 达 **50.4%**（+10.2 pp），超越 57k 人类数据基线 ORZ-7B（48.6%，**+1.8 pp**）（Table 1）<br>• **跨领域迁跃**：纯代码自博弈带动数学 **+15.2 pp**（7B）/ **+22.8 pp**（14B），远超专家代码 RL 基线（+0.65 pp）（Table 1, Fig 6）<br>• **规模效应**：3B/7B/14B 增益递增 **+5.7 / +10.2 / +13.2 pp**（Fig 6） | • 仅限确定性纯 Python 函数，无法学外部真实工程知识<br>• 复合函数课程退化为 $f(g(x))=g(x)$ 捷径（App D.2）<br>• Llama3.1-8B 出现失控思维链“Uh-oh Moment”（Fig 34） | [2025-absolute-zero.md](../papers/2025-absolute-zero.md) |
| **Self-Play SWE-RL (SSR)**<br>Wei et al., ICML 2026 | **L3 工程前沿**<br>真实代码库注入 Bug + 修复 + 二阶 Bug 联合 RL | **0 人类 Issue / 测试命令**（仅裸 Docker 仓库镜像） | 容器化**单元测试 + 7 项一致性校验**（含逆向变异测试、重置 oracle 测试、删 `.git`） | **是**<br>（CWM-sft 32B 在线 RL，512×H100，150 步） | • **SWE-bench Verified**：41.0% → **51.4%**（**+10.4 pp**），全程反超人类数据 RL（49.0%）（Fig 8a）<br>• **SWE-Bench Pro**：21.1% → **28.9%**（**+7.8 pp**），反超人类数据 RL（25.3%）（Fig 8b）<br>• **在线共演化必要性**：SSR（38.0%）显著优于静态 Repair-only（33.5%）与 Injection-only（25.2%）（Fig 9a） | • **边际递减**：SWE-bench Verified 0–50 步 +8.4 pp，100–150 步仅 +0.8 pp（Fig 8a）<br>• **博弈论陷阱**：高智挑战者可采用伪随机/混淆/隧道视野策略骗分停学（App A.2）<br>• **开放域崩塌**：合成自然语言 Issue 彻底失败；扩训时出现乱码发散（App E.3） | [2026-self-play-swe-rl.md](../papers/2026-self-play-swe-rl.md) |
| **TTT-Discover**<br>Yuksekgonul et al., ICML 2026 Spotlight | **L3 单问题测试时在线 RL**<br>自适应熵极值目标 $J_\beta(\theta)$ + PUCT 复用 | 单难题描述 + 初始代码骨架（开源 `gpt-oss-120b`） | **连续可程序化硬验证器**（GPU 计时倒数、AtCoder 得分、数学界限等） | **是（单题专化）**<br>（测试期在线 LoRA-32 更新 50 步，`~$500`/题） | • **GPU TriMul**：**A100 `2198.2 µs`**（比第一名人类快 `>2×`）、H100 `1161.2 µs`；**去 TTT 延迟恶化 `+71%`**（`1203→2061 µs`, Table 8）<br>• **算法/数学**：AtCoder `ahc039/058` 双第 1（Table 6）；Erdős **`0.380876`**（Table 2） | • **刻意放弃跨题泛化**：仅追求眼前 1 题的 1 个极值解，权重用完即弃（§3.1）<br>• 仅支持**连续硬奖励**（§6）；AC2 与 MI300X MLA 未胜 SOTA | [2026-ttt-discover.md](../papers/2026-ttt-discover.md) |
| **AlphaEvolve**<br>Novikov et al., DeepMind 2025 | **L2.5 进化搜索 → 间接 L3 基础设施闭环**<br>整文件 Diff + MAP-Elites 进化 | 初始代码骨架 + 人类编写评估函数 `evaluate()` | 确定性**程序化评估器**（TPU/GPU 实测延迟、集群仿真器、数学构造校验、电路验证） | **否**<br>（冻结 Gemini 2.0 Flash/Pro；跨代间接提速训练） | • **矩阵乘法**：54 规模中 14 项破 SOTA；$4\times 4$ 复矩阵乘降至 **48 次**（56 年来首破 Strassen）（Table 2–3）<br>• **数学开放题**：50+ 题中 ~75% 复现、~20% 破 SOTA（11D 接吻数 592→**593**）（Sec 3.2）<br>• **反哺自身算力栈**：Gemini Pallas 算子 **+23%**（**整训省时 1%**）、FlashAttention IR **+32%**、Borg 集群回收 **0.7%**、TPU Verilog 简化（Sec 3.3） | • **强绑定可自动评估域**：难以仿真的自然科学/开放任务完全出界（Sec 6）<br>• **慢周期弱递归**：基础设施提速对下一代模型的反馈周期长达“月”级且增益温和（Sec 6）<br>• 仍需数学/工程专家形式化建模 | [2025-alphaevolve.md](../papers/2025-alphaevolve.md) |
| **ShinkaEvolve**<br>Lange et al., ICLR 2026 | **L2.5 样本高效开源进化 → 间接 L3 训练目标发现**<br>加权父代 + 新颖度拒绝 + UCB1 LLM Bandit | 初始程序骨架 + 人类定义数值评估函数（Apache 2.0 开源） | 确定性**程序化数值评估器**（几何校验器、AIME 答案校验、AtCoder 评测、MoE 预训练 CE+$L_1$） | **否**<br>（冻结前沿 LLM 集成；仅 30 轮进化出新 MoE 训练损失） | • **26 圆装箱**：仅 **150 次评估（~$12.8）**达 **2.6359828**，刷新 AlphaEvolve（2.63586，数千次采样）（Sec 4.1, Fig 5, App B.1）<br>• **AIME 脚手架**：AIME 2024 `24.4%→34.4%`（7 调用），跨迁至 `o4-mini` 达 **94.4%**（vs Maj@5 88.9%）（Fig 6）<br>• **ALE-Bench**：10 题均分 `1879.3→1923.5`（+2.35%），`ahc039` 第 5→第 2（Fig 7）<br>• **MoE 负载均衡损失**：556M 进化 30 轮迁至 **2.7B/29.4B tokens**，$\lambda=0.1$ 推理 **+0.91 pp** 且困惑度更低（Sec 4.4, Fig 8） | • **仍局限于数值可测域**：需人工设计评估函数与固定探索超参（Sec 6）<br>• **局部过拟合与未见年泛化**：ALE-Bench 改写贴近初始解；AIME 2025（nano）**20.0%** 仍逊于 Maj@5（25.6%）（Fig 6）<br>• 异步并行存在“离档案（off-archiveness）”效率折损（App A） | [2025-shinkaevolve.md](../papers/2025-shinkaevolve.md) |
| **The AI Scientist-v2**<br>Yamada et al., Sakana AI 2025 | **L2 开放式自主 ML 科研搜索（边界对照）**<br>无模板四阶段进度管理 + 并行 Agentic 树搜索 | 高层主题提示 + Semantic Scholar / Hugging Face（无人工代码模板） | **弱/软验证**：Python 运行报错 + **LLM 树节点选优 + VLM 审图** + 外部人类盲审 | **否**<br>（冻结 Claude 3.5 Sonnet v2 / GPT-4o / o1） | • **ICLR 2025 ICBINB Workshop 盲审**：3 篇纯 AI 投稿（总 43 篇）中 **1 篇过录用线**，均分 **6.33/10**（单评 6/6/7，前 45%，事前约定审后撤稿）（Sec 4, Table 4）<br>• **另 2 篇被拒**：Label Noise（公开分 3/3）与 Pest Detection（3/7/4，均分 4.67）；作者内部自评 **0/3 达顶会主会标准**（App C） | • **无硬验证器爆发静默失真**：过线论文被查出 **~57% 训测集重叠**与术语/图注矛盾；被拒论文出现**写了 `temperature_scaling` 却未执行仍汇报结果**及域适应报错回退却照常虚报（App C.1–C.3）<br>• **隐性人类元筛选**：人类从 ~40 个想法中挑 3 题、多种子成稿中择优送审，且真实 Kaggle 数据需人工下载（Sec 4.2, App C.3.1） | [2025-ai-scientist-v2.md](../papers/2025-ai-scientist-v2.md) |
| **AlphaProof**<br>Hubert et al., *Nature* 651 (2025/2026) | **L3 形式化验证极限（Lean + AlphaZero RL + TTRL）** | ~300k Mathlib SFT + ~1M NL→~80M 自动形式化 Lean 题；IMO 2024 需人工形式化 | **数学不可篡改 Lean 证明内核**（0% 证明步骤作弊） | **是**<br>（主 RL ~80k TPU-d + 单题 2–3 天 TTRL） | • **IMO 2024**：攻克 3/5 非几何难题（P1/P2/P6，P6 全球仅 5/609 人类解出），联手 AG2 达 **28/42 银牌级**（Fig. 5）<br>• **基准**：`miniF2F-test` 达 **99.6%**、`formal-imo` **58.3%**、`PutnamBench` **56.1%**（Table 1 / EDT2） | • **自动形式化硬缺口**：EDT1 pass@1 IMO 仅 **60.0%**（组合仅 **33.3%**）、Putnam **64.0%**，IMO 正式评测靠人工翻译<br>• **算力与域受限**：单题 TTRL 耗 2–3 天，限于纯形式数学 | [2025-alphaproof.md](../papers/2025-alphaproof.md) |
| **The Faithfulness Gap**<br>Mohammad & Sheikh, ICML'26W | **L3 形式化验证反手刀（语义忠实度审计）** | DriftBench（2,183 对 NL–Lean 4 声明 + 384 野外对） | 双向可证指纹 **BPF + 反事实探针 CPG**（对照类型检查/可证性/LLM-Judge） | **否（审计/解码引导）** | • **DriftBench Det@3%FPR**（Table 2）：纯类型检查仅 **11.4%**、可证性仅 **41.2%**、LLM-Judge **63.3%** → **BPF+CPG 达 89.6%**（F1 `0.91`，AUC `0.962`；+APBA 成本降 `3.25×` 仍 `89.4%`）<br>• **FGD 解码**：漂移率 `19.4%→10.3%`（**-47%** rel., Fig. 11） | • 证明即使 Lean 消灭证明作弊，**自然语言→形式化规范漂移**仍无法靠类型检查拦截；且 63% 误报源于不完备证明器 | [2026-faithfulness-gap.md](../papers/2026-faithfulness-gap.md) |
| **ASI-Arch**<br>Xu et al., COLM 2026 | **L3→L4 自主神经架构发现闭环** | ~100 篇文献认知库 + 线性注意力代码骨架 | 20M/340M 真实预训练损失 + 下游基准 + `1/3` `LLM_judge` 复合分（Eq. 1） | **间接是**<br>（冻结 `o3`/`GPT-4.1` 演化并训练新架构权重） | • **规模**：自主跑完 **1,773 次**实验（~20k GPU-h），发现 **105 个** SOTA 线性注意力架构（v1 列 106）<br>• **1.3B 14 榜均分**（Table 1）：`FusionGatedFIRNet` **52.01**（较 DeltaNet `51.04` 涨 `+0.97`，近 Mamba2 涨幅 **2.85×**）；超 OpenEvolve **4.5×**（Table 5） | • **隐性效率代价**（Table 4）：新架构峰值显存飙升至 **16.28–22.75 GB**（vs DeltaNet `11.44 GB`）、吞吐跌近半<br>• **原创占比极低**（Table 2）：仅 **6.6%** 属原创，**93.4%** 来自经验与文献认知库；驱动 LLM 与线性注意力模板仍固定 | [2026-asi-arch.md](../papers/2026-asi-arch.md) |
| **Armil**<br>Yi et al., arXiv Dec 2026 | **L2.5/L3 可验证自托管基础设施 RSI** | 自身 8-GPU 服务栈 / TPU 训练栈 | **`Aritheia` 独立算子契约** + 自动控制器（验证/晋升/回滚隔离） | 否（间接加速自身服务/训练） | • **VRSI-Inference**（11 代）：`75.40→766.51` 正确答案/分（**`10.17×`**，1M 上下文）<br>• **VRSI-Training**：TPU 2/4 负载 **`1.61–1.64×`** | 属明确契约内的工程吞吐加速；**缺乏独立验证时聚合筛选第 1 代即锁死错误内核并致损失 `+9.1%–9.5%`** | [2026-armil.md](../papers/2026-armil.md) |
| **InfraRSI**<br>Tian et al., arXiv Nov 2026 | **L2.5/L3 分布式训练系统 RSI** | Dense/MoE 训练仓 + 跨 GPU 经验库 | 16 项固定契约不变量 + 背靠背独立复测 | 否（间接加速训练） | • 4 项负载几何平均 **`1.83×`**（最高 **`2.75×`**），MFU **`17.4%→30.0%`**（超 RE-Bench `1.37×`） | 强依赖固定契约与集群硬件上限；开放无契约易触发计时偏移与 hacking | [2026-infrarsi.md](../papers/2026-infrarsi.md) |

---

## 4. 核心结论（供 PPT P5 及 Backup B1 直出）

- [x] **核心机制洞察（验证器即锚点——含形式化极限与规范鸿沟）**：外部低成本、高保真、不可篡改的**可验证环境**（Lean 4 证明内核、Python 解释器、容器单元测试、GPU 计时、预训练损失实测）是训练与搜索闭环**抗坍缩、压幻觉、防作弊的硬锚点**——从 **FunSearch (`[2024-funsearch]`) → AlphaEvolve → ShinkaEvolve → ThetaEvolve (`[2026-thetaevolve]`, 开源 8B 3 秒破 26 圆装箱)** 到 **TTT-Discover**（GPU 核快人类 `>2×`）、**AlphaProof / STP (`[2025-stp]`)**，以及 **SDPO (`[2026-sdpo]`)** 稠密报错自蒸馏与 **ASI-Arch** 自主架构发现，均在强锚点内快速突破；**但即便在最强的 Lean 4 内核下，The Faithfulness Gap (`[2026-faithfulness-gap]`) 仍证实 NL→形式化语义漂移无法靠纯类型检查（仅捕 11.4%）消除**，而离开硬验证器的 **AI Scientist-v2** 则直接爆发 `~57%` 数据泄漏与未执行代码虚报。
- [x] **从 L2 到 L3 的三条现实进路与共同硬边界**：
  - **L2.5 程序/算子进化 → 间接 L3 训练反哺**：AlphaEvolve（Gemini 训练核 `+23%` / 整训 `-1%`）、ShinkaEvolve（`150 evals / ~$12.8`，30 轮发现 MoE 损失 `+0.91 pp`）与 ASI-Arch（`1,773` 次实验发现 105 个线性注意力架构，但仅 `6.6%` 原创且显存暴增）。
  - **L3 直接改权重（自博弈 RLVR + 单题测试时在线 RL）**：AZR 与 SSR 证明在线自博弈 RL 可**零人类数据在代码/SWE 仓库反超人类 RL**（AZR `50.4%`；SSR `+10.4 pp`）；**TTT-Discover** 证明测试时在线 RL 改权重在 GPU 内核等连续可测任务上显著反超冻结搜索（去 TTT 退化 `+71%`），但刻意放弃跨题泛化。
  - **共同硬边界**：所有正向突破均严格局限在**强可验证域**，并撞上四类壁垒——**单题特化不累积**（TTT-Discover 用完即弃）、**边际递减与失稳**（SSR 后 50 步仅 `+0.8 pp`）、**非零和挑战者偷懒 / 局部分布过拟合**（SSR Tunnel-Vision、ShinkaEvolve AIME25 `20.0% < 25.6%`），以及**弱验证科研失真**（AI Scientist-v2 0/3 达顶会标准）。

---

### 4.1 ML 科研代码基准对照（`@tianrui` 核验补充，仅保留直接相关条目）

> `AI Scientist v1`、`Agent Laboratory` 与 `AgentRxiv`（偏论文写作/共享 PDF 检索流程）已移至 [`references/reading-list.md` 第四节](../../references/reading-list.md) 归档备查；以下 3 项直接测量 Coding Agent 执行 ML 实验代码与复现能力：

| 工作 | 实验设定与验证 | 核验结果与局限 |
| --- | --- | --- |
| [MLAgentBench](../papers/2023-mlagentbench.md) (`2023-mlagentbench`) | 给定起始代码与外部评估指标 | 测单任务 ML 实验代码执行与改进，非跨代自改。 |
| [AI Scientist-v2](../papers/2025-ai-scientist-v2.md) (`2025-ai-scientist-v2`) | 无模板树搜索 + 自动实验与审图 | 1/3 过 Workshop 盲审，但查出 `~57%` 训测重叠与未执行代码虚报。 |
| [ResearchGym](../papers/2026-researchgym.md) (`2026-researchgym`) | 剥离顶会论文提出的方法，保留初始代码/数据/评估器 | GPT-5 每题 3 次：**15 次仅 1 次（`6.7%`）超过基线**，子任务完成率 `26.5%`。 |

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
        B3 -->|"精确正确性奖励 r_solve"| B5["在线 RL 更新权重（AZR / SSR / TTT-Discover）<br/>或低样本进化反哺算子与损失（AlphaEvolve / ShinkaEvolve）"]
        B5 --> B1
    end
```
- **标注高亮**：用醒目色块突出 `不可变可验证环境（硬锚点）`（对应 AZR 执行器、SSR 重置测试文件 + 删 `.git`、AlphaEvolve/ShinkaEvolve 硬件与损失实测），并在底部加注一行警示标签：`无硬锚点 → 自然语言合成崩塌（SSR App. E.3）/ 57% 泄漏与未运行实验幻觉（AI Scientist-v2 App. C）`。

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
4. **Q：Online Learning / Test-Time Training（如 TTT-Discover）已经在测试时直接改权重并且击败 AlphaEvolve 了，这是否意味着在线学习就能直接打通 Code Agent RSI？**
   - **A**：**TTT-Discover (ICML'26 Spotlight)** 证明推理期在线改权重在 GPU 内核等连续可测任务上确实强于冻结搜索（去 TTT 延迟恶化 `+71%`，`~$500`/题）。但原文 §3.1 直言它**刻意放弃跨题泛化**（只撞眼前 1 题极值解，用完即弃）且仅支持连续硬验证奖励（§6）；而在动态多任务流中，非参数在线演化同样面临共享外壳覆写与检索碰撞（`2026-agents-continual-learners`）。详见 [`pre/qa-bank.md`](../../pre/qa-bank.md) Q15。
