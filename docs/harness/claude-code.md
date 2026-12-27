# Claude Code 中的 pstack

pstack skill 使用 Cursor 的名称。在 Claude Code 中，每个会话读一次这个文件，然后用下面的表格映射 skill 中的每个 Cursor 名称。`<pstack>` 指装着 `skills/` 和 `docs/` 的文件夹。如果某个 Cursor 字段没有对应的行，丢掉它并说明。永远不要传递工具 schema 会拒绝的字段或值。

## 工具

| Cursor | Claude Code |
| --- | --- |
| `Task` | `Agent` |
| `AskQuestion` | `AskUserQuestion`。在 `-p` 模式下它不存在，所以用纯文本提问。 |
| 打开一个 todolist，或把步骤复制进 todolist 工具 | 如果会话提供 `TodoWrite` 就用它。否则把列表放在你的回复里，并在每个阶段更新。 |
| 运行另一个 pstack skill（`/name` 或「**name** skill」） | `Read` `<pstack>/skills/<name>/SKILL.md` 并遵循它。`Skill` 工具拒绝大多数 pstack skill。当你让用户输入它时，写 `/pstack:<name>`。 |
| `Grep`、`Glob` | 当会话没有 `Grep` 或 `Glob` 时，用带 `rg` 的 `Bash`。 |

## 子 agent 字段

| Cursor | Claude Code |
| --- | --- |
| `subagent_type: generalPurpose` | `subagent_type: "general-purpose"` |
| `poteto-agent`、`comment-sicko` | `pstack:poteto-agent`、`pstack:comment-sicko` |
| `poteto-agent` 文件中的 `model:` 行 | 它装的是一个 Cursor slug。在每次派生 `pstack:poteto-agent` 的 `Agent` 调用上，用 Models 表格映射后传入 `model` 和 `effort`，这样那个 slug 永远不会到达 API。 |
| `readonly: true` | `subagent_type: "Explore"`。它保留 `Bash`，所以简报里也要说「不要编辑文件」，事后你检查 `git status`。 |
| `readonly: false` | `general-purpose`。它保留会话的 MCP 服务器。 |
| `environment: "cloud"` | `isolation: "worktree"`。说清 worker 检出的分支或提交。 |
| `environment: "local"` | 省略。 |
| `cloud_base_branch: <b>` | 让 worker 先检出 `<b>`。 |
| `run_in_background: true` | 省略。子 agent 默认在后台运行，完成时通知你。 |
| `resume` | 派生一个新 agent，把之前的结果粘进它的简报。 |
| `file_attachments` | 在简报里列出路径。 |

## 模型

| Cursor | Claude Code |
| --- | --- |
| `claude-<family>-<version>-<effort>[-fast]`，例如 `claude-opus-5-5-xhigh` | `model: "opus"` 和 `effort: "xhigh"`。`model` 只接受 `opus`、`sonnet`、`haiku`、`fable`。丢掉 `-fast`。 |
| 一个 `gemini-*` 或其他非 Claude slug | 省略 `model`，让 agent 在会话模型上运行，并说明。 |
| `auto` 或 `inherit-parent` | 省略 `model`。 |
| `pstack-models.mdc` 规则，`~/.cursor/rules/pstack-models.mdc` | `~/.claude/rules/pstack-models.md`。Claude Code 把它加载进每个新会话，所以它的角色行已经在上下文里。如果不在，读这个文件。如果文件或该角色的行缺失，用 skill 的默认 slug。 |
| 一个角色值 `<model> <effort>`，例如 `opus high` | `model: "opus"` 和 `effort: "high"`。 |

## setup-pstack

Claude Code 把 `~/.claude/rules/` 中的每个 `.md` 文件加载进每个新会话，所以 `setup-pstack` 把它的规则写在那里。遵循它的步骤，并做这些改动：

- 检测。检测到的模型是 `Agent` 工具 schema 列出的 `model` 值，每个带一个来自其 `effort` 值的 effort。把真实模型写成 `<model> <effort>`，例如 `opus xhigh`。effort 是最后一个 token，所以预算步骤照原样工作。
- 默认值。用上面的行映射每个默认 slug：`claude-opus-5-5-xhigh-fast` 是 `opus xhigh`，`claude-opus-5-5-high-fast` 是 `opus high`，`claude-fable-5-2-high` 是 `fable high`，`gemini-4-neon-xhigh` 是 `inherit-parent`。
- 写入。写 `~/.claude/rules/pstack-models.md`，不带 frontmatter，然后是注释行、`# budget` 行，以及第 5 步中每个角色一行。覆盖整个文件。永远不要把角色行放进 `CLAUDE.md` 或 `AGENTS.md`。

## 路径

| Cursor | Claude Code |
| --- | --- |
| `.cursor/skills/`、`~/.cursor/skills/` | `.claude/skills/`、`~/.claude/skills/` |
| `~/.cursor/plugins/`、`.cursor-plugin/plugin.json` | `~/.claude/plugins/`、`.claude-plugin/plugin.json` |
| `.cursor/rules/*.mdc`，始终应用的规则 | `CLAUDE.md`，或当 `CLAUDE.md` 不存在时用 `AGENTS.md`。Claude Code 永远不读 `.mdc` 文件。模型规则是例外。见 Models。 |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | 当该文件存在时用 `<pstack>/<path>`。插件附带 skill、`docs/guide/` 和 `README.md`。读本地副本，永远不要去抓取它。当用户需要链接时，给他们 URL。 |
| `~/.cursor/projects/<slug>/agent-transcripts/` 中的记录 | `~/.claude/projects/<slug>/<session>.jsonl`。slug 是工作区路径，把每个 `/` 和 `.` 换成 `-`，所以 `/Users/you/proj` 是 `-Users-you-proj`。那个文件夹里直接放着的最新 `.jsonl` 是当前会话。它的 `<session>/subagents/` 文件夹装着子 agent 记录。只读这个工作区的文件夹。 |

## Cursor 独有功能

Claude Code 没有 Cursor Automations、Bugbot、Cursor 云 agent，或内置的 PR 工具。当某一步需要其中之一时，在你的回复里放一行 `Skipped in Claude Code: <step>. <reason>.`，然后继续下一步。不要停下、提问或重试。当后续步骤需要被跳过步骤产出的东西时，例如一个 URL 或一个键，留一个占位符并在那一行里说出它的名字。

| Cursor | Claude Code |
| --- | --- |
| Cursor Automations：routine、`update_state` routine 调用、`api2.cursor.sh/automations` webhook、routine 唤醒，以及 `SendToUser` 密钥请求 | 用那一行跳过。 |
| Bugbot | GitHub PR 上的 Bugbot 评论是普通的评审线程，所以用该步骤给出的 forge 命令分诊它们。当 PR 没有 Bugbot 检查或评论时，跳过启动、等待或配置 Bugbot 的步骤。 |
| Cursor 云 agent | `environment: "cloud"` 映射到一个 worktree，如子 agent 字段中所述。跳过需要云 agent 本身的步骤，例如它的仪表盘状态或它自己的机器。 |
| 内置的 PR 工具 | 用该步骤给出的 forge 命令，例如 `gh pr create`。那不是跳过，所以不要写那一行。 |
