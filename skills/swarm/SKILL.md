---
name: swarm
description: "并行分发 N 个 worker，等它们全部跑完，汇总成一份报告。/swarm、'swarm this'，或并行覆盖、同题竞速、gauntlet、探索类任务时用。"
disable-model-invocation: true
---

# Swarm

## 开始

启动任何 worker 之前，先开一个 todolist，每个阶段一条：

1. Frame
2. Fan out
3. Aggregate
4. Report

## 阶段 A：Frame（定框架）

1. 说清完成标准，以及 swarm 必须交回的产物或报告。
2. 定形态：切成几片分工、N 个 worker 拿同一份任务简报竞速、或两者混合。竞速或混合形态，派发前先声明选拔规则：`first pass`、`rank all` 还是 `best-of`。
3. worker 模型从 `~/.cursor/rules/pstack-models.mdc` 的 `swarm workers` 那一行取。规则文件或那一行不存在，就用 `claude-opus-5-5-high-fast`。写的是 `auto` 或 `inherit-parent`，就省略 `model`，让 worker 跟父级用同一个模型。Task 工具拒绝某个 slug，就用默认值并说明；连默认值都拒绝，就从它的报错信息里挑同族最接近的合法 slug。模型竞速时，提前报出每一路用的模型。每个子 agent 的推理档位按 **poteto-mode** skill 的 Subagents 一节、照活儿的难度选。
4. worker 需要写文件时，每人一份自己独占的输出。worker 要验证或测量提交时，每份任务简报写明确切的 SHA。测量类简报还要写明方法（样本数、一个样本指什么、顺序），worker 把这两样都记进结果。

## 阶段 B：Fan out（并行分发）

N 个 worker 在同一条消息里全部派发：`subagent_type: generalPurpose`、`environment: "cloud"`、`run_in_background: true`，模型用第 3 步选的（`auto` 或 `inherit-parent` 就不设）。只有 worker 需要访问用户电脑上的东西时，才用 `environment: "local"`。

worker 必须从某个非默认的已推送分支起步时，传 `cloud_base_branch`。

每份任务简报都要能独立看懂：目标、范围、确切的分片或竞速路数、怎么验证、汇报什么。汇报用 `PASS`、`ISSUES` 或 `BLOCKED`，附证据。能证明缺陷的 worker 报 `ISSUES`，并列出它能证明的全部问题，不只是第一个。

有 worker 掉队，就用 N-1 继续，并注明。

## 阶段 C：Aggregate（汇总）

读所有终局结果。结果里没记简报要求的 SHA 和方法的，作废，那个 worker 重派一次。第二次还缺，就记为缺口。缺口不算通过。覆盖类任务，每个必需分片都得有结果。竞速类按事先声明的选拔规则裁定：first pass、rank all 或 best-of。不要把 worker 的原始输出整段贴出来。

## 阶段 D：Report（汇报）

在聊天里返回一份合并报告：结果表、问题一句话清单、缺口或掉队情况，用了竞速规则的话一并写明。
