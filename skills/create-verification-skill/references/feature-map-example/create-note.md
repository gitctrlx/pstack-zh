# 创建一条笔记

Create note 让用户从浏览器或 CLI 保存带标题的笔记、取消未完成的草稿，并从第二个用户可见视图确认已保存的笔记。

## 子功能

- `create-open` 从每个浏览器入口点打开空白编辑器。
- `create-save` 持久化标题和正文。
- `create-cancel` 丢弃未完成的浏览器草稿。
- `create-cli` 从终端创建相同形状的笔记。

## 如何到达它（用户视角）

- 选择浏览器工具栏中的 `New note` 按钮。
- 当焦点在可编辑字段之外时，在浏览器中按 `n`。
- 在终端运行 `notes create --title <title> --body <body>`。

## 用 control-notes 驱动它

前置条件：

- Notes 在 `http://127.0.0.1:4173` 健康。
- 没有笔记标题为 `Release checklist`。
- `control-notes doctor` 报告预期的 URL 和一次性数据目录。

- **打开编辑器。** 选择 `New note`。运行 `control-notes browser click --role button --name "New note"`。一个名为 `Note editor` 的表单出现，焦点在 `Title` 文本框中。
- **输入内容。** 输入标题和正文。运行 `control-notes browser fill --role textbox --name "Title" --value "Release checklist"` 和 `control-notes browser fill --role textbox --name "Body" --value "Tag and publish"`。`Save note` 按钮变为启用。
- **保存笔记。** 选择 `Save note`。运行 `control-notes browser click --role button --name "Save note"`。一个名为 `Note saved` 的状态出现，标题读作 `Release checklist`。
- **确认持久化。** 返回笔记列表并重新打开笔记。运行 `control-notes browser click --role link --name "All notes"` 和 `control-notes browser click --role link --name "Release checklist"`。编辑器显示两个已保存的值。
- **取消草稿。** 打开一条新笔记，输入 `Discard me`，并选择 `Cancel`。运行 `control-notes browser click --role button --name "New note"`、`control-notes browser fill --role textbox --name "Title" --value "Discard me"`，和 `control-notes browser click --role button --name "Cancel"`。笔记列表返回且没有 `Discard me` 链接。
- **CLI 入口。** 创建第二条笔记。运行 `control-notes cli -- notes create --title "CLI note" --body "Created from terminal" --format json`。退出码 `0` 和 stdout 包含新笔记 ID 和标题。
- **证明。** 从 `All notes` 重新打开两条已保存笔记。运行 `control-notes browser snapshot --aria --path artifacts/create-note/list.aria.txt` 和 `control-notes browser screenshot --path artifacts/create-note/list.png`。artifact 显示 `Release checklist` 和 `CLI note`。

## 陷阱

- 当文本框有焦点时按 `n` 输入字符，而不是打开新编辑器。
- 标题在保存时被修剪。断言渲染的标题，不是草稿输入值。
- 单独的保存状态是不充分的证明。从列表重新打开笔记。
- 在 fixture 清理期间移除 `Release checklist` 和 `CLI note`，但保留它们的证明 artifact。
