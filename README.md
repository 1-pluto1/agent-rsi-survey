# 通用人工智能小组作业：Agent 递归自我改进（RSI）调研

**选题**：**让 Agent 自己写代码、自己改进自己，能否形成递归自我改进？**  
**课程**：中山大学《通用人工智能》（2026 秋）小组汇报  
**形式**：**8 分钟 PPT 展示 + 7 分钟 Q&A**（汇报日期：`12.18` / `12.25`）

> 这个仓库是我们小组的共用文档库：大家先把调研内容按模板填进来，后面直接让 Agent 读取仓库里的内容直出 PPT，最后一起顺一遍演讲稿和 Q&A。

---

## 我们怎么配合？（三步走）

1. **一起做调研（Survey）**  
   每人认领 1 个模块，找代表性论文写精读笔记，放进 `survey/`；顺手把好看的论文原图截到 `assets/figures/`，把 BibTeX 贴进 `references/papers.bib`。
2. **Agent 直出 PPT**  
   等大家调研填得差不多了，统一在 `ppt/storyboard.md` 敲定 12 页大纲，直接让 Agent 按 `AGENTS.md` 的规则读仓库出初版 PPT，省掉手搓排版的时间，大家只需核对内容和微调版面。
3. **准备 Pre & Q&A**  
   课堂汇报只有 **8 分钟**（展示占 15%，PPT 内容占 25%），但 **7 分钟问答占整整 40%**！所以我们专门留了 `pre/qa-bank.md`，调研时看到容易被老师问倒的点，顺手记进去。

---

## 5 个调研模块 & 分工认领

点开对应文件夹能看到具体的调研问题和对比表，大家可以直接挑感兴趣的认领：

| 模块 | 大概讲什么（人话版） | 文件夹 | 负责人 | 状态 |
| :--- | :--- | :--- | :---: | :---: |
| **1. 破题与分层** | 什么才算“真·递归自我改进”？把“改 Prompt / 改代码 / 改训练权重 / 改算法”分清楚 | [`survey/01-framing/`](survey/01-framing/) | `@TBD` | 待认领 |
| **2. 改代码与工作流** | 模型参数不动，只让 Agent 自己改代码、搭工作流、造工具（如 ADAS / AFlow / Gödel Agent / DGM）能强到什么程度？ | [`survey/02-scaffold-self-mod/`](survey/02-scaffold-self-mod/) | `@TBD` | 待认领 |
| **3. 改训练与验证闭环** | 加上编译器/单测/沙箱验证器，让它自己出题、自己练、甚至改训练代码（如 Self-Play / Absolute Zero / AlphaEvolve 等） | [`survey/03-training-and-search/`](survey/03-training-and-search/) | `@TBD` | 待认领 |
| **4. 瓶颈与反方证据** | 为什么现在还没看到“指数起飞”？验证器上限、刷榜作弊（Reward Hacking）、模型坍缩、过拟合评测集 | [`survey/04-bottlenecks-and-critique/`](survey/04-bottlenecks-and-critique/) | `@TBD` | 待认领 |
| **5. 安全、评测与小组观点** | Agent 自己改代码会不会钻漏洞/失控？怎么评测？以及**我们组最终站什么立场** | [`survey/05-safety-and-thesis/`](survey/05-safety-and-thesis/) | `@TBD` | 待认领 |
| **统筹 & 直出 PPT** | 控节奏、审合并、跑 Agent 生成 PPT | [`ppt/`](ppt/) | `@1-pluto1` | 进行中 |

---

## 组员怎么提交内容？（不用会 Git 也能交）

- **最省事的做法**：在微信群里发一下你的 GitHub 账号，我把你拉进 Collaborator；之后直接在浏览器里点进对应目录，点右上角 `Add file` 就能新建或修改 Markdown。
- **单篇论文笔记**：照着 [`survey/_templates/paper-note.md`](survey/_templates/paper-note.md) 复制一份，放到 [`survey/papers/`](survey/papers/) 下，命名成 `2025-论文简称.md`（1 篇论文 1 个文件，大家同时传完全不会撞车）。
- **详细提交说明**：见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

> ⚠️ **两条底线（很重要）**：
> 1. **必须核对原文**：可以用 AI 帮着找论文、看大意，但**标题、作者、年份和实验数字一定要自己翻原文核对**，别把 AI 编的数字写进去。核对完把笔记最上面的 `verified: false` 改成 `verified: true`，后面出 PPT 的 Agent 只会用核验过的内容。
> 2. **多写结论和数字，少堆大段字**：笔记尽量简明扼要，方便后面直接变成 PPT 里的图表和要点。

---

## 目录速览

```text
├── survey/
│   ├── _templates/      # 论文笔记模板 & 模块汇总模板
│   ├── 01-framing/ ... 05-safety-and-thesis/  # 5 个分工模块
│   └── papers/          # 大家写的单篇论文精读（一人一篇防冲突）
├── references/          # reading-list.md（认领表）+ papers.bib（参考文献）
├── assets/figures/      # 论文好图 / 自绘结构图（放这就能直接上 PPT）
├── ppt/                 # storyboard.md（12页大纲）+ slides/（Agent 生成的 PPT）
├── pre/                 # script.md（8分钟口播控时）+ qa-bank.md（7分钟高频问答）
└── AGENTS.md            # 给 PPT 生成 Agent 看的规则（人工不用管）
```
