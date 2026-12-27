---
name: principle-foundational-thinking
description: "在写逻辑之前应用：选择核心类型和数据结构、安排脚手架与功能工作的先后、询问并发 actor 共享什么。把数据结构弄对，让下游代码变得显而易见。"
disable-model-invocation: true
---

# Foundational Thinking

写逻辑前先设计好数据结构。尽早定义核心类型，逐一追踪数据的访问方式，选用适合主要访问路径的结构。消除结构上的重复即可，不必强求每行代码都不重复。

在 actor 之间共享状态之前，问如果另一个 actor 并发修改它会发生什么。如果答案不是 "nothing"，就隔离。

脚手架先行。任何帮助每个后续阶段的东西（CI、测试、共享类型）都先做，在删除死代码之后。保持提交小且单一目的。
