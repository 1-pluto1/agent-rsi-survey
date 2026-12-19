---
id: "2023-reflexion"
title: "Reflexion: Language Agents with Verbal Reinforcement Learning"
authors: "Shinn et al."
venue_year: "arXiv 2023"
url: "https://arxiv.org/abs/2303.11366"
module: "01-framing"
contributor: "tianrui"
verified: true
ppt_priority: "medium"
---

# 2023 Reflexion：《Reflexion: Language Agents with Verbal Reinforcement Learning》

[原始来源](https://arxiv.org/abs/2303.11366)。已由组员人工对照原文核验。

## 1. 一句话核心结论

> 把失败后的语言反思存进记忆，能让同一题的后续尝试更有效。

## 2. 所在 RSI 层级与问题定位

- **修改或测量对象**：反思文本和近期情节记忆。
- **反馈／验证信号**：环境完成信号、启发式或模型评价；代码任务使用测试反馈。
- **递归程度判断**：重试时改输入上下文，模型权重和反思程序固定。

## 3. 关键技术机制

1. 执行器先完成一轮任务，评估器判断是否需要重试。
2. 反思器根据轨迹和反馈归纳失误，下一轮把近期反思放进上下文。
3. ALFWorld 对照组也会重置环境并重试，区别在于是否保存反思。

## 4. 关键实验结果

| 评测基准和指标 | 对照 | 本方法或对比条件 | 变化与解释 | 原文出处 |
| --- | --- | --- | --- | --- |
| ALFWorld 134 题，累计完成率 | ReAct，仅重试 | ReAct + Reflexion（启发式评估）完成 130/134 | 同题跨轮累计完成，原文描述 12 次连续尝试 | §4.1、Fig. 3 |
| HumanEval Python，pass@1 | GPT-4 单样本 80.1% | 91.0% | +10.9 个百分点；最终提交一份解答，内部可用自生成单测迭代 | Table 1 |
| MBPP Python，pass@1 | GPT-4 80.1% | 77.1% | −3.0 个百分点，测试反馈质量会影响收益 | Tables 1–2 |

## 5. 局限性与 RSI 启示

ALFWorld 按同题重试的累计表现计分，且带反思组记忆设为近三次反思。编码实验的 pass@1 按一份最终提交计分，方法内部仍有反思、自生成单测与执行开销。作者最多抽取六个自生成单测，而最终隐藏测试只用于评测。MBPP Python 的下降提醒测试质量会改变收益。

## 6. 可复用图表素材

Fig. 2 的执行、评价和反思闭环；Fig. 3 的累计任务完成曲线。

## 7. 可能的 Q&A 追问

- **问**：130/134 可以当成首次尝试成功率吗？
- **答**：Fig. 3 按多轮累计已解决任务统计。比较反馈是否有用时，应与同样重试但不保留反思的 ReAct 对照。
