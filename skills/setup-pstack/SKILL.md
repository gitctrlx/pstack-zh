---
name: setup-pstack
description: 配置 pstack 每个角色用哪些模型、用什么推理预算。检测你可用的模型，并写一条始终应用的规则来覆盖 skill 默认值。用于 /setup-pstack、「配置 pstack 模型」、「pstack 预算」，或更改 pstack 的模型选择。
---

# 设置 pstack

写 `~/.cursor/rules/pstack-models.mdc`，一条始终应用的规则，设定 pstack 每个角色的模型。

## 步骤

### 1. 检测可用模型

枚举你在这个会话里能传给 `Task` 子 agent 的模型 slug。那是可靠的来源。如果 Cursor 还暴露了列出用户有权使用模型的模型 API 或 CLI，优先用它以求完整。如果你一个都检测不到，请用户粘贴他们有权访问的 slug。永远不要写一个你没有确认可用的真实 slug。别名 `inherit-parent` 和 `auto` 永远有效，尽管它们不是检测到的 slug。

### 2. 加载当前状态

默认的角色到模型映射是下面第 5 步展示的规则形状。如果 `~/.cursor/rules/pstack-models.mdc` 已经存在，读它，把它的 `# budget` 行和角色值当作当前选择。否则从那些默认值开始。一行角色不在第 5 步中的，例如 `hardest tasks`、`architect runners`、`reflect tooling` 或 `why investigators`，来自一个已退役的角色。丢掉它。

更早的默认值在 panel 席位放另一个 Gemini 模型，后来是 `gemini-4-neon-high`。所以在任何规则中，panel 角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）里的一个 `gemini-4-neon-high` 条目，或一个不是 `gemini-4-neon-*` 的 `gemini-4-*` 条目，都是旧默认值。每一个都变成 `gemini-4-neon-xhigh`。任何其他级别的 Gemini 4 Neon 条目是用户的选择，保持不变。告诉用户你替换了哪些条目。

一条没有 `# defaults: 3` 行的规则来自更早的设置。那个设置给每个角色都写了一行，所以它的一些值是旧默认值，不是选择。在第 3 步之前，替换这些值：

- 一个恰好由一个 `claude-fable-*` 条目、一个 `claude-opus-*` 条目和一个 `gemini-*` 条目组成的 `arena cross-judge pool` 列表，任何顺序，取该角色第 5 步的列表。Fable 和 Opus 是同一厂商，所以 Fable 条目只能在 Opus 条目也能评判的地方评判。
- 一行 `# budget: unlimited` 变成 `large`，因为没有角色在 `xhigh` 之上运行。
- 如果规则也没有 `# defaults: 2` 行，旧 slug 是匹配 `grok-*` 的那个。`feature, refactoring`、`bug-fix`、`perf-issue`、`hillclimb` 或 `swarm workers` 中的旧 slug 取该角色第 5 步的默认值。在 panel 角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）中，一个恰好由一个 `claude-opus-*` 条目和一个旧 slug 组成的列表，任何顺序，取该角色第 5 步的列表。在任何其他列表中，每个旧 slug 变成 `claude-opus-5-5-high-fast`。

其他每个值都是用户的选择，保持不变，包括任何其他角色中的旧 slug 和每个 `inherit-parent` 或 `auto` 值。告诉用户你替换了哪些值。

### 3. 预算、映射并确认

**(a) 询问预算。** 优先用 AskQuestion 而不是自由文本。提供这三个选项，用这些确切的标签；当规则记录了当前预算时，说出它。没有规则时，说 `large` 与 skill 默认值匹配。

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) 应用它。** 从 skill 默认值构建工作表；重跑时，保留任何你按家族、列表或别名（`inherit-parent`、`auto`）改过的角色。家族是 **arena** skill 阶段 A 定义的那些，所以 Fable 是它自己的家族。每个角色有一个目标 effort，即它的默认 effort 按预算移动。`large` 保持它，`medium` 降低一步，`small` 降低两步，梯子是 `xhigh` > `high` > `medium` > `low`。没有角色在 `xhigh` 之上运行，梯子底部的目标停留在那里。大多数默认值在 `xhigh`，每个预算标签说出那些落在哪里。把角色中每个真实 slug 的 effort token，包括 panel 条目，设为该角色的目标。effort token 是最后一个 token，或结尾 `fast` 之前的那一个。如果结果不是一个检测到的 slug，用同一家族中 effort 最高且不超过目标的检测到的 slug，否则把该角色标记为需要选择。`inherit-parent` 和 `auto` 不变。所以 `medium` 把 `claude-opus-5-5-xhigh-fast` 变成 `claude-opus-5-5-high-fast`，把 `claude-opus-5-5-high-fast` 变成 `claude-opus-5-5-medium-fast`，`small` 把它们变成 `claude-opus-5-5-medium-fast` 和 `claude-opus-5-5-low-fast`。Opus 5.5 永远运行它的 `-fast` slug，所以每个 Opus 5.5 值都以 `-fast` 结尾。Fable 5.2 和 Gemini 没有 fast slug，所以永远不要写一个。Gemini 4 Neon slug 从 `low` 到 `xhigh`，没有 `max` 或 `fast` slug，所以它的席位运行 `gemini-4-neon-xhigh`，它的最高 slug。panel 角色中的 Gemini 4 Neon 条目取它自己的目标，即 `xhigh` 按预算移动，所以 `large` 保持 `gemini-4-neon-xhigh`，`medium` 写 `gemini-4-neon-high`，`small` 写 `gemini-4-neon-medium`。

**(c) 展示角色并确认。** 展示每个角色及其模型，把任何不在检测集合中的真实 slug 标记为需要选择。还列出第 2 步丢掉的每一行。询问是原样接受还是更改特定角色，提供 `xhigh` 或以下的检测到的模型，加上 `inherit-parent` 和 `auto`（两者都意味着：这个角色在父对话模型上运行，这就是 Auto 用户保持在 Auto 上的方式）作为选项。优先用 AskQuestion 而不是自由文本。对于 panel 角色（arena runners、interrogate reviewers），值是一个列表，每个条目运行一个子 agent，包括别名条目，所以列表长度决定数量。`arena cross-judge pool` 也是一个列表，但 Arena 只运行一个评判者。它只按列表顺序尝试来自父 agent 之外厂商的值，所以按偏好排序。Fable 和其他 Claude 模型是同一厂商。`inherit-parent` 或 `auto` 值永远不评判。`swarm workers` 是每个 worker 的默认模型，除非一场比赛或比较为每个 arm 分配了另一个模型。

### 4. 验证

每个写下的真实 slug 必须在检测集合中，且在 `xhigh` 或以下。`inherit-parent` 和 `auto` 永远通过。如果一个选定的真实 slug 不可用，停下来再问一次。

### 5. 写规则

写 `~/.cursor/rules/pstack-models.mdc`，带 `alwaysApply: true`、`# defaults: 3` 行、一行带所选标签和该标签所指 effort 的 `# budget` 行，以及每个角色一行，使用与 poteto-mode 相同的标签。覆盖整个文件，这样重跑保持幂等。形状：

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
```

### 6. 确认

告诉用户规则已写好，它适用于新会话。重跑这个 skill 会更新它。

### 7. 提供一个验证 skill（可选）

检查项目是否有办法驱动真实应用来取证（一个 `verify-*` skill，或一个现有 harness）。如果没有，提供一次：「想要一个项目本地的验证 skill 吗，这样 agent 就能像用户那样驱动应用，并证明改动有效？我可以用 /create-verification-skill 生成一个。」回答是时，调用 `/create-verification-skill`（在 pstack 安装的任何地方解析：工作区、用户或插件）。回答否时，继续前进，不施压。

### 8. 提供一个形式化验证 skill（可选）

检查项目是否已经有一个形式化验证 skill（一个对代码运行模型检查器、证明或其他验证器的项目 skill）。如果没有，提供一次：「想要一个形式化验证 skill 吗，这样 agent 就能证明你的代码的一个关键性质在范围内的每种情况下都成立，而不只是测试够得着的情况？我可以用 /create-formal-verification-skill 生成一个。」回答是时，调用 `/create-formal-verification-skill`（在 pstack 安装的任何地方解析：工作区、用户或插件）。回答否时，继续前进，不施压。
