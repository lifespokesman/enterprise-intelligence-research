---
checkpoint_id: CP-20261217-001
date: 2026-12-17
source: "Cognitive Reframing → Working Hypothesis → Incremental Repository Update（非公开证据）"
primary_topic: T-002
related_topics:
  - T-001
related_questions:
  - RP-006
  - RP-002-02
  - RP-002-04
  - RP-004
related_hypotheses:
  - H-RP006-04
  - H-RP002-06

# Trigger

当 Agent 成为企业软件的主要操作者之一，既有面向人操作的业务系统是否仍能支撑新的工作组织方式，以及企业应如何判断复用、接入适配、人机工作空间和业务应用扩展 / 重构的边界。

本轮输入是抽象的研究命题，不包含客户名称、内部系统、非公开数据或项目证据。

# Delta

## 新增认识

1. 在 RP-006 已有 Business Task → Runtime Pattern 之上，增加既有业务应用演化的四维诊断：Business World Representation、Business Execution、Agent Accessibility、Human-Agent Collaboration。
2. 将最小充分建设路径整理为 Existing Application Reuse、Agent Access Adaptation、AI Native Workspace、Business Application Extension / Reconstruction；四者可组合，不对应预设独立平台。
3. 明确 Business Application、Agent、Harness、Workflow、SoR、Workspace 是可交叉的执行与承载关系；Agent Run 完成、工具调用成功与正式业务验收仍需分开记录。

## 工作假设与反例

- H-A：已有可信业务能力时优先验证 Agent 复用；反例是接口耦合、安全和维护成本使局部重构更合理。
- H-B：业务能力完整但缺少委托、监督、核验与责任机制时，可增加嵌入式或旁路 AI 工作空间；反例是既有 AI/Workflow/UI 改造已足够，工作空间反而复制状态。
- H-C：业务对象、事实、规则、正式状态或执行能力缺失时，需要扩展 / 重构业务应用；反例是缺口其实只在接入契约或治理配置。

这些是假设与验证设计，不是公开 Evidence、Enterprise Outcome、正式 Hypothesis ID、Judgment 或 Principle。

# Decision / Scope

- 归属 RP-006 §15；RP-002-02 继续持有 Business Action 与受治理执行，RP-002-04 持有 World Model → Task Context，RP-004 持有 Authority / Accountability。
- 不新增 Research Problem、Problem Family、Topic、平台层或独立 AI 应用范式。
- 不修改 Human Frontier、Research Runner、`REPOSITORY_STATE.yaml`、`NOW.md` 或正式原则。

# Open Questions

1. 四个评估维度能否稳定预测最小充分建设路径，而不把已有应用能力重复包装成 AI 组件？
2. 在相同业务结果与治理约束下，Agent 接入、工作空间和应用重构的长期维护成本何时超过复用收益？
3. Agent Run 成功与业务验收分离时，正式状态、责任确认和审计证据应如何关联？
4. 哪些高频确定性任务应由传统软件 / Workflow 保持主导，哪些协同缺口确实需要 AI 原生工作空间？

# Next

沿用 RP-006 §13 双任务对照，加入能力缺口、权威状态、协同负担和维护成本记录列，并加入传统 Workflow / 嵌入式 AI 负例。验证前不创建 Evidence Card，不升级 H-RP006-04 / H-RP006-05，不改变 Frontier 或 Runner。
