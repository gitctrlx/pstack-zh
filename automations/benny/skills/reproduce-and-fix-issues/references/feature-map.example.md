# 功能地图示例

Benny 可能要复现的每个面向用户的功能，都画进这张地图。驱动应用之前，先读对应小节。地图始终站在用户视角写；内部实现和当前代码路径留到运行时再摸，不要冻死在这里。

把这个文件复制到 `.cursor/automations/benny/` 之外，比如 `.cursor/benny/feature-map.md`，再把 `control.feature_map_path` 指向这份副本。包刷新时不能覆盖它。

## 每个功能的模板

### `<feature name>`

`<one-line user-visible purpose>`

#### 用户怎么到达

- 点击路径：`<screen> -> <menu, tab, or panel> -> <control>`
- 键盘快捷键：`<shortcut or none>`

#### 控制适配器怎么驱动

- `<adapter action>` 带上 `<inputs>`，应当 `<visible result>`。
- 重置：`<how the adapter returns to a fresh state>`。

#### 稳定的选择器

- `<role and accessible name>`
- `<ARIA relationship>`
- `<data-component or purpose-named data attribute>`

绝不用生成的 CSS 或 StyleX 类名、动态哈希、子元素下标，或者脆弱的 DOM 位置。

#### 要覆盖的状态

- Default, hover, focus-visible, active, disabled
- Loading, empty, error
- Selected, open, expanded
- `<relevant feature-specific variants>`

不适用的状态标出来。

#### 前置条件与准备

- Auth：`<account state>`
- Data：`<fixture>`
- Permissions：`<role>`
- Flags：`<flag or none>`
- Services：`<required availability>`

#### 证据与交叉核对

- 截图：`<app identity, feature, and discriminating state>`
- 视频：`<entry path, interaction, and final state>`
- 交叉核对：`<read-only state or value that confirms the UI>`

#### 坑

- `<known dead end or wrong surface>`
- `<safe environment translation>`

## 虚构示例

下面这些功能属于一个虚构的任务应用，只是示例，不是 Benny 必须有的功能。

### 登录

让用户进入任务应用。

#### 用户怎么到达

- 打开应用，选 `Sign in`。没有快捷键。

#### 控制适配器怎么驱动

- `open_app`、`click Sign in`、`fill credentials`、`click Continue`，应当打开条目列表。
- 重置：退出登录，清掉一次性会话。

#### 稳定的选择器

- 按钮 `Sign in`，文本框 `Email` 和 `Password`，`data-component="sign-in-form"`

#### 要覆盖的状态

- Default, focus-visible, submitting, disabled, loading, error

#### 前置条件与准备

- 一次性账号，认证服务可用

#### 证据与交叉核对

- 录下从落地页到条目列表的全过程。查只读的会话状态。

#### 坑

- 营销页是错的界面。认证服务缺失属于阻塞。

### 条目列表与详情

让用户浏览条目，并打开其中一条。

#### 用户怎么到达

- 打开 `Items` 标签页，再选一行。

#### 控制适配器怎么驱动

- `select_tab Items` 加 `click <fixture item>`，应当打开它的详情。
- 重置：关掉详情，清掉选中状态。

#### 稳定的选择器

- 名为 `Items` 的标签页和列表、按 fixture 命名的行、`data-component="item-detail"`

#### 要覆盖的状态

- Loading, empty, error, selected, open, expanded

#### 前置条件与准备

- 有名字的 fixture 条目、读权限、条目服务可用

#### 证据与交叉核对

- 展示选中动作和与之对应的详情标题。查选中条目的 ID。

#### 坑

- 搜索结果长得可能很像，但走的是另一条路径。

### 条目编辑器

让用户新建或编辑一条条目。

#### 用户怎么到达

- 在详情里选 `Edit`，或在列表里选 `New item`。

#### 控制适配器怎么驱动

- `click Edit`、`fill <field>`、`click Save`，应当更新详情。
- 重置：把 fixture 恢复原样。

#### 稳定的选择器

- 按钮 `Edit`、`New item`、`Save`，表单 `Item editor`，与标签绑定的字段

#### 要覆盖的状态

- Default, focus-visible, dirty, validating, disabled, saving, error, success

#### 前置条件与准备

- 可编辑的 fixture、写权限、保存服务可用

#### 证据与交叉核对

- 展示字段改动一路到详情更新。只读地查存下来的条目值。

#### 坑

- 不要往表单里注入状态。只读的详情字段不是编辑器。

### 设置

让用户改个人偏好。

#### 用户怎么到达

- 打开个人资料菜单，再选 `Settings`。

#### 控制适配器怎么驱动

- `open_menu Profile`、`click Settings`、`toggle <preference>`，应当更新控件。
- 重置：把偏好恢复成起始值。

#### 稳定的选择器

- 按钮 `Profile`、菜单项 `Settings`、区域 `Settings`、按用途命名的偏好属性

#### 要覆盖的状态

- Closed, open, selected, focus-visible, disabled, loading, error

#### 前置条件与准备

- 已登录的测试账号、已知的偏好、偏好服务可用

#### 证据与交叉核对

- 展示菜单路径和控件的最终状态。只读地查偏好值。

#### 坑

- 操作系统设置是另一个界面。

## 完整性清单

- 每个能复现的、面向用户的功能都有自己的一节。
- 每一节都写明用户路径、适配器动作和重置方式。
- 选择器用的是角色、名称、ARIA、稳定的组件标记，或按用途命名的属性。
- 没有选择器用生成的类名或 DOM 位置。
- 相关的交互、loading、empty、error、selected、expanded 状态都覆盖到了。
- Auth、fixture、权限、flag、服务都写明了。
- 截图、视频和底层交叉核对的要求都写明了。
- 错的界面、死胡同、安全的环境转译都列出来了。
- 实现细节留作运行时再摸清的东西。
