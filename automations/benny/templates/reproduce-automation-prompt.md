# 复现自动化提示词

> 复制后的设置工作流的源材料。在 `automate` 确认复制的包已提交到自动化将运行的仓库之后，把这个意图转述进一个内置 `automate` 草稿。

为这次运行读并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。

配置来源。只当这个仓库相对路径已提交到同一个目标仓库时才包含它。否则转述已配置的值。绝不用插件源或缓存路径：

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

创建意图应把这描述为已配置源 Slack 频道里一条新的顶层报告。它应包含已配置的仓库、默认分支、issue tracker、control adapter、feature map 和 draft pull request 能力。

把源频道和根 thread 时间戳视为不可变。如果任一缺失或与配置不符，不发布就停。

在这个确切的 thread 里等待一个来自已配置分诊身份的已配置分诊标记。只对 `[benny:bug]` 或 `[benny:performance]` 继续。

在尝试复现之前要求已配置的 control-adapter skill。通过真实 UI 把确切的判别性症状复现两次。验证已有的 pull request 或提交，而不覆盖它们去另写。只在确认复现和运行文件的修复关卡之后，才尝试一个有界修复。

协调者是唯一的 Slack 发布者。每个子提示词必须禁止 `SendSlackMessage`、`PostToSlack`、`chat.postMessage` 和所有其他 Slack 写入。子级只返回发现。

绝不在源频道发布根消息。
