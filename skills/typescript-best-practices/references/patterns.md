# TypeScript 模式

`SKILL.md` 中每条规则的代码示例。底层原则与语言无关。见 **type-system-discipline** 和 **boundary-discipline** 原则 skill。

## 品牌类型

给原语打上品牌，让它们无法被混淆。在边界处验证一次。下游代码信任类型。

```ts
type AgentId = string & { readonly __brand: "AgentId" };

function isAgentId(input: string): input is AgentId {
  return isUUID(input);
}

function parseAgentId(input: string): AgentId {
  if (!isAgentId(input)) throw new Error(`Invalid agent id: ${input}`);
  return input;
}

function focusAgent(id: AgentId): void {
  /* input is trusted */
}
```

匹配 `readonly __brand: 'X'` 的形状。不要发明新约定。

## 可判别联合

用字面量判别字段建模变体。每个变体共享字段名，每个变体的值唯一，所以不可能的组合无法被表示。

```ts
// Don't. Boolean + optionals lets contradictory states exist.
type DiffState = { loading: boolean; diff?: GitDiff; error?: string };

// Do. Only valid states exist.
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };
```

挑一个判别字段名（`kind`、`type`、`tag`）并坚持用它。

## 构造式建模

从全都合法的部件构建类型，而不是用运行时检查去限制一个宽松类型。

非空，用可变元组：

```ts
type NonEmpty<T> = [T, ...T[]];

// Don't: T[] plus a length check every caller must repeat
function pickWinner(entries: string[]): string {
  if (entries.length === 0) throw new Error("no entries");
  return entries[Math.floor(Math.random() * entries.length)];
}

// Do: an empty value of the type can't exist
function pickWinner(entries: NonEmpty<string>): string {
  return entries[Math.floor(Math.random() * entries.length)];
}
```

收到普通的 `T[]` 时，用类型守卫收窄一次即可。此后，类型本身就能表明数组非空：

```ts
const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
```

偶数长度，作为对：

```ts
type Pairs<T> = [T, T][];
```

一个时间范围，作为起点加时长：

```ts
// Don't: a comment holds the invariant
type TimeRange = { start: Date; end: Date }; // start <= end

// Do: a negative range can't be written; derive end when needed
type TimeRange = { start: Date; durationMs: number };
```

让 `durationMs` 保持普通数字。只有当一个原始数字可能被传到期望时长的地方时，才给它打品牌（按品牌类型），不要出于反射。挑选让坏状态不可构造的表示，然后在其上暴露你需要的读法（`pairs.flat()`、一个 `rangeEnd()` 辅助函数）。

## 最简单的全函数类型

不要强化一切。当 `T[]` 上的每个操作都是全函数时，保持 `T[]`：

```ts
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // [] is 0, fine
```

只有当类型过于宽泛，迫使调用方做出不实断言时，才收紧类型。典型迹象包括 `!`、`arr[0] as T`，以及在「should never happen」的分支里抛出异常：

```ts
// Don't: partiality smuggled past the compiler
function newestSession(sessions: Session[]): Session {
  return sessions.at(0)!;
}

// Do: strengthen the input; the assertion disappears
function newestSession(sessions: NonEmpty<Session>): Session {
  return sessions[0];
}
```

把结果弱化为 `Session | undefined` 是另一种全函数签名。

## `unknown` 优于 `any`

外部数据永远是 `unknown`。使用前先收窄。

```ts
// Don't
function handle(input: any) {
  return input.foo.bar;
}

// Do
function handle(input: unknown) {
  if (typeof input === "object" && input !== null && "foo" in input) {
    // narrowed; compiler verifies access
  }
}
```

外部来源包括 RPC 载荷、`JSON.parse`、`postMessage`、IPC、文件内容、环境变量、数据库结果。

## Schema 优先于手写守卫

在为外部数据写逐属性的类型守卫之前，先找仓库的运行时 schema 库和现有 schema。让一个 schema 拥有验证，并从它派生 TypeScript 类型。不要维护一个 schema、一个重复接口和一个可能彼此漂移的守卫。

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  role: z.enum(["admin", "member"]),
});

type User = z.infer<typeof UserSchema>;

function parseUser(input: unknown): User {
  return UserSchema.parse(input);
}
```

当失败是预期分支时用 `safeParse`。当仓库用另一个 schema 库时，用等价的推断辅助函数。不要为一个守卫添加新的 schema 依赖。这条规则优先代码库已经信任的 schema 系统。

## 没有 `as` 转换

每个 `as` 都是潜在的运行时崩溃。只在类型系统验证了主张之后才转换。

```ts
import { z } from "zod";

// Don't
const user = data as User;

// Don't
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "id" in data;
}

// Do
const userSchema = z.object({ id: z.string(), name: z.string() });
type User = z.infer<typeof userSchema>;

function parseUser(data: unknown): User {
  return userSchema.parse(data);
}
```

当类型在先时，用它证明的类型标注验证器。编译器随后会拒绝一个证明少于类型的验证器。从下面的对象中移除 `name`，赋值就无法编译。

```ts
type User = { id: string; name: string };

const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

当从现有代码中重构掉一个 `as` 时，识别 TypeScript 为什么无法推断：

- 缺判别字段：加一个，切换到可判别联合。
- 源类型过宽（比如 `Record<string, unknown>`）：收窄它。
- 无类型边界：用拥有该形状的 schema 解析。只在没有 schema 处添加 schema。
- 真正不可表达：用品牌类型或 `satisfies`。

## 收窄层级

从最好到最后手段：

1. **可判别联合 switch / if。** 编译器自动收窄。
2. **`in` 运算符。** `"key" in obj` 收窄到包含该键的变体。
3. **`typeof` / `instanceof`。** 用于原语和类实例。
4. **用户定义类型守卫。** 当以上不够时。
5. **`as` 转换。** 只在验证之后。

```ts
function area(s: Shape): number {
  if ("radius" in s) return Math.PI * s.radius ** 2; // narrowed to circle
  return s.width * s.height; // narrowed to rect
}
```

## 类型守卫

一个守卫必须真的验证主张。一个说谎的守卫比 `as` 更糟。

```ts
function isCircle(s: Shape): s is Shape & { kind: "circle" } {
  return s.kind === "circle";
}
```

可能时优先判别字段收窄。

## 穷尽性

在 default 分支中，把判别字段赋给一个 `never` 类型的局部变量。

```ts
// Value-returning switch
function area(s: Shape): number {
  switch (s.kind) {
    case "circle":
      return Math.PI * s.radius ** 2;
    case "rect":
      return s.width * s.height;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}

// Void switch
function handle(s: Shape): void {
  switch (s.kind) {
    case "circle":
      drawCircle(s);
      break;
    case "rect":
      drawRect(s);
      break;
    default: {
      const _exhaustive: never = s;
      void _exhaustive;
    }
  }
}
```

返回值 switch 用 return 风格，语句 switch 用 void 风格。

## `satisfies` 优于 `as`

`satisfies` 验证而不拓宽字面量类型。

```ts
// Don't. Widens, loses literal types.
const config = { theme: "dark", cols: 3 } as Config;

// Do. Validates AND preserves literal types.
const config = { theme: "dark", cols: 3 } satisfies Config;
// config.theme is "dark" (literal), not string
```

## 边界验证

在数据跨入处验证一次。在内部信任类型。见 **boundary-discipline** 原则 skill。

- **线格式**（proto、JSON-RPC）：用 `ignoreUnknownFields` 解析，让向前兼容的变更不弄坏旧客户端。
- **持久化 JSON：** 带版本号的 blob，解析周围有 try/catch。
- **不要重新验证**调用链深处。

## Schema 派生类型

当一个 `.proto`、OpenAPI 规格、GraphQL schema 或数据库迁移已经定义了一个形状时，从生成的类型派生，而不是重复它们。

```ts
// Don't. Duplicate shape, drifts when the schema changes.
type CheckSummary = {
  totalCount: number;
  checks: { name: string; status: string }[];
};
function renderChecks(s: CheckSummary) {
  /* ... */
}

// Do. Derive from the generated schema type.
import type { ChecksMessage } from "<generated module>";
function renderChecks(s: Pick<ChecksMessage, "totalCount" | "checks">) {
  /* ... */
}
```

在写新接口之前，先伸手拿 `Pick`、`Omit`、`Parameters`、`ReturnType`、`Awaited`、`typeof`。

## 对象参数

```ts
// Don't. Swap two args, still compiles.
openFile(uri, {
  startLineNumber: 10,
  startColumn: 1,
  endLineNumber: 10,
  endColumn: 1,
});

// Do. Order-independent, self-documenting.
openFile({
  uri,
  selection: {
    startLineNumber: 10,
    startColumn: 1,
    endLineNumber: 10,
    endColumn: 1,
  },
});
```

在热路径上跳过：逐帧渲染、tokenizer、解析器，任何分配成本重要的紧循环。
