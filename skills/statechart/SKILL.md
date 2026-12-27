---
name: statechart
description: "用 TLC 检查 TLA+ 模型或检查 Lean 4 证明，并将其绘制为 Mermaid。为 TLA+ 报告最短 bug 路径，为 Lean 4 报告通俗英文的引理图、证明树、缺口、失败步骤、原生代码和自定义公理。用于 /statechart。"
disable-model-invocation: true
---

# Statechart

用操作者的话，画出 TLA+ 系统如何在状态间移动，或 Lean 4 证明如何运作。

## 运行

`scripts/statechart` 用 Node 22.18 至 22.x、Node 23.6 或更高版本、Bun 1.1.5 或更高版本，或 Deno 2.0 或更高版本运行 `scripts/statechart.ts`。在原生 Windows 上，用 Node 22.18 至 22.x 或 Node 23.6 或更高版本运行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。第一个位置参数选择 TLA+ 或 Lean 4 模式。两种模式下 `--out DIR` 都必须是新建或为空。

### TLA+ 模型

在仓库外的临时文件夹中工作，写一个 TLA+ 规约及其配置，然后运行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

第一次运行 TLA+ 会用 mise 安装 TLC 和 Java，需要网络访问。`--tactics` 只适用于 `.lean` 文件，对 `.tla` 输入以退出码 2 退出。

### Lean 4 证明

针对固定到 Lean `v4.34.1` 的 `.lean` 文件运行，或针对没有 `lean-toolchain` 的独立 `.lean` 文件运行：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 接受完整声明名，或 `FILE.lean` 中唯一的带点后缀。不安全的声明和非定理定义以退出码 2 退出。
- 把 `--out` 指向仓库外的临时文件夹，让图表不进入你的检出目录。没有 `--out` 时，输出到 `FILE.lean` 旁边的 `<short-theorem>-proof`。
- `--view FILE` 把一个通俗英文视图模块应用于 `lemmas.mmd` 和 `proof.mmd`。
- `--tactics` 在 `proof.mmd` 的框内显示原始 Lean 策略行。
- `--config` 只适用于 TLA+ 规约，对 `.lean` 输入以退出码 2 退出。
- 工具链查找依次检查 `LEAN_SYSROOT`、从包根目录在 `PATH` 上找到的 `lean` 和 `lake`，然后是为 `v4.34.1` 固定的 `mise` `http:lean` 安装。每个解析出的二进制都必须报告 `v4.34.1`。任何其他固定版本或版本都以退出码 2 退出。
- 对 Lake 包的运行会就地调用 `lake setup-file`。`lake setup-file` 写入被 gitignore 的 `.lake/` 文件夹，在包没有 `lake-manifest.json` 时可能创建它。先把 Lake 包复制到临时文件夹，让 `.lake/` 不进入你的检出目录。

## TLA+ 工作流

### 写规约

- 把操作者同意的每条规则写成一个 `INVARIANT`。规则可以检查一个界面、一个结果、一个存储值或一条消息。添加规则需要的任何变量，绝不为了让规则成立而削弱它。
- 把 `Next` 写成动作的析取，例如 `YouPressPlay \/ YouPressStop`。否则 TLC 会把每一步都命名为 `Next`。
- 没有出边的状态会破坏 `NoDeadlock`，即使它是有效的结束状态。如果某个 `INVARIANT` 或 `PROPERTY` 已经用了 `NoDeadlock`，规则名就是 `CHECK_DEADLOCK`。给 `Next` 添加一个无操作结束状态动作，例如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，并在 `step()` 中给它加标签。

### 选择 TLA+ 图表

把操作者的状态标签、箭头标签、阶段、颜色和标题放进一个 `--view FILE` 模块。它的 `state(vars)` 导出决定图表形状：

- 字符串绘制扁平图表：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 数组绘制父状态：`export const state = (v) => v.main.split(".");`
- 对象为每个键绘制一个并行区域：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

用操作者看到或关心的东西给状态加标签，例如 "Paying" 或 "Lease held, write pending"，不用变量名。在 `vars` 中，TLA+ 序列是一个从 1 开始键控的对象，所以 `v.pc[1]` 就是 `pc[1]`。集合是数组。

导出 `step(action, from, to)`，根据 TLC 动作名以及之前和之后的 `vars` 给箭头加标签。写操作者看到发生的事，例如 "you press play" 或 "the connect fails"，不用代码或 TLA+ 动作名。当两个动作产生相同的图表转移时，给它们相同的标签，让它们共用一条箭头。

当一步需要某个条件时，用操作者的话把条件加在方括号里，例如 `you press play [while the file loads]`。在区域图表中，省略其他区域的方括号。命令会自动添加其他区域的条件，例如 `[when Offline]`，自定义方括号会覆盖它们。当一个未加标签的值决定目标状态时，在标签中写明结果，例如 "the roster read fails"。

视图还可以导出三个可选属性：

- `group(vars)` 返回一个阶段名。当一个图表状态的模型状态属于不同组时，该图表状态没有颜色。
- `colors` 把每个组名映射到 `blue`、`orange`、`purple`、`yellow`、`teal`、`tan` 或 `pink`。
- `title` 设置图表标题。

让 `state()`、`group()` 和 `step()` 只依赖其参数。命令对每个模型状态最多调用一次 `state()` 和 `group()`，对每一步最多调用一次 `step()`，并把这些答案同时复用于图表和 `report.md`。

图表省略停留在同一状态标签内的步。当操作者必须看到这样的一步时，拆分该标签。

目标是 20 条箭头或更少。先粗化 `state()` 标签。合并行为相似的值，丢掉操作者不需要的细节，例如一个返回后什么都不改变的在途调用。保留每个 bug 路径状态和每个标记。绝不把 `breaks` 状态变成 `mayBreak`，也不要合并破坏不同规则的状态。如果图表仍然太繁忙，对不需要的步从 `step()` 返回 `null`，例如全局重置或重复箭头。隐藏步时，遵守四条规则：

- 让每个图表状态都能通过箭头从某个起始状态到达。
- 让每个在模型中能迈步的图表状态至少保留一条出箭头。
- 隐藏一条箭头背后的所有步，或一个都不隐藏，这样你就不会收窄它的条件。
- 在交接中列出隐藏的步。

### 读取 TLA+ 报告

- 当一个状态背后的每个模型状态都破坏一条规则时，它得到 `breaks`；只有部分破坏时，得到 `mayBreak`。图例按标记列出被破坏的规则，并把多条规则合并到一个标记上，所以要在交接中说明哪个状态破坏哪条规则。在区域图表中，当包含某状态的每种区域状态组合都可能破坏一条规则时，该状态得到一个标记。当一种组合可能破坏一条规则且其状态都没有标记时，该组合中的每个状态都得到一个标记。
- TLC 会探索到被破坏状态之后，所以图表包含 bug 之后的状态，无界模型可能永远运行。保持常量较小，或添加一个 `CONSTRAINT`。
- 使用 `VIEW` 或 `SYMMETRY` 时，TLC 把等价状态折叠为一个代表。箭头可能指向该代表，而不是该步到达的状态，`report.md` 会注明何时如此。
- TLC 检查 `CONSTRAINT` 或 `ACTION_CONSTRAINT` 之后状态上的规则，但不探索它们，也不检查它们的死锁。图表只在最短 bug 路径结束于那里时才绘制越界状态，`report.md` 给出该路径。TLC 也检查被 `ACTION_CONSTRAINT` 排除的步之后的规则，即使另一条路径到达下一个状态。图表只在最短 bug 路径以被排除的步结束时才绘制它。
- 命令用一个 worker 按原样写的配置运行 TLC。当一条规则被破坏时，它丢掉该规则并重跑 TLC，直到没有规则被破坏。第一次破坏后的重跑在 100,000 个不同状态处停止。如果重跑撞到该上限或因错误停止，`report.md` 会在 "Rules not checked" 下列出跳过的规则，图表让它们不带标记。那些规则可能成立也可能被破坏。从配置中移除被破坏的规则，或缩小模型来检查它们。因为上限模块改变了 TLC 的变量顺序，`PROPERTY` 重跑可能返回不同的反例。
- `tlc.out` 保存 TLC 对原样写的配置的输出。当图表省略某条被破坏规则的 bug 路径时，`tlc-RULE.out` 保存找到它的那次运行的输出。当 Java 以 `-XX:+UseParallelGC` 运行且 TLC 重复其第一个警告时，`tlc.out` 只记录该警告一次，因为 TLC 从 `-tool` 输出中省略了重复项。

## Lean 4 工作流

一次运行对 `FILE.lean` 做一次 elaboration，并向 `--out` 写入至多四个文件：

- `lemmas.mmd` 绘制定理依赖 `flowchart TD`，上限 60 个节点。每个引理以其 docstring 摘要开头（在词或分句边界处截断），位于其短名之上，图例注明 `Arrows mean uses`。实线边只跨越编译器辅助项。虚线 `via def` 边跨越用户定义、opaque 或归纳类型。粗边追踪最短未证明路径。
- `proof.mmd` 在定理有策略步时绘制证明树 `flowchart TD`，上限 40 个块。框省略类型和绑定器前言，并剥除嵌套拆分中重复的父前缀，如 `mp.`。它们把标准 Lean case 标签 `mp`、`mpr`、`inl`、`inr`、`zero`、`succ`、`nil`、`cons`、`true` 和 `false` 翻译成通俗英文。没有 `--tactics` 时，框省略原始策略脚本，显示主张、新的局部假设、调用的引理和结果：`Proven`、`Unproven gap (sorry)`、`Failing step`、`Open goal` 或 `Depends on unproven gap`。
- `report.md` 列出审计结论、最短未证明路径、完整公理列表、未截断的假设、目标和每个块的策略脚本、引理陈述，以及限定于目标定理的 Lean 诊断。
- `facts.json` 存储来自 `scripts/lean/Extract.lean` 的 `format: 1` JSON。

### 写 Lean 4 视图

把通俗英文标题、主张摘要、组名和分支描述放进一个 `--view FILE` 模块：

- `title` 是一个字符串或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)` 返回一个通俗英文字串、`{ label, group?, hide? }`、`null`（隐藏一个干净的支撑引理）或 `undefined`。
- `group(info)` 返回一个通俗英文子图标题以替代原始模块名、`null` 或 `undefined`。
- `branch(info)` 为证明树节点返回一个通俗英文字串或 `{ label, detail? }`。`info` 携带稳定的 `id` 值，如 `"root"` 和 `"root.0"`，以及 `goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf` 和 `times`。当 `times > 1` 折叠目标不同的分支时，`info.goal` 是 `""`，`info.newHyps` 为空。
- `caseLabel(tag, info)` 为拆分分支返回一个通俗英文边标签，或 `undefined`。

编译器强制三条健全性规则：

- 视图永远不能隐藏目标定理、任何带 `sorry` 或失败步的节点、任何自定义公理、任何原生计算节点，或任何依赖未证明缺口或公理的引理。如果视图试图隐藏其中之一，命令以退出码 2 退出。
- 视图永远不能改变信任类别，也不能把未证明分支变成绿色。状态类别、红色或琥珀色形状、粗边和信任徽章始终来自 Lean 事实。
- 当视图隐藏一个干净的支撑引理时，编译器桥接跨越它的传递依赖边，保留所有公理，让 `checkAxioms` 仍与 `Lean.collectAxioms` 一致，并在图表图例和 `report.md` 中记录隐藏数量。

### 退出码与信任边界

- 退出码 `0` 表示一个至多使用 `propext`、`Classical.choice` 和 `Quot.sound` 的封闭证明。
- 退出码 `1` 表示一个审计发现：`sorry`、目标定理中的失败步、开放目标、未检查的原生代码如 `native_decide` 或 `Lean.ofReduceBool`，或自定义公理。
- 退出码 `2` 表示无效参数、坏的 `--view` 导出或健全性违规、不支持的 Lean 固定版本、`module` 头文件、缺失或有歧义的定理，或 `checkAxioms` 或 `checkTree` 不变量失败。
- 退出码 `130` 或 `143` 表示 `SIGINT` 或 `SIGTERM` 停止了运行，杀掉了 worker 进程组，且什么都没写。

策略提取会对包代码做 elaboration，所以 Lean 图表解释证明，并不替代独立的构建或公理验证门。

## 展示图表

为 TLA+ 展示 `chart.mmd`，或为 Lean 4 先展示 `lemmas.mmd`、把 `proof.mmd` 作为可选深入，作为 `mermaid` 代码块。

对于 TLA+，图表预算是 TLC 按原样写的配置计数的 500 个状态。超过 500 个状态时，命令只绘制 bug 路径，在没有规则被破坏时不写 `chart.mmd`。它仍检查每条规则，`report.md` 给出状态数和每条 bug 路径。缩小模型以绘制整张图。

当操作者要求图片或图表太大无法以文本阅读时，按 `references/render.md` 用 Pele 渲染图表。除非操作者要求，不要用其他渲染器。

## 交接

给操作者每张图表、其 Mermaid 文本，以及把文件重新生成到新 `--out` 文件夹的命令。

- 对于 TLA+，每个 bug 一行，包含规则、操作者对该规则的表述，以及 `report.md` 中的编号路径。说明模型遗漏了什么，以及 `--view` 隐藏的任何步。
- 对于 Lean 4，以通俗英文引理图 `lemmas.mmd` 开头，把 `proof.mmd` 作为可选深入。列出 `report.md` 中的每条未证明路径和退出结论，并注明 `--view` 隐藏的任何支撑引理。

当 TLA+ 模型描述代码时，把每条 bug 路径作为测试或现场复现对真实代码重放，一步一个动作。如果 bug 没有发生，把模型当作错误的，直到你证明并非如此。
