---
name: principle-type-system-discipline
description: "在设计类型、审查函数签名，或用任何静态类型语言写代码时应用。让非法状态无法表示，给语义原语打上品牌标记，在边界处解析外部数据，穷尽所有变体，从权威 schema 派生。"
disable-model-invocation: true
---

# 类型系统纪律

让编译器拒绝不可能出现的状态、类型不匹配的基本值，以及未处理的变体。

- **给语义原语打上品牌标记。** 如果两个参数共享同一种原语类型、但含义不同，给每个它自己的类型。在创建时验证一次。
- **外部数据在被解析之前是无类型的。** JSON、RPC 载荷、CLI 参数、配置、环境变量和数据库行，都要在边界处经过一个解析函数，由它返回类型化的模型。
- **从权威 schema 派生类型。** 当一个 schema 文件拥有某种形状时，从它派生类型，而不是手工再写一个平行的。

TypeScript 语法见 **typescript-best-practices** skill。
