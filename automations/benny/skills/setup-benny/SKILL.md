---
name: setup-benny
description: 配置 Benny 并准备它的分诊与复现自动化。在安装 Benny 或修改其 Slack、tracker、仓库、路由、控制、模型或预算设置时使用。
disable-model-invocation: true
---

# 设置 Benny

Benny 作为一个休眠的自动化包随 pstack 一起发布。插件清单只暴露 pstack 常规的 skill 根目录；这个文件和另外两个运行文件都不是斜杠 skill。

人通过把 Cursor 指向这个包的 `FOR_AGENTS.md` 进入设置。引导流程先把整个包复制到目标仓库，再直接在 `.cursor/automations/benny/skills/setup-benny/SKILL.md` 读取这个文件。

Benny 需要外部配置和两个在线的 Cursor 自动化。

在用户明确要求之前，不要创建或更新任何自动化。绝不要把密钥值放进插件文件、提示词或提交的配置里。

## 1. 复制这个包并启用共享的 pstack skill

在询问 Benny 配置之前、在调用内置 `/automate` skill 之前，先做这一步。

询问自动化将在哪个仓库里运行。源包就是包含 `FOR_AGENTS.md` 的目录。目标是 `<target-repository>/.cursor/automations/benny/`。

把整个源包合并进目标：

1. 目标不存在时创建它。
2. 把每个源文件复制到相同的相对路径。
3. 保留仅目标才有的文件。安装或刷新时绝不删除无关文件。
4. 把用户自己的配置、feature map 和 routing map 放在目标之外。绝不覆盖它们。
5. 当一个已有的源管理文件存在差异时，检查 diff 并合并，不要丢弃本地编辑。如果归属不明确，停下来先问，再替换它。
6. 验证目标包含 `FOR_AGENTS.md`、这个设置文件、两个运行文件、它们的引用和模板。

如果这个文件已经是从目标位置读的，就把复制视为已完成，继续之前跑一遍同样的验证。

把 pstack 加入目标仓库的 `.cursor/settings.json`。如果文件或 `.cursor` 目录不存在，创建它。

把这个条目合并进已有的 JSON 或 JSONC：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

保留每一个无关的顶层设置和其他每个插件条目。如果 `plugins.pstack` 已存在，只改它的 `enabled` 值。文件用 JSONC 时保留注释和合法的 JSONC 语法。编辑后验证该文件。

重新加载目标项目，或在那里启动一个新的 agent。验证这些共享 pstack skill 能从项目作用域解析：

- `why`
- `tdd`
- `unslop`
- `principle-separate-before-serializing-shared-state`
- `principle-minimize-reader-load`
- `principle-guard-the-context-window`
- `principle-sequence-verifiable-units`
- `principle-fix-root-causes`
- `principle-prove-it-works`

不要把从当前会话或用户作用域插件加载的 skill 算进去。这个检查必须表明，目标仓库里的新 agent 能通过项目设置拿到 pstack。

如果项目作用域的插件安装不可用，或任何共享依赖无法解析，停下来说明失败原因。

Benny 的文件直接从 `.cursor/automations/benny/` 读取。不要把那个目录加进插件清单，也不要指望它的 `SKILL.md` 文件出现在斜杠 skill 列表里。

告诉用户：在启用任一自动化之前，`.cursor/settings.json`、`.cursor/automations/benny/` 以及任何被引用的无密钥配置都必须先提交。除非用户要求，不要提交它们。

这个检查通过后，在线自动化的提示词就可以按稳定的仓库相对路径读取已提交的运行文件。它们不得嵌入插件缓存路径，也不得复制文件内容。

## 2. 调整配置

打开这些复制过来的示例：

- `../../templates/configuration.example.yaml`
- `../reproduce-and-fix-issues/references/feature-map.example.md`

在 `.cursor/automations/benny/` 之外创建用户自己的副本。这些是配置文件，不是包文件。示例位置：

- 项目配置，如 `.cursor/benny/configuration.yaml`
- 项目 feature map，如 `.cursor/benny/feature-map.md`
- 项目 routing map，如 `.cursor/benny/routing.md`
- 用户配置，如 `~/.config/benny/configuration.yaml`
- 用户 feature map，如 `~/.config/benny/feature-map.md`

为自动化可能复现的每一个面向用户的功能填一节 feature map。保持在用户视角。不要把实现细节或当前代码路径冻结在 map 里。

不要编辑复制过来的示例。包刷新在冲突审查后可以更新源管理文件，但绝不能碰用户自己的副本。

当一次全新的自动化 checkout 必须读取它们时，优先用提交到目标仓库的无密钥文件。否则把所需的值转述进在线提示词。只有在内置 `/automate` skill 确认该文件已提交到自动化运行的仓库之后，才引用仓库文件。

对已提交的包文件和配置文件使用稳定的仓库相对路径。绝不要从在线自动化引用插件源目录或插件缓存路径。

## 3. 填必填项

询问或确认：

- 源 Slack 频道 ID
- 可选的运维或状态频道 ID
- 仓库 URL 和默认分支
- 分诊身份或 Slack 用户 ID
- Issue tracker 类型、团队、项目、标签和 intake 状态
- Tracker 适配器 skill 或 MCP 动作
- 可选的 routing map 路径
- 必填的控制 skill 名称
- 必填的面向用户的 feature-map 路径
- 状态 emoji 字符串
- Pull request URL 格式
- 轮询和 effort 预算
- 分诊、复现、代码工作和媒体审查用的模型 slug

只用用户 Cursor 模型选择器或受支持模型列表里显示为可用的模型 slug。不要猜 slug，也不要沿用私有的默认值。

源频道、分诊身份、仓库、tracker 适配器、控制 skill 和 feature map 都必须明确。任何必填值仍不明确，设置就失败。

在保存之前，对最终的自动化名称、描述和提示词 shim 使用 pstack 的 `unslop` skill。

## 4. 检查集成能力

分诊自动化需要：

- 对已配置源 Slack 频道及其 thread 的读权限
- 在该频道里回复 thread 的权限
- 报告包含媒体时，附件元数据和文件下载权限
- 通过已配置 issue-tracker 适配器的搜索、读、创建和更新权限

复现自动化需要：

- 对源 thread 的读权限
- 在源频道里回复 thread 的权限
- 在已配置运维频道里可选的发布和编辑权限
- 仓库读和历史访问权限
- 一个能打开 draft pull request 的 pull request 动作
- 已配置的 control-adapter skill

读和发布优先用已配置的 Cursor Slack 动作。可选的 `BENNY_SLACK_BOT_TOKEN` 可以填补窄缺口，比如编辑一条运维状态消息或下载一个附件。把值存在密钥管理器或环境里，不要存在 YAML 里。

不要使用未文档化的集成端点。

## 5. 准备 routing map

如果用户想要改派或 ping 负责人：

1. 把 `../triage-issue-reports/references/routing.example.md` 复制到 `.cursor/automations/benny/` 之外。
2. 把每个占位符替换为公开的或组织本地的值。
3. 默认关闭负责人 ping。
4. 只允许 ping 已配置的功能负责人或已确认的疑似回归作者。

如果没有配置 routing map，分诊可以给报告分类，但不得猜目的地或负责人。

## 6. 验证 control adapter

读 `../reproduce-and-fix-issues/references/control-adapter.md` 和用户填好的 feature map。

确认被点名的 skill 能：

- 启动目标应用
- 通过真实 UI 导航每一个已映射的功能
- 通过声明的适配器动作操练已映射的状态
- 检查状态而不强行制造结果
- 截图
- 开始和停止录制
- 清理它的进程和临时数据

如果任何能力缺失，让复现自动化保持禁用。它必须 fail closed，而不是声称一次它没做过的复现。

## 7. 准备在线自动化

询问这是首次创建，还是配置已有的自动化。

无论哪条路，都读复制包里的 `../../FOR_AGENTS.md`，作为用户意图的主要来源。用它来理解两个触发器、工具、指令、产出和共享规则。

### 首次创建

一次创建一个自动化。

对每个自动化：

1. 把匹配的复制提示词模板当作次要的内部源材料来读。
2. 把 `FOR_AGENTS.md`、填好的 Benny 配置和模板意图，转成一个完整的自然语言请求。
3. 告诉在线提示词去读并遵循它在 `.cursor/automations/benny/` 下确切的已提交运行文件。
4. 用稳定的仓库相对路径，不要用插件源或缓存路径。不要把运行文件内容复制进在线提示词。
5. 读并遵循内置的 `automate` skill。
6. 让 `automate` 去发现 Slack 频道、仓库和已连接的集成。
7. 让 `automate` 确认复制的包和任何被引用的配置文件已提交到自动化将运行的同一仓库。
8. 让 `automate` 展示它的草稿表、拿到批准、询问就绪情况，并打开 Automations 编辑器。
9. 在开始下一个之前，先完成这个自动化的编辑器交接。

把这份完整的分诊意图交给 `automate`，用配置填好：

- 名称 `benny-triage`。
- 每次运行都读并遵循 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`。
- 在已配置源 Slack 频道里每出现一条新的顶层报告就触发。
- 读触发的 thread，只在它内部回复。
- 使用已配置的 issue-tracker 集成。
- 分类、检查证据、追溯原因、去重，只创建明确的新 bug。
- 以已配置的 `[benny:bug]`、`[benny:performance]` 或 `[benny:other]` 标记和可选的 tracker URL，结束一条仅限 thread 的结论。
- 绝不在源频道发根消息。

分诊的编辑器交接完成后，把这份完整的复现与修复意图交给 `automate`：

- 名称 `benny-reproduce`。
- 每次运行都读并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。
- 在已配置源 Slack 频道里同样的新顶层报告上触发。
- 使用已配置的仓库和默认分支。
- 读源 thread，只在它内部回复。
- 包含 pull request 创建，以及已配置的 tracker、control-adapter 和 feature-map 要求。除非 `automate` 确认同一仓库里有一个合格的已提交文件，否则转述已映射的用户路径和状态。
- 行动前等待一个可信的分诊标记。
- 通过已映射的真实 UI 把确切症状复现两次，并捕获证据。
- 验证已有的修复，而不覆盖它去另写。
- 只在确认复现后尝试一个可选的有界修复，然后在证明和检查通过时打开一个 draft pull request。
- 绝不在源频道发根消息。

不要重复 `automate` 的 Slack、仓库、集成、完整性、认证、草稿审查、批准、就绪和编辑器交接工作。

### 已有自动化

内置的 `automate` skill 只能创建。不要用它去搜索、检查或更新已有的自动化。

完成配置、routing、control-adapter 和 feature-map 的验证。然后给用户这份简洁的编辑器清单。

对已有的分诊自动化，更新：

- 名称和描述
- 直接指令：读 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`
- 新的顶层 Slack 报告触发器和源频道
- Slack thread 读和回复能力
- Issue-tracker 集成
- 转述的分诊指令、仅限 thread 的规则和 Benny 结论标记

对已有的复现自动化，更新：

- 名称和描述
- 直接指令：读 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`
- 匹配的 Slack 触发器和源频道
- 仓库和默认分支
- Slack thread 读和回复能力
- Pull request 动作
- Tracker、control-adapter 和 feature-map 要求
- 转述的等待标记、证据、验证和有界修复指令

请用户直接在各自的 Automations 编辑器里更新每个已有自动化。不要创建替代品或重复项。

### 创建边界

绝不要调用直接的自动化后端服务或后端自动化工具。绝不要用携带草稿字段的浏览器 URL。绝不要构建或打开 Cursor 协议深链接。对新自动化，唯一的完成路径是内置 `automate` skill 经审查的 Automations 编辑器交接。

在编辑器保存后 thread 安全测试通过之前，不要启用任一自动化。

## 8. 测试 thread 安全

用一个测试频道或一条无害的测试报告。

测试前，确认目标仓库的 `.cursor/settings.json`、`.cursor/automations/benny/` 以及每个被引用的无密钥配置文件，都已提交到自动化 checkout 使用的分支上。确认两个在线提示词都指向它们确切的已提交运行文件。任何检查失败就停。告诉用户自动化还不能启用。

验证：

1. 分诊存下根 `thread_ts`，并恰好以一条回复发布结论。
2. 结论包含一个已配置的标记。
3. 复现只接受来自已配置分诊身份的标记。
4. 复现保持同一组不可变的源坐标。
5. 源频道不出现根消息。
6. 被委派的 worker 不能使用任何 Slack 写动作。
7. 坐标缺失、父消息被删或 preflight 失败时，不产生发布，也不产生 tracker issue。

七项检查全部通过后，才启用正常流量。
