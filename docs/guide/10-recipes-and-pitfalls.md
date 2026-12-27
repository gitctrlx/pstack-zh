# 配方与坑

值得照抄的提示词，然后是每个人都会犯一次的错误。换上你自己的路径和完成条件。这些配方故意写得很随意。实际敲的时候就是这样，skill 也能很好地读懂意图。

![她品尝一道做好的菜，机器人在旁边照着配方盒做菜，柜台上方钉着写有 /how、/tdd 和 /loop 的卡片。](./images/recipes.jpg)

## 理解一个不熟悉的子系统

```text
use /how first to understand how this initialization works. then use /why to figure out why it broke recently.
```

先机制，后历史。每个 skill 的报告都会告诉你它搜了哪些来源，所以你知道答案是建立在什么之上的。

## 在动代码之前，先复述一份嘈杂的报告

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

误读会在复述里暴露出来，在那里纠正只需一条消息。在 agent 说出它自己的理论之前，先把你的理论留给自己。`/in-your-own-words` 只要求复述，不带任何剧本。

## 发送之前，先磨尖提示词

```text
/sharpen write the onboarding doc for the new billing service.
```

agent 会指出专家会做而你没要求的那些事、他们会从什么原材料开始、他们的方法和工具，以及一个证明结果正确的外部检查。它把你的提示词改写成要求这些的样子交还给你，而不做这个任务。读着对了，就把改写版发出去。

## 先做原型，再挑选

```text
/poteto-mode prototype a few options for the settings layout. put them behind a switcher and send me screenshots of each.
```

你从能跑的东西里挑，而不是从描述里挑。agent 会在过程中回答它自己关于布局和时序的问题。

## 把定下来的设计变成计划

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own proof.
```

只在设计定下来之后再问。计划就是交付物，它会点名将执行它的剧本。

## 对设计征求第二意见

```text
ask /arena for a second opinion on this thread and our approach
```

你当前的设计成为几个候选之一，综合结论会告诉你评审组是找到了更好的，还是确认了你已有的。跟一个反悔代价高昂的设计相比，这点成本不算什么。

## 并行检查相互独立的切片

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

每个 worker 负责一个包。父级等每个切片都完成，返回一份 `PASS`、`ISSUES` 或 `BLOCKED` 报告，而不是 worker 的原始倾倒。

## 带着怀疑审查一个分支

```text
/interrogate the whole branch, but skeptically. don't change anything yet. no nitpicks unless it's an actual bug or regression in behavior.
```

这些限定词是真干活的。"don't change anything yet" 让它保持只读，挑刺规则预先过滤噪声，这样验证过的发现才值得你花时间。

## 通过一个失败的测试修 bug

```text
/poteto-mode repro the duplicate write first. if there's a cheap test path, /tdd it. then fix and rerun.
```

"if there's a cheap test path" 很重要。硬用脆弱的 mock 凑一个测试，证明的东西比跑真实命令还少，剧本被允许这样说。

## 带证明地复现并修复一份报告

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

"if it repros on main" 让运行在 bug 已经消失时能提前停下。视频让你在读 diff 之前先检查修复。

## 证明一个测试很少触及的性质

```text
/create-formal-verification-skill the retry queue. a message must never be delivered twice.
```

你会得到一个在声明范围内每种情形都检查过的性质、如果代码已经违反它则一个用你的代码术语表述的反例，以及一个项目 skill，让下一个 agent 在那份代码的任何改动上都能运行。

## 在发布一个数字之前先核验它

```text
/benchmark-checklist vet this 40% speedup before it goes in the pr description
```

你会得到更快、更慢、无可测差异或无结论，附带运行次数、范围，以及什么在限制这个数字。

## 停止纠正同一个错误

```text
/correct agents keep adding new config flags without registering them in the schema
```

修复以架构、类型、lint 或测试的形式落进仓库，这样下一个 agent 就犯不了这个错。

## 问怎么做，但不启动工作

```text
/poteto-help how do i get poteto-mode to stay on every turn?
```

你会得到一个回答、一条可发送的提示词和一个指向源头的链接。在你发送那条提示词之前，什么都不会运行。

## 你不在时，让一次运行保持诚实

```text
im going to bed, keep going autonomously until every fixture passes. do not stop. keep a decision log i can audit in the morning.
```

完整契约在[过夜页面](./07-overnight.md)。当任务和完成条件已经在对话里时，短形式就够用了。

## 把跑偏的运行拉回来

纠偏提示词就一行：

```text
i said the goal is to repro. i did not ask for a fix yet.
```

```text
apply prove it works. show me the real output, not the build log.
```

```text
/unslop that, no emdashes
```

你很少需要更多词。你需要的是对的名字，而[原则页面](./08-principles.md)就是词汇表。

## 用大白话拿到回复

```text
/bro
```

这就是整条提示词。[`/bro`](../../skills/bro/SKILL.md) 像一个人对另一个人说话那样复述上一条消息，没有术语，更短。当一条回复技术上很详尽、而你还是不知道它说了什么时，就用它。

## 追上一个你放着跑的聊天

```text
/ketchup
```

[`/ketchup`](../../skills/ketchup/SKILL.md) 用大白话告诉你自你上一条消息以来什么变了，然后列出每个等你拍板的事项，附上它的选项、证据和风险。它在报告时什么都不改。

想看视频版的追赶，就运行 [`/ketchup-video`](../../skills/ketchup-video/SKILL.md)。它用一段带字幕的幻灯片短视频展示发生了什么，并把等你拍板的事项以文字列在下面。

## 那些坑

- **在提示词里枚举 skill。** "use /architect then /arena then /interrogate" 会重排剧本已经排好序的步骤。说目标和约束。只有要覆盖默认值时才点名一个 skill。
- **模糊的完成条件。** "make it better" 让 `/loop` 无从检查。给一条能通过或失败的命令或产物。
- **先抛出你对成因的理论。** agent 会去你指的地方搜。先让它复述问题，再分享你的猜测。
- **接受第一个设计。** 一次尝试会把模型想到的第一个形状锁死。要求原型或 `/architect`，从证据里挑。
- **打磨一个抽象的计划。** 对一个背后没有代码的计划做对抗式审查，会发明出永远不会发生的风险。用原型定下未决问题，然后审查真正建出来的东西。
- **在一个 worktree 里跑并行 agent。** 它们互相覆盖，没人能说清哪个 agent 改了什么。把它们作为云端 agent 运行，或者说 "own worktree per attempt"。
- **在信任循环之前就循环。** 一个不能验证自己工作的循环，只会让未经检查的工作变快。先让验证 skill 跑起来。
- **信任一个未经核验的数字。** 热缓存或跳过的代码路径都能伪造加速。在数字去任何地方之前，先跑 `/benchmark-checklist`。
- **手动纠正同一个错误。** 聊天里的纠正帮一次运行。`/correct` 修仓库，这样后来的运行都不会重蹈覆辙。
- **用 `/arena` 做覆盖。** `/arena` 重复同一份设计或代码简报，然后选一个基底并嫁接最好的部分。`/swarm` 划分切片或声明的竞赛臂，聚合一份报告。
- **接受每条审查评论。** 机器人和人都把真发现和噪声写在同一份列表里。`/interrogate` 只保留重跑能证明的发现，并列出它丢掉了什么、为什么，你可以任一方向覆盖。
- **把 `auto` 当模型 slug。** `auto` 和 `inherit-parent` 的意思是"省略 model 字段，让子 agent 继承父聊天的模型"。[设置](./01-setup.md)讲了这些角色。
- **仅凭构建通过就宣告任务完成。** 构建证明它能编译。要求真实的命令、流程、存下的值或 profile，并期待回复里有证据。
- **徒手写一个 `SKILL.md`。** 把它走[编写或修改 skill 的剧本](../../skills/poteto-mode/playbooks/authoring-a-skill.md)，这样验证和审查都会发生。

指南到此为止。如果你跳着读了，回到[设置](./01-setup.md)，跑一个真实任务。这些习惯靠用养成，不靠读。

返回[指南索引](./README.md)。
