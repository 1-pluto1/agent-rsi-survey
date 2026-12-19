# 通用人工智能小组作业：Agent 递归自我改进（RSI）调研

**选题**：**让 Agent 自己写代码、自己改进自己，能否形成递归自我改进？**  
**课程**：中山大学《通用人工智能》（2026 秋）小组汇报  
**形式**：**8 分钟 PPT 展示 + 7 分钟 Q&A**（汇报日期：`12.18` / `12.25`）

> 这个仓库是我们小组的共用文档库：大家先把调研内容按模板核验填进来，后面直接让 Agent 读取仓库里的内容直出 PPT，最后一起顺一遍演讲稿和 Q&A。

> 🚀 **当前进度速报**：**5 大模块四轮深度调研（含对抗审校、Online Learning / TTT 专项、P0 事实/TH1.1 校准、Wave-4 Swarm 多路深读补强与 `@tianrui` 17 项并行补充调研）+ 统稿总报告已全部完成（44 篇核心精读 + 17 项并行补充独立笔记 + 31 篇仅 BibTeX 支撑/对手反击/前沿与基准更新文献，共 92 条核验 BibTeX，横跨 1965–2026.11）**！推荐组员先直接通读一篇搞定的总调研报告 **[`survey/REPORT.md`](survey/REPORT.md)**，再按需查阅 [`references/reading-list.md`](references/reading-list.md)、逻辑重排后的 **12+3 页 PPT 编译级分镜**（[`ppt/storyboard.md`](ppt/storyboard.md)）和 **19 题 7 分钟 Q&A 弹药库**（[`pre/qa-bank.md`](pre/qa-bank.md)，覆盖 Online Learning、Lean 4 形式化验证与规范鸿沟、可计算性不可能性定理、METR TH1.1 vs 真实开发者 RCT 与开源安全治理）。  
> **接下来欢迎各位组员**：① 挑自己感兴趣的模块**抽查/校对**笔记和分镜观点；② 如发现更亮眼的 2026 新论文或高清原图，直接按模板**补充**进 `survey/papers/` 或 `assets/figures/`；③ 大家确认大纲无异议后，即可直接让 Agent 按 [`AGENTS.md`](AGENTS.md) 直出初版 8 分钟 PPT 与口播稿！

---

## 我们怎么配合？（三步走）

1. **做调研 & 交叉校对（Survey）**  
   5 大模块 **44 篇核心精读 + 17 项并行补充笔记 + 31 篇支撑/对手/前沿与基准更新文献**已完成并全部核验；欢迎组员认领对应模块的**复核、观点打磨或论文补充**，把好用的论文原图放到 `assets/figures/`，新增文献同步登记到 `references/papers.bib` 和 `references/reading-list.md`。
2. **Agent 直出 PPT**  
   [`ppt/storyboard.md`](ppt/storyboard.md) 的 12 页正文 + 3 页 Backup 规格已全部填实（含核验数据、图表规格与出处）。大家审定微调后，直接让 Agent 按 [`AGENTS.md`](AGENTS.md) 规则读仓库出初版 PPT，省掉手搓排版的时间，大家只需核对版面与讲者衔接。
3. **准备 Pre & Q&A**  
   课堂汇报只有 **8 分钟**（展示占 15%，PPT 内容占 25%），但 **7 分钟问答占整整 40%**！[`pre/qa-bank.md`](pre/qa-bank.md) 已整理好 **19 道**高频锋利追问（含 Hyperagents、METR TH1.0/TH1.1 vs 开源开发者 RCT、形式化验证 AlphaProof vs 语义漂移、Lean 4 不可能性定理、工业界协同迭代、SCoRe/ProRL 对手论文反击、Online Learning / TTT 辨析与开源安全治理）与三步应答弹药，欢迎大家认领主答模块并继续加题。

---

## 5 个调研模块 & 当前状态（总计 44 篇核心精读 + 17 项并行补充笔记 + 31 篇仅 BibTeX 支撑文献，共 92 条已核验）

点开对应文件夹能看到完整综述、对比表、PPT 视觉方案与 Q&A 弹药，欢迎大家认领**校对 / 补充 / 现场主讲**：

| 模块 | 大概讲什么（人话版） | 文件夹 | 负责人 / 校对认领 | 状态 |
| :--- | :--- | :--- | :---: | :---: |
| **1. 破题与分层** | 什么才算“真·递归自我改进”？用 $f$ 固定 vs $f\in\Pi$、四级验证层级（1,250 篇全景综述）、**Lean 4 自改门控不可能性定理**、Online Learning 边界与 L1→L4 划清真伪分界（**5 篇核心**） | [`survey/01-framing/`](survey/01-framing/) | `@1-pluto1`（欢迎联名校对） | 四轮调研完成（5 篇核心已核验） |
| **2. 改代码与工作流** | 模型参数不动，只让 Agent 自己改代码、搭工作流、甚至改 Meta Agent（STOP / ADAS / AFlow / Gödel / SICA / DGM / **HGM** / **GEA** / Hyperagents，**9 篇核心**）能强到什么程度？ | [`survey/02-scaffold-self-mod/`](survey/02-scaffold-self-mod/) | `@1-pluto1`（欢迎联名校对） | 四轮调研完成（9 篇核心已核验） |
| **3. 改训练、在线 TTT、形式化与架构发现** | 加上代码执行器/容器单测/Lean 形式化证明内核/测试时在线梯度更新，涵盖零数据自博弈、**AlphaProof + Faithfulness Gap 规范鸿沟**、在线 TTT/RL、**ASI-Arch 自主架构发现**与低成本进化算子损失（**13 篇核心**） | [`survey/03-training-and-search/`](survey/03-training-and-search/) | `@1-pluto1`（欢迎联名校对） | 四轮调研完成（13 篇核心已核验） |
| **4. 瓶颈与反方证据** | 为什么现在还没看到“指数起飞”？内在自纠失效、模型坍缩、RLVR `pass@k` 锁死 + **Spurious Rewards 虚假奖励**、**ImpossibleBench 量化作弊**、**零黑客错向演化**、**不可逆技能污染**与**非平稳在线流遗忘**（**9 篇核心**） | [`survey/04-bottlenecks-and-critique/`](survey/04-bottlenecks-and-critique/) | `@1-pluto1`（欢迎联名校对） | 四轮调研完成（9 篇核心已核验） |
| **5. 安全、评测与小组观点** | AI R&D 长程断层与现实校准（RE-Bench / METR TH1.0 & TH1.1 / **METR 开发者 +19% 减速 RCT** / PaperBench / MLE-bench / MLR-Bench / SelfImprove-Bench）、**AI Control + Emergent Misalignment (*Nature*'26)** 与**小组可证伪立场**（**8 篇核心**） | [`survey/05-safety-and-thesis/`](survey/05-safety-and-thesis/) | `@1-pluto1`（欢迎联名校对） | 四轮调研完成（8 篇核心已核验） |
| **统筹 & 直出 PPT** | 控节奏、审合并、基于 `storyboard.md` 跑 Agent 直出初版 PPT 与口播稿 | [`ppt/`](ppt/) | `@1-pluto1` | 总报告、12+3 重排分镜与 19 题 Q&A 就绪，待出 PPT |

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
│   └── papers/          # 61 篇已核验单篇笔记（44 核心 + 17 并行补充）+ 总索引 README.md
├── references/          # reading-list.md（92 项核验台账）+ papers.bib（92 条统一 BibTeX）
├── assets/figures/      # 论文好图 / 自绘结构图（放这就能直接上 PPT）
├── ppt/                 # storyboard.md（12+3 页五段逻辑分镜）+ slides/（待直出 PPT）
├── pre/                 # script.md（8 分钟口播控时）+ qa-bank.md（19 题高频 Q&A 弹药库）
└── AGENTS.md            # 给 PPT 生成 Agent 看的规则（人工不用管）
```
