# 通过 `/poteto-mode` 路由工作

`/poteto-mode` 是前门。你给它一个目标，它匹配二十二个剧本之一，把该剧本的步骤复制进 todo 列表，并在步骤需要时调用其他 skill。这一页让你了解一个好提示词长什么样，以及你实际需要写多短。

![一位调度员拉动道岔杠杆，把铁路手摇车上的机器人路由到亮着的门，头顶是一块 /poteto-mode 出发牌，列着 BUG FIX、FEATURE 和 INVESTIGATION。](./images/router.jpg)

## 你的提示词会经历什么

```mermaid
flowchart TD
    A[Your prompt] --> B[poteto-mode]
    B --> C[Read the Principles section]
    C --> D{Match the task}
    D -->|Read-only question| E[Investigation]
    D -->|Defect| F[Bug fix]
    D -->|New behavior| G[Feature]
    D -->|Structure only| H[Refactoring]
    D -->|Measured slowness| I[Perf issue]
    D -->|Large work or no match| J[figure-it-out]
    E --> K[Verify and report]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

图里展示的是常见路由。还有用于爬升某个指标、诊断运行时症状和捕获的 trace、原型、视觉一致性、编写和评估 skill、自主运行、开 PR、值守 PR 或 stack 到可合并、交付已验证的 stack、以自动驾驶运行 PR 队列或 stack、会话接续、安全暂停、多阶段计划和 worktree 清理的剧本。[剧本目录](../../skills/poteto-mode/playbooks/)有完整集合。

## 说目标，不说仪式

你不用写规约。你说哪里坏了或你想要什么，再加上任何你已经知道、能省 agent 时间的东西：

```text
/poteto-mode users get two notifications after a retry. repro first, then fix and verify.
```

这是一个 Bug fix 提示词。"repro first" 是真实约束，不是客套，剧本会遵守它。看着 todo 列表填满 Bug fix 的步骤。

## 提示词里放什么

一个有用的提示词至多携带五样东西，每样都装得进一句话：

- **目标。** 说哪里坏了，或你想要什么。
- **完成检查。** 它必须能通过或失败。"Make it better" 和 "work on it for an hour" 不是检查。
- **你想看到的证据。** 要求真实的命令输出、流程的视频、存储的值，或前后对比的数字。
- **你已经知道的。** 一个症状、一个复现步骤、一行日志或一个链接，能省 agent 一次搜索。
- **真实约束。** "repro first"、"don't change any code yet"、"zero behavior change" 和 "let me review before proceeding" 都会改变 agent 的做法。

这里有一个包含全部五样的提示词：

```text
/poteto-mode the csv export drops its last row since yesterday's deploy. failing job id is 4812. repro first, then fix. done means the 60k-row fixture exports every row. show me the row counts before and after.
```

有两样东西值得省略：

- **怎么做。** 说要达成什么，给 agent 留出空间去找到比你会选的更好的路径。skill 列表同理，见下面的陷阱。
- **你对成因的理论，一开始先别说。** 一个说出口的猜测会把搜索收窄到你指的地方。先让 agent 复述问题，再分享你的直觉。

对于嘈杂的报告，例如一个长帖子或一个模糊的 bug，把复述作为第一步：

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

误读会出现在复述里，在任何代码存在之前。在那里纠正它，花你一条消息，而不是一次错误的修复。只要复述、不要剧本时，运行 [`/in-your-own-words`](../../skills/in-your-own-words/SKILL.md)。它复述 agent 认为你的目标是什么、你在试图解决什么问题。

当你不确定一个提示词瞄得对不对时，发送前先对它运行 [`/sharpen`](../../skills/sharpen/SKILL.md)：

```text
/sharpen write a migration guide for the v2 config format.
```

agent 会说一位顶尖专业人士会做而你没要求的事、他们会从什么最原始的材料出发、他们会用的方法与工具，以及除你或 agent 之外什么能表明结果是对的。然后它重写你的提示词，恰好要求那些，更深但不大。重写会要求 agent 对任何实验能定夺的选择做原型，并根据观察推荐一个选项，把产品和偏好选择留给你。它不做任务。读重写，然后发送它，例如用 `/poteto-mode`。

当你说不清自己在追求什么时，先对你自己的描述和文件运行 [`/reframe`](../../skills/reframe/SKILL.md)：

```text
/reframe the settings page saves some fields right away and others only on submit, and people lose edits.
```

agent 给出 8 到 12 个专家术语，按每个会多大程度改变你构建的东西排序。每个术语附带你的描述中它命名的部分、一个使用它的真实项目（链接已核查），以及它让你能向 agent 要求什么。它还从 2 或 3 个以其他名字解决了同一问题的相邻领域借用术语，并说明每个类比在哪里断裂。然后它用新词重写你的描述。发送重写，或对它运行 `/sharpen`。

## 跟进要短

当对话已经携带上下文时，提示词缩到几乎什么都不剩。这些都够了：

```text
/poteto-mode do it
```

```text
continue
```

```text
keep going until done
```

短之所以管用，是因为剧本持有结构，而 Custom Mode 让 `/poteto-mode` 在每一轮都留在上下文里。[设置 pstack](./01-setup.md#run-your-first-task)展示如何启动一个。你的话携带意图，skill 携带严谨。

## 用 "new task" 切换任务

长聊天会积累上一个任务的上下文。当你换主题时，说出来：

```text
/poteto-mode new task. figure out why the cache entry survives logout. don't change any code yet.
```

"new task" 告诉 `/poteto-mode` 重新匹配，而不是继续之前的剧本。"don't change any code yet" 把这个任务钉在 Investigation 上。没有这两句话，一个进行到一半 Feature 的 mode 往往会把你的问题当作下一个 feature 步骤。

## 给并行工作它自己的机器

如果你在一台电脑上对一个仓库运行多个 agent，它们会争夺工作树、端口和构建输出。最干净的隔离是 [cloud 子 agent](https://cursor.com/docs/subagents#cloud-subagents)。每个子 agent 得到自己的 VM 和分支，所以它能安装依赖、运行你的应用、录制结果视频，而不碰你的机器。在任务前输入 `/in-cloud`，或让父聊天把工作交给 cloud 子 agent。

当工作必须留在本地时，提前要求一个 worktree：

```text
/poteto-mode new task. branch off <base> in a fresh worktree, then port the parser change there.
```

每个任务在自己的分支和 worktree 里，意味着没有 agent 会踩另一个的文件。worktree 耗磁盘和机器资源，所以一台笔记本同时只能跑几个。[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.md)对代码变更已经从 worktree 工作，所以大多你只在某个特定 base 或位置重要时才这样说。

worktree 会积累。磁盘紧张时，问：

```text
/poteto-mode what's eating my disk? prune the worktrees that are safe to prune.
```

[Worktree cleanup 剧本](../../skills/poteto-mode/playbooks/worktree-cleanup.md)按合并状态、未提交工作和哪些聊天仍触碰它来分类每个 worktree。它只删除证据放行的，并对任何持有未提交工作的暂停等你拍板。

## 让它一直跑

当你走开时，说清完成意味着什么，然后走：

```text
/poteto-mode im stepping away. keep going until the migration check reports zero old callers. log your decisions.
```

你稍后审查的工作通过 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md) 路由，它设计运行的阶段并保持一份 [`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md) 决策日志。[在你睡觉时运行工作](./07-overnight.md)涵盖完整的过夜契约。

**陷阱：** 不要在提示词里枚举 skill（"use /architect, then /arena, then /interrogate..."）。剧本已经把它们排好序，手写的序列通常会重排或丢掉剧本会保留的步骤。只在你想覆盖某个具体选择时才点名一个 skill。

读 [`poteto-mode`](../../skills/poteto-mode/SKILL.md) 本身了解完整的路由规则。

下一篇：[理解代码](./03-understand.md)。
