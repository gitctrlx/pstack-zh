# 设置 pstack

在本页，你安装插件、挑选 pstack 使用的模型，并运行你的第一个任务。设置就是一条命令加一段简短的对话。

## 安装插件

在 Cursor 聊天中运行：

```text
/add-plugin pstack
```

Cursor 会确认插件已安装。

在 Claude Code 中，运行 `/plugin marketplace add cursor/plugins`，然后运行 `/plugin install pstack@cursor-plugins`。Claude Code 会给插件命令加前缀，所以本指南的每条命令在那里都带一个 `pstack:` 前缀，比如 `/pstack:setup-pstack`，它把它的模型规则写到 `~/.claude/rules/pstack-models.md`。[Claude Code 适配器](../harness/claude-code.md)涵盖其他差异。

## 挑选你的模型

运行：

```text
/setup-pstack
```

[`/setup-pstack`](../../skills/setup-pstack/SKILL.md) 检测你能访问的模型，询问推理预算，展示每个角色（代码委派、判断、审查面板），并问你想要什么。回答这些问题。它会写入 `~/.cursor/rules/pstack-models.mdc`，一条每个 pstack skill 都会读的小规则。

默认值与 `large` 预算相同。代码、散文和判断在 Opus 5.5 上以 `xhigh` 推理运行，审查面板和 swarm worker 以 `high` 运行。没有角色运行在 `xhigh` 之上。在审查面板之外，Fable 5.2 只在你为某个任务点名它时、或同一份 brief 的两次 Opus 5.5 运行都未通过检查之后才运行。`medium` 把每个角色降一级，`small` 降两级，两者都花更少的 token。

你只覆盖你在乎的。规则里没有行的角色保留 skill 的默认值。要恢复默认值，删掉那个角色的行。重跑 `/setup-pstack` 会保留任何模型与默认值不同的角色。当默认值变化时，变化之前写的规则仍钉着旧默认值，直到你再次运行 `/setup-pstack`。那次运行会替换它认得出的旧默认值，告诉你替换了哪些，并保留你的其他选择。要去掉一个它不认得的钉，先删掉那个角色的行或文件。

你可能想知道用 Auto 会怎样。把一个角色设为 `inherit-parent` 或 `auto`，pstack 就会省略子 agent 的 `model` 字段，于是子 agent 继承你的父聊天模型。两个值意思相同，都不是模型 slug。对于面板角色，该值是一个列表，每个条目运行一个子 agent，所以列表长度决定面板大小。Setup 还配置 `swarm workers`，即每个 `/swarm` worker 的默认模型，除非一场比赛为每条臂点名了模型。

## 接受验证提议，或者不接受

在设置末尾，`/setup-pstack` 会在你的项目中寻找证明 app 行为的方法，要么是一个 `verify-*` skill，要么是一个现有 harness。如果两者都没找到，它会提议一次，用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 生成一个。

说好，它就写入 `.cursor/skills/verify-<app>/`，一个项目本地 skill，教 agent 像用户那样驱动你的 app。它会先证明 skill 能用一次，再交给你。说不，设置就继续。你随时可以自己运行 `/create-verification-skill`。[验证并交付](./06-verify-and-ship.md#create-a-project-verification-skill)深入涵盖它。

如果你刚接触 pstack，说好。一个能检查自己工作的 agent 会一直干到检查通过。一个不能的，会把每个结果都交回给你手动检查。在本指南的一切之中，验证 skill 的回报最大。

然后 setup 会提议一次，用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 生成一个形式化验证 skill，除非项目已经有一个。测试检查有人想到要写的用例。一个形式化验证 skill 在一个声明的范围内，检查你代码的一个关键性质的每种情形，比如「一个 job 永远不会同时运行两次」。当你的代码有并发、重试、状态机或解析器时说好，在那里 bug 代价高昂，而测试很少触及会出问题的情形。否则说不，如果情况变化以后再运行。[验证并交付](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill)涵盖它。

设置之后，开始一个新聊天。模型规则适用于新会话。

## 控制成本

pstack 在子 agent 和审查面板上花额外的 token。那是严谨的代价。要花得更少：

- 重跑 `/setup-pstack`，挑选更小的推理预算或更便宜的模型。主聊天用强模型、代码角色用更便宜更快的模型，是个不错的分工。
- 把一个角色设为 `auto` 或 `inherit-parent`，让它在聊天自己的模型上运行。
- 缩短面板列表。每个条目运行一个子 agent。
- 把 `/poteto-mode` 留给需要严谨的工作。一个小而显而易见的编辑不需要。

## 运行你的第一个任务

挑一件真实但小的事，像对同事描述那样描述它：

```text
/poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

看 todo 清单。它的前几项是匹配到的剧本的步骤被复制进来，对于这条提示词是 Feature 剧本。

从这里你可以输入正常的后续消息。要让 `/poteto-mode` 在整个聊天中保持开启，从 `/` 菜单中用 Option+Enter（Mac）或 Alt+Enter（Windows）而不是 Enter 挑选它。那会让它成为一个 [Custom Mode](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，在你退出之前每一轮都留在上下文中。Custom Mode 在 Agents Window 和 CLI 中可用。普通的 Enter 把 skill 附到一条消息上，随着聊天推进它会淡出。

下一篇：[通过 `/poteto-mode` 路由工作](./02-poteto-mode.md)。
