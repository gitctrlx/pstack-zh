---
name: setup-pstack
description: 配置 pstack 每个角色用哪个模型、推理预算开多大。先检测你能用的模型，再写一条始终生效的规则，覆盖 skill 的默认值。/setup-pstack、说「配置 pstack 模型」「pstack 预算」，或想改 pstack 的模型选择时用。
---

# 设置 pstack

写 `~/.cursor/rules/pstack-models.mdc`：一条始终生效的规则，定下 pstack 每个角色用哪个模型。

## 步骤

### 1. 检测可用模型

把这个会话里能传给 `Task` 子 agent 的模型 slug 枚举出来，这是最靠得住的来源。Cursor 如果还提供了能列出用户可用模型的 API 或 CLI，优先用它，列得更全。一个都检测不到，就请用户把他能用的 slug 贴过来。没确认可用的真实 slug，永远不要写。`inherit-parent` 和 `auto` 这两个别名永远合法，哪怕检测列表里没有它们。

### 2. 读当前状态

角色到模型的默认映射，就是下面第 5 步那份规则的样子。`~/.cursor/rules/pstack-models.mdc` 已经存在的话，读它，把它的 `# budget` 行和各角色的值当作当前选择；不存在就从默认值起步。角色不在第 5 步清单里的行，比如 `hardest tasks`、`architect runners`、`reflect tooling`、`why investigators`，是已退役的角色，删掉。

更早的默认值在 panel 席位上放的是另一个 Gemini 模型，后来换成 `gemini-4-neon-high`。所以任何规则里，panel 角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）中出现 `gemini-4-neon-high`，或者出现不是 `gemini-4-neon-*` 的 `gemini-4-*`，都是旧默认值，一律换成 `gemini-4-neon-xhigh`。Gemini 4 Neon 在其他档位上出现，是用户自己的选择，保留。换了哪些，要告诉用户。

规则里没有 `# defaults: 3` 这一行，说明它出自更早的设置流程。老流程给每个角色都写了一行，所以其中有些值是旧默认值，不是用户的选择。第 3 步之前，先把这些值换掉：

- `arena cross-judge pool` 的列表如果恰好是「一个 `claude-fable-*`、一个 `claude-opus-*`、一个 `gemini-*`」（顺序不限），就换成第 5 步该角色的列表。Fable 和 Opus 是同一家，Fable 能当评判的场合 Opus 也能，这个条目没有存在的意义。
- `# budget: unlimited` 换成 `large`，因为没有任何角色跑在 `xhigh` 以上。
- 规则里连 `# defaults: 2` 也没有的话，旧 slug 指的是匹配 `grok-*` 的。旧 slug 出现在 `feature, refactoring`、`bug-fix`、`perf-issue`、`hillclimb` 或 `swarm workers` 里，换成第 5 步该角色的默认值。出现在 panel 角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）里、且列表恰好是「一个 `claude-opus-*` 加一个旧 slug」（顺序不限），换成第 5 步该角色的列表。出现在其他任何列表里，每个旧 slug 换成 `claude-opus-5-5-high-fast`。

其余所有值都是用户的选择，保留，包括其他角色里的旧 slug，以及所有 `inherit-parent` 和 `auto`。换了哪些值，要告诉用户。

### 3. 定预算、映射、确认

**(a) 问预算。** 优先用 AskQuestion，别让用户打字。三个选项，标签一字不改；规则里记了当前预算，就把当前预算说出来。没有现成规则时，说明 `large` 对应的就是 skill 的默认值。

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) 套用预算。** 工作表从 skill 的默认值起步；重跑时，凡是你改过家族、改过列表构成、或改成别名（`inherit-parent`、`auto`）的角色，都保留。家族的划分按 **arena** skill 阶段 A 的定义，Fable 自成一族。每个角色有一个目标 effort：拿它默认值的 effort 按预算挪档。阶梯是 `xhigh` > `high` > `medium` > `low`，`large` 不动，`medium` 降一档，`small` 降两档。没有角色能跑到 `xhigh` 以上；目标已经在阶梯底部，就停在底部。大多数默认值在 `xhigh`，每个预算标签写的正是它们落到的档位。角色里每个真实 slug 的 effort 词，包括 panel 条目，都改成该角色的目标档。effort 词是 slug 的最后一个词；如果结尾是 `fast`，就是倒数第二个。改完如果不是检测到的 slug，就用同家族检测到的、effort 不超过目标的最高那个；还没有，就把该角色标成「需要选」。`inherit-parent` 和 `auto` 不动。举例：`medium` 把 `claude-opus-5-5-xhigh-fast` 变成 `claude-opus-5-5-high-fast`，把 `claude-opus-5-5-high-fast` 变成 `claude-opus-5-5-medium-fast`；`small` 则分别变成 `claude-opus-5-5-medium-fast` 和 `claude-opus-5-5-low-fast`。Opus 5.5 永远用它的 `-fast` slug，所以 Opus 5.5 的值一律以 `-fast` 结尾。Fable 5.2 和 Gemini 没有 fast slug，永远不要给它们写。Gemini 4 Neon 的 slug 从 `low` 到 `xhigh`，没有 `max` 也没有 `fast`，所以它的席位跑 `gemini-4-neon-xhigh`，也就是它的最高档。panel 角色里的 Gemini 4 Neon 条目用它自己的目标：`xhigh` 按预算挪档，`large` 保持 `gemini-4-neon-xhigh`，`medium` 写 `gemini-4-neon-high`，`small` 写 `gemini-4-neon-medium`。

**(c) 摆出角色表，请用户确认。** 每个角色配的模型都列出来；真实 slug 不在检测集合里的，标成「需要选」。第 2 步删掉的行也一并列出。问用户是照单全收，还是改个别角色；选项给检测到的、`xhigh` 及以下的模型，外加 `inherit-parent` 和 `auto`（两者意思相同：这个角色用父对话的模型跑，Auto 用户就是靠这个留在 Auto 上）。优先用 AskQuestion，别让用户打字。panel 角色（arena runners、interrogate reviewers）的值是列表，列表里每个条目跑一个子 agent，别名条目也算，所以列表多长就跑几个。`arena cross-judge pool` 也是列表，但 Arena 只用一个评判：它按列表顺序，只试和父 agent 不同厂商的值，所以要按偏好排好序。Fable 和其他 Claude 模型算同一家。`inherit-parent` 和 `auto` 永远不当评判。`swarm workers` 是每个 worker 的默认模型，除非某场竞速或对比给每条赛道另派了模型。

### 4. 校验

写下的每个真实 slug 都必须在检测集合里，且档位在 `xhigh` 及以下。`inherit-parent` 和 `auto` 永远过关。选中的真实 slug 如果不可用，停下来重新问。

### 5. 写规则

写 `~/.cursor/rules/pstack-models.mdc`：带 `alwaysApply: true`、一行 `# defaults: 3`、一行 `# budget`（写所选标签和它对应的 effort）、每个角色一行，标签和 poteto-mode 里用的一致。整份文件覆盖写，重跑才幂等。长这样：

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

告诉用户规则写好了，对新会话生效。重跑这个 skill 就能更新。

### 7. 提议加一个验证 skill（可选）

看看项目有没有办法驱动真实应用来取证（一个 `verify-*` skill，或者现成的 harness）。没有的话，提议一次：「要不要给项目加一个验证 skill？这样 agent 能像用户一样操作应用，证明改动真的管用。我可以用 /create-verification-skill 生成。」用户答应，就调用 `/create-verification-skill`（pstack 装在哪都能解析：工作区、用户级或插件）。不答应就翻篇，别纠缠。

### 8. 提议加一个形式化验证 skill（可选）

看看项目是不是已经有形式化验证 skill 了（对代码跑模型检查器、证明或其他验证器的项目 skill）。没有的话，提议一次：「要不要加一个形式化验证 skill？这样 agent 能证明代码的某个关键性质在范围内所有情况下都成立，不只是测试覆盖到的那些。我可以用 /create-formal-verification-skill 生成。」用户答应，就调用 `/create-formal-verification-skill`（pstack 装在哪都能解析：工作区、用户级或插件）。不答应就翻篇，别纠缠。
