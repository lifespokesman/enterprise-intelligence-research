---
topic_id: T-002
title: Business Action & Governed Capability
status: active
updated: 2026-10-20
keywords:
  - action
  - capability
  - tool
  - command
  - workflow
  - policy
  - approval
  - audit
related_topics:
  - T-001
  - T-003
related_questions:
  - RP-002-02
related_hypotheses:
  - H-RP002-06
  - ST-RP002-01
---

# Scope

本 Topic 负责恢复：

> 当 Agent 不只是理解企业世界，而需要创建任务、修改状态、发起审批、调用系统和产生真实副作用时，企业应如何提供稳定、受治理、可审计的行动能力？

---

# Current Questions

1. Agent 时代真正新增的 Action 机制是什么，哪些只是既有 Application Service / Command / Workflow 的重表达？
2. 长期稳定资产更可能是独立 Action Runtime、Governed Capability Contract，还是 Policy + API / MCP Schema？
3. 哪些风险、跨系统协调和多调用者复用阈值，足以让显式 Capability Contract 产生净价值？
4. Agent Identity、Delegated Authority、Policy、Approval、Audit、Provenance 应分别由谁承担？
5. 多 Agent / 多部门出现的 Capability / Action Silo，何时值得通过共享契约治理，何时只是正常领域边界？

---

# Current State

当前有效认识：

- DDD Application / Domain Service、CQRS Command 与 Workflow / Durable Runtime 已经承担 Business Action 的大量业务语义和可靠执行职责。
- Agent 时代新增或显著强化的主要是**模型控制调用的治理边界**：Identity、授权范围、Schema、State Constraint、Approval、Validation、Audit、Provenance 等。
- Palantir Ontology Action 提供了“对象 / 状态绑定 + 提交条件 + 权限 + 执行绑定 + Action Log”的强样本，但不能据此证明行业必须存在独立 Agent Action Runtime。
- 当前战略候选判断是 **Governed Capability Contract** 可能比“独立 Action Runtime”更稳定；但它仍只是候选概念。
- 跨系统副作用、补偿、幂等、长时运行仍主要需要 Workflow / Durable Runtime 一类工程机制。
- 简单、低风险、单系统、可逆 CRUD 可以继续由 Domain API / Command + Tool Schema 承担。
- **2026-10-20 Working View（未验证）**：应用/API 可由 AI 快速生成不等于可进入组织正式运行；最小可信接入还须实现 IAM/Delegation、Workflow、待办/通知、Deep Link、业务状态对账、幂等和可测试的集成契约。此问题不等同于新增 Action Runtime，已有领域平台可能已充分。
- **2026-10-14 Working View（未验证）**：Agent 多样化可能带来 Context / Semantic / Capability / Governance 多维重复；共享 Action 的价值是跨调用者统一**业务变更语义、授权与执行结果**，而不是把 MCP/API 换名。Governance 横贯多个层面；不预设 Silo 必然分阶段迁移。
- **2026-12-17 Working View（未验证）**：当 Agent 成为既有业务软件的操作者之一，先按 Business World Representation、Business Execution、Agent Accessibility、Human-Agent Collaboration 诊断能力缺口；已有 Domain API / Command / Workflow / SoR 优先复用，Agent 接入、人机工作空间与业务应用扩展按缺口选择。该视角不改变 Business Action 的权威边界，也不预设独立 AI 应用或 Action Runtime。

---

# Decisions

- 不把 Business Action Layer 自动升级为新的长期固定架构层。
- 不再通过堆更多厂商清单证明观点，下一步优先工程验证。
- 需要同时保留替代假设：`Agent Identity + Policy Engine + 通用 API / MCP Schema` 可能已足够。

---

# Linked Research

- `research/problems/RP-002-02-business-action-layer.md`
- `research/RESEARCH_STATE.yaml`
- Evidence：E-001 ～ E-021
- Active Hypothesis：H-RP002-06
- Strategic Thesis Candidate：ST-RP002-01

---

# Open Gaps

- 真实多 Agent、跨团队 API 演进下，显式契约的治理收益是否大于维护成本？
- 权限撤销、并发、重复提交、部分失败时，两条路线差异多大？
- 主流平台未来是否持续强化显式 Capability / Action contract，还是逐步被通用 Policy + API 吸收？

---

# Recent Changes

- **2026-10-20**：补充 AI 生成应用的身份/委托、流程、待办、通知、深链、状态对账与故障恢复的**标准应用集成契约**假设；先复用 IAM/BPM/SoR/应用服务，按成本与正确性验证，**不新建平台层**。见 [RP-002-02 §21](../../research/problems/RP-002-02-business-action-layer.md) 与 [CP-20261020-001](../checkpoints/2026-10/CP-20261020-001-application-semantic-task-path-selection.md)。

- **2026-10-14**：将“AI 智能烟囱”路由到现有 RP-002-02（H-RP002-06 refinement）；区分 Context / Semantic / Action / Governance 并列诊断维度、广义 Capability 与状态变更 Action，以及能力关系图和实际调用循环；见 [CP-20261014-001](../checkpoints/2026-10/CP-20261014-001-ai-intelligence-silo-action-reuse.md)。
- **2026-12-17**：关联 RP-006 §15，补充既有业务应用在 Agent 时代的四维能力缺口诊断与四种最小充分建设路径；保留传统 Workflow / 嵌入式 AI / 复用既有 API 的反例，不改变 Runner Frontier。见 [CP-20261217-001](../checkpoints/2026-12/CP-20261217-001-agent-oriented-enterprise-application-evolution.md)。

- 2026-09-18 ～ 2026-09-20：研究从“Business Action Layer 是否需要存在”收敛到“治理边界是否需要显式契约”，并形成 ST-RP002-01。
- 当前 Research Runner v0.4 正围绕该 Topic 的工程验证试运行。

---

# Next

> 寻找可运行公开实现或小型可审计仓库，加入并发、重复提交、权限撤销和部分失败注入，对比通用 API + Policy 与显式 Governed Capability Contract。

同时，在 RP-006 §15 的同任务对照中记录业务动作的正式状态、授权、验收和审计是否被既有 Domain API / Workflow / SoR 充分承载，避免把 Agent 接入或工作空间误当成新的 Business Action 权威。

---

## 2026-10-09｜Business Task 与 Agent 执行控制边界（探索性增量）

**当前工作判断，非已验证原则：** Business Task 是一个用于澄清业务结果、验收、责任和跨执行者状态的**需求侧分析对象**，不应因它有解释力就升级成独立 Task Platform。原有 Domain Service / Command / BPM / System of Record 仍承担正式业务状态和确定性流程；Agent 的规划、委派或工具调用不自动取得业务批准权。

与 [RP-006 增量 §12](../../research/problems/RP-006-enterprise-agent-harness-runtime.md) 关联：一个 Business Task 可能跨多个 Agent Run、Session、Workflow Instance 与人工审批；但简单查询或局部 AI 审核场景不需要统一任务控制层。判断独立任务治理是否有净收益，首先检查既有 BPM/SoR 能否提供任务相关性、权限、状态、证据、幂等与验收。

**开放缺口**：跨系统高风险长任务中，Business Task 的权威状态到底由谁持有？Agent Run 完成与业务验收之间怎样关联？该增量 `related_to RP-006 / RP-004`，不修改 H-RP002-06 的条件性契约结论、不修改 Runner Frontier。

---

## 2026-10-14｜多 Agent 共享能力的条件性边界

- 不新增“Agent Silo” Problem Family：核心差量是 Business Action 的跨调用者复用问题；详见 [RP-002-02 §20](../../research/problems/RP-002-02-business-action-layer.md)。
- 不把每个查询/计算 Tool 等同于 Business Mutation Action，也不把 Action Definition / Runtime 逻辑分离理解为必须独立部署。
- 继续保留替代路线：共享 Domain API + Tool Schema + Policy；只有在真实授权/状态一致性/跨调用者演进治理净收益明确时，才进一步考虑显式 Governed Capability Contract。
- 后续采用 GAP-004 的两调用者、故障与版本演进对照验证；不修改 Runner 或人工研究前沿。
