---
name: how
description: "用于「how does X work」、改动某物之前的代码讲解，以及放置 / 所有权 / 分层问题（「where should this live」、「which package owns this」、「is this the right layer」）。解释子系统架构、运行时流程、上手心智模型。动机用 why。"
disable-model-invocation: true
---

# How

探索代码库来回答「how does X work?」问题。

如果范围含糊，陈述你的理解并探索。用户可以重定向。

## 1. Explain

Spawn 一个 Task 子 agent，带 `subagent_type: generalPurpose` 和 `readonly: true`，它在一遍里探索并解释。给它用户的问题和这份 brief：

> 你在为一位资深工程师写一份架构解释。探索代码库，写一份不熟悉这个领域的资深工程师能读、并带着扎实心智模型离开的解释。他们应该足够理解架构，能自信地开始在里面工作。你对代码库有只读访问。

## 2. Present

呈现子 agent 的输出。为清晰或对话上下文做轻微编辑是可以的。不要实质性重写它。
