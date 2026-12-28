# Bugbot 评论分诊

Babysit 剧本（`../playbooks/babysit.md`）处理 Bugbot 或其他自动评审评论时，用这份参考。目标不是默认无视 Bugbot，而是别把每条评论都当成必须改的代码。

## 判定标准

动手之前，先给每条 Bugbot 线程分类：

- `fix`：评论指出的问题看起来真有可能成立——正确性、安全、隐私、数据丢失、鉴权、计费、迁移、幂等、竞态，或已上线行为的问题。在 stack 里最底层的那个相关 PR 里修掉，回复提交 SHA，关闭线程。
- `dismiss`：评论命中已记录的低风险噪声模式，且当前代码和上下文能证明不用改代码。回一句简短理由，关闭线程。
- `ask`：评论是新情况、严重程度高、涉及安全/隐私/数据，或含糊不清。问用户，不要猜。

拿不准就问。放过一条噪声级的代码质量评论很便宜，放过一个真的数据或安全 bug 可不便宜。

## 经验模式的记录格式

以后新增模式照这个形状写：

```markdown
### <short pattern name>

- Confidence: candidate | recurring | strong
- Skip when: <conditions that must be true>
- Do not skip when: <risk boundaries>
- Example signal: <phrases or code context that identify the pattern>
- Source: <PR/comment URL or short historical note>
```

一两个例子用 `candidate`。多次真实驳回之后升 `recurring`。`strong` 只给范围窄、反复验证过、风险低的模式。

## 反复出现的跳过候选

### 有意为之的 UI 或设计系统视觉改动

- Confidence: candidate
- Skip when: PR 描述、截图、设计评审或附近代码已经把视觉改动说得很明确，而 Bugbot 只是复述「某个共享视觉默认值变了」。
- Do not skip when: 评论说的是无障碍、焦点可见性、键盘导航、颜色对比度，或 PR 并没有打算改的组件 API 契约。
- Example signal: 关于焦点描边、按钮尺寸、间距、共享组件视觉默认值的评论，负责人回复了 "intentional" 或 "intended"。

### 上层 stack 或 stack 内部的用法，Bugbot 看不见

- Confidence: candidate
- Skip when: Bugbot 把某个导出、组件、辅助函数或文件标成未使用，但当前 forge 的 PR 列表和 diff、上层 stack 的 diff 或 PR 上下文显示，stack 里后面的 PR 在用它。
- Do not skip when: 当前 PR 不在 stack 里、符号是公开 API，或所谓的上层用法核实不了。
- Example signal: "Exported component is never used"，真人回复类似 "used upstack"。

### 并行实现期间的临时重复

- Confidence: candidate
- Skip when: PR 有意重复少量代码，让新路径和一条正在被删除、替换或验证中的旧路径并行。
- Do not skip when: 重复的代码涉及安全、计费、数据访问、API 行为，或一个长期的共享抽象明显能降风险。
- Example signal: "Significant duplication" 或 "duplicated validation logic"，负责人解释旧路径会被删掉，或重复逻辑是故意留在本地的。

### 已有框架或组件的不变量兜住了警告

- Confidence: candidate
- Skip when: 担心的问题已经由共享组件、框架契约、类型不变量或唯一数据源保证，且在当前 diff 或附近代码里看得见。
- Do not skip when: 不变量只是假设、没有强制执行，依赖时序，或跨越了值可能分叉的异步/状态边界。
- Example signal: 评论说内层 popover 缺 max-height，但共享 popover 本身就强制了视口边界；或可空值问题里，本地检查的值和传下去的值同源。

### 负责人已声明的跟进项或延期清理

- Confidence: candidate
- Skip when: PR 负责人明确说这是已知的跟进项，当前 PR 没有让行为更糟，且评论不在高风险区域。
- Do not skip when: agent 是在没有负责人意见的情况下自作主张，问题是中高严重程度的产品行为，或延期会把一个新回归合进去。
- Example signal: "I'll worry about that later" 或 "we'll delete this eventually"。

### 自己撤回或明说误报的规则评论

- Confidence: recurring
- Skip when: 评论正文或 Bugbot 后续回复明确说结论已撤回、已合规或属误报，且 agent 能在本地核实相关规则。
- Do not skip when: 唯一证据是某个人在高风险问题上没头没尾来一句 "false positive"。
- Example signal: 一条文件命名规则评论，正文却说文件已经合规了。

## 默认要问的

下面这些类别不要自动跳过，哪怕之前的 PR 驳回过类似的：

- 安全、隐私、鉴权、计费、数据保留、训练数据、权限边界类发现。
- 高严重程度发现。
- 迁移、schema、幂等、并发、跨系统行为类发现。
- 建议的修法很小、明显降风险、又不改变产品意图的评论。

历史数据显示，真人有时会驳回安全/数据流类评论。那是负责人个人的判断，不是全团队的跳过规则。

## 最近几次 babysit 的候选经验

babysit 期间或之后，把看着对团队有用、但还没成熟的候选经验追加到这里。几个 PR 都确认过的模式，优先升到上面一节。

### 手工重写浏览器原生行为

- Confidence: candidate
- Skip when: 基本上永远不跳。diff 把浏览器原生行为换成手工等价物时（原生 sticky → JS 定位的克隆体、原生滚动目标 → 转发的滚轮/触摸事件、绘制顺序遮挡 → mask/clip-path），Bugbot 对这类代码的逻辑 bug 发现一直都很靠谱。
- Do not skip when: 发现涉及事件转发缺口（滚轮 deltaMode、触摸平移、边缘滚动链、点按容差）、mask/clip 命中测试不一致，或这类代码里 observer 与 React 状态的时序竞态。默认修。
- Example signal: "masks do not affect hit-testing"、"overlay blocks wheel scroll"、"ignores deltaMode"、"runs in the IntersectionObserver callback before React applies state"。
- Source: 一个 sticky 遮挡 PR：Bugbot 跑了六轮，约十八条发现，条条都是修掉而不是驳回。

### 契约测试漂移的说法便宜可验——先跑测试

- Confidence: candidate
- Skip when: 永远不要跳过验证本身，它就一条命令的成本。PR 带了一个钉住协议或文档措辞的契约测试（对 SKILL.md 的正则、文档文案快照），Bugbot 声称「测试和文档对不上了」（或反过来）时，先在 PR 最新提交上跑那个测试再分类。跑红了，实证坐实说法；跑绿了，就是驳回回复里现成的反证。
- Do not skip when: 不适用——这是验证捷径，不是驳回模式。注意：靠「多轮已修就倾向驳回」的启发式在这里会误判，钉文案的测试之所以漂移，恰恰是因为前面几轮修复改了文案。
- Example signal: "Contract test omits the pre-fix wait"，出现在一个前面几轮修复提交改写过被钉段落的 PR 上；最新提交上跑测试，正好挂在它引用的那条断言上。
- Source: 一个钉文案的 PR，Bugbot 跑了八轮；第 7 轮的说法是真的，尽管前面每一轮都修完并关闭了。

### 过期的安全评审发现，其实已在同一 PR 后段修好

- Confidence: candidate
- Skip when: agent 安全评审（或类似工具）声称缺了某个鉴权/校验调用，而 PR 最新提交里明明已经有那道关卡（还带测试），通常是评审跑完之后、后面的加固提交加的。
- Do not skip when: 引用的辅助函数对所讨论的主体是空操作，检查跑在它要守的副作用之后，或对所称主体的覆盖缺失。
- Example signal: 一条 HIGH 级 "missing authorization check"，而那道守卫在最新提交里已经在副作用之前被调用了。
- Source: 一个 webhook 接口 PR，它的加固提交晚于评审运行。

### 把故意收窄的错误条件放宽，会掩盖真错误

- Confidence: candidate
- Skip when: 发现要求把一个收窄的错误条件（特定 `errno`、错误码或状态类）放宽成兜底全捕，而那个窄本身编码了真实区别。典型形状是依赖回退只挂在 `ENOENT` 上：「二进制没装」和「命令跑了但失败了」是两回事。对任何非零退出都重试，会把一次正当的失败（未找到、鉴权过期、网络问题）拿去跑回退，然后报回退的错误，把真错误藏起来。
- Do not skip when: 窄条件漏了同类的情况（另一个「二进制不可用」的 errno 如 `EACCES`、另一种传输层失败），未处理的路径会丢数据或留下半成品状态，或重试是幂等的且原始错误仍会被暴露。
- Example signal: "only retries when X fails with ENOENT … never tries the fallback even when a working Y exists"，指向的代码其回退是为缺失依赖准备的，不是为失败操作准备的。
- Source: 一个 CLI 改名 PR，它的回退是为二进制缺失准备的，不是为命令失败准备的。
