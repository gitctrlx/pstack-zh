# 你睡觉，它干活

前面所有的铺垫，回报在这里。一个能信任它自己验证自己工作的 agent，你才敢把硬任务单独留给它。让这件事安全的不是侥幸，是三样东西：一个可检查的完成条件、一个隔离的 worktree 或云端 agent、一份你早上起来审计的决策日志。

![她在门口挥手道晚安，机器人继续运转工厂，其中一个在一块 BUILD LOOP ACTIVE 牌子下更新 DECISION LOG 墙板。](./images/overnight.jpg)

## 先挣到信任，再放循环

一个你信不过的循环，只会更快地生产没人检查过的工作，烂摊子随每一轮迭代越积越大。放它自己跑之前，先确认它挣到了这份信任：

- 这件活儿你亲手做过一次，或者看 agent 做过，所以你知道「好」长什么样。
- agent 手里有你自己会用的工具和信号：验证 skill、profiler、日志。
- 每个阶段都自证清白，达不到标准时能把整条线停下来。
- 你读过几份运行记录，把反复出现的失败变成了工具、skill 或检查。

四条都成立，才让循环自主。在那之前，盯着它跑。

## 过夜契约

一份好的交接包含目标、完成条件、权限和退路。不用长：

```text
/poteto-mode im going to bed. migrate every caller to the new parser in a fresh worktree off <base>.
done means zero old callers, all parser fixtures pass, old api deleted.
keep a decision log. don't ask me before committing.
/loop until done. if you're truly stuck after a few hours, stop and write up why.
```

逐行看看每一行买到了什么：

- 「im going to bed」是会话级的开关。agent 不再提问，一直往前推。
- 「done means...」把目标变成每一轮迭代都能跑的检查。
- 「fresh worktree off `<base>`」让这一程不和你手头打开的任何东西撞车。
- 「don't ask me before committing」提前回答了那个本来会让 agent 卡住等你的权限问题。
- `/loop` 是 Cursor 内置的唤醒机制，不是 pstack 的 skill。[Autonomous run 剧本](../../skills/poteto-mode/playbooks/autonomous-run.md) 靠它在事件或心跳时重新检查完成条件。
- 退路让它在真正的死胡同里停下来、写清原因。这比八个小时花式重新诠释目标强得多。

因为这份工作你是要离开之后再审查的，`/poteto-mode` 会把它路由给 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)，由它在写任何代码之前先设计好这一程的阶段，并把决策日志接上。

想主动停掉一程，就告诉 agent 暂停，或者说你马上要离线、要重启 Cursor。[Pause safely 剧本](../../skills/poteto-mode/playbooks/pause-safely.md) 会把当前一步做完或退回去，提交一个进行中的检查点，再写一份接续说明。新开的聊天通过 Session pickup 剧本照着这份说明把活儿接上。说「keep going」永远不会触发暂停。

## 循环一整夜在做什么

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

每一轮迭代：一次改动、一次检查、一行日志。没帮上忙的改动直接丢掉，不留着搭车。进入平台期意味着换方向，不是停下；完成条件也永远不会悄悄放宽，好让自己宣布胜利。

## 早上的审计

[`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md) 是让这一程可审查的关键。每一行记录时间、阶段、决定、理由、证据指针和结果，存在 `decisions.tsv` 里（几程共用一个目录时是 `.audit/<task-slug>.tsv`）。默认只留在本地。活儿大到审查者非得看轨迹才能信任结果时，就把它提交。

回来之后，让它以审查的形式汇报这一程：

```text
/show-me-your-work catch me up on what you did last night
```

skill 交回摘要之前，会派一个不同模型家族的审查者去读轨迹和运行记录，回复最后有一个 Attention 小节，列出值得你细看的东西。先读那一节，再读它指向的日志行。你审计的是决定，不是把整夜重读一遍。

只想要个快速状态、不想审计，就在干活的那个聊天里跑 [`/ketchup`](../../skills/ketchup/SKILL.md)。它只读，用大白话告诉你自你上一条消息以来变了什么，附上产出的截图和小图。然后列出每个等你拍板的事——一次合并、一个批准、几个选项里选一个——带上它的推荐、证据和风险，你光看回复就能定。

## 夜里装的是队列，不是单个任务

上面的契约驱动一个任务走向一个完成条件。有些夜里装得更多：一队互相独立的改动，或者整个计划。两个剧本加一个 skill，把同样的信任放大。

[Autopilot-full](../../skills/poteto-mode/playbooks/autopilot-full.md) 把一队独立的 PR 一路跑到合并。每个 PR 有一个负责人 agent，从构建带到合并；没有哪个负责人能凭自己的结论合并。一群新派的验证者检查负责人那个代码就绪的 head。之后的 rebase 或小修复，只派一个新验证者；只有新行为或大面积新 diff，才再召唤整群。只有针对「将要合并的那个补丁」的干净结论，才授权合并：

```text
/poteto-mode full autopilot on this queue. each item is independent. i want them merged by morning.
```

[Autopilot-stack](../../skills/poteto-mode/playbooks/autopilot-stack.md) 就是去掉合并的 Autopilot-full。你醒来看到一排验证过的 PR，各自带着结论，由你亲自审查、合入。一个 PR 只叠在它真正依赖的那个 PR 上。想在任何东西合并之前先过自己的眼，就选它，别选 Autopilot-full：

```text
/poteto-mode autopilot these five changes, but don't merge. i'll land them in the morning.
```

整个计划——比如跨很多包的一次迁移——没有自己的剧本。`/poteto-mode` 把大块头或横切的工作路由给 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)，由它为这件事设计一程严谨的运行：

```text
/poteto-mode migrate every package to the new store. own it until each one is converted and merged. i'll check in twice a day.
```

## 多个项目并行跑

一个 [Cursor Project](https://cursor.com/blog/projects) 给协调者 agent 一条持久的线程。协调者不写代码，它指挥子 agent；子 agent 默认跑在云端，所以你合上笔记本，活儿照样继续。给协调者的提示词以 `/poteto-mode` 开头，它派生的子 agent 就会遵循剧本。它启动的每个 agent 都先读 [`worker.md`](../../skills/poteto-mode/worker.md)，于是 worker 守着启动指令里的标准、可逆的决定自己拍而不来问你、PR 以可审查状态打开。

几个习惯有帮助：

- 每摊活儿一个 Project：一项功能、一次迁移、一次性能攻坚、一次技术债清理。几个可以并排跑。
- 把相关的聊天拖进 Project，完结的也算。它们会成为里面每个 agent 的上下文。
- 每个 PR 合并前都过一遍验证群，队列交给 Autopilot-stack 或 Autopilot-full 扛。
- 让协调者拿出有数据撑腰的计划；悬而未决的问题先用原型回答，别一上来就问你。

一个提示词可以扛起整个 Project，从调研到执行：

```text
/poteto-mode refactor this repo so its architecture is more agent friendly. use /correct and /architect on past commits and review comments to find the mistakes agents make most here. use /recall for context from past chats. answer open questions with prototypes instead of asking me. come back with a plan backed by real data. once i approve it, run it with autopilot-stack or autopilot-full, and ask me which.
```

## 让循环自己启动

上面的循环都还等着你来启动。定时或事件驱动的自动化把这一步也省了。软件维护天然分阶段，很适合这么干：分诊报告、复现、修复、验证修复。两条规则让这条线可信：

- 每个阶段都能停线。分诊可以判定这报告是预期行为，复现可以复现不出来，修复者可以判断改动太冒险。每个结果都有用，因为它把坏活儿挡在下一阶段之外——到了下一阶段，撤销的代价更高。
- 每个阶段都交接证据。复现附上坏状态的截图和录像，修复附上前后的证明。人读一行代码之前，就能确认 agent 修的是对的东西。

pstack 把这套东西做成了一个休眠的[自动化包](../../automations/benny/README.md)，处理 Slack 上的问题报告。一个自动化分诊每份报告，另一个复现已确认的 bug、可能备好一个小的草稿修复。让 agent 去读它的 [`FOR_AGENTS.md`](../../automations/benny/FOR_AGENTS.md)，再点名目标仓库，就能装起来。

**陷阱：** 时长不是完成条件。「work on this for 4 hours」没给 agent 任何可检查的东西，你醒来面对的是四小时的运动，不是一个结果。给 `/loop` 一个能判通过或不通过的谓词。

下一篇：[Steer with principle names](./08-principles.md)。
