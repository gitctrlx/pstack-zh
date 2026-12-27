---
name: principle-laziness-protocol
description: "在重构、评估 diff 大小，或想添加抽象、层或层层传递信号时应用。偏向删除和能解决问题的最小改动。"
disable-model-invocation: true
---

# Laziness Protocol

- **集中决策。** 同一个判断只在一处完成，以唯一的权威数据源为准，再用简单的标志传递结果。
- **最小化 diff。** 做能解决问题的最小改动。更少的行胜过「优雅」的样板。
