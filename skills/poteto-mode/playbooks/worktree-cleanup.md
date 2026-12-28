### Worktree 与模拟器清理

1. 先快照，再审计。记下 `df -h /`，然后跑 `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]`（principle-build-the-lever）。不带 `-b` 时，它拿 `origin/HEAD` 判断是否 `MERGED`；PR 的目标分支不是它时，要传 `-b origin/<branch>`。路径一律从 `git worktree list` 里读，绝不手打——手打的 `myrepo-worktrees/x` 会漏掉实际在 `.cursor/worktrees/myrepo/x` 的那个（principle-encode-lessons-in-structure）。脚本会按大小、年龄、合并状态、未提交改动、PR 状态，以及最近碰过它的聊天，给每个 worktree 分类，并建议归到哪一类。扫 transcript 很慢，放后台跑。
2. 分类只是建议，不是许可。真正算数的是置顶和活跃的聊天（principle-prove-it-works）。先从用户或侧边栏拿到这份名单，再逐个核对候选。脚本曾经把用户置顶的 worktree 标成 `safe`，所以置顶名单说了算。
3. 删之前先确认还在不在用。每个标了 `verify-recent-chat` 的行、以及任何拿不准的，都并行分发子 agent 去读 transcript，汇报这个聊天是置顶还是还在进行、碰了哪些 worktree（principle-guard-the-context-window，transcript 体量大）。置顶聊天会通过后台子 agent 在相邻的 worktree 里拉起 arena 和 repro 目录，这些都在用，哪怕名字从没在侧边栏出现过。每个子 agent 用什么推理档位，按 Subagents 一节来定。
4. 可能造成不可逆损失时，先停。`wip:N` 指 N 处已跟踪但未提交的改动。先把 diff 摆出来，等用户拍板再说：干净的 worktree 删了还能从分支恢复，未提交的改动没了就是没了。`scratch:N` 是未跟踪的临时文件，删了无妨，但要把文件名列出来。按 Autonomy 的规矩：干净、已合并、没人用的，直接删；`wip` 和还在用的，先停下问。
5. 删确认过的那批。逐个路径跑 `git worktree remove --force <path>`。目录要是被忽略的构建产物撑着没删掉，就 `rm -rf` 掉，再跑 `git worktree prune`。分支引用还在，提交一个都不会丢。最后用 `df -h /` 复核，并重新列一遍。
6. 模拟器和其他回收大户。模拟器通常是下一个大头：`xcrun simctl --set testing delete all`（XCTestDevices 的克隆）、`xcrun simctl delete unavailable`，再用 `xcrun simctl runtime list` 看旧运行时，`runtime delete <id>` 删掉。还不够的话：Xcode 的 `DerivedData` 和 `iOS DeviceSupport`、`~/Library/Application Support/Cursor`（`state.vscdb.backup`，以及 `snapshots/roots/<root>`——某个以你打开过的工作区文件夹命名的 `<root>` 可能会膨胀得很大）、各种包缓存（pnpm、uv、brew、yarn）。只清用户没说要留的缓存。

这是唯一一个会删用户状态、又没有代码评审兜底的剧本。所以上面这些关卡，就是评审本身。

**回复：** 删除前后的 `df -h /` 和回收了多少空间、删了哪些 worktree，以及每个没删的用一句话说明原因（被哪个聊天占用，或有未提交改动）。
