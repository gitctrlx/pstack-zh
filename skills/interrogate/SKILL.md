---
name: interrogate
description: "用于「interrogate」、「adversarial review」、「multi-model review」、「challenge this」、「stress test this code」、「find blind spots」或「tear this apart」。对手试图攻破一个改动或设计，只有被一次运行证明的发现才能存活。"
disable-model-invocation: true
---

# Interrogate

对手试图攻破一个改动或一个设计。一个发现只有当一次运行证明它时才能存活。报告发现。不要应用修复。

## Frame

范围是用户指名的东西。否则它是分支从与基分支的 merge base 到工作树的 diff。用 **in-your-own-words** skill 从用户的消息、提交和 PR 描述陈述意图。当意图不清楚时问用户。

## Fan out

运行 **arena** skill 的阶段 A 步骤 3 和 4 以及阶段 B，带四处改动。读 `interrogate reviewers` 行代替 `arena runners`。把范围的未提交改动复制进每个 worktree。把每个对手 spawn 为 `generalPurpose`。代替 arena 任务和理由，给每个对手范围、意图和这份 brief：

> 攻破这个改动。用一次对照真实代码的运行证明每个发现，例如一个失败的测试、一个复现脚本，或显示错误行为的命令输出。对于一个设计或计划，运行一个原型或探查当前树。把复现留在你自己的 worktree 里。报告每个发现，带标题、确切命令、它打印的输出，以及意图要求的输出。省略任何你没有运行的东西。那包括风格、命名、结构，以及需要未来改动才要紧的风险。没有发现是有效结果。

## Verify

按 arena 阶段 F 通过重跑它的命令验证每个发现。当输出显示失败且失败破坏意图时保留一个发现。丢弃其余。合并共享根因的发现。

跳过 arena 阶段 C、D 和 E。对手找到不同的失败，所以裁决保留每个已验证的发现，而不是一个对手的列表。

## 输出

- **意图**：重述。
- **发现**：对于每个已验证的发现，命令、它的输出、它如何破坏意图，以及找到它的对手。当没有存活时说「no verified findings」。
- **Dropped**：对于每个对手，被丢弃发现的数量和原因。
