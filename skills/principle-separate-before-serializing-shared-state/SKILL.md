---
name: principle-separate-before-serializing-shared-state
description: "当并发行动者可能写入同一文件、分支、键或状态对象时应用。先消除共享；只当一个共享写入者是真实不变量时才结构化串行化。"
disable-model-invocation: true
---

# Separate Before Serializing Shared State

当并发行动者可能写入同一文件、分支、键或对象时，先问他们需要一个共享对象还是在发布独立事实。默认给每个行动者自己的文件、键、分支或状态目录，只在状态被读取的地方合并。两个 worker 把各自的字段写进一个 `state.json` 仍然是共享变更。

只当一个共享写目标是真实不变量时，才结构化串行化访问（锁文件、单一写入者、顺序阶段、比较并交换）。指令不是并发控制，"we need a lock" 是要先检查的异味。
