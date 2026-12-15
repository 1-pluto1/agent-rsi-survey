# Stage 2：Agent 直出 PPT 工作区（`ppt/`）

本目录承接 `survey/` 的调研结果，完成向 **8 分钟学术 PPT** 的编译。

## 生成流程
1. **调研冻结检查**：确认 `survey/01`–`05` 的模块 README 已填写完整，且所有要上屏的论文笔记均已标记 `verified: true`。
2. **锁定分镜**：全组在 [`storyboard.md`](storyboard.md) 中定稿每一页的断言式标题、论据来源和时长分配（总时长严格 ≤ 8 分钟）。
3. **触发 Agent 直出**：向你的 Coding / PPT Agent 发送如下提示词：
   > 请先完整阅读根目录 `AGENTS.md`，再依据 `ppt/storyboard.md`、`survey/` 中所有 `verified: true` 的内容、`references/papers.bib` 和 `assets/figures/`，在 `ppt/slides/` 下直接生成 8 分钟学术汇报 PPT（格式：<例如 Marp / Slidev / HTML / PPTX>），并同步更新 `pre/script.md` 的时间节点。任何缺失或未核验的数据请显式标出 `[TODO]`，禁止编造。
4. **人工验收清单**：
   - [ ] 页数控制在 10–13 页（外加可选 2–4 页 Q&A Backup Slides）
   - [ ] 无大段文字堆砌，每页一眼能看清核心判断与图表
   - [ ] 所有引用文献、实验数据、图表出处均已人工二次核验
   - [ ] 计时试讲总时长落在 **7 分 30 秒 – 8 分 00 秒** 区间
