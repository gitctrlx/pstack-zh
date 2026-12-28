# 验证结果，开 PR

「能编译」不算证据。[Prove It Works 原则](../../skills/principle-prove-it-works/SKILL.md)要求 agent 在报成功之前先查真实产物；你要做的，是让「真实产物」变得可查。这一页讲：怎么把完成条件说清楚、怎么审查一个测出来的数字、怎么给你的 app 生成验证 skill、怎么形式化验证测试很少覆盖到的性质、怎么开 PR，以及怎么把 PR 一路推到合并。

验证是大多数 agent 工作里最慢的一步，因为这一步通常在等人。让 agent 自己能验证，你就不再是瓶颈。跳过验证，多跑几个 agent 只会多出一堆没查过、等你审的活。

![一架原型机在真实测试赛道上飞行，她拿秒表计时，机器人全程拍摄并逐项打勾；终端上显示 verify: pass, evidence: captured。](./images/verification.jpg)

## 先把完成条件说清楚

在第一条提示词里就写明什么叫做完，怎么说都行：

```text
/poteto-mode add json output to this command. text output stays byte-identical, the json parses, both run against the sample project. show me the evidence.
```

这样 agent 手里有三个能实际跑的检查，而不是一种要讨好的心情。回复回来时，里面应该有确切的命令和输出。某个检查跑不了，好的回复会直说 "inconclusive"。没证据却一脸自信，是危险信号。

检查要对着改动来选：

- 改 CLI，就跑真实命令。
- 改 UI，就在运行中的 app 里把改过的流程走一遍。要和参考图逐像素对齐时，[Visual parity 剧本](../../skills/poteto-mode/playbooks/visual-parity.md)会拿截图和冻结的基线做 diff，而不是靠肉眼判断。
- 改解析器或做迁移，就重放一份保存好的输入。
- 改性能，就对比改前改后的 profile。
- 改存储，就把写进去的值读回来。

证据要索要成你自己能看的产物：先失败、后通过的测试，前后对比视频，trace，截图。修复已经合入了，就让它在 main 上把同样的检查再跑一遍。产物胜过听起来合理的解释——你能直接质疑产物，不用把整个过程重放一遍。

有个小 diff 你不太放心，[`/blast-radius`](../../skills/blast-radius/SKILL.md)能找出它可能在别处弄坏什么。它会找到让这次改动成立的那个关键事实，并跑代码把事实证明出来，而不是靠嘴上论证。

## 用 `/benchmark-checklist` 审查测出来的数字

前后对比的数字，是最容易不小心弄错的证据。缓存是热的、一边用了 debug 构建、工作根本没在计时区间里跑——每一种都能造出一个像模像样的加速。报数字或拿数字做决定之前，先敲：

```text
/benchmark-checklist vet the export speedup before it goes in the pr
```

[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md)会问七个问题，每个问题都要有实跑证据：

1. 什么在限制这个数字？为什么不是两倍？
2. 两边都按生产环境的调优方式跑了吗？
3. 结果有没有突破物理上限，比如磁盘带宽或核心数？
4. 有没有报错，或者输出其实是错的？
5. 交替多跑几次能复现吗？中位数和范围是多少？
6. 端到端有意义吗？在用户真正等待的那条路径上？
7. 工作真的发生在计时区间里吗？

结论分四种：更快、更慢、无可测差异、inconclusive，并附运行次数、范围和瓶颈所在。说不出瓶颈在哪，或者有一边没按调优方式跑，它就报 inconclusive。`/poteto-mode` 在 Perf issue 和 Hillclimb 剧本里已经内置了这份清单，所以你自己敲它的场合是：在剧本之外测了东西，或者别人的数字好得不太可信。它是 [Explain the Number 原则](../../skills/principle-explain-the-number/SKILL.md)的实操形态。

## 给项目建一个验证 skill

上面 UI 那条背后藏着一个真要求：agent 得有办法用脚本驱动你的 app。项目里已经有，那很好。没有，就跑：

```text
/create-verification-skill
```

[`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md)访谈的是仓库，不是你。它会摸清：用户会碰到什么、app 在本地怎么启动、拿什么驱动它（优先用现成的 harness，否则浏览器加 CDP、PTY 或纯 HTTP）、什么证据能证明行为正确、能不能同时跑两个实例。只有代码答不了的问题，它才来问你。

它会写出 `.cursor/skills/verify-<app>/`：一份给 agent 看的说明，包含确切的 Launch、Doctor、Drive、Evidence、Cleanup 五节；如果附带脚本，再加一节 Helpers；另外在 `features/` 下放一份功能地图，索引 app 能做什么、什么结果能证明每个功能正常。这个 skill 附带一个[功能地图示例](../../skills/create-verification-skill/references/feature-map-example/)，有 README 索引，每个功能一个文件，用四个必需的 H2。交付之前，生成器会把 skill 端到端证明一遍：启动、跑 doctor 检查、驱动一个功能、抓证据、清理，再确认证据在清理后还在。这一步过不了，产物就别用。

从此「在 app 里验证一下」成了任何 agent 都能执行的步骤，在这个仓库里不用再做任何铺垫式对话。想要特定形式的证据，在提示词里点名：

```text
/poteto-mode build the bulk-archive action. use /verify-<app> to verify your changes and show me a video and screenshots as proof.
```

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

验证 skill 一旦能用，[`/swarm`](../../skills/swarm/SKILL.md)就能按功能地图的条目把完整一轮拆开并行跑，再汇总结果。一群验证者还能用足够大的样本确认性能收益，或者在 PR 交付前对 app 做 fuzz 找回归。

把验证 skill 当基础设施，别当一次性用品。提交进仓库，团队里每个人、每个 agent 都用同一种方式驱动 app。然后[造杠杆](../../skills/principle-build-the-lever/SKILL.md)：agent 老写一次性脚本去点 app，就让它做一个小小的控制 CLI，skill 改为调这个 CLI。token 花得少，每次运行也可复现。agent 用得顺手的 CLI 有这些特点：

- 命令不多、能组合，每个都干实事，而不是一堆单薄的命令。
- 破坏性操作都带 `--dry-run`。
- 子命令逐步展开功能，而不是一次全摊开。
- 报错信息会说该改怎么做。
- `--help` 写得丰富。
- 输出机器可读，比如 JSON。

顺手把开发环境也做成可复现的：种子数据、测试用户，一条命令每次都以同样的方式把环境拉起来。

## 让验证 skill 保持可信

app 会变，功能地图会过期。至少每天跑一次，最好挂在定时自动化上，省得靠人记：

```text
/maintain-verification-skill
```

[`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md)会审计生成的 skill：每个功能派一个只读的源码阅读者并行看，然后实跑一轮，把地图上的每个功能都驱动一遍。结果只有三种：`clean` 表示覆盖完整、没什么要交付；`changed` 表示一个 PR，里面是已证明的修正，且只动验证 skill 自己的目录；`blocked` 会点名卡在哪。它从不改产品代码。实跑要是抓到产品回归，它报回归，不会靠改文档把回归藏起来。

## 用形式化验证 skill 证明一个性质

验证 skill 证明的是你驱动过的路径。有些 bug 躲在没人走的路径上：两次重试撞在一起、锁在写入中途过期、状态变更乱序到达。测试很少覆盖到这些。代码里这类 bug 代价高，就跑：

```text
/create-formal-verification-skill
```

[`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md)从代码里挑目标：代码许下的一个承诺，一旦破了会伤到用户，而测试又很少覆盖到破例的情形。它挑最值得证的，不挑最好证的。想从某个区域或某个 bug 开始，就点名：

```text
/create-formal-verification-skill the job lease and retry logic. a job must never run twice at once.
```

问题决定工具。事件会不会以坏顺序发生，适合拿设计的小模型做模型检查，任何语言默认都用 TLA+。代码对每个输入是否都行为正确，适合直接跑在代码上的验证器。你的语言没有可用的验证器，agent 会直说，然后用生成的输入测真实代码，而不是手写一个函数模型。一个性质要在所有规模下成立，可能需要真正的证明。选了哪个工具、为什么，agent 都会告诉你。

它只证一个性质，并且会展示这个性质在改坏的代码变体上失败——一个你从没见它失败过的检查，什么都证明不了。当前代码已经违反性质时，你拿到的是反例：一小串用你代码的术语写成的步骤。性质的表述保持原样，发现也就还是发现。除非你要求，产品代码不动。

它会写一个项目本地的 skill，告诉下一个 agent：这次改动有没有碰到已验证的代码、怎么用一条命令跑检查、怎么区分真 bug 和建模错误。交付之前，生成器会照着这个 skill 在一个临时改动上走一遍，那个改动会打破性质，检查必须把它抓出来。交付说明里写清：验证了什么、用的什么工具和界限、检查发现了什么、没覆盖什么。检查通过，覆盖的是模型或界限，不是整个系统。

这个 skill 还记录每个检查覆盖哪些代码，以及检查上次与代码对齐时是哪个提交。绕过 skill 的合并和重构，可能让检查对着一份已经不存在的代码描述继续报通过。做完这类改动后，跑 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。它从代码出发更新验证、重跑、展示每个更新后的检查仍然能失败，并告诉你每个失败到底是验证漂移了，还是代码真有 bug。

## 把行为画成状态图

用模型术语写的反例能说服你，但负责这块行为的 PM 或设计师，需要用他们的语言看。跑：

```text
/statechart what the user sees when they edit a note offline
```

[`/statechart`](../../skills/statechart/SKILL.md)画一张用户视角的 Mermaid 状态图，由 TLA+ 模型生成，所以图和被检查的模型不会各走各的。读者的规则（「离线时你永远看不到 Synced」）变成不变量。图上标出每个违反规则的状态，报告用读者的措辞给出到达它的最短路径。交付之前，agent 会在真实代码里复现每条 bug 路径，免得建模错误被当成 bug 交到读者手里。它还能把 Lean 4 证明编译成引理依赖流程图和证明树，标出未证明的缺口、失败的步骤、原生代码和自定义公理。

## 开 PR

```text
/poteto-mode open the pr. small ordered commits, evidence in the description.
```

[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.md)在 worktree 里干活，把改动 rebase 成一串小的、可合入的提交，清理 diff，把一份一分钟能读完的简报写成 PR 正文，然后以 ready 状态开 PR。叠后续 PR，比养一个越长越大的分支强。

## 用 Babysit 把 PR 推到可合并

PR 一开，阻塞项立刻开始攒：检查挂了、审查者留了评论、trunk 又往前走了。把这摊搅动交给 [Babysit 剧本](../../skills/poteto-mode/playbooks/babysit.md)：

```text
/poteto-mode babysit this pr. get it green.
```

Babysit 盯着 PR（GitHub 上用自带的 watcher，Origin CLI 可用时用它），按顺序处理阻塞项：先冲突，再审查线程，最后 CI。它从不 rebase，也从不 force-push。遇到冲突或 base 过期，它把需要 rebase 的分支交回给你。评论分诊带着怀疑，因为真发现和噪声混在同一份清单里，人和 bot 都会发。真发现就修；噪声就驳回，并把反证贴到线程上。只想问状态时，问得小一点，Babysit 直接回答，不启动整个循环：

```text
/poteto-mode check on pr 123. anything outstanding?
```

Babysit 停在可合并为止。哪怕全绿它也不合并，因为合并是另一个决定。

## 用 Shipping 合入 stack

全绿不等于安全。准备好合入了，就直说：

```text
/poteto-mode land the stack.
```

[Shipping 剧本](../../skills/poteto-mode/playbooks/shipping.md)在动任何东西之前，先逐个独立验证每个 PR。每个 PR 派一个全新的 agent 实地证明行为；评判改动的 agent，永远不是写改动的那个。然后 Shipping 只合入从底部开始连续验证通过的那一段，一次一个 PR，默认走 GitHub，Origin CLI 可用时走 Origin，并报告第一个断链的 PR。已验证的 PR 压在未验证的上面，就得等——合了它，等于把缺口一起拉进来。

下一篇：[在你睡觉时运行工作](./07-overnight.md)。
