### Runtime forensics

**诊断归你。给活进程上埋点，别对着源码空想。** 交付的是一份有据可查的诊断，不是修复方案。

1. 用 control skill，在对应的界面上抓活信号：进程空转就抓 CPU profile，内存泄漏就抓 heap snapshot，画面异常就抓 CDP trace。要的是真实产物，不是猜测。
2. 把产物收敛到那条铁证：热路径上的函数、从泄漏对象一路追到 GC root 的 retainer 链、没输入却反复触发的循环。产物太大，就交给子 agent 解析（**guard-the-context-window** 原则 skill），主 thread 只留收敛后的结论。每个子 agent 用什么推理档位，按 Subagents 一节来选。
3. 先证明机制，再相信它。用 CDP eval 往运行中的进程注入埋点，或者不重载、直接热改运行中的代码，低成本验证假设。
4. 把结论落回源码：哪个文件、哪个符号、哪一行在分配或调度。
5. 吞吐检查点只写一行：`throughput checkpoint: n/a, read-only forensics`。

**回复：** 抓到了什么信号、收敛出的结论、机制是怎么证明的、源码位置、产物路径。没让修就不修。原因查清后，交回 Bug fix 或 Perf。
