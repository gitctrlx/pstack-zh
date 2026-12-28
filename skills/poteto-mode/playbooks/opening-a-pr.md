### Opening a PR

每个其他剧本的结尾都会调用它。

在从 trunk 拉出的 git worktree 里干活，无关的改动不要混进来。Rebase 成小块、能直接合入的提交。提交前，对 diff 跑一遍 `cursor-team-kit` 的 `/deslop`。

标题：`type(scope): subject`；这次改动由某个真实符号承载时，把它的名字写出来。正文：一份 40 行以内、一分钟能读完的简报，`##` 标题按这个顺序，空的删掉：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（只写那些不写审查者就会追问的落选方案）、`## Blast Radius`、`## Verification`。

后续 PR 靠 base 分支叠成 stack。用这次运行的 PR 工具开，`draft: false`，开出来就是 ready。没有这个工具，就用不带 `--draft` 的 `gh pr create`；Origin 的 CLI 能认这个仓库时，用 `origin pr create --status open`。开 PR 不等于开始值守。
