---
name: principle-laziness-protocol
description: "在重构、评估 diff 大小，或想添加抽象、层或信号穿线时应用。偏向删除和能解决问题的最小改动。"
disable-model-invocation: true
---

# Laziness Protocol

- **合并决策。** 不要在几个地方重复同一个选择。把它放在一个事实来源之后，并把结果作为一个简单标志传递。
- **最小化 diff。** 做能解决问题的最小改动。更少的行胜过「优雅」的样板。
