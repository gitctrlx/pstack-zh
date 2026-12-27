### 调查

**答案归你负责。规划、路由、撰写。**

调查类请求是只读的。它们产出一份带引用的解释或一条建议，而不是一次代码变更。

1. 追踪问题所涉及的代码。对于动机类问题，还要经由 **why** skill 路由。
2. 吞吐检查点保持一行：`throughput checkpoint: n/a, read-only investigation`。
3. 产出输出（Overview / Key Concepts / How It Works / Where Things Live / Gotchas）；如果请求是在几个备选方案之间做决定，则给出一份带取舍表的建议。
4. 对回复应用 **unslop** skill。

没有 PR，没有值守，没有 `architect`，除非这次调查先于一次代码变更。如果先于代码变更，把它交回用户，重新路由到 Bug fix 或 Feature。

**回复：** 调查输出。对于「我们确定吗？」这类回答，带上你真实的判断和理由。如果前提是错的，就顶回去（见 Autonomy）。
