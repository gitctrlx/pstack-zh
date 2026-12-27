# benny 自动化意图

## 我想自动化什么

我想要两个 cursor automation，在一个 slack issue 频道里协同工作。

### automation 1：分诊 issue 报告

- 触发：当有人在我配置的源 slack 频道发一条新的顶层报告时，我想让这个 automation 从那条报告开始，并保留它原始的线程坐标。
- 行为：我想让它读线程和附件，把报告分类为 bug 或性能问题、功能请求、问题或反馈，或改道，并在路由之前追踪可能的负责层。
- tracker：我想让它在配置的 tracker 里搜重复项，更新一个有把握的重复项，并且只为明确的全新 bug 建 ticket。
- 工具：我想要 slack 线程读和回复权限、我配置的 tracker 集成，以及我可选的路由表。
- 结果：我想要源线程里恰好一条回复，带一个简短结论和 `[benny:bug]`、`[benny:performance]` 或 `[benny:other]`。bug 或 performance 标记可以包含 tracker url。
- 边界：我永远不想要这个 automation 在源频道发根消息。

### automation 2：复现并修复已确认的 bug

- 触发：我想让这个 automation 从同一条新的顶层报告开始，或从设置时选的另一个受支持的触发开始，然后在原始线程里等待可信的分诊标记。
- 关卡：我想让它在有人明确负责修复时停下。如果一个现有的 pull request 或已合并的提交可能修复这个报告，我想要验证，而不是一个竞争性的改动。
- 行为：我想让它用我配置的 control 适配器和功能地图，通过真实 ui 两次复现确切的症状，并捕获截图、视频，和一次只读状态交叉核对。
- 修复：我想让它验证现有的 pull request，而不覆盖它们写东西。确认复现之后，它可以尝试一次有界的根因修复，在测试便宜时用 tdd，冒烟测试影响半径，并且只有在前后证据都通过时才开一个 draft pull request。
- 工具：我想要 slack 线程读和回复权限、仓库和历史访问、draft pull request 创建、我配置的 tracker，以及我的 control 适配器。
- 结果：我想要源线程或可选的运营线程里有证据和一个已验证的结果，外加一个可选的 draft pull request。更新应该简洁。
- 边界：我永远不想要这个 automation 在源频道发根消息。

### 共享规则

- 我想要源频道和根线程坐标在整个运行期间保持不变。
- 我把工具和调试 bot 当作证据，而不是委派或修复所有权。
- 我允许子 agent 帮忙，但它们不能发 slack，也不能接收 slack 凭证。
- 我想要整个包提交在目标仓库的 `.cursor/automations/benny/`。它的 `SKILL.md` 文件是直接的 automation 指令，不是注册的插件 skill。
- 我想要 pstack 只通过目标仓库提交的 `.cursor/settings.json` 启用，用于共享依赖，例如 `why`、`tdd`、`unslop` 和必需的原则 skill。
- 我想要每个在线 automation 的提示词直接读它提交的操作文件。我不想要插件缓存路径、复制的摘录，或斜杠 skill 发现。
- 我把用户拥有的配置、功能地图、路由表和密钥放在 `.cursor/automations/benny/` 之外，这样包刷新就不能覆盖它们。
- 当频道坐标、tracker 访问、control 适配器或功能地图缺失或不确定时，我想要两个 automation 都 fail closed（失败即关闭）。
- 我只要 draft pull request。不要合并或部署。

### 我的配置

- 源 slack 频道：`<channel>`
- 可选的运营频道：`<channel or none>`
- 仓库和默认分支：`<repo>`、`<branch>`
- tracker：`<type, team, project, labels, intake status>`
- 路由表：`<path or none>`
- 分诊身份：`<slack identity>`
- control skill：`<configured skill or adapter>`
- 功能地图：`<committed same-repo path outside the copied pack, or behavior to paraphrase>`
- 模型：`<triage, reproduce, code, media review>`
- 状态 emoji 字符串：`<seen, reproducing, reproduced, blocked, fixing, failed, pull request opened>`
- 预算：`<polling, verdict wait, follow-up, repro, rejection, fix>`
- 可选的 bot token 能力：`<none, file download, or editable operations status>`

从 [`configuration.example.yaml`](./templates/configuration.example.yaml) 和 [`feature-map.example.md`](./skills/reproduce-and-fix-issues/references/feature-map.example.md) 开始。把它们复制并填写到这个包之外，例如 `.cursor/benny/` 下面。把密钥值放在密钥管理器或环境里。

## 给 agent 的话

人类通过把 cursor 指向这个文件进入设置。不要寻找或调用一个被发现的 benny 斜杠 skill。

1. 问哪个仓库将运行这些 automation。
2. 把包含这个 `FOR_AGENTS.md` 的目录当作源包。
3. 把整个源包合并进 `<target-repository>/.cursor/automations/benny/`。
4. 保留每个仅存在于目的地的文件。永远不要删除无关文件，或覆盖用户拥有的配置、功能地图或路由表。
5. 当源管理路径上现有的目的地文件不同时，审查 diff 并合并，不丢弃本地编辑。如果所有权含糊，停下来问，然后再替换它。
6. 验证复制的 `FOR_AGENTS.md` 和 `skills/setup-benny/SKILL.md` 存在于目标仓库中。
7. 直接从目标仓库读并遵循 `.cursor/automations/benny/skills/setup-benny/SKILL.md`。

我想让你把这个条目合并进目标仓库的 `.cursor/settings.json`：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

保留每个无关的设置和插件。当现有文件使用 jsonc 时，保留注释和有效的 jsonc 语法。

我想要一个根植于目标仓库的全新 agent 来验证。确认 pstack 的 `why`、`tdd`、`unslop` 和 benny 使用的原则 skill 能在项目范围内解析。不要把从当前会话或用户范围安装加载的 skill 算进去。

如果项目范围的插件不可用，或任何共享依赖无法解析，停下来并解释什么失败了。不要把 `.cursor/automations/benny/skills/` 加进插件清单，也不要指望它的文件出现在斜杠 skill 列表里。

告诉我 `.cursor/settings.json`、`.cursor/automations/benny/` 和任何引用的无密钥配置必须在启用任一 automation 之前提交。在我明确要求之前，不要创建或更新 automation。

首次创建时，为分诊用一次内置的 `/automate`，为复现和修复再用一次。在开始第二个之前，完成第一个 automation 的草稿审查、批准、就绪检查和 Automations 编辑器交接。

把这个意图和完成的配置改写进每个草稿。分诊提示词必须读并遵循 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`。复现提示词必须读并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。只有在 `/automate` 确认它们已提交在 automation 将运行的仓库里之后，才使用这些仓库相对路径。

对于现有的 automation，不要用 `/automate` 检查或更新它们。验证配置，然后用复制的设置文件里简洁的字段清单，这样我就能直接在每个 automation 的编辑器里编辑它。不要创建重复项。
