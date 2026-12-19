# 组员协作与提交指南（CONTRIBUTING）

为了保证 6–7 人并行调研**不互相覆盖冲突**，且后续能**无缝交给 Agent 直出高质量 PPT**，请遵循以下极简规范。

---

## 一、怎么提交内容？（两种方式任选）

### 方式 A：GitHub 网页直接提交（最简单，不装 Git 也能用）
1. 在浏览器打开本仓库页面，进入对应目录（例如 `survey/papers/`）。
2. 点击右上角 **Add file → Create new file**（或点击已有文件的铅笔图标编辑）。
3. 复制 `survey/_templates/paper-note.md` 的内容，填完后在页面底部选择 **Create a new branch for this commit and start a pull request**，提交 PR 即可。

### 方式 B：本地 Git 提交（推荐熟悉 Git 的同学）
```bash
git clone https://github.com/1-pluto1/agent-rsi-survey.git
cd agent-rsi-survey
git checkout -b survey/<你的名字或模块>
# 编辑/新增文件后：
git add .
git commit -m "survey: add note for <PaperShortName>"
git push -u origin HEAD
```
随后在 GitHub 上发起 Pull Request（或经组长添加为 Collaborator 后直接推送）。

---

## 二、目录与命名规范（防冲突核心）

1. **单篇论文精读**：一律新建独立文件在 `survey/papers/` 下，命名格式为 `YYYY-ShortName.md`（全英文小写或驼峰，避免空格与中文路径导致 PPT 编译出错），例如：
   - `survey/papers/2024-adas.md`
   - `survey/papers/2025-dgm.md`
2. **模块综述汇总**：每个模块汇总写在对应的 `survey/0X-xxx/README.md` 中，只汇总核心结论、横向对比表、关键洞察与小组判断，详细论文拆解通过相对链接指向 `survey/papers/`。
3. **图表素材**：放入 `assets/figures/`，命名与论文对齐，例如 `2025-dgm-arch.png`、`rsi-taxonomy.svg`。不要上传几十 MB 的论文原 PDF（`.gitignore` 已忽略 `references/pdfs/`）。
4. **BibTeX 文献**：在 `references/papers.bib` 追加对应 BibTeX，并在 `references/reading-list.md` 更新认领与核验状态。

---

## 三、面向「Agent 直出 PPT」的写作四原则

本仓库的调研内容最终会由 Agent 读取并直接生成 **8 分钟 PPT**，请务必按以下四点写：

1. **结论前置，拒绝文字墙**
   每篇论文必须写清「一句话核心结论」和「3 条以内机制要点」，不要大段粘贴论文 Abstract 或整段机翻。
2. **数据带上下文（分母与学习窗口洁癖）**
   写入任何实验数字时，必须同时写明 **样本分母 / Benchmark 划分 / 基线 / 学习窗口与额外预算 / 原文表或图编号**（例如 `SWE-bench Verified 138 道难题子集 59.4% 有缺陷，不外推至全部 500 题`），避免混比不同配置。
3. **正反证据并重，文风克制客观**
   不要只夸论文有效，也不要使用“吊打 / 炸裂 / 铁证 / 彻底击穿”等情绪化渲染词；每篇笔记只陈述「在什么条件下、对照谁、测到了什么、为什么还不能外推为无界 RSI」。
4. **图表优先**
   看到好懂的架构图、进化曲线或对比表，顺手截图放进 `assets/figures/` 并在笔记里注明图意与来源页码。

---

## 四、学术真实性与 AI 核验底线（必看）

课程考核明确要求：
> **所有报告内容及引用文献应真实、准确，合理使用生成式 AI 工具，并对 AI 辅助生成的内容进行核实，切勿依赖 AI 工具。**

因此本仓库执行硬性规则：
- 允许用 AI 辅助检索、粗读与整理，但**禁止未经查证直接提交 AI 生成的论文标题、作者、年份或实验数字**。
- 只有当你亲自打开原文 PDF / arXiv / 会议页面核对过**标题、作者年份、核心机制和引用数据**后，才允许将笔记头部的 `verified: false` 改为 `verified: true`。
- 下游生成 PPT 的 Agent **只会采纳 `verified: true` 的内容**。
