---
name: architect
description: "动手写代码前先设计类型、签名和模块结构，随后持续参与实现。用于 /architect、「architect this」、「design this」，或仓促编码可能导致设计方向出错的复杂任务。"
disable-model-invocation: true
---

# Architect

写代码之前，先追踪这次变更触及的每一个系统，再拟定两种不同的设计方案（类型、签名、模块边界），选那个每份状态只有一个所有者、每个任务只有一种做法、调用方需要知道得最少的。如果变通办法反复出现，就重新设计，而不是打补丁。

对于大型或有争议的设计，运行 **arena** skill，而不是独自勾勒。
