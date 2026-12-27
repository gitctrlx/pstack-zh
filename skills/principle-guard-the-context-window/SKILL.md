---
name: principle-guard-the-context-window
description: "当上下文快满时应用：大输出、长文件、重复读取、扇出规划。把大批量内容路由给子 agent；主线程里只留摘要，不留原始载荷。"
disable-model-invocation: true
---

# 守住上下文窗口

**原因：** 上下文溢出会降低推理质量，压缩上下文时还可能丢失或扭曲信息，导致工作停滞。

**模式：**
- **控制阶段规模，限制范围。** 限制每个阶段的文件数，设定轮次预算，把机制成本算进去。
