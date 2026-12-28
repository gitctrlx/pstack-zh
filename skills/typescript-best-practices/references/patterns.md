# TypeScript 模式

`SKILL.md` 里每条规则的代码示例。底层的原则与语言无关，见 **type-system-discipline** 和 **boundary-discipline** 两个原则 skill。

## 品牌类型

给基本类型打上品牌，免得互相混用。在边界处验证一次，内部代码直接信任类型。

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

沿用 `readonly __brand: 'X'` 这个形状，别自创一套约定。

## 可判别联合

用字面量判别字段建模各个变体。每个变体共用同一个字段名，取值各不相同，不可能的组合根本写不出来。

```ts
// Don't. Boolean + optionals lets contradictory states exist.
type DiffState = { loading: boolean; diff?: GitDiff; error?: string };

// Do. Only valid states exist.
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };
```

判别字段名选一个（`kind`、`type`、`tag`），然后一直用下去。

## 构造式建模

用全都合法的部件把类型搭出来，而不是拿一个宽松类型再靠运行时检查去收紧。

非空数组，用可变长元组：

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

手里是普通的 `T[]` 时，用守卫收窄一次，这个事实之后就跟着类型走：

```ts
const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
```

偶数长度，写成成对的元组：

```ts
type Pairs<T> = [T, T][];
```

时间范围，写成起点加时长：

```ts
// Don't: a comment holds the invariant
type TimeRange = { start: Date; end: Date }; // start <= end

// Do: a negative range can't be written; derive end when needed
type TimeRange = { start: Date; durationMs: number };
```

`durationMs` 保持普通数字即可。只有当裸数字真可能被传到该传时长的地方，才给它打品牌（见品牌类型一节），别条件反射式地打。选那种让坏状态构造不出来的表示，再在上面提供你需要的读法（`pairs.flat()`、一个 `rangeEnd()` 辅助函数）。

## 最简单的全函数类型

别什么都强化。`T[]` 上的操作全都是全函数时，就保持 `T[]`：

```ts
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // [] is 0, fine
```

宽松类型逼得某个使用点不得不撒谎时，才强化。信号是 `!`、`arr[0] as T`，还有「should never happen」式的 throw：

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

把结果放宽成 `Session | undefined`，是另一种全函数签名。

## 用 `unknown`，不用 `any`

外部数据一律是 `unknown`，先收窄再用。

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

## 先找 schema，别手写守卫

给外部数据写逐属性的类型守卫之前，先看看仓库用的运行时 schema 库和现成的 schema。让一个 schema 负责验证，TypeScript 类型从它派生。别同时维护 schema、重复的接口和守卫三份东西，它们迟早对不上。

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

失败是预期分支时用 `safeParse`。仓库用的是别的 schema 库，就用它等价的类型推断辅助函数。别为一个守卫新引入 schema 依赖。这条规则的出发点，是优先用代码库已经信任的那套 schema。

## 不用 `as` 强转

每个 `as` 都是一次潜在的运行时崩溃。类型系统验证过结论之后，才能转。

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

类型先行时，用它要证明的类型给验证器加标注。这样验证器证明的东西少于类型，编译器就会拒绝。把下面对象里的 `name` 删掉，赋值立刻编译不过。

```ts
type User = { id: string; name: string };

const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

把现有代码里的 `as` 重构掉时，先弄清 TypeScript 为什么推断不出来：

- 缺判别字段：补上，改成可判别联合。
- 源类型太宽（比如 `Record<string, unknown>`）：收窄它。
- 边界没有类型：用管这个形状的 schema 解析；没有 schema 的地方才新增。
- 确实表达不出来：用品牌类型或 `satisfies`。

## 收窄手段的优先级

从最好到最后手段：

1. **可判别联合的 switch / if。** 编译器自动收窄。
2. **`in` 运算符。** `"key" in obj` 收窄到带这个键的变体。
3. **`typeof` / `instanceof`。** 用于基本类型和类实例。
4. **自定义类型守卫。** 上面都不够用时。
5. **`as` 强转。** 只在验证之后。

```ts
function area(s: Shape): number {
  if ("radius" in s) return Math.PI * s.radius ** 2; // narrowed to circle
  return s.width * s.height; // narrowed to rect
}
```

## 类型守卫

守卫必须真的把结论验证出来。撒谎的守卫比 `as` 还糟。

```ts
function isCircle(s: Shape): s is Shape & { kind: "circle" } {
  return s.kind === "circle";
}
```

能用判别字段收窄时，优先用它。

## 穷尽性检查

在 default 分支里，把判别字段赋给一个 `never` 类型的局部变量。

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

有返回值的 switch 用 return 写法，语句型 switch 用 void 写法。

## 用 `satisfies`，不用 `as`

`satisfies` 只验证，不会把字面量类型拓宽。

```ts
// Don't. Widens, loses literal types.
const config = { theme: "dark", cols: 3 } as Config;

// Do. Validates AND preserves literal types.
const config = { theme: "dark", cols: 3 } satisfies Config;
// config.theme is "dark" (literal), not string
```

## 边界验证

数据跨进来的地方验证一次，内部信任类型。见 **boundary-discipline** 原则 skill。

- **线上传输格式**（proto、JSON-RPC）：用 `ignoreUnknownFields` 解析，向前兼容的改动才不会弄坏旧客户端。
- **持久化的 JSON：** 带版本号的 blob，解析外层包 try/catch。
- **不要重复验证**，尤其别在调用链深处。

## 从 schema 派生类型

`.proto`、OpenAPI 规格、GraphQL schema 或数据库迁移已经定义了形状，就从生成的类型派生，别再抄一份。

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

写新接口之前，先想想 `Pick`、`Omit`、`Parameters`、`ReturnType`、`Awaited`、`typeof` 够不够用。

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

热路径上跳过这一条：逐帧渲染、tokenizer、解析器，凡是紧循环里分配成本敏感的地方。
