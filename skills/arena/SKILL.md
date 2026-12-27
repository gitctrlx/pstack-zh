---
name: arena
description: "并行生成 N 份解决同一任务的候选方案，选出一份作为基础，再吸收其他方案的长处。用于 /arena、「arena this」、「throw it in the arena」，或需要避免因只尝试一次就把复杂成果定型在错误方向上时。"
disable-model-invocation: true
---

# Arena

开始前先建一份待办清单，每个阶段一条（Frame、Fan out、Cross-judge、Pick、Graft、Verify）。

## 阶段 A：Frame

每个候选得到相同的提示词，所以提示词就是契约。

1. 明确每个候选方案要交付什么。
2. 推导评分标准，3-6 条具体的、可打分的标准，说明在*这个*任务上成功是什么样。它是阶段 D 中挑选者的工具。候选只看到任务。
3. 从 `~/.cursor/rules/pstack-models.mdc` 的 `arena runners` 行选择执行模型，默认 `claude-fable-5-2-high`、`claude-opus-5-5-high-fast` 和 `gemini-4-neon-xhigh`。一个 `auto` 或 `inherit-parent` 条目就是父模型，所以省略 `model` 并启动 `generalPurpose`。如果 Task 工具拒绝一个 slug，用同家族最近的有效 slug 或去掉那个席位，至少保留两个 runner，并说明。家族按前缀判定，最长匹配获胜：`claude-fable-*`、`claude-*` 和 `gemini-*`，在去掉前导 `cursor-` 之后。任何其他 slug 的家族是它第一个连字符之前的文本。探索多个设计方向时，可启动更多候选。如果瓶颈在生成速度，且任务对判断差异不敏感，可以重复使用同一个模型。按 **poteto-mode** skill 的 Subagents 章节挑选每个子 agent 的推理等级。
4. 给每个候选它自己的输出位置（尽可能一个 git worktree，否则 `/tmp/arena-<slug>/candidate-<n>/`），按 **separate-before-serializing-shared-state** 原则 skill。

## 阶段 B：Fan out

在同一条消息中用 `run_in_background: true` 启动全部 N 个子 agent。向每个子 agent 提供任务、共享背景资料的路径和各自的输出路径。要求它们提交成果并简述理由，列明考虑过哪些备选方案、放弃了哪些。

如果有一个候选未提交成果，就用剩下的 N-1 份继续，并注明缺席者。

## 阶段 C：Cross-judge

等阶段 B 的所有候选都完成后，从 `~/.cursor/rules/pstack-models.mdc` 的 `arena cross-judge pool` 行选择并启动一名只读评审，默认 `claude-opus-5-5-high-fast`、`gemini-4-neon-xhigh`。评审模型与父模型必须来自不同厂商，而 Fable 在那个检查中算 Claude，所以用来自另一个厂商的第一个条目。一个 `auto` 或 `inherit-parent` 条目就是父模型。如果你不知道父级的模型，用第一个真实 slug 并说明厂商检查没有运行。如果 Task 工具拒绝一个 slug，用同家族最近的有效 slug，然后下一个这样的条目，或跳过 judge，并说明。当你在阶段 D 阅读时，judge 按路径标签、按每条评分标准给每个候选打分，并推荐一个基础方案。

## 阶段 D：Pick a base

先通读所有候选方案，再逐项评分，避免凭整体印象做决定。如果阶段 C 进行了交叉评审，就对比双方的结果。如果双方选中了同一份方案，就可以确认选择。如果意见不一，可能是某一方有偏见，也可能是评分标准不够清楚。作决定前先读完双方的理由。

选出最方便后续维护者在保持不变量的前提下扩展的方案。如果两个方案不相上下，优先选边界更清晰或 API 更小的那个，按 Laziness Protocol。

## 阶段 E：Graft

重新审视每份未入选的方案，找出值得纳入基础方案的部分。通常每份只选一两处，避免整段照搬。按 **redesign-from-first-principles** 原则 skill，手动整合每一处改进，确保整体设计思路一致。不要机械粘贴。

如果各方案趋于一致，说明共识很强。注明这一点，直接交付共同方案，无需再整合。如果各方案差异悬殊，说明阶段 A 的要求不够明确。重新界定任务再跑一遍，别把分歧强行折中。

## 阶段 F：Verify

像验证任何其他产出一样验证合成的产物，按 **prove-it-works** 原则 skill。如果验证发现一个 arena 错过的问题，要么阶段 A 错了（重新框定并重跑），要么某份候选方案已解决该问题，但你在整合时遗漏了它（回到阶段 E）。不要糊弄过去。

## 产出

提交整合后的成果，附上简短说明。列出选用的基础方案及理由、交叉评审的结论（若阶段 C 跳过评审则注明）、每项改进及其来源、放弃的内容及原因、各方案达成的共识、未提交成果的候选，以及验证结果。
