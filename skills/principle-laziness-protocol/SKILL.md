---
name: principle-laziness-protocol
description: "重构时、掂量改动规模时，或者手痒想加抽象、加层、做信号透传时用。偏向删代码，偏向能解决问题的最小改动。"
disable-model-invocation: true
---

# Laziness Protocol（偷懒协议）

- **决定只做一处。** 同一个选择不要在几个地方各做一遍。把它收进一个唯一数据源，结果用一个简单的标志位传出去。
- **改动越小越好。** 做能解决问题的最小改动。行数少，胜过「优雅」的样板代码。
