# 把改动做出来，再把 diff 清干净

构建类剧本共用一套纪律：你说清观察到了什么，剧本来负责索要证据。这一页讲每种常见构建任务的提示词该写什么，以及让 diff 保持好审的清理习惯。

## 把你知道的写进提示词

修 bug 的提示词，先说症状，要求先复现：

```text
/poteto-mode this command emits two records after a retry. repro first, then fix and verify.
```

做功能的提示词，说清行为，以及什么不能变：

```text
/poteto-mode add a --json flag. text output stays byte-identical. verify both forms.
```

重构的提示词，动结构之前先钉住行为：

```text
/poteto-mode move parsing into one module, zero behavior change. record the current output first and prove it's unchanged after.
```

性能的提示词，给测量结果，不给印象：

```text
/poteto-mode startup takes 1.8s on this fixture. trace it, fix the measured cause, show me before and after.
```

这几种提示词各有对应的剧本（[Bug fix](../../skills/poteto-mode/playbooks/bug-fix.md)、[Feature](../../skills/poteto-mode/playbooks/feature.md)、[Refactoring](../../skills/poteto-mode/playbooks/refactoring.md)、[Perf issue](../../skills/poteto-mode/playbooks/perf-issue.md)），你没打出来的步骤剧本会补上：先复现再修、先定数据形状再实现、先钉行为再重组结构、先 profile 再优化。

想持续把一个数字往上推，用 [Hillclimb 剧本](../../skills/poteto-mode/playbooks/hillclimb.md)。给它指标、目标和最少尝试次数，它就用一套冻结的测量 harness，一次一个假设地循环。赢的留下，其余全部回退。

两个性能剧本都会拿 [`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md)审查自己的数字。Perf issue 审基线，也审之后每一个数字；Hillclimb 在冻结 harness 之前先审它。什么时候该你自己敲这个命令，见[验证并交付](./06-verify-and-ship.md#vet-a-measured-number-with-benchmark-checklist)。

有时候你想先要原因，暂时不要修复。症状是活的——内存泄漏、空闲时 CPU 空转、画面毛刺——[Runtime forensics 剧本](../../skills/poteto-mode/playbooks/runtime-forensics.md)会给运行中的进程加埋点。profile 已经抓好了，[Trace forensics 剧本](../../skills/poteto-mode/playbooks/trace-forensics.md)读产物，把热点帧映射回源码。两个都只给诊断，不给修复：

```text
/poteto-mode here's a cpuprofile from the slow startup. tell me where the time goes and which source lines own it. no fix yet.
```

## 用 `/tdd` 先写失败的测试

bug 有一条便宜的本地测试路径时，整条提示词可以只有两个词：

```text
/tdd implement
```

有上下文在，这就够了。[`/tdd`](../../skills/tdd/SKILL.md)先写因预期原因失败的最小测试，再写修复，然后重跑测试。要是写测试得大搭 harness、或者 mock 脆得一碰就碎，skill 会明说，改用最接近的可执行检查。真实命令是更强证据的地方，别硬塞测试。

## TypeScript 规则要按名加载

[`typescript-best-practices`](../../skills/typescript-best-practices/SKILL.md)把类型系统原则落成具体规则：可判别联合、边界处用 `unknown`、变体穷尽、类型从 schema 派生。它不会自己加载，所以任务碰到 `.ts` 或 `.tsx` 文件时，手动敲 `/typescript-best-practices`。

## 提交前先清理

[Opening a PR 剧本](../../skills/poteto-mode/playbooks/opening-a-pr.md)每次提交前都会对 diff 跑 `/deslop`，poteto-mode 则对 PR 描述和提交正文用 [`/unslop`](../../skills/unslop/SKILL.md)。`/deslop` 在 `cursor-team-kit` 插件里，不在 pstack 里。没有它，就用大白话要同样的结果：删掉复述代码的注释、没依据的守卫、死了的兼容路径、无关的改动。

处理文字时，`/unslop` 接受一个目标，外加你自己的额外规则：

```text
/unslop the readme changes, no emdashes
```

你会慢慢形成自己的简写。像 `unslop that, tighten it` 这种短提示词，skill 也能准确读出意图。

## 用 `/no-comments` 扒掉注释

注释需要单独过一遍，而且不能由写它的 agent 来过。作者维护自己的注释，就像你维护你的一样。所以审查之前，把注释交给一双没见过它的眼睛：

```text
/no-comments the diff
```

[`/no-comments`](../../skills/no-comments/SKILL.md)会派生 [Comment Sicko](../../agents/comment-sicko.md)，一个只读审查者，保留清单很短：许可头、公开 API 的文档注释、解释代码解释不了之事的链接、被你改不了的外部依赖逼出来的行为。剩下的全删。你自己代码里藏着的意外，享受不到这种放行——注释会变成一个重构标记回来，`/no-comments` 接受的标记，它会在根源上修掉。注释声称有个约束、「do not remove」，skill 会提议把这句话编码成类型、测试或 lint。无论哪种，注释本身都得走。

分工记清楚：`/deslop` 清代码里的 slop，`/unslop` 清文字里的，`/no-comments` 把注释交给没写过它的审查者。

**坑：** 清理不是可有可无的抛光。diff 里满是复述代码的注释和防御性的死代码，审查者看着就是没做完，而且多出来的代码正是下一个 bug 藏身的地方。觉得 diff 注了水，提交前就说 `deslop it`，别等审查指出来。

下一篇：[验证并交付](./06-verify-and-ship.md)。
