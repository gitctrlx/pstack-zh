# 用 `/poteto-mode` 分派任务

`/poteto-mode` 是入口。你给它一个目标，它从 22 个剧本里挑一个对上的，把剧本步骤抄进 todo 列表，走到哪一步就调哪一步需要的 skill。这一页讲什么样的提示词算好，以及其实你需要写的有多短。

![调度员扳动道岔杆，把手摇轨道车上的机器人分派到亮着灯的闸口；上方是 /poteto-mode 的发车牌，列着 BUG FIX、FEATURE 和 INVESTIGATION。](./images/router.jpg)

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

图里是常见的几条路由。剧本远不止这些：还有刷指标、诊断运行时症状和抓到的 trace、做原型、视觉对齐、写 skill 和评 skill、自主运行、开 PR、值守 PR 或 stack 到可合并、交付验证过的 stack、让 PR 队列或 stack 自动驾驶、接续会话、安全暂停、多阶段计划、清理 worktree。[剧本目录](../../skills/poteto-mode/playbooks/)里有全集。

## 说目标，别讲排场

不用写规格说明。说清哪里坏了、或者你想要什么，再补上你已经知道、能让 agent 少走弯路的信息：

```text
/poteto-mode users get two notifications after a retry. repro first, then fix and verify.
```

这就是一条 Bug fix 提示词。"repro first" 是实打实的约束，不是客套话，剧本会照做。看着 todo 列表被 Bug fix 的步骤填满就行。

## 提示词里该放什么

一条有用的提示词最多带五样东西，每样一句话就够：

- **目标。** 哪里坏了，或者你想要什么。
- **完成标准。** 必须能判通过或不通过。"Make it better"、"work on it for an hour" 都不算标准。
- **你想看的证据。** 真实的命令输出、跑通流程的视频、存下来的值，或者改前改后的数字，直接点名要。
- **你已经知道的。** 一个症状、一步复现、一行日志、一个链接，都能省掉 agent 一轮搜索。
- **真正的约束。** "repro first"、"don't change any code yet"、"zero behavior change"、"let me review before proceeding"，每一句都会改变 agent 的做法。

一条五样齐全的提示词长这样：

```text
/poteto-mode the csv export drops its last row since yesterday's deploy. failing job id is 4812. repro first, then fix. done means the 60k-row fixture exports every row. show me the row counts before and after.
```

有两样东西最好别放：

- **怎么做。** 说清要达成什么，给 agent 留出空间，它可能找到比你想的更好的路。skill 清单同理，下面「陷阱」里会讲。
- **你对成因的猜测，至少一开始别说。** 猜测一出口，搜索范围就被你圈死了。先让 agent 复述问题，再说你的直觉。

遇到信息很杂的报告——比如一长串讨论帖，或者一个说不清的 bug——把复述定为第一步：

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

理解错了，会先在复述里露馅，这时代码还一行没写。在这一步纠正，代价是一条消息；等修错了，代价是一次返工。如果只要复述、不要剧本，用 [`/in-your-own-words`](../../skills/in-your-own-words/SKILL.md)：它会复述 agent 理解的目标，以及你真正想解决的问题。

拿不准提示词方向对不对，发送前先过一遍 [`/sharpen`](../../skills/sharpen/SKILL.md)：

```text
/sharpen write a migration guide for the v2 config format.
```

它会告诉你：顶尖高手会做哪些你没提到的事、他们会从多原始的材料入手、会用什么方法和工具、以及除了你和 agent 之外，还有什么能证明结果是对的。然后它把你的提示词改写成正好要求这些事的样子——更深，但不变大。改写后的提示词会要求 agent：凡是实验能定的选择就先做原型，根据观察结果推荐一个选项；产品和偏好类的选择留给你。它不会直接动手做任务。看完改写，再发出去，比如发给 `/poteto-mode`。

连自己想要什么都说不清时，先拿你自己的描述和文件跑 [`/reframe`](../../skills/reframe/SKILL.md)：

```text
/reframe the settings page saves some fields right away and others only on submit, and people lose edits.
```

它会给出 8 到 12 个行家术语，按「对你最终做出来的东西影响有多大」排序。每个术语都附上：它对应你描述里的哪一部分、一个真正在用它的项目（链接核查过）、以及有了这个词你能向 agent 要求什么。它还会从 2、3 个相邻领域借词——那些领域用别的名字解决过同一个问题——并指出每个类比在哪里不成立。最后它用这些新词重写你的描述。把重写发出去，或者再过一遍 `/sharpen`。

## 后续跟进，越短越好

对话里已经有上下文时，提示词可以短到几乎没有。以下这些都够用：

```text
/poteto-mode do it
```

```text
continue
```

```text
keep going until done
```

短之所以管用，是因为结构由剧本撑着，而 Custom Mode 会让 `/poteto-mode` 每一轮都留在上下文里。怎么开一个，见[设置 pstack](./01-setup.md#run-your-first-task)。你负责意图，skill 负责严谨。

## 换任务就说 "new task"

长对话会攒下上一个任务的上下文。换话题时，明说：

```text
/poteto-mode new task. figure out why the cache entry survives logout. don't change any code yet.
```

"new task" 是告诉 `/poteto-mode` 重新匹配剧本，而不是接着上一个走。"don't change any code yet" 把这个任务钉死在 Investigation 上。少了这两句，一个正做到一半 Feature 的 mode，很容易把你的新问题当成 feature 的下一步。

## 并行任务，各给一台机器

多个 agent 在同一台电脑上对着同一个仓库干活，会抢工作区、抢端口、抢构建产物。最干净的隔离是 [cloud 子 agent](https://cursor.com/docs/subagents#cloud-subagents)：每个子 agent 有自己的 VM 和分支，装依赖、跑应用、录结果视频，都不碰你的机器。在任务前加 `/in-cloud`，或者让父对话把活派给 cloud 子 agent。

必须留在本地跑的，就一开始要一个 worktree：

```text
/poteto-mode new task. branch off <base> in a fresh worktree, then port the parser change there.
```

每个任务一个分支、一个 worktree，谁也不会踩谁的文件。代价是磁盘和机器资源，笔记本上同时开不了几个。代码改动方面，[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.md)本来就在 worktree 里干活，所以通常只有指定 base 或位置时才需要你开口。

worktree 用久了会堆积。磁盘吃紧时，这样问：

```text
/poteto-mode what's eating my disk? prune the worktrees that are safe to prune.
```

[Worktree cleanup 剧本](../../skills/poteto-mode/playbooks/worktree-cleanup.md)会按合并状态、有没有未提交的改动、还有哪些对话在用它，给每个 worktree 分类。证据能放行的它才删；凡是带着未提交改动的，停下来等你拍板。

## 放手让它跑

要走开时，说清什么叫做完，然后走人：

```text
/poteto-mode im stepping away. keep going until the migration check reports zero old callers. log your decisions.
```

事后才验收的活，会走 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)：它负责规划这次运行的阶段，并维护一份 [`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md) 决策日志。完整的过夜约定见[睡觉时让它干活](./07-overnight.md)。

**陷阱：** 别在提示词里罗列 skill（"use /architect, then /arena, then /interrogate..."）。顺序剧本已经排好了，自己手写一串，通常只会把步骤打乱或漏掉。只有想推翻某个具体选择时，才点名 skill。

完整的路由规则，读 [`poteto-mode`](../../skills/poteto-mode/SKILL.md) 本身。

下一篇：[读懂代码](./03-understand.md)。
