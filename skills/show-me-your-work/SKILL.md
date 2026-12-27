---
name: show-me-your-work
description: "为长时间或无人值守的工作保留可审查的决策轨迹：一个 TSV 日志，每行一个决策（做了什么、为什么、证据、结果）。默认本地保存；当审查者需要这条轨迹才能信任结果时提交它。用于 /show-me-your-work、自主或多阶段运行，或人类走开后回来审查的工作。"
disable-model-invocation: true
---

# Show me your work

保持一份权威日志。

## 格式

单个 TSV 文件，每行一个决策。单元格保持单行。证据是指针，不是文字说明。

复制 `references/decision-log-template.tsv`（表头行）开始一份干净的日志。列：

- **ts.** ISO8601 时间戳。
- **phase.** 阶段或工作流。
- **decision.** 选择或做了什么，一行。
- **why.** 用通俗的话说的原因。如果是某条原则驱动的，直说，不要写成行话标签。
- **evidence.** 证明它的链接或路径：提交 SHA、PR 号、`file:line`，或一个 artifact、trace 或截图路径。永远不要写成一段话。
- **result.** 结果或谓词状态：`tests green`、`reverted`、`pixel-diff 0`、`INCONCLUSIVE`、`open`。

一个例子，通俗直白，让审查者一眼读懂。

```
ts	phase	decision	why	evidence	result
2026-05-24T09:02:00Z	frame	counted the work first, about 100 components and roughly 75 hours	wanted to know the size before starting a long run	commit 3a9f1c2	found 5 things to sort out before starting
2026-05-24T09:40:00Z	harness	took screenshots of the old version before changing anything	so we can compare old against new and catch any visual change	scripts/snapshot.sh, baseline/	saved 120 reference screenshots
2026-05-24T11:15:00Z	widget	moved the widget styles over without changing how it looks	keep the change small and the result identical	commit 7c21e0a, pixel-diff 0	looks identical, tests pass
2026-05-24T12:30:00Z	widget	threw out a helper's work because its screenshots were blank	checked the real files instead of trusting its summary	worktree reset	reverted, tightened the instructions for next time
```

## 记录一行

像向队友讲述你做了什么那样写每条记录。通俗的话、具体的动作、没有 AI 腔或抽象行话（**unslop** skill 也适用于日志文本）。

使用辅助脚本 `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>`。它盖 `ts` 时间戳、首次使用时写表头、剥掉多余的制表符/换行，并给任何以 `=`、`+`、`-` 或 `@` 开头的单元格加单引号前缀。用裸 `printf` 追加一行也行，但如果单元格来自生成或用户提供的文本，要留意同样的字节。

记录决策点和检查点，不是每个动作：一个选定的分叉、一个带验证结果完成单元、一个带触发因素的转向或回退、一个浮现的阻塞、一个修复的关口。对于循环运行，每次迭代一行。跳过琐碎和不言自明的。

一次运行是一个 agent 对话，包括它后来的轮次和它的任何摘要。一次接手、一个替代 agent 或一个新聊天开始一次新运行。当一次运行往已有行的日志里添加时，它的第一行 phase 为 `start`，它在另一个运行的 `start` 行之后的第一行也是如此。所以一次在后来的轮次回到日志的运行，先读日志的最后几行，看是否有另一个运行写过。一个 `start` 行点名它之前那些本运行没有写的行的 `ts` 范围，它的 evidence 点名本运行，比如它的 agent id。不要把 phase `start` 用于其他任何事。

## 它住在哪里

默认情况下日志是工作 artifact，不提交。把它放在工作目录的 `decisions.tsv`，或当多个工作同时运行时放在 `.audit/<task-slug>.tsv`，并让它留在 git 之外。

只有当工作雄心勃勃到审查者需要这条轨迹才能信任结果时，才提交它。

## 规则

- 只追加。一个错误的判断得到一行新的来取代它。永远不要编辑或删除历史。
- 优先使用已提交脚本产生的证据，而不是手工的一次性产物（**encode-lessons-in-structure** 原则 skill）。

## 对照 transcript 审计日志

运行结束时，在交回之前，检查日志是否说了实话。读活跃工作区 `agent-transcripts/` 目录下本运行的 transcript（系统提示词点名了路径）。不要跨 `~/.cursor/projects/*/` glob。那会读到无关的私人聊天。把本运行的行对照实际发生的事走一遍。它们每一段从本运行的一个 `start` 行开始，或如果本运行创建了日志则从第一行开始，到另一个运行的下一个 `start` 行结束：

- 检查每一行都映射到一个真实决策或动作。
- 检查每行的 evidence 能解析并显示该行声称的内容。
- 一个塑造了工作但没被记录的分叉、转向或放弃的方法是一个缺口。补上它。

纠正日志，不是故事。审计永远不编辑或移除一行，哪怕是编造的一行。当一行既不记录真实决策也不记录真实动作，或它的声称或 evidence 是错的时，添加一行用实际发生的事和一个能解析的指针来取代它。这个审计不检查本运行段落之外的行。如果本运行自己的工作显示其中一行是错的，像任何错误判断一样取代它。

## 轨迹的跨模型审查

交回之前，在与干活模型不同的厂商模型上派生一个子 agent。自我审查不是替代品。子 agent 读审计轨迹和运行的 transcript，然后标记用户应该注意什么。不是重做工作，是扫描什么次优或有风险。按 **poteto-mode** skill 的 Subagents 小节，为工作挑选每个子 agent 的推理等级。

- 以弱证据或无证据记录的决策。
- 跳过或在 transcript 中无证明声称的验证步骤。
- 事后看来有风险的选择（过早、范围蔓延、掩盖症状）。
- 用户粗略浏览时本会错过的缺口。

每次产生轨迹的运行的每个回复都以一个 "Attention" 小节结尾。以审查者的模型单独一行开头（`reviewed by <model>`），然后列出每个标记，指向具体的行或时刻。「No flags」是有效值。模型名不是。

## 审查轨迹

从上到下读，跟随 evidence 指针，抽查。GitHub 把已提交的 TSV 渲染为表格。`column -s$'\t' -t decisions.tsv` 在终端里渲染它。

## 组合这个 skill

其他 skill 把它们的审计轨迹路由到这里，而不是发明一个。按名字引用它，让它拥有格式。不要重述列。
