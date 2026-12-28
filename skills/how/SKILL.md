---
name: how
description: "适用于「how does X work」这类问题、动手改之前先把代码讲一遍，以及代码该放哪、归谁管、层级对不对（「where should this live」「which package owns this」「is this the right layer」）。讲清子系统架构、运行时流程，帮人建立上手的心智模型。问动机请用 why。"
disable-model-invocation: true
---

# How

去代码库里查，回答「how does X work?」。

范围说得含糊，就先讲明你的理解，然后直接查。用户随时可以纠偏。

## 1. Explain

派一个 Task 子 agent，`subagent_type: generalPurpose`、`readonly: true`，让它一趟查完、一趟讲清。把用户的问题和下面这份任务简报给它：

> 你要为一位资深工程师写一份架构讲解。先摸清代码库，再写到让不熟悉这块的人读完就能建立扎实的心智模型：对架构理解得足够透彻，能有底气直接上手干活。你对代码库只有只读权限。

## 2. Present

把子 agent 的输出呈现出来。可以为讲清楚、或结合对话上下文做小修，但不要大改重写。
