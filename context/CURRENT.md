# CURRENT｜仓库当前上下文入口

Updated: 2026-12-19

> 本文件只回答：**一个新的 AI 第一次进入仓库时，当前最值得知道的少数状态是什么？**
>
> 它不是第二个 README，也不替代 `REPOSITORY_STATE.yaml`、`NOW.md`、`RESEARCH_STATE.yaml` 或 Topic State。
>
> 机器需要判断“当前状态属于哪个运行面”时，先读取根目录 `REPOSITORY_STATE.yaml`；本文件负责把这些状态转换为新会话可快速恢复的人类可读视图。

---

## 1. 当前主线

### 主线 A｜企业世界模型与任务上下文

当前研究长期主线仍位于 **RP-002｜Enterprise Data–Model / World Relationship**。

近期关键变化：

- 世界模型 / Ontology 不再被简单等同于 AI Context；
- 新增 **RP-002-04｜World Model → Task Context**，研究稳定企业世界表达如何被动态转换成任务运行时上下文；
- Context Engine / Context Runtime 目前仍只是 candidate mechanism，不视为已成立独立层。

相关 Topic：[`T-001`](topics/T-001-enterprise-world-model-context.md)

### 主线 B｜企业 AI 如何安全改变企业世界

**RP-002-02｜Business Action Layer** 已形成更收敛的候选判断：

- 传统 Application Service / Command / Workflow 已承担大量业务动作与可靠执行职责；
- Agent 时代更可能强化受治理能力契约、Identity、Delegated Authority、Policy、Approval、Audit、Provenance 等边界；
- 独立 Action Runtime 仍是条件性工程选择，不是既定长期架构。
- 2026-10-14 新增“AI 智能烟囱”诊断视角：Context、Semantic、Capability/Action、Governance 可并存；Business Action 的**跨 Agent 业务契约复用**是待验证增量，不意味着必须建设独立 Action 中间层。见 T-002 / RP-002-02 §20。

相关 Topic：[`T-002`](topics/T-002-business-action-capability.md)

---

## 2. 当前研究与自动化运行态

这里需要区分两条“当前”：

- **人工研究驾驶舱**：`NOW.md` 当前 Frontier 为 **RP-002-01｜World Model Conflict & Evolution**；
- **Research Runner v0.4 试运行**：`research/RESEARCH_STATE.yaml` 当前 scope 为 **RP-002-02｜Business Action Layer**，下一步做工程验证。

这不是默认冲突，而是：

> 人工研究前沿与自动化试运行对象目前不同。

新任务不要只看到其中一个文件就假设“整个仓库只有一个当前问题”。

相关 Topic：[`T-003`](topics/T-003-research-system-runner.md)

---

## 3. 本轮新增的运行机制

仓库新增 **Context Continuity Layer**，用于解决 ChatGPT / Codex 多会话之间的状态继承：

```text
Conversation
→ Checkpoint
→ Topic State
→ Context Router
→ New Task
```

核心规则：

- Chat 是临时计算过程，不作为长期状态数据库；
- Checkpoint 只记录相对此前状态的 Delta；
- Topic 保存某个长期主题的最新有效状态；
- 新任务采用 Progressive Context Loading，不默认扫描全仓库；
- 没有长期变化就不沉淀 Checkpoint。

相关 Topic：[`T-004`](topics/T-004-context-continuity.md)

---

## 4. 新任务默认恢复顺序

```text
1. AGENTS.md
2. REPOSITORY_STATE.yaml
3. context/CURRENT.md
4. context/TOPIC_INDEX.md
5. 与任务最相关的 1–3 个 Topic
6. 信息不足时，再读：
   Question / Hypothesis / 最近 Checkpoint / Research / Evidence
```

Research Runner Heartbeat / Weekly Synthesis 仍需继续读取 `ops/research-runner.md`，并遵守其中的专项读取、写权限与验收协议。

### 独立学习流｜Official Engineering Knowledge

仓库另有一条独立的官方工程知识学习流，协议见 [`ops/official-engineering-learning.md`](../ops/official-engineering-learning.md)，候选队列见 [`learning/official-engineering/source-queue.md`](../learning/official-engineering/source-queue.md)。它只负责发现、筛选和支持人类理解 OpenAI / Anthropic 官方工程资料；`SELECTED`、`HUMAN_UNDERSTOOD`、`APPLIED` 和知识卡写入都需要研究者确认。它不修改 Research Runner、正式 Problem、Hypothesis、Evidence、JUDGMENTS 或 PRINCIPLES。

### 信息源体系｜Research Source System v0.1

仓库新增 [`research/source-registry.yaml`](../research/source-registry.yaml) 与 [`ops/research-source-system.md`](../ops/research-source-system.md)，用于把模型厂商、开源基金会 / 社区、算力基础设施、企业云和前沿工程社区纳入同一套**按问题选择、按观察面取证、按成熟度区分**的来源机制。它不建立新的研究主线，也不要求每次 Heartbeat 遍历全部来源；Research Runner 仍只推进一个 Evidence Gap。

已用 Apache SkyWalking AI Sessionizer 做样本验证：该对象通过项目文档、设计页、数据格式、版本、PR / Issue 和工程博客被发现，并关联到 E1 / E4 / G4、RP-006 / RP-003 / RP-004 与 T-001 / T-003。验证记录见 [`research/source-validation/skywalking-ai-sessionizer.md`](../research/source-validation/skywalking-ai-sessionizer.md)。

---

## 5. 当前不要做

- 不全仓 Topic 化；
- 不补录所有历史会话；
- 不把 CURRENT 扩成 PROJECT_CONTEXT；
- 不把 Topic 变成所有历史内容汇总；
- 不为了路由引入向量数据库或外部服务；
- 不把 Context Runtime / Action Runtime 等 candidate mechanism 提前升级为既定架构层。

---

## 6. 最近关键变化

- 2026-10-14：脱敏 Field Signal 触发“AI 智能烟囱”与跨 Agent 的 Business Action 复用问题。已纳入 RP-002-02 / H-RP002-06 条件性补充，并区分能力关系图与 Runtime 执行循环；见 [CP-20261014-001](checkpoints/2026-10/CP-20261014-001-ai-intelligence-silo-action-reuse.md)。不改变 RP-002-01 人工前沿与 Runner。

- 2026-10-09：在 RP-002-02 × RP-004 × RP-006 交叉处新增 `H-RP002-07｜Enterprise Control Anchors`：提出 AI 可能吸收 Cognitive / Interaction / Adaptive Coordination，而 SoR、Policy、Durable Workflow、Human Responsibility 分别承担 Reality / Constraint / Commitment / Accountability Anchor；当前仅为待验证假设，不改变 Frontier。
- 2026-09-23：新增 RP-002-04，区分 World Model 与 Task Context。
- 2026-09-23：建立最小 Context Continuity Layer，使跨会话状态可由 Git 恢复。
- 2026-09-23：新增 `REPOSITORY_STATE.yaml`，显式区分 human frontier、automation frontier 与 context maintenance 三个运行面。

最近 Checkpoint：[`CP-20260923-001`](checkpoints/2026-09/CP-20260923-001-context-continuity-layer.md)
