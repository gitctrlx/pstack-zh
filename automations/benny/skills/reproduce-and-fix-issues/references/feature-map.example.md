# 功能地图示例

映射 Benny 可能复现的每个面向用户的功能。在驱动应用之前读相关小节。让这张地图保持在用户的视角。在运行时发现内部细节和当前代码路径，而不是把它们冻结在这里。

把这个文件复制到 `.cursor/automations/benny/` 之外，例如 `.cursor/benny/feature-map.md`，并把 `control.feature_map_path` 设为副本。包刷新不得覆盖它。

## 每功能模板

### `<feature name>`

`<one-line user-visible purpose>`

#### 用户如何到达那里

- 点击路径：`<screen> -> <menu, tab, or panel> -> <control>`
- 键盘快捷键：`<shortcut or none>`

#### 控制适配器如何驱动它

- `<adapter action>` 带 `<inputs>` 应该 `<visible result>`。
- 重置：`<how the adapter returns to a fresh state>`。

#### 稳定选择器

- `<role and accessible name>`
- `<ARIA relationship>`
- `<data-component or purpose-named data attribute>`

永不使用生成的 CSS 或 StyleX 类、动态哈希、子索引，或脆弱的 DOM 位置。

#### 要演练的状态

- Default, hover, focus-visible, active, disabled
- Loading, empty, error
- Selected, open, expanded
- `<relevant feature-specific variants>`

标记不适用的状态。

#### 前置条件和设置

- Auth：`<account state>`
- Data：`<fixture>`
- Permissions：`<role>`
- Flags：`<flag or none>`
- Services：`<required availability>`

#### 证据和交叉核对

- 截图：`<app identity, feature, and discriminating state>`
- 视频：`<entry path, interaction, and final state>`
- 交叉核对：`<read-only state or value that confirms the UI>`

#### 坑

- `<known dead end or wrong surface>`
- `<safe environment translation>`

## 虚构示例

这些功能属于一个虚构的任务应用。它们是示例，不是必需的 Benny 功能。

### 登录

让用户进入任务应用。

#### 用户如何到达那里

- 打开应用并选择 `Sign in`。无快捷键。

#### 控制适配器如何驱动它

- `open_app`、`click Sign in`、`fill credentials` 和 `click Continue` 应该打开条目列表。
- 通过退出登录并清除一次性会话来重置。

#### 稳定选择器

- 按钮 `Sign in`，文本框 `Email` 和 `Password`，`data-component="sign-in-form"`

#### 要演练的状态

- Default, focus-visible, submitting, disabled, loading, error

#### 前置条件和设置

- 一次性账号和可用的认证服务

#### 证据和交叉核对

- 记录从落地页到条目列表。检查只读会话状态。

#### 坑

- 营销页面是错误的表面。缺失的认证服务是一个阻塞。

### 条目列表和详情

让用户浏览条目并打开一个。

#### 用户如何到达那里

- 打开 `Items` 标签页，然后选择一行。

#### 控制适配器如何驱动它

- `select_tab Items` 和 `click <fixture item>` 应该打开它的详情。
- 通过关闭详情并清除选择来重置。

#### 稳定选择器

- 名为 `Items` 的标签页和列表、fixture 命名的行、`data-component="item-detail"`

#### 要演练的状态

- Loading, empty, error, selected, open, expanded

#### 前置条件和设置

- 命名的 fixture 条目、读权限、可用的条目服务

#### 证据和交叉核对

- 展示选择和匹配的详情标题。检查所选条目的 ID。

#### 坑

- 搜索结果可能看起来相似，但走不同的路径。

### 条目编辑器

让用户创建或编辑一个条目。

#### 用户如何到达那里

- 从详情选择 `Edit`，或从列表选择 `New item`。

#### 控制适配器如何驱动它

- `click Edit`、`fill <field>` 和 `click Save` 应该更新详情。
- 通过恢复 fixture 来重置。

#### 稳定选择器

- 按钮 `Edit`、`New item`、`Save`，表单 `Item editor`，标签关联的字段

#### 要演练的状态

- Default, focus-visible, dirty, validating, disabled, saving, error, success

#### 前置条件和设置

- 可编辑的 fixture、写权限、可用的保存服务

#### 证据和交叉核对

- 展示从字段变更到更新后的详情。以只读方式检查存储的条目值。

#### 坑

- 不要注入表单状态。一个只读的详情字段不是编辑器。

### 设置

让用户改变个人偏好。

#### 用户如何到达那里

- 打开个人资料菜单，然后选择 `Settings`。

#### 控制适配器如何驱动它

- `open_menu Profile`、`click Settings` 和 `toggle <preference>` 应该更新控件。
- 通过恢复起始偏好来重置。

#### 稳定选择器

- 按钮 `Profile`、菜单项 `Settings`、区域 `Settings`、以用途命名的偏好属性

#### 要演练的状态

- Closed, open, selected, focus-visible, disabled, loading, error

#### 前置条件和设置

- 已登录的测试账号、已知的偏好、可用的偏好服务

#### 证据和交叉核对

- 展示菜单路径和最终控件状态。以只读方式检查偏好值。

#### 坑

- 操作系统设置是一个不同的表面。

## 完整性检查清单

- 每个可复现的面向用户的功能都有一个小节。
- 每个小节点名一条用户路径、适配器动作和重置。
- 选择器使用角色、名称、ARIA、稳定的组件标记，或以用途命名的属性。
- 没有选择器使用生成的类或 DOM 位置。
- 相关的交互、loading、empty、error、selected 和 expanded 状态都被覆盖。
- Auth、fixtures、权限、flags 和服务都是明确的。
- 截图、视频和底层交叉核对要求都是明确的。
- 错误的表面、死胡同和安全的环境转译都被列出。
- 实现细节仍是运行时发现。
