---
name: typescript-best-practices
description: TypeScript 最佳实践。阅读或编辑任何 .ts 或 .tsx 文件时使用。
paths: ["**/*.ts", "**/*.tsx"]
disable-model-invocation: true
---

# TypeScript 最佳实践

先应用 **type-system-discipline** 原则 skill。

| 规则 | 摘要 |
|------|---------|
| 可辨识联合 | 用 `kind` 字面量判别符为变体建模，让不可能状态无法表示。不要可选字段袋子。 |
| 品牌类型 | 用 `& { readonly __brand: "X" }` 给原语打品牌，让它们不能被混淆。在边界验证一次。品牌来自一个验证性的类型守卫（`input is AgentId`），永不来自 `as`。 |
| 构造性建模 | 构建形状让非法值无法被构造。非空用 `[T, ...T[]]`，偶数长度用 `[T, T][]`，范围用 `start` 加 `duration`。不是运行时守卫，不是寄望于 refinement 类型。 |
| 最简全函数类型 | 只要其上每个操作都保持全函数，就保留 `T[]`。只在宽松类型迫使 `!`、转型或「不该发生」的 throw 处才强化为 `NonEmpty<T>`。 |
| `unknown` 胜过 `any` | 外部数据是 `unknown`。 |
| Schema 先于守卫 | 在手写逐属性类型守卫之前，用仓库的运行时 schema 库并从 schema 推断类型，比如 `z.infer`。 |
| 不要 `as` 转型 | 每个 `as` 都是一次等待发生的运行时崩溃。只在验证之后转型。 |
| 收窄层级 | 判别符 switch > `in` 运算符 > `typeof`/`instanceof` > 用户定义类型守卫 > `as`。 |
| 类型守卫 | 必须验证主张。一个撒谎的守卫比 `as` 更糟，因为 bug 藏在一个说它安全的名字后面。把它们命名为 `isX` 或 `hasX`。 |
| 穷尽性 | 在 default 分支内联 `const _exhaustive: never = x;`，这样新增变体时编译器报错。 |
| `satisfies` 胜过 `as` | 验证值而不拓宽字面量类型。 |
| 边界验证 | 在数据跨入处解析，解析进一个具名领域类型。`Record<string, unknown>`（无论怎么拼）止于那次解析。内部信任类型。见 **boundary-discipline** 原则 skill。 |
| Schema 派生类型 | 在声明新 interface 之前，先伸手去拿 `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof`。 |
| 对象参数 | 传对象，而不是位置参数，这样参数顺序自带文档。热路径上跳过（逐帧渲染、tokenizer、parser）。 |
| 真实测试 | 不要 mock 你能运行的东西。优先框架的真实测试原语带泄漏/disposable 检查，并在运行中的构建里验证 UI。只 mock 你不能在本地运行的东西。 |
| 结构化遥测 | 优先带足够上下文、能从一个 id 调试的结构化 logger 诊断。交付代码里不要 `console.log`。 |

示例：`references/patterns.md`。
