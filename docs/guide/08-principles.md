# 用原则名纠偏

pstack 把 24 条原则做成了各自独立的 skill。`/poteto-mode` 在每个多步骤任务开始时先读一遍它们的索引，套用任务触发的那几条，并在回复里逐条点名：用了哪条原则、它改变了哪个决定。

原则不是拿来调用的，是拿名字来纠偏的。每个名字背后都是一条 agent 已经读过的完整规则，所以一句话顶一段指令，方向指得更准。

## 纠偏实操

比如 agent 正要往三个现成的适配器上再焊第四个：

```text
use subtract before you add. delete the obsolete adapters first, then design what's left.
```

比如它因为构建通过了就宣布成功：

```text
apply prove it works. run the real import flow and show me the written records.
```

比如两个并行的尝试正要写同一个分支：

```text
separate before serializing shared state. give each attempt its own worktree, no locks.
```

每句话都管用，是因为背后的规则够具体。agent 在回复里照样得交代：这条规则改变了哪个决定。引用了原则却说不出改变了什么决定，说明它只是报了个名字，根本没用上。

## 24 条，逐条速览

核心原则管两件事：做多少，什么时候该回头重想设计。

- [Laziness Protocol](../../skills/principle-laziness-protocol/SKILL.md)：能删就删，改动越小越好，只要能解决问题。
- [Foundational Thinking](../../skills/principle-foundational-thinking/SKILL.md)：写逻辑之前，先定核心数据结构。
- [Redesign from First Principles](../../skills/principle-redesign-from-first-principles/SKILL.md)：新需求进来时，当作它从第一天就在，整体重新整合。
- [Attack the Premise](../../skills/principle-attack-the-premise/SKILL.md)：两次以上修复都失败时，把它们共享的那个前提写下来，下一次动手前先直接验它。
- [Subtract Before You Add](../../skills/principle-subtract-before-you-add/SKILL.md)：先卸掉死重，再往上盖。
- [Minimize Reader Load](../../skills/principle-minimize-reader-load/SKILL.md)：把读者得在脑子里同时端着的层级和隐藏状态压平。
- [Outcome-Oriented Execution](../../skills/principle-outcome-oriented-execution/SKILL.md)：重写直接收敛到目标设计，不保留用完即弃的兼容中间态。
- [Experience First](../../skills/principle-experience-first/SKILL.md)：在用户的结果和实现的方便之间，选前者。
- [Exhaust the Design Space](../../skills/principle-exhaust-the-design-space/SKILL.md)：没有先例时，做两三个互相竞争的原型。
- [Build the Lever](../../skills/principle-build-the-lever/SKILL.md)：把干活或证明的脚本做出来，审查者能重跑。agent 老是手工重复同一件事，就让它写出它想要的那个工具或 skill。一步能用脚本每次原样做完，就用脚本，agent 留着做判断。

架构原则管状态、校验和兼容性各自安放在哪。

- [Model the Domain](../../skills/principle-model-the-domain/SKILL.md)：反复出现的规则编码进一个结构里，不散落在条件判断中。
- [Boundary Discipline](../../skills/principle-boundary-discipline/SKILL.md)：在边界上校验，内部就信任类型。
- [Type System Discipline](../../skills/principle-type-system-discipline/SKILL.md)：让非法状态根本表示不出来。
- [Make Operations Idempotent](../../skills/principle-make-operations-idempotent/SKILL.md)：重试多少次，都收敛到同一个终态。
- [Migrate Callers Then Delete Legacy APIs](../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md)：迁移和删除一波做完。
- [Separate Before Serializing Shared State](../../skills/principle-separate-before-serializing-shared-state/SKILL.md)：先消除共享，再谈协调。

验证原则管什么才算证据。

- [Prove It Works](../../skills/principle-prove-it-works/SKILL.md)：验证真实产物，不验代理指标。
- [Fix Root Causes](../../skills/principle-fix-root-causes/SKILL.md)：改代码之前，先复现、先追到病因。
- [Sequence Work into Verifiable Units](../../skills/principle-sequence-verifiable-units/SKILL.md)：每个小单元以一次检查收尾，再开下一个。
- [Test Behavior, Not Implementation](../../skills/principle-test-behavior-not-implementation/SKILL.md)：断言使用者能观察到的行为——行为坏了测试就红，内部怎么改它都活着。
- [Explain the Number](../../skills/principle-explain-the-number/SKILL.md)：一个测出来的数，在任何人信任它、报告它之前，先说清什么在限制它，并排除它测的其实是别的东西。[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 把这件事拆成七个问题，答案都得来自真实运行。

委派原则让并行干活不乱套。

- [Guard the Context Window](../../skills/principle-guard-the-context-window/SKILL.md)：大批量阅读派给子 agent，结论留在主聊天里。
- [Never Block on the Human](../../skills/principle-never-block-on-the-human/SKILL.md)：可逆的活儿直接推进，做完把结果摆出来。

还有一条元原则：

- [Encode Lessons in Structure](../../skills/principle-encode-lessons-in-structure/SKILL.md)：同一句提醒说过两次，就把它变成 lint、检查或脚本。[`/correct`](../../skills/correct/SKILL.md) 把这条用在整个仓库上，见 [Make it yours](./09-make-it-yours.md#fix-the-environment-with-correct)。

别背这张清单。现在扫一眼，等你逮到 agent 在干一件「这里某个名字本可以拦住」的事，再回来翻。这套词就是这么记住的。

下一篇：[Make it yours](./09-make-it-yours.md)。
