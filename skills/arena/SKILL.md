---
name: arena
description: "spawn N 个并行候选做同一任务，选一个基座，把落败者最强的部分嫁接进去。用于 /arena、「arena this」、「throw it in the arena」，或当对一个非平凡产物的一次尝试会锁死错误的形态时。"
disable-model-invocation: true
---

# Arena

在启动任何东西之前，打开一个 todolist，每个阶段一条（Frame、Fan out、Cross-judge、Pick、Graft、Verify）。

## 阶段 A：Frame

每个候选得到相同的提示词，所以提示词就是契约。

1. 陈述每个候选在生产的产物。
2. 推导评分标准，3-6 条具体的、可打分的标准，说明在*这个*任务上成功是什么样。它是阶段 D 中挑选者的工具。候选只看到任务。
3. 从 `~/.cursor/rules/pstack-models.mdc` 的 `arena runners` 行挑选 runner，默认 `claude-fable-5-2-high`、`claude-opus-5-5-high-fast` 和 `gemini-4-neon-xhigh`。一个 `auto` 或 `inherit-parent` 条目就是父模型，所以省略 `model` 并 spawn `generalPurpose`。如果 Task 工具拒绝一个 slug，用同家族最近的有效 slug 或去掉那个席位，至少保留两个 runner，并说明。家族按前缀判定，最长匹配获胜：`claude-fable-*`、`claude-*` 和 `gemini-*`，在去掉前导 `cursor-` 之后。任何其他 slug 的家族是它第一个连字符之前的文本。为多个设计方向 spawn 更多，并在工作受生成束缚、而非判断敏感时重复一个模型。按 **poteto-mode** skill 的 Subagents 章节挑选每个子 agent 的推理等级。
4. 给每个候选它自己的输出位置（尽可能一个 git worktree，否则 `/tmp/arena-<slug>/candidate-<n>/`），按 **separate-before-serializing-shared-state** 原则 skill。

## 阶段 B：Fan out

在一条消息里以 `run_in_background: true` spawn 全部 N 个子 agent，每个带任务、共享 grounding 的路径、它自己的输出路径，以及生产产物和一份简短理由的指示，理由要指名它考虑过的替代方案和它拒绝了什么。

如果一个候选没有产出，用 N-1 继续并注明掉队者。

## 阶段 C：Cross-judge

在全部阶段 B 候选完成后，从 `~/.cursor/rules/pstack-models.mdc` 的 `arena cross-judge pool` 行 spawn 一个 readonly judge，默认 `claude-opus-5-5-high-fast`、`gemini-4-neon-xhigh`。Judge 绝不来自父级的厂商，而 Fable 在那个检查中算 Claude，所以用来自另一个厂商的第一个条目。一个 `auto` 或 `inherit-parent` 条目就是父模型。如果你不知道父级的模型，用第一个真实 slug 并说明厂商检查没有运行。如果 Task 工具拒绝一个 slug，用同家族最近的有效 slug，然后下一个这样的条目，或跳过 judge，并说明。当你在阶段 D 阅读时，judge 按路径标签、按每条评分标准给每个候选打分，并推荐一个基座。

## 阶段 D：Pick a base

在挑选前把每个候选从头读到尾。逐条标准对照评分标准给每个打分，而不是凭整体感觉，并在阶段 C 运行了 cross-judge 时与之比较。对基座的一致确认了挑选。不一致意味着你们之一有偏见或评分标准含糊。在决定前读两份理由。

挑选未来维护者能最容易扩展而不破坏不变式的基座。当两个感觉打平时，偏好更干净的边界或更小的 API，按 Laziness Protocol。

## 阶段 E：Graft

再走一遍每个落败候选，找值得移植进基座的东西，通常每个候选一两样，而不是大部分。按 **redesign-from-first-principles** 原则 skill，手工把每个嫁接折进去，这样结果在一个心智模型下保持连贯。不要机械粘贴。

如果候选收敛到一种形态，那是强一致。注明它并交付共识形态。不需要嫁接。如果它们疯狂发散，阶段 A 规格不足。重新框定并重跑，而不是把发散平均掉。

## 阶段 F：Verify

像验证任何其他产出一样验证合成的产物，按 **prove-it-works** 原则 skill。如果验证发现一个 arena 错过的问题，要么阶段 A 错了（重新框定并重跑），要么一个候选抓住了它而你错过了嫁接（回到阶段 E）。不要糊弄过去。

## 产出

一个合成的产物，旁边附一份简短的合成说明，指名基座及原因、cross-judge 的裁决或阶段 C 跳过了 judge、每个嫁接及其来源候选、拒绝了什么及原因、任何收敛或掉队、以及验证结果。
