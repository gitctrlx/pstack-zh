### Autopilot-stack

运行 Autopilot-full 剧本，但不要合并。

1. **代替第 5 步，停在已验证。** 当每个 PR 在其当前 head 上已验证且全绿时停下，然后把 PR 交给操作者。交接之后，没有操作者的许可谁都不许 push。每个循环 tick 的提示词都点名这个文件，所以每个 tick 都能看到不合并的规则。
2. **只有当一个 PR 建立在另一个 PR 之上时才叠放它。** 这是第 3 步的唯一例外。按照 `playbooks/opening-a-pr.md`，把 PR 基于另一个 PR 的分支而不是 trunk。代替第 2 步的 rebase 到 trunk，每个 PR rebase 到其父 PR 的分支，栈根 rebase 到 trunk。下方 PR 出现新 head 会重新叠放它上面的 PR，而一个 `git patch-id` 在重新叠放后保持不变的 PR 保留其结论。

**回复：** 列出每个 PR 及其结论，代替已合并的内容。
