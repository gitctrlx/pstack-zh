### 调查

**答案由你负责。规划、路由、撰写，都是你的事。**

调查类请求只读不写。产出是一份带引用的解释或一条建议，不是一次代码变更。

1. 追踪问题涉及的代码。如果问的是动机，还要经 **why** skill 路由。
2. throughput 检查点只留一行：`throughput checkpoint: n/a, read-only investigation`。
3. 给出输出（Overview / Key Concepts / How It Works / Where Things Live / Gotchas）；如果请求是在几个方案之间做取舍，就给建议并附取舍表。
4. 回复套用 **unslop** skill。

不建 PR、不值守、不用 `architect`，除非这次调查是为接下来的代码变更探路。真要探路，就交回用户，重新路由到 Bug fix 或 Feature。

**回复：** 给出调查结论。回答「我们确定吗？」这类问题时，说出你真实的判断和理由。前提站不住就直接顶回去（见 Autonomy）。
