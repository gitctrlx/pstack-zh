---
name: setup-benny
description: 配置 Benny，准备它的 triage 与复现两条 automation。安装 Benny，或改它的 Slack、tracker、仓库、路由、control、模型、预算设置时用。
disable-model-invocation: true
---

# 安装 Benny

Benny 以待命状态的 automation 包形式随 pstack 分发。插件清单只暴露 pstack 的常规 skill 根目录；这个文件和另外两个操作文件都不是斜杠 skill。

用户进入安装的方式，是让 Cursor 读这个包的 `FOR_AGENTS.md`。引导流程先把整个包拷进目标仓库，再直接读 `.cursor/automations/benny/skills/setup-benny/SKILL.md` 这个文件。

Benny 需要外部配置，外加两条真正跑起来的 Cursor automation。

用户没有明确要求之前，不要创建或更新任何 automation。secret 的值绝不要写进插件文件、提示词或提交进仓库的配置。

## 1. 拷贝这个包，启用共享的 pstack skill

这一步要在问 Benny 配置之前做，也要在调用内置 `/automate` skill 之前做。

先问 automation 跑在哪个仓库。源包就是 `FOR_AGENTS.md` 所在的目录，目标位置是 `<target-repository>/.cursor/automations/benny/`。

把整个源包合并进目标位置：

1. 目标位置不存在就创建。
2. 每个源文件拷到相同的相对路径。
3. 保留目标位置独有的文件。安装或刷新时绝不删无关文件。
4. 用户自己的配置、feature map、routing map 放在目标位置之外，绝不覆盖。
5. 已有的、由源包管理的文件内容不同时，看 diff，合并时不要丢本地改动。归属说不清，就停下来问，问清了再替换。
6. 确认目标位置里有 `FOR_AGENTS.md`、这个安装文件、两个操作文件、它们的 references 和模板。

如果这个文件本来就是从目标位置读的，就当拷贝已完成，继续之前把同样的核查跑一遍。

把 pstack 加进目标仓库的 `.cursor/settings.json`。文件或 `.cursor` 目录不存在就创建。

把这一项合并进已有的 JSON 或 JSONC：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

无关的顶层设置和其他插件条目全部保留。`plugins.pstack` 已存在时，只改它的 `enabled` 值。文件用的是 JSONC，就保留注释和合法的 JSONC 语法。改完校验一遍文件。

重新加载目标项目，或在那里新开一个 agent。确认这些共享的 pstack skill 能从项目作用域解析到：

- `why`
- `tdd`
- `unslop`
- `principle-separate-before-serializing-shared-state`
- `principle-minimize-reader-load`
- `principle-guard-the-context-window`
- `principle-sequence-verifiable-units`
- `principle-fix-root-causes`
- `principle-prove-it-works`

当前会话或用户作用域插件里加载到的 skill 不算数。检查必须证明：目标仓库里新开的 agent，能通过项目设置拿到 pstack。

项目作用域的插件安装不可用，或任何一个共享依赖解析不到，就停下来说明失败原因。

Benny 的文件直接从 `.cursor/automations/benny/` 读。不要把这个目录加进插件清单，也别指望它的 `SKILL.md` 出现在斜杠 skill 列表里。

告诉用户：启用任何一条 automation 之前，`.cursor/settings.json`、`.cursor/automations/benny/` 以及所有被引用的无 secret 配置都必须先提交。用户没要求，就不要替他提交。

这项检查通过后，线上 automation 的提示词就可以按稳定的仓库相对路径读已提交的操作文件。它们不得内嵌插件缓存路径，也不得把文件内容抄进去。

## 2. 改配置

打开拷过来的这两个示例：

- `../../templates/configuration.example.yaml`
- `../reproduce-and-fix-issues/references/feature-map.example.md`

在 `.cursor/automations/benny/` 之外创建用户自己的副本。这些是配置文件，不是包文件。位置示例：

- 项目配置，如 `.cursor/benny/configuration.yaml`
- 项目 feature map，如 `.cursor/benny/feature-map.md`
- 项目 routing map，如 `.cursor/benny/routing.md`
- 用户配置，如 `~/.config/benny/configuration.yaml`
- 用户 feature map，如 `~/.config/benny/feature-map.md`

automation 可能复现的每个面向用户的功能，都在 feature map 里写一节。站在用户视角写，不要把实现细节或当前代码路径冻进 map 里。

不要改拷过来的示例。刷新包时，经冲突审查后可以更新源包管理的文件，但绝不能碰用户自己的副本。

新开的 automation checkout 必须能读到时，优先用目标仓库里已提交、无 secret 的文件。否则把需要的值转述进线上提示词。只有内置 `/automate` skill 确认该文件已提交到 automation 运行的那个仓库后，才引用仓库文件。

已提交的包文件和配置文件用稳定的仓库相对路径。线上 automation 绝不要引用插件源目录或插件缓存路径。

## 3. 填必填项

询问或确认：

- 源 Slack 频道 ID
- 可选的运维或状态频道 ID
- 仓库 URL 和默认分支
- triage 身份或 Slack 用户 ID
- issue tracker 的类型、团队、项目、标签和受理状态
- tracker adapter skill 或 MCP 动作
- 可选的 routing map 路径
- 必需的 control skill 名
- 必需的、面向用户的 feature-map 路径
- 状态 emoji 字符串
- Pull request URL 格式
- 轮询与投入预算
- triage、复现、写代码、媒体审查各自的模型 slug

模型 slug 只用用户 Cursor 模型选择器或支持列表里显示可用的。不要猜 slug，也不要沿用私有的默认值。

源频道、triage 身份、仓库、tracker adapter、control skill、feature map 都必须明确。任何必填值含糊不清，安装就判定失败。

automation 的最终名称、描述和提示词垫片，保存前用 pstack 的 `unslop` skill 过一遍。

## 4. 检查集成能力

triage automation 需要：

- 读配置好的源 Slack 频道及其 thread 的权限
- 在该频道里回复 thread 的权限
- 报告带媒体时，读附件元数据和下载文件的权限
- 通过配置好的 issue-tracker adapter 搜索、读取、创建、更新的权限

复现 automation 需要：

- 读源 thread 的权限
- 在源频道回复 thread 的权限
- 可选：在配置好的运维频道发帖和编辑的权限
- 读仓库和历史的权限
- 能开 draft pull request 的 PR 动作
- 配置好的 control-adapter skill

读和发优先用配置好的 Cursor Slack 动作。可选的 `BENNY_SLACK_BOT_TOKEN` 可以补一小块缺口，比如编辑一条运维状态消息或下载附件。值存进 secret manager 或环境变量，不要写进 YAML。

不要用未公开的集成接口。

## 5. 准备 routing map

用户想要转派或 @ 负责人的话：

1. 把 `../triage-issue-reports/references/routing.example.md` 拷到 `.cursor/automations/benny/` 之外。
2. 每个占位符都换成公开的或组织内部的值。
3. @ 负责人默认关闭。
4. 只有配置好的功能负责人，或已确认的疑似回归作者，才允许 @。

没配置 routing map 时，triage 可以给报告分类，但不得猜去向或负责人。

## 6. 验证 control adapter

读 `../reproduce-and-fix-issues/references/control-adapter.md` 和用户填好的 feature map。

确认点名的 skill 能：

- 把目标应用拉起来
- 通过真实 UI 走遍 map 里的每个功能
- 通过声明的 adapter 动作演练 map 里的状态
- 不造假地检查状态
- 截图
- 开始和停止录制
- 清理自己的进程和临时数据

缺任何一项，复现 automation 就保持禁用。它必须 fail closed（失败即关闭），不能声称复现了其实没复现的东西。

## 7. 准备线上 automation

先问：这是首次创建，还是配置已有的 automation。

两条路都以拷过来的包里的 `../../FOR_AGENTS.md` 为用户意图的主要来源。用它理解两个触发器、工具、指令、产出和共享规则。

### 首次创建

一次只建一条 automation。

每条 automation：

1. 读对应的、拷过来的提示词模板，作为次要的内部源材料。
2. 把 `FOR_AGENTS.md`、填好的 Benny 配置和模板意图，变成一份完整的自然语言请求。
3. 让线上提示词去读并遵循 `.cursor/automations/benny/` 下确切的、已提交的操作文件。
4. 用稳定的仓库相对路径，不用插件源路径或缓存路径。不要把操作文件内容抄进线上提示词。
5. 读并遵循内置 `automate` skill。
6. 让 `automate` 去发现 Slack 频道、仓库和已连接的集成。
7. 让 `automate` 确认：拷过来的包和所有被引用的配置文件，都已提交到 automation 将要运行的同一个仓库。
8. 让 `automate` 展示草稿表、取得批准、询问就绪情况、打开 Automations 编辑器。
9. 这条 automation 的编辑器交接完成，再开始下一条。

把这份完整的 triage 意图交给 `automate`，按配置填好：

- 名字 `benny-triage`。
- 每次运行都读并遵循 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`。
- 配置好的源 Slack 频道里每出现一条新的顶层报告就触发。
- 读触发它的 thread，只在 thread 里回复。
- 用配置好的 issue-tracker 集成。
- 分类、查证据、追原因、去重，只为确凿的新 bug 建单。
- 用一条只发在 thread 里的结论收尾，带配置好的 `[benny:bug]`、`[benny:performance]` 或 `[benny:other]` 标记，可选附 tracker URL。
- 绝不在源频道发根消息。

triage 的编辑器交接完成后，再把这份完整的复现与修复意图交给 `automate`：

- 名字 `benny-reproduce`。
- 每次运行都读并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。
- 同样在配置好的源 Slack 频道里、新的顶层报告上触发。
- 用配置好的仓库和默认分支。
- 读源 thread，只在 thread 里回复。
- 包含开 PR 的能力，以及配置好的 tracker、control-adapter、feature-map 要求。map 里的用户路径和状态用转述，除非 `automate` 确认同一仓库里有合格的已提交文件。
- 等可信的 triage 标记出现再动手。
- 通过 map 里的真实 UI 把确切症状复现两次，并留证据。
- 已有修复只核查，不覆盖重写。
- 确认复现后才尝试可选的、有界的修复；证据和检查都过关，再开 draft pull request。
- 绝不在源频道发根消息。

不要重复 `automate` 在 Slack、仓库、集成、完整性、认证、草稿审查、批准、就绪、编辑器交接上的工作。

### 已有 automation

内置 `automate` skill 只能创建。不要用它搜索、查看或更新已有的 automation。

把配置、routing、control-adapter、feature-map 的校验做完，然后给用户这份简短的编辑器清单。

已有的 triage automation，更新：

- 名字和描述
- 直接指令：读 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`
- 新顶层 Slack 报告的触发器和源频道
- Slack thread 读取与回复能力
- issue-tracker 集成
- 转述后的 triage 指令、只回 thread 的规则、Benny 结论标记

已有的复现 automation，更新：

- 名字和描述
- 直接指令：读 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`
- 匹配的 Slack 触发器和源频道
- 仓库和默认分支
- Slack thread 读取与回复能力
- Pull request 动作
- tracker、control-adapter、feature-map 要求
- 转述后的等标记、证据、验证、有界修复指令

请用户直接在各自的 Automations 编辑器里更新。不要新建替代品或重复品。

### 创建边界

绝不要调用直接的 automation 后端服务或后端 automation 工具。绝不要用带草稿字段的浏览器 URL。绝不要构造或打开 Cursor 协议深链。新建 automation 唯一的收尾路径，是内置 `automate` skill 审查过的 Automations 编辑器交接。

编辑器保存后、thread 安全测试通过之前，不要启用任何一条 automation。

## 8. 测 thread 安全

用测试频道，或一份无害的测试报告。

测试之前确认：目标仓库的 `.cursor/settings.json`、`.cursor/automations/benny/`、以及每个被引用的无 secret 配置文件，都已提交到 automation checkout 用的分支上。确认两条线上提示词都指向各自确切的、已提交的操作文件。任何一项不满足就停，告诉用户 automation 还不能启用。

验证：

1. triage 存下根 `thread_ts`，只以回复形式发一条结论。
2. 结论里带一个配置好的标记。
3. 复现只接受来自配置好的 triage 身份的标记。
4. 复现保持同一组不可变的源坐标。
5. 源频道里不出现根消息。
6. 被委派的 worker 用不了任何 Slack 写入动作。
7. 坐标缺失、父消息被删、或预检失败时，不发帖、不建 tracker 单。

七项全过，才放行正常流量。
