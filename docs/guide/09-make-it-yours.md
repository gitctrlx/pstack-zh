# 把它变成你的

poteto-mode 是一个人的风格。它底下的剧本、路由和模型分工，换成你的风格照样好用。这一页讲：生成你自己的个人模式、把一程的教训沉淀下来、修仓库让 agent 不再重犯同样的错、修剪写给 agent 看的文字、写一个专注的 skill，以及在信任一处 skill 改动之前先测它。

起步比你想的小。第一天你不需要一堆 skill，甚至不需要整个插件。提示词就大白话写，看 agent 在哪儿栽跟头；同样的失败出现两次，再加一个 skill 或一道检查。

## 用 `/automate-me` 生成你自己的模式

```text
/automate-me
```

你不用描述自己的风格，[`/automate-me`](../../skills/automate-me/SKILL.md) 会从你的历史里读出来。它挖掘当前工作区里你最近的运行记录，找反复出现的偏好——回复、委派、验证、代码、文字、流程各方面——然后问你哪些模式真的是你。它通过 Cursor 内置的 `create-skill` 流程起草 `.cursor/skills/<your-name>-mode/SKILL.md`，草稿过一遍 [`/unslop`](../../skills/unslop/SKILL.md)，再从一个 worktree 开 PR，你像审任何改动一样审它。

习惯漂移了就再跑一次：

```text
/automate-me update my mode skill with everything since its last edit
```

更新模式只挖 skill 上次改动之后的历史。你没推翻过的规则保留，有新证据的修订，只有新模式才新增小节。

## 用 `/reflect` 沉淀一程的教训

一程活儿让你学到了东西，紧接着就跑：

```text
/reflect that took way too long. capture what we learned so the next run doesn't repeat it.
```

[`/reflect`](../../skills/reflect/SKILL.md) 读运行记录，只留下能改变未来 agent 做法的教训，提案分成 `Accepted`、`Rejected`、`Backlog` 三堆。任何 skill 改动之前，它都等你批准。只批准那种能改变未来某个决定的提案。一次离奇的会话是轶事，不是规则。

## 用 `/correct` 修环境

同一个错误你纠正 agent 一遍又一遍，那修复该落在仓库里，不该落在你的下一条提示词里。选项按「管得住的程度」排序：

1. 用架构或更好的数据结构，让错误根本不可能发生。
2. 用类型挡住，或者用 lint、CI 检查挡住，报错信息里直接写明怎么修。
3. 用测试抓住它。
4. 写成文档或 agent 规则。agent 跳过一条规则，什么都不会失败，所以它排最后。

人工审查不在这张单子上。每个 PR 都得靠审查者抓住同一个错误——这正是要修的问题本身。[`/correct`](../../skills/correct/SKILL.md) 来干这活儿：

```text
/correct agents keep calling the database client directly instead of going through the repository layer
```

它读最近的提交、revert、审查评论，以及那些解释变通办法的注释，把错误归成类。发生过两次才算一类。最频繁的几类逐类修，一类一个提交，用能奏效的最高层级，并证明每道新检查在一个真实的过往错误上确实会失败。它还在 agent 指令文件里维护一张表，把每条规则和「什么在强制它」配对——一条没人强制的规则，就会以「重复出现」的姿态暴露出来。回复里逐类列出证据、选的层级、为什么更高层级行不通。

不带参数跑，它自己从历史里找类别。`/reflect` 和 `/correct` 分工明确：`/reflect` 从一程会话里改进 skill，`/correct` 改仓库，让一类错误再也回不来。修复涉及新边界时，和 `/architect` 搭配。[Run many projects in parallel](./07-overnight.md#run-many-projects-in-parallel) 里有一条提示词，在整个仓库上把两件事一起做了。

## 用 `/no-prose` 修剪写给 agent 的文字

```text
/no-prose
```

[`/no-prose`](../../skills/no-prose/SKILL.md) 审计范围内无结构的、写给 agent 看的 markdown（`AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**` 和架构文档）：能机械强制的主张，编码成代码、类型、lint 或测试；代码或现有检查已经在强制的，直接删。文字要是活了下来，它就按 [Eval 剧本](../../skills/poteto-mode/playbooks/eval.md) 跑一轮三臂盲法消融，达不到预先登记的修剪门槛的，一律删。

`/correct` 和 `/no-prose` 也是分工：`/correct` 从反复出现的 agent 错误出发，把修复编码进去；`/no-prose` 自上而下审计现有的文档、规则和 skill，删掉过不了盲法消融的文字。

## 写一个专注的 skill

你已经知道想沉淀什么流程时：

```text
/poteto-mode write a skill for verifying database migrations in this repo
```

写 skill 会命中 [Authoring or modifying a skill 剧本](../../skills/poteto-mode/playbooks/authoring-a-skill.md)：走 Cursor 内置的 `create-skill`，校验 frontmatter 和链接，最后通过 Opening a PR 剧本交付。写给 agent 的文字，门槛比写给人的高——一句没用的话，会变成某个未来 agent 遵循的指令。让剧本替你守这个门槛，别徒手写 `SKILL.md`。

两种特殊情况有各自的生成器。必须驱动你的应用、证明行为的 skill 是验证 skill，改用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 和 [`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md)。用模型检查器、证明或其他验证器检查代码性质的 skill 是形式化验证 skill，用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 和 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。两种都在 [Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) 里讲。

## 用 `/technical-writing` 按标准写文档

你交付的文字不只有 skill。文档、RFC、readme、PR 描述、提交信息：

```text
/technical-writing review the readme changes
```

[`/technical-writing`](../../skills/technical-writing/SKILL.md) 套的是一套分层标准，目标是让累了一天的工程师一遍读懂。它先定文档的模式（教程、操作指南、参考、解释），然后逐句打磨：谁做什么、一句一个想法、没有一句话能读出两种意思。拿它审你或 agent 刚写完的东西，或者要文档时一开始就点名它。

## 盲测一处 skill 改动

一处 skill 改动影响之后每一程会话，所以拿对待实验的态度测它。引入别人的 skill 也一样。留下来之前，先确认它真让 agent 在你的活儿上变好了。

```text
/poteto-mode run the eval playbook on this skill change. same task for both variants, candidates stay blind.
```

skill 老是失手、而你知道它该怎么做时，在一个任务里改完就测：

```text
/poteto-mode update the review skill so it flags missing migrations, and eval the change.
```

一开始就要求 eval，改动才诚实。照着一程糟糕会话写出的修复，容易过拟合那一程；改的次数多了，skill 就慢慢漂移。eval 在漂移交付之前把它逮住。

[Eval 剧本](../../skills/poteto-mode/playbooks/eval.md) 围绕一个失败模式设计：观察者效应。知道自己在被评估的 agent，行为会变样。所以候选 agent 拿到的是净化目录里一个看起来很自然的任务，永远看不到「eval」「candidate」这些词，也不知道彼此的存在。一位评审在中性标签下给所有产出打分；「有没有沿着链条走」按每个候选实际读了哪些文件来判，不按它自称的。

接受结论之前，每份产出都自己读一遍。跟评审意见不一致时，先怀疑评分标准，再怀疑自己的判断。

## 用 `/make-bot-ui` 做一个 bot 界面

有个小众 skill 是给 Grok Bot 用户的。[`/make-bot-ui`](../../skills/make-bot-ui/SKILL.md) 做一个小页面，按钮通过 webhook 例程唤醒 bot。比如滑动浏览一个审查队列，每滑一下就让 bot 处理那一条。你机器上的一个服务器握着 webhook 的发送密钥，密钥永远到不了浏览器或聊天里。这个 skill 也讲怎么把页面暴露到 Tailscale 上。

**陷阱：** skill 表现不好，别在任务中途改它。在它自己的 PR 里修，任务照常推进。一处和功能开发缠在一起交付的 skill 改动，审查时看不见，也没法评估。

下一篇：[Recipes and pitfalls](./10-recipes-and-pitfalls.md)。
