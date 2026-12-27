### Trace 取证

**你负责根据实际产物诊断问题。**

与 **Runtime forensics** 不同，后者给活进程做插桩。这里捕获已经存在。产物是固定数据集，读它，不要重跑它。工具保持通用：cpuprofile 和 `.json.gz` 用 DevTools 或 trace 解析器，spindump 用文本编辑器，heapsnapshot 用你的 heap 工具。

1. 识别格式并用正确的工具加载它。在子 agent 中解析大产物（**principle-guard-the-context-window** skill），把提炼后的发现留在主线程。按 Subagents 一节，为每个子 agent 的工作挑选推理等级。
2. 把原始产物变换成你能查询的形状。把 trace 或 heap 快照倒进 sqlite，每个 sample、frame 或 node 一行。在读之前先到达可查询形状。
3. 收窄到原因。查询占用最多时间的 frame，并沿调用树走到热路径。对泄漏，沿 retainer 链从泄漏对象跟到 GC root。对 spindump，找出卡在 on-CPU 或被阻塞的线程及其等待原因。
4. 归因到源码。通过产物自己的符号把热 frame 映射到文件、符号和行。没有源码映射的 frame 还不是诊断。解析符号，或直说产物不携带它们。
5. 如果你有配对捕获，diff before 和 after 产物来确认。否则，把发现标记为产物支持的最强假设，而不是已确认的原因。
6. 交回带引用的诊断，除非被要求否则不给修复。原因已知后路由到 Bug fix 或 Perf issue。吞吐检查点保持一行：`throughput checkpoint: n/a, read-only forensics`。

**回复：** 产物与格式、提炼后的发现、源码位置、产物路径，以及配对捕获是否确认了它。
