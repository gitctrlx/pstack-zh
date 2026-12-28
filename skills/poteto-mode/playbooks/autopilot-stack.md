### Autopilot-stack

照 Autopilot-full 剧本跑，但不合入。

1. **第 5 步改成停在「已验证」。** 每个 PR 都在当前 head 上验证通过、全绿，就停下，把 PR 交给操作者。交接之后，没有操作者点头，谁都不许 push。每轮循环的 tick 提示词都点名这个文件，所以每个 tick 都能看到这条不合入的规矩。
2. **只有叠在别的 PR 上时才叠。** 这是第 3 步的唯一例外。按 `playbooks/opening-a-pr.md`，PR 的 base 用它所依赖的那个 PR 的分支，不用 trunk。第 2 步里 rebase 到 trunk 也相应改掉：每个 PR rebase 到父 PR 的分支，栈底那个 rebase 到 trunk。下面的 PR 有了新 head，上面叠着的 PR 就要重新 restack；restack 前后 `git patch-id` 没变的 PR，结论保留。

**回复：** 逐个列出 PR 和各自的结论，不报合入情况。
