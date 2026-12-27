---
name: no-comments
description: "派生 Comment Sicko，修复接受的发现，并为声称的约束提供编码方案。"
disable-model-invocation: true
---

# No comments

派生 Comment Sicko。对接受的发现采取行动。

尊重 Comment Sicko 的新鲜视角。

## 范围

使用调用方的文件或 diff。否则使用当前相对于基底分支的 diff，默认 `main`，包括工作树。

## 步骤

1. 用 `subagent_type: "comment-sicko"` 派生 `Task`。传递范围。按 **poteto-mode** skill 的 Subagents 小节，为工作挑选每个子 agent 的推理等级。不要重述它的规则。
2. 检查它的报告和 diff。拒绝应用代码编辑、范围逃逸、受例外保护的删除、误述的 `MUST KILL` 理由，以及把保留的故意代码当作有罪的标记。对我们代码意外之处的重塑标记保持可行动。不要恢复那些注释。一个保留只有在证明它关于我们无法改变的事物时才存活。审计遗漏的范围化 lint 和 TypeScript 抑制。正确性或安全抑制保持可行动的 `MUST KILL`。只用确切例外和范围化证明恢复删除。在接受单薄的 `IMPORTANT` 或 `do not remove` 的 kill 或 keep 之前，追踪它们的符号或对它运行 `/why`。如果一个 kill 含糊，不要恢复。如果一个 keep 被驳倒或仍含糊，删除它。回退并重跑一份被拒绝的报告，点名失败。拒绝第二份，报告它开放，并让 `/no-comments` 失败。
3. 通过删除死路径、丢弃参数或使用真实 API，直接修复琐碎的接受标记。如果任何修复需要形状，为接受集和周围代码运行一次 `/architect`。停在草图。Architect 定形状。步骤 4 实现。
4. 在范围内实现最小的根因修复。移除每个点名的变通办法。如果根因在范围外，落地最小的范围内修复并报告其余开放。**principle-fix-root-causes** 和 **principle-redesign-from-first-principles** skill 只指导意图。两者都不授权拓宽围栏或修复围栏外的实例。永远不要外挂症状守卫。
5. 约束注释说 `do not remove`、`do not change wording` 或 `talk to X before changing`。留下关于我们无法改变事物的保留。提供最便宜的范围内类型、运行时、测试或 CI lint。等待交互批准。无人值守和 eval 需要调用方预批准。如果批准，编码然后删除。否则删除，报告约束开放，并勾勒范围外工作。
6. 报告删除计数、恢复的注释、重跑、architect 草图、修复、编码提议、编码、未执行的约束和其他开放工作。
