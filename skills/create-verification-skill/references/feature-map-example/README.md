# Notes 验证地图

这个目录是验证 Notes 用户可见行为的权威依据，会持续维护。操作应用前先读这份索引，再拿对应的 feature 文件当配方照着做。

## 基线前置条件

- 用一次性数据目录在 `http://127.0.0.1:4173` 启动 Notes。
- 设置 `NOTES_DATA_DIR=/tmp/notes-verify-$RUN_ID`，免得并发运行共用同一份状态。
- 预置标题为 `Quarterly plan` 和 `Grocery list` 的笔记。
- 把 `control-notes` 和 `notes` CLI 放到 `PATH` 上。
- 跑 `control-notes doctor`，确认 URL、数据目录和构建版本都符合预期。
- 绝不要操作不是本次验证运行启动的实例。

## 操作约定

- 每个配方都从基线状态开始，除非它自己的前置条件另有说明。
- 优先用 ARIA 角色和可访问名称定位，别靠 CSS 选择器或 DOM 位置。
- 命令照字面执行。带引号的名称和标志位不要改。
- 浏览器动作走 `control-notes browser`。
- 终端动作走 `control-notes cli -- <command>`。
- 改过数据后恢复预置数据。清理时不要删证据 artifact。

## 证据和跳过项怎么报

- 记下用户动作和随之产生的状态，别只截最后一屏。
- UI 证据包括 ARIA 快照，外加一张能看清应用身份的截图。
- CLI 证据包括命令本身、stdout、stderr 和退出码。
- 改数据的证据要附一份只读的第二视图，展示存下来的值。
- 每个 artifact 都标上 feature ID 和所用的入口。
- 路径走不通时，报出试过的命令和没满足的前置条件。
- 跳过的入口不要因为换了条路验证过，就报成已验证。

## Feature 文件的格式约定

每个 feature 文件以 H1 标题开头，接着一段话讲清用户可见的行为。然后严格按顺序写四个 H2 小节，一个不多。

1. `Sub-features` 列出短 ID，每个行为一行。
2. `How to get to it (user POV)` 列出每个用户入口。
3. `Driving it with <harness>` 以 `Preconditions:` 开头，用带标签的列表项把每个用户动作和确切命令、可观察的结果一一配对。
4. `Gotchas` 列出那些会白费功夫、甚至让整轮验证作废的坑。

实现细节不要写进地图。只写用户路径、稳定的定位方式、所需状态、命令和可观察的证据。

## Features

- [创建笔记](./create-note.md) 涵盖浏览器和 CLI 两种创建方式，以及取消、持久化和清理。
- [搜索笔记](./search.md) 涵盖工具栏、键盘和 CLI 搜索，包括有匹配、无结果和清除三种状态。
