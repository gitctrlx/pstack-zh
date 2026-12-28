### Refactoring

**契约归你管。结构可以变，行为不能变。** 这和 Feature（加行为）、Bug fix（纠正行为）是两回事。

清理时要是发现缺了功能、或者藏着真 bug，拆出去单独处理，先对着钉死的契约把结构改动交付了。推倒重设计可以，但要明说，并转到 Feature。规模大或牵一发动全身的结构工作归 **figure-it-out** skill；这个剧本管的是聚焦到中等规模的改动。

1. 先把行为契约钉死。摸清受影响子系统的现状，搞懂契约到底是什么，然后在动任何结构之前，写一个特征化测试、快照或等价性 harness，把当前行为固定下来。这块没覆盖，就先写钉子再碰结构。类型检查和 lint 不算钉子。
2. 按 **principle-model-the-domain**，指出代码缺的是什么结构。形状已经清楚、又局限在局部的地方，平淡无奇的代码就留着。重塑必须删掉分支或消灭非法状态，而不是再加一层间接。
3. 说清目标形状。如果今天从零写，模块怎么分、类型怎么定、调用关系长什么样（**principle-foundational-thinking**、**principle-redesign-from-first-principles**）。目标跨函数边界的，先跑 **architect** skill 定形状，再动手搬。
4. 先做减法，再做加法。引入新形状之前，先删死代码、合并只有一个调用方的包装、去掉多余的校验、清理孤儿引用（**principle-subtract-before-you-add**）。能到达目标形状的最小改动，就是要交付的改动（**principle-laziness-protocol**）。「可能有帮助」的投机式清理，一律回退。
5. 小步推进，每一步都不改变行为，钉子全程保持全绿。改 API 形状时，所有调用方在同一波里迁完，旧 API 随即删除（**principle-migrate-callers-then-delete-legacy-apis**）。不留兼容垫片，不搞新旧双轨。每个重命名都要对着实际文件抽查——字符串、文档、反向引用里的用法，重命名工具会悄悄漏掉。机械性的编辑派给子 agent，用你配置的 refactoring 模型（默认 `claude-opus-5-5-xhigh-fast`），范围给具体：文件路径、要搬的名字、必须守住的行为。每个子 agent 用多强的推理，按 Subagents 一节选。
6. 在真实产物上证明行为没变，「能编译」不算（**principle-prove-it-works**）。重塑规模较大时做等价性检查：写脚本 diff 新旧输出、拿录好的基线在新代码上重放，或者用对应的 control skill 在匹配的界面上冒烟跑一遍。
7. 确认这次改动值得留。衡量标准是读代码的负担有没有变小（**principle-minimize-reader-load**）。diff 没有在任何地方减轻阅读负担，就回退。
8. rebase 成一串小而有序的提交：先减法提交，再重塑，最后收尾清理。用 **sequence-verifiable-units** 原则 skill 组织顺序，让每个不改变行为的切片在下一步开始前都是绿的。然后跑 **Opening a PR**。

**回复：** 改了什么结构、钉子是什么、等价性怎么证明的、阅读负担变了多少、交付了什么、回退了什么。不引入新行为。
