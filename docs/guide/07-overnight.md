# 在你睡觉时运行工作

这是前面一切的回报。一个你能信任它验证自己工作的 agent，是一个你能把艰巨任务单独留给它的 agent。让这件事安全的不是希望。它是一个可检查的完成条件、一个隔离的 worktree 或云端 agent，以及一份你在早上审计的决策日志。

![她在门口挥手道晚安，机器人继续运转工厂，其中一个在一块 BUILD LOOP ACTIVE 牌子下更新 DECISION LOG 墙板。](./images/overnight.jpg)

## 在循环之前赢得信任

一个你不信任的循环只会更快地产生未经检查的工作，而烂摊子随每次迭代累积。在你让一个循环运行之前，检查它是否已经赢得了信任：

- 你已经亲手做过一次这个任务，或看过一个 agent 做它，所以你知道好是什么样。
- agent 拥有你自己会用的工具和信号：验证 skill、性能分析器、日志。
- 每个阶段都证明自己的工作，并能在工作未达到标准时停下整条线。
- 你已经读过几份记录，并把重复的失败变成了工具、skill 或检查。

只有当这四条都成立时，才让循环自主。在那之前，在你看着的时候运行它。

## 过夜契约

一个好的交接有目标、完成条件、权限和一个逃生口。它不需要很长：

```text
/poteto-mode im going to bed. migrate every caller to the new parser in a fresh worktree off <base>.
done means zero old callers, all parser fixtures pass, old api deleted.
keep a decision log. don't ask me before committing.
/loop until done. if you're truly stuck after a few hours, stop and write up why.
```

逐行看看每一行给你买到了什么：

- 「im going to bed」是一个会话级覆盖。agent 停止提问，继续推进。
- 「done means...」把目标变成每次迭代都能运行的检查。
- 「fresh worktree off `<base>`」让这次运行不与你打开的其他任何东西碰撞。
- 「don't ask me before committing」预先回答了 agent 否则会阻塞的权限问题。
- `/loop` 是 Cursor 内置的唤醒机制，不是 pstack skill。[Autonomous run playbook](../../skills/poteto-mode/playbooks/autonomous-run.md) 用它在事件或心跳上重新检查完成条件。
- 逃生口让它在一个真正的死胡同停下并写明原因，这胜过八小时创造性地重新诠释目标。

因为你将在离开后审查这份工作，`/poteto-mode` 把它路由通过 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)，它在任何代码之前设计这次运行的阶段，并接好决策日志。

要故意停止一次运行，告诉 agent 暂停，或你即将离线或重启 Cursor。[Pause safely playbook](../../skills/poteto-mode/playbooks/pause-safely.md) 完成或退出当前步骤，提交一个进行中检查点，并写一份恢复笔记。一个新聊天通过 Session pickup 剧本从那份笔记接续工作。说「keep going」永不触发暂停。

## 循环整夜做什么

```mermaid
flowchart TD
    A[Check the finish condition] --> B[Make the smallest justified change]
    B --> C[Verify against the real artifact]
    C --> D{Progress?}
    D -->|Yes| E[Commit]
    D -->|No| F[Discard]
    E --> G[Log one decision row]
    F --> G
    G --> A
```

一次变更、一个检查、一行日志，每次迭代。没有帮助的变更被丢弃，而不是留着搭车。一个平台期意味着转向，而不是停止，而完成条件永不悄悄放松来宣布胜利。

## 早晨审计

[`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md) 是让这次运行可审查的东西。每一行记录时间、阶段、决定、理由、一个证据指针和结果，存放在 `decisions.tsv` 的一个 TSV 里（或当多次运行共享一个目录时 `.audit/<task-slug>.tsv`）。它默认留在本地。当工作雄心勃勃到审查者需要轨迹才能信任结果时，提交它。

当你回来时，以审查形式要求这次运行：

```text
/show-me-your-work catch me up on what you did last night
```

在 skill 交回其摘要之前，它派生一个不同模型家族的审查者来读轨迹和记录，回复以一个 Attention 小节结束，列出什么值得你仔细审查。先读那个小节，然后读它指向的日志行。你在审计决定，而不是重读整个夜晚。

要快速状态而不是审计，在运行了工作的聊天里运行 [`/ketchup`](../../skills/ketchup/SKILL.md)。它只读，并用平实的话告诉你自你上一条消息以来什么变了，附上工作产生的截图和小图。然后它列出每个等你的决定，比如一次合并、一个批准，或选项之间的选择，附上它的挑选、证据和风险，这样你仅凭回复就能决定。

## 当夜晚装的是一个队列，而不是一个任务

上面的契约驱动一个任务到一个完成条件。有些夜晚装得更多，一个独立变更的队列或整个计划。两个剧本和一个 skill 把同样的信任放大。

[Autopilot-full](../../skills/poteto-mode/playbooks/autopilot-full.md) 把一个独立 PR 的队列运行到合并。每个 PR 得到一个所有者 agent，把它从构建带到合并，而没有所有者凭自己的结论合并。一群新鲜的验证者检查所有者代码就绪的 head。之后的一次 rebase 或小修复得到一个新鲜的验证者，只有新行为或大的新 diff 才再次召唤完整的群。只有对将要合并的补丁的干净结论才授权合并：

```text
/poteto-mode full autopilot on this queue. each item is independent. i want them merged by morning.
```

[Autopilot-stack](../../skills/poteto-mode/playbooks/autopilot-stack.md) 是没有合并的 Autopilot-full。你醒来面对已验证的 PR，每个都有其结论，你自己审查并合入它们。一个 PR 只叠放在它建立其上的 PR 上。当你想在任何东西合并之前用自己的眼睛看工作时，选它而不是 Autopilot-full：

```text
/poteto-mode autopilot these five changes, but don't merge. i'll land them in the morning.
```

整个计划，比如跨许多包的一次迁移，没有它自己的剧本。`/poteto-mode` 把大型或横切的工作路由给 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)，它为它设计一次严谨的运行：

```text
/poteto-mode migrate every package to the new store. own it until each one is converted and merged. i'll check in twice a day.
```

## 并行运行许多项目

一个 [Cursor Project](https://cursor.com/blog/projects) 给一个协调者 agent 一条持久线程。协调者不写代码。它指挥子 agent，子 agent 默认在云端运行，所以当你的笔记本合上时工作继续。用 `/poteto-mode` 开头你给协调者的提示词，它派生的子 agent 就遵循剧本。它启动的每个 agent 先读 [`worker.md`](../../skills/poteto-mode/worker.md)，这样 worker 守住启动说明的标准、决定可逆的调用而不是问你，并打开可审查的 PR。

几个习惯有帮助：

- 给每份工作它自己的 Project，比如一个功能、一次迁移、一次性能推进，或一次技术债清理。几个可以并排运行。
- 把相关的聊天拖进 Project，包括已完成的。它们成为其中每个 agent 的上下文。
- 在每个 PR 合并之前给它一个验证群，让 Autopilot-stack 或 Autopilot-full 承载队列。
- 要求协调者给出一个有数据支持的计划，并让它在问你之前用原型回答开放问题。

一个提示词可以承载整个 Project，从研究到执行：

```text
/poteto-mode refactor this repo so its architecture is more agent friendly. use /correct and /architect on past commits and review comments to find the mistakes agents make most here. use /recall for context from past chats. answer open questions with prototypes instead of asking me. come back with a plan backed by real data. once i approve it, run it with autopilot-stack or autopilot-full, and ask me which.
```

## 让循环自己启动

上面的每个循环仍然等你启动它。一个定时或事件驱动的自动化移除了那一步。软件维护分成适合这件事的阶段：分诊一份报告、复现它、修复它、验证修复。两条规则让这样一条线可信：

- 每个阶段都能停下整条线。分诊可以决定报告是预期行为，复现可以复现不出来，修复者可以判断变更太冒险。那些结果中的每一个都有用，因为它让坏工作到不了下一阶段，在那里撤销它代价更高。
- 每个阶段都交接证据。复现附上破损状态的截图和视频，修复附上前后证明。然后人可以在读一行代码之前检查 agent 是否修复了正确的东西。

pstack 把这作为一个休眠的 [automation pack](../../automations/benny/README.md) 交付，用于 Slack 问题报告。一个自动化分诊每份报告。另一个复现已确认的 bug，并可能准备一个小的草稿修复。让一个 agent 指向它的 [`FOR_AGENTS.md`](../../automations/benny/FOR_AGENTS.md) 并点名目标仓库来设置它。

**陷阱：** 时长不是完成条件。「work on this for 4 hours」不给 agent 任何可检查的东西，你将醒来面对四小时的运动而不是一个结果。给 `/loop` 一个能通过或失败的谓词。

下一篇：[Steer with principle names](./08-principles.md)。
