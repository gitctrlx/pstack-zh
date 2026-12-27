### Worktree 与模拟器清理

1. 快照与审计。记录 `df -h /`，然后运行 `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]`（principle-build-the-lever）。没有 `-b` 时它对照 `origin/HEAD` 检查 `MERGED`，所以当 PR 以另一个分支为目标时传 `-b origin/<branch>`。它从 `git worktree list` 读路径，绝不手打，因为手打的 `myrepo-worktrees/x` 会漏掉住在 `.cursor/worktrees/myrepo/x` 的那个（principle-encode-lessons-in-structure）。它按大小、年龄、合并状态、未提交工作、PR 状态和最近碰过它的聊天给每个 worktree 分类，然后建议一个桶。Transcript 扫描很慢，所以把它放到后台。
2. 桶是建议，不是许可。置顶的和活跃的聊天才是真实产物（principle-prove-it-works）。从用户或侧边栏拿到那个集合，并交叉核对每个候选。杠杆曾把用户置顶的 worktree 标为 `safe`，所以置顶集合获胜。
3. 删除前验证使用情况。对于每个 `verify-recent-chat` 行，或任何你怀疑的，fan out 子 agent 去读 transcript 并报告聊天是置顶还是进行中、以及它碰哪些 worktree（principle-guard-the-context-window，transcript 是批量货）。一个置顶聊天通过后台子 agent 把 arena 和 repro 树 spawn 进兄弟 worktree，那些即使名字从未出现在侧边栏也在使用中。按 Subagents 章节为工作挑选每个子 agent 的推理等级。
4. 在不可逆损失前暂停。`wip:N` 是 N 处被跟踪的未提交编辑。先展示 diff 并拿到决定，因为移除一个干净的 worktree 可以从它的分支恢复，但未提交工作没了就没了。`scratch:N` 是未跟踪的一次性东西，可以安全丢弃，但要指名文件。按 Autonomy，干净、已合并且未在使用中的继续。`wip` 和使用中的暂停。
5. 修剪已确认的集合。按路径，`git worktree remove --force <path>`。如果目录因被忽略的构建产物而存活，`rm -rf` 它，然后 `git worktree prune`。分支引用存活，所以没有提交会丢失。用 `df -h /` 确认并重新列出。
6. 模拟器和其他回收者。模拟器通常是下一个最大的收益。`xcrun simctl --set testing delete all`（XCTestDevices 克隆）、`xcrun simctl delete unavailable`，以及 `xcrun simctl runtime list` 然后对旧运行时 `runtime delete <id>`。需要时更多：Xcode `DerivedData` 和 `iOS DeviceSupport`、`~/Library/Application Support/Cursor`（`state.vscdb.backup`，以及 `snapshots/roots/<root>`，其中一个以你作为工作区打开的文件夹命名的 `<root>` 会膨胀）、包缓存（pnpm、uv、brew、yarn）。只清理用户没有说要保留的缓存。

这是唯一一个删除用户状态、且没有代码评审来抓住失手的剧本，所以上面的门就是评审。

**回复：** 前后的 `df -h /` 及回收的空间、被修剪的 worktree，以及每个被扣下的的一行原因（被哪个聊天使用中，或未提交工作）。
