### Trace 取证

**诊断归你，从产物出发。**

和 **Runtime forensics**（运行时取证）不同：那个是给活进程插桩；这里捕获已经现成，产物是一份固定数据集——读它，不要重跑。工具用通用的就行：cpuprofile 和 `.json.gz` 用 DevTools 或 trace 解析器，spindump 用文本编辑器，heapsnapshot 用你的堆分析工具。

1. 先认格式，用对工具加载。大产物交给子 agent 解析（**principle-guard-the-context-window** skill），主线程只留提炼后的结论。每个子 agent 的推理档位按 Subagents 一节的规则、照活儿的难度挑。
2. 把原始产物变成能查的形状：trace 或堆快照倒进 sqlite，一个 sample、frame 或 node 一行。先变成可查询，再开始读。
3. 收窄到病根。查占用时间最多的 frame，沿调用树走到热路径。查泄漏就沿 retainer 链从泄漏对象追到 GC root。查 spindump 就找卡在 CPU 上或被阻塞的线程，看它在等什么。
4. 落到源码。用产物自带的符号把热 frame 映射到文件、符号和行号。映射不到源码的 frame 还不算诊断——要么把符号解析出来，要么明说这份产物没带符号。
5. 有配对捕获就 diff 前后两份来确认。没有，就把结论标为「产物能支持的最强假设」，不要冒充已确认的病根。
6. 交回一份带出处的诊断；没让修就别修。病根确认后再转 Bug fix 或 Perf issue 剧本。吞吐检查点保持一行：`throughput checkpoint: n/a, read-only forensics`。

**回复内容：** 产物与格式、提炼后的结论、源码位置、产物路径、配对捕获是否确认了结论。
