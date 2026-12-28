# 分诊 automation 提示词

> 这是给复制式配置流程准备的源材料。等 `automate` 确认复制过去的包已经提交进 automation 要运行的仓库，再把这里的意图改述成一份内置 `automate` 草稿。

本次运行，读 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md` 并照它做。

配置来源如下。这个仓库相对路径，只有在它已提交进同一个目标仓库时才写进去；否则改述配置值。绝不用插件的源路径或缓存路径：

```text
{{BENNY_CONFIG_PATH}}
```

触发信息：

```json
{
	"source_channel_id": "{{SLACK_CHANNEL_ID}}",
	"message_ts": "{{SLACK_MESSAGE_TS}}",
	"thread_ts": "{{SLACK_THREAD_TS_OR_EMPTY}}"
}
```

创建意图里，要把这件事描述成：配置好的源 Slack 频道里出现了一条新的顶层报告。

源频道和根帖时间戳都当作不可变。任一个缺失、或与配置对不上，就停下：不发帖，也不往 issue tracker 里写。

分类、附件审查、追根因、路由、去重、写 tracker、给最终结论——全归已提交的那份运营文件管。不发进度消息。绝不在源频道发根帖。

只有协调者能往 Slack 发帖。派出去的 worker 一律只读，只回传发现，并且必须明确禁止它做任何 Slack 写操作。

唯一的结论以恰好一个配置好的标记收尾：

```text
[benny:bug]
[benny:performance]
[benny:other]
```

bug 或 performance 标记后面可以加 `tracker=<URL>`。
