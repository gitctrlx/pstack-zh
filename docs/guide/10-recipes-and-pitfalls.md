# 配方与坑

先是值得照抄的提示词，然后是人人都会踩一次的坑。把路径和完成条件换成你自己的。配方故意写得随意——实际敲的时候就是这样，skill 也读得懂意图。

![她尝着做好的菜，机器人在旁边照着配方盒做菜，台面上方钉着写有 /how、/tdd 和 /loop 的卡片。](./images/recipes.jpg)

## 看懂一个不熟的子系统

```text
use /how first to understand how this initialization works. then use /why to figure out why it broke recently.
```

先机制，后历史。每个 skill 的报告都会写明它查了哪些来源，你能知道答案的依据是什么。

## 动代码之前，先复述一遍嘈杂的报告

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

理解错了，会在复述里暴露出来，一条消息就能纠正。在 agent 说出它自己的判断之前，先把你的猜测憋住。`/in-your-own-words` 只要复述，不带任何剧本。

## 发出去之前，先把提示词磨锋利

```text
/sharpen write the onboarding doc for the new billing service.
```

agent 会指出：专家会做而你没要求的事、他们会从什么原材料下手、用什么方法和工具、以及怎么从外部验证结果是对的。它把你的提示词改写成问这些问题的版本交回来，不做任务本身。读着对，就把改写版发出去。

## 先做原型，再挑

```text
/poteto-mode prototype a few options for the settings layout. put them behind a switcher and send me screenshots of each.
```

你从能跑的东西里挑，不从描述里挑。布局和时序上的问题，agent 在做的过程中自己就答了。

## 把定下来的设计变成计划

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own proof.
```

设计定下来之后再问。计划本身就是交付物，它会写明用哪个剧本来执行。

## 给设计找个第二意见

```text
ask /arena for a second opinion on this thread and our approach
```

你现有的设计变成几个候选之一；汇总结论会告诉你，评审组是找到了更好的，还是确认了你原来的。跟一个反悔代价高昂的设计比，这点成本不算什么。

## 并行检查互不相干的切片

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

每个 worker 管一个包。父级等所有切片跑完，返回一份 `PASS`、`ISSUES` 或 `BLOCKED` 报告，而不是把 worker 的原始输出一股脑贴出来。

## 带着怀疑 review 一个分支

```text
/interrogate the whole branch, but skeptically. don't change anything yet. no nitpicks unless it's an actual bug or regression in behavior.
```

这些限定词是真干活的。"don't change anything yet" 让它保持只读；不挑刺的规则预先滤掉噪声，留下经得起验证、值得你花时间的发现。

## 用失败的测试修 bug

```text
/poteto-mode repro the duplicate write first. if there's a cheap test path, /tdd it. then fix and rerun.
```

"if there's a cheap test path" 这句很关键。硬用脆弱的 mock 凑测试，证明力还不如跑真实命令，剧本有权这么说。

## 复现并修复，带证据

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

"if it repros on main" 让 bug 已经不存在时能提前收工。视频让你在读 diff 之前先验修复。

## 证明测试很少够得着的性质

```text
/create-formal-verification-skill the retry queue. a message must never be delivered twice.
```

你会得到：一个在声明范围内逐情形查过的性质；代码若已违反它，一个用你的代码语言表述的反例；以及一个项目 skill，下一个 agent 改这块代码时能直接跑。

## 数字发出去之前，先核一遍

```text
/benchmark-checklist vet this 40% speedup before it goes in the pr description
```

结论是更快、更慢、无可测差异或无结论，并附运行次数、波动范围、以及什么在限制这个数字。

## 别再纠正同一个错误

```text
/correct agents keep adding new config flags without registering them in the schema
```

修复以架构、类型、lint 或测试的形式落进仓库，下一个 agent 想犯也犯不了。

## 只问怎么做，不开工

```text
/poteto-help how do i get poteto-mode to stay on every turn?
```

你会得到一个回答、一条可以发出去的提示词、一个指向源头的链接。你不发那条提示词，什么都不会跑。

## 你不在时，让任务保持诚实

```text
im going to bed, keep going autonomously until every fixture passes. do not stop. keep a decision log i can audit in the morning.
```

完整约定在[过夜那一页](./07-overnight.md)。任务和完成条件已经在对话里时，这个简短版就够用了。

## 把跑偏的任务拉回来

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

你很少需要更多字。你需要的是对的名字，而[原则那一页](./08-principles.md)就是词汇表。

## 让回复说人话

```text
/bro
```

整条提示词就这些。[`/bro`](../../skills/bro/SKILL.md) 像一个人跟另一个人说话那样复述上一条消息：没术语，更短。一条回复技术上很详尽、你却还是不知道它说了什么时，就用它。

## 追上一个放着跑的对话

```text
/ketchup
```

[`/ketchup`](../../skills/ketchup/SKILL.md) 用大白话告诉你自你上一条消息以来什么变了，再列出每个等你拍板的事，附它的选项、证据和风险。它汇报时什么都不改。

想看视频版，就跑 [`/ketchup-video`](../../skills/ketchup-video/SKILL.md)。它用一段带字幕的幻灯片短视频展示发生了什么，等你拍板的事以文字列在下面。

## 坑

- **在提示词里枚举 skill。** "use /architect then /arena then /interrogate" 是在重排剧本已经排好的步骤。说目标和约束就好；只有要覆盖默认行为时，才点名某个 skill。
- **完成条件含糊。** "make it better" 让 `/loop` 无从检查。给一条能判通过或失败的命令或产物。
- **先抛出你对成因的猜测。** agent 会往你指的方向搜。先让它复述问题，再说你的猜测。
- **照单全收第一个设计。** 只试一次，就把模型想到的第一个形状锁死了。要原型或 `/architect`，凭证据挑。
- **打磨一份抽象计划。** 对背后没有代码的计划做对抗式 review，只会编出永远不会发生的风险。先用原型把未决问题定下来，再 review 真正做出来的东西。
- **多个并行 agent 共用一个 worktree。** 它们互相覆盖，谁改了什么也说不清。用云端 agent 跑，或者明说 "own worktree per attempt"。
- **还没信任循环就开始循环。** 不能验证自己工作的循环，只会让未经检查的工作产出得更快。先把验证 skill 跑通。
- **轻信没核过的数字。** 热缓存、跳过的代码路径，都能伪造出加速。数字用在任何地方之前，先跑 `/benchmark-checklist`。
- **同一个错误靠手纠正。** 聊天里的纠正只帮这一次运行。`/correct` 修的是仓库，之后的运行都不会再犯。
- **拿 `/arena` 做覆盖。** `/arena` 是把同一份设计或代码任务简报重复跑几遍，再选一个基底、嫁接各家的长处。`/swarm` 是划分切片或声明竞速的每一路，再汇总成一份报告。
- **review 评论照单全收。** bot 和人的真发现和噪声混在同一份列表里。`/interrogate` 只留重跑能证明的发现，并列出它扔掉了什么、为什么；两个方向你都能推翻。
- **把 `auto` 当模型 slug。** `auto` 和 `inherit-parent` 的意思是「省略 model 字段，让子 agent 继承父对话的模型」。[安装那一页](./01-setup.md)讲了这些角色。
- **凭构建变绿就报成功。** 构建只能证明能编译。要真实的命令、流程、存下来的值或 profile，并要求证据写在回复里。
- **徒手写 `SKILL.md`。** 走[编写或修改 skill 的剧本](../../skills/poteto-mode/playbooks/authoring-a-skill.md)，让验证和 review 都发生。

指南到此为止。如果你是跳着读的，回到[安装](./01-setup.md)，跑一个真实任务。这些习惯是靠用养成的，不是靠读。

返回[指南索引](./README.md)。
