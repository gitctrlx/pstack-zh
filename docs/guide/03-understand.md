# 在改代码之前先理解它

编辑你不理解的代码，就是微妙回归交付的方式，这对 agent 和对你一样成立。Agent 通常以两种方式之一失败。它们误读你想要的，或者它们没有把工作做对的上下文。[提示词里放什么](./02-poteto-mode.md#what-goes-in-a-prompt) 处理第一种。本页处理第二种。

pstack 给你四种进入方式。`/how` 解释代码现在做什么。`/why` 挖出它为什么是这个形状的原因。`/teach` 把两者融成一个解释。`/recall` 重建你自己在一个话题上的近期上下文。每一个也让 agent 用你能检查的话解释自己。这就是你监督一个可能比你更懂代码的 agent 的方式。

![一位侦探用放大镜研究机器蓝图，机器人取来案件档案；她身后的证据板把 /how 和 /why 下的线索连起来。](./images/understanding.jpg)

## 从只读调查开始

当原因不清楚时，要发现，不要要修复：

```text
/poteto-mode investigate why background jobs time out every few hours. give me what we know, what data you used, and your best hypotheses. don't change any code yet.
```

「don't change any code yet」把这路由到 [Investigation 剧本](../../skills/poteto-mode/playbooks/investigation.md)。它追踪代码，为动机问题加上 `/why`，并返回一个带引用的解释。对于选项之间的选择，它返回一个带取舍表的推荐。问「what data you used」让 agent 把它的证据和猜测分开。当发现指向一个修复时，把修复作为新任务开始。

## 用 `/how` 追踪行为

```text
/how do we dedupe notifications? is there an n+1 when we look up subscribers?
```

问你真正有的问题。[`/how`](../../skills/how/SKILL.md) 读代码，并以一位资深工程师带你入职该子系统的水平作答，带运行时流程、关键类型和不明显的部份。它启动一个只读子 agent 来探索代码并写解释。

## 用 `/why` 挖历史

```text
/why was the retry limit set to five? does the reason still hold?
```

[`/why`](../../skills/why/SKILL.md) 从记录作答，而不是代码。它读引入代码的提交和 PR 讨论以及之后每处变更，并在那条线索稀薄时看其他来源。答案引用作者写的东西，把 agent 自己的推断标记为推断，并说出记录没有回答什么，因为「没人写下为什么」本身就是一个答案。

两者自然组合。当你怀疑历史解释了这团乱麻时，`do why first then how` 是个好提示词。

## 用 `/teach` 真正理解它

```text
/teach me how this PR changes retries. convince me it fixes the cause and not the symptom.
```

[`/teach`](../../skills/teach/SKILL.md) 用于摘要不够的时候。它运行 `/how` 和 `/why`，小变更也许只运行其中一个，并把发现编织成一个逐图构建的平实解释。「convince me」的框架值得复用。它把解释变成一个你能检验的论证，而不是一次导览。

它对 agent 自己的选择也管用：

```text
/teach me why you implemented it this way and not with a queue. what did you trade off, and why?
```

教学帮 agent 和帮你一样多。一个必须解释其工作的 agent 必须读代码并用证据支撑每个主张，而不是自信地陈述然后继续。

## 用 `/recall` 重建你自己的上下文

```text
/recall catch me up on the export work from last week
```

[`/recall`](../../skills/recall/SKILL.md) 挖掘你自己近期的聊天加上共享记录（issue、先前的修复、仍在触发的错误），并交回一份关于事情进展到哪、下一步是什么的简报。你的旧聊天持有全新 agent 缺乏的上下文，所以在一个旧话题上开始新工作时先加载它，然后交出新输入：

```text
/recall my work on the virtualized list from yesterday, then read this bug report.
```

如果你想恢复某一次特定的聊天，那是下面的 Session pickup 剧本，不是 `/recall`。

## 用 Session pickup 接手先前的工作

当另一个 agent（或上周的你）把一个分支留在半路时：

```text
/poteto-mode take over this branch. read the decision log, figure out what's done, and continue from there. don't redo finished work.
```

[Session pickup 剧本](../../skills/poteto-mode/playbooks/session-pickup.md) 把先前的轨迹当作权威。它重建分支状态和决定，说出恢复点，并对照原始目标验证继承的主张，而不是从零重新推导一切。

**陷阱：** 不要因为「agent 反正会读代码」就跳过本页的 skill。一个在没有追踪模型的情况下开始编辑的 agent，往往在第一个 plausible 的地方修症状。先 `/how` 比第二个 bug 便宜。

下一篇：[设计变更](./04-design.md)。
