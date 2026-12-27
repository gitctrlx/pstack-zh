---
name: principle-separate-before-serializing-shared-state
description: "当并发行动者可能写入同一文件、分支、键或状态对象时应用。先消除共享；只当一个共享写入者是真实不变量时才结构化串行化。"
disable-model-invocation: true
---

# Separate Before Serializing Shared State

如果多个执行者可能并发写入同一文件、分支、键或对象，先判断它们是否确实需要共享一个对象，还是只需各自发布独立的信息。默认给每个执行者单独的文件、键、分支或状态目录，只在读取状态时合并。即使两个 worker 分别写入同一个 `state.json` 的不同字段，也是在修改共享状态。

只当一个共享写目标是真实不变量时，才结构化串行化访问（锁文件、单一写入者、顺序阶段、比较并交换）。指令不是并发控制，"we need a lock" 是要先检查的异味。
