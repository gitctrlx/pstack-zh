# pstack

我是 [poteto](https://x.com/poteto)。我不是什么总裁或 CEO，不过我在 Meta、Netflix 和 Cursor 都曾参与开发规模达数百万行的代码库。我也是 React 核心团队的成员，参与开发和维护 React Compiler。

越来越多人觉得 AI 写出了太多粗制滥造的代码（slop）。我也这么想。我可不想像二十个人一起糊弄差事那样交付代码。光有产量、没有质量，毫无意义。想做得快，先把问题吃透。

**pstack 是我给出的答案。** 这套 skill 就是我每天在 Cursor 交付高质量代码时用的工具。它让 Cursor 像一支真正的工程团队那样工作。代码行数越多越好？恰恰相反。pstack 帮你写更少、质量更高的代码。

**有了 pstack，你就能放心地并行工作。** 先让一个 agent 把问题研究透，确认它能写出优质、可验证的代码，你才有底气并行推进多个任务。用 `poteto-mode` 同时启动多个 agent，就可以相信它们会在各自的工作中遵循严谨的工程原则。

**Cursor 让你兼取各家所长。** 每个前沿模型都有自己的长处和短板。pstack 可以搭配任何模型。事实上，我的很多 skill 会在同一工作流里使用多个模型，让它们各展所长。

欢迎 fork，继续改进，打造适合自己的版本。也欢迎提交 PR！

## 安装

> 以下命令和生成脚本说明来自上游。命令安装的是官方 pstack，未指定本中文仓库。下文提到的仓库根目录指 `cursor/plugins`。

```bash
/add-plugin pstack
```

在 Claude Code 里：

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

Claude Code 对第三方 marketplace 默认关闭自动更新，所以 pstack 会停留在你安装的版本。要打开它，运行 `/plugin`，打开 **marketplaces** 标签页，选中 `cursor-plugins`，选择 **enable auto-update**。要手动更新一次，运行 `claude plugin update pstack@cursor-plugins`。

Claude Code 会给插件命令和 agent 加前缀，所以 `/poteto-mode` 是 `/pstack:poteto-mode`。[Claude Code 适配器](./docs/harness/claude-code.md)映射了其余每个 Cursor 名称。在 Claude Code 里，`/pstack:setup-pstack` 把你的模型选择写到 `~/.claude/rules/pstack-models.md`，而需要 Cursor 专有功能（比如 bugbot 或 automations）的步骤会被跳过，并附一行说明。

Claude Code 安装的是上游仓库根目录下自动生成的 [`harness/pstack/`](https://github.com/cursor/plugins/tree/main/harness/pstack) 副本，其中包括这份 README 和指南。如果你在上游仓库修改了 pstack，请在仓库根目录运行 `node scripts/generate-pstack-harness-trees.mjs` 并提交生成结果。副本未同步会导致 CI 失败。

## 快速开始

两步：

1. 运行 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)，选一个推理预算，再选你要用的模型。
2. 只要在做需要严谨的事，就用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。

第一次来？[pstack 指南](./docs/guide/README.md)带你走完第一个真实任务，从安装和写提示词到验证和过夜运行。卡住了，或者不确定哪个 skill 合适？问 [`/poteto-help`](./skills/poteto-help/SKILL.md)。

其余 skill 按需使用，模式对应的 skill 会在需要时自动调用它们。默认情况下，代码任务（功能开发、重构、修复缺陷、性能优化和迭代调优）、文稿撰写和判断都交给 Opus 5.5，推理强度为 xhigh。所有角色的推理强度都不会超过 xhigh。除评审小组外，Fable 5.2 只在你明确指定它，或 Opus 5.5 按同一份任务说明尝试两次都失败后才会启用。默认评审小组由 Fable 5.2、Opus 5.5 和 Gemini 4 Neon 组成。这些配置都可以通过 [`/setup-pstack`](./skills/setup-pstack/SKILL.md) 调整。

## 用法

在任务开始时用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。它读你的请求，从一组剧本里挑一个，并在步骤需要时运行其他 skill。

在输入任务之前，先从 `/` 菜单里选 `/poteto-mode`，这样 Cursor 会把 skill 附到消息上。

### 直接用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)

这个 skill 是主要的捷径。只要需要 agent 做严谨的工程工作，我就用它。它自带二十二个剧本：

```
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro
first, then fix and verify.
```

```
/poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by
morning.
```

<details>
<summary>二十二个剧本</summary>

| 剧本 | 用于 |
|---|---|
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | 只读问题。x 是怎么工作的，y 为什么这样建，我们确定吗。 |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | 复现缺陷、定位根因，并用运行时证据修复。 |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | 追踪一处已测量的慢，并对照基线改进它。 |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | 持续、科学地把一个指标朝目标改进，循环提出假设并做前后测量，每个被接受的胜利一个提交。 |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | 从埋点诊断一个线上症状（泄漏、空闲 CPU 空转、glitch）。 |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | 诊断一个已捕获的性能分析产物（cpuprofile、trace、spindump、heap snapshot）。 |
| [feature](./skills/poteto-mode/playbooks/feature.md) | 新增或改变的行为，从一个命名的数据形态出发构建。 |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | 保持行为不变地改变结构或形态。 |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | 一个用完即弃的草图，用来低成本地做设计或行为决策，或靠观察来定夺一个经验性的分叉。 |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | 两种实现之间像素级精确的 UI 等价。 |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | 编写或编辑一个 SKILL.md。 |
| [eval](./skills/poteto-mode/playbooks/eval.md) | 盲测一个 skill 或提示词改动如何影响 agent 行为。 |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | 把一个 PR 或一个 stack 推进到可合并：冲突、评审串、CI。 |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | 独立验证一个绿色的 stack，然后把连续的已验证段自底向上合入，默认走 GitHub，有 origin 时走 origin。 |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | 不停顿地把一个长任务推进到完成。 |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | 把独立的 PR 运行到合并，每个 PR 一个负责人。swarm 验证每个代码就绪的 head，之后对 patch 的每次改动都得到一次全新检查。 |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | 不合并的 autopilot-full。为操作者构建并验证 PR 以供评审和合入，只把 PR 叠在它所依赖的 PR 上。 |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | 恢复或接手前一个 agent 进行中的工作。 |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | 干净地挂起进行中的工作，以便之后恢复。 |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | 跨阶段或跨堆叠 PR 的工作。 |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | 通过修剪已合并或已放弃的 worktree 和过期的 iOS 模拟器来回收磁盘，有安全门控。 |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.md) | 从小的有序提交打开一个就绪的 PR，带 conventional commits 标题和简报式正文。在每个其他剧本的结尾调用。 |

</details>



调用它时，它会：

1. 把你的任务匹配到一个[剧本](./skills/poteto-mode/playbooks/)，并打开一个 todo 列表，其首批条目就是剧本的步骤，逐字复制。
2. 在步骤触发时路由到其他 skill。
3. 写出 unslop 过的回复，为消费者和维护者而框定。

完整的规则和剧本在 [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.md)。

要让 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)跨轮次保持开启，从 `/` 菜单里选它，然后按 option+enter（Mac）或 alt+enter（Windows），而不是 enter。那会让它成为一个[自定义模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，Cursor 在 agents 窗口和 CLI 里提供它。它每一轮都留在上下文里，直到你退出该模式。普通的 enter 只把它附到一条消息上。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md)与 Cursor 的 `/loop` 命令配合得极好。你可以让 Cursor 工作很多小时而不牺牲严谨。

## skill

[`/poteto-mode`](./skills/poteto-mode/SKILL.md)会在步骤需要时替你运行其中大多数（`why`、`architect`、`arena`、`swarm`、`interrogate`、`unslop`、`no-comments`、`technical-writing`、`tdd` 和那些原则）。下表是给你想直接用某一个的时候看的：

```
/how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

```
/interrogate review this pr.
```

<details>
<summary>全部 skill</summary>

| skill | 何时用 |
|---|---|
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | 任何复杂任务的默认入口。 |
| [`/poteto-help`](./skills/poteto-help/SKILL.md) | 你刚接触 pstack，或不确定哪个 skill、剧本或原则合适。弄清你想做什么，回答那一部分，并递给你一条可以输入的提示词。只在你输入 `/poteto-help` 时运行。 |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | 你想让 agent 在开始前复述你的目标和问题。只在你输入 `/in-your-own-words` 时运行。 |
| [`/sharpen`](./skills/sharpen/SKILL.md) | 你想在发送前把一条提示词变深、而不是变大：顶尖专业人士会做而你没要求的、他们会从什么原材料出发、他们的方法和工具，以及一个结果正确的外部检查。交回重写后的提示词，它会要求 agent 对任何能用实验定夺的选择做原型，并把产品和偏好选择留给你。不做任务本身。只在你输入 `/sharpen` 时运行。 |
| [`/reframe`](./skills/reframe/SKILL.md) | 你说不出自己在建什么，所以没法清楚地向 agent 要求它。从你的文件和你自己的话出发。如果它们能描述不止一个问题，它列出可能的那两三个，并给出区分每个的标志，挑最可能的那个。然后给出 8 到 12 个专家术语，按它们会多大程度改变你所建的东西排序，每个都绑定到它所命名的你描述的那部分、以及一个它核查过链接的真实项目。从 2 或 3 个用别的名字解决了同一问题的邻近领域借术语，说明每个类比在哪里失效，然后用新词重写你的描述。只在你输入 `/reframe` 时运行。 |
| [`/how`](./skills/how/SKILL.md) | 你想看一个子系统如何工作的讲解。 |
| [`/why`](./skills/why/SKILL.md) | 你想知道为什么某样东西是这样建的。从记录、而非代码作答：引入它和之后每次改动的提交与 PR 讨论，以及当那条轨迹稀薄时的其他来源。引用作者写过的话，标明自己的推断，并说明记录没有回答什么。 |
| [`/recall`](./skills/recall/SKILL.md) | 你在开始或恢复工作，想从你自己的聊天历史和共享记录里重建你最近关于某个主题的上下文，交回一份紧凑的当前状态简报。 |
| [`/ketchup`](./skills/ketchup/SKILL.md) | 你想知道自你上一条消息以来这个聊天里变了什么，用大白话和小图呈现，每个等你拍板的条目都列出、且仅凭回复就能决定，即使那让回复变长。 |
| [`/ketchup-video`](./skills/ketchup-video/SKILL.md) | 你想要 `/ketchup` 的追赶简报做成一段带字幕的幻灯片短视频，等你拍板的事项以文字附在下面。 |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | 你有一个看起来很小的改动，想知道它还可能弄坏什么，并把那个让它安全的唯一事实用运行代码来证明，而不是断言。 |
| [`/architect`](./skills/architect/SKILL.md) | 你正要写跨越函数边界的代码，想先把调用方的用法、类型和模块形态定下来。 |
| [`/arena`](./skills/arena/SKILL.md) | 你想要对同一件事的 N 次并行尝试，然后抓取每份里最好的部分。 |
| [`/swarm`](./skills/swarm/SKILL.md) | 你想要 N 个并行 worker 跨不同切片或竞速，然后一份汇总报告。 |
| [`/interrogate`](./skills/interrogate/SKILL.md) | 你有一个 diff，想让不同模型试着攻破它，只保留运行能证明的发现。 |
| [`/automate-me`](./skills/automate-me/SKILL.md) | 你想要你自己的 `-mode` skill，从你实际的工作方式起草。 |
| [`/make-bot-ui`](./skills/make-bot-ui/SKILL.md) | 你想要一个页面或仪表盘，其按钮通过 webhook 唤醒一个 Grok Bot，包括 sender-key 交接和 Tailscale。 |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.md) | 你想选 pstack 每个角色用哪些模型。检测你的模型并写一条配置规则。 |
| [`/reflect`](./skills/reflect/SKILL.md) | 一个长任务落地了，你想把配方沉淀为一次 skill 编辑。 |
| [`/correct`](./skills/correct/SKILL.md) | 你老是在为同样的错误纠正 agent。挖掘历史找错误类别，在能奏效的最高层级修复每一个（架构，然后类型、lint 和 CI，然后测试，文档最后），并维护一张把每条规则与执行它的东西配对的表。 |
| [`/no-prose`](./skills/no-prose/SKILL.md) | 想精简写给 agent 的 Markdown 时使用。它会清点文档、规则和 skill，把可自动执行的要求落实到代码、类型、lint 或测试里。删除多余说明后，再用盲法消融实验筛掉其余无效内容。 |
| [`/teach`](./skills/teach/SKILL.md) | 你想真正理解一个改动或子系统，而不只是被总结。运行 how + why，编织出一份大白话讲解，逐图构建。 |
| [`/tdd`](./skills/tdd/SKILL.md) | 你在修一个 bug 且有一条低成本的本地测试路径。先写失败的测试，再写修复。 |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | 你跑了一个基准或测了一个加速或回归。在你报告或据此行动前审查这个数字（限制因素、调优、错误、重复运行、端到端相关性）。 |
| [`/no-comments`](./skills/no-comments/SKILL.md) | 在评审前剥掉注释；spawn Comment Sicko，修复被接受的发现，为声称的约束提供编码方案。 |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | 你在读或编辑 TypeScript。把类型系统纪律原则落到语法上。 |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | 没有自带剧本合适。为任务设计一个严谨、可审计的剧本。 |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | 你想要一条可评审的决策轨迹。把决策记到一个你可以提交的 tsv。 |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | 你的项目没有脚本化的方法来证明 app 行为。为任何语言或平台生成一个项目本地的 verify skill，带功能地图。 |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | 你的 verify skill 的功能地图已与 app 脱节。源头波次 + 一次实地运行，至多一个由已证明修正组成的 PR。 |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | 测试够不到那个会打破竞态、重试、状态机、解析器或 unsafe 代码的情形。用合适的工具验证一个性质，并生成一个项目本地 skill 在每次改动时复查它。 |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | 你形式化验证覆盖的代码自上次检查以来变了。更新模型、harness 或性质以匹配代码，重跑，并说明每个失败是验证的漂移还是代码的 bug。 |
| [`/statechart`](./skills/statechart/SKILL.md) | 拥有行为或证明的人需要看见它，而不是读一份规格。检查一个 TLA+ 模型或 Lean 4 证明，把它画成 mermaid，标出每处规则破坏或未证明的缺口，并给出到每个缺口的最短路径。 |
| [`/unslop`](./skills/unslop/SKILL.md) | 你在清理写作。移除 AI 痕迹。 |
| [`/bro`](./skills/bro/SKILL.md) | 你想让上一条消息用大白话重述，没有术语。 |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | 分层文档标准（Diátaxis + Google 开发者风格 + STE + Global English），用于文档、RFC、readme、PR 描述、提交信息。 |

</details>



### 示例

大多数时候我在任务开始时输入 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)，让它路由到一个剧本。其他 skill 在步骤需要时触发。有几个我会直接拿来用。


<details>
<summary>全部示例</summary>

```
bug fix:           /poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              /poteto-mode a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           /poteto-mode build a small feature behind a feature flag. verify it really works.
prototype:         /poteto-mode build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       /poteto-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /poteto-mode i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           /poteto-mode check on pr 123. anything outstanding?
visual parity:     /poteto-mode the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     /poteto-mode i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               /how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               /why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. /architect
                   this first.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
swarm:             /swarm check every package under packages/ against its check.sh. one worker per
                   package. one report.
interrogate:       /interrogate review this pr.
tdd:               /tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           /correct
no-prose:          /no-prose
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
automate-me:       /automate-me
help:              /poteto-help which skill should i use to review this branch?
```

</details>

## `poteto-agent` 和 Comment Sicko 子 agent

[`/poteto-mode`](./skills/poteto-mode/SKILL.md)运行在收到它的聊天里。那个聊天拥有剧本、todo 列表和每一次子 agent spawn。

pstack 还自带 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md)作为运行期间 spawn 的委派者的包装。它在做任何工作前完整读 `poteto-mode`，包括其内联的原则索引。用 `generalPurpose` 替代会跳过那次阅读并导致漂移。不要 spawn `poteto-agent` 来运行剧本本身。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md)和 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md)通过同一个包装路由。

pstack 还自带 [Comment Sicko](./agents/comment-sicko.md)，一个只读的注释评审者，以 `subagent_type: "comment-sicko"` 提供。通常通过 [`/no-comments`](./skills/no-comments/SKILL.md)调用它，而不是直接调用。

## 原则

二十四个短 skill，每个一条原则。`poteto-mode` 内联索引它们，并在任务开始时读那个索引。独立文件在那里，是为了让其他 skill 能按名引用一条原则，也为了让索引能指向每条的完整规则。

<details>
<summary>全部二十四条原则</summary>

| 原则 | 组别 | 规则 |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | core | 偏向删除和能解决问题的最小改动。 |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | core | 在写逻辑前应用：选核心类型和数据结构、安排脚手架与功能的顺序、问并发的行动者共享什么。把数据结构弄对，下游代码就会变得显而易见。 |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | core | 仿佛该需求从第一天起就是一个基础假设那样重新设计，而不是把它外挂上去。 |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | core | 当两个或更多共享同一前提的修复在同一道门上失败时应用。把前提写下来，在你写下一个假设它的修复前直接测试它。 |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | core | 先移除死重、冗余的验证器和 stub 引用，再在更简单的基座上构建。 |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | core | 数问题与答案之间的层数，以及读者脑中的隐藏状态；折叠只有一个调用方的包装，缩小可变作用域。 |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | core | 在有明确阶段边界的计划重写和迁移中应用。收敛到目标架构；不要用一次性的兼容代码保住平滑的中间状态。 |
| [experience-first](./skills/principle-experience-first/SKILL.md) | core | 选用户的愉悦而非实现的方便；交付更少但打磨过的功能，胜过更多粗糙的。 |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | core | 在定夺前构建 2-3 个竞争的原型并并排比较。 |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | core | 应用于任何非平凡的工作，不只是批量工作：编辑、迁移、分析、检查。构建那个做这件事或证明这件事的工具（codemod、脚本、生成器，或一个你的子 agent 遵循的 skill），而不是手工干。工具是评审者可以重跑的产物。 |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | architecture | 把领域编码进一个结构，而不是散落的条件判断。 |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | architecture | 把守卫集中在系统边界（CLI、config、网络、外部 API）；信任内部类型，让业务逻辑保持纯函数。 |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | architecture | 让非法状态不可表示，给语义原语打品牌，在边界解析外部数据，穷尽变体，从权威 schema 派生。 |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | architecture | 无论先前运行完成到哪一步，都收敛到同一终态。 |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | 在同一波里迁移调用方并删除旧 API，而不是保留兼容层。 |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | 先消除共享；只在单个共享写入者是真实不变式时才结构化地串行化。 |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | verification | 在完成任务后、宣布完成前应用。对照真实产物验证（运行功能、读实际值、检查 diff），而不是代理、自报或「它能编译」。 |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | verification | 把每个症状追溯到系统第一次出错的地方并在那里修复。一个守卫只有当它处理的状态是合法时才是修复。 |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | verification | 应用于多步工作（sweeps、迁移、成串的类似编辑）以及你如何堆叠提交和 PR。把工作拆成小的单元，每个都以可验证的状态结束，在下一个前检查每个，并安排交付顺序使序列能向评审者自证。 |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | verification | 当你写、改或保留一个测试时应用。断言代码的用户能观察到的东西，这样当那行为坏掉时测试失败，而只有内部变化时它继续通过。 |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | verification | 在你信任、报告或依据一个你测量的数字行动前应用：一个加速、一个回归、一个吞吐、一个延迟或一个 eval 结果。找出什么在限制它，并排除它测的不是你以为的那项工作。 |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | delegation | 把批量工作路由给子 agent；在主线程保留摘要，而不是原始载荷。 |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | delegation | 推进，呈现结果，让人事后纠偏；只为不可逆的动作保留确认。 |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | meta | 把规则编码为 lint、元数据标志、运行时检查或脚本，而不是更多文字。 |

</details>

## 这里不自带的

几个 `poteto-mode` 引用但不打包的东西：

- `/deslop` 和 `deslop` skill 在 `cursor-team-kit` 插件里交付。
- `control-cli`（用于 CLI 和 TUI）和 `control-ui`（用于浏览器、Electron、web）也在 `cursor-team-kit` 里交付。
- `/create-skill` 是 Cursor 内置的。Cursor 还自带一个内置的 `/autopilot` 来盯一个 PR。在 `poteto-mode` 内部，PR 状态请求改为走 [babysit 剧本](./skills/poteto-mode/playbooks/babysit.md)。

如果你想要全套，把 `cursor-team-kit` 和 pstack 一起安装。

## 为什么没有规划 skill？

Cursor 已经有一个很好的 plan mode，与 pstack 配合得很好。但就我个人而言，我不相信规划。最好的规格是代码。如果你确实想做计划，[`/poteto-mode`](./skills/poteto-mode/SKILL.md)覆盖它，但它不是默认。

## 把它变成你的

`poteto-mode` 是我的风格。你可能不想要一模一样的。

输入 [`/automate-me`](./skills/automate-me/SKILL.md)。它挖掘你最近的 transcript，从你实际的工作方式起草一个 `<your-name>-mode` skill，并在底层通过 pstack 路由。你保留 pstack 作为基座，最终在 `poteto-mode` 旁边拥有你自己的路由 skill。

模型也是可配置的。输入 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)。它检测你能访问的模型，并写一条小的始终应用的规则，把每个角色（代码、判断、评审面板）映射到一个模型。每个 skill 都读它，并在规则缺席时回退到合理的默认值，所以你只覆盖你想覆盖的。

默认值更新后，已有规则仍会沿用旧值。再次运行 `/setup-pstack` 时，它会更新能识别的旧默认值，保留其他与默认值不同的角色模型配置。要取消无法识别的固定设置，请先删除该角色对应的行或整个规则文件。

## automations

pstack 还自带一个休眠的 [benny automation 包](./automations/benny/)。benny 分诊 Slack 问题报告，然后用真实的 UI 证据复现并修复已确认的 bug。它的文件没有注册为斜杠 skill。

要设置它，把 Cursor 指向 [`FOR_AGENTS.md`](./automations/benny/FOR_AGENTS.md)。设置会把包复制进目标仓库的 `.cursor/automations/benny/`，在那里启用 pstack 以共享 skill，并把用户配置保持在复制的包之外。benny 运行在 Cursor automations 上，所以它只适用于 Cursor。

## 许可

MIT
