---
name: poteto-help
description: 带用户完成 pstack 的安装配置和 /poteto-mode 入门，并帮他为手头的任务挑对 skill、剧本或原则。输入 /poteto-help 加上问题即可。
disable-model-invocation: true
---

# Poteto help

回答用户关于 pstack 的问题，给他一条可以直接发出去的提示词，再附上答案出自哪个文件的链接。用户问的是「怎么做」，就别直接动手——跑一次 pstack 是真金白银的 token，让他自己发那条提示词。

如果消息本身就是派活，比如「用 pstack 修这个 bug」，那不是求助。读 [`poteto-mode`](../poteto-mode/SKILL.md)，按它把活干完，顺带提一句：设成 Custom Mode 就能让它一直开着。

这个文件是张索引表：问题对应哪个 skill、哪页指南。细节都在那些文件里。引用前先读你要指过去的文件；它和这张表对不上时，以它为准。表里的链接指向已安装的插件，用户未必打得开，所以给公开地址：`https://github.com/cursor/plugins/blob/main/pstack/` 后面接文件路径。

## 先弄清他要什么

从消息和上下文判断需求。已经点明场景的，比如「哪个 skill 审查 PR？」，直接去对应小节。还看不出来，就问一道多选题，只答他选的那一节：

- 完成设置
- 用 `/poteto-mode` 开始一个任务
- 为某个场景挑一个 skill
- 修复一次跑偏的运行
- 把 pstack 变成我自己的

有几个状态会影响答案，先查，只在确实影响时才提：

- 没有 `~/.cursor/rules/pstack-models.mdc`，说明他还没跑过 `/setup-pstack`，每个角色都在用默认模型。
- 项目里没有 `verify-*` skill 或其他 app harness，说明 agent 没法用脚本驱动 app。问题涉及「怎么证明改动有效」时，提 `/create-verification-skill`。
- 项目里没有形式化验证 skill，说明测试够不着的属性没人查。问题涉及竞态、不变量这类测试很少命中的情况时，提 `/create-formal-verification-skill`。如果已经有，而它覆盖的代码在记录的最后同步提交之后又改过，问题又正好碰到那块代码，就提 `/maintain-formal-verification-skill`。

模型规则缺失、而且这事要紧时，问他要不要现在就给每个角色选模型、定推理预算。要紧的情形：他是新手、问题关乎设置或成本、或者答案取决于跑哪些模型。每个对话最多问一次；需求也不清楚的话，两道题一起问。给两个选项：

- 现在：把 `/setup-pstack` 给他输入，同时把他的问题也答了。
- 以后：先答问题，再加一句：跑 `/setup-pstack` 之前，每个角色都用默认模型。

## 完成设置

1. 在聊天里输入 `/add-plugin pstack` 安装，或者从侧边栏的 Customize 里装。
2. 跑 [`/setup-pstack`](../setup-pstack/SKILL.md)。它会问推理预算、给每个角色配模型、写一条规则，规则对新聊天生效。之后它会各问一次要不要给项目生成验证 skill 和形式化验证 skill，项目里已经有的就不问。
3. 拿一个真任务开工：`/poteto-mode` 加上目标，再加一个能判通过或失败的检查。

装完什么都不会变，直到用户主动调用某个 skill。能从用户的话里自动加载的只有 `/setup-pstack`。细节见 [README](../../README.md) 和[指南第 1 页](../../docs/guide/01-setup.md)。可以提出陪他一起写第一条提示词，方法见 [`references/prompting.md`](references/prompting.md)。

他要是担心成本，就讲清 token 花在哪、怎么省。pstack 额外的开销在子 agent 和审查面板上。重跑 `/setup-pstack`，选小一点的预算或便宜些的模型。角色设成 `auto` 或 `inherit-parent` 时跟聊天用同一个模型，聊天跑 Auto 或便宜模型时就省。面板名单越短，子 agent 越少，一个条目一个。`/poteto-mode` 留给真正需要严谨的活。

pstack 是为 Cursor 做的，也能装进 Claude Code：先 `/plugin marketplace add cursor/plugins`，再 `/plugin install pstack@cursor-plugins`。在那边每个命令都带 `pstack:` 前缀，比如 `/pstack:poteto-mode`。[Claude Code 适配说明](../../docs/harness/claude-code.md) 列了名字对照；需要 Cursor 独有功能的步骤（比如 Bugbot、Automations）会跳过，并留一行说明。

其他工具也能读这些 skill，因为用的是 Agent Skills 格式。但多数工作流 skill（包括 `/poteto-mode`、`/how`、`/teach`）会派生 Cursor 子 agent，有的还按角色配模型，Custom Modes 和 `/loop` 也是 Cursor 的功能，所以这些部分在别的工具里可能跑不起来。

## 用 `/poteto-mode` 开始一个任务

`/poteto-mode` 会把任务匹配到一个剧本，把剧本的步骤抄进 todo 列表，步骤需要哪个 skill 就跑哪个。好提示词只说两件事：目标是什么、怎么算做完。不要自己列 skill——手写的顺序很容易把剧本本来会保留的步骤漏掉或排错。帮他写提示词之前，先读 [`references/prompting.md`](references/prompting.md)。例子见[指南第 2 页](../../docs/guide/02-poteto-mode.md)。

`/poteto-mode` 能不能一直开着，取决于他怎么启动：

- 对着 `/poteto-mode` 按 Enter，skill 只挂在这一条消息上，聊着聊着就淡了。
- Mac 上 Option+Enter、Windows 上 Alt+Enter，或者在 skill 条目里选 Use as Mode，就变成 Custom Mode：每一轮都在上下文里，直到他主动退出；闲聊的轮次它不掺和。
- Cursor 的文档只在 Agents Window 和 CLI 里提了 Custom Modes。其他地方，每个新任务都以 `/poteto-mode` 开头。

聊到这个时，附上 [Cursor 的 skills 文档](https://cursor.com/docs/skills)。聊天中途说一句「new task」，模式就会重新匹配一个剧本。剧本步骤派生的子 agent，`/poteto-mode` 本来就用 `poteto-agent`；你自己派子 agent 也想带同样的风格，就用 `subagent_type: "poteto-agent"` 派生。

## 挑一个 skill

默认答案是 `/poteto-mode`，步骤需要时它会把其他大多数 skill 都跑起来。只有当用户想要的比剧本给的多、或少时，才直接点名某个 skill。推荐之前先读那个 skill，再给一条示例提示词。

| 用户想要 | Skill |
|---|---|
| 严谨地做任何不简单的任务 | [`/poteto-mode`](../poteto-mode/SKILL.md) |
| 动手前先确认 agent 真懂了他的目标和问题 | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| 发出前把提示词改深、而不是改大：顶尖行家会补什么、他的原材料和方法、再加一道外部核查。只返回改好的提示词，不做任务本身 | [`/sharpen`](../sharpen/SKILL.md) |
| 学会他正在做的东西的行话，包括从邻近领域借来的词，每个出处都核查过，再用这些词重写他的描述 | [`/reframe`](../reframe/SKILL.md) |
| 搞清代码现在怎么运转，或者新代码该放哪 | [`/how`](../how/SKILL.md) |
| 搞清代码为什么长这样，或者某个数字哪来的 | [`/why`](../why/SKILL.md) |
| 用大白话讲清一个改动或子系统 | [`/teach`](../teach/SKILL.md) |
| 跟上自己最近在某个主题上的工作 | [`/recall`](../recall/SKILL.md) |
| 跟上这个聊天自他上一条消息以来发生了什么：大白话加小图示，等他拍板的事项全列出来，光看回复就能定 | [`/ketchup`](../ketchup/SKILL.md) |
| 像 `/ketchup` 一样跟进度，但做成带字幕的幻灯片短视频，等拍板的事项以文字附在下方 | [`/ketchup-video`](../ketchup-video/SKILL.md) |
| 看清一个小 diff 会在它之外弄坏什么 | [`/blast-radius`](../blast-radius/SKILL.md) |
| 写跨函数边界的代码之前，先把类型和模块形状定下来 | [`/architect`](../architect/SKILL.md) |
| 同一份任务简报跑出多个方案，合并成最好的一个 | [`/arena`](../arena/SKILL.md) |
| 把检查拆成几片并行跑，或者让多个 worker 竞速，都用云 agent | [`/swarm`](../swarm/SKILL.md) |
| 让不同模型审查 diff，想方设法把它攻破 | [`/interrogate`](../interrogate/SKILL.md) |
| 有便宜的本地测试时，测试先行修 bug | [`/tdd`](../tdd/SKILL.md) |
| 给 `.ts` 或 `.tsx` 的活套上 TypeScript 规则 | [`/typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| 审查前先剥掉注释，审查的人没写过这些注释 | [`/no-comments`](../no-comments/SKILL.md) |
| 清掉文字里的 AI 腔 | [`/unslop`](../unslop/SKILL.md) |
| 按规范写文档、RFC、README、PR 描述或提交信息 | [`/technical-writing`](../technical-writing/SKILL.md) |
| 把上一条回复用大白话再听一遍 | [`/bro`](../bro/SKILL.md) |
| 给 agent 一条用脚本驱动 app、证明行为的路 | [`/create-verification-skill`](../create-verification-skill/SKILL.md) |
| 让验证 skill 和它的功能地图跟 app 重新对齐 | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| 形式化验证竞态、不变量等测试很少碰到的属性 | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| 覆盖的代码改过之后，让形式化验证重新对齐，并判断失败是漂移还是真 bug | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| 把 TLA+ 模型或 Lean 4 证明画成 Mermaid 图，标出到每处规则被打破、每个未证缺口的最短路径 | [`/statechart`](../statechart/SKILL.md) |
| 汇报或采信一个性能数字之前，先核查它 | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| 跑一个大型或跨模块的改动，或者先走开、回来再审查的改动 | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| 运行中记决策日志，事后复盘 | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| 给每个角色选模型、定推理预算 | [`/setup-pstack`](../setup-pstack/SKILL.md) |
| 把自己的工作习惯做成一个个人模式 skill | [`/automate-me`](../automate-me/SKILL.md) |
| 把刚做完的任务学到的东西，变成对 skill 的修改 | [`/reflect`](../reflect/SKILL.md) |
| 让 agent 不在这个仓库里重复犯同样的错 | [`/correct`](../correct/SKILL.md) |
| 审计写给 agent 看的文字：能执行的规则换成代码和检查，剩下的用盲化消融剪掉 | [`/no-prose`](../no-prose/SKILL.md) |
| 做一个页面，点按钮能通过 webhook 唤醒 Grok Bot | [`/make-bot-ui`](../make-bot-ui/SKILL.md) |
| 在 pstack 里找方向 | `/poteto-help` |

旁边有 skill 目录没进这张表，就读它的 frontmatter，按描述指路。`principle-*` 目录在下面讲原则的部分。

容易混的几对：

- `/how` 讲代码在做什么，`/why` 讲为什么这么做，`/teach` 跑其中一个或两个，再用大白话讲给你听。
- `/arena` 给每个 worker 同一份简报，合并各家最好的部分。`/swarm` 把活拆成片、或办一场竞速，最后交一份报告。
- `/interrogate` 审查 diff 本身。`/blast-radius` 找 diff 之外会坏的地方，并证明让这次改动安全的那条关键事实。
- `/recall` 跨最近几个聊天重建上下文。`/ketchup` 只管这个聊天里他上一条消息之后的部分。接着某个具体聊天或分支往下做，那是 Session pickup 剧本。
- `/figure-it-out` 设计一次严谨的运行。Autonomous run 剧本是把一个任务一路推到完成条件。
- `/correct` 从 agent 反复犯的错出发，把修复固化下来。`/no-prose` 自上而下审计现有的文档、规则和 skill，删掉过不了盲化消融的文字。

不在 pstack 里的：

- `/deslop`、`control-cli`、`control-ui` 在 `cursor-team-kit` 插件里。
- `/loop` 和 `/create-skill` 是 Cursor 内置的。
- pstack 没有 `/orchestrate`。斜杠菜单里要是出现它，那是别的插件带的。

## 剧本与原则

剧本是 `/poteto-mode` 内部的步骤清单，不是 skill，所以没有斜杠命令。在 `/poteto-mode` 里，描述任务就会自动选中一个；下面这些说法可以直接点名：

- 「babysit this pr」或「check on pr 123」跑 Babysit。它把 PR 推到可合并就停，不会合并——除非用户明确说 merge、land 或 ship。
- 「land the stack」跑 Shipping。
- 「take over this branch」跑 Session pickup。
- 「pause safely」跑 Pause safely。
- 「full autopilot on this queue」跑 Autopilot-full；「autopilot, don't merge」跑 Autopilot-stack。
- 「run the eval playbook」跑 Eval。

不在 `/poteto-mode` 里说「babysit this pr」，可能会启动 Cursor 自己干同样活的 skill。全部剧本见 [`poteto-mode`](../poteto-mode/SKILL.md) 的 Playbooks 一节。打开 PR、值守、合入，见[指南第 6 页](../../docs/guide/06-verify-and-ship.md)。

pstack 没有做规划的 skill，Cursor 的 Plan Mode 可以和它配合。跨阶段或堆叠 PR 的活，让 `/poteto-mode` 出计划会跑 [Multi-phase plan 剧本](../poteto-mode/playbooks/multi-phase-plan.md)，它只写计划、不动手实现。设计上的问题，先用 Prototype 剧本或 `/architect` 在代码里定下来。

原则是一条规则一个 skill，`/poteto-mode` 会读它们、并在回复里引用。用户很少直接调用某一条，而是用名字来指挥，比如「apply prove it works. show me the real output.」。想临时加载一条，输入 `/principle-<name>` 也可以。清单见[指南第 8 页](../../docs/guide/08-principles.md)。

## 修复一次跑偏的运行

| 症状 | 怎么办 |
|---|---|
| 模式聊几轮就不生效了 | 它是用 Enter 启动的。改用 Custom Mode，或者每个任务都以 `/poteto-mode` 开头。 |
| 一个问题被当成上个任务的下一步 | 说「new task」，或者说明这一轮不需要模式。 |
| 新选的模型没生效 | `/setup-pstack` 写的规则只对新聊天生效，开一个新聊天。 |
| 运行成本比预期高 | 见「完成设置」里讲成本的那段。 |
| 某个 skill 没自己加载 | 能从用户的话里自动加载的只有 `/setup-pstack`。其他的要么用户输入，要么 `/poteto-mode` 运行时带起来，而它不会把每个 skill 都跑一遍。 |
| 并行 agent 互相覆盖 | 给每个 agent 一个自己的 worktree，或者用云 agent 跑，每个都有自己的机器。 |
| 过夜跑了一宿，什么都没做完 | `/loop` 需要一个能判通过或失败的检查，给时长没用。见[指南第 7 页](../../docs/guide/07-overnight.md)。 |
| 回复拿构建变绿当成功 | 让它给出真实的命令、流程、存下来的值或 profile。这就是 prove-it-works 原则。 |

运行跑偏时，[`references/prompting.md`](references/prompting.md) 里有一句话的纠偏说法。更多坑和值得抄的配方见[指南第 10 页](../../docs/guide/10-recipes-and-pitfalls.md)。

## 把 pstack 变成我自己的

- [`/automate-me`](../automate-me/SKILL.md) 从用户自己的历史里起草一个个人模式 skill，和 `/poteto-mode` 一起用。
- 一次会话结束后跑 [`/reflect`](../reflect/SKILL.md)，把教训变成经用户批准的 skill 修改。
- `/poteto-mode write a skill for <workflow>` 跑 authoring 剧本；eval 剧本盲测 skill 的改动。
- 某个 skill 行为不对，单独开 PR 修它，不要混在它出问题的那个功能改动里修。

这几项见[指南第 9 页](../../docs/guide/09-make-it-yours.md)。

## 回复

先给答案。示例提示词最多一条，放代码块里，合适时从 [`references/recipes.md`](references/recipes.md) 改编，然后附上那个文件的链接。用户没要求看全图，就别写长。
