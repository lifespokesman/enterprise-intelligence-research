# Source System Validation｜Apache SkyWalking AI Sessionizer

验证日期：2026-12-19  
验证目的：检验升级后的信息源体系能否发现、理解并关联一个传统基础设施项目的 AI 原生演进。

## 1. 发现路径

本次没有从模型厂商新闻开始，而是按注册表的 `open_foundations_and_communities` 层，从 Apache SkyWalking 项目目录与官方 GitHub 仓库定位到 AI Sessionizer，再沿多个观察面展开：

| 观察面 | 一手来源 | 处理结果 |
|---|---|---|
| 项目 / README | `apache/skywalking-ai-sessionizer` | 确认项目定位为 long-lived AI agent 的 conversation-level observability，并列出适配器、数据格式和贡献边界 |
| Concepts and Designs | `Unified Conversation Model`、`Conversation Assembly`、`Conversation Judge` | 识别统一会话模型、可验证证据、不可变 round、确定性装配、评估与资格状态 |
| Setup / Data Formats | 官方文档 Quick Start、Session Data / Session Flow 页面 | 确认从运行时已有文件采集、落盘、装配、验证和 OTLP 导出的运行路径 |
| Release | Apache SkyWalking downloads / release notes | 将 v0.6.0（2026-10-25）作为已核验的发布版本；同时记录到 `latest` 文档菜单仍显示 0.5.0、`next` 文档显示 0.6.0，说明文档发布面本身需要单独核验，不能把页面路径或 `next` 内容直接当作稳定能力 |
| 开发信号 | GitHub Issues / Discussions / Pull Requests | 用于识别近期实现变化和未完成边界，需按 commit / version 复核后才能写入正式 Evidence |
| 工程背景 | SkyWalking 官方博客 | 补充“从 replay 到 metrics / change detection”的演进动机，标为上下文材料 |

## 2. 发现了什么

**一句话 Finding**：传统可观测性项目正在把 Agent 运行记录提升为可验证的会话级证据结构，但其核心增量不是“多采集几条日志”，而是对跨文件、跨 Agent、上下文连续性、证据资格和不可变演进建立可重放的装配规则；这直接连接 Agent Runtime、Evaluation 和 Trace / Audit，而不自动构成新的 Runtime 层。

关键机制观察：

- README / 官方文档把目标定义为：把长生命周期 Agent 的碎片化 telemetry 装配为一个 durable conversation；
- `Conversation Assembly` 说明装配按记录 ID、流、provider call、tool、child agent 和 context epoch 分阶段处理，并把结果追加为 immutable rounds；
- `Unified Conversation Model` 明确区分 `observed_replayable`、`observed_report_only`、`proposed`、`unavailable`，并为关联关系记录 `exact_unique`、`exact_ambiguous`、`strong_inference` 等资格；
- `Conversation Judge` 将可计算的成本 / 数量与需要评估者判断的结果、准确性和效率分开，避免把评估意见伪装成运行事实；
- 官方文档同时保留边界：segment 目前只提出 `committable`，并不代表已经实现提交；README 的适配器表把 Codex 标为 planned，因此计划不能写成既有能力。`latest` 与 `next` 的版本菜单不一致，也被保留为来源核验边界。

## 3. 关联既有研究

| 既有问题 / Track | 关联方式 | 当前作用 |
|---|---|---|
| E1 / RP-006 Enterprise Agent Harness Runtime | Sessionizer 位于 Agent Runtime 外部或旁侧，读取已有运行痕迹并重建会话；可用来研究 Harness、Runtime 与 Observability 的职责边界 | `Opens Alternative`：企业 Agent Runtime 不一定拥有全部长期证据装配职责 |
| E4 / RP-003 Feedback / Evaluation / Evolution | Judge 将运行事实、成本计算、目标判断和效率标签拆开，并留下可追溯依据 | `Supports`：Trace → Eval 需要资格、目标和证据引用，不能只靠单一 trace 总览 |
| G4 / RP-004 Trace / Audit / Lifecycle | immutable rounds、digest、verification、provenance 和 unresolved / conflict 状态为审计与回放提供机制 | `Narrows`：可审计性来自证据链与资格状态，不等于所有关系都可确定推断 |
| T-001 / RP-002-04 World Model → Task Context | model-context continuity 以请求消息序列和显式 epoch boundary 为约束 | `Opens Alternative`：Context continuity 可以先作为可验证运行事实研究，不必先假定完整 Ontology |
| T-003 Research System & Runner | 该项目同时展示 docs、代码、release、PR、博客多观察面的组合价值 | `Supports`：按问题选观察面比维护厂商新闻清单更容易识别架构增量 |

## 4. 成熟度与证据边界

| 观察 | 成熟度 | 证据身份 | 不能推出的结论 |
|---|---|---|---|
| 本地采集、会话装配、storage / export / view、多个 adapter | `implemented`（以已发布版本和文档为准） | Product Fact | 不能推出所有 Agent Runtime 都应采用同一数据模型 |
| immutable rounds、资格状态、确定性装配规则 | `implemented` / `design-backed` | Product Fact + Design | 不能推出这些机制已经证明企业业务结果改善 |
| segment commit、部分新 adapter 或 next 文档中的未来能力 | `planned` / `experimental` | Roadmap / Design / Product Claim | 不能写成当前稳定生产能力 |
| 博客中的演进动机和能力价值 | `claim_only` 或 `contextual` | Product Claim / Engineering Context | 不能替代独立案例和基准 |

## 5. 对研究机制的验证结论

本样本通过了最小流程：

`问题匹配 → 多观察面发现 → 机制理解 → 成熟度区分 → 既有问题关联 → 证据提升边界`

它发现的不是一个新顶层框架，而是一个可持续研究对象：传统 observability 项目正在处理 Agent 的长生命周期、会话连续性、跨 Agent 证据、评估和审计问题。该发现足以进入后续 E1 / E4 / G4 研究，但当前不足以修改正式 Problem、Judgment 或 Principle。

下一步若要转成正式 Evidence，应补做一次小型可运行对照：使用公开 fixture 比较“只看 trace”与“基于 immutable round + qualification + judge”的回放、断点恢复、上下文连续性和评估可追溯性，并记录成本与失败边界。

## 6. 原始来源

- https://github.com/apache/skywalking-ai-sessionizer
- https://skywalking.apache.org/docs/skywalking-ai-sessionizer/latest/readme/
- https://skywalking.apache.org/docs/skywalking-ai-sessionizer/latest/en/concepts-and-designs/unified-conversation-model/
- https://skywalking.apache.org/docs/skywalking-ai-sessionizer/latest/en/concepts-and-designs/conversation-assembly/
- https://skywalking.apache.org/docs/skywalking-ai-sessionizer/next/en/concepts-and-designs/conversation-judge/
- https://skywalking.apache.org/docs/skywalking-ai-sessionizer/next/en/setup/quick-start/
- https://skywalking.apache.org/downloads/?version=v0.6.0
- https://skywalking.apache.org/blog/2026-09-12-ai-sessionizer-workspace-changes/
