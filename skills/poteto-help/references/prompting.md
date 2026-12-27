# 如何措辞提示词

一个提示词陈述意图和完成的检查。剧本提供步骤，所以几句平实的话胜过一份规格。

## 放进去

- 目标。说什么出了问题，或用户想要什么。
- 完成的检查。它能通过或失败。「让它更好」和一个时长不是检查。
- 要展示的证明。要求真实的命令输出、流程的视频、存储的值，或一个前后对比的数字。
- 用户已经知道的。一个症状、一个复现步骤、一段日志或一个链接，能省下 agent 一次搜索。
- 真实的约束。「repro first」、「don't change any code yet」、「zero behavior change」和「let me review before proceeding」每一个都会改变 agent 的做法。

## 留在外面

- 怎么做。说要达成什么，给 agent 留出找到更好方法的空间。
- 一份 skill 或步骤清单。手写的顺序会丢掉或重排剧本保留的步骤。只在要推翻一个选择时才点名一个 skill。
- 用户对原因的理论，直到 agent 复述了问题。一个陈述出来的猜测会收窄搜索。

## 先加载上下文

- 对于一份嘈杂的报告，让 agent 在做任何其他事之前，先用自己的话、用平实的英文复述底层问题。误读会在任何代码存在之前显现。
- 在一个新的聊天里，`/recall` 这个话题上的先前工作。旧聊天握有新 agent 缺乏的上下文。
- 在改动不熟悉的代码之前，让 `/how` 讲机制、`/why` 讲原因。一个没有追踪出模型的 agent 会在第一个看似合理的地方修症状。
- 让 `/teach` 为一个选择陈述理由，比如「convince me it fixes the cause and not the symptom」。一个论证比一份摘要更容易检查。

## 先设计，后计划

- 永不接受第一个设计。要求几个选项的原型，UI 要有截图或视频，然后从证据中挑选。
- 让原型回答开放的问题。不要对抗式地审查一个抽象计划，因为审查者会发明从不发生的风险。
- 对于一个共享包或 API，先要求 README 或教程，然后反推到代码。文档成为 agent 对照自查的目标。
- 只在设计定下来之后才要求计划。计划的每一步都以一个检查结束。

## 简短跟进

- 一旦聊天里已经握有任务，「do it」、「continue」和「keep going until done」就是完整的提示词。
- 当主题改变时，以「new task」开头。否则模式会把这条消息当作下一步。

## 离开之前

- 说「im going to bed」或「im stepping away」，这样 agent 就不再提问。
- 把完成写成每次迭代都能运行的检查，并把那个谓词给 `/loop`。
- 要求一个从命名基线切出的新 worktree。
- 预先回答 agent 会停下来问的，比如「don't ask me before committing」。
- 要求一份决策日志以便日后审计。
- 给一个出口：「if you're truly stuck after a few hours, stop and write up why」。

## 一行话纠偏

- 复述目标：「i said the goal is to repro. i did not ask for a fix yet.」
- 点名原则：「apply prove it works. show me the real output, not the build log.」
- 原则名管用，是因为 agent 已经读过那条规则。它的回复会点名那条规则改变了哪个决定。
