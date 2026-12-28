# 先读懂代码，再动手改

改自己没读懂的代码，就是往线上送隐蔽的回归——对 agent 如此，对你也如此。Agent 翻车通常就两种：没听懂你要什么，或者手里的上下文不够、干不对活儿。[提示词里该放什么](./02-poteto-mode.md#what-goes-in-a-prompt) 治第一种，这一页治第二种。

pstack 给了四条路。`/how` 讲代码现在是怎么跑的；`/why` 挖它为什么长成这样；`/teach` 把两者揉成一份讲解；`/recall` 帮你把某个话题上自己之前的上下文捡回来。它们还有个共同点：逼 agent 用你能核对的话解释自己。agent 可能比你更懂这份代码，你靠这个监督它。

![一位侦探拿着放大镜研究机器蓝图，机器人在旁边递案件档案；她身后的证据板上，/how 和 /why 两栏的线索被连了起来。](./images/understanding.jpg)

## 先来一次只读调查

病因还不清楚时，要结论，不要要修复：

```text
/poteto-mode investigate why background jobs time out every few hours. give me what we know, what data you used, and your best hypotheses. don't change any code yet.
```

"don't change any code yet" 会把任务路由到 [Investigation 剧本](../../skills/poteto-mode/playbooks/investigation.md)：它追代码，动机类问题再叠上 `/why`，最后交回一份带出处的解释；要做选择时，给推荐加一张取舍表。问一句 "what data you used"，能逼 agent 把证据和猜测分开。结论指向某个修复时，把修复另起一个任务。

## 用 `/how` 追行为

```text
/how do we dedupe notifications? is there an n+1 when we look up subscribers?
```

问你真正想问的。[`/how`](../../skills/how/SKILL.md) 会读代码，按「资深工程师带你熟悉这个子系统」的标准回答：运行时流程、关键类型、那些不写在明面上的门道。它会起一个只读子 agent 去探代码、写讲解。

## 用 `/why` 挖历史

```text
/why was the retry limit set to five? does the reason still hold?
```

[`/why`](../../skills/why/SKILL.md) 查的是记录，不是代码。它翻引入这段代码的提交和 PR 讨论、之后每一次改动；线索太薄时再去找别的来源。回答会引用作者当时写的话，agent 自己的推断会标明是推断，记录里没交代的也会明说——因为「没人写过为什么」本身就是一个答案。

两者天然能拼：怀疑这团乱麻是历史造成的，就 `do why first then how`。

## 用 `/teach` 真正搞懂

```text
/teach me how this PR changes retries. convince me it fixes the cause and not the symptom.
```

摘要不够时用 [`/teach`](../../skills/teach/SKILL.md)。它跑 `/how` 和 `/why`（小改动可能只跑一个），把发现织成一份大白话讲解，一张图一张图往上搭。"convince me" 这个说法值得复用：它把讲解变成一个你可以检验的论证，而不是一次走马观花的导览。

对 agent 自己的选择也管用：

```text
/teach me why you implemented it this way and not with a queue. what did you trade off, and why?
```

讲一遍，对 agent 的帮助不亚于对你。被迫解释自己干了什么的 agent，必须真去读代码、每个说法都拿证据撑，而不是自信满满说完就走。

## 用 `/recall` 捡回自己的上下文

```text
/recall catch me up on the export work from last week
```

[`/recall`](../../skills/recall/SKILL.md) 翻你最近的聊天，加上共享记录（issue、之前的修复、还在报警的错误），交回一份简报：事情到哪了、下一步是什么。你的旧聊天里有新 agent 缺的上下文，所以在旧话题上开新活儿时，先把上下文加载进来，再给新输入：

```text
/recall my work on the virtualized list from yesterday, then read this bug report.
```

想续上某一次具体的聊天，那是下面的 Session pickup 剧本，不是 `/recall`。

## 用 Session pickup 接手别人的活儿

另一个 agent（或上周的你）把分支干到一半撂下了：

```text
/poteto-mode take over this branch. read the decision log, figure out what's done, and continue from there. don't redo finished work.
```

[Session pickup 剧本](../../skills/poteto-mode/playbooks/session-pickup.md) 把之前的轨迹当权威：还原分支状态和已做的决定，指出从哪儿续，并拿原始目标核对继承来的说法，而不是一切从头推导。

**坑：** 别因为「agent 反正会自己读代码」就跳过这一页的 skill。没先在脑子里把模型追清楚就动手的 agent，往往在第一个看起来合理的地方把症状按下去。先 `/how`，比修第二个 bug 便宜。

下一篇：[设计这次改动](./04-design.md)。
