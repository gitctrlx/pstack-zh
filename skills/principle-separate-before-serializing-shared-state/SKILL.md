---
name: principle-separate-before-serializing-shared-state
description: "多个并发的执行者可能写同一个文件、分支、键或状态对象时用。先消除共享；只有当「必须共用一个写入者」是真的铁律时，才做结构化的串行化。"
disable-model-invocation: true
---

# Separate Before Serializing Shared State（先拆开，再谈串行）

几个并发的执行者可能写同一个文件、分支、键或对象时，先问一句：他们真的需要共用一个对象，还是只是在各自发布互不相干的事实？默认做法是给每人一份自己的文件、键、分支或状态目录，只在读取的地方合并。两个 worker 各写一个字段、却写进同一个 `state.json`，照样是共享写入。

只有当共用一个写入目标是真的铁律时，才用结构手段串行化（锁文件、单一写入者、分阶段顺序执行、CAS）。靠指令约束不是并发控制；一冒出「我们需要一把锁」，先停下来检查这股味道对不对。
