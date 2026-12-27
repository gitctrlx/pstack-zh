# Notes 验证地图

这个目录是验证 Notes 用户可见行为的维护来源。驱动应用之前先读索引，然后用匹配的 feature 文件作为配方。

## 基线前置条件

- 用一次性数据目录在 `http://127.0.0.1:4173` 启动 Notes。
- 设置 `NOTES_DATA_DIR=/tmp/notes-verify-$RUN_ID`，让并发运行不共享状态。
- 播种标题为 `Quarterly plan` 和 `Grocery list` 的笔记。
- 把 `control-notes` 和 `notes` CLI 放到 `PATH` 上。
- 运行 `control-notes doctor` 并要求预期的 URL、数据目录和构建修订。
- 绝不驱动不是由这次验证运行启动的实例。

## 驱动约定

- 除非其前置条件另有说明，每个配方都从基线状态开始。
- 优先 ARIA 角色和可访问名称，而非 CSS 选择器或 DOM 位置。
- 把每个命令当作字面。保持引用的名字和标志不变。
- 通过 `control-notes browser` 运行浏览器动作。
- 通过 `control-notes cli -- <command>` 运行终端动作。
- 变更后恢复播种数据。清理时不要移除证据 artifact。

## 证据与跳过报告

- 捕获用户动作和结果状态，不只是最终界面。
- UI 证据包括 ARIA 快照和一张应用身份可见的截图。
- CLI 证据包括命令、stdout、stderr 和退出码。
- 变更证据包括存储值的只读第二视图。
- 每个 artifact 都记录 feature ID 和所用入口点。
- 用尝试的命令和未满足的前置条件报告不可达路径。
- 不要把跳过的入口点报告为通过不同路径已验证。

## Feature 入口契约

每个 feature 文件以 H1 标题和一段描述用户可见行为的文字开头。然后按此顺序恰好使用四个 H2 一节。

1. `Sub-features` 列出短 ID，每个行为一行。
2. `How to get to it (user POV)` 列出每个用户入口点。
3. `Driving it with <harness>` 以 `Preconditions:` 开头，使用带标签的项目符号，把每个用户动作与确切命令和可观察结果配对。
4. `Gotchas` 列出能浪费或使验证运行无效的陷阱。

让实现细节留在地图之外。只写用户路径、稳定句柄、所需状态、命令和可观察证据。

## Features

- [创建笔记](./create-note.md) 涵盖浏览器和 CLI 创建、取消、持久化和清理。
- [搜索笔记](./search.md) 涵盖工具栏、键盘和 CLI 搜索，带匹配、空和清除状态。
