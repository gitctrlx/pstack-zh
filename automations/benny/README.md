# benny

benny 给你两条处理 Slack issue 报告的 Cursor automation：一条给每份报告做 triage（分类定级），另一条复现已确认的 bug，必要时准备一个小的修复草稿。

这个目录里的文件是待命状态的 setup 与 automation 源文件，不会以斜杠 skill 的形式出现。

## 安装

1. 让 Cursor 读 [`FOR_AGENTS.md`](./FOR_AGENTS.md)，并告诉它目标仓库。
2. 让 setup 把整个目录合并到目标仓库的 `.cursor/automations/benny/`。目标仓库独有的文件必须保留；有冲突先逐个审查，不要覆盖本地改动。
3. 让 setup 在目标仓库的 `.cursor/settings.json` 里启用 pstack，共享依赖：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

4. 你自己的配置放在拷贝进来的包之外，比如 `.cursor/benny/`。参考 [`configuration.example.yaml`](./templates/configuration.example.yaml) 和 [`feature-map.example.md`](./skills/reproduce-and-fix-issues/references/feature-map.example.md) 改。
5. 启用任何一条 automation 之前，先把 `.cursor/settings.json`、`.cursor/automations/benny/` 以及所有不含 secret 的配置提交掉。
6. 逐条审查新建的 automation 草稿，或在编辑器里更新已有的。然后发一份无害的测试报告，确认源频道里的每条回复都留在原来的 thread 里。
