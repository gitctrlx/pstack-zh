---
name: principle-type-system-discipline
description: "设计类型、审查函数签名、用任何静态类型语言写代码时用。让非法状态根本表示不出来；语义不同的基础类型各给一个专属类型；外部数据在边界处解析；变体要穷尽；类型从权威 schema 派生。"
disable-model-invocation: true
---

# 类型系统的纪律

让编译器替你挡掉不可能出现的状态、对不上的基础类型、没处理到的变体。

- **语义不同的基础类型，各给一个专属类型。** 两个参数都是 string 但含义不同，就给它们各定一个类型，创建时校验一次即可。
- **外部数据解析之前没有类型。** JSON、RPC 载荷、命令行参数、配置、环境变量、数据库行，都先在边界过一遍解析函数，拿到类型化的模型再往里走。
- **类型从权威 schema 派生。** 某个结构归 schema 文件管，就从它派生类型，别再手工维护一份平行的。

TypeScript 的具体写法见 **typescript-best-practices** skill。
