---
name: principle-build-the-lever
description: "任何不 trivial 的活都适用，不只是批量活：改代码、迁移、分析、检查。先造工具——codemod、脚本、生成器，或一份子 agent 照着做的 skill——让工具去干或去证明，不要手工硬做。工具本身就是审查者能重跑的证据。"
disable-model-invocation: true
---

# Build the Lever（先造杠杆）

活儿不 trivial，就先造工具（codemod、脚本、生成器、可重跑的检查），不要手工硬做。门槛是「这活儿 trivial 不 trivial」，不是「重不重复」。只有两三处一眼看清的改动，才值得跳过工具。

- 第一个单元手工做，然后造工具，拿这个单元重跑一遍证明工具靠谱。工具要能安全重跑。
- 确定性工具胜过并行分发。真要分发，就把做法、验证标准和边界写成一份 skill，让干活的子 agent 照着读、且改不了它。
- 用了这条原则，diff 里必然多出一个文件。没有脚本、codemod、生成器或子 agent 的 skill，就说明你没用。活儿的影响比这次会话长，就把工具提交进仓库。
- 造能干活或能证明的最小脚本，永远不要造框架。
