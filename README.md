# Agent Recursive Self-Improvement (RSI) Survey

> **课题**：**让 Agent 自己写代码、自己改进自己，能否形成递归自我改进？**
>
> **课程**：中山大学《通用人工智能》（2026 秋）小组报告
> **汇报形式**：8 分钟 PPT 展示 + 7 分钟 Q&A（报告时间：`2026.12.18` / `2026.12.25`）

本仓库是小组作业的 **Single Source of Truth（唯一事实来源）**，围绕 **「调研（Survey）→ Agent 直出 PPT → 现场 Pre & Q&A」** 三阶段流水线组织，确保 6–7 人并行调研无冲突，并且结构化内容可直接交给 Agent 编译成高质量学术 PPT 与演讲稿。

---

## 三阶段工作流

```text
Stage 1: Survey（协作调研）          Stage 2: Agent 直出 PPT          Stage 3: Pre & Q&A
──────────────────────────        ──────────────────────────        ──────────────────────────
1. 认领模块 & 候选论文              1. 核对 references/ & verified    1. 联排 8 分钟口播（pre/script.md）
2. 写 survey/papers/*.md            2. 定稿 ppt/storyboard.md         2. 演练 7 分钟高难追问
3. 汇总各模块 README.md             3. 让 Agent 按 AGENTS.md 直出     3. 结合文献证据打磨 pre/qa-bank.md
4. 存关键图到 assets/figures/       4. 人工核查数据、引用与版面
```

---

## 评分拆解与仓库设计映射

| 评分维度 | 权重 | 仓库对应交付 |
| :--- | :---: | :--- |
| 主题的前沿性与重要性 | **20%** | `survey/01-framing/`、`ppt/storyboard.md` |
| PPT 内容与质量（机制、证据、逻辑、图表） | **25%** | `survey/02`–`05`、`survey/papers/`、`assets/figures/`、`ppt/` |
| 报告表达（8 分钟节奏与理解深度） | **15%** | `pre/script.md` |
| 问题回答的逻辑性 | **20%** | `pre/qa-bank.md` |
| 问题回答的完整性与深度 | **20%** | `pre/qa-bank.md` + `survey/04-bottlenecks-and-critique/` |

> **关键提醒**：Q&A 合计占 **40%**，PPT 内容占 **25%**；且课程明确要求**所有引用文献必须真实、准确，AI 辅助生成的内容须人工核实**。因此本仓库所有论文笔记均设 `verified` 核验字段。

---

## 仓库目录结构

```text
.
├── README.md                        # 本文件：项目总览、分工看板与进度
├── CONTRIBUTING.md                  # 组员协作与提交指南（支持 GitHub 网页直接提交）
├── AGENTS.md                        # 下游 PPT 生成 Agent 的读取规范与硬性约束
├── survey/                          # 【Stage 1】协作调研区
│   ├── _templates/                  # 论文精读 & 模块汇总模板
│   ├── 01-framing/                  # 模块 1：问题定义、RSI 分层与判别标准
│   ├── 02-scaffold-self-mod/        # 模块 2：代码/工具/工作流层自我修改
│   ├── 03-training-and-search/      # 模块 3：训练闭环、自我博弈与验证器驱动进化
│   ├── 04-bottlenecks-and-critique/ # 模块 4：核心瓶颈、收敛天花板与反方证据
│   ├── 05-safety-and-thesis/        # 模块 5：安全性、评测指标与小组核心观点
│   └── papers/                      # 单篇论文结构化笔记（1 篇 1 文件防冲突）
├── references/                      # 统一参考文献与核验台账
│   ├── reading-list.md              # 候选论文认领与核验进度表
│   └── papers.bib                   # 核验后的标准 BibTeX
├── assets/figures/                  # PPT 可直接引用的高清原图 / 自绘机制图
├── ppt/                             # 【Stage 2】Agent 直出 PPT 区
│   ├── storyboard.md                # 8 分钟（12 页）逐页分镜与素材索引
│   └── slides/                      # Agent 生成的 PPT 源码与导出成品
└── pre/                             # 【Stage 3】汇报与答辩区
    ├── script.md                    # 8 分钟逐页口播稿与时间节点
    └── qa-bank.md                   # 7 分钟高频追问与深度应答库
```

---

## 小组分工看板（待认领）

> 组员可直接编辑本表格提 PR 认领模块，或在 GitHub Issues 中认领。

| 角色 / 模块 | 对应目录 | 负责人 | 调研状态 | 汇报 / Q&A 分工 |
| :--- | :--- | :---: | :---: | :--- |
| 模块 1：问题定义与 RSI 分层框架 | `survey/01-framing/` | `@TBD` | `TODO` | 开场破题 & 定义类 Q&A |
| 模块 2：代码 / 工作流层自我改进 | `survey/02-scaffold-self-mod/` | `@TBD` | `TODO` | 机制展示 & 架构类 Q&A |
| 模块 3：训练闭环与验证器驱动进化 | `survey/03-training-and-search/` | `@TBD` | `TODO` | 实验证据 & 算法类 Q&A |
| 模块 4：核心瓶颈与反方证据 | `survey/04-bottlenecks-and-critique/` | `@TBD` | `TODO` | 批判分析 & 质疑类 Q&A |
| 模块 5：安全可控、评测与小组观点 | `survey/05-safety-and-thesis/` | `@TBD` | `TODO` | 观点收束 & 前沿类 Q&A |
| 统筹 & Agent 直出 PPT 编排 | `ppt/`、`AGENTS.md` | `@1-pluto1` | `IN PROGRESS` | 控时与全局兜底 |
| 文献核验 & Q&A 统稿 | `references/`、`pre/` | `@TBD` | `TODO` | 事实核验与答辩补位 |

---

## 快速上手

- **组员提交调研**：请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)（3 分钟上手，支持纯网页提交，无需本地配 Git）。
- **让 Agent 直出 PPT**：当 `survey/` 各模块与 `ppt/storyboard.md` 就绪后，直接让 Agent 阅读根目录的 [AGENTS.md](AGENTS.md) 并生成 `ppt/slides/`。
