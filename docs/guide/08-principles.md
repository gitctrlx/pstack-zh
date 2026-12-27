# 用原则名纠偏

pstack 把 24 条原则作为独立的 skill 交付。`/poteto-mode` 在每个多步骤任务开始时读取它们的索引，应用任务触发的那些，并在回复中点名每条已应用的原则以及它改变的决定。

你不调用原则。你用它们的名字来纠偏。每个名字都指向一条 agent 已经读过的完整规则，所以一句话比一段指令更精确地重定向工作。

## 纠偏实操

假设 agent 正要把一个新的适配器拴到三个现有的上面：

```text
use subtract before you add. delete the obsolete adapters first, then design what's left.
```

假设它因为构建通过就宣称成功：

```text
apply prove it works. run the real import flow and show me the written records.
```

假设两个并行的尝试正要写同一个分支：

```text
separate before serializing shared state. give each attempt its own worktree, no locks.
```

每句话都落地，是因为它背后的规则是具体的。agent 仍然必须在回复中说明那条规则改变了哪个决定。一个背后没有决定的原则引用，意味着 agent 点名了规则却没有应用它。

## 这 24 条，简述

核心原则决定构建多少、何时重新思考设计：

- [Laziness Protocol](../../skills/principle-laziness-protocol/SKILL.md) 偏好删除和解决问题的最小变更。
- [Foundational Thinking](../../skills/principle-foundational-thinking/SKILL.md) 在写逻辑之前选择核心数据结构。
- [Redesign from First Principles](../../skills/principle-redesign-from-first-principles/SKILL.md) 把一个新需求当作它从第一天起就在那里一样整合进来。
- [Attack the Premise](../../skills/principle-attack-the-premise/SKILL.md) 写下两次或更多失败修复共享的前提，并在下一次修复之前直接测试它。
- [Subtract Before You Add](../../skills/principle-subtract-before-you-add/SKILL.md) 在死重之上构建之前先移除它。
- [Minimize Reader Load](../../skills/principle-minimize-reader-load/SKILL.md) 折叠读者必须在脑子里握住的层和隐藏状态。
- [Outcome-Oriented Execution](../../skills/principle-outcome-oriented-execution/SKILL.md) 把重写收敛到目标设计，而不是保留一次性的兼容状态。
- [Experience First](../../skills/principle-experience-first/SKILL.md) 选择用户的结果而非实现便利。
- [Exhaust the Design Space](../../skills/principle-exhaust-the-design-space/SKILL.md) 在没有先例时构建两三个竞争的原型。
- [Build the Lever](../../skills/principle-build-the-lever/SKILL.md) 构建那个做这份工作或证明这份工作的脚本，这样审查者可以重跑它。当一个 agent 反复手工做同一件事时，让它写下它希望自己拥有的工具或 skill。如果一个脚本能每次以同样的方式做一步，就用脚本，把 agent 留给判断。

架构原则决定状态、验证和兼容性住在哪里：

- [Model the Domain](../../skills/principle-model-the-domain/SKILL.md) 把重复的规则编码在一个结构里，而不是散落的条件判断。
- [Boundary Discipline](../../skills/principle-boundary-discipline/SKILL.md) 在边界验证，信任内部类型。
- [Type System Discipline](../../skills/principle-type-system-discipline/SKILL.md) 让非法状态不可表示。
- [Make Operations Idempotent](../../skills/principle-make-operations-idempotent/SKILL.md) 让重试收敛到相同的终态。
- [Migrate Callers Then Delete Legacy APIs](../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) 在一波里迁移并删除。
- [Separate Before Serializing Shared State](../../skills/principle-separate-before-serializing-shared-state/SKILL.md) 在添加协调之前先移除共享。

验证原则定义什么算证明：

- [Prove It Works](../../skills/principle-prove-it-works/SKILL.md) 验证真实产物，而不是代理指标。
- [Fix Root Causes](../../skills/principle-fix-root-causes/SKILL.md) 在改代码之前复现并追踪到原因。
- [Sequence Work into Verifiable Units](../../skills/principle-sequence-verifiable-units/SKILL.md) 在开始下一个之前，让每个小单元以一个检查结束。
- [Test Behavior, Not Implementation](../../skills/principle-test-behavior-not-implementation/SKILL.md) 断言代码的用户能观察到的东西，这样当那个行为坏掉时测试失败，而内部改动时它存活。
- [Explain the Number](../../skills/principle-explain-the-number/SKILL.md) 在任何人信任或报告一个测量数字之前，点名什么限制了它，并排除它测量了别的东西。[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 把它变成七个你从真实运行中回答的问题。

委派原则让并行工作保持清醒：

- [Guard the Context Window](../../skills/principle-guard-the-context-window/SKILL.md) 把批量阅读路由给子 agent，把发现留在主聊天里。
- [Never Block on the Human](../../skills/principle-never-block-on-the-human/SKILL.md) 在可逆的工作上推进并呈现结果。

还有一条元原则：

- [Encode Lessons in Structure](../../skills/principle-encode-lessons-in-structure/SKILL.md) 把你重复过两次的建议变成一个 lint、检查或脚本。[`/correct`](../../skills/correct/SKILL.md) 把它应用到整个仓库，如 [Make it yours](./09-make-it-yours.md#fix-the-environment-with-correct) 中所示。

不要背这份清单。现在略读它，然后当你抓到 agent 在做某件这里的一个名字本可以阻止的事时再回来。词汇就是这样粘住的。

下一篇：[Make it yours](./09-make-it-yours.md)。
