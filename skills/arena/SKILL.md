---
name: arena
description: "把同一任务并行派给 N 个候选，选一个当基座，再把其他候选里最强的部分嫁接进来。用于 /arena、'arena this'、'throw it in the arena'，或者一个不简单的产物只做一版就容易把形态定错的时候。"
disable-model-invocation: true
---

# Arena

动手之前先建 todolist，每个阶段一条（Frame、Fan out、Cross-judge、Pick、Graft、Verify）。

## 阶段 A：Frame

每个候选拿到的提示词都一样，所以提示词就是契约。

1. 说清每个候选要产出什么。
2. 定评分标准：3-6 条具体、能打分的标准，写明在*这个*任务上什么算做得好。这是阶段 D 挑选时用的工具，候选只看得到任务本身。
3. runner 从 `~/.cursor/rules/pstack-models.mdc` 的 `arena runners` 一行里选，默认是 `claude-fable-5-2-high`、`claude-opus-5-5-high-fast` 和 `gemini-4-neon-xhigh`。写的是 `auto` 或 `inherit-parent` 的，就是用父模型，那就省略 `model`，派 `generalPurpose`。Task 工具要是拒绝某个 slug，就换同家族里最接近的有效 slug，或者干脆去掉这个席位；至少留两个 runner，并把情况说明。家族按前缀判定，最长匹配优先：`claude-fable-*`、`claude-*`、`gemini-*`（先去掉开头的 `cursor-`）。其他 slug 的家族就是第一个连字符之前的部分。想试多个设计方向就多派几个；活儿主要拼生成、不太拼判断时，同一个模型可以重复上。每个子 agent 用什么推理档位，按 **poteto-mode** skill 的 Subagents 一节来定。
4. 每个候选给一个专属的输出位置（能用 git worktree 就用，否则 `/tmp/arena-<slug>/candidate-<n>/`），按 **separate-before-serializing-shared-state** 原则 skill 来。

## 阶段 B：Fan out

一条消息里把 N 个子 agent 全派出去，`run_in_background: true`。每个都带上任务、共享背景材料的路径、自己的输出路径，并交代清楚：产出产物，再附一段简短说明，写明考虑过哪些替代方案、否掉了什么。

某个候选没产出，就用剩下的 N-1 个继续，并注明谁掉队了。

## 阶段 C：Cross-judge

阶段 B 的候选全部完成后，从 `~/.cursor/rules/pstack-models.mdc` 的 `arena cross-judge pool` 一行里派一个 readonly 评审，默认 `claude-opus-5-5-high-fast`、`gemini-4-neon-xhigh`。评审绝不能和父模型同一家，Fable 在这个检查里算 Claude，所以选名单里第一家不同的。写的是 `auto` 或 `inherit-parent` 的，就是父模型。不知道父模型是什么，就用第一个真实 slug，并说明厂商检查没跑。Task 工具拒绝某个 slug 时，换同家族最接近的有效 slug，再不行换名单里的下一个，再不行就跳过评审，并说明情况。你在阶段 D 读候选的同时，评审按路径标签、逐条评分标准给每个候选打分，并推荐一个基座。

## 阶段 D：Pick a base

挑之前，每个候选都从头读到尾。逐条对着评分标准打分，别凭整体感觉；阶段 C 派了评审的，把你的判断和评审的对照。两边选的基座一致，说明选对了；不一致，说明要么有人带了偏见，要么评分标准写得含糊。定之前把两边的理由都读完。

选那个让后来维护的人最容易扩展、又不破坏不变式的基座。两个候选难分高下时，选边界更干净、API 更小的那个，按 Laziness Protocol（偷懒协议）来。

## 阶段 E：Graft

落败的候选再逐个过一遍，找值得搬进基座的东西——通常每个候选就一两样，不会是大部分。每一处嫁接都手工并进去，按 **redesign-from-first-principles** 原则 skill 来，让结果在一套心智模型下保持自洽。别机械粘贴。

候选们要是收敛到同一种形态，那是强一致：注明这一点，直接交付这个共识形态，不用嫁接。要是发散得离谱，说明阶段 A 没说清——重新框定、重跑，别把发散的结果取平均。

## 阶段 F：Verify

合成出来的产物，照 **prove-it-works** 原则 skill 像其他产出一样验证。验证发现了 arena 没抓到的问题，只有两种可能：阶段 A 就错了（重新框定、重跑），或者某个候选抓到了、你嫁接时漏了（回阶段 E）。别糊弄过去。

## 产出

一份合成后的产物，旁边附一段简短的合成说明，写清：基座选了哪个、为什么；交叉评审的结论（或者阶段 C 跳过了评审）；每一处嫁接来自哪个候选；否掉了什么、为什么；有没有收敛或掉队；验证结果如何。
