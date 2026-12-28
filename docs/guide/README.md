# pstack 指南

别事事都盯着 agent，pstack 才最好用。你只说清两件事：想要什么、怎么算做完。`/poteto-mode` 会自己挑剧本，按步骤需要调用其他 skill，最后把证据摆给你看。这份指南就用贴近实战的提示词，带你养成这个习惯。

你会学到：

1. [装好 pstack](./01-setup.md)。安装插件，选好模型。
2. [把活交给 `/poteto-mode`](./02-poteto-mode.md)。给它一个目标，看它怎么挑剧本。
3. [先看懂代码](./03-understand.md)。先做只读调查，动手改之前先用 `/how`、`/why`、`/teach` 和 `/recall` 摸清情况。
4. [先设计，再动手](./04-design.md)。代码形状定死之前，先过 `/architect`、`/arena`、`/swarm`、`/interrogate`，做原型，写计划。
5. [写完还要收拾干净](./05-build-and-clean.md)。构建剧本，加上 `/tdd`、`/unslop` 和 `/no-comments`。
6. [验证完再交付](./06-verify-and-ship.md)。在真实 app 上跑出证据；测试够不着的地方做形式化验证；数字用 `/benchmark-checklist` 逐项核；最后开一个范围收敛的 PR，一路推到合入。
7. [睡觉时也能干活](./07-overnight.md)。先建立信任，再谈循环；定好过夜的约定，留一份能事后审计的决策日志，再用 Projects 和 automation 把规模扩到单个 agent 之外。
8. [用原则名中途纠偏](./08-principles.md)。24 个名字，任务跑到一半也能把 agent 拉回正轨。
9. [改成你自己的](./09-make-it-yours.md)。做自己的 mode，用 `/correct` 收拾反复犯的错，再学会怎么测一次 skill 改动。
10. [现成配方和常见坑](./10-recipes-and-pitfalls.md)。能直接抄的提示词，和要绕开的错误。

第一次请按顺序读。之后每一页都能单独看。

卡住了，或者拿不准该用哪个 skill，就输入 [`/poteto-help`](../../skills/poteto-help/SKILL.md)，后面跟上你的问题：

```text
/poteto-help which skill should i use to review this branch?
```

它会给出答案，附一条可以直接发的提示词，并链回答案出处所在的 skill 或指南页。它不会替你开工——pstack 真跑起来是要烧 token 的，所以等你准备好了，再自己发那条提示词。它只在你输入时才运行。

## 只记一件事的话

用自己的话，把目标和验收方式一起给 agent：

```text
/poteto-mode the export writes duplicate rows when a retry lands mid-run. repro first, then fix and verify.
```

不用点名剧本，也不用列 skill。一句「repro first」，加一个能验证的结果，就够 `/poteto-mode` 判断该走哪条路了。它会匹配到 Bug fix 剧本，把步骤抄进 todo 清单，走到哪一步，就调用哪一步该用的 skill。

下一篇：[装好 pstack](./01-setup.md)。
