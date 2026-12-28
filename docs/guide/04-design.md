# 写代码之前，先做设计

难题只试一次，等于把模型想到的第一个方案钉死了。`/architect` 在动手实现前先定类型和边界；`/arena` 让多个方案同台竞技，合并各家的长处；`/interrogate` 换其他模型来攻它。要的不是设计综合、而是覆盖面时，用 `/swarm` 把活拆片并行跑，或者办竞速，再汇总结果。

设计上最常见的两个坑：一是照单全收 agent 的第一个方案，二是打磨一份从没被代码检验过的计划。这一页就是来填这两个坑的。规划要靠代码：用原型回答悬而未决的问题，用 README 或教程定目标，书面计划放最后写。

![三个机器人在各自的桌前做相互竞争的桥梁模型，上方是 /architect、/arena 和 /interrogate 三块面板；一个拿着写字板的裁判机器人正怀疑地审视。](./images/design.jpg)

## 用 `/architect` 定形状

```text
/architect design the import pipeline before writing any code. i care most about how callers use it.
```

[`/architect`](../../skills/architect/SKILL.md) 先摸清这次改动会碰到哪些系统，再画出两种不同的形状——每种都带类型、签名和模块边界——最后挑那个：每份状态只有一个主人、每件事只有一种做法、调用方需要知道的最少。设计又大又有争议时，它不自己画，直接跑 `/arena`。想在写任何代码之前先看设计，就在提示词里说清楚。

代码一开工，设计就不是圣旨。同一个绕路办法反复出现，`/architect` 会重新设计，而不是绕着它打补丁。

## 用 `/arena` 并行试多个方案

```text
/arena take my prompt to the arena verbatim. i want to compare their proposals with yours.
```

[`/arena`](../../skills/arena/SKILL.md) 是底下那件通用工具。N 个子 agent 拿同一份设计或代码简报并行开工，各写各的 worktree 或目录。一个来自其他模型厂商的只读裁判，按评分标准给每个候选打分。没有其他厂商的模型能跑时，协调者跳过裁判，自己挑底子。协调者把每个候选从头读到尾，选一个作底子，把落选方案里最好的想法嫁接进来，再验证结果。

```mermaid
flowchart LR
    A[One task] --> B[Configured panel]
    B --> C[Candidate 1]
    B --> D[Candidate 2]
    B --> E[Candidate N]
    C --> F[Cross-judge]
    D --> F
    E --> F
    F --> G[Pick a base]
    G --> H[Graft the best parts]
    H --> I[Verify]
```

面板阵容来自你的 [`/setup-pstack`](../../skills/setup-pstack/SKILL.md) 配置，也可以按任务调整。决定越重要，候选要越多；不重要就少要几个：

```text
/arena this, 5 candidates. the cache key format is expensive to change later.
```

## 用 `/swarm` 覆盖切片和竞速

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

[`/swarm`](../../skills/swarm/SKILL.md) 把 N 个 worker 派到互不相干的切片、覆盖矩阵、gauntlet 车道、探索分区，或者事先声明好的竞速组别上。每个 worker 有自己的范围和检查项，回报 `PASS`、`ISSUES` 或 `BLOCKED`。父级等齐所有 worker，交一份紧凑的报告，缺口和掉队的都写明。

并行能换来覆盖面、或能让独立的检查竞速时，就用它。`/arena` 是每个 worker 拿同一份设计或代码简报，再选底子、嫁接长处；`/swarm` 是分片覆盖，或者跑一场事先声明好胜负规则的竞速，没有选底子、嫁接那套仪式。

## 用 `/interrogate` 攻它

```text
/interrogate the whole branch, but skeptically. no nitpicks unless it's an actual bug or regression.
```

[`/interrogate`](../../skills/interrogate/SKILL.md) 把改动和它的意图交给配置好的几个模型当对手，每个都拿真实代码跑一遍，试图把它攻破。不同对手找到的毛病不一样。一条发现只有在重跑它的命令、确实跑出违背意图的失败时，才算数。报告列出每条验证过的发现和找到它的对手，再列每个对手放弃了什么、为什么放弃；它自己什么都不改。

Dropped 列表也要看。裁决你可以推翻。

## 与其争论，不如做原型

永远别拿第一个设计。让它出几个，凭看得见的证据挑：

```text
/poteto-mode prototype a few options for the new dropdown menu. take screenshots or videos for me to compare.
```

[Prototype 剧本](../../skills/poteto-mode/playbooks/prototype.md) 在临时目录里搭一次性的草图，把几个变体挂在同一个切换器后面，逐个跑起来，截屏或计时。它不只适用于 UI，行为和算法也行。原型就是用代码做规划：agent 靠真跑点什么来回答自己的疑问，而不是来问你；还会给一个你没想到的选项留出位置。

同样的思路能放大到真正的设计。把 `/architect` 和原型搭在一起，再留一道审查关口：

```text
/poteto-mode we need rate limiting for external webhooks. /architect it first, and answer open questions with prototypes. let me review before proceeding.
```

别把对手浪费在抽象计划上。`/interrogate` 会扔掉一切跑不出来的发现，背后没有代码的计划，没什么可攻的。先让原型把问题定下来，再审查做出来的东西。

## 共享代码，先写 README

做一个会被别的代码用的包或 API，先从用户会读的那份文档写起：

```text
/poteto-mode write a tutorial for how i would use the new config package first. then /teach me why it beats the current one.
```

先写教程，逼自己站到调用方那边：先向一个假想用户讲清这个 API 怎么用，再倒推实现。这份文档还会变成 agent 拿来检验自己工作的具体目标。文档本身要紧时，点名 [`/technical-writing`](../../skills/technical-writing/SKILL.md)，免得教程写着写着滑成参考手册和原理解释的混合体。

## 设计定下来，再写计划

pstack 没有规划 skill，这是故意的。真想要一份书面计划，等设计定下来再要：

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own verification steps.
```

[Multi-phase plan 剧本](../../skills/poteto-mode/playbooks/multi-phase-plan.md) 先用原型解决剩下的悬念，再一个 PR 写一节，每节以「证明改动有效」收尾。测试套件全绿不算证明。计划本身就是交付物，剧本不会去实现它，你说开始才开始。

做迁移时，把标准写进提示词：

```text
/poteto-mode plan the migration of our ui library to the new styling system. small verifiable PRs, each with visual regression checks. the result must match the original exactly, bugs included.
```

「bugs included」是防止迁移途中顺手修东西——修了，新旧输出就没法比了。跨好几天的项目，可以先把计划提交进仓库，让其他 agent 看到进行中的工作；活落地了再删掉。

## 一个任务配多少设计功夫？

你可能在想：是不是每个改动都要来这一套？不用，多数改动什么都不需要。大致的阶梯是：

- 改动小、已经做完、但你心里没底：只用 `/interrogate`。
- 改动跨函数边界、或者挪动了所有权：配 `/architect`；设计又大又有争议时，它会自己带上 `/arena`。
- 一个独立的决定，多个方案并行试会有帮助，比如命名、格式、算法：直接 `/arena`。
- 覆盖矩阵、一组并行检查、或者声明好组别的竞速：`/swarm`。
- 一个跑点什么就能回答的悬念，比如布局、耗时、路线：做原型，别争论。
- 设计有争议、推翻成本又高：先 `/architect`，交付前再 `/interrogate`。
- 跨多个 PR 的活：写计划，等设计定下来之后写。

`/poteto-mode` 已经在按这个阶梯走了。跨边界的活会自己触发 `/architect`，所以你直接点名这些工具，主要是想比默认多审一点、或少审一点的时候。

下一篇：[构建并清理改动](./05-build-and-clean.md)。
