# Research Source System v0.1

本协议把“信息源”纳入现有 Problem → Evidence → Finding → Hypothesis 研究闭环。它不是按厂商建立第二套研究主线，也不是要求每次 Heartbeat 遍历所有来源。

## 1. 目标与边界

信息源系统回答四个运行问题：

1. 哪些公开来源可以帮助回答当前 Evidence Gap？
2. 应该查看来源的哪一个观察面，而不是只读首页或新闻？
3. 观察到的内容处于已实现、实验、计划还是宣传阶段？
4. 这条变化是否足以进入 Evidence、Research Finding 或后续 POC？

唯一注册表是 [`research/source-registry.yaml`](../research/source-registry.yaml)。注册表的 seed source 只是可维护的起点，不是封闭清单；新增对象必须先说明它与当前问题、Track 或 Evidence Gap 的关系。

本协议与现有机制的边界：

- `research/RESEARCH_STATE.yaml` 继续是 Research Runner 的运行态；
- `ops/research-runner.md` 继续定义 Heartbeat 的写权限、Finding、Evidence 和 Hypothesis 规则；
- `ops/official-engineering-learning.md` 继续只处理 OpenAI / Anthropic 的官方工程学习流；
- Source Registry 负责“去哪找、看什么、多久看一次”，不自动创建正式 Problem、Evidence、Judgment 或 Principle。

## 2. 来源分层

来源按研究角色分层，而不是按流行度排序：

| 层 | 主要对象 | 优先回答 |
|---|---|---|
| L1 | 模型与智能体厂商 | 模型能力、Agent 架构、上下文、工具、评估与治理机制 |
| L2 | 开源基金会与技术社区 | 可运行实现、RFC、Issue、PR、版本变化和传统基础设施的 AI 化演进 |
| L3 | 算力与 AI 基础设施 | 推理、调度、异构资源、GPU 治理和分布式运行时 |
| L4 | 云服务与企业工程实践 | 生产部署、多租户、安全、成本、可观测和业务集成 |
| L5 | 前沿工程研究与社区 | 机制解释、边界、反例和尚未产品化的工程方向 |

来源分层不等于证据等级。证据仍按 `Product Fact`、`Product Claim`、`Theory`、`Industry Case`、`Policy / Standard` 和 `Counter Evidence` 区分。

## 3. 观察面与成熟度

对重点对象按需选择观察面：

`official_docs → roadmap → rfc/design → issues/discussions → pull_requests → release_notes → conference/blog`

每次记录都要把“对象”和“观察面”分开。Roadmap / Issue / PR 可以揭示有价值的设计变化，但不能写成已发布能力。至少使用一个成熟度标签：

- `implemented`：已有发布版本或可复核实现；
- `experimental`：实验分支、试验功能或明确标为 alpha / beta；
- `planned`：Roadmap、Issue 或设计文档中的未来计划；
- `claim_only`：只有厂商价值主张，缺少机制证据；
- `unavailable`：来源无法访问或证据不足；
- `contradictory`：不同一手来源之间存在冲突，需保留冲突。

## 4. Heartbeat 选择算法

每轮 Heartbeat 仍只推进一个 Evidence Gap。来源选择按以下顺序进行：

```text
当前 Active Problem / Evidence Gap
→ 用 question_tags、Track 和证据类型过滤注册表
→ 选择最多 3 个 source object、每个最多 3 个 observation surface
→ 先读 primary / implementation 资料
→ 查找设计、讨论、PR 或 release 的变化信号
→ 主动寻找 counter evidence / alternative hypothesis / boundary condition
→ 去重并保留能改变 Finding 的最小证据集
```

推荐优先级由六个因素组成：

`机制相关性 + 原始证据强度 + 近期变化信号 + 架构价值 + 反例价值 − 访问与阅读成本`

这些因素用于排序，不是伪精确评分。Heartbeat 通常保留 3–5 条真正改变判断的 Material Evidence；没有实质增量时写 `NO_MATERIAL_UPDATE`。

差异化追踪周期：

- `weekly`：当前 Gap 直接相关、近期变更快或正在发布的对象；
- `monthly`：相关但变化较慢的基础设施、云服务和治理项目；
- `quarterly`：前沿会议、论文和低频路线；
- 发生重大 release、RFC、PR 合并或公开事故时，可临时提高优先级。

## 5. 去重与证据提升

增量发现先以 `canonical_url + version_or_commit + observed_change` 去重。重复的博客、新闻转述和产品公告只保留能补充机制、版本或边界的一条。

来源不能直接跳过 Research Runner 的证据规则：

```text
Source Observation
→ Observed Fact / Mechanism / Maturity
→ Cross-source Synthesis
→ Research Finding
→ Material Evidence
→ Hypothesis effect
```

单个 PR、Issue 或 Roadmap 条目可以成为 `planned` 或 `design_stage` 的证据，但不能单独证明生产结果。厂商案例先标 `Product Claim`，除非独立公开来源能够核验结果。

## 6. 访问与成本控制

- 只访问公开、允许访问且可以稳定核验的页面、仓库和接口；遵守 robots、速率限制、认证边界和站点使用条款；
- 优先官方文档、代码、RFC、Issue、PR 和 release，再读博客、新闻和第三方分析；
- 不为了覆盖所有来源而批量抓取；不把搜索结果摘要直接当作证据；
- 页面不可访问、版本不明或正文不足时标记 `unavailable` / `NEEDS_REVIEW`，不要凭记忆补全；
- 研究成本高于预期增量时，保留当前证据并记录停止理由。

## 7. 与现有状态的连接

`research/RESEARCH_STATE.yaml` 只需记录当前使用的 registry / protocol 路径以及必要的 source selection rationale；不把每次浏览历史复制进运行态。Evidence Ledger 保留真正支撑 Finding 的来源，Source Registry 只保留可复用的对象元数据。

对长期有价值的来源变化，按 AGENTS.md 的 Write-back 规则决定是否更新 Topic、Checkpoint、NOW 或正式 Problem。没有长期状态变化时，不机械更新这些入口。

## 8. SkyWalking AI Sessionizer 验证路径

该项目用于验证“传统基础设施项目的 AI 化演进”能否被新机制识别：

1. 从 Apache SkyWalking 项目目录和官方 GitHub 发现对象；
2. 读取 README / 官方文档，确认它解决的是长生命周期 Agent 的会话级可观测、证据装配和评估问题；
3. 读取 Concepts and Designs、Data Formats、Adapters、Release Notes、PR / Issue，区分已实现机制、设计规则和计划中的适配器；
4. 将对象关联到 E1 Agent Runtime、E4 Evaluation / Evolution、G4 Trace / Audit / Lifecycle，以及 T-001 / T-003；
5. 只把能改变当前问题判断的材料提升为 Evidence；不因为“它是 Apache 项目”就自动创建新的架构层。

验证记录见 [`research/source-validation/skywalking-ai-sessionizer.md`](../research/source-validation/skywalking-ai-sessionizer.md)。
