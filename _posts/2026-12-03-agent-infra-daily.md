---
layout: post
title: "Agent Infra Daily｜2026-12-03：把暂停、审批和执行回执从对话里拿出来"
date: 2026-12-03 08:00:00 +0800
summary: "OpenHands 修补启动与压缩时的控制状态，Codex 加强执行前门禁；Bedrock 托管 Agent 的预览进展让运行时边界更值得验证。"
tags: [agent-infra, runtime, tool-governance, durable-execution]
---

## 今日核心判断

**Agent 的对话可以压缩，执行控制状态不能随之丢失。** 用户点了暂停、工具正在等审批、外部写入已成功但结果还没返回，这三件事都不能靠模型读摘要后重新判断。百万用户 Cloud Agent 应把对话、执行状态和外部操作回执分开存，并验证三者在重启、接管和重试时不会相互矛盾。

本期以北京时间 12 月 3 日 08:00 为截点。OpenHands 与 Codex 的版本发布时间落在此前约 24 小时内；AWS 与 Microsoft 公告按原文标注的 12 月 1 日列为近两日背景，不将日期不明的 Sitemap 更新当作新发布。

## 三项进展

### 1. OpenHands 与 Codex 让两类执行门禁更明确

[OpenHands SDK v1.66.0](https://github.com/OpenHands/software-agent-sdk/releases/tag/v1.66.0)（北京时间 12 月 2 日 22:39）修复了两条生命周期路径：压缩上下文时不执行仍待确认的动作；启动期间收到暂停后，不把这次暂停误读成下一步可以恢复运行。[暂停修复的回归用例](https://github.com/OpenHands/software-agent-sdk/pull/6849)检查显式恢复前没有模型调用。这是特定实现的修复，不表示审批已经能跨进程或跨 Runtime 迁移。

[Codex 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0)（北京时间 12 月 2 日 10:16）让受支持的同步命令和 MCP 工具 Hook 可以配置 `onFailure` 为 `block`，让失败的 `PreToolUse` 检查阻止工具运行。它解决的是该次工具调用能不能发出；跨步骤授权、撤销与审计仍须由平台单独证明。

### 2. Bedrock 托管 Agent 进入更广的试用，跨厂商移植仍要自己验证

[AWS 宣布 Claude Managed Agents for Amazon Bedrock 进入预览](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)，应用向 Bedrock 发起签名请求，托管服务运行 Agent 循环。OpenAI 同期确认 [Bedrock Managed Agents for OpenAI 已开放公测](https://openai.com/index/openai-aws-reinvent-2026/)。共同的云采购入口不代表两套 Harness 可以互换。[Claude 的预览限制](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)明确指出：预览默认以会话角色运行，直接传递终端用户 JWT 的能力仍是私有预览。企业接入时，应先区分“应用有权创建会话”和“当前用户有权执行这次工具操作”。

### 3. Microsoft 的 Durable Task 设计说明了为什么要单独存回执

[Microsoft 12 月 1 日的工程文章](https://devblogs.microsoft.com/agent-framework/engineering-durable-ai-agents-for-production-design-decisions-behind-ga/)回顾了已 GA 的 Durable Task 扩展：按 correlation ID 保存完成回执，不依赖对话历史，也不随结果过期而删除。如果外部工具已经成功、但回合回执尚未写入就发生故障，仍需要工具端幂等或向目标系统核对。这是既有 GA 的实现说明，不是本期新 GA，也不是对外部工具恰好执行一次的保证。

## 架构取舍

| 路线 | 擅长解决 | 不能替代 |
| --- | --- | --- |
| Harness 内的审批和前置检查 | 就近阻断单步工具调用，减少无效执行 | 跨 Worker 恢复、权限撤销与外部副作用核对 |
| 云托管 Agent | 托管模型循环、会话生命周期，降低接入运维 | 用户身份映射、跨供应商会话迁移、应用侧验收 |
| 独立持久控制面 | 跨重启保存暂停、审批、终态与执行回执 | 外部系统对幂等键的支持；多一套状态还需明确一致性边界 |

## 标准与研究

本期不将 SDK 与云产品的发布提升为标准变更。研究方面，[Harness Tax for GUI Agents v3](https://arxiv.org/abs/2611.36377v3) 在 12 月 1 日修订：作者在 55 个固定任务的探索性对照中，只改变动作接口就观察到两个模型的相对排名反转。它提示平台做 A/B 时固定模型、任务和验收器，每次只换一个 Harness 变量；不能把这组结果当成跨应用的通用排名。

## 7 天 / 30 天趋势雷达

| 窗口 | 判断 | 下一项可验证信号 |
| --- | --- | --- |
| 7 天：执行前治理 | 加强；两个 Harness 分别修复等待状态与明确失败门禁 | 等待审批时压缩、暂停或换 Worker，确认无提前调用；构造检查错误，确认执行被挡住 |
| 30 天：托管 Agent 成为独立控制面 | 方向加强，跨供应商可迁移性待证实 | 比较会话级身份、权限撤销、版本迁移和结果导出，而不是只对比模型与会话 API |

## 给百万用户 Cloud Agent 的工程建议

1. **把执行状态和聊天摘要分表。** 用明确的暂停、待批、已执行、结果待核对等状态驱动调度。审批绑定工具名、参数摘要、发起人和有效期；恢复时重验授权，不把摘要当凭证。
2. **让外部写入携带稳定操作 ID。** 工具超时先去源系统查回执，再决定重试。例如发布日报时先核对目标日期的两份文件和提交 SHA；不能仅凭客户端超时判断“没写进去”。
3. **把故障恢复纳入验收。** 先测启动时暂停、待批时压缩、外部写入成功后响应丢失三个断点。验收看未经授权的工具调用数、重复写入数和恢复后的结果一致性，别只看 Agent 是否回复“完成”。

## Sources 与数据边界

一手证据为上文所链的 OpenHands、Codex、AWS、OpenAI、Microsoft 与 arXiv 原文。[当日采集质量快照](https://github.com/helloimcx/agent-infra-daily/blob/9343d2cf8425f22815c7a7918c57ed0d351859ed/intel/quality/latest.json)记录 19/19 信源成功、80 个原始候选；[编辑队列](https://github.com/helloimcx/agent-infra-daily/blob/9343d2cf8425f22815c7a7918c57ed0d351859ed/intel/triage/latest.json)有 29 项。采集成功不等于行业覆盖，留存的 1,076 条未核验候选也不等于真实事件。本期未更改长期知识图谱或已登记预测。
