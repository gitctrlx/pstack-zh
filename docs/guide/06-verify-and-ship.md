# 验证结果并开一个 PR

「它能编译」不是证据。[Prove It Works 原则](../../skills/principle-prove-it-works/SKILL.md)让 agent 在报告成功之前检查真实产物，而你的工作是让「真实产物」变得可检查。本页涵盖：陈述完成条件、审查一个测量数字、为你的 app 生成验证 skill、形式化验证一个测试很少触及的性质、开 PR，并推动它合并。

验证是大多数 agent 工作中最慢的一步，因为它是通常在等人的那一步。让 agent 能做它，你就不再是瓶颈。跳过它，运行更多 agent 只会让你有更多未检查的工作要审查。

![一架原型飞机飞过一条真实测试赛道，她用秒表计时，机器人拍摄并按清单核对这次运行；终端读作 verify: pass, evidence: captured。](./images/verification.jpg)

## 预先陈述完成条件

把完成意味着什么放进第一条提示词，用任何合适的措辞：

```text
/poteto-mode add json output to this command. text output stays byte-identical, the json parses, both run against the sample project. show me the evidence.
```

现在 agent 有三个它能运行的检查，而不是一个要满足的情绪。当回复回来时，它应该带着确切的命令和输出。如果一个检查没能运行，一个好的回复会说「inconclusive」。一个没有证据的自信回复是警告信号。

让检查与变更匹配：

- CLI 变更运行真实命令。
- UI 变更在运行中的 app 里走变更过的流程。当它必须逐像素匹配一个参考时，[Visual parity 剧本](../../skills/poteto-mode/playbooks/visual-parity.md)把截图与一个冻结基线做 diff，而不是靠眼睛判断。
- 解析器或迁移重放一个保存的输入。
- 性能变更比较前后的 profile。
- 存储变更读回写入的值。

把证明作为一个你可以自己检查的产物来索要：先失败然后通过的测试、一段前后对比视频、trace、截图。如果修复已经合并，在 main 上再次索要同样的检查。一个产物胜过一个看似合理的解释，因为你可以质疑它而无需重放整个运行。

对于一个你不完全信任的小 diff，[`/blast-radius`](../../skills/blast-radius/SKILL.md)找出它可能在别处弄坏什么。它找出让变更安全的那个事实，并通过运行代码来证明那个事实，而不是为它争辩。

## 用 `/benchmark-checklist` 审查一个测量数字

一个前后对比数字是最容易无意中弄错的证据。一个热缓存、一侧的 debug 构建，或从未在计时区域内运行的工作，都能产生一个令人信服的加速。在你报告或依据一个数字行动之前，输入：

```text
/benchmark-checklist vet the export speedup before it goes in the pr
```

[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 问七个问题，并为每个问题索要来自一次运行的证据：

1. 什么限制了这个数字，为什么它不是两倍？
2. 每一侧都按生产运行的方式调优运行了吗？
3. 结果是否打破了一个物理极限，比如磁盘带宽或核心数？
4. 有什么出错或返回了错误输出吗？
5. 它能在交替运行中复现吗，带中位数和范围？
6. 它在端到端上重要吗，在用户等待的路径上？
7. 工作真的发生在计时区域内吗？

裁决以更快、更慢、无可测量差异或 inconclusive 的形式回来，带运行次数、范围和限制因素。当它说不出限制因素或一侧未经调优运行时，它说 inconclusive。`/poteto-mode` 已经在 Perf issue 和 Hillclimb 剧本内运行这个清单，所以当你在它们之外测量了某物，或当别人的数字看起来太好时，你自己输入它。它是 [Explain the Number 原则](../../skills/principle-explain-the-number/SKILL.md)的工作形式。

## 创建一个项目验证 skill

上面的 UI bullet 隐藏了一个真实要求。agent 需要一种脚本化的方式来驱动你的 app。如果你的项目有一个，很好。如果没有，运行：

```text
/create-verification-skill
```

[`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 访谈仓库，而不是你。它弄清用户触摸什么、app 如何在本地启动、什么能驱动它（先是现有 harness，否则是浏览器和 CDP、一个 PTY，或纯 HTTP）、什么证据证明行为，以及两个实例能否并排运行。它只问你代码回答不了的。

它写入 `.cursor/skills/verify-<app>/`，面向 agent 的指令，带确切的 Launch、Doctor、Drive、Evidence 和 Cleanup 章节，一个为它发布的任何脚本而设的 Helpers 章节，外加 `features/` 下的一份功能地图，索引 app 做什么、什么结果证明每个功能能用。这个 skill 发布了一个[实作的功能地图示例](../../skills/create-verification-skill/references/feature-map-example/)，带 README 索引和每个功能一个文件，使用四个必需的 H2。在交出之前，生成器端到端地证明 skill 一次：启动、doctor 检查、驱动一个功能、捕获证据、清理，然后确认证据在清理后幸存。如果那个证明失败，不要用输出。

从那时起，「在 app 里验证它」是任何 agent 都能执行的步骤，在这个仓库里，无需设置对话。当你想要特定形式的证明时，在提示词里点名它：

```text
/poteto-mode build the bulk-archive action. use /verify-<app> to verify your changes and show me a video and screenshots as proof.
```

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

一旦 verify skill 能用，一个 [`/swarm`](../../skills/swarm/SKILL.md) 可以按功能地图条目拆分一次完整遍历并汇总结果。一群验证者也能在足够大的样本上确认一个性能胜利，或在 PR 交付前对 app 做 fuzz 找回归。

把验证 skill 当基础设施，而不是一次性用品。提交它，这样团队里的每个人和每个 agent 都以同样的方式驱动 app。然后[造杠杆](../../skills/principle-build-the-lever/SKILL.md)。当 agent 不断写一次性脚本来点遍 app 时，要求一个小的控制 CLI，让 skill 改为调用它。agent 花更少的 token，每次运行都变得可重复。一个 agent 用得好的 CLI 有这些特质：

- 几个可组合的命令，每个做真实工作，而不是许多单薄的命令。
- 任何破坏性操作上都有 `--dry-run` 选项。
- 子命令逐步揭示功能，而不是一次全部。
- 错误消息说该改做什么。
- 丰富的 `--help` 文本。
- 机器可读的输出，比如 JSON。

趁你在那里，也让 dev 设置可重复：种子数据、测试用户，以及一条每次都以同样方式把环境拉起来的命令。

## 让验证 skill 保持诚实

App 会变，功能地图会过期。至少每天运行一次这个，理想情况下来自一个定时自动化，这样没人需要记着：

```text
/maintain-verification-skill
```

[`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md) 审计生成的 skill：每个功能一个只读源码阅读者并行，然后一次实时遍历驱动每个已映射的功能。它恰好以三种结果之一结束。`clean` 意味着完整覆盖且无可交付。`changed` 意味着一个已证明修正的 PR，局限于验证 skill 自己的目录。`blocked` 点名阻塞者。它从不编辑产品代码。如果实时遍历抓到一个产品回归，它报告回归，而不是用一次文档编辑把它藏起来。

## 用形式化验证 skill 证明一个性质

一个验证 skill 证明你驱动的路径。有些 bug 活在没人驱动的路径上：两次重叠的重试、一个在写入中途过期的锁、一个乱序到达的状态变更。测试很少触及那些情形。对于这类 bug 代价高昂的代码，运行：

```text
/create-formal-verification-skill
```

[`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 从代码中挑选目标：代码做出的一个承诺，在那里破裂会伤害用户，而测试很少触及打破它的情形。它挑选最强的目标，而不是最容易验证的。点名一个区域或一个 bug，改为从那里开始：

```text
/create-formal-verification-skill the job lease and retry logic. a job must never run twice at once.
```

问题挑选工具。事件能否以坏顺序发生，适合对设计的一个小模型做模型检查，而 TLA+ 是在任何语言中做这件事的默认。代码是否对每个输入都行为正确，适合一个在代码上运行的验证器。如果没有验证器能在你的语言上运行，agent 会说明，并用生成的输入测试真实代码，而不是一个手写的函数模型。一个必须在每种规模下都成立的性质可能需要一个证明。agent 告诉你它选了哪个工具以及为什么。

它验证一个性质，并展示那个性质在代码的一个损坏变体上失败，因为一个你从未见过失败的检查什么都证明不了。当当前代码已经打破性质时，你得到反例，作为用你代码的术语表达的一小串步骤。性质保持原样陈述，所以发现保持为发现。产品代码不会变，除非你要求。

它写入一个项目本地 skill，告诉下一个 agent 一次变更是否触及被验证的代码、如何用一条命令运行检查，以及如何区分真 bug 和建模错误。在交出之前，生成器在一个打破性质的临时变更上遵循那个 skill 一次，检查必须抓住它。交接说明验证了什么、用什么工具和界限、检查发现了什么、以及它不覆盖什么。一个通过覆盖的是模型或界限，而不是整个系统。

这个 skill 还记录每个检查覆盖哪些代码，以及检查最后与之匹配的提交。跳过 skill 的合并和重构可能让检查在一个已消失代码的描述上通过。在它们之后，运行 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。它从代码更新验证，重跑它，展示每个更新的检查仍能失败，并告诉你每个失败是验证中的漂移还是代码中的 bug。

## 把行为展示为状态图

一个用模型术语表达的反例能说服你。拥有该行为的 PM 或设计师需要用他们的术语看到它。运行：

```text
/statechart what the user sees when they edit a note offline
```

[`/statechart`](../../skills/statechart/SKILL.md) 画一张用户所见的 Mermaid 状态图，由一个 TLA+ 模型生成，所以图片和被检查的模型不会漂移分开。读者的规则（「离线时你永远看不到 Synced」）成为不变量。图标记每个打破规则的状态，报告用读者的措辞给出到它的最短路径。在交接之前，agent 在真实代码中复现每条 bug 路径，这样建模错误就不会作为 bug 到达读者。它还把一个 Lean 4 证明编译为引理依赖流程图和证明树，标记未证明的缺口、失败的步骤、原生代码和自定义公理。

## 开 PR

```text
/poteto-mode open the pr. small ordered commits, evidence in the description.
```

[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.md)从一个 worktree 工作，把工作 rebase 成小的可合入提交，清理 diff，把一份一分钟简报写为正文，并以 ready 状态开 PR。叠起来的后续胜过一个不断长大的分支。

## 用 Babysit 把 PR 推动到可合并

一个打开的 PR 立刻开始收集阻塞者。检查失败、审查者评论、trunk 移动。把那种搅动交给 [Babysit 剧本](../../skills/poteto-mode/playbooks/babysit.md)：

```text
/poteto-mode babysit this pr. get it green.
```

Babysit 盯着 PR，在可用时用 GitHub 上捆绑的 watcher 或 Origin CLI，并按顺序处理阻塞者：冲突，然后审查线程，然后 CI。它从不 rebase 或 force-push。一个冲突或过期的 base 会带着需要 rebase 的分支回到你这里。评论分诊是怀疑的，因为人和 bot 把真发现和噪声放在同一份清单里。一个真发现得到修复，噪声被驳回并把反证发在线程上。当你只想要状态时，问得更小，Babysit 会回答而不启动循环：

```text
/poteto-mode check on pr 123. anything outstanding?
```

Babysit 停在可合并。它从不合并，哪怕一切都是绿的，因为合并是另一个决定。

## 用 Shipping 合入 stack

绿不等于安全。当你准备好合入时，就这么说：

```text
/poteto-mode land the stack.
```

[Shipping 剧本](../../skills/poteto-mode/playbooks/shipping.md)在武装任何东西之前独立验证每个 PR。每个 PR 一个全新 agent 实时证明行为，评判一次变更的 agent 永远不是写它的那个。然后 Shipping 只合入从底部开始的连续已验证段，一次一个 PR，默认通过 GitHub，或在 Origin 的 CLI 可用时通过 Origin，并报告第一个打破链条的 PR。一个坐在未验证 PR 之上的已验证 PR 会等待，因为合并它会把缺口拉到下面。

下一篇：[在你睡觉时运行工作](./07-overnight.md)。
