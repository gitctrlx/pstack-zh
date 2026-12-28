---
name: typescript-best-practices
description: TypeScript 最佳实践。读或改任何 .ts、.tsx 文件时用。
paths: ["**/*.ts", "**/*.tsx"]
disable-model-invocation: true
---

# TypeScript 最佳实践

先过一遍 **type-system-discipline** 原则 skill。

| 规则 | 要点 |
|------|---------|
| 可辨识联合 | 用 `kind` 字面量做判别符给变体建模，让不可能的状态根本表示不出来。不要一堆可选字段凑成的袋子。 |
| 品牌类型 | 用 `& { readonly __brand: "X" }` 给基础类型打品牌，防止混用。边界处验证一次。品牌只能来自真验证过的类型守卫（`input is AgentId`），绝不能靠 `as` 硬转。 |
| 构造性建模 | 把类型形状设计成非法值造不出来：非空用 `[T, ...T[]]`，偶数长度用 `[T, T][]`，区间用 `start` 加 `duration`。不要运行时守卫，也不要指望 refinement 类型。 |
| 最简的全函数类型 | 只要每个操作都还是全函数，就留着 `T[]`。只有当宽松类型逼你写 `!`、强转或「不该发生」的 throw 时，才收紧成 `NonEmpty<T>`。 |
| 用 `unknown` 不用 `any` | 外部数据一律 `unknown`。 |
| 先 schema 后守卫 | 手写逐字段类型守卫之前，先用仓库现成的运行时 schema 库，从 schema 推导类型，如 `z.infer`。 |
| 禁止 `as` 强转 | 每个 `as` 都是一次迟早爆的运行时崩溃。验证过了才许转。 |
| 收窄手段排序 | 判别符 switch > `in` 运算符 > `typeof`/`instanceof` > 自定义类型守卫 > `as`。 |
| 类型守卫 | 必须真的验证它声称的事。撒谎的守卫比 `as` 更坏——bug 藏在一个听起来很安全的名字后面。命名用 `isX` 或 `hasX`。 |
| 穷尽检查 | default 分支里内联 `const _exhaustive: never = x;`，新增变体时编译器直接报错。 |
| 用 `satisfies` 不用 `as` | 能验证值，又不拓宽字面量类型。 |
| 边界验证 | 数据跨进来的地方就解析成具名的领域类型。`Record<string, unknown>`（不管怎么写）到解析这一步为止；内部只信任类型。见 **boundary-discipline** 原则 skill。 |
| 类型从 schema 派生 | 声明新 interface 之前，先想想 `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` 够不够用。 |
| 对象传参 | 传对象不传位置参数，参数顺序自带说明。热路径除外（逐帧渲染、tokenizer、parser）。 |
| 真测试 | 能真跑的就别 mock。优先用框架自带的真实测试设施（带泄漏/disposable 检查），UI 在真跑起来的构建里验证。只有本地跑不了的才 mock。 |
| 结构化日志 | 用结构化 logger，上下文给足，凭一个 id 就能查。交付代码里不许有 `console.log`。 |

示例见 `references/patterns.md`。
