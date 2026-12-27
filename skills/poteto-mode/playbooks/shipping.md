### Shipping

**你负责合入的东西。独立验证每个 PR，只从根部合入已验证的那一段，然后别碰这个堆叠。**

1. **解析 forge，然后在每个 PR 合入之前独立验证它。** GitHub CLI（`gh`）是默认。如果 `command -v origin` 成功且 Origin 能解析这个仓库，所有 PR 操作都用 `origin pr`。否则留在 `gh` 上并记录这个回退。绝不要求 Graphite（`gt`）。每个 PR 一个验证者，各是一个 Cursor 云端 agent，用匹配的控制 skill（如 `cursor-team-kit` 的 `control-ui` 或 `control-cli`）以用户会用的方式运行改动，父级对 head，并在那个 PR 上发布 `PASS`、`PASS+NOTES` 或 `FAIL`。只有没写这份代码的 agent 给出的结论才算数，因为作者检查的是它打算构建的东西。绿色 CI 和一个批准的机器人审查不是结论，因为两者都不以用户的方式运行改动。
2. **只合入以底部为根的连续已验证段。** 从最低的未合并 PR 往上走，停在第一个没有 `PASS` 或 `PASS+NOTES` 的。它下面的 PR 是这一段，最上面的那个是本轮合入上限。一个在未验证者之上的已验证 PR 要等，因为它不能没有它下面的代码而合入。一个分支既不持有也不需要那份代码的，可以移到 trunk 上自己合入。它先需要一个新结论，因为它的旧结论是在那份代码垫在下面时跑的，而 trunk 没有它。
3. **重新检查结论是否仍描述这份代码。** 一个结论覆盖一个补丁，而一次链式 rebase 把它上面的每个 PR 都移到一个新 SHA，却不让任何检查失败。在信任一个较旧的结论之前，比较结论 SHA 处的 `git patch-id` 与当前 head。当补丁只在测试、文档或 lint 配置上不同时，如果一条 lane 跑的东西在两个 SHA 上除噪声外构建相同，它的结果成立。噪声是那种在结论 SHA 的两次构建之间也会出现的差异，或一个嵌入的提交 SHA。报告每种噪声及其文件，这样读者能检查这个判断。改动本身仍然得到新的检查和一次审查，因为旧结论从未见过它。一条没有构建产出的 lane，如 dev server，无法展示这一点，所以重跑它，并重新验证其他任何漂移了的东西。
4. **自下而上合入，一次一个 PR。** 总是合并这一段里最低的未合并 PR，用 `origin pr merge <pr>` 或 `gh pr merge <pr> --squash`。在 Origin 上，普通命令也会合并你点名的那个下面的每个 PR，而在 GitHub 上，一个 base 仍是其父分支的 PR 会合并进那个分支，而不是 trunk。把 PR 读回来确认结果（`origin pr view <pr>` 或 `gh pr view <pr> --json state,mergedAt,baseRefName`），因为一个合并命令可以在合并队列只是把 PR 排队时报告成功，而一个请求的 auto-merge 不是合并。一个已合入的 PR 读作已合并、base 是 trunk，而不是它的父分支。只在一个结论覆盖其当前 head 的 PR 上武装 `--auto`（Origin 的 merge-when-ready 或 GitHub auto-merge），因为它会合入任何就绪的 head。一次合并落地后，把 base 曾是已合并分支的 PR 重新指向 trunk（`origin pr edit <pr> --base <trunk>` 或 `gh pr edit <pr> --base <trunk>`），把它的补丁移到合并结果上，并用 `--force-with-lease` 推送。结论覆盖补丁，不覆盖它的提交，所以第 3 步的 patch-id 规则决定结论是否存活。一旦它的检查通过且结论存活，就合并它。
5. **在它合入时别动这个堆叠。** 第 4 步移动下一个 PR 是对分支或 base 的唯一改动，因为一次合并会合入那一刻它的分支和 base 所持有的任何东西，不管有没有结论。在 GitHub 上，用 `/loop` 下的 `scripts/watch-pr/watch-pr --queued-stack` 盯着这一段，直到它在本轮合入上限处报告 `COMPLETE`。把这一段的 PR 编号自下而上传给 `--stack-prs`，每次重启 watcher 时传同一份列表。在 Origin 上，每次 `origin pr checks <pr> --watch` 返回时，用 `origin pr view <pr> --checks` 重读当前 PR，直到本轮合入上限读作已合并。一个在父级合并时移到 trunk 的 base 是预期的，不是待修复的损坏。如果一次合并卡住，先弄清为什么，再改任何东西。
6. **停在本轮合入上限。** 延长这一段需要新结论，所以那是新一轮第 1 步。

**回复：** 已验证的那一段及其本轮合入上限、每个 PR 的结论和谁产生的、什么合入了以及你如何确认的、下一个缺口需要什么。
