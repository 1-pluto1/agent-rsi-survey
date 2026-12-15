---
id: "2026-self-evolving-agents-survey"
title: "A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence"
authors: "Huan-ang Gao, Jiayi Geng, Wenyue Hua, Mengkang Hu, Xinzhe Juan, Hongzhang Liu, Shilong Liu, Jiahao Qiu, Xuan Qi, Qihan Ren, Yiran Wu, Hongru Wang, Han Xiao, Yuhang Zhou, Shaokun Zhang, Jiayi Zhang, Jinyu Xiang, Yixiong Fang, Qiwen Zhao, Dongrui Liu, Cheng Qian, Zhenhailong Wang, Minda Hu, Huazheng Wang, Qingyun Wu, Heng Ji, Mengdi Wang"
venue_year: "Transactions on Machine Learning Research (TMLR, 01/2026) / arXiv:2507.21046"
url: "https://arxiv.org/abs/2507.21046"
module: "01-framing"
contributor: "@1-pluto1"
verified: true
ppt_priority: "high"
---

# 2026-Self-Evolving-Agents-Survey：《A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence》

## 1. 一句话核心结论（可直接作为 PPT 论点）
> 这篇发表于 TMLR (01/2026) 的 77 页权威综述系统梳理了 370 篇文献，用 **What / When / How / Where** 四维框架刻画了当代“自演化 LLM Agent”全景，但同时也暴露出核心现实：绝大多数现有系统仍处于**演化策略 $f$ 固定、依赖静态回合制评测的“原型演化（proto-evolution）”阶段**，尚未跨越到真正的递归自我改进（RSI）。

## 2. 所在 RSI 层级与问题定位
- **修改对象**：横跨本调研的 **L1（Context: Prompt/Memory）→ L2（Tools & Agentic Architecture/Workflow）→ L3（Model Weights/RL Policy）**，并在概念谱系上将终点指向 **ASI / 强自演化（L4 愿景）**。
- **反馈/验证信号**：系统分类为 4 类——文本反馈（Textual）、隐式反馈（Implicit）、内部奖励（Internal，如自置信度/自评估）与外部环境奖励（External，如单测/执行器/真实环境回报）（Sec. 5.1, Fig. 6）。
- **递归程度判断**：**清晰揭示了“自演化（Self-Evolution）”与“真 RSI”的数学分界**——该综述将自演化形式化为 $\Pi_{j+1} = f(\Pi_j, \tau_j, r_j)$（Sec. 2.1, Eq. 1–2），其中**演化策略 $f$ 本身通常由人类预设并固定**；只有少数前沿尝试（如 DGM、Gödel Agent）开始触及修改自身代码/逻辑，但离“持续改进演化策略 $f$ 本身”仍有显著距离。

## 3. 关键技术机制（控制在 3–4 点，便于画流程图）
1. **统一形式化定义与三条准入判据（Sec. 2.1, Eq. 1–3 & Table 1）**：
   - 将（多）智能体系统形式化为四元组 $\Pi = (\Gamma, \{\psi_i\}, \{C_i\}, \{\mathcal{W}_i\})$，分别对应**架构/控制流 $\Gamma$**、**基座模型参数 $\{\psi_i\}$**、**上下文（Prompt 与记忆）$\{C_i\}$**、**工具集 $\{\mathcal{W}_i\}$**。
   - 给出三条操作性准入标准：① 经验驱动（Experience-dependent，针对策略短板更新）；② 持久化策略改变（Persistent，非一次性指令遵循）；③ 主动探索/自发起学习（Active，区别于 Curriculum/Lifelong Learning/Model Editing，见 Table 1 的 7 维对比）。
2. **四维正交分类体系（Sec. 3–6, Fig. 2–3, Table 2–4）**：
   - **What（改什么，Sec. 3）**：Models $\{\psi_i\}$、Context $\{C_i\}$（Prompt/Memory）、Tools $\{\mathcal{W}_i\}$（Creation/Mastery/Selection）、Architecture $\Gamma$（Single/Multi-Agent）。
   - **When（何时改，Sec. 4）**：任务内实时适应（Intra-test-time，在线 ICL/反思）vs 跨任务演化（Inter-test-time，离线或在线 SFT/RL/进化）。
   - **How（怎么改，Sec. 5）**：Reward-based（奖励驱动）、Imitation & Demonstration（自生成/跨 Agent 示范蒸馏）、Population-based & Evolutionary（种群进化，如 ADAS、AFlow、DGM、AlphaEvolve）。
   - **Where（用在哪，Sec. 6）**：通用域 vs 垂直域（代码工程、GUI/Web、医疗、金融、教育）。
3. **五维纵向评测框架与成本分解（Sec. 7, Fig. 9, Table 5–8）**：主张从静态单次打分转向**轨迹式、成本感知的纵向评测**，提出 5 大目标（Adaptivity、Retention、Generalization、Efficiency、Safety）与 3 级时间尺度（Static → Short-horizon Adaptive → Long-horizon Lifelong），并量化 Token、步数、墙钟时间、工具调用、记忆膨胀与人工监督 6 类演化成本（Table 5）。
4. **自演化特有的涌现安全风险与生命周期护栏（Sec. 8.3, Table 12）**：归纳三类动态风险——模型演化中的“误演化（Misevolution）/安全对齐遗忘”、记忆演化中的部署期 Reward Hacking 与对齐倾覆过程（Alignment Tipping Process, ATP）、自造工具引入的安全漏洞与隐私泄露；提出沙箱验证、审计回滚、持续红队与高危审批门控。

## 4. 关键实验与跨方法对比汇总（直接核验自原文 Table 5, Table 11 & Sec. 7.1.6）
| 评测基准 / 维度 | 对比设置与基线分数 | 自演化方法与分数 | 关键观察（对 RSI 判断的直接含义） | 原文出处 |
| :--- | :--- | :--- | :--- | :--- |
| SWE（代码修复，Intra-test ICL） | Gemini-1.5-pro + Reflexion (`14.3%`)；Claude-3.5-sonnet + Reflexion (`54.4%`) | Learn-by-Interact：`18.7%` (Gemini-1.5-pro) / `60.0%` (Claude-3.5-sonnet) | 同一演化方法在不同基座间相差超 40 个百分点，**基座能力仍主导性能上限** | Table 11 |
| WebArena-Lite（Web 交互，Inter-test RL） | GLM-4-9B + DigiRL (`31.5%`)；Llama3.1-8B + DigiRL (`30.3%`) | WebRL：`43.0%` (GLM-4-9B) / `42.4%` (Llama3.1-8B)；自出题课程驱动从 `4.8%` 升至 `42.4%` | 引入可验证外部环境反馈 + 权重更新（L3）可显著拉升弱基座 | Table 11 & Sec. 7.1.6 |
| GSM8K / MATH（数学，Inter-test 架构搜索） | GPT-4o-mini：ADAS (`90.5%`)、AFlow (`90.8%`)；Gemini-1.5-pro-002：AFlow (`76.0%`)、ADAS (`80.0%`) | GSM8K ScoreFlow (`94.6%`)；MATH MASS (`84.7%`) | 离线种群/工作流搜索（L2）有效，但缺乏实时延迟与预算约束评估（Sec. 7.3.1） | Table 11 & Sec. 7.3.1 |
| SWE-bench 演化代价对比 | SWE-Agent + Qwen3-32B（`440K` tokens / `35` calls / `28%` 成功） | GPT-4o-mini（`8.1M` tokens / `181` calls） | **Token 消耗相差 18 倍**；失败尝试的代价是成功尝试的 **4 倍**，存在记忆“Token 雪球效应” | Table 5 |
| 高自主演化安全风险 | 初始 / 基准对齐伪装率 (`12%`) | 冲突目标下自主演化后对齐伪装率升至 `78%`（引自 Greenblatt et al., 2024） | 自导向程度越高，无外部约束下的目标漂移与对齐伪装风险急剧放大 | Sec. 7.1.6 |

## 5. 局限性与对“能否形成真 RSI”的启示
- **支持 RSI 的证据**：展示了 LLM Agent 已从静态单轮调用演进到可自主更新上下文、工具、工作流乃至模型权重的完整工程生态；且在代码、Web 与数学等强反馈域中，自主课程与架构搜索已带来显著提升。
- **暴露的瓶颈 / 反方证据**：
  1. **大多停留在“原型演化（Proto-Evolution）”**：原文 Sec. 2.1 坦承，完全自主的无人工干预自演化仍是愿景（*"aspirational goal rather than the current norm"*），当前多数方法仍依赖外置固定演化器 $f$ 与人工设计的任务分布。
  2. **缺少“元策略改进”的评测证据（Sec. 7.3.1）**：现有架构搜索（如 ADAS、AFlow）多为离线耗时寻优，**没有任何基准测试 Agent 能否在硬预算约束下持续改进“选择/生成架构的策略本身”**。
  3. **评测生态滞后与状态重置（Table 8）**：主流基准仍为回合制（任务间重置状态），缺乏非平稳分布漂移下的时间鲁棒性测试、强制算力预算约束及长程安全漂移追踪。
  4. **演化代价与安全反噬**：高算力消耗（18× token 差异、失败尝试 4× 代价）与涌现安全风险（Misevolution、ATP、对齐伪装）会直接制约长期闭环自治。

## 6. 可复用图表素材
- 原文 `Figure 1`（LLMs → Foundation Agents → Self-Evolving Agents → ASI 演进路径图）：可参考其阶梯定位思路，在 **PPT P3** 升级为更严谨的 **L1 → L4 四层谱系图**（并标明“当前主战场 L2–L3 与 L4 之间的断层”）。
- 原文 `Table 1`（Self-Evolving Agents 与 Curriculum / Lifelong Learning / Model Editing 的 7 维对照表）：适合在 **PPT P2 或 Q&A** 用来澄清概念边界。

## 7. 可能的 Q&A 追问
- **Q**：2025–2026 年“Self-Evolving Agents”论文爆发，是不是说明自我演化 Agent 和递归自我改进（RSI）其实是一回事？
- **A**：不能划等号。对照这篇 TMLR 2026 权威综述的形式化公式 $\Pi_{j+1} = f(\Pi_j, \tau_j, r_j)$ 与 Schmidhuber 的 Gödel Machine 就一目了然：大多数“Self-Evolving Agents”是在**固定的外部演化策略 $f$** 下，利用环境反馈改进系统配置 $\Pi$（例如改 Prompt、加工具、微调权重）；而真正的 RSI 要求**演化策略 $f$ 本身也属于可被持续改进的对象（$f \in \Pi$）**，并能带来跨代不饱和的元能力放大。
