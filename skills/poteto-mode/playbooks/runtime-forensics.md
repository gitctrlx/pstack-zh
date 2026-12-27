### Runtime forensics

**你负责诊断。给活进程装仪器，不要从源代码空想。** 交付物是一份有引用的诊断，不是修复。

1. 通过控制 skill 在匹配的表面上捕获活信号：为一个空转进程抓 CPU profile，为一个泄漏抓 heap snapshot，为一个视觉故障抓 CDP trace。一个真实产物，不是猜测。
2. 把产物约简为铁证：热路径上的函数、从泄漏对象到 GC 根的 retainer 链、无输入却触发的循环。在子 agent 里解析大产物（**guard-the-context-window** 原则 skill），把约简后的发现留在主 thread。按 Subagents 一节，为工作选择每个子 agent 的推理级别。
3. 在相信它之前证明机制。通过 CDP eval 在运行中的进程里注入仪器，或不重新加载就热修复活代码，以低成本确认假设。
4. 把发现映射回源代码：文件、符号、分配或调度的那一行。
5. 吞吐检查点保持一行：`throughput checkpoint: n/a, read-only forensics`。

**回复：** 捕获的信号、约简后的发现、你如何证明机制、源代码位置、产物路径。除非被要求，否则不修复。成因已知后，交回 Bug fix 或 Perf。
