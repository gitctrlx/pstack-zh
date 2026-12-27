---
name: automate-me
description: "用于「automate me」、「创建/更新/刷新我的 -mode skill」、「把我的偏好或工作风格变成一个 skill」，或希望 agent 遵循用户的工作方式。通过 create-skill + unslop 起草或修订一个个人 -mode skill，可选地从最近的 transcript 拉取新鲜证据。"
disable-model-invocation: true
---

# Automate me

一个引导式流程，把用户的工作惯例变成 agent 会遵循的 skill。输出是一个为他们量身定做的 `-mode` skill（例如 `jay-mode`、`priya-mode`）。

这个 skill 编排另外三个：一个内联挖掘环节（见步骤 1）、Cursor 内置的 `create-skill`（编写）和 **unslop** skill（文字说明纪律）。它把它们排成顺序。它不替代它们。

## 流程

### 0. 检查已有 skill

递归查找与用户 handle 匹配的 `.cursor/skills/**/*-mode/SKILL.md` 和 `~/.cursor/skills/*-mode/SKILL.md`。Mode skill 可以住在个人分类目录里（`.cursor/skills/<handle>/`），不只在顶层。如果存在，用 `AskQuestion` 确认意图（除非他们已经说了「更新我的 skill」之类）：

- 更新已有 skill（重复运行的默认）
- 从头开始（罕见，做之前先问为什么）

更新模式改变流程的其余部分：
- 步骤 1 只挖掘 skill 上次编辑以来的历史（`git log -1 --format=%cI <path>`）。
- 步骤 2 问什么变了或缺了，而不是从零捕获什么。
- 步骤 4 原地编辑已有文件。保留用户没有反驳的章节。用新证据修订章节。只为真正新的规则添加新章节。

### 1. 挖掘他们的历史

在 fan out 之前定位活动工作区的 transcript。系统提示词指明了工作区的 `agent-transcripts/` 目录。只用那个路径。不要跨 `~/.cursor/projects/*/` glob。那会跨越工作区边界，读到无关项目的私人聊天。

在那个范围内调查最近的 agent 对话，找反复出现的模式。跨历史切片运行多个并行子 agent（例如最近 2-4 周，拆成 3 个切片，让每个都有足够材料）。按 **poteto-mode** skill 的 Subagents 章节，为工作挑选每个子 agent 的推理等级。每个切片挖掘子 agent 读取父级提供的、限定在工作区范围内的路径的 transcript，寻找下面的信号，并返回一份简短的结构化模式列表，附证据指针。默认值得猎取的信号：

- 回复偏好（长度、语气、格式、「说简单点」式纠正）
- 委派习惯（子 agent、模型、专门工作流、并行）
- 验证姿态（「完成」意味着什么、单元测试 vs 实地复现、评审者）
- 代码与文字说明纪律（风格、引用的原则、lint/格式化工具）
- 流程惯例（worktree、提交、PR、评审/合并工具）
- 元偏好（任务中途修 skill、提议新 skill）

在提升一个信号前跨切片交叉核对。在 2+ 个切片中看到的模式是高置信的。孤立的信号很弱，通常会被丢弃。

### 2. 直接问用户

挖掘会错过尚未出现的意图。用 `AskQuestion` 工具（结构化多选），而不是让用户从零打字。

形态：一两个问题，每个 4-6 个选项，类别问题用 `allow_multiple: true`。先宽泛（「哪些领域最重要？」），再对选中的领域跟进具体选项。结构化轮次之后，一个自由形式的聊天问题捕获选项错过的任何东西。

不要倾倒 20 个问题。

### 3. 聚类发现

把合并的信号分组成章节。常见的有（只用适用的）：

- **回复风格**：长度、语气、格式。
- **自主性**：多少事不用问就做、MCP 工具使用。
- **先理解**：在界定或调查一个改动时伸手去拿哪些 skill。
- **子 agent**：默认、并行、模型对任务、专门工作流。
- **文字说明 / 代码纪律**：原则、lint 工具、风格指南。
- **评审与验证**：复现姿态、验证 skill、实地测试工具。
- **流程**：git worktree、提交、PR、评审/合并工具。
- **Skill**：skill 编写习惯、先修 skill、提议新 skill。

**poteto-mode** skill 展示了形态。读它看粒度。不要复制它的内容。用户的规则和 poteto-mode 的不一样。

### 4. 起草 skill

用 Cursor 内置的 `create-skill` skill 来编写这个 skill。放置：

- 路径：保留已有 mode skill 的分类。对于新 mode，当仓库已为该 handle 建立个人分类时，用 `.cursor/skills/<handle>/<handle>-mode/SKILL.md`。否则默认项目里的 `.cursor/skills/<handle>-mode/SKILL.md`（或如果用户偏好个人 skill，用 `~/.cursor/skills/<handle>-mode/`）。
- Handle：用户的名字或选定的标识符。
- Frontmatter `description`：以他们的名字 + `/<handle>-mode` + 「以他们的风格工作」触发，而不是以「写代码」或「评审 PR」之类的通用关键词触发。
- Frontmatter 格式：遵循 `create-skill` 的 YAML 规则。把 `description` 保持为一个 YAML 标量。当标点或换行需要时，给它加引号或用 `description: >-` 加缩进的续行。
- Frontmatter `disable-model-invocation: true` 为默认。只有当用户明确想让他们的 mode 每一轮都应用时才退出。

### 5. 迭代文字说明

把 **unslop** skill 和 `create-skill` 的写作指南应用到每一行。

把草稿给用户看并接受反馈。预期多次迭代。无情地砍。Mode skill 不是手册。

### 6. 落地

在 main 之外的 worktree 里工作。提交并开一个 PR。不要直接 push 到 main。

## 护栏

- **不要对一次对话过拟合。** 一个说过一次又在另一次被反驳的偏好是噪声。在把它成文化前要求多个实例。
- **不要耍聪明。** 重述其他 skill 的内容、发明隐喻、或为 agent 读者写「诗意」的文字说明，是没有收益的成本。保持可操作。
- **引用，不要内联。** 用户依赖的其他 skill 应以路径引用的形式出现，而不是粘贴的摘录。他们在别处维护的任何原则文档也一样。
- **保持章节最小。** 只在用户在那里有一条具体的、非默认的规则时才添加章节。「沟通清楚」不是一个章节。「短段落。比较选项时用表格。只在条目真正平行时用要点。」才是。
- **惯例命名要通用。** 在祈使句里用「用户」或「人」，不要用作者的名字。
- **不要强求对称。** 如果用户没有值得写下的流程规则，就整个跳过流程章节。

## 评估

`-mode` skill 是主观产出。`create-skill` 式的测试/迭代基准循环在这里没用。和用户做 vibe 检查：它读起来像他们吗？漏了什么吗？然后交付。

只在 skill 的触发准确率在实践中成了问题时，才运行 description 优化循环。

## 何时不用

- 用户想要一个任务专属的 skill（不是工作惯例）：单独用 `create-skill`，不需要挖掘。
- 用户想捕获一个窄工作流（例如「我怎么写提交信息」）。那是一个普通 skill，不是 mode skill。
