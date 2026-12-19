# 通用人工智能小组作业：Agent 递归自我改进（RSI）调研

**选题**：**让 Agent 自己写代码、自己改进自己，能否形成递归自我改进？**  
**课程**：中山大学《通用人工智能》（2026 秋）小组汇报  
**形式**：**8 分钟 PPT 展示 + 7 分钟 Q&A**（汇报日期：`12.18` / `12.25`）

> 这个仓库是我们小组的共用文档库：大家先把调研内容按模板核验填进来，后面直接让 Agent 读取仓库里的内容直出 PPT，最后一起顺一遍演讲稿和 Q&A。

> 🚀 **当前进度速报**：已完成 **Code Agent RSI 专题精炼与进度对齐**！全部调研严格聚焦**「让 Agent 自己写代码、自己改进自己，能否形成 RSI？」**：主线收录 **40 篇核心精读 + 10 项并行补充主线笔记（`@tianrui`）+ 26 篇支撑/对手反击/前沿与基准更新文献（共 76 条活跃主线引用，横跨 1965–2026.11）**；另 **16 项**非 Code Agent RSI 背景文献（11 篇单篇笔记 + 5 条 BibTeX）已标 `archive` 归档备查、不再进入报告与 PPT。推荐先读 **[`survey/REPORT.md`](survey/REPORT.md)**，再看 [`references/reading-list.md`](references/reading-list.md)、**12+3 页编译级分镜**（[`ppt/storyboard.md`](ppt/storyboard.md)）和 **19 题 Q&A 弹药库**（[`pre/qa-bank.md`](pre/qa-bank.md)）。  
> **接下来欢迎各位组员**：① 认领对应模块**抽查/校对**笔记和分镜；② 如要补高清论文原图，直接放进 `assets/figures/`；③ 大纲确认无异议后，即可直接让 Agent 按 [`AGENTS.md`](AGENTS.md) 直出初版 8 分钟 PPT 与完整口播稿！

---

## 我们怎么配合？（三步走）

1. **做调研 & 交叉校对（Survey）**  
   5 大模块已按 **Code Agent RSI** 收束精炼：**40 篇核心 + 10 项并行补充 + 26 篇仅 BibTeX 支撑 = 76 条活跃主线文献**（另有 16 项偏题文献归档备查，全库 92 条 BibTeX 均已核验）。欢迎组员认领复核、补充论文原图至 `assets/figures/`。
2. **Agent 直出 PPT**  
   [`ppt/storyboard.md`](ppt/storyboard.md) 的 12 页正文 + 3 页 Backup 规格已全部填实（含核验数据、图表规格与出处）。大家审定微调后，直接让 Agent 按 [`AGENTS.md`](AGENTS.md) 规则读仓库出初版 PPT，省掉手搓排版的时间，大家只需核对版面与讲者衔接。
3. **准备 Pre & Q&A**  
   课堂汇报只有 **8 分钟**（展示占 15%，PPT 内容占 25%），但 **7 分钟问答占整整 40%**！[`pre/qa-bank.md`](pre/qa-bank.md) 已整理好 **19 道**聚焦 Code Agent RSI 的高频追问（含 Hyperagents、HGM/GEA、METR TH1.0/TH1.1 vs 开源开发者 RCT、SWE-bench 复审、Lean 4 规范鸿沟与不可能性定理、SCoRe/ProRL 反击、Online Learning 边界与开源安全治理）与三步应答弹药，欢迎认领主答模块。

---

## 5 个调研模块 & 当前状态（主线 40 核心 + 10 并行补充 + 26 仅 BibTeX 支撑 = 76 条；另有 16 项归档备查）

点开对应文件夹能看到完整综述、对比表、PPT 视觉方案与 Q&A 弹药，欢迎大家认领**校对 / 现场主讲**：

| 模块 | 大概讲什么（聚焦 Code Agent RSI） | 文件夹 | 负责人 / 并行贡献 | 状态 |
| :--- | :--- | :--- | :---: | :---: |
| **1. 破题与分层** | 什么算“真·Code Agent RSI”？$f$ 固定 vs $f\in\Pi$、四级验证层级（1,250 篇综述）、**Lean 4 自改门控不可能性定理**、L1 编码/审计对照与 L1→L4 边界（**5 核心 + 3 补充**） | [`survey/01-framing/`](survey/01-framing/) | `@1-pluto1` / `@tianrui` | 已核验精炼（待复核） |
| **2. 改代码与工作流** | 权重冻结时，Agent 自己改代码/工作流/Meta Agent（STOP / ADAS / AFlow / Gödel / SICA / DGM / **HGM** / **GEA** / Hyperagents，**9 篇核心**）能强到什么程度？ | [`survey/02-scaffold-self-mod/`](survey/02-scaffold-self-mod/) | `@1-pluto1` | 已核验精炼（待复核） |
| **3. 可验证闭环与代码进化** | 执行器/Docker 单测/Lean 4 证明内核/GPU 计时/预训练损失锚定的自博弈与进化（AZR / SSR / **TTT-Discover** / AlphaEvolve / ShinkaEvolve / **AlphaProof + 规范鸿沟** / **ASI-Arch** / AI Scientist-v2，**9 核心 + 2 补充**） | [`survey/03-training-and-search/`](survey/03-training-and-search/) | `@1-pluto1` / `@tianrui` | 已核验精炼（待复核） |
| **4. 瓶颈与反方证据** | 为什么尚未“指数起飞”？无裁判自纠失效、模型坍缩、RLVR `pass@k` 锁死 + **Spurious Rewards**、**ImpossibleBench**、**零黑客错向演化**、**Terminal-Bench 2 技能污染**与**非参数在线流遗忘**（**9 篇核心**） | [`survey/04-bottlenecks-and-critique/`](survey/04-bottlenecks-and-critique/) | `@1-pluto1` | 已核验精炼（待复核） |
| **5. 评测口径、安全与立场** | AI R&D 与真实工程对照（RE-Bench / METR TH1.0 & TH1.1 / **开发者 +19% 减速 RCT** / PaperBench / MLE-bench / MLR-Bench / SelfImprove-Bench / **SWE-bench 系列与 2026 官方复审**）、**AI Control + Emergent Misalignment (*Nature*'26)** 与**小组可证伪立场**（**8 核心 + 5 补充**） | [`survey/05-safety-and-thesis/`](survey/05-safety-and-thesis/) | `@1-pluto1` / `@tianrui` | 已核验精炼（待复核） |
| **统筹 & 直出 PPT** | 控节奏、审合并、基于 `storyboard.md` 跑 Agent 直出初版 PPT 与口播稿 | [`ppt/`](ppt/) | `@1-pluto1` | 总报告、12+3 分镜与 19 题 Q&A 已对齐，待出 PPT |

---

## 组员怎么审阅或补充内容？（不用会 Git 也能交）

- **最省事的做法**：在微信群里发一下你的 GitHub 账号，我把你拉进 Collaborator；之后直接在浏览器里点进对应目录，点右上角 `Edit`（校对）或 `Add file`（新增）即可修改 Markdown。
- **补充单篇论文笔记**：照着 [`survey/_templates/paper-note.md`](survey/_templates/paper-note.md) 复制一份，放到 [`survey/papers/`](survey/papers/) 下，命名成 `2026-论文简称.md`（1 篇论文 1 个文件，多人同时传完全不会撞车）；完整索引见 [`survey/papers/README.md`](survey/papers/README.md)。
- **详细提交说明**：见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

> ⚠️ **两条底线（很重要）**：
> 1. **必须核对原文**：可以用 AI 帮着找论文、看大意，但**标题、作者、年份和实验数字一定要自己翻原文核对**，别把 AI 编的数字写进去。核对完把笔记最上面的 `verified: false` 改成 `verified: true`，后面出 PPT 的 Agent 只会用核验过的内容。
> 2. **多写结论和数字，少堆大段字**：笔记尽量简明扼要，方便后面直接变成 PPT 里的图表和要点。

---

## 目录速览

```text
├── survey/
│   ├── REPORT.md        # 端到端调研总报告（推荐先看这一篇！）
│   ├── _templates/      # 论文笔记模板 & 模块汇总模板
│   ├── 01-framing/ ... 05-safety-and-thesis/  # 5 个模块综述（均已 VERIFIED）
│   └── papers/          # 61 篇已核验单篇笔记（50 篇主线活跃 + 11 篇 archive 备查）+ 总索引 README.md
├── references/          # reading-list.md（76 主线 + 16 归档 = 92 项台账）+ papers.bib（92 条统一 BibTeX）
├── assets/figures/      # 论文好图 / 自绘结构图（放这就能直接上 PPT）
├── ppt/                 # storyboard.md（12+3 页五段逻辑分镜）+ slides/（待直出 PPT）
├── pre/                 # script.md（8 分钟口播控时）+ qa-bank.md（19 题高频 Q&A 弹药库）
└── AGENTS.md            # 给 PPT 生成 Agent 看的规则（人工不用管）
```
