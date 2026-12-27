---
name: poteto-help
description: 引导用户完成 pstack 设置、/poteto-mode，并为任务挑选合适的 skill、剧本或原则。带问题输入 /poteto-help。
disable-model-invocation: true
---

# Poteto help

回答用户关于 pstack 的问题，给他们一条可以直接发送的提示词，并附上答案出处文件的链接。对于求助问题，不要直接开始干活。用户问的是怎么做，而一次 pstack 运行要花真金白银的 token，所以让他们自己发送那条提示词。

要求干活的消息，比如「用 pstack 修这个 bug」，不是求助问题。读 [`poteto-mode`](../poteto-mode/SKILL.md)，在它之下把活干了，并提一次：用 Custom Mode 可以让它常驻开启。

这个文件把问题映射到持有答案的 skill 和指南页面。细节归那些文件所有。引用之前先读你要路由到的文件；当它和这张地图不一致时，以它为准。这里的链接指向已安装的插件，用户可能打不开，所以给用户该文件的公开副本：`https://github.com/cursor/plugins/blob/main/pstack/` 加上它的路径。

## 弄清他们需要什么

从消息和对话中推断需求。指明了场景的，比如「哪个 skill 审查 PR？」，直接去对应小节。如果需求仍不清楚，问一个多选题，给出这些选项，然后只回答他们选的那一节：

- 完成设置
- 用 `/poteto-mode` 开始一个任务
- 为某个场景挑一个 skill
- 修复一次跑偏的运行
- 把 pstack 变成我自己的

检查那些会改变答案的状态，只在确实改变时才提：

- 没有 `~/.cursor/rules/pstack-models.mdc`，意味着这位用户还没跑过 `/setup-pstack`，所以每个角色都用默认模型。
- 项目里没有 `verify-*` skill 或其他 app harness，意味着 agent 没有脚本化的方式驱动 app。当问题是关于证明一个改动有效时，提 `/create-verification-skill`。
- 项目里没有形式化验证 skill，意味着没有属性在测试触及范围之外被检查。当问题是关于竞态、不变量，或其他测试很少命中的情况时，提 `/create-formal-verification-skill`。当已有这样一个 skill，且它覆盖的代码在它记录的最后同步提交之后改过时，如果问题触及那部分代码，提 `/maintain-formal-verification-skill`。

当模型规则缺失且这件事重要时，问用户是否想现在就为每个角色挑模型并定推理预算。重要的情形：用户是新手、问题关于设置或成本、或答案取决于跑哪些模型。每个对话最多问一次。如果需求也不清楚，两个问题一起问。给出两个选择：

- 现在：给他们 `/setup-pstack` 让他们输入，同时也回答他们的问题。
- 以后：回答他们的问题，并加一行说明在他们跑 `/setup-pstack` 之前每个角色都保持默认模型。

## 完成设置

1. 在聊天里用 `/add-plugin pstack` 安装，或从侧边栏的 Customize 安装。
2. 运行 [`/setup-pstack`](../setup-pstack/SKILL.md)。它会询问推理预算、为每个角色映射一个模型，并写一条规则。该规则对新聊天生效。然后它会各提供一次机会，为项目生成一个验证 skill 和一个形式化验证 skill，除非项目已经有了。
3. 用 `/poteto-mode`、一个目标、和一个能通过或失败的检查，开始一个真实任务。

安装本身什么都不改变，直到用户调用一个 skill。只有 `/setup-pstack` 会从用户的话里加载。[README](../../README.md) 和[指南第 1 页](../../docs/guide/01-setup.md) 有细节。按 [`references/prompting.md`](references/prompting.md)，提出和他们一起措辞第一条提示词。

如果担心的是成本，说明 token 花在哪、怎样少花。pstack 在子 agent 和审查面板上花额外的 token。重跑 `/setup-pstack`，选更小的预算或更便宜的模型。设为 `auto` 或 `inherit-parent` 的角色跑在聊天的模型上，当聊天跑在 Auto 或更便宜的模型上时能省 token。更短的面板列表跑更少的子 agent，每个条目一个。把 `/poteto-mode` 留给需要严谨的工作。

pstack 为 Cursor 而建，它也能用 `/plugin marketplace add cursor/plugins`、然后 `/plugin install pstack@cursor-plugins` 安装到 Claude Code。在那里，每个命令带 `pstack:` 前缀，比如 `/pstack:poteto-mode`。[Claude Code 适配器](../../docs/harness/claude-code.md) 映射了 Cursor 的名字，而需要 Cursor 独有功能的步骤，比如 Bugbot 或 Automations，会被跳过并附一行说明。

其他工具能读这些 skill，因为它们用 Agent Skills 格式。但大多数工作流 skill，包括 `/poteto-mode`、`/how` 和 `/teach`，会派生 Cursor 子 agent，有些还带每角色模型，而 Custom Modes 和 `/loop` 是 Cursor 功能，所以那些部分在那里可能用不了。

## 用 `/poteto-mode` 开始一个任务

`/poteto-mode` 把任务匹配到一个剧本，把剧本的步骤复制进 todo 列表，并在步骤需要时运行其他 skill。好的提示词陈述目标和如何判断完成。它不列 skill，因为手写的顺序往往会丢掉或重排剧本本会保留的步骤。帮他们措辞之前先读 [`references/prompting.md`](references/prompting.md)。[指南第 2 页](../../docs/guide/02-poteto-mode.md) 有示例。

`/poteto-mode` 是否常驻，取决于用户如何启动它：

- 在 `/poteto-mode` 上按 Enter，把 skill 附到一条消息上。随着聊天推进它会淡出。
- Mac 上 Option+Enter 或 Windows 上 Alt+Enter，或从 skill 条目选 Use as Mode，把它变成 Custom Mode。它每一轮都留在上下文里，直到用户退出该模式，并且不打扰闲聊轮次。
- Cursor 的文档在 Agents Window 和 CLI 里列了 Custom Modes。在其他地方，每个新任务都用 `/poteto-mode` 开头。

提到这点时链接 [Cursor 的 skills 文档](https://cursor.com/docs/skills)。聊天中途说「new task」，模式会匹配一个全新的剧本。`/poteto-mode` 已经在用 `poteto-agent` 跑它剧本步骤派生的子 agent。想从你自己的子 agent 得到同样的风格，用 `subagent_type: "poteto-agent"` 派生它。

## 挑一个 skill

默认答案是 `/poteto-mode`，它在步骤需要时运行大多数其他 skill。当用户想要的比剧本给的更多或更少时，直接点名一个 skill。推荐之前先读该 skill，并给一个示例提示词。

| 用户想要 | Skill |
|---|---|
| 严谨地做任何复杂任务 | [`/poteto-mode`](../poteto-mode/SKILL.md) |
| 在 agent 开始之前，确认它理解了他们的目标和问题 | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| 发送前把提示词改写得更深、而不是更大：顶尖专业人士会补充什么、他们的原材料和方法、以及一个外部检查。它返回提示词，不做任务本身 | [`/sharpen`](../sharpen/SKILL.md) |
| 学会他们正在构建的东西的专家词汇，包括从相邻领域借来的词，每个引用来源都核查过，并用这些词重写他们的描述 | [`/reframe`](../reframe/SKILL.md) |
| 知道代码现在如何工作，或新代码应该放在哪 | [`/how`](../how/SKILL.md) |
| 知道代码为什么是这个形状，或一个数字从哪来 | [`/why`](../why/SKILL.md) |
| 通俗地理解一个改动或子系统 | [`/teach`](../teach/SKILL.md) |
| 跟上他们自己最近在某个主题上的工作 | [`/recall`](../recall/SKILL.md) |
| 跟上这个聊天自他们上一条消息以来变了什么，用通俗的话和小图示，每个等他们拍板的事项都列出、且仅凭回复就能决定 | [`/ketchup`](../ketchup/SKILL.md) |
| 像 `/ketchup` 一样跟上进度，但做成带字幕的幻灯片短视频，等拍板事项以文字附在下方 | [`/ketchup-video`](../ketchup-video/SKILL.md) |
| 知道一个小 diff 能在自身之外弄坏什么 | [`/blast-radius`](../blast-radius/SKILL.md) |
| 在跨越函数边界的代码之前，定下类型和模块形状 | [`/architect`](../architect/SKILL.md) |
| 拿到对同一份简报的多次尝试，合并成最好的一个 | [`/arena`](../arena/SKILL.md) |
| 作为云 agent，对切片跑并行检查，或让 worker 竞速 | [`/swarm`](../swarm/SKILL.md) |
| 让不同模型审查一个 diff 并试图攻破它 | [`/interrogate`](../interrogate/SKILL.md) |
| 当存在低成本的本地测试时，测试优先地修 bug | [`/tdd`](../tdd/SKILL.md) |
| 对 `.ts` 或 `.tsx` 工作应用 TypeScript 规则 | [`/typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| 审查前剥掉注释，用一个没写过它们的审查者 | [`/no-comments`](../no-comments/SKILL.md) |
| 把 AI 痕迹从文字说明里清掉 | [`/unslop`](../unslop/SKILL.md) |
| 按标准写文档、RFC、README、PR 描述或提交消息 | [`/technical-writing`](../technical-writing/SKILL.md) |
| 用通俗的话再听一遍上一条回复 | [`/bro`](../bro/SKILL.md) |
| 给 agent 一个脚本化的方式驱动 app 并证明行为 | [`/create-verification-skill`](../create-verification-skill/SKILL.md) |
| 让一个验证 skill 及其功能地图与 app 重新对齐 | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| 形式化验证一个竞态、不变量，或其他测试很少触及的属性 | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| 在它覆盖的代码改动之后，让一个形式化验证重新对齐，并了解一次失败是漂移还是 bug | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| 把一个 TLA+ 模型或 Lean 4 证明展示为 Mermaid 图，附到每条规则破坏或未证缺口的最短路径 | [`/statechart`](../statechart/SKILL.md) |
| 在报告或依据一个性能数字行动之前审查它 | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| 运行一个大型或横切的改动，或一个要走开后再审查的改动 | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| 在一次运行中保持决策日志，事后审查它 | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| 为每个角色挑模型并定推理预算 | [`/setup-pstack`](../setup-pstack/SKILL.md) |
| 把他们自己的工作习惯变成一个个人模式 skill | [`/automate-me`](../automate-me/SKILL.md) |
| 把一个已完成任务的教训变成 skill 编辑 | [`/reflect`](../reflect/SKILL.md) |
| 阻止 agent 在这个仓库里重复同样的错误 | [`/correct`](../correct/SKILL.md) |
| 审计面向 agent 的文字说明，用代码和检查替换可执行的规则，并通过盲化消融修剪其余部分 | [`/no-prose`](../no-prose/SKILL.md) |
| 建一个按钮能通过 webhook 唤醒 Grok Bot 的页面 | [`/make-bot-ui`](../make-bot-ui/SKILL.md) |
| 在 pstack 里找到方向 | `/poteto-help` |

如果这个 skill 旁边的一个 skill 目录不在表里，读它的 frontmatter 并按其描述路由。`principle-*` 目录在下面的原则部分覆盖。

容易混淆的几对：

- `/how` 解释代码做什么。`/why` 解释原因。`/teach` 运行其中一个或两个，并通俗地解释结果。
- `/arena` 给每个 worker 同一份简报并合并最好的部分。`/swarm` 把工作拆成切片或一场竞速，返回一份报告。
- `/interrogate` 审查 diff。`/blast-radius` 寻找 diff 之外的破坏，并证明那个让改动安全的关键事实。
- `/recall` 跨最近的聊天重建上下文。`/ketchup` 只覆盖这个聊天自用户上一条消息以来的部分。恢复某个特定聊天或分支是 Session pickup 剧本。
- `/figure-it-out` 设计一次严谨的运行。Autonomous run 剧本把一个任务驱动到完成条件。
- `/correct` 从反复出现的 agent 错误出发并编码修复。`/no-prose` 自上而下审计现有文档、规则和 skill，删除通不过盲化消融的文字说明。

不在 pstack 里：

- `/deslop`、`control-cli` 和 `control-ui` 随 `cursor-team-kit` 插件发布。
- `/loop` 和 `/create-skill` 是 Cursor 内置的。
- pstack 没有 `/orchestrate` skill。如果斜杠菜单显示 `/orchestrate`，那是另一个插件提供的。

## 剧本与原则

剧本是 `/poteto-mode` 内部的步骤列表，不是 skill，所以没有斜杠命令。在 `/poteto-mode` 内部，描述任务就会挑中一个，而这些短语直接点名一个：

- 「babysit this pr」或「check on pr 123」运行 Babysit。它把 PR 驱动到可合并状态并停在那里。除非用户要求 merge、land 或 ship，否则它不合并。
- 「land the stack」运行 Shipping。
- 「take over this branch」运行 Session pickup。
- 「pause safely」运行 Pause safely。
- 「full autopilot on this queue」运行 Autopilot-full。「autopilot, don't merge」运行 Autopilot-stack。
- 「run the eval playbook」运行 Eval。

没有 `/poteto-mode` 时，像「babysit this pr」这样的短语可能启动 Cursor 自己做同样工作的 skill。[`poteto-mode`](../poteto-mode/SKILL.md) 的 Playbooks 小节列出了每个剧本。[指南第 6 页](../../docs/guide/06-verify-and-ship.md) 覆盖打开、值守和合入一个 PR。

pstack 没有规划 skill。Cursor 的 Plan Mode 与它并行工作。对于跨阶段或堆叠 PR 的工作，向 `/poteto-mode` 要一个计划会运行 [Multi-phase plan 剧本](../poteto-mode/playbooks/multi-phase-plan.md)，它写计划但不实现它。对于设计问题，Prototype 剧本或 `/architect` 先在代码里定下来。

原则是一条规则一个的 skill，`/poteto-mode` 读取它们并在回复中引用。用户很少调用某一条。他们改用名字来 steering，比如「apply prove it works. show me the real output.」。输入 `/principle-<name>` 仍可按需加载一条。[指南第 8 页](../../docs/guide/08-principles.md) 列出了它们。

## 修复一次跑偏的运行

| 症状 | 修复 |
|---|---|
| 模式在几轮后停止生效 | 它是用 Enter 启动的。把它作为 Custom Mode 启动，或每个任务都用 `/poteto-mode` 开头。 |
| 一个问题被当作上一个任务的下一步 | 说「new task」，或说这一轮不需要模式。 |
| 新的模型选择没有效果 | `/setup-pstack` 的规则对新聊天生效。开一个新聊天。 |
| 运行成本超出预期 | 见「完成设置」下的成本段落。 |
| 一个 skill 没有自己加载 | 只有 `/setup-pstack` 会从用户的话里加载。其他的在用户输入它们时、或 `/poteto-mode` 运行它们时加载，而它并不运行每个 skill。 |
| 并行 agent 互相覆盖 | 给每个 agent 自己的 worktree，或把它们作为云 agent 运行，每个都有自己的机器。 |
| 一次过夜运行动了但什么都没完成 | `/loop` 需要一个能通过或失败的检查，不是一个时长。见[指南第 7 页](../../docs/guide/07-overnight.md)。 |
| 回复仅凭构建通过就宣告任务完成 | 要求真实的命令、流程、存储值或 profile。那是 prove-it-works 原则。 |

对于一次漂移的运行，[`references/prompting.md`](references/prompting.md) 有一行的 steering 语句。[指南第 10 页](../../docs/guide/10-recipes-and-pitfalls.md) 有更多陷阱和值得复制的配方。

## 把 pstack 变成我自己的

- [`/automate-me`](../automate-me/SKILL.md) 从用户自己的历史起草一个个人模式 skill，与 `/poteto-mode` 并用。
- 会话后的 [`/reflect`](../reflect/SKILL.md) 把它的教训变成用户批准的 skill 编辑。
- `/poteto-mode write a skill for <workflow>` 运行 authoring 剧本。eval 剧本盲测一个 skill 改动。
- 在它自己的 PR 里修复一个行为不当的 skill，不要在它出错的那个功能工作里修。

[指南第 9 页](../../docs/guide/09-make-it-yours.md) 覆盖了其中每一项。

## 回复

以答案开头。最多给一个示例提示词，放在代码块里，合适时改编自 [`references/recipes.md`](references/recipes.md)，然后给该文件的链接。除非用户要求整张地图，否则保持简短。
