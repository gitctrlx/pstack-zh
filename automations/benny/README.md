# benny

benny 给你两个用于 slack issue 报告的 cursor automation。一个对每个报告做 triage。另一个复现确认的 bug，并可能准备一个小的草稿修复。

这个目录中的文件是休眠的设置和 automation 来源。它们不作为斜杠 skill 出现。

## 设置它

1. 让 cursor 指向 [`FOR_AGENTS.md`](./FOR_AGENTS.md) 并指出目标仓库。
2. 让设置把整个目录合并进目标的 `.cursor/automations/benny/`。它必须保留仅目标有的文件，并审查冲突而不是覆盖本地编辑。
3. 让设置在目标仓库的 `.cursor/settings.json` 中启用 pstack 以共享依赖：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

4. 把用户拥有的配置保留在复制的包之外，例如在 `.cursor/benny/` 中。改编 [`configuration.example.yaml`](./templates/configuration.example.yaml) 和 [`feature-map.example.md`](./skills/reproduce-and-fix-issues/references/feature-map.example.md)。
5. 在启用任一 automation 之前，提交 `.cursor/settings.json`、`.cursor/automations/benny/` 和任何无 secret 的配置。
6. 审查每个新 automation 草稿或在编辑器中更新现有 automation。然后发送一个无害的测试报告，并验证每个源频道帖子都留在原始帖子中。
