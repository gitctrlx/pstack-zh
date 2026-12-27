# Bugbot 分诊

当 Babysit 剧本（`../playbooks/babysit.md`）处理 Bugbot 或评审自动化评论时，用这份参考。目标不是默认忽略 Bugbot。目标是停止把每条评论都当作必须做的代码改动。

## 决策量规

行动前先给每个 Bugbot 线程分类：

- `fix`：评论指出了一个 plausible 的正确性、安全、隐私、数据丢失、auth、计费、迁移、幂等性、竞态或已交付行为问题。在最低的所属 PR 里修它，然后回复提交 SHA 并 resolve 该线程。
- `dismiss`：评论匹配一个有记录的低风险噪声模式，且当前代码/上下文证明这个担忧不需要代码改动。回复一个简短理由并 resolve 该线程。
- `ask`：评论是新颖的、高严重度的、安全/隐私/数据相关的，或含糊的。问用户，而不是猜。

拿不准时，问。跳过一条噪声代码质量评论很便宜；跳过一个真实的数据或安全 bug 不是。

## 已学模式格式

未来的模式按这个形状添加：

```markdown
### <short pattern name>

- Confidence: candidate | recurring | strong
- Skip when: <conditions that must be true>
- Do not skip when: <risk boundaries>
- Example signal: <phrases or code context that identify the pattern>
- Source: <PR/comment URL or short historical note>
```

一两个例子用 `candidate`。多次真实 dismiss 之后用 `recurring`。只有当模式狭窄、被反复验证且低风险时才用 `strong`。

## 反复出现的跳过候选

### 有意的 UI 或设计系统视觉改动

- 置信度：candidate
- 何时跳过：PR 描述、截图、设计评审或附近代码让视觉改动变得明确，且 Bugbot 评论只是重述某个共享视觉默认值变了。
- 何时不跳过：评论指向无障碍、焦点可见性、键盘导航、颜色对比度，或 PR 并未有意改变的组件 API 契约。
- 示例信号：关于焦点描边、按钮尺寸、间距或共享组件视觉默认值的评论，而 owner 回复「intentional」或「intended」。

### Bugbot 看不见的 upstack 或 stack 局部用法

- 置信度：candidate
- 何时跳过：Bugbot 把某个导出、组件、helper 或文件标记为未使用，而当前 forge 的 PR 列表和 diff、upper-stack diff 或 PR 上下文显示它被 stack 中靠后的 PR 使用。
- 何时不跳过：当前 PR 不属于某个 stack，该符号是公开 API，或所谓的 upstack 用法无法验证。
- 示例信号：「Exported component is never used」，附带真人回复如「used upstack」。

### 并行实现期间的临时重复

- 置信度：candidate
- 何时跳过：PR 有意重复少量代码，以让一条新路径与正在被删除、替换或验证的旧路径并行。
- 何时不跳过：重复的代码改变了安全、计费、数据访问、API 行为，或一个长-lived 的共享抽象明显能降低风险。
- 示例信号：「Significant duplication」或「duplicated validation logic」，而 owner 解释旧路径将被删除，或重复逻辑是有意局部的。

### 现有框架或组件不变量已覆盖该警告

- 置信度：candidate
- 何时跳过：该担忧已被当前 diff 或附近代码中可见的共享组件、框架契约、类型不变量或单一事实来源所保证。
- 何时不跳过：不变量是假设的而非强制的，依赖时序，或跨越值可能分叉的 async/state 边界。
- 示例信号：关于内层 popover 缺少 max-height 的评论，而共享 popover 强制了视口边界；或可空值评论，而本地已检查的值与传入的值共享同一来源。

### Owner 声明的跟进或推迟清理

- 置信度：candidate
- 何时跳过：PR owner 明确说该问题是已知的跟进项，当前 PR 没有让行为变差，且评论不在高风险区域。
- 何时不跳过：agent 在没有 owner 输入的情况下行动，该问题是中/高严重度的产品行为，或推迟会合入一个新的回归。
- 示例信号：「I'll worry about that later」或「we'll delete this eventually」。

### 自行撤回或明确误报的规则评论

- 置信度：recurring
- 何时跳过：评论正文或后续 Bugbot 回复明确说该发现已撤回、合规或是误报，且 agent 能在本地验证相关规则。
- 何时不跳过：唯一证据是真人在高风险问题上说「false positive」而没有解释。
- 示例信号：一条文件命名规则评论，其正文说该文件已经合规。

## 默认询问

不要自动跳过这些类别，即使之前的 PR dismiss 过类似的东西：

- 安全、隐私、auth、计费、数据保留、训练数据和权限边界发现。
- 高严重度发现。
- 迁移、schema、幂等性、并发和跨系统行为发现。
- 建议的修复很小、明显降低风险且不改变产品意图的评论。

历史数据显示真人有时会 dismiss 安全/数据流评论。把那些当作 owner 的判断，而不是团队范围的跳过规则。

## 近期 babysit 的候选经验

当新的候选经验在 babysitting 期间或之后看起来对团队有用但尚未成熟时，追加到这里。一旦多个 PR 确认了该模式，优先把它提升到上面一节。

### 手工重新实现原生浏览器行为

- 置信度：candidate
- 何时跳过：实际上永不。当一个 diff 用手工等价物替换原生浏览器行为时（原生 sticky → JS 定位的克隆、原生滚动定位 → 转发的 wheel/touch 事件、paint-order 遮挡 → masks/clip-path），Bugbot 对那份代码的逻辑 bug 发现一直是站得住的。
- 何时不跳过：发现涉及事件转发缺口（wheel deltaMode、touch 平移、边缘滚动链、tap slop）、mask/clip 命中测试分歧，或这类代码中的 observer 与 React state 时序竞态。默认 fix。
- 示例信号：「masks do not affect hit-testing」、「overlay blocks wheel scroll」、「ignores deltaMode」、「runs in the IntersectionObserver callback before React applies state」。
- 来源：一个 sticky 遮挡 PR：六轮 Bugbot，约十八个发现，每一个都是修掉而不是 dismiss。

### 契约测试漂移主张很容易验证——先跑测试

- 置信度：candidate
- 何时跳过：永不跳过验证本身；它只花一条命令。当一个 PR 交付了一个钉住协议或文档文字的契约测试（对 SKILL.md 的正则、文档措辞的快照），而 Bugbot 主张「测试不再匹配文档」（或反之）时，在分类之前先在 PR tip 上跑那个测试。跑红了就实证确认了主张；跑绿了就是 dismiss 回复的具体反证。
- 何时不跳过：不适用——这是一个验证捷径，不是一个 dismiss 模式。注意，重复轮次的 lean-dismiss 启发式在这里会误判：钉住文字的测试恰恰因为早先的修复轮次编辑了文字而漂移。
- 示例信号：「Contract test omits the pre-fix wait」，出自一个早先修复提交重写了被钉住段落的 PR；tip 上的测试运行恰好在被引用的断言上失败。
- 来源：一个钉住文字的 PR，八轮 Bugbot；主张在第 7 轮是真的，尽管之前每一轮都被修复并 resolve。

### 同一 PR 后来已修复的过期安全评审发现

- 置信度：candidate
- 何时跳过：一次 agent 安全评审（或类似）主张缺少 authz/validation 调用，而当前 PR tip 清楚地包含了那个确切的关卡（带测试），通常是在评审运行之后的一个加固提交里加上的。
- 何时不跳过：被引用的 helper 对所讨论的主体是 no-op，检查在它守卫的副作用之后运行，或缺少对所主张主体的覆盖。
- 示例信号：一个 HIGH「missing authorization check」发现，而确切的守卫已经在 tip 上副作用之前被调用。
- 来源：一个 webhook 端点 PR，其加固提交晚于评审运行。

### 拓宽一个刻意狭窄的错误条件会掩盖真正的错误

- 置信度：candidate
- 何时跳过：发现要求把一个狭窄的错误条件（特定的 `errno`、错误码或状态类）拓宽成 catch-all，而那种狭窄编码了一个真实的区别。典型形状是以 `ENOENT` 为关卡的依赖回退：「二进制未安装」与「命令运行了但失败」是不同的情形。在任何非零退出时重试，会对着回退重跑一个合法的失败（未找到、auth 过期、网络），然后报告回退的错误，藏起真正的那个。
- 何时不跳过：狭窄条件漏掉了同一类别的情形（另一个「二进制不可用」的 errno 如 `EACCES`、另一个传输层失败），未处理路径会丢失数据或留下部分状态，或重试是幂等的且原始错误仍被呈现。
- 示例信号：「only retries when X fails with ENOENT … never tries the fallback even when a working Y exists」，指向其回退是为缺失依赖而非失败操作存在的代码。
- 来源：一个 CLI 重命名 PR，其回退是为缺失二进制而非失败命令存在的。
