### Hillclimb

**你拥有指标和实验的完整性。监督和审查。委派尝试。** 用于针对一个目标持续、迭代地改进一个可测量的东西。一次性修复是 Bug fix 或 Perf issue。这是循环。

核心纪律：一个变更、一次测量、保留或回退。绝不叠加未测试的变更，绝不从代码检查声称胜利（**prove-it-works** 原则 skill）。

1. 在选择指标之前，先摸清工作负载和架构。追踪目标，指出能移动结果的现实工作负载维度（数据规模、历史、状态、并发），并选择一个复现用户抱怨的案例。如果没有案例复现它，修复复现而不是爬山。然后固定一个指标、算作更好的方向，以及一个可检查的停止谓词，它把目标与尝试次数下限配对，让幸运的早期胜利无法结束运行（例子 "at least 50% better than baseline and at least 10 iterations" 就是这个形状）。用户给出数字时用用户的，否则商定它们。
2. 构建测量 harness，证明其敏感性，然后冻结它（**build-the-lever** 原则 skill）。运行形成对比的现实工作负载，确认目标案例复现症状而更容易的案例按预期分离。如果 harness 无法区分它们，修订工作负载或指标。在冻结之前用 **benchmark-checklist** skill 审查 harness，并让它打印其错误计数和所做工作的计数。冻结后，一个可重复的命令发出指标，采样足以越过噪声（N 次的中位数，而不是单次运行）。在任何变更之前，记录基线指标和回归门（必须持续通过的测试）的一次绿色运行。
3. 通过 **show-me-your-work** skill 打开决策日志。一个 `decision.tsv`，每次尝试一行：id、假设、变更、之前、之后、delta、测试、结论（保留或回退）、备注。每次尝试前读它。让它留在树外（gitignored）。
4. 把每个假设扎根于步骤 1 的架构模型，让它指出一个具体机制（"defer X off the boot path because it blocks first paint"），而不是 "try memoizing something"。对于性能指标，按 Perf issue 剧本（`playbooks/perf-issue.md`）步骤 2 的性能箴言排序假设。只借它们的顺序，不借该步骤的停止规则。
5. 循环，每次迭代一个假设：
   - 用你配置的 hillclimb 模型（默认 `claude-opus-5-5-xhigh-fast`）把变更交给子 agent，范围紧。按 Subagents 一节为每个子 agent 选择推理级别。监督和审查 diff，而不是自己打它（**guard-the-context-window** 原则 skill）。当多个独立假设同时活跃时，把它们分发给并行子 agent，各自在自己的 worktree 中（**separate-before-serializing-shared-state** 原则 skill）。
   - 用冻结的 harness 测量之前和之后，并运行回归门。
   - 只在指标移动越过噪声且门保持绿色时接受。否则完整回退变更。一个"可能有帮助"的调整不保留。
   - 每个接受的修复一个提交，只暂存你改的文件（`git add <files>`，绝不用 `-A`）。无论保留还是回退，都记录该行。
   每次迭代以一次检查结束，下一次才开始（**sequence-verifiable-units** 原则 skill）。如果运行无人值守，只借 Autonomous run 剧本（`playbooks/autonomous-run.md`）的唤醒机制，不借它的停止规则。
6. 推进越过第一个平台期。在停滞、连续多次拒绝时，转换类别、组合接近命中的、重读源码，或在断定山已爬完之前尝试更激进的东西。正确性和简单性胜过数字。回退一个破坏行为的胜利，保留一个保持数字的简化（**laziness-protocol** 原则 skill）。
7. 当谓词满足时停止，或当剩余想法边际且不值得其成本时停止。不要放松谓词去满足它，也不要在便宜的未试假设还剩时退出。如果你卡住了，把它摆出来而不是空转。
8. 用按落地顺序堆叠的已接受提交运行 **Opening a PR**。

**回复：** 指标和目标、基线到最终及百分比 delta、运行的迭代（保留 vs 回退）、每个接受的修复一行、`decision.tsv` 路径，以及如果被推得更远你下一个会尝试的最佳想法。
