---
name: automate-me
description: "用于 \"automate me\"、\"create/update/refresh my -mode skill\"、\"turn/capture my preferences or working style into a skill\" 这类说法，或用户想让 agent 照自己的工作方式来时。用 create-skill + unslop 起草或修订一个专属的 -mode skill，必要时从最近的 transcript 里挖新证据。"
disable-model-invocation: true
---

# Automate me

把用户的工作习惯整理成一个 agent 会照着做的 skill，这就是这套流程。产出是一个为他量身定做的 `-mode` skill（比如 `jay-mode`、`priya-mode`）。

这个 skill 串起另外三样东西：内嵌的挖掘环节（见第 1 步）、Cursor 自带的 `create-skill`（负责写），以及 **unslop** skill（管文字质量）。它只负责排顺序，不替代它们。

## 流程

### 0. 先查有没有现成的

递归找和用户 handle 对得上的 `.cursor/skills/**/*-mode/SKILL.md` 和 `~/.cursor/skills/*-mode/SKILL.md`。mode skill 不一定放在顶层，也可能在个人分类目录里（`.cursor/skills/<handle>/`）。如果已经有一个，用 `AskQuestion` 确认意图（用户已经说了 "update my skill" 之类的话就不用问）：

- 更新现有的（重复跑时默认选这个）
- 推倒重来（很少见，真要这么做先问为什么）

选更新的话，后面几步的做法跟着变：
- 第 1 步只挖上次改这个 skill 之后的记录（`git log -1 --format=%cI <path>`）。
- 第 2 步问的是什么变了、还缺什么，而不是从零问要收录什么。
- 第 4 步直接在原文件上改。用户没推翻的章节留着，有新证据的章节改掉，只有真出现新规则才加新章节。

### 1. 挖过往记录

并行分发之前，先找到当前工作区的 transcript。系统提示词里写了这个工作区的 `agent-transcripts/` 目录，只用那个路径。不要去 glob `~/.cursor/projects/*/`，那会越过工作区边界，把无关项目的私聊也读进来。

在这个范围内翻最近的 agent 对话，找反复出现的模式。把历史切成几段（比如最近 2-4 周切成 3 段，保证每段材料够多），派多个子 agent 并行去挖。每个子 agent 用什么推理档位，按 **poteto-mode** skill 的 Subagents 一节来定。每个子 agent 读父 agent 给的、工作区范围内的 transcript 路径，找下面这些信号，最后交回一份简短的结构化清单：看到了什么模式，证据在哪。默认值得找的信号：

- 回复偏好（长短、语气、格式，还有 "dumb it down" 这类纠正）
- 委派习惯（用不用子 agent、选什么模型、有没有专门的工作流、并行程度）
- 验证标准（什么才算「做完了」、单元测试还是真机复现、要不要评审）
- 代码和文字纪律（风格、常引的原则、lint/格式化工具）
- 流程习惯（worktree、提交、PR、评审和合并用的工具）
- 元偏好（任务做到一半顺手修 skill、提议新 skill）

一个信号先跨段交叉验证，再决定要不要收。在两段以上都出现的，置信度高；只出现一次的很弱，一般直接丢掉。

### 2. 直接问用户

有些意图还没在对话里出现过，挖是挖不到的。用 `AskQuestion`（结构化多选）问，别让用户从零打字。

问法：一到两个问题，每题 4-6 个选项，类别题开 `allow_multiple: true`。先问宽的（「哪些方面最重要？」），再就选中的方面追问具体的。结构化问完之后，再用一个开放式问题兜底，捞选项没覆盖到的。

别一口气甩 20 个问题。

### 3. 把发现归类

把挖到的和问到的信号合并，分组归到各章节。常见的章节如下（用得上才用）：

- **回复风格**：长短、语气、格式。
- **自主程度**：多少事可以不问就做、MCP 工具怎么用。
- **先搞懂再动手**：摸底或排查一个改动时，先拿哪些 skill。
- **子 agent**：默认用不用、并行程度、什么任务配什么模型、专门的工作流。
- **文字 / 代码纪律**：原则、lint 工具、风格指南。
- **评审与验证**：复现的态度、验证用的 skill、真机测试工具。
- **流程**：git worktree、提交、PR、评审和合并工具。
- **Skill**：写 skill 的习惯、先修 skill 再干活、提议新 skill。

章节长什么样、粒度多细，看 **poteto-mode** skill。只学它的结构，别抄内容——用户的规则和 poteto-mode 的不是一回事。

### 4. 写初稿

用 Cursor 自带的 `create-skill` 来写。放哪、怎么写：

- 路径：现有的 mode skill 放在哪个分类就还放哪。新建的话，如果仓库里已经有这个 handle 的个人分类，用 `.cursor/skills/<handle>/<handle>-mode/SKILL.md`；否则默认放项目里的 `.cursor/skills/<handle>-mode/SKILL.md`（用户想要个人 skill 的话放 `~/.cursor/skills/<handle>-mode/`）。
- Handle：用户的名字，或他自己选的标识。
- frontmatter 的 `description`：触发词用他的名字 + `/<handle>-mode` + "work in their style"，不要用 "write code"、"review PR" 这种通用词。
- frontmatter 格式：按 `create-skill` 的 YAML 规则来，`description` 保持单个 YAML 标量；标点或换行不好处理时，加引号，或者用 `description: >-` 加缩进续行。
- frontmatter 默认带 `disable-model-invocation: true`。只有用户明确说想让这个 mode 每一轮都生效，才去掉。

### 5. 打磨文字

每一行都过一遍 **unslop** skill 和 `create-skill` 的写作规范。

把草稿给用户看，听他的反馈。来回改几轮是常态。砍，往死里砍——mode skill 不是使用手册。

### 6. 合入

在 main 拉出的 worktree 里干活，提交、开 PR。不要直接 push 到 main。

## 护栏

- **别对单次对话过拟合。** 一个偏好说过一次、另一次又被推翻，那就是噪声。同样的说法出现多次，才值得写成规则。
- **别耍小聪明。** 复述别的 skill 的内容、编比喻、给 agent 读者写「有文采」的话，都是白花成本。写能直接照着做的。
- **引用，别内联。** 用户依赖的其他 skill，写路径引用就行，不要把内容粘进来。他在别处维护的原则文档同理。
- **章节能少则少。** 只有用户在某方面有一条具体、非默认的规则，才给它开一节。「沟通要清楚」不配成节；「短段落。比较选项时用表格。条目真正平行时才用列表。」才配。
- **称呼写通用。** 祈使句里用「用户」或「人」，不要写作者的名字。
- **别凑对称。** 用户要是没什么值得写的流程规则，流程这一节整节跳过。

## 评估

`-mode` skill 的好坏很主观，`create-skill` 那套测试-迭代的基准循环在这里没用。跟用户对一下感觉：读起来像他吗？漏了什么？然后交付。

只有触发准确率在实际使用中真成了问题，才去跑 description 优化循环。

## 什么时候别用

- 用户要的是某个具体任务的 skill（不是工作习惯）：单独用 `create-skill` 就够，不用挖记录。
- 用户只想固化一个很窄的工作流（比如「我怎么写提交信息」）。那是普通 skill，不是 mode skill。
