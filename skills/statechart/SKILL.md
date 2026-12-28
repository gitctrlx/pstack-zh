---
name: statechart
description: "用 TLC 检查 TLA+ 模型，或检查 Lean 4 证明，并画成 Mermaid 图。TLA+ 这边报最短的 bug 路径；Lean 4 这边给出大白话的引理图、证明树、缺口、失败的步骤、原生代码和自定义公理。用于 /statechart。"
disable-model-invocation: true
---

# Statechart

用操作者自己的话，把 TLA+ 系统在状态之间怎么走、或 Lean 4 证明是怎么证的，画出来。

## 运行

`scripts/statechart` 会用 Node 22.18 至 22.x、Node 23.6 及以上、Bun 1.1.5 及以上，或 Deno 2.0 及以上，来运行 `scripts/statechart.ts`。原生 Windows 上，用 Node 22.18 至 22.x 或 Node 23.6 及以上运行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。第一个位置参数决定走 TLA+ 还是 Lean 4 模式。两种模式下，`--out DIR` 都必须是新建的或空的。

### TLA+ 模型

在仓库外找个临时目录，写好 TLA+ 规约和它的配置，然后运行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

第一次跑 TLA+ 时会用 mise 装 TLC 和 Java，需要联网。`--tactics` 只对 `.lean` 文件有效，喂给 `.tla` 输入会以退出码 2 退出。

### Lean 4 证明

对固定在 Lean `v4.34.1` 的 `.lean` 文件运行，或者对没有 `lean-toolchain` 的独立 `.lean` 文件运行：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 可以是完整的声明名，也可以是 `FILE.lean` 里唯一的带点后缀。不安全的声明、以及不是定理的定义，都会以退出码 2 退出。
- `--out` 指向仓库外的临时目录，免得图混进你的工作区。不给 `--out` 时，输出落在 `FILE.lean` 旁边的 `<short-theorem>-proof` 里。
- `--view FILE` 把一个大白话视图模块套用到 `lemmas.mmd` 和 `proof.mmd` 上。
- `--tactics` 在 `proof.mmd` 的框里显示 Lean 策略的原始行。
- `--config` 只对 TLA+ 规约有效，喂给 `.lean` 输入会以退出码 2 退出。
- 找工具链的顺序是：先看 `LEAN_SYSROOT`，再看从包根目录出发在 `PATH` 上找到的 `lean` 和 `lake`，最后是为 `v4.34.1` 固定好的 `mise` `http:lean` 安装。解析出的每个二进制都必须报 `v4.34.1`；固定版本或实际版本对不上，一律以退出码 2 退出。
- 对 Lake 包运行会就地调用 `lake setup-file`。`lake setup-file` 会写被 gitignore 的 `.lake/` 目录；包里没有 `lake-manifest.json` 时，还可能顺手生成一个。先把 Lake 包复制到临时目录再跑，免得 `.lake/` 落进你的工作区。

## TLA+ 流程

### 写规约

- 操作者认可的每条规则，都写成一个 `INVARIANT`。规则查的可以是一个界面、一个结果、一个存下来的值，或一条消息。规则需要什么变量就加什么变量；绝不为了让规则成立而把规则改弱。
- `Next` 写成若干动作的析取，比如 `YouPressPlay \/ YouPressStop`。不这么写，TLC 会把每一步都叫 `Next`。
- 一个状态没有出边，就会违反 `NoDeadlock`，哪怕它本来就是合法的终态。如果某个 `INVARIANT` 或 `PROPERTY` 已经占用了 `NoDeadlock` 这个名字，规则名就改叫 `CHECK_DEADLOCK`。给 `Next` 加一个终态的空操作动作，比如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，并在 `step()` 里给它标上标签。

### 选 TLA+ 图的形状

把操作者的状态标签、箭头标签、阶段、颜色和标题放进 `--view FILE` 模块。它导出的 `state(vars)` 决定图长什么样：

- 返回字符串，画的是扁平图：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 返回数组，画的是父状态嵌套：`export const state = (v) => v.main.split(".");`
- 返回对象，每个键画一个并行区域：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

状态标签用操作者看得见、关心的说法，比如 "Paying" 或 "Lease held, write pending"，别把变量名写进去。在 `vars` 里，TLA+ 的序列是一个从 1 开始编号的对象，所以 `v.pc[1]` 对应的就是 `pc[1]`；集合则是一个数组。

再导出 `step(action, from, to)`，根据 TLC 的动作名和步前、步后的 `vars` 给箭头标标签。写操作者眼里发生的事，比如 "you press play" 或 "the connect fails"，别写代码，也别写 TLA+ 的动作名。两个动作如果在图上落成同一条转移，就给它们同一个标签，让它们共用一条箭头。

某一步需要满足某个条件时，把条件用操作者的话写在方括号里附在后面，比如 `you press play [while the file loads]`。区域图里，其他区域的条件不用写：命令会自动补上，比如 `[when Offline]`；你手写的方括号会覆盖自动补的。如果决定目标状态的是一个没标标签的值，就把结果写进标签里，比如 "the roster read fails"。

视图还可以导出三个可选属性：

- `group(vars)` 返回阶段名。一个图状态背后的模型状态如果分属不同组，这个图状态就不上色。
- `colors` 把每个组名映射到 `blue`、`orange`、`purple`、`yellow`、`teal`、`tan` 或 `pink` 之一。
- `title` 设置图的标题。

`state()`、`group()` 和 `step()` 只能依赖自己的参数。命令对每个模型状态至多调用一次 `state()` 和 `group()`，对每一步至多调用一次 `step()`，算出的答案图和 `report.md` 共用。

图里会省略那些停留在同一个状态标签内部的步。操作者必须看见这种步时，就把标签拆细。

箭头控制在 20 条以内。先把 `state()` 的标签放粗：行为相近的值合并，操作者不需要的细节扔掉，比如一个回来也改变不了什么的在途调用。bug 路径上的每个状态、每个标记都要留。绝不把 `breaks` 状态降成 `mayBreak`，也别把违反不同规则的状态合并。图还是太挤，就让 `step()` 对不需要的步返回 `null`，比如全局重置、重复的箭头。藏步时守四条规矩：

- 每个图状态都要能沿着箭头从某个起始状态走到。
- 模型里能迈步的图状态，至少留一条出箭头。
- 一条箭头背后的步，要么全藏，要么全不藏，免得把它的条件藏窄了。
- 藏掉的步，在交接时列出来。

### 读 TLA+ 报告

- 一个状态背后的模型状态全部违反某条规则时，它标 `breaks`；只有一部分违反时，标 `mayBreak`。图例按标记列出被违反的规则，多条规则会并到同一个标记上，所以交接时要讲清哪个状态违反哪条规则。区域图里：如果包含某状态的每一种区域状态组合都可能违反规则，这个状态就带标记；如果某种组合可能违反规则、而组合里又没有一个状态带标记，那组合里的每个状态都带上标记。
- TLC 会越过被违反的状态继续探索，所以图里包含 bug 之后的状态；模型无界的话，还可能一直跑下去。常量取小一点，或者加一个 `CONSTRAINT`。
- 用了 `VIEW` 或 `SYMMETRY` 时，TLC 会把等价状态折叠成一个代表。箭头可能指向这个代表，而不是那一步实际到达的状态；出现这种情况时 `report.md` 会注明。
- TLC 会检查 `CONSTRAINT` 或 `ACTION_CONSTRAINT` 界外状态上的规则，但不探索它们，也不查它们的死锁。界外状态只有在某条最短 bug 路径正好结束在那里时才画进图里，那条路径在 `report.md` 里。被 `ACTION_CONSTRAINT` 排除的步，TLC 同样会检查它之后的规则，哪怕有别的路径也能到达下一个状态。被排除的步只有在某条最短 bug 路径正好以它结尾时才画。
- 命令按配置原文、用一个 worker 跑 TLC。某条规则被违反时，就把这条规则摘掉重跑，直到没有规则被违反。第一次违反之后的重跑，上限是 100,000 个不同状态。重跑撞到上限或因错误停下时，跳过的规则会列在 `report.md` 的 "Rules not checked" 下面，图里也不给它们打标记。这些规则可能成立，也可能被违反——想查清，就把已违反的规则从配置里删掉，或者把模型缩小。注意上限模块会改变 TLC 的变量顺序，所以 `PROPERTY` 的重跑可能给出不同的反例。
- `tlc.out` 存的是 TLC 按配置原文跑出的输出。某条被违反规则的 bug 路径没画进图时，`tlc-RULE.out` 存找到它的那次运行的输出。Java 以 `-XX:+UseParallelGC` 运行时，TLC 会重复它第一条警告；`tlc.out` 里这条警告只记一次，因为 TLC 在 `-tool` 输出里把重复的那条省掉了。

## Lean 4 流程

一次运行只对 `FILE.lean` 做一次 elaboration，最多往 `--out` 里写四个文件：

- `lemmas.mmd` 画定理依赖图 `flowchart TD`，节点上限 60 个。每个引理先显示它的 docstring 摘要（在词或分句的边界上截断），下面是它的短名；图例注明 `Arrows mean uses`。实线边只跨编译器生成的辅助项；虚线 `via def` 边跨用户定义、opaque 或归纳类型；粗边标出最短的未证明路径。
- 定理有策略步时，`proof.mmd` 画证明树 `flowchart TD`，块数上限 40。框里省略类型和绑定器的前言，嵌套拆分中重复的父前缀（比如 `mp.`）也会剥掉。标准 Lean case 标签 `mp`、`mpr`、`inl`、`inr`、`zero`、`succ`、`nil`、`cons`、`true`、`false` 会翻成大白话。不加 `--tactics` 时，框里不显示策略原文，只显示主张、新引入的局部假设、用到的引理和结果：`Proven`、`Unproven gap (sorry)`、`Failing step`、`Open goal` 或 `Depends on unproven gap`。
- `report.md` 列出审计结论、最短未证明路径、完整的公理清单、未截断的假设、目标和每个块的策略原文、引理陈述，以及只针对目标定理的 Lean 诊断信息。
- `facts.json` 存 `scripts/lean/Extract.lean` 产出的 `format: 1` JSON。

### 写 Lean 4 视图

把大白话的标题、主张摘要、组名和分支说明放进 `--view FILE` 模块：

- `title` 是字符串，或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)` 返回大白话字符串、`{ label, group?, hide? }`、`null`（藏起一个干净的支撑引理），或 `undefined`。
- `group(info)` 返回大白话子图标题，用来替换原始的模块名；也可以返回 `null` 或 `undefined`。
- `branch(info)` 为证明树的节点返回大白话字符串，或 `{ label, detail? }`。`info` 带着稳定的 `id`（比如 `"root"`、`"root.0"`），还有 `goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf` 和 `times`。当 `times > 1` 把目标不同的分支折叠到一起时，`info.goal` 是 `""`，`info.newHyps` 为空。
- `caseLabel(tag, info)` 为拆分出的分支返回大白话边标签，或 `undefined`。

编译器强制三条健全性规矩：

- 视图永远藏不掉：目标定理、任何带 `sorry` 或失败步的节点、任何自定义公理、任何原生计算节点，以及任何依赖未证明缺口或公理的引理。视图要是想藏，命令以退出码 2 退出。
- 视图永远改不了信任类别，也没法把未证明的分支刷绿。状态类别、红或琥珀色的形状、粗边、信任徽章，永远以 Lean 的事实为准。
- 视图藏起一个干净的支撑引理时，编译器会把跨过它的传递依赖边接上，公理一个不少地保留，让 `checkAxioms` 仍和 `Lean.collectAxioms` 对得上，并在图例和 `report.md` 里记下藏了几个。

### 退出码与信任边界

- 退出码 `0`：证明已封闭，至多用了 `propext`、`Classical.choice` 和 `Quot.sound`。
- 退出码 `1`：审计有发现——`sorry`、目标定理里的失败步、未闭合的目标、未经检查的原生代码（比如 `native_decide` 或 `Lean.ofReduceBool`），或自定义公理。
- 退出码 `2`：参数无效、`--view` 导出有问题或违反健全性规矩、Lean 固定版本不受支持、文件带 `module` 头、定理找不到或有歧义，或者 `checkAxioms`、`checkTree` 的不变量被破坏。
- 退出码 `130` 或 `143`：`SIGINT` 或 `SIGTERM` 中断了运行，worker 进程组被杀掉，什么都没写。

提取策略会对包里的代码做 elaboration，所以 Lean 图是用来讲清证明的，替代不了独立的构建或公理验证这道关。

## 展示图

TLA+ 展示 `chart.mmd`；Lean 4 先展示 `lemmas.mmd`，`proof.mmd` 作为可选的深入。都以 `mermaid` 代码块给出。

TLA+ 这边，图的预算是按配置原文由 TLC 数出的 500 个状态。超过 500 个状态，命令只画 bug 路径；没有规则被违反时，连 `chart.mmd` 都不写。但每条规则照样查，`report.md` 里有状态数和每条 bug 路径。想看整张图，就把模型缩小。

操作者要图片、或者图大到没法当文本读时，按 `references/render.md` 用 Pele 渲染。操作者没要求，就别换别的渲染器。

## 交接

把每张图、它的 Mermaid 文本、以及把文件重新生成到一个新的 `--out` 目录的命令，都给操作者。

- TLA+：每个 bug 一行，写清规则、操作者对这条规则的原话表述，以及 `report.md` 里的编号路径。再说明模型省略了什么、`--view` 藏掉了哪些步。
- Lean 4：以大白话引理图 `lemmas.mmd` 开头，`proof.mmd` 作为可选的深入附上。列出每条未证明路径和 `report.md` 里的退出结论，并注明 `--view` 藏掉了哪些支撑引理。

如果 TLA+ 模型描述的是代码，就把每条 bug 路径拿到真实代码上重放一遍，做成测试或现场复现，一个动作对一步。bug 没复现出来，就先当模型错了，直到你证明不是。
