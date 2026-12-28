---
name: interrogate
description: "用于「interrogate」「adversarial review」「multi-model review」「challenge this」「stress test this code」「find blind spots」或「tear this apart」。派对手去攻破一处改动或一个设计，只有能跑出来证明的问题才算数。"
disable-model-invocation: true
---

# Interrogate

派对手去攻破一处改动或一个设计。问题只有跑得出来、证明得了，才算数。只汇报问题，不动手修。

## 定范围

范围以用户指明的为准。没指明的话，就是当前分支从与基分支的 merge base 起、到工作区为止的全部 diff。用 **in-your-own-words** skill，根据用户的消息、提交记录和 PR 描述，把意图复述一遍。意图说不清时，先问用户。

## 并行分发

照 **arena** skill 跑阶段 A 的第 3、4 步和阶段 B，只改四处：把 `arena runners` 那行换成 `interrogate reviewers` 来读；把范围内的未提交改动复制到每个 worktree；每个对手都以 `generalPurpose` 拉起；不给 arena 的任务和理由，改给每个对手范围、意图和下面这份任务简报：

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## 验证

按 arena 阶段 F，逐个重跑命令来验证。输出确实显示了失败、且失败违背意图的，才留下；其余丢掉。同根因的问题合并成一条。

跳过 arena 的阶段 C、D、E。每个对手找到的失败都不一样，所以结论要收齐所有验证通过的问题，而不是只取某一个对手的清单。

## 输出

- **意图**：复述的那段。
- **发现**：每条验证通过的问题，附命令、输出、它如何违背意图，以及哪些对手找到了它。一条都没留下的，就写「no verified findings」。
- **丢弃**：每个对手各丢了几条、为什么。
