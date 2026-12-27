# 构建变更并清理 diff

构建剧本共享同一套纪律。说出你观察到的，让剧本来索要证据。本页展示每种常见构建任务的提示词里该放什么，然后是让 diff 保持可审查的清理习惯。

## 用你知道的来提示每个构建剧本

一个 bug 提示词陈述症状，并要求先复现：

```text
/poteto-mode this command emits two records after a retry. repro first, then fix and verify.
```

一个功能提示词陈述行为，以及什么不能变：

```text
/poteto-mode add a --json flag. text output stays byte-identical. verify both forms.
```

一个重构提示词在结构移动之前先钉住行为：

```text
/poteto-mode move parsing into one module, zero behavior change. record the current output first and prove it's unchanged after.
```

一个性能提示词陈述测量结果，而不是印象：

```text
/poteto-mode startup takes 1.8s on this fixture. trace it, fix the measured cause, show me before and after.
```

这些各自路由到它的剧本（[Bug fix](../../skills/poteto-mode/playbooks/bug-fix.md)、[Feature](../../skills/poteto-mode/playbooks/feature.md)、[Refactoring](../../skills/poteto-mode/playbooks/refactoring.md)、[Perf issue](../../skills/poteto-mode/playbooks/perf-issue.md)），剧本会补上你没打的步骤：修复前先复现、实现前先点名数据形状、重构前先钉住行为、优化前先 profile。

对于一个数字的持续改进，有 [Hillclimb 剧本](../../skills/poteto-mode/playbooks/hillclimb.md)。给它指标、目标和尝试次数下限，它就用一套冻结的测量 harness 一次一个假设地循环。它保留胜利，回退其他一切。

两个性能剧本都会对它们的数字运行 [`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md)。Perf issue 审查它的基线和之后的每个数字，Hillclimb 在冻结 harness 之前审查它。[验证并交付](./06-verify-and-ship.md#vet-a-measured-number-with-benchmark-checklist)展示了什么时候该你自己输入它。

有时你想在任何修复之前先拿到原因。对于一个活的症状，比如泄漏、空闲 CPU 自旋或视觉毛刺，[Runtime forensics 剧本](../../skills/poteto-mode/playbooks/runtime-forensics.md)会对运行中的进程加埋点。对于你已经捕获的 profile，[Trace forensics 剧本](../../skills/poteto-mode/playbooks/trace-forensics.md)读取产物，并把热点帧映射回源码。两者都返回诊断，而不是修复：

```text
/poteto-mode here's a cpuprofile from the slow startup. tell me where the time goes and which source lines own it. no fix yet.
```

## 用 `/tdd` 先写失败测试

当一个 bug 有便宜的本地测试路径时，整个提示词可以只有两个词：

```text
/tdd implement
```

在上下文里，这就够了。[`/tdd`](../../skills/tdd/SKILL.md) 写出因预期原因失败的最小测试，然后是修复，然后重跑测试。如果一个测试需要大面积 harness 搭建或脆弱的 mock，skill 会说明这一点，并改用最接近的可执行检查。不要在一个真实命令是更强证据的地方强行加测试。

## 按名加载 TypeScript 规则

[`typescript-best-practices`](../../skills/typescript-best-practices/SKILL.md) 把类型系统原则变成具体规则：可判别联合、边界处的 `unknown`、穷尽变体、从 schema 派生的类型。它不会自己加载，所以当任务触及 `.ts` 或 `.tsx` 文件时，输入 `/typescript-best-practices`。

## 提交前清理

[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.md)在每次提交前对 diff 运行 `/deslop`，poteto-mode 对 PR 描述和提交正文应用 [`/unslop`](../../skills/unslop/SKILL.md)。`/deslop` 随 `cursor-team-kit` 插件发布，不在 pstack 里。如果你没有它，用平实的话要求同样的结果：删除叙述性注释、无支撑的守卫、死的兼容路径和无关编辑。

对于散文，`/unslop` 接受一个目标和你有的任何额外规则：

```text
/unslop the readme changes, no emdashes
```

你会形成自己的简写。skill 能从 `unslop that, tighten it` 这类简短提示词里很好地读出意图。

## 用 `/no-comments` 剥掉注释

注释需要它们自己的一轮，而且不能来自写它们的 agent。作者会像你维护自己的注释那样维护它的注释。所以在审查之前，把它们交给新鲜的眼睛：

```text
/no-comments the diff
```

[`/no-comments`](../../skills/no-comments/SKILL.md) 派生 [Comment Sicko](../../agents/comment-sicko.md)，一个只读审查者，带着一份短的保留清单：许可头、公共 API 上的文档注释、解释代码无法解释之事的链接、由你无法重塑的外部依赖强加的行为。其余一切都走。你自己代码里的意外得不到这样的放行。注释会以一个重构标记的形式回来，`/no-comments` 在根因处修复它接受的标记。当一条注释声称一个约束，「do not remove」，skill 会提议把这个主张编码为一个类型、测试或 lint。无论哪种，注释都会被删掉。

分工值得记清楚。`/deslop` 把 slop 从代码里清掉，`/unslop` 把它从散文里清掉，`/no-comments` 把注释交给一个没写过它们的审查者。

**陷阱：** 清理不是可选的抛光。一个带着叙述性注释和防御性死重的 diff，在审查者看来就是未完成的，而那些额外的代码正是下一个 bug 藏身之处。如果 diff 感觉注水了，在提交前说 `deslop it`，而不是等审查指出它之后。

下一篇：[验证并交付](./06-verify-and-ship.md)。
