# 把它变成你的

poteto-mode 是一个人的风格。它底下的剧本、路由和模型角色配上你的风格同样管用。这一页涵盖生成一个个人模式、从一次会话中捕获教训、修复仓库让 agent 不再重复错误、修剪面向 agent 的散文、编写一个专注的 skill，以及在信任一个 skill 变更之前测试它。

从比你以为的更小开始。你第一天不需要很多 skill，甚至不需要整个插件。平实地提示，观察 agent 在哪里失败，当同样的失败出现两次时添加一个 skill 或一个检查。

## 用 `/automate-me` 生成你自己的模式

```text
/automate-me
```

你不用描述你的风格，因为 [`/automate-me`](../../skills/automate-me/SKILL.md) 从你的历史中读出它。它挖掘活动工作区里你最近的记录，寻找重复的偏好，涵盖你喜欢的回复、委派、验证、代码、散文和流程，然后问你哪些模式真的是你。它通过 Cursor 内置的 `create-skill` 流程起草 `.cursor/skills/<your-name>-mode/SKILL.md`，让草稿通过 [`/unslop`](../../skills/unslop/SKILL.md)，并从一个 worktree 打开一个 PR，这样你像审查任何其他变更一样审查它。

每当你的习惯漂移时再运行它：

```text
/automate-me update my mode skill with everything since its last edit
```

更新模式只挖掘 skill 上次改变以来的历史。它保留你没有反驳的规则，修订有新证据的那些，只为新模式添加小节。

## 用 `/reflect` 捕获一次会话的教训

在一个教会你某件事的任务之后，立即运行：

```text
/reflect that took way too long. capture what we learned so the next run doesn't repeat it.
```

[`/reflect`](../../skills/reflect/SKILL.md) 读取记录，只保留会改变未来 agent 工作的教训，并把提案分成 `Accepted`、`Rejected` 和 `Backlog`。它在任何 skill 变更之前等待你的批准。只批准一个会改变未来决定的提案。一次奇怪的会话是轶事，不是规则。

## 用 `/correct` 修复环境

当你一再为同一个错误纠正 agent 时，修复属于仓库，而不是你的下一个提示词。按它们保持得有多好给选项排名：

1. 用架构或更好的数据结构让错误不可能发生。
2. 用类型，或用一个其错误点名修复方法的 lint 或 CI 检查来阻塞它。
3. 用一个测试抓住它。
4. 把它写成文档或 agent 规则。当 agent 跳过一条规则时什么都不会失败，所以这排最后。

人工审查不在清单上。一个必须在每个 PR 上抓住同一个错误的审查者，正是这要修复的问题。[`/correct`](../../skills/correct/SKILL.md) 做这份工作：

```text
/correct agents keep calling the database client directly instead of going through the repository layer
```

它读取最近的提交、revert、审查评论和解释变通办法的评论，然后把错误分组。一类错误发生了两次就算数。它以能奏效的最高层级、每类一个提交地修复最频繁的类别，并证明每个新检查在一个真实的过去错误上失败。它还在 agent 指令文件里保留一张表，把每条规则与什么强制它配对，这样一条什么都不强制的规则会作为重复出现。回复列出每一类及其证据、所选层级，以及为什么更高层级行不通。

不带参数运行它，它会自己从历史中找到类别。`/reflect` 和 `/correct` 分工。`/reflect` 从一次会话改进 skill。`/correct` 改变仓库，让一类错误无法回来。当修复是一个新边界时，把它与 `/architect` 配对。[Run many projects in parallel](./07-overnight.md#run-many-projects-in-parallel) 有一个在整个仓库上同时做这两件事的提示词。

## 用 `/no-prose` 修剪面向 agent 的散文

```text
/no-prose
```

[`/no-prose`](../../skills/no-prose/SKILL.md) 审计范围内无结构的面向 agent 的 markdown（`AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**` 和架构文档），把可机械强制的主张编码为代码、类型、lint 或测试，并删除代码或现有检查已经强制的主张。如果散文存活，它会按照 [Eval playbook](../../skills/poteto-mode/playbooks/eval.md) 运行一个 3 臂盲法消融，并删除任何未达到预注册修剪标准的文本。

`/correct` 和 `/no-prose` 分工。`/correct` 从重复的 agent 错误出发并编码修复。`/no-prose` 自上而下审计现有的文档、规则和 skill，并删除未通过盲法消融的散文。

## 编写一个专注的 skill

当你已经知道你想捕获的工作流时：

```text
/poteto-mode write a skill for verifying database migrations in this repo
```

写一个 skill 匹配 [Authoring or modifying a skill playbook](../../skills/poteto-mode/playbooks/authoring-a-skill.md)，它通过 Cursor 内置的 `create-skill` 路由，验证 frontmatter 和链接，并通过 Opening a PR 剧本交付结果。面向 agent 的散文比面向人的散文门槛更高，因为一句无用的话会变成某个未来 agent 遵循的指令。让剧本守住那个门槛，而不是徒手写一个 `SKILL.md`。

两个特殊情况有它们自己的生成器。一个必须驱动你的应用并证明行为的 skill 是验证 skill，所以改用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 和 [`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md)。一个用模型检查器、证明或另一个验证器检查你的代码某个性质的 skill 是形式化验证 skill，所以用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 和 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。[Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) 涵盖这两种。

## 用 `/technical-writing` 按标准写文档

skill 不是你交付的唯一散文。对于文档、RFC、readme、PR 描述和提交消息：

```text
/technical-writing review the readme changes
```

[`/technical-writing`](../../skills/technical-writing/SKILL.md) 应用一个分层标准。它的目标是疲惫的工程师一遍就能读懂的散文。它先选择文档的模式（教程、操作指南、参考或解释），然后逐句推进：谁做什么、一句一个想法、没有什么能读出两种意思。用它审查你或一个 agent 刚写的东西，或在你要求一份文档时预先点名它。

## 盲测一个 skill 变更

一个 skill 编辑影响每个未来会话，所以像对待它所是的实验那样测试它。采用别人的 skill 也是如此。在保留它之前，检查它是否让 agent 在你的工作上变得更好。

```text
/poteto-mode run the eval playbook on this skill change. same task for both variants, candidates stay blind.
```

当一个 skill 反复失手而你知道它应该做什么时，在一个任务里改变并测试它：

```text
/poteto-mode update the review skill so it flags missing migrations, and eval the change.
```

预先要求 eval 让编辑保持诚实。一个从一次糟糕会话写出的修复倾向于过拟合那次会话，而经过许多次编辑，skill 会漂移。eval 在漂移交付之前抓住它。

[Eval playbook](../../skills/poteto-mode/playbooks/eval.md) 围绕一个失败模式构建：观察者效应。一个知道自己在被评估的 agent 行为不同。所以候选 agent 在净化过的目录里得到一个看起来自然的任务，永不见到「eval」或「candidate」这些词，也永不知道彼此的存在。一个评审在中性标签下给所有产出打分，链条遵循情况从每个候选实际读了哪些文件来评分，而不是从它声称的。

在接受结论之前自己读每一份产出。如果你不同意评审，先怀疑评分标准，再怀疑你的判断。

## 用 `/make-bot-ui` 构建一个 bot UI

一个情境性的 skill 是为 Grok Bot 用户准备的。[`/make-bot-ui`](../../skills/make-bot-ui/SKILL.md) 构建一个小页面，其按钮通过 webhook 例程唤醒一个 bot。例如，你可以滑动浏览一个审查队列，让每次滑动要求 bot 对那个条目采取行动。你机器上的一个服务器握有 webhook 的发送者密钥，所以密钥永不到达浏览器或聊天。这个 skill 还涵盖在 Tailscale 上暴露页面。

**陷阱：** 不要因为一个 skill 表现不佳就在任务中途编辑它。在它自己的 PR 里修复它，让任务继续推进。一个与功能工作纠缠在一起交付的 skill 编辑对审查不可见，也不可能评估。

下一篇：[Recipes and pitfalls](./10-recipes-and-pitfalls.md)。
