# 提示词怎么写

提示词只需说清两件事：意图，以及怎么算做完。步骤由剧本提供，所以几句大白话胜过一份规格书。

## 该写进去的

- 目标。哪里坏了，或者用户想要什么。
- 完成检查。要能判通过或不通过。「让它更好」不是检查，给个时长也不是。
- 要拿什么当证据。真实的命令输出、流程录像、存下来的值，或者改动前后的数字。
- 用户已经知道的信息。一个症状、复现步骤、一段日志、一个链接，都能省掉 agent 一轮搜索。
- 真正的约束。「repro first」「don't change any code yet」「zero behavior change」「let me review before proceeding」——每一句都会改变 agent 的做法。

## 不该写进去的

- 怎么做。只说要达成什么，给 agent 留出找到更好路子的空间。
- skill 或步骤清单。手写的顺序会漏掉或打乱剧本里保留的步骤。点名某个 skill，只该是为了推翻某一处选择。
- 用户对病因的猜测——至少在 agent 复述问题之前别写。猜测一旦说出口，搜索范围就被收窄了。

## 先把上下文装进来

- 报告很吵时，让 agent 动手之前先用自己的话、大白话复述一遍底层问题。理解错了，在写任何代码之前就能看出来。
- 新开的聊天里，先 `/recall` 这个话题之前的工作。旧聊天里有新 agent 没有的上下文。
- 改不熟悉的代码之前，让 `/how` 讲机制、`/why` 讲原因。没摸清模型就动手的 agent，会在第一个看似合理的地方把症状糊上。
- 让 `/teach` 为某个选择作论证，比如「convince me it fixes the cause and not the symptom」。论证比摘要好检查。

## 先设计，后计划

- 永远别拿第一个设计就走。让它做几个方案的原型，UI 的带截图或录像，然后凭证据挑。
- 让原型来回答悬而未决的问题。别对着抽象计划搞对抗式审查——审查者会发明根本不会发生的风险。
- 共享包或 API，先要 README 或教程，再反推代码。文档就成了 agent 对照自查的靶子。
- 设计定下来之后再要计划。计划的每一步都以一次检查收尾。

## 跟进要短

- 聊天里已经有任务时，「do it」「continue」「keep going until done」就是完整的提示词。
- 换话题时以「new task」开头。否则这个模式会把你的话当成下一步指令。

## 离开之前

- 说一句「im going to bed」或「im stepping away」，agent 就不会再提问了。
- 把「完成」写成每一轮迭代都能跑的检查，把这个谓词交给 `/loop`。
- 要求从一个点名的基线切出新 worktree。
- 把 agent 本来会停下来问的事提前答好，比如「don't ask me before committing」。
- 要一份决策日志，方便事后审计。
- 给一条退路：「if you're truly stuck after a few hours, stop and write up why」。

## 一句话纠偏

- 复述目标：「i said the goal is to repro. i did not ask for a fix yet.」
- 点名原则：「apply prove it works. show me the real output, not the build log.」
- 点名原则管用，是因为 agent 已经读过那条规则。它的回复会说明这条规则改变了哪个决定。
