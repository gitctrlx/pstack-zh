# 安装配置 pstack

这一页带你装好插件、选好 pstack 用的模型、跑第一个任务。整个配置就是一条命令加几轮问答。

## 安装插件

在 Cursor 聊天里运行：

```text
/add-plugin pstack
```

Cursor 会确认插件已安装。

在 Claude Code 里，先运行 `/plugin marketplace add cursor/plugins`，再运行 `/plugin install pstack@cursor-plugins`。Claude Code 会给插件命令加前缀，所以本指南里的每条命令在那边都要带 `pstack:` 前缀，比如 `/pstack:setup-pstack`，它的模型规则写到 `~/.claude/rules/pstack-models.md`。其余差异见 [Claude Code 适配说明](../harness/claude-code.md)。

## 选模型

运行：

```text
/setup-pstack
```

[`/setup-pstack`](../../skills/setup-pstack/SKILL.md)会探测你能用哪些模型，问你推理预算，把每个角色（写代码的、做判断的、审查面板）摆出来，问你想怎么配。照着回答就行。它会写出 `~/.cursor/rules/pstack-models.mdc`，一条小规则，每个 pstack skill 都会读。

默认值和 `large` 预算一样：代码、文字、判断都跑 Opus 5.5，推理强度 `xhigh`；审查面板和 swarm worker 跑 `high`。没有角色超过 `xhigh`。审查面板之外，Fable 5.2 只在两种情况下出场：你为某个任务点名它，或者同一份任务简报 Opus 5.5 跑了两次都没通过检查。`medium` 把每个角色降一级，`small` 降两级，token 都花得更少。

你只改自己在乎的。规则里没写的角色，就用 skill 的默认值。想恢复默认，删掉那个角色那一行。重跑 `/setup-pstack` 时，模型和默认值不同的角色会被保留。默认值变了之后，之前写的规则仍然钉着旧默认值，直到你再跑一次 `/setup-pstack`；那一跑会把认得出的旧默认值换掉、告诉你换了哪些，你的其他选择原样保留。想去掉一个它认不出的固定值，先手动删掉那个角色那一行，或者删掉整个文件。

你可能想问：用 Auto 会怎样？把角色设成 `inherit-parent` 或 `auto`，pstack 就不写子 agent 的 `model` 字段，子 agent 直接继承父聊天的模型。两个值意思一样，都不是模型 slug。面板角色的值是一个列表，列表里每一条跑一个子 agent，所以列表多长，面板就多大。setup 还会配 `swarm workers`，即每个 `/swarm` worker 的默认模型——除非某场竞跑为每一路单独点了名。

## 验证的提议，接受或不接受

配置收尾时，`/setup-pstack` 会在你的项目里找能证明 app 行为的办法：一个 `verify-*` skill，或者现成的 harness。两个都没有，它会提议一次，用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md)生成一个。

答应，它就写出 `.cursor/skills/verify-<app>/`，一个项目本地 skill，教 agent 像用户一样驱动你的 app，交付前先证明它能跑通一次。拒绝，配置就往下走。`/create-verification-skill` 你随时可以自己跑，细节见[验证并交付](./06-verify-and-ship.md#create-a-project-verification-skill)。

刚接触 pstack 的话，建议答应。能自己检查工作的 agent，会一直干到检查通过为止；不能的，会把每个结果都丢回来让你手动验。整本指南里，验证 skill 的回报最大。

接着 setup 会再提议一次，用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md)生成一个形式化验证 skill——除非项目里已经有了。测试查的是有人想到要写的用例；形式化验证 skill 查的是你代码的一个关键性质，比如「一个 job 绝不同时跑两次」，在声明的范围内把每种情形都查遍。代码里有并发、重试、状态机或解析器，bug 代价又高、测试又很少覆盖到出事的情形，就答应；否则拒绝，以后情况变了再跑。细节见[验证并交付](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill)。

配置完，开一个新聊天。模型规则对新会话生效。

## 控制成本

pstack 会在子 agent 和审查面板上多花 token，这是严谨的代价。想省一点：

- 重跑 `/setup-pstack`，选更小的推理预算或更便宜的模型。主聊天用强模型，写代码的角色用便宜快的模型，是个不错的分工。
- 把角色设成 `auto` 或 `inherit-parent`，让它跑聊天自己的模型。
- 缩短面板列表。列表里每一条都要跑一个子 agent。
- `/poteto-mode` 留给需要严谨的活。一个小而明显的改动用不着它。

## 跑第一个任务

挑一件真实但不大的事，像跟同事交代那样描述：

```text
/poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

留意 todo 清单。前面几项是从匹配到的剧本里抄进来的步骤，这条提示词匹配到的是 Feature 剧本。

之后正常发后续消息就行。想让 `/poteto-mode` 整个聊天都开着，在 `/` 菜单里用 Option+Enter（Mac）或 Alt+Enter（Windows）选中它，而不是直接按 Enter。这样它就成了 [Custom Mode](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，退出之前每一轮都留在上下文里。Custom Mode 在 Agents Window 和 CLI 里可用。直接按 Enter 只是把 skill 附在一条消息上，聊着聊着它就淡出去了。

下一篇：[用 `/poteto-mode` 分派工作](./02-poteto-mode.md)。
