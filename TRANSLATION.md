# pstack 中文版说明

本仓库是 [pstack](https://github.com/cursor/plugins/tree/main/pstack)（作者 Lauren Tan / poteto，Cursor 官方插件仓库 `cursor/plugins` 中的插件）的简体中文翻译版。

- 上游版本：plugin.json `0.15.51`
- 上游提交：`3f7f415a493a0d5d42c8a178469f0146e8e7f6a1`（2026-12-24）
- 许可：MIT，见 [LICENSE](LICENSE)，版权归原作者所有

## 翻译范围与原则

- 共 160 个 Markdown 文件，其中 **117 个已完整翻译**为简体中文（约 7.7 万英文词），包括全部 60 个 skill、22 个剧本（playbook）、指南、agent 定义与 README。
- **43 个 statechart 测试语料的 `report.md` 保留英文原文**：它们是生成器的 golden fixture（期望输出），翻译会破坏上游测试的逐字比对。它们不是阅读材料，不影响使用。
- 目录结构、文件名、frontmatter 键名与 `name` 值、skill 名、斜杠命令、代码块、脚本均保留上游形式。483 个非 Markdown 文件中，482 个与上游逐字节一致，根目录 `plugin.json` 仅翻译了 `description`，中文版可直接作为插件安装使用。
- 术语对照：playbook → 剧本，principle → 原则，subagent → 子 agent，blast radius → 影响半径，babysit → 值守，land → 合入；skill / agent / harness / diff / worktree / slop / arena / swarm 等专名保留英文。
- 代码块内的示例提示词、触发短语（如 "babysit this pr"）保留英文，因为它们是实际输入或被讨论的对象本身。

## 校验

逐文件与上游原文比对：标题数、代码围栏数、链接数（指南中的章节链接已适配中文标题）、表格行数全部一致；代码块内容逐字相同；frontmatter `name` 未改动。

## 同步上游

上游更新后，对比 `cursor/plugins` 的 `pstack/` 目录与本仓库，按提交号增量翻译变更文件即可。
