---
name: swarm
description: "扇出 N 个并行 worker，排空它们，并返回一份报告。用于 /swarm、'swarm this'，或并行覆盖、竞赛、gauntlet 和探索。"
disable-model-invocation: true
---

# Swarm

## 开始

在启动任何东西之前，打开一个 todolist，每个阶段一个条目。

1. Frame
2. Fan out
3. Aggregate
4. Report

## 阶段 A：Frame

1. 陈述完成谓词，以及 swarm 必须返回的产物或报告。
2. 选择形状。划分为切片、让 N 个 worker 在相同简报上竞赛，或两者混合。对于竞赛或混合形状，在派生之前声明 `first pass`、`rank all` 或 `best-of`。
3. 从 `~/.cursor/rules/pstack-models.mdc` 的 `swarm workers` 行选择 worker 模型。如果规则或那一行缺失，用 `claude-opus-5-5-high-fast`。对于 `auto` 或 `inherit-parent`，省略 `model`，让 worker 在父模型上运行。如果 Task 工具拒绝一个 slug，用默认并说明。如果它拒绝默认，用其错误消息里同族最接近的有效 slug。对于模型竞赛，预先点名每条臂的模型。按 **poteto-mode** skill 的 Subagents 一节，为工作选择每个子 agent 的推理级别。
4. 当 worker 要写时，给每个 worker 它自己的可写输出。当 worker 验证或测量提交时，每个简报点名确切的 SHA。测量简报还点名方法（样本数、一个样本是什么、顺序）。worker 把两者都记录在它的结果里。

## 阶段 B：Fan out

在一则消息里派生全部 N 个 worker，带 `subagent_type: generalPurpose`、`environment: "cloud"`、`run_in_background: true` 和第 3 步的模型，对 `auto` 或 `inherit-parent` 则不设置。只在 worker 需要访问用户电脑上的东西时用 `environment: "local"`。

当 worker 必须从一个非默认的已推送分支开始时，传 `cloud_base_branch`。

每个简报都自成一体。包含目标、范围、确切的切片或竞赛臂、如何验证、报告什么。报告用 `PASS`、`ISSUES` 或 `BLOCKED` 附证据。一个能证明缺陷的 worker 报告 `ISSUES` 并列出它能证明的每个问题，不只是第一个。

如果一个 worker 掉队，以 N-1 继续并注明。

## 阶段 C：Aggregate

读终局结果。丢弃一个没有记录其简报所点名的 SHA 和方法的结果，并重新派生那个 worker 一次。第二次仍缺失后，记录一个缺口。缺口不算通过。对于覆盖，每个必需的切片都需要一个结果。对于竞赛，应用预先声明的选择规则。用 first pass、rank all 或 best-of。不要粘贴 worker 的原始倾倒。

## 阶段 D：Report

返回一份合并的聊天内报告，带结果表、问题单行、缺口或掉队，以及使用时的竞赛规则。
