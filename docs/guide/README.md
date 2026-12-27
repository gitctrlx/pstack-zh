# pstack 指南

当你停止事无巨细地管着 agent 时，pstack 效果最好。你描述你想要什么，以及你如何知道它完成了。`/poteto-mode` 挑选剧本，在步骤需要时运行其他 skill，并把证据展示给你。本指南用真实的提示词来教你这个习惯。

你将学到：

1. [设置 pstack](./01-setup.md)。安装插件，挑选你的模型。
2. [通过 `/poteto-mode` 路由工作](./02-poteto-mode.md)。给它一个目标，看它挑选剧本。
3. [理解代码](./03-understand.md)。一次只读调查，然后在编辑任何东西之前用 `/how`、`/why`、`/teach` 和 `/recall`。
4. [设计变更](./04-design.md)。在代码锁定形状之前，用 `/architect`、`/arena`、`/swarm`、`/interrogate`、原型和计划。
5. [构建并清理变更](./05-build-and-clean.md)。构建剧本、`/tdd`、`/unslop` 和 `/no-comments`。
6. [验证并交付](./06-verify-and-ship.md)。在真实 app 上证明行为，形式化验证测试很少触及的部分，用 `/benchmark-checklist` 审查数字，然后开一个聚焦的 PR 并推动它合并。
7. [在你睡觉时运行工作](./07-overnight.md)。先有信任再有循环，一份过夜契约，一份可审计的决策日志，以及能扩展到单个 agent 之外的 Projects 和自动化。
8. [用原则名来转向](./08-principles.md)。那 24 个能在任务中途重新定向 agent 的名字。
9. [让它成为你的](./09-make-it-yours.md)。你自己的 mode、用 `/correct` 处理重复错误，以及如何测试一次 skill 变更。
10. [配方与陷阱](./10-recipes-and-pitfalls.md)。可复制的提示词和要跳过的错误。

第一次按顺序读这些页面。之后，每一页都可以独立阅读。

当你卡住，或看不出哪个 skill 合适时，输入 [`/poteto-help`](../../skills/poteto-help/SKILL.md) 并附上你的问题：

```text
/poteto-help which skill should i use to review this branch?
```

它会回答，把一条可发送的提示词交给你，并链接答案来源的 skill 或指南页面。它不会启动工作，因为一次 pstack 运行要花真金白银的 token，所以由你在准备好时发送那条提示词。它只在你输入它时运行。

## 如果你只记住一件事

用你自己的话，给 agent 一个目标和一个检查它的方法：

```text
/poteto-mode the export writes duplicate rows when a retry lands mid-run. repro first, then fix and verify.
```

你不需要点名剧本或列出 skill。「repro first」和一个可检查的结果，就是 `/poteto-mode` 需要的全部路由信号。它会匹配 Bug fix 剧本，把步骤复制进一份 todo 清单，并在每一步触发时调用正确的 skill。

下一篇：[设置 pstack](./01-setup.md)。
