# 创建笔记

创建笔记让用户能从浏览器或 CLI 保存一条带标题的笔记、取消没写完的草稿，再从另一个面向用户的视图确认笔记存好了。

## 子功能

- `create-open` 从每个浏览器入口打开一个空白编辑器。
- `create-save` 把标题和正文存下来。
- `create-cancel` 丢弃没写完的浏览器草稿。
- `create-cli` 从终端创建同样形状的笔记。

## 怎么进入（用户视角）

- 点浏览器工具栏里的 `New note` 按钮。
- 焦点不在可编辑字段里时，在浏览器里按 `n`。
- 在终端跑 `notes create --title <title> --body <body>`。

## 用 control-notes 操作

前置条件：

- Notes 在 `http://127.0.0.1:4173` 正常运行。
- 没有标题为 `Release checklist` 的笔记。
- `control-notes doctor` 报告的 URL 和一次性数据目录符合预期。

- **打开编辑器。** 点 `New note`。跑 `control-notes browser click --role button --name "New note"`。出现名为 `Note editor` 的表单，焦点在 `Title` 文本框里。
- **输入内容。** 输入标题和正文。跑 `control-notes browser fill --role textbox --name "Title" --value "Release checklist"` 和 `control-notes browser fill --role textbox --name "Body" --value "Tag and publish"`。`Save note` 按钮变为可用。
- **保存笔记。** 点 `Save note`。跑 `control-notes browser click --role button --name "Save note"`。出现名为 `Note saved` 的状态，标题显示 `Release checklist`。
- **确认存住了。** 回到笔记列表，重新打开这条笔记。跑 `control-notes browser click --role link --name "All notes"` 和 `control-notes browser click --role link --name "Release checklist"`。编辑器里两个存下的值都在。
- **取消草稿。** 打开一条新笔记，输入 `Discard me`，点 `Cancel`。跑 `control-notes browser click --role button --name "New note"`、`control-notes browser fill --role textbox --name "Title" --value "Discard me"` 和 `control-notes browser click --role button --name "Cancel"`。回到笔记列表，里面没有 `Discard me` 链接。
- **CLI 入口。** 再建一条笔记。跑 `control-notes cli -- notes create --title "CLI note" --body "Created from terminal" --format json`。退出码 `0`，stdout 里有新笔记的 ID 和标题。
- **留证据。** 从 `All notes` 重新打开两条存好的笔记。跑 `control-notes browser snapshot --aria --path artifacts/create-note/list.aria.txt` 和 `control-notes browser screenshot --path artifacts/create-note/list.png`。产物里能看到 `Release checklist` 和 `CLI note`。

## 坑

- 文本框有焦点时按 `n`，是输入字符，不会打开新编辑器。
- 标题保存时会去掉首尾空白。断言渲染出来的标题，不要断言草稿输入值。
- 光有保存状态不够作证。从列表里把笔记重新打开。
- 清理 fixture 时删掉 `Release checklist` 和 `CLI note`，但留着它们的证据产物。
