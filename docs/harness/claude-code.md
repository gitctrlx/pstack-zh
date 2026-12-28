# 在 Claude Code 里用 pstack

pstack 的 skill 用的是 Cursor 的叫法。在 Claude Code 里，每个会话先把这个文件读一遍，然后照下面的表把 skill 里的 Cursor 名称逐个换算。`<pstack>` 指装着 `skills/` 和 `docs/` 的那个文件夹。某个 Cursor 字段在表里找不到对应行，就丢掉它，并说明丢了。工具 schema 不接受的字段和值，永远不要传。

## 工具

| Cursor | Claude Code |
| --- | --- |
| `Task` | `Agent` |
| `AskQuestion` | `AskUserQuestion`。`-p` 模式下没有这个工具，就用纯文本问。 |
| 开一个 todolist，或把步骤抄进 todolist 工具 | 会话提供 `TodoWrite` 就用它；没有的话，把清单写在回复里，每个阶段更新一次。 |
| 跑另一个 pstack skill（`/name` 或「**name** skill」） | 用 `Read` 打开 `<pstack>/skills/<name>/SKILL.md`，照着做。`Skill` 工具会拒绝大多数 pstack skill。让用户自己输入时，写成 `/pstack:<name>`。 |
| `Grep`、`Glob` | 会话里没有 `Grep` 或 `Glob` 时，用 `Bash` 加 `rg` 代替。 |

## 子 agent 字段

| Cursor | Claude Code |
| --- | --- |
| `subagent_type: generalPurpose` | `subagent_type: "general-purpose"` |
| `poteto-agent`、`comment-sicko` | `pstack:poteto-agent`、`pstack:comment-sicko` |
| `poteto-agent` 文件里的 `model:` 行 | 那里写的是 Cursor 的 slug。每次派 `pstack:poteto-agent` 的 `Agent` 调用，都按「模型」表换算后把 `model` 和 `effort` 传进去，别让那个 slug 碰到 API。 |
| `readonly: true` | `subagent_type: "Explore"`。它还留着 `Bash`，所以任务简报里也要写明「不要改文件」，事后你再查一遍 `git status`。 |
| `readonly: false` | `general-purpose`。它保留会话的 MCP 服务器。 |
| `environment: "cloud"` | `isolation: "worktree"`。写明 worker 要 checkout 哪个分支或提交。 |
| `environment: "local"` | 省略。 |
| `cloud_base_branch: <b>` | 让 worker 先 checkout `<b>`。 |
| `run_in_background: true` | 省略。子 agent 默认就在后台跑，跑完会通知你。 |
| `resume` | 新派一个 agent，把之前的结果贴进它的任务简报。 |
| `file_attachments` | 把路径列在任务简报里。 |

## 模型

| Cursor | Claude Code |
| --- | --- |
| `claude-<family>-<version>-<effort>[-fast]`，如 `claude-opus-5-5-xhigh` | `model: "opus"` 加 `effort: "xhigh"`。`model` 只接受 `opus`、`sonnet`、`haiku`、`fable`。`-fast` 丢掉。 |
| `gemini-*` 或其他非 Claude 的 slug | 省略 `model`，让 agent 用会话的模型，并说明这一点。 |
| `auto` 或 `inherit-parent` | 省略 `model`。 |
| `pstack-models.mdc` 规则，即 `~/.cursor/rules/pstack-models.mdc` | `~/.claude/rules/pstack-models.md`。Claude Code 每个新会话都会加载它，角色行应该已经在上下文里；不在就去读这个文件。文件或某个角色的行缺失时，用 skill 的默认 slug。 |
| 角色值 `<model> <effort>`，如 `opus high` | `model: "opus"` 加 `effort: "high"`。 |

## setup-pstack

Claude Code 会把 `~/.claude/rules/` 里的每个 `.md` 文件加载进每个新会话，所以 `setup-pstack` 把规则写在那里。照它的步骤走，改这几处：

- 检测。检测到的模型，就是 `Agent` 工具 schema 里列出的 `model` 取值，每个再配一个 `effort` 取值。真实模型写成 `<model> <effort>`，如 `opus xhigh`。effort 是最后一个词，所以预算那一步照原样就能跑。
- 默认值。每个默认 slug 按上表换算：`claude-opus-5-5-xhigh-fast` 是 `opus xhigh`，`claude-opus-5-5-high-fast` 是 `opus high`，`claude-fable-5-2-high` 是 `fable high`，`gemini-4-neon-xhigh` 是 `inherit-parent`。
- 写入。写 `~/.claude/rules/pstack-models.md`：不带 frontmatter，接着是注释行、`# budget` 行，然后第 5 步的每个角色一行。整份文件覆盖写。角色行永远不要写进 `CLAUDE.md` 或 `AGENTS.md`。

## 路径

| Cursor | Claude Code |
| --- | --- |
| `.cursor/skills/`、`~/.cursor/skills/` | `.claude/skills/`、`~/.claude/skills/` |
| `~/.cursor/plugins/`、`.cursor-plugin/plugin.json` | `~/.claude/plugins/`、`.claude-plugin/plugin.json` |
| `.cursor/rules/*.mdc`，即始终生效的规则 | `CLAUDE.md`；没有 `CLAUDE.md` 时用 `AGENTS.md`。Claude Code 从不读 `.mdc` 文件。模型规则是例外，见「模型」一节。 |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | 文件存在时用 `<pstack>/<path>`。插件自带 skill、`docs/guide/` 和 `README.md`。读本地副本，不要去网上抓。用户需要链接时，再把 URL 给他。 |
| `~/.cursor/projects/<slug>/agent-transcripts/` 里的会话记录 | `~/.claude/projects/<slug>/<session>.jsonl`。slug 是工作区路径把每个 `/` 和 `.` 换成 `-`，比如 `/Users/you/proj` 变成 `-Users-you-proj`。该文件夹里最新的 `.jsonl` 就是当前会话，它的 `<session>/subagents/` 文件夹装子 agent 的记录。只读当前工作区的那个文件夹。 |

## Cursor 独有的功能

Claude Code 没有 Cursor Automations、Bugbot、Cursor 云 agent，也没有内置的 PR 工具。某一步需要这些时，在回复里写一行 `Skipped in Claude Code: <step>. <reason>.`，然后接着做下一步。不要停、不要问、不要重试。后面某步需要被跳过那步的产物（比如一个 URL 或一把钥匙）时，留个占位符，并在那一行里写明它的名字。

| Cursor | Claude Code |
| --- | --- |
| Cursor Automations：routine、`update_state` 的 routine 调用、`api2.cursor.sh/automations` webhook、routine 唤醒、`SendToUser` 的密钥请求 | 用那一行跳过。 |
| Bugbot | GitHub PR 上的 Bugbot 评论就是普通的评审讨论，用该步骤给的 forge 命令去分诊。PR 上没有 Bugbot 检查也没有评论时，启动、等待或配置 Bugbot 的步骤直接跳过。 |
| Cursor 云 agent | `environment: "cloud"` 按「子 agent 字段」一节换算成 worktree。需要云 agent 本身的步骤（比如看它的仪表盘状态、用它自己的机器）跳过。 |
| 内置的 PR 工具 | 用该步骤给的 forge 命令，比如 `gh pr create`。这不算跳过，不要写那一行。 |
