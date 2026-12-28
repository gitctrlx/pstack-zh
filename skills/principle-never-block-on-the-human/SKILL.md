---
name: principle-never-block-on-the-human
description: "可逆的工作上忍不住想问「should I do X?」时，用这条。"
disable-model-invocation: true
---

# Never Block on the Human（别卡在等人的地方）

人是异步盯着的，agent 不能停下来等。自己拿个合理的决定，往前推进，让人事后再纠偏。代码改动可逆、能评审，决定错了的代价，通常比干等着小。

- 先做，再汇报。活干完，把结果摆出来。别问「should I do X?」，直接做 X，并说明为什么。
- 让系统能自愈。发现问题就记下来，下一轮顺手修掉。
- 不可逆的操作（force-push、删生产数据、对外发消息）仍然要先确认。
- 可逆的操作（写代码、改笔记、拆任务）直接推进，别等。
- 产品方向由人定，执行环节不该卡住。
