---
layout: post
title: "Agent Infra Daily｜2026-11-29：从 Pod 生命周期走向 Actor 生命周期"
date: 2026-11-29 08:00:00 +0800
summary: "周日复盘：对比 Substrate 与 OpenKruise 的执行资源管理路线，明确状态恢复与安全契约。"
tags: [agent-infra, sandbox, runtime, kubernetes]
---

## 今日核心判断

百万用户 Agent 的核心容量单位应是活跃执行，而非注册用户或持久会话。北京时间11月28日08:00至29日08:00的有限独立检索未确认新的 P0 正式交付；以下为历史证据复核，不冒充今日新品。

## 重大架构信号：两条 Kubernetes 路线

**Google Agent Substrate**：官方11月5日（原文日历日期，未提供精确时刻）宣布1.0及 GKE GA，并宣布三个项目进入 CNCF Sandbox 后的捐赠与接入工作。其 Actor 持有状态与身份，Worker 提供可复用执行资源，Gateway 承担访问控制。等待期间保存状态并归还 Worker。CNCF Sandbox 是治理成熟度阶段，不是安全认证。厂商披露的恢复延迟及密度不作为独立基准。

**OpenKruise Agents**：5月27日官方 v0.3.0 文章介绍 SandboxSet 预热池、SandboxClaim、批量升级和原地 CPU 调整，提供 E2B 兼容接口。该历史版本的休眠与 Checkpoint 能力有云环境限制，不能据此认定当前任意开源部署均支持完整内存恢复。该对照不是最新版本评估。

| 维度 | Substrate | OpenKruise v0.3.0 历史基线 |
|---|---|---|
| 管理单位 | Actor 与 Worker 分离 | Sandbox CRD 与 Pod 生命周期 |
| 资源优化 | 执行资源复用 | 预热、按需分配、原地调整 |
| 主要验证项 | 快照兼容、恢复风暴、身份隔离 | 池容量、升级钩子、控制面对象规模 |

两者均不能单凭 API 兼容证明跨后端恢复或外部工具幂等。对于长连接、桌面应用及不可重放任务，保留专属环境可能更合理。

## 标准与研究

官方 MCP Releases 最新列出 2026-07-28 稳定修订，A2A Releases 最新列出 v1.0.1（5月28日发布记录）。本次未确认新的正式标准。Codex 0.174.0-alpha.9 为预发布，发布页显示11月27日16:56，若按 UTC 则为北京时间28日00:56，早于观察窗口；页面未提供足够技术说明，不提升为架构事件。本期未核实新的重大论文。

## 7/30天趋势雷达（编辑判断）

| 趋势 | 7天 | 30天 |
|---|---|---|
| Durable Execution | 待证实 | 加强（Substrate GA 信号，非采用率） |
| 工具治理分层 | 加强 | 加强（既有证据，低置信） |
| Sandbox 可替换性 | 待证实 | 待证实（接口不等于状态兼容） |
| Memory / Context 分层 | 待证实 | 待证实 |
| 可验证自我改进 | 待证实 | 待证实 |

## 百万用户 Cloud Agent 工程建议

先实现独立 Session Directory，保存租户、会话、工作区、镜像摘要、策略版本和执行租约。将执行资源与逻辑会话解耦；通过 fencing token 拒绝旧 Worker 写入。快照仅在安全点创建，恢复前重新授权并核对未决外部操作。

容量规划示例（假设，不是实测）：100万持久会话中同时有1%需要执行，则活跃执行槽约1万；还需另计突发余量、恢复 I/O 和预热池。按任务类型分别测量恢复 P95/P99、每次恢复字节数、闲置成本、控制面写入速率及重复副作用率。对桌面长连接单独设定休眠策略。不要将全部任务强制迁移到同一快照机制。

## 周日独立信源抽查与质量

11月29日快照返回404；11月28日最新快照19/19健康、30条候选、985条未核验积压、13条优先队列（30条符合条件）。正式事件2条，5项趋势仅1项登记证据。独立 Gold 样本0，召回率不可计算。

本次独立抽查 Google Cloud 容器博客、OpenKruise 官方博客、Codex/MCP/A2A Releases，并检索近期官方公告。Google 容器博客与 OpenKruise 博客值得纳入覆盖检查；尚未逐条比对持久候选账本及本周全部日报，不能认定具体漏报或完成全面周审计。积压较11月22日873条增加112条（约12.8%，历史日报口径）。建议优先核验架构级事件，再登记证据，避免把采集健康度当研究质量。

两项预测仍开放，概率35%与30%，未到期；无已裁决样本，不计算 Brier。未完成长期 KG 全量门禁审阅，不作实质修改，Delta 四组空数组。

## Sources

- [Google Cloud：Substrate 1.0 / GKE GA](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf)
- [OpenKruise Agents v0.3.0](https://openkruise.io/blog/2026/05/27/agents-v0.3.0)
- [Codex Releases](https://github.com/openai/codex/releases)
- [MCP Releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases)
- [A2A Releases](https://github.com/a2aproject/A2A/releases)
