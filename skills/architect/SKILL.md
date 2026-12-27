---
name: architect
description: "在写代码之前先勾勒类型、签名和模块结构，然后在实现填充的过程中持续参与。用于 /architect、「architect this」、「design this」，或那种直接跳进代码会把形状定错的非平凡工作。"
disable-model-invocation: true
---

# Architect

写代码之前，先追踪这次变更触及的每一个系统，然后为它勾勒两种不同的形状（类型、签名、模块边界），选那个每份状态只有一个所有者、每个任务只有一种做法、调用方需要知道得最少的。如果变通办法反复出现，就重新设计，而不是打补丁。

对于大型或有争议的设计，运行 **arena** skill，而不是独自勾勒。
