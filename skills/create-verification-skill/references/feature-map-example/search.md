# 搜索笔记

用户可以按标题或正文搜笔记，打开命中的笔记查看；搜不到和搜索不可用，界面上要能分得清。

## 子功能

- `search-open` 从每个支持的浏览器入口打开搜索。
- `search-match` 返回标题和正文的命中结果，不改动笔记数据。
- `search-open-result` 在笔记编辑器里打开某条结果。
- `search-empty` 查询无命中时，展示完整的空状态。
- `search-clear` 清掉查询词，回到最近笔记列表。
- `search-cli` 在终端里返回同样的命中笔记。

## 怎么打开（用户视角）

- 点浏览器工具栏上的 `Search` 按钮。
- 焦点不在输入框里时，在浏览器中按 `/`。
- 在终端运行 `notes search <query>`。

## 用 control-notes 驱动验证

前置条件：

- Notes 在 `http://127.0.0.1:4173` 正常运行。
- 一次性数据目录里有一篇 `Quarterly plan`，正文是 `Draft budget`。
- `control-notes doctor` 报告的 URL 和数据目录与预期一致。

- **工具栏入口。** 点 `Search` 按钮，运行 `control-notes browser click --role button --name "Search"`。弹出名为 `Search notes` 的对话框，焦点落在搜索框里。
- **键盘入口。** 关掉对话框，点一下页面，按 `/`，运行 `control-notes browser press --key "/"`。同样的对话框弹出，页面里没有被插入斜杠。
- **标题命中。** 输入 `quarterly`，运行 `control-notes browser fill --role searchbox --name "Search notes" --value "quarterly"`。`Search results` 列表里有 `Quarterly plan`，没有 `Grocery list`。
- **正文命中。** 把查询词换成 `budget`，运行 `control-notes browser fill --role searchbox --name "Search notes" --value "budget"`。`Quarterly plan` 还在，并带一段正文命中的摘录。
- **打开结果。** 点 `Quarterly plan`，运行 `control-notes browser click --role link --name "Quarterly plan"`。对话框关闭，编辑器标题显示 `Quarterly plan`。
- **空状态。** 重新打开搜索，输入 `volcano`，运行 `control-notes browser fill --role searchbox --name "Search notes" --value "volcano"`。搜索结束后出现名为 `No matching notes` 的状态提示。
- **清除查询。** 点 `Clear search`，运行 `control-notes browser click --role button --name "Clear search"`。搜索框清空，结果列表被 `Recent notes` 区域取代。
- **CLI 命中。** 在终端里搜，运行 `control-notes cli -- notes search "quarterly" --format json`。退出码为 `0`，stdout 里有一个对象，标题是 `Quarterly plan`。
- **CLI 未命中。** 搜一个不存在的词，运行 `control-notes cli -- notes search "volcano" --format json`。退出码为 `0`，stdout 是 `[]`。
- **留证。** 把有结果的状态截下来，运行 `control-notes browser snapshot --aria --path artifacts/search/results.aria.txt` 和 `control-notes browser screenshot --path artifacts/search/results.png`。两份产物里都能看出这是 Notes、查询词是什么、以及 `Quarterly plan`。

## 坑

- 焦点在编辑器或搜索框里时按 `/`，只会往里打一个斜杠，不会打开搜索。
- 结果要等一小段防抖才更新。等结果列表或空状态出现，别写死 sleep。
- 已归档的笔记默认不搜，除非用户打开 `Include archived`。
- CLI 默认输出给人看的格式。断言要稳定，用 `--format json`。
- 打开一条结果会改变浏览器状态。验下一个查询词之前，先重新打开搜索。
