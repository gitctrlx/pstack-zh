---
name: create-verification-skill
description: "生成一个项目本地的验证 skill，像用户那样驱动你的 app——任何语言、框架或平台。用于 /create-verification-skill、「给这个仓库做一个 control skill」，或当项目没有脚本化方式证明 UI/CLI/服务行为时。"
disable-model-invocation: true
---

# 创建一个验证 skill

每个严肃项目都需要一种脚本化方式来驱动真实 app 并证明行为：启动它，像用户那样操作一个功能，并捕获证据。本 skill 把它生成为一个为仓库量身定做的项目本地 skill（`.cursor/skills/verify-<app>/`）。你写生成器的输出是给下一个 agent 的，不是给人的：它会被一个从未见过这个 app 的 agent 在任务中途冷读。

## 1. 采访仓库，而不是用户

从代码库回答这些，只问用户你观察不到的：

- **界面（Surface）：** 用户实际触摸什么？Web UI、CLI/TUI、桌面 app、API、移动 app、库？一个仓库可以有好几个；选主要的，并记下其余的。
- **运行（Run）：** app 在本地如何启动？优先仓库自己记录的 dev 命令（package 脚本、Makefile、README 快速开始）。记下端口、环境变量、种子数据、auth。
- **驱动（Drive）：** agent 如何以编程方式与它交互？先用现有 harness——Playwright/Cypress spec、expect 脚本、PTY helper、可 curl 的端点、调试端口。只有然后才选通用配方：web 和 Electron 用浏览器/CDP，CLI/TUI 用 tmux/PTY harness，服务用纯 HTTP。
- **观察（Observe）：** 能捕获什么证据？截图、终端记录、响应体、日志、退出码、DB 状态。
- **隔离（Isolate）：** 两个实例能并排运行吗（端口、数据目录、profile）？如果不能，在生成的 skill 里说明：拒绝双重驱动一个共享实例，胜过弄坏用户的会话。

如果 checkout 原样不能构建或启动，先修好那个（或精确报告）再生成；对着坏基底写的 skill 教的是错步骤。当一个无关的缺失资产阻塞启动时（API 从不服务的静态目录、示例配置），生成的 skill 可以创建它，明确标记为验证脚手架，并在清理时移除。

## 2. 生成 skill

写 `.cursor/skills/verify-<app>/SKILL.md`，带 YAML frontmatter（`name: verify-<app>` 和一个说出 app、界面以及何时该用它的 `description`——没有 frontmatter，skill 永不注册）和这些章节，每章都 grounded 在采访实际发现的东西上（不留占位符）：

- **Launch（启动）：** 为验证启动 app 的确切命令，以及如何判断它就绪（一行日志、一个提示符）。Launch 必须从空数据目录到达可用状态，包括任何迁移和种子数据。就绪意味着可用，不只是有个进程在应答。数据库健康检查可以在其初始化脚本还在运行时通过。包括拆除。对短命的 CLI 或 TUI，没有要保活的服务器：launch 意味着构建二进制（或安装依赖）一次，然后在各自隔离的 PTY 或 tmux 会话中启动每次驱动。
- **Doctor（诊断）：** 一个只读检查，回答「这个实例值得驱动吗？」——进程起来了、版本/构建正确、端口归我们所有、auth 有效。每当有什么看起来不对时，agent 先跑这个。
- **Drive（驱动）：** 带这个仓库真实选择器/命令的 harness 配方，不是例子。优先稳定句柄（ARIA 标签、data 属性、提示符字符串、路由路径），而不是坐标和 tab 顺序。
- **Evidence（证据）：** 为一个证明捕获什么、它去哪。陈述证明标准：走真实用户路径，而不是内部 setter 或仅测试端点；捕获动作和结果状态，不只是最终屏幕；在可见内容之外验证副作用（写了的文件、插入的行、发出的消息）；mock 只用在生产边界已经隔离外部系统的地方。当安全路径是 dry-run 或测试模式时，通过观察（文件、网络、git refs）验证它实际跳过了什么，而不是信任它的名字：有些 dry-run 仍触碰网络或打开浏览器。
- **Cleanup（清理）：** 如何拆除本次运行创建的实例。永不按进程名杀；杀你启动的。清理移除实例和草稿状态，永不移除证据：证明产物在拆除后存活，位于 skill 指明的位置。
- **Helpers（辅助脚本）：** skill 附带的任何脚本都是可执行的，且其调用在 skill 正文里展示。读者必须逆向工程的 helper 不是 helper。

## 3. 播种功能地图

创建 `.cursor/skills/verify-<app>/features/README.md`，外加你能识别的每个面向用户功能一个文件（先瞄准前 3-5 个，从路由、命令、菜单或文档来）。遵循 [`references/feature-map-example/`](references/feature-map-example/) 中的形状，带一个 README 索引和每个功能一个文件。每个文件从用户的角度回答：功能是什么、如何到达它、如何用 harness 驱动它，以及什么可观察的终态证明它能行。四个 H2 是 `Sub-features`、`How to get to it (user POV)`、`Driving it with <harness>` 和 `Gotchas`。如果种子数据缺少一段旅程需要的前提条件，该旅程报告失败，原因进该功能的 `Gotchas`。永不弱化旅程来让它通过。地图是仓库维护着的验证来源；当地图列了其他入口时，一个只驱动方便入口的证明是不完整的。

## 4. 在交付生成的 skill 之前证明它

把它的指令端到端跑一次：launch、doctor、驱动一个已映射的功能（一个就够；地图的存在是为了让后续运行能覆盖其余的）、捕获证据、清理。清理后，确认证据仍存在于指明的位置——吃掉证明的清理在这一步失败。修失败的，并在每次失败迭代后也运行生成的清理，这样坏尝试不会滞留进程和端口。一个从未被执行过的生成 skill 是草稿，不是交付物。如果你是在真实目标的替身中证明它的（容器代替全新 VM、本地栈代替远程栈），列出替身做了而目标不会做的每个 setup 步骤。那些步骤在真实目标上的一次运行覆盖它们之前保持未验证。

## 5. 提供维护循环

把用户指向 `/maintain-verification-skill`，以便在 app 变化时保持地图诚实。只在他们问时才建议节奏。
