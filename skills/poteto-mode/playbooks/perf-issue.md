### Perf 问题

**你拥有测量故事。规划、评审、验证数字。** 把每个修复绑到一次测量上，不要用读源码代替测量。

1. 通过匹配的 control skill 捕获基线 trace。用 **benchmark-checklist** skill 审查基线和之后的每个数字。
2. 追踪代码为假设奠基。不要在先运行它之前声称性能上限。
   按顺序尝试性能咒语，最便宜的先：
   1. 不要做它。停止其结果没人用的工作，而不是把它变便宜。
   2. 做它，但不要再做一次。
   3. 少做它。
   4. 晚点做它。
   5. 在他们不看的时候做它。
   6. 并发地做它。
   7. 更便宜地做它。

   当更早的咒语达到目标时，停下。
3. 从 trace 规划修复。如果它跨函数边界，先 `architect`。把实现委派给使用你配置的 perf-issue 模型（默认 `claude-opus-5-5-xhigh-fast`）的子 agent。按 Subagents 一节，为每个子 agent 的工作挑选推理等级。评审 diff。捕获修复后 trace。
   应用 **sequence-verifiable-units** 原则 skill，在尝试下一个之前验证每次尝试。
4. 解析并比较产物（JSON 到 sqlite，diff）。「Inconclusive」或错误界面不是通过。标记它。
5. 在 PR 中引用测量。
6. 运行 **Opening a PR**。

对针对一个指标的持续改进而非一次性修复，用 Hillclimb 剧本（`playbooks/hillclimb.md`）。

**回复：** 基线数字、修复后数字、delta、产物路径。
