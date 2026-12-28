---
name: show-me-your-work
description: "为长时间运行或无人值守的工作留一条可审查的决策轨迹：一份 TSV 日志，一行一个决策（做了什么、为什么、证据、结果）。默认只放本地；审查者需要靠这条轨迹才能信任结果时，再提交进仓库。适用于 /show-me-your-work、自主或多阶段运行，以及人走开一阵、回来再审查的工作。"
disable-model-invocation: true
---

# Show me your work

只维护一份日志，以它为准。

## 格式

一个 TSV 文件，一行一个决策。单元格只写一行。证据给指针，不写小作文。

从 `references/decision-log-template.tsv`（表头行）复制一份，开一份干净的日志。各列是：

- **ts.** ISO8601 时间戳。
- **phase.** 阶段或工作线。
- **decision.** 选了什么、做了什么，一行写完。
- **why.** 原因，用大白话。受某条原则驱动就直说，别写成行话标签。
- **evidence.** 能证明它的链接或路径：提交 SHA、PR 号、`file:line`，或者产物、trace、截图的路径。永远别写成一段话。
- **result.** 结果或判定状态：`tests green`、`reverted`、`pixel-diff 0`、`INCONCLUSIVE`、`open`。

看个例子，写得直白，审查者一眼能读懂：

```
ts	phase	decision	why	evidence	result
2026-05-24T09:02:00Z	frame	counted the work first, about 100 components and roughly 75 hours	wanted to know the size before starting a long run	commit 3a9f1c2	found 5 things to sort out before starting
2026-05-24T09:40:00Z	harness	took screenshots of the old version before changing anything	so we can compare old against new and catch any visual change	scripts/snapshot.sh, baseline/	saved 120 reference screenshots
2026-05-24T11:15:00Z	widget	moved the widget styles over without changing how it looks	keep the change small and the result identical	commit 7c21e0a, pixel-diff 0	looks identical, tests pass
2026-05-24T12:30:00Z	widget	threw out a helper's work because its screenshots were blank	checked the real files instead of trusting its summary	worktree reset	reverted, tightened the instructions for next time
```

## 记一行

每条记录都像跟队友交代你干了什么那样写：大白话、具体动作、没有 AI 腔和抽象行话（**unslop** skill 对日志文字同样适用）。

用辅助脚本 `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>`。它会盖 `ts` 时间戳、第一次用时写表头、去掉多余的制表符和换行，还会给以 `=`、`+`、`-`、`@` 开头的单元格加单引号前缀。直接用 `printf` 追加一行也行，但单元格来自生成内容或用户输入时，同样的字符要当心。

记决策点和检查点，不记每个动作：选了哪条岔路、一个单元做完了且验证结果如何、转向或回退以及触发它的原因、浮出水面的阻塞、修好的关口。循环运行就一轮一行。鸡毛蒜皮、不言自明的跳过。

一次「运行」就是一次 agent 对话，包括它后面的轮次和它的任何摘要。接手、换一个 agent、新开聊天，都算新的一次运行。一次运行往已有记录的日志里写时，它的第一行 phase 用 `start`；在别的运行的 `start` 行之后写的第一行也一样。所以一次运行隔了几轮回到日志前，先读最后几行，看有没有别的运行写过。`start` 行要写明它前面那些不是这次运行写的记录的 `ts` 范围，evidence 写明这次运行是谁，比如它的 agent id。phase `start` 不许挪作他用。

## 放在哪

默认日志只是工作产物，不提交。放在工作目录的 `decisions.tsv`；几件事同时跑时放 `.audit/<task-slug>.tsv`。都别进 git。

只有当活大到审查者非靠这条轨迹才能信任结果时，才提交它。

## 规则

- 只追加。判断错了就新写一行取代它，永远不改、不删历史。
- 证据优先用已提交脚本产出的，而不是手工凑的一次性产物（**encode-lessons-in-structure** 原则 skill）。

## 拿日志对照 transcript 核查

运行结束、交回去之前，核查日志有没有说实话。读当前工作区 `agent-transcripts/` 目录下这次运行的 transcript（路径系统提示词里写了）。不要去 `~/.cursor/projects/*/` 里通配——那会读到无关的私人聊天。把这次运行的记录逐行对照实际发生的事。每一段从这次运行的一个 `start` 行开始（日志是这次运行建的，就从第一行开始），到下一个别的运行的 `start` 行为止：

- 每行都对应一个真实的决策或动作。
- 每行的 evidence 能打开，且确实显示它声称的东西。
- 塑造了这件工作、却没记下来的岔路、转向或放弃的方案，都是缺口，补上。

改的是日志，不是故事。核查永远不编辑、不删除任何一行，哪怕是编造的。某行既不是真实决策也不是真实动作，或者它的说法、evidence 有误，就新写一行取代它，写清实际发生了什么，附一个能打开的指针。这次核查不管这次运行段落之外的行；但如果这次运行的工作表明其中某行错了，就像对待任何错误判断一样取代它。

## 跨模型审查这条轨迹

交回去之前，派一个子 agent，用和干活的模型不同厂商的模型。自己审自己不算数。子 agent 读审计轨迹和这次运行的 transcript，标出用户该留意的地方——不是重做一遍，是扫一遍哪里不理想、哪里有风险。每个子 agent 的推理等级按活来选，见 **poteto-mode** skill 的 Subagents 一节。

- 证据薄弱或没有证据就记下的决策。
- 跳过的验证步骤，或者 transcript 里没证据就声称做过的。
- 事后看有风险的选择（太早、范围蔓延、拿纸糊住症状）。
- 用户粗粗一扫会错过的缺口。

凡是产出了轨迹的运行，回复结尾都要有「Attention」一节。先单独一行写审查者的模型（`reviewed by <model>`），再逐条列出标记，指明具体的行或时刻。「No flags」是合格的写法，模型名不是。

## 审查轨迹

从头读到尾，跟着 evidence 指针走，抽查。提交进仓库的 TSV，GitHub 会渲染成表格。终端里用 `column -s$'\t' -t decisions.tsv` 渲染。

## 和别的 skill 组合

其他 skill 把审计轨迹都记到这里，别各发明一份。按名字引用它，格式归它管，不要复述各列。
