# pstack

> **简体中文版** · 上游：[cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)（作者 [poteto / Lauren Tan](https://x.com/poteto)，MIT 许可）· 同步自上游提交 `3f7f415`（plugin 0.15.51）· 翻译说明见 [TRANSLATION.md](./TRANSLATION.md)
>
> 60 个 skill、22 个剧本、完整指南已全部译为地道中文，可直接作为插件安装使用；示例提示词与触发短语保留英文。发现译文问题欢迎提 issue / PR。

我是 [poteto](https://x.com/poteto)。我不是什么总裁，也不是 CEO，不过我在 Meta、Netflix 和 Cursor 经手过几百万行代码。我也在 React 核心团队，参与构建和维护 React Compiler。

越来越多人觉得，AI 写的 slop 代码太多了。我同意。我不想像一支二十人的 slop 艺术家团队那样交付。光有吞吐、没有质量，不是我想要的。想快，先做深。

**pstack 就是我的答案。** 这正是我每天在 Cursor 交付高质量代码时用的那套 skill。它把 Cursor 变成一支真正的工程团队。目标不是把代码行数刷到最大，恰恰相反：pstack 帮你少写代码，但写得更好。

**pstack 让你敢于并行。** 当你能把单个 agent 做深、信得过它写出可验证的好代码，你才敢放心并行。用 `poteto-mode` 同时启动多个 agent，相信它们会把严谨的工程原则带进各自的工作里。

**Cursor 让你鱼与熊掌兼得。** 每个前沿模型都有长处和短板，pstack 搭配哪个都行。事实上，我的不少 skill 用多模型工作流，就是为了吃满每个模型独有的长处。

fork 它，改进它，把它变成你的。欢迎 PR！

## 安装

```bash
/add-plugin pstack
```

在 Claude Code 里：

```bash
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

Claude Code 对第三方 marketplace 默认不开自动更新，所以 pstack 会停在你装的那个版本。想打开：运行 `/plugin`，进 **marketplaces** 标签页，选中 `cursor-plugins`，选 **enable auto-update**。想手动更新一次，运行 `claude plugin update pstack@cursor-plugins`。

Claude Code 会给插件的命令和 agent 加前缀，所以 `/poteto-mode` 在那边是 `/pstack:poteto-mode`。其余 Cursor 名称怎么对应，看 [Claude Code 适配器](./docs/harness/claude-code.md)。在 Claude Code 里，`/pstack:setup-pstack` 会把你的模型选择写进 `~/.claude/rules/pstack-models.md`；需要 Cursor 专有功能（比如 bugbot 或 automations）的步骤会跳过，并留一行说明。

Claude Code 装的是 pstack 的生成副本，这份 readme 和指南都在里面，来源是仓库根目录的 [`harness/pstack/`](https://github.com/cursor/plugins/tree/main/harness/pstack)。改了 pstack 之后，在仓库根目录运行 `node scripts/generate-pstack-harness-trees.mjs`，把结果提交。生成副本过期，CI 就挂。

## 快速开始

两步：

1. 运行 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)，选推理预算，再选要用的模型。
2. 只要手头的事需要严谨，就用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。

第一次来？[pstack 指南](./docs/guide/README.md)会带你走完第一个真实任务：从安装、写提示词，到验证和过夜运行。卡住了，或者拿不准该用哪个 skill？问 [`/poteto-help`](./skills/poteto-help/SKILL.md)。

就这么多。其他 skill 都是看场景用的，mode skill 会在需要时替你调用。开箱默认：代码委派（feature、refactoring、bug fix、perf、hillclimb）、文稿和判断都走 xhigh 的 opus 5.5，没有角色跑在 xhigh 以上。评审面板之外，fable 5.2 只在两种情况下出场：你点名，或者同一份任务简报让 opus 5.5 跑了两次都失败。默认面板是 fable 5.2 / opus 5.5 / gemini 4 neon。这些都能用 [`/setup-pstack`](./skills/setup-pstack/SKILL.md) 改。

## 用法

任务一开始就用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)。它读你的请求，从一组剧本里挑一个，步骤需要时再运行其他 skill。

先从 `/` 菜单里选 `/poteto-mode`，再输入任务，这样 Cursor 会把 skill 附到消息上。

### 直接用 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)

这个 skill 是主捷径。只要需要 agent 做严谨的工程工作，我就用它。它自带二十二个剧本：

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
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | 只读的问题。x 是怎么工作的，y 为什么这么建，我们确定吗。 |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | 复现缺陷、定位根因，拿运行时证据来修。 |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | 追踪一处已经量到的慢，对照基线把它改快。 |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | 持续、科学地把一个指标往目标推：循环提假设、做前后测量，每次被接受的改进一个提交。 |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | 从埋点诊断线上症状（泄漏、空闲时 CPU 空转、glitch）。 |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | 诊断一份已经抓到的性能分析产物（cpuprofile、trace、spindump、heap snapshot）。 |
| [feature](./skills/poteto-mode/playbooks/feature.md) | 新增或改变行为，从一个命名好的数据形态出发构建。 |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | 行为不变，只改结构或形态。 |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | 用完即弃的草图，低成本地定设计或行为决策，或者靠观察定夺一个经验性的分叉。 |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | 两份实现之间像素级的 UI 等价。 |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | 写或改一个 SKILL.md。 |
| [eval](./skills/poteto-mode/playbooks/eval.md) | 盲测：改 skill 或提示词，会怎么影响 agent 的行为。 |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | 把一个 PR 或一摞 PR 推进到可合并：冲突、评审串、CI。 |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | 独立验证一摞绿色的 PR，再把连续验证通过的那一段自底向上合入；默认走 GitHub，有 origin 时走 origin。 |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | 不停顿地把一个长任务推到完成。 |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | 把相互独立的 PR 一路跑到合并，每个 PR 一个负责人。swarm 验证每个代码就绪的 head，之后 patch 每改一次，都重新检查一次。 |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | 不合并版的 autopilot-full。把 PR 构建、验证好，留给操作者评审和合入；PR 只叠在它所依赖的 PR 上。 |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | 恢复或接手上一个 agent 干到一半的工作。 |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | 干净地挂起干到一半的工作，方便之后恢复。 |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | 跨阶段、或跨一摞 PR 的工作。 |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | 回收磁盘：修剪已合并或已放弃的 worktree 和过期的 iOS 模拟器，带安全门控。 |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.md) | 用一串小的有序提交开一个就绪的 PR，标题走 conventional commits，正文写成简报式。每个其他剧本结尾都会调用它。 |

</details>



调用它时，它会：

1. 把任务匹配到一个[剧本](./skills/poteto-mode/playbooks/)，打开一个 todo 列表，开头几项就是剧本步骤，逐字复制。
2. 步骤触发时，路由到其他 skill。
3. 回复先 unslop，再按读者（使用者和维护者）来组织。

完整的规则和剧本在 [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.md)。

想让 [`/poteto-mode`](./skills/poteto-mode/SKILL.md) 跨轮次一直开着：从 `/` 菜单选它，按 option+enter（Mac）或 alt+enter（Windows），别按 enter。这样它就成了[自定义模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，Cursor 在 agents 窗口和 CLI 里都提供。每一轮它都留在上下文里，直到你退出模式。普通 enter 只把它附到一条消息上。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 和 Cursor 的 `/loop` 命令配合极好。你可以让 Cursor 连着工作很多小时，严谨一点不打折。

## skill

大多数 skill，[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 会在步骤需要时替你运行（`why`、`architect`、`arena`、`swarm`、`interrogate`、`unslop`、`no-comments`、`technical-writing`、`tdd`，还有那些原则）。下表是给你想直接用某一个时看的：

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
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | 任何非平凡任务的默认入口。 |
| [`/poteto-help`](./skills/poteto-help/SKILL.md) | 你刚接触 pstack，或拿不准该用哪个 skill、剧本或原则。它先弄清你想做什么，回答那一部分，再递给你一条可以直接输入的提示词。只在你输入 `/poteto-help` 时运行。 |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | 你想让 agent 动手前先复述你的目标和问题。只在你输入 `/in-your-own-words` 时运行。 |
| [`/sharpen`](./skills/sharpen/SKILL.md) | 发送前把提示词做深，而不是做大：顶尖专业人士会做、而你没要求的事；他们会从什么原材料出发；他们的方法和工具；还有一个能从外部确认结果对错的检查。它交回重写后的提示词——凡是能用实验定夺的选择，都要求 agent 先做原型；产品和偏好层面的选择留给你。它不做任务本身。只在你输入 `/sharpen` 时运行。 |
| [`/reframe`](./skills/reframe/SKILL.md) | 你说不清自己在建什么，自然也没法向 agent 说清。从你的文件和你自己的话出发。如果这些话能对应不止一个问题，它列出可能的两三个，标出区分彼此的标志，挑最可能的那个。然后给出 8 到 12 个专家术语，按「会多大程度改变你建的东西」排序；每个术语都绑到你描述中它所命名的那部分，并附一个它核查过链接的真实项目。它还会从 2 或 3 个邻近领域借术语——那些领域用别的名字解决了同一个问题——说明每个类比在哪里失效，最后用新词重写你的描述。只在你输入 `/reframe` 时运行。 |
| [`/how`](./skills/how/SKILL.md) | 你想看某个子系统是怎么工作的讲解。 |
| [`/why`](./skills/why/SKILL.md) | 你想知道某样东西为什么这么建。它从记录作答，不从代码作答：引入它、以及之后每次改动的提交和 PR 讨论；轨迹太薄时再看其他来源。它引用作者写过的话，标明哪些是自己的推断，也说明记录没回答什么。 |
| [`/recall`](./skills/recall/SKILL.md) | 你在开始或恢复工作，想从自己的聊天历史和共享记录里重建某个主题的近期上下文，拿到一份紧凑的现状简报。 |
| [`/ketchup`](./skills/ketchup/SKILL.md) | 你想知道自上一条消息以来，这个聊天里变了什么。用大白话和小图呈现；每个等你拍板的事项都列出来，只看回复就能决定，哪怕回复因此变长。 |
| [`/ketchup-video`](./skills/ketchup-video/SKILL.md) | 你想要 `/ketchup` 的追赶简报做成带字幕的幻灯片短视频，等你拍板的事项以文字附在下面。 |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | 你有一个看起来很小的改动，想知道它还可能弄坏什么；并把「它为什么安全」的那一个关键事实用运行代码证明，而不是嘴上断言。 |
| [`/architect`](./skills/architect/SKILL.md) | 你正要写跨函数边界的代码，想先把调用方的用法、类型和模块形态定下来。 |
| [`/arena`](./skills/arena/SKILL.md) | 你想要对同一件事的 N 次并行尝试，然后取每份里最好的部分。 |
| [`/swarm`](./skills/swarm/SKILL.md) | 你想要 N 个并行 worker 分头处理不同切片、或竞速，然后汇总成一份报告。 |
| [`/interrogate`](./skills/interrogate/SKILL.md) | 你有一个 diff，想让不同模型试着攻破它，只保留运行能证明的发现。 |
| [`/automate-me`](./skills/automate-me/SKILL.md) | 你想要自己的 `-mode` skill，按你实际的工作方式起草。 |
| [`/make-bot-ui`](./skills/make-bot-ui/SKILL.md) | 你想要一个页面或仪表盘，按钮通过 webhook 唤醒一个 Grok Bot，包括 sender-key 交接和 Tailscale。 |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.md) | 你想选 pstack 每个角色用哪些模型。它检测你的模型，写一条配置规则。 |
| [`/reflect`](./skills/reflect/SKILL.md) | 一个长任务落地了，你想把这次的配方沉淀成一次 skill 编辑。 |
| [`/correct`](./skills/correct/SKILL.md) | 你总在为同样的错误纠正 agent。它挖掘历史、归类错误，在能奏效的最高层级逐个修复（先架构，再类型、lint 和 CI，再测试，文档最后），并维护一张表，把每条规则和执行它的东西配对。 |
| [`/no-prose`](./skills/no-prose/SKILL.md) | 你想砍掉面向 agent 的 markdown 膨胀。它清点文档、规则和 skill，把可执行的声明换成代码、类型、lint 或测试，删掉死散文，丢弃没通过盲测消融的存活文本。 |
| [`/teach`](./skills/teach/SKILL.md) | 你想真正理解一个改动或子系统，而不只是看个总结。它跑 how + why，编织出一份大白话讲解，一张图一张图地搭。 |
| [`/tdd`](./skills/tdd/SKILL.md) | 你在修 bug，且有一条便宜的本地测试路径。先写失败的测试，再写修复。 |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | 你跑了基准，或测了加速、回归。在报告或据此行动前，先审查这个数字（限制因素、调优、误差、重复运行、端到端相关性）。 |
| [`/no-comments`](./skills/no-comments/SKILL.md) | 评审前剥掉注释；spawn Comment Sicko，修复被接受的发现，为声称的约束给出编码方案。 |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | 你在读或改 TypeScript。把类型系统纪律落到语法上。 |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | 没有现成剧本合用。为任务设计一个严谨、可审计的剧本。 |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | 你想要一条可评审的决策轨迹。把决策记进一个可以提交的 tsv。 |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | 你的项目没有脚本化手段证明 app 行为。为任何语言或平台生成一个项目本地的 verify skill，带功能地图。 |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | 你的 verify skill 的功能地图和 app 脱节了。先扫一波源码，再实地跑一次，至多产出一个由已证明修正组成的 PR。 |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | 测试够不到那个会打破竞态、重试、状态机、解析器或 unsafe 代码的情形。用合适的工具验证一个性质，并生成一个项目本地 skill，每次改动时复查。 |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | 形式化验证覆盖的代码自上次检查后变了。更新模型、harness 或性质以匹配代码，重跑，并说明每个失败是验证漂移还是代码 bug。 |
| [`/statechart`](./skills/statechart/SKILL.md) | 拥有行为或证明的人需要看见它，而不是读规格。它检查 TLA+ 模型或 Lean 4 证明，画成 mermaid，标出每处规则破坏或未证明的缺口，并给出到每个缺口的最短路径。 |
| [`/unslop`](./skills/unslop/SKILL.md) | 你在清理写作。去掉 AI 痕迹。 |
| [`/bro`](./skills/bro/SKILL.md) | 你想让上一条消息用大白话重述，不带术语。 |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | 分层文档标准（Diátaxis + Google 开发者风格 + STE + Global English），用于文档、RFC、readme、PR 描述、提交信息。 |

</details>



### 示例

大多数时候，我在任务开始时输入 [`/poteto-mode`](./skills/poteto-mode/SKILL.md)，让它路由到某个剧本。其他 skill 在步骤需要时触发。有几个我会直接拿来用。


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

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 运行在收到它的那个聊天里。剧本、todo 列表和每一次子 agent spawn，都归那个聊天管。

pstack 还自带 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md)，作为运行期间 spawn 出去的委派者的包装。它动手前会把 `poteto-mode` 完整读一遍，包括内联的原则索引。换成 `generalPurpose` 就会跳过这遍阅读，然后漂移。别 spawn `poteto-agent` 来跑剧本本身。

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 和 [`subagent_type: "poteto-agent"`](./agents/poteto-agent.md) 走同一个包装路由。

pstack 还自带 [Comment Sicko](./agents/comment-sicko.md)，一个只读的注释评审者，以 `subagent_type: "comment-sicko"` 提供。通常通过 [`/no-comments`](./skills/no-comments/SKILL.md) 调用它，不直接调用。

## 原则

二十四个短 skill，一条原则一个。`poteto-mode` 把它们内联索引，任务开始时读这个索引。独立文件留着，是为了让其他 skill 能按名引用某条原则，也让索引能指向每条的完整规则。

<details>
<summary>全部二十四条原则</summary>

| 原则 | 组别 | 规则 |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | core | 偏向删除，偏向能解决问题的最小改动。 |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | core | 写逻辑前先用：选核心类型和数据结构，排好脚手架与功能的先后，问清并发的行动者共享什么。数据结构对了，下游代码自然就清楚了。 |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | core | 仿佛这个需求从第一天起就是基础假设那样重新设计，而不是事后外挂上去。 |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | core | 两个或更多共享同一前提的修复都倒在同一道门上时用。把前提写下来，在写下一个依赖它的修复前，直接测它。 |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | core | 先去掉死重、冗余的验证器和 stub 引用，再在更简单的底座上构建。 |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | core | 数一数问题与答案之间隔了几层，读者脑子里藏了多少状态；折叠只有一个调用方的包装，缩小可变作用域。 |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | core | 用于阶段边界明确的计划内重写和迁移。直奔目标架构；别用一次性的兼容代码去保中间状态平滑。 |
| [experience-first](./skills/principle-experience-first/SKILL.md) | core | 选用户的愉悦，不选实现的方便；少交付几个打磨过的功能，胜过多交付几个粗糙的。 |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | core | 定夺前先建 2-3 个相互竞争的原型，并排比较。 |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | core | 适用于任何非平凡工作，不只是批量活：编辑、迁移、分析、检查。造一个能干这事、或证明这事的工具（codemod、脚本、生成器，或一个子 agent 照着做的 skill），别手工干。工具就是评审者能重跑的产物。 |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | architecture | 把领域编码进一个结构，而不是散落的条件判断。 |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | architecture | 守卫集中放在系统边界（CLI、config、网络、外部 API）；内部类型可信，业务逻辑保持纯函数。 |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | architecture | 让非法状态无法表示；给语义原语打品牌；在边界解析外部数据；穷尽变体；从权威 schema 派生。 |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | architecture | 不管之前的运行完成到哪一步，都收敛到同一终态。 |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | 同一波里迁移调用方并删掉旧 API，别留兼容层。 |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | 先消除共享；只有当单个共享写入者是真实不变式时，才结构化地串行化。 |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | verification | 任务做完、宣布完成前用。对照真实产物验证（跑功能、读实际值、看 diff），不看代理指标、不听自报、不拿「能编译」充数。 |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | verification | 每个症状都追溯到系统第一次出错的地方，在那里修。守卫只有在它处理的状态本身合法时，才算修复。 |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | verification | 用于多步工作（sweeps、迁移、成串的同类编辑），也用于你怎么堆叠提交和 PR。把工作拆成小单元，每个都以可验证的状态收尾，做下一个前先检查上一个；交付顺序排得让整个序列能向评审者自证。 |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | verification | 写、改或保留测试时用。断言代码用户能观察到的东西：行为坏了测试就失败，只有内部变了测试照常通过。 |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | verification | 信任、报告或依据一个你测的数字行动前用：加速、回归、吞吐、延迟或 eval 结果都算。找出什么在限制它，并排除它测的其实不是你以为的那项工作。 |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | delegation | 批量活路由给子 agent；主线程只留摘要，不留原始载荷。 |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | delegation | 先推进，呈现结果，让人事后纠偏；确认只留给不可逆的动作。 |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | meta | 把规则编码成 lint、元数据标志位、运行时检查或脚本，而不是再写一段文字。 |

</details>

## 这里不自带的

有几样东西 `poteto-mode` 会引用，但不打包：

- `/deslop` 和 `deslop` skill 在 `cursor-team-kit` 插件里交付。
- `control-cli`（管 CLI 和 TUI）和 `control-ui`（管浏览器、Electron、web）也在 `cursor-team-kit` 里。
- `/create-skill` 是 Cursor 内置的。Cursor 还内置了一个 `/autopilot`，用来盯 PR。在 `poteto-mode` 内部，查 PR 状态的请求改走 [babysit 剧本](./skills/poteto-mode/playbooks/babysit.md)。

想要全套，就把 `cursor-team-kit` 和 pstack 一起装。

## 为什么没有规划 skill？

Cursor 已经有一个很好的 plan mode，和 pstack 配合得很好。但就我个人而言，我不信规划。最好的规格是代码。你要是确实想做计划，[`/poteto-mode`](./skills/poteto-mode/SKILL.md) 能覆盖，但它不是默认。

## 把它变成你的

`poteto-mode` 是我的风格。你未必想要一模一样的。

输入 [`/automate-me`](./skills/automate-me/SKILL.md)。它挖掘你最近的 transcript，按你实际的工作方式起草一个 `<your-name>-mode` skill，底层通过 pstack 路由。pstack 还是你的底座，你另外多了一个和 `poteto-mode` 并列的、属于自己的路由 skill。

模型也能配。输入 [`/setup-pstack`](./skills/setup-pstack/SKILL.md)。它检测你能访问的模型，写一条小的、始终生效的规则，把每个角色（代码、判断、评审面板）映射到一个模型。每个 skill 都读这条规则；规则不在时回退到合理的默认值。所以你只覆盖想覆盖的。

默认值变了之后，变化前写的那条规则仍会钉住旧默认值，直到你再跑一次 `/setup-pstack`。那次运行会替换它认得出的旧默认值，保留模型与默认值不同的其他角色。想去掉一个它认不出的钉子，先删掉那个角色那一行，或者删掉整个文件。

## automations

pstack 还自带一个休眠的 [benny automation 包](./automations/benny/)。benny 先分诊 Slack 上的问题报告，再拿真实的 UI 证据复现并修复已确认的 bug。它的文件没有注册为斜杠 skill。

设置时，把 Cursor 指向 [`FOR_AGENTS.md`](./automations/benny/FOR_AGENTS.md)。设置过程会把这个包复制进目标仓库的 `.cursor/automations/benny/`，在那里启用 pstack 以共享 skill，并把用户配置放在复制出的包之外。benny 跑在 Cursor automations 上，所以只适用于 Cursor。

## 许可

MIT
