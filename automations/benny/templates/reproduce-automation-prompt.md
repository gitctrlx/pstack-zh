# 复现 automation 的提示词模板

> 这是给拷贝过来的 setup 流程用的源材料。等 `automate` 确认这套包已经提交到 automation 将要运行的仓库后，再把这里的意图改写进内置的 `automate` 草稿。

这次运行先读并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。

配置来源：下面这个仓库相对路径，只有在它已提交到同一个目标仓库时才写进去；否则把配置值转述出来。绝不要用插件的源路径或缓存路径：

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

创建 automation 时，意图描述应说明：这是配置好的源 Slack 频道里新出现的一条顶层报告，并写明配置的仓库、默认分支、issue tracker、control adapter、feature map，以及开 draft PR 的能力。

源频道和根 thread 的时间戳视为不可变。任何一个缺失或与配置对不上，就停下，什么都别发。

在确切的这个 thread 里，等配置好的 triage 身份发出 triage 标记。只有 `[benny:bug]` 或 `[benny:performance]` 才能继续。

复现之前，必须先具备配置好的 control-adapter skill。用真实 UI 把那个能区分真伪的症状原样复现两次。已有的 PR 或提交只核查、不要覆盖重写。确认复现、且过了操作文件里的修复门槛之后，才尝试一个范围有界的修复。

协调者是唯一能在 Slack 发消息的人。每个子 agent 的提示词都必须明令禁止 `SendSlackMessage`、`PostToSlack`、`chat.postMessage` 以及一切 Slack 写入。子 agent 只回传发现。

绝不要在源频道里发根消息。
