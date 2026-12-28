# benny 自动化意图

## 我想自动化什么

我要两个 cursor automation，在同一个 slack issue 频道里配合干活。

### automation 1：分诊 issue 报告

- 触发：有人在我配置的源 slack 频道发新的顶层报告时，这个 automation 就从那条报告启动，并记住它原始的线程坐标。
- 行为：读线程和附件，把报告分成 bug 或性能问题、功能请求、提问或反馈、转派这几类；路由之前先追踪大概归哪一层管。
- tracker：在我配置的 tracker 里查重；确信是重复的，就更新那条已有的；只有明确是全新的 bug，才建 ticket。
- 工具：slack 线程的读和回复权限、我配置的 tracker 集成、我可选的路由表。
- 结果：源线程里只回一条，带一句简短结论和 `[benny:bug]`、`[benny:performance]` 或 `[benny:other]` 标记。bug 或 performance 标记后面可以带 tracker url。
- 边界：这个 automation 永远不许在源频道发根消息。

### automation 2：复现并修复确认的 bug

- 触发：从同一条新的顶层报告启动，或者用设置时选的另一个受支持的触发方式；然后在原线程里等可信的分诊标记出现。
- 关卡：已经有人明确接手修复，就停。如果已有 pull request 或已合并的提交可能已经修好了，我要的是验证，不是再来一个打架的改动。
- 行为：用我配置的 control 适配器和功能地图，在真实 ui 上把确切症状复现两遍，截好图、录好视频，再做一次只读的状态交叉核对。
- 修复：已有的 pull request 只验证，不许在上面另写。复现确认之后，可以尝试一次有边界的根因修复；测试便宜时用 tdd；把影响半径冒烟一遍；只有修复前后的证据都过关，才开 draft pull request。
- 工具：slack 线程的读和回复权限、仓库和历史记录的访问、开 draft pull request、我配置的 tracker、我的 control 适配器。
- 结果：源线程（或可选的运营线程）里有证据和验证结果，外加一个可选的 draft pull request。更新要简洁。
- 边界：这个 automation 永远不许在源频道发根消息。

### 共同规则

- 源频道和根线程坐标，整轮运行都不许变。
- 工具类和调试类 bot 只当证据看，不算委派，也不算有人接手修复。
- 子 agent 可以帮忙，但不许往 slack 发消息，也不许拿到 slack 凭证。
- 整个包提交到目标仓库的 `.cursor/automations/benny/`。里面的 `SKILL.md` 是直接给 automation 的指令，不是注册过的插件 skill。
- pstack 只通过目标仓库里提交的 `.cursor/settings.json` 启用，用途限于共享依赖，比如 `why`、`tdd`、`unslop` 和必需的原则 skill。
- 每个在线 automation 的提示词直接读它提交在仓库里的操作文件。我不要插件缓存路径、不要复制粘贴的摘录、不要靠斜杠 skill 发现。
- 我自己的配置、功能地图、路由表和密钥都放在 `.cursor/automations/benny/` 外面，这样刷新这个包时覆盖不到它们。
- 频道坐标、tracker 访问、control 适配器、功能地图，只要缺了或拿不准，两个 automation 都要 fail closed（宁可停下，也不带病运行）。
- 只要 draft pull request。不许合并，不许部署。

### 我的配置

- 源 slack 频道：`<channel>`
- 可选的运营频道：`<channel or none>`
- 仓库和默认分支：`<repo>`、`<branch>`
- tracker：`<type, team, project, labels, intake status>`
- 路由表：`<path or none>`
- 分诊身份：`<slack identity>`
- control skill：`<configured skill or adapter>`
- 功能地图：`<committed same-repo path outside the copied pack, or behavior to paraphrase>`
- 模型：`<triage, reproduce, code, media review>`
- 状态 emoji 字符串：`<seen, reproducing, reproduced, blocked, fixing, failed, pull request opened>`
- 预算：`<polling, verdict wait, follow-up, repro, rejection, fix>`
- 可选的 bot token 能力：`<none, file download, or editable operations status>`

从 [`configuration.example.yaml`](./templates/configuration.example.yaml) 和 [`feature-map.example.md`](./skills/reproduce-and-fix-issues/references/feature-map.example.md) 起步。把它们复制到这个包外面再填，比如 `.cursor/benny/` 下面。密钥值放在密钥管理器或环境变量里。

## 给 agent 的话

用户把 cursor 指向这个文件，就进入了设置流程。不要去找、也不要调用什么自动发现的 benny 斜杠 skill。

1. 先问 automation 要跑在哪个仓库。
2. 把这个 `FOR_AGENTS.md` 所在的目录当作源包。
3. 把整个源包合并进 `<target-repository>/.cursor/automations/benny/`。
4. 目标处独有的文件全部保留。不要删无关文件，不要覆盖用户自己的配置、功能地图和路由表。
5. 源包管理路径上已有文件且内容不同时，看 diff，合并着改，不要丢掉本地修改。归属说不清，就停下来先问，再决定换不换。
6. 确认复制过去的 `FOR_AGENTS.md` 和 `skills/setup-benny/SKILL.md` 在目标仓库里存在。
7. 直接从目标仓库读 `.cursor/automations/benny/skills/setup-benny/SKILL.md` 并照着做。

把下面这一项合并进目标仓库的 `.cursor/settings.json`：

```json
{
	"plugins": {
		"pstack": { "enabled": true }
	}
}
```

无关的设置和插件全部保留。现有文件用的是 jsonc 时，注释和合法的 jsonc 语法也要保留。

验证要由一个以目标仓库为根的新 agent 来做。确认 pstack 的 `why`、`tdd`、`unslop` 和 benny 用到的原则 skill 能在项目范围内解析出来。当前会话加载的、或用户级安装的 skill，不算数。

项目级插件用不了，或者任何共享依赖解析不出来，就停下来说明哪里失败了。不要把 `.cursor/automations/benny/skills/` 加进插件清单，也不要指望它的文件出现在斜杠 skill 列表里。

告诉我：启用任何一个 automation 之前，`.cursor/settings.json`、`.cursor/automations/benny/` 和所有被引用的无密钥配置都必须先提交。我没明确开口之前，不要创建或更新 automation。

首次创建时，内置的 `/automate` 用两次：分诊一次，复现加修复一次。第一个 automation 的草稿审查、批准、就绪检查和 Automations 编辑器交接全部走完，再开始第二个。

把这份意图和填好的配置，改写进每个草稿。分诊提示词必须读并遵循 `.cursor/automations/benny/skills/triage-issue-reports/SKILL.md`；复现提示词必须读并遵循 `.cursor/automations/benny/skills/reproduce-and-fix-issues/SKILL.md`。只有 `/automate` 确认这些文件已经提交在 automation 要运行的仓库里之后，才能用这些仓库相对路径。

已有的 automation，不要用 `/automate` 去查看或更新。先验证配置，再用复制过去的设置文件里那份简洁的字段清单，让我直接在各自的编辑器里改。不要建重复的。
