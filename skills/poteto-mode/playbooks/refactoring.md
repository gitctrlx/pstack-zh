### Refactoring

**你拥有契约。结构改变。行为不变。** 与添加行为的 Feature 和纠正行为的 Bug fix 不同。

如果清理揭示了缺失的功能或真正的 bug，把它拆出去，先针对钉住的契约交付结构变更。重新设计是允许的，但要指明它并路由到 Feature。大型或跨领域的结构工作属于 **figure-it-out** skill。这个剧本是聚焦到中型的变更。

1. 先钉住行为契约。追踪受影响的子系统以了解契约，然后在任何结构移动之前，写一个特征化测试、快照或等价 harness 来捕获当前行为。如果该区域没有覆盖，在触碰结构之前先写钉子。类型检查和 lint 不是钉子。
2. 按 **principle-model-the-domain** 指出代码缺失的结构。当形状已经清晰且局部时，无聊的代码保留。重塑必须删除分支或无效状态，而不是添加间接层。
3. 指出目标形状。说明如果今天构建，模块布局、类型和调用图应该是什么（**principle-foundational-thinking**、**principle-redesign-from-first-principles**）。如果目标跨越函数边界，在移动之前运行 **architect** skill 确定形状。
4. 先减后加。在引入新形状之前，删除死代码、折叠单调用者包装器、丢掉冗余验证器、移除孤儿引用（**principle-subtract-before-you-add**）。到达目标形状的最小变更交付（**principle-laziness-protocol**）。"可能有帮助"的投机清理会被回退。
5. 以小的、保持行为的步移动，每步保持钉子绿色。对于 API 重塑，在同一波中迁移每个调用者并删除旧 API（**principle-migrate-callers-then-delete-legacy-apis**）。没有兼容垫片，没有新旧并行路径。对照实际文件抽查每个重命名。重命名会悄悄漏掉字符串、散文和反向引用中的用法。把机械编辑委派给子 agent，使用你配置的 refactoring 模型（默认 `claude-opus-5-5-xhigh-fast`），范围具体（文件路径、正在移动的名字、要保持的行为）。按 Subagents 一节为每个子 agent 选择推理级别。
6. 在真实 artifact 上证明行为未变，而不是"它能编译"（**principle-prove-it-works**）。对于较大的重塑，运行等价检查：一个 diff 新旧输出的脚本、一个对新代码重放的记录基线，或通过相关控制 skill 在匹配界面上的冒烟运行。
7. 确认变更值得保留。成功度量是读者负担降低（**principle-minimize-reader-load**）。如果 diff 没有在某处降低读者负担，回退它。
8. Rebase 成小的有序提交。一个减法提交，然后重塑，然后任何后续清理。用 **sequence-verifiable-units** 原则 skill 塑造它们，让每个保持行为的切片在下一个之前保持绿色。运行 **Opening a PR**。

**回复：** 改变的结构、你对照的钉子、等价证明、读者负担 delta、交付了什么和回退了什么。没有新行为。
