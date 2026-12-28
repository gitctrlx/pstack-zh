---
name: architect
description: "先把类型、签名和模块结构画出来再写代码，实现填充的过程中也一直跟进。用于 /architect、「architect this」「design this」，或那种一上来就写代码会把结构定错的非平凡工作。"
disable-model-invocation: true
---

# Architect（先设计，再动手）

写代码之前，先摸清这次改动牵动哪些系统，再画出两种不同的结构方案（类型、签名、模块边界），选那个：每份状态只有一个主人、每件事只有一种做法、调用方需要知道的最少。绕路的办法一再出现时，就重新设计，别继续打补丁。

设计规模大或争议大时，别一个人画，跑 **arena** skill。
