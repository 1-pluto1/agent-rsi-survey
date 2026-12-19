# AGENTS.md — Agent 直出 PPT 与调研辅助规范

本文件定义了 AI Agent（编码 Agent / PPT 生成 Agent / 调研审校 Agent）在本仓库中工作时的读取顺序、事实核验红线与 PPT 编译标准。

---

## 1. 任务目标

本仓库用于中山大学《通用人工智能》小组汇报，主题为：
> **让 Agent 自己写代码、自己改进自己，能否形成递归自我改进？**

下游 Agent 的核心职责是将 `survey/`、`references/`、`assets/figures/` 与 `ppt/storyboard.md` 中的**已核验**调研成果，直接编译为可用于课堂展示的 **8 分钟学术 PPT**（输出至 `ppt/slides/`）及配套演讲/时间控制稿（同步至 `pre/script.md`）。

---

## 2. 权威读取顺序（Single Source of Truth）

生成 PPT 或汇总内容前，Agent 必须按以下顺序读取仓库：

1. `ppt/storyboard.md` — 确认最新页数规划、五段递进逻辑主线、每页断言式标题与精确 8 分钟时长预算。
2. `survey/REPORT.md` — 通读端到端总调研报告，把握第一性原理、成本账本与全局论证节奏。
3. `survey/01-framing/README.md` 至 `survey/05-safety-and-thesis/README.md` — 提取 5 大模块的完整横向对比表、图表规格与细节补充。
4. `survey/papers/*.md` — 仅采纳 YAML frontmatter 中 `verified: true` 且 `ppt_priority != "archive"` 的论文笔记中的具体机制与量化数据（优先 `ppt_priority: high`；标为 `archive` 的条目属非 Code Agent RSI 范围备查归档，不得进入 PPT 正文）。
5. `references/papers.bib` 与 `references/reading-list.md` — 核对页脚/尾页引用的作者与年份格式。
6. `assets/figures/` — 优先复用团队筛选好的高清原图或自绘结构图。
7. `pre/qa-bank.md` — 检查是否有需要做成 Backup Slides（备用问答页）的高频质疑证据。

---

## 3. 零幻觉红线（Hard Constraints）

1. **严禁编造文献与数据**：禁止在 PPT 中引用未出现在 `references/papers.bib` 且未标记 `verified: true` 的论文、数字或实验结论。
2. **缺失即显式报错**：若 `storyboard.md` 某页所需论据在 `survey/` 中尚未补齐或仍为 `verified: false`，必须在该页保留醒目占位 `[TODO: 待补充核验数据 — <模块名>]` 并在输出报告中列出缺口清单，**绝不允许自行脑补填数**。
3. **引用可溯源**：PPT 上出现的每个关键结论或实验数字，均须在页面底部给出简明规范出处（如 `Author et al., Venue YYYY`），且与 `references/papers.bib` 一致。

---

## 4. 8 分钟学术 PPT 设计规范（紧扣课程评分表）

课程评分明确强调：**突出核心研究问题、关键技术机制、重要实验结果（非必需）和小组观点，避免大段文字堆砌，图表准确有效，时间控制合理**。

- **页数与节奏**：正文严格控制在 **10–13 页**（约 35–45 秒/页，总计 **8 分钟**）；可附 2–4 页 `Backup Slides` 服务 7 分钟 Q&A。
- **信息密度**：
  - 每页只传达 **1 个核心判断**（标题尽量采用**断言式标题 / Action Title**，而非空泛名词）。
  - 正文 bullet 原则上 ≤ 3–4 条，每条 ≤ 20 字（或短语化），禁止整段 prose。
- **视觉与图表**：
  - 优先使用：分层架构图（RSI 4 层）、闭环流程图（Generate → Execute/Verify → Select/Update）、横向方法对比矩阵、关键实验趋势图/反例图。
  - 优先复用 `assets/figures/`，缺失结构图时使用清晰矢量图（SVG / Mermaid / 原生绘图元素）绘制，避免杂乱配色。
- **四要素覆盖检查**：
  1. 核心研究问题（为什么“Agent 改自己”≠ 自动实现 RSI？）
  2. 关键技术机制（Scaffold/代码进化 vs 训练/搜索/验证闭环）
  3. 重要实验结果与反方证据（成功案例 + 瓶颈/停滞证据）
  4. 小组独立观点（有清晰边界条件的立场判断，而非“未来可期”式空话）

---

## 5. 输出产物约定

当用户指示「根据本仓库直出 PPT」时，Agent 应输出到 `ppt/slides/` 并确保：
- 源码可读可迭代（推荐优先 HTML/Reveal.js/Marp/Slidev 或 python-pptx 生成 `.pptx`，按用户指定格式输出）。
- 若产出可渲染页面，建议自检文字溢出、图表路径有效性与配色对比度。
- 同步生成/更新 `pre/script.md` 中每页对应的建议讲解时长与核心衔接句，确保 8 分钟可控。
