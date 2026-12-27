# 写代码之前先设计

对一个难题的一次尝试，会把模型想到的第一个形状锁死。`/architect` 在实现之前定下类型和边界。`/arena` 对同一份简报运行多次尝试并合并最好的部分。`/interrogate` 让其他模型试图攻破结果。当工作是覆盖而非设计综合时，`/swarm` 扇出切片或竞速并聚合它们的结果。

两个最常见的设计错误是：接受 agent 的第一个设计，和打磨一个没有代码检验过的计划。这一页修复两者。你通过代码来规划。原型回答开放问题，README 或教程设定目标，书面计划最后来。

![三个机器人在各自的桌子前、在 /architect、/arena 和 /interrogate 面板下起草相互竞争的桥梁模型，一个拿着写字板的裁判机器人怀疑地检查着。](./images/design.jpg)

## 用 `/architect` 定下形状

```text
/architect design the import pipeline before writing any code. i care most about how callers use it.
```

[`/architect`](../../skills/architect/SKILL.md) 先追踪改动触及的每个系统。然后它勾勒两种不同的形状，每种带类型、签名和模块边界，并挑出那个每个状态只有一个所有者、每个任务只有一种做法、调用方需要知道最少的。对于大型或有争议的设计，它运行 `/arena` 而不是独自勾勒。如果你想在任何代码之前看到设计，在提示词里说明。

代码开始之后，设计不是神圣不可侵犯的。如果同样的变通办法一再出现，`/architect` 重新设计，而不是绕着它打补丁。

## 用 `/arena` 扇出尝试

```text
/arena take my prompt to the arena verbatim. i want to compare their proposals with yours.
```

[`/arena`](../../skills/arena/SKILL.md) 是底层的通用工具。N 个子 agent 并行尝试同一份设计或代码简报，每个写入自己的 worktree 或目录。一个来自不同模型厂商的只读裁判按评分标准给每个候选打分。当没有其他厂商的模型能运行时，协调者跳过裁判，自己挑基底。协调者把每个候选从头读到尾，挑一个基底，把输家的最佳想法嫁接进来，并验证结果。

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

面板来自你的 [`/setup-pstack`](../../skills/setup-pstack/SKILL.md) 配置，你可以按任务调整。决定重要时要求更多候选，不重要时更少：

```text
/arena this, 5 candidates. the cache key format is expensive to change later.
```

## 用 `/swarm` 覆盖切片与竞速

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

[`/swarm`](../../skills/swarm/SKILL.md) 把 N 个 worker 扇出到独立切片、覆盖矩阵、gauntlet 车道、探索分区或声明的竞速臂上。每个 worker 得到自己的范围和检查，然后报告 `PASS`、`ISSUES` 或 `BLOCKED`。父级等待 worker 并返回一份紧凑的报告，附任何缺口或掉队。

当并行买来覆盖、或让独立检查竞速时用它。`/arena` 给每个 worker 同一份设计或代码简报，然后挑基底并嫁接最好的部分。`/swarm` 覆盖切片或运行一场预先声明选择规则的竞速。它不使用挑基底和嫁接的那套仪式。

## 用 `/interrogate` 攻破它

```text
/interrogate the whole branch, but skeptically. no nitpicks unless it's an actual bug or regression.
```

[`/interrogate`](../../skills/interrogate/SKILL.md) 把改动及其意图交给配置模型上的对手，每个都试图用一次对真实代码的运行攻破它。对手发现不同的失败。一个发现只有当重跑它的命令显示出一个破坏意图的失败时才存活。报告列出每个已验证的发现及发现它的对手，然后是每个对手丢弃了什么及为什么，并且什么都不应用。

也要读 Dropped 列表。你可以推翻裁决。

## 用原型代替争论

永远不要接受第一个设计。要求几个，并从你能看到的证据中挑选：

```text
/poteto-mode prototype a few options for the new dropdown menu. take screenshots or videos for me to compare.
```

[Prototype 剧本](../../skills/poteto-mode/playbooks/prototype.md) 在暂存目录里构建一次性的草图，把变体放在一个切换器后面，驱动每一个，并捕获截图或计时。它也适用于行为和算法，不只是 UI。原型是用代码规划。它们让 agent 通过运行某样东西来回答自己的开放问题，而不是问你，并且为你想不到的选项留出空间。

同样的想法可放大到真实设计。把 `/architect` 与原型配对，并保留一个审查关口：

```text
/poteto-mode we need rate limiting for external webhooks. /architect it first, and answer open questions with prototypes. let me review before proceeding.
```

不要把对手浪费在一个抽象计划上。`/interrogate` 丢弃每个运行不能证明的发现，所以一个背后没有代码的计划几乎没什么可攻破的。让原型定下问题，然后审查建出来的东西。

## 为共享代码先写 README

对于其他代码会用的包或 API，从用户会读的文档开始：

```text
/poteto-mode write a tutorial for how i would use the new config package first. then /teach me why it beats the current one.
```

先写教程迫使调用方视角。你向一个假设用户描述 API，再反推实现。文档也成为 agent 检验自己工作的具体目标。当文档本身重要时点名 [`/technical-writing`](../../skills/technical-writing/SKILL.md)，这样教程保持为教程，而不是同时漂移成参考和解释。

## 设计定下来之后再计划

pstack 没有规划 skill，这是故意的。当你确实想要书面计划时，在设计定下来之后再要求它：

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own verification steps.
```

[Multi-phase plan 剧本](../../skills/poteto-mode/playbooks/multi-phase-plan.md) 用原型定下任何剩余的开放问题，然后每个 PR 写一节，每节以改动有效的证明结尾。仅通过的测试套件不算那个证明。计划是交付物。剧本不实现它，执行只在你说 go 时开始。

对于迁移，在提示词里陈述标准：

```text
/poteto-mode plan the migration of our ui library to the new styling system. small verifiable PRs, each with visual regression checks. the result must match the original exactly, bugs included.
```

「bugs included」阻止迁移在途中悄悄修复东西，那会让新旧输出无法比较。对于跨多天的项目，你可以把计划提交到仓库一段时间，让其他 agent 看到进行中的工作。工作落地时删掉它。

## 一个任务值得多少设计工作？

你可能想知道是不是每个改动都需要这些。不需要。大多数改动什么都不需要。一个粗略的阶梯：

- 一个你不确定的、小而已完成的改动，只需要 `/interrogate`。
- 一个跨越函数边界或移动所有权的改动值得 `/architect`，当设计大型或有争议时它会带上 `/arena`。
- 一个独立尝试会有帮助的独立决定，比如命名、格式或算法，直接用 `/arena`。
- 一个覆盖矩阵、一组并行检查、或带声明臂的竞速，是 `/swarm`。
- 一个你可以通过运行某样东西回答的开放问题，比如布局、计时或方法，得到一个原型，而不是一场争论。
- 一个逆转成本高昂的有争议设计，得到 `/architect`，然后在交付前 `/interrogate`。
- 跨多个 PR 的工作得到一个计划，在设计定下来之后写。

`/poteto-mode` 已经应用这个阶梯。跨边界工作会自己触发 `/architect`，所以你直接用这些，主要是当你想要比默认更多或更少的审查时。

下一篇：[构建并清理改动](./05-build-and-clean.md)。
