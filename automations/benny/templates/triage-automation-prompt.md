# Triage automation 提示词

> 复制的设置工作流的源材料。在 `automate` 确认复制的包已提交到 automation 将运行的仓库之后，把这个意图转述进一个内置 `automate` 草稿。

为这次运行读取并遵循 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`。

配置来源。只在它已提交到同一目标仓库时才包含这个仓库相对路径。否则转述配置的值。绝不使用插件来源或缓存路径：

```text
{{BENNY_CONFIG_PATH}}
```

触发器：

```json
{
	"source_channel_id": "{{SLACK_CHANNEL_ID}}",
	"message_ts": "{{SLACK_MESSAGE_TS}}",
	"thread_ts": "{{SLACK_THREAD_TS_OR_EMPTY}}"
}
```

创建意图应把这描述为配置的源 Slack 频道中的一个新顶层报告。

把源频道和根帖子时间戳当作不可变的。如果任一缺失或与配置不匹配，停止，不发帖也不写入 issue tracker。

已提交的运营文件拥有分类、附件审查、成因追踪、路由、去重、tracker 写入和最终结论。不发进度消息。绝不在源频道发根消息。

协调者是唯一的 Slack 发帖者。任何委派的 worker 必须是只读的、只返回发现，并收到对每个 Slack 写动作的明确禁令。

用恰好一个配置的标记结束单一结论：

```text
[benny:bug]
[benny:performance]
[benny:other]
```

bug 或 performance 标记可以添加 `tracker=<URL>`。
