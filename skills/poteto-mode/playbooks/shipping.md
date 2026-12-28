### Shipping（合入）

**合进去的东西归你负责。每个 PR 独立验证，只合入从底部数起连续验证通过的那一段，然后别再碰这摞 PR。**

1. **先定 forge，再在合入前逐个独立验证。** 默认 GitHub CLI（`gh`）。如果 `command -v origin` 成功、且 Origin 能定位这个仓库，所有 PR 操作都用 `origin pr`；否则继续用 `gh`，并记下这个回退。永远不要依赖 Graphite（`gt`）。每个 PR 配一个验证者，都是 Cursor 云端 agent，用对应的 control skill（比如 `cursor-team-kit` 的 `control-ui` 或 `control-cli`）按用户的使用方式把改动跑一遍，对比 parent 和 head，在 PR 上给出 `PASS`、`PASS+NOTES` 或 `FAIL`。只有没写过这份代码的 agent 给的结论才算数——作者检查的是自己打算做的东西。CI 全绿、bot 批准，都不算结论，因为两者都没按用户的方式跑过这个改动。
2. **只合入从底部起连续验证通过的那一段。** 从最底下未合并的 PR 往上走，停在第一个没有 `PASS` 或 `PASS+NOTES` 的 PR。它下面的就是这一段，最上面那个是天花板。压在未验证 PR 上面的已验证 PR 只能等——没有下面的代码，它合不进去。分支既不包含、也不依赖那份代码的 PR，可以挪到 trunk 上单独合入，但要先拿新结论：旧结论是在下面垫着那份代码时跑的，trunk 上没有它。
3. **复查结论是否还对得上现在的代码。** 结论对应的是某个补丁；链式 rebase 会把上面每个 PR 都挪到新 SHA，且不触发任何检查失败。采信旧结论之前，比较结论 SHA 与当前 head 的 `git patch-id`。补丁差异只在测试、文档或 lint 配置上时，如果某条 lane 跑的东西在两个 SHA 上除噪声外构建一致，它的结果依然成立。噪声指的是：同一结论 SHA 构建两次也会出现的差异，或内嵌的提交 SHA。每种噪声连同涉及的文件一起报告，让读者能复核你的判断。改动本身仍要跑新检查、过新 review，因为旧结论从没见过它。没有构建产物的 lane（比如 dev server）证明不了这一点，只能重跑；其他漂移过的东西也重新验证。
4. **自下而上，一次合一个。** 永远合这一段里最底下未合并的 PR，用 `origin pr merge <pr>` 或 `gh pr merge <pr> --squash`。注意：Origin 上这条普通命令会把你点名的 PR 以下的全部一起合掉；GitHub 上 base 还指向父分支的 PR，会合进父分支而不是 trunk。合完把 PR 读回来确认（`origin pr view <pr>` 或 `gh pr view <pr> --json state,mergedAt,baseRefName`）——merge 命令报成功，可能只是进了合并队列；申请了 auto-merge 也不等于已合并。真正合入的 PR，状态是 merged、base 是 trunk，而不是父分支。`--auto`（Origin 的 merge-when-ready 或 GitHub auto-merge）只挂在结论覆盖当前 head 的 PR 上，因为它会合入任何就绪的 head。一次合并落地后，把 base 原本指向已合并分支的 PR 改指 trunk（`origin pr edit <pr> --base <trunk>` 或 `gh pr edit <pr> --base <trunk>`），把它的补丁移到合并结果上，用 `--force-with-lease` 推送。结论对应的是补丁，不是提交，所以结论还算不算数由第 3 步的 patch-id 规则决定。检查通过、结论仍成立，就合它。
5. **合入过程中别动这摞 PR。** 第 4 步挪下一个 PR，是唯一允许动分支或 base 的操作——因为合并合入的是那一刻分支和 base 里的东西，有没有结论都一样。GitHub 上用 `/loop` 跑 `scripts/watch-pr/watch-pr --queued-stack` 盯着这一段，直到它在天花板处报告 `COMPLETE`。`--stack-prs` 传这一段的 PR 编号（自下而上），每次重启 watcher 都传同一份。Origin 上，每次 `origin pr checks <pr> --watch` 返回后，用 `origin pr view <pr> --checks` 重读当前 PR，直到天花板显示 merged。父级合并后 base 自动切到 trunk 是正常现象，不是损坏，别去修。合并卡住了，先搞清原因再动手。
6. **停在天花板。** 想延长这一段就得有新结论，那就是回到第 1 步重走一轮。

**回复时说清：** 验证通过的那一段和它的天花板、每个 PR 的结论及出自谁、合入了什么、你怎么确认的、下一个缺口需要什么。
