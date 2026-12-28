### 性能问题

**测量这条线归你管：规划、评审、核对数字。** 每个修复都要挂到一次测量上，别拿读源码代替测量。

1. 用对应的 control skill 抓一条基线 trace。基线和之后每个数字，都用 **benchmark-checklist** skill 过一遍。
2. 顺着代码追，摸清假设的依据。没先跑过，就别断言性能上限。
   按顺序试这几条性能口诀，从最便宜的开始：
   1. 别做。结果没人用的活，直接停掉，而不是想办法把它做便宜。
   2. 做，但别做第二遍。
   3. 少做。
   4. 晚点做。
   5. 趁人不注意时做。
   6. 并发做。
   7. 做得更便宜。

   前面的口诀已经达标，就停。
3. 依据 trace 规划修复。要跨函数边界的话，先跑 `architect`。实现交给子 agent，用你配置的 perf-issue 模型（默认 `claude-opus-5-5-xhigh-fast`）。每个子 agent 用什么推理档位，按 Subagents 一节来定。评审 diff，再抓一条修复后的 trace。
   用上 **sequence-verifiable-units** 原则 skill：每次尝试先验证，再试下一次。
4. 解析并对比产物（JSON 转 sqlite、diff）。「Inconclusive」或测错了界面，都不算通过。标出来。
5. 把测量结果写进 PR。
6. 跑 **Opening a PR**。

想对着一个指标持续打磨、而不是一次性修复的，用 Hillclimb 剧本（`playbooks/hillclimb.md`）。

**回复：** 基线数字、修复后数字、差值、产物路径。
