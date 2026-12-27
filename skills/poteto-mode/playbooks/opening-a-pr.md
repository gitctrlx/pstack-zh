### 开一个 PR

在每个其他剧本的末尾被调用。

从一个基于 trunk 的 git worktree 里工作，把无关的工作挡在外面。Rebase 成小的、可合入的提交。提交前对 diff 跑一遍 `cursor-team-kit` 的 `/deslop`。

标题：`type(scope): subject`，当某个真实符号承载了这次变更时，写出它的名字。正文：一份 40 行以内的一分钟简报，按顺序用这些 `##` 标题，空的就删掉：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（只写那些不写审查者就会追问的被否决备选方案）、`## Blast Radius`、`## Verification`。

后续 PR 用 base 分支叠成 stack。用本次运行的 PR 工具以 `draft: false` 开出 ready 状态的 PR。没有这个工具时，用不带 `--draft` 的 `gh pr create`；当 Origin 的 CLI 能解析该仓库时，用 `origin pr create --status open`。开一个 PR 并不启动值守。
