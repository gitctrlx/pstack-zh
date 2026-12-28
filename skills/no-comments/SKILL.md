---
name: no-comments
description: "派 Comment Sicko 出场，修掉被接受的发现，并为声称存在的约束提出固化方案。"
disable-model-invocation: true
---

# No comments

派 Comment Sicko 出场，处理它被接受的发现。

听它的——它看问题的眼光是新鲜的。

## 范围

用调用方给的文件或 diff。没给就用当前分支相对基线分支（默认 `main`）的 diff，包括工作区里的改动。

## 步骤

1. 派一个 `subagent_type: "comment-sicko"` 的 `Task`，把范围传给它。每个子 agent 的推理等级按活来选，见 **poteto-mode** skill 的 Subagents 一节。不要复述它的规则。
2. 看它的报告和 diff。这些要拒绝：改了应用代码的、跑出范围的、删了受例外保护的注释的、`MUST KILL` 理由说错的、把有意保留的代码当罪犯的标记。指出「我们自己的代码有意外之处」的重塑类标记，仍然要处理，不要把那些注释恢复回来。一条「保留」只有在证明它讲的是我们改不了的东西时才成立。还要核查有没有漏掉范围内的 lint 和 TypeScript 抑制。关乎正确性或安全的抑制，仍然是可执行的 `MUST KILL`。恢复删除时，必须有确切的例外依据和范围内的证明。接受一条单薄的 `IMPORTANT` 或 `do not remove` 的 kill/keep 之前，先追踪它的符号，或对它跑 `/why`。kill 拿不准，就不要恢复；keep 被推翻或仍拿不准，就删掉它。报告被拒绝的，回滚后点明失败原因重跑一次。第二次还被拒绝，就把问题报为未决，并让 `/no-comments` 失败。
3. 被接受的标记里琐碎的，直接修：删死路径、去掉参数、用真正的 API。哪个修复需要先定形状，就为被接受的这一组连同周边代码跑一次 `/architect`，停在草图为止。形状归 architect 定，实现是第 4 步的事。
4. 在范围内做最小的根因修复。点名的绕路办法一个不留。根因在范围外，就先合入范围内最小的修复，其余报为未决。**principle-fix-root-causes** 和 **principle-redesign-from-first-principles** 两个 skill 只管意图方向，都不授权你拓宽围栏、或去修围栏外的同类问题。永远不要外挂治症状的守卫。
5. 约束类注释会说 `do not remove`、`do not change wording` 或 `talk to X before changing`。讲我们改不了的东西的，保留。再提出范围内最便宜的固化办法：类型、运行时、测试或 CI lint。等交互批准；无人值守和 eval 需要调用方预先批准。批准了就先固化、再删注释。没批准就删掉注释，把约束报为未决，并勾勒范围外要做的事。
6. 汇报：删了多少、恢复了哪些注释、重跑情况、architect 草图、做了哪些修复、固化提议、已落地的固化、没被强制执行的约束，以及其他未决事项。
