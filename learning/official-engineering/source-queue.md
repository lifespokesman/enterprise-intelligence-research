# Official Engineering Source Queue

Protocol: [`ops/official-engineering-learning.md`](../../ops/official-engineering-learning.md)

Queue status: pilot; no item is marked `HUMAN_UNDERSTOOD` or `APPLIED`.

> 本表是官方工程资料候选入口，不是论文 Evidence Index。日期和标题只在来源核验后登记；无法稳定取得日期的资料明确保留 `NEEDS_REVIEW`。

## Status legend

`DISCOVERED` = 发现但尚未完成 AI 分析；`AI_ANALYZED` = 已核验并完成机器侧价值分析；`SELECTED` / `READING` / `HUMAN_UNDERSTOOD` / `APPLIED` = 需要研究者推进；`NEEDS_REVIEW` = 来源、日期、解释或确认存在问题；`ARCHIVED` = 已去重、低增量或已被其他卡片覆盖。

## Queue

| ID | Publisher | Verified title | Official URL | Published / version | Axes | Source verification | AI priority | Status | Why now / candidate bridge |
|---|---|---|---|---|---|---|---|---|---|
| OE-001 | Anthropic | *Building Effective AI Agents* | <https://www.anthropic.com/engineering/building-effective-agents> | 2024-12-19 | Agent / Workflow; Tool Calling | 页面标题、正文与 `datePublished` 已核验；页面提示部分工具 landscape 已变化 | P1 | AI_ANALYZED | 恢复 workflow 与 agent 的机制边界，以及“先用最简单可组合方案”的适用条件；可候选关联 RP-006 / RP-002，但不能把厂商经验直接升级为原则 |
| OE-002 | OpenAI | *A practical guide to building agents* | <https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf> | 2025-04-07（PDF CreationDate；页面发布日期未单列） | Agent / Workflow; Evaluation / Security | PDF 可访问；首页标题和目录已核验；日期来自文件元数据，需在后续页面核验时保持该说明 | P1 | AI_ANALYZED | 提供 agent 定义、何时构建、设计基础和 guardrails 的官方指南；适合与 OE-001 对读，Research Bridge 仅作为候选 |
| OE-003 | Anthropic | *Effective context engineering for AI agents* | <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents> | 2025-09-29 | Prompt / Context | 页面标题、正文与 `datePublished` 已核验 | P1 | AI_ANALYZED | 直接补充 Context 的有限性、动态整理和 context rot；候选关联 T-001 / RP-002-04；先完成人类机制理解再决定是否进入研究 |
| OE-004 | Anthropic | *Writing effective tools for AI agents—using AI agents* | <https://www.anthropic.com/engineering/writing-tools-for-agents> | 2025-09-11 | Tool Calling; Evaluation / Security | 页面标题、正文与 `datePublished` 已核验；页面显示标题短版为 “Writing effective tools for agents — with agents” | P1 | AI_ANALYZED | 解释面向非确定性 Agent 的工具契约、返回上下文、token 效率和评估；候选关联 T-002 / RP-002-02 |
| OE-005 | Anthropic | *Scaling Managed Agents: Decoupling the brain from the hands* | <https://www.anthropic.com/engineering/managed-agents> | 2026-04-08 | Harness / Runtime; Agent / Workflow | 页面标题、正文与 `datePublished` 已核验 | P1 | AI_ANALYZED | 提供 session / harness / sandbox 的解耦和稳定接口视角；可挑战“harness 是固定实现”的假设，候选关联 RP-006 |
| OE-006 | OpenAI | *Harness engineering: leveraging Codex in an agent-first world* | <https://openai.com/index/harness-engineering/> | 待官方页面日期复核 | Harness / Runtime; Skills; Evaluation / Security | 标题和正文可由官方页面读取；当前网络路径未稳定取得发布日期，禁止凭记忆补日期 | P1 | NEEDS_REVIEW | 文章涉及 repository knowledge、progressive disclosure、可执行约束和反馈回路；待日期核验后再进入 AI_ANALYZED / SELECTED |
| OE-007 | Anthropic | *How we contain Claude across products* | <https://www.anthropic.com/engineering/how-we-contain-claude> | 2026-05-25；更新 2026-06-06 | Agent / Workflow; Evaluation / Security; Harness / Runtime | 页面标题、正文、`article:published_time` 与 `article:modified_time` 已核验 | P1 | AI_ANALYZED | **FOUNDATIONAL**：按产品能力与用户信任边界选择 ephemeral container、HITL sandbox 或 sealed VM；补充 egress、未信任配置、工具返回和持久记忆的攻击面。候选关联 T-002 / RP-002-02；建议精读至三种隔离模式与失败案例，停止于能说明“边界在哪里、谁承担监督” |
| OE-008 | Anthropic | *Harness design for long-running application development* | <https://www.anthropic.com/engineering/harness-design-long-running-apps> | 2026-03-24；更新 2026-03-24 | Harness / Runtime; Agent / Workflow | 页面标题、正文、`article:published_time` 与 `article:modified_time` 已核验 | P1 | AI_ANALYZED | **FOUNDATIONAL**：补充长运行 Agent 的状态恢复、任务切片与反馈回路设计；相对 OE-005 聚焦应用开发 harness 的持久化和可恢复性。候选关联 RP-006；建议短读架构变量，停止于能列出恢复与维护成本 |
| OE-009 | Anthropic | *Introducing advanced tool use on the Claude Developer Platform* | <https://www.anthropic.com/engineering/advanced-tool-use> | 2025-11-24；更新 2026-03-16 | Tool Calling; Context; Evaluation / Security | 页面标题、正文、`article:published_time` 与 `article:modified_time` 已核验 | P2 | AI_ANALYZED | **UPDATED**：围绕 tool search、programmatic tool calling 与 tool use examples 讨论工具发现、上下文预算和调用编排；与 OE-004 有重叠，保留作可选对照。候选关联 T-002；建议只读机制图和限制，停止于能比较“工具契约”与“工具发现/编排” |
| OE-011 | Anthropic | *Multiagent orchestration* | <https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration> | 2026-10-09（官方 release notes 首次列出 dynamic workflows）；版本 `multiagent_20261001` | Multi-Agent; Agent / Workflow; Harness / Runtime; Evaluation / Security | 文档标题、正文、动态 workflows / subagents / advisor 的配置与限制已核验；发布日期依据官方 2026-10-09 release notes，文档页未暴露独立发布日期 | P1 | AI_ANALYZED | **NEWLY_PUBLISHED**：把多 Agent 协作拆成持久 subagent thread、后台 dynamic workflow run 与一次性 advisor consultation，并明确上下文隔离、线程生命周期、代理版本 pinning、MCP / sandbox 继承和 session budget 边界；相对 OE-001、OE-005 增加了平台化编排与治理约束。候选关联 T-001 / T-002 / RP-006，但不把 `multiagent` 当成稳定架构层 |

| OE-010 | Anthropic | *Redesigning source control at Anthropic* | <https://www.anthropic.com/engineering/redesigning-source-control> | 2026-10-13；更新 2026-10-15 | Harness / Runtime; Agent / Workflow; Evaluation / Security | 页面标题、正文、Published 与 Updated 已核验；官方索引列为最新工程文章 | P1 | AI_ANALYZED | **NEWLY_PUBLISHED**：以 agent-scale monorepo 为背景，说明在线客户端、server-side source control APIs、稀疏/虚拟 checkout、无锁增量 changeset、分层缓存、语义审查和可观测性如何共同降低 agent/job 基础设施瓶颈；候选关联 T-003 / RP-006 / T-002，但 Scion 明确只适合极大规模场景，不能直接当企业通用架构 |

## Reading recommendation

建议先由研究者选择一组最小对读：`OE-001 → OE-003 → OE-004`，分别理解 agent/workflow、context 和 tool 机制。`OE-002` 作为 OpenAI 的设计指南对照，`OE-005` / `OE-006` 在需要 Harness / Runtime 时再读。推荐不等于 `SELECTED`；研究者需在一次会话中明确选择，并按协议完成 Part E。

## Candidate Research Bridges

以下只是待人工判断的映射，不是 Evidence：

- OE-003 → T-001 / RP-002-04：Context 的动态组装、有限注意力与任务相关性是否补充现有 Task Context 假设？
- OE-004 → T-002 / RP-002-02：面向 Agent 的 tool contract、schema、权限和评估是否提供 Governed Capability Contract 的候选机制或反例？
- OE-005 → RP-006：Session / Harness / Sandbox 的接口解耦是否挑战固定 Harness / Runtime 边界？
- OE-001 / OE-002 → RP-006：Workflow 与 Agent 的适用条件是否能形成可验证的选择变量？
- OE-007 → T-002 / RP-002-02：按用户类型与能力边界选择容器、HITL sandbox 或 VM，是否能补充 Governed Capability 的责任与隔离变量？
- OE-008 → RP-006：长运行应用的恢复、持久状态与反馈回路，是否要求把 Harness 视为可恢复控制系统而非单一提示模板？
- OE-009 → T-002：工具发现与程序化调用对 token 成本、权限边界和可观测性的影响，是否挑战仅以 schema 定义 Governed Capability 的做法？

只有当研究者完成 Part E、指出具体假设影响并提出公开验证方式时，才可将某一桥接候选提交给原有 Research Runner 评估。不得自动创建 Evidence Card。

## Queue maintenance

- 定期任务只更新本表；发现没有实质增量时写 `NO_MATERIAL_UPDATE`，不添加重复条目。
- 同一机制的新版本优先更新现有 ID 的来源核验和版本字段；除非内容发生实质分叉，不新建 ID。
- 被选中的条目由研究者在本表更新为 `SELECTED`，开始阅读时更新为 `READING`；状态变化应在同一 PR 中说明人类动作。
- 人类确认后的知识卡链接写回该行；自动任务不得创建链接指向的卡片。

## Latest watch (2026-10-12)

- 本轮状态：`FOUNDATIONAL` 2 篇（OE-007、OE-008）、`UPDATED` 1 篇（OE-009）；未核验到 2026-10-09 之后新发表且值得新增的资料。OpenAI 官方页面本轮 TLS 不稳定，OE-006 继续保留 `NEEDS_REVIEW`。
- 主推荐：OE-007。`SOURCE_CLAIM`：Agent 能力扩大时应通过限制可达环境来压缩 blast radius；`SOURCE_MECHANISM`：三种隔离模式分别把代码执行放入 ephemeral container、带 OS sandbox 的 HITL 环境或 sealed VM，并用文件系统边界、egress proxy、配置延迟解析和工具返回检查降低风险。`AI_EXPLANATION`：安全边界的关键不是“模型是否听话”，而是模型即使偏离也无法跨越的可达性。`RESEARCH_INFERENCE`：这为 T-002 / RP-002-02 提供责任主体、权限授予和审计边界的候选变量，尚非 Evidence。
- 学习自测：①为什么 claude.ai 的 server-side container 不能直接迁移给本地知识工作者？②“允许 api.anthropic.com”为什么仍可能造成数据外泄，代理如何修复？③项目启动前解析本地配置为何应被视为外部输入？前置知识为 sandbox / VM / egress、prompt injection 与 capability security；只有研究者回答并记录 HUMAN_TAKEAWAY 后才能推进状态。
- 暂不主推荐：OE-008 需要先理解 OE-005 的 session / harness / sandbox 解耦；OE-009 与 OE-004 的工具契约内容部分重叠，保留为短读对照。
- 候选池变化：新增 OE-007–OE-009；未修改既有条目状态，未创建知识卡，未标记 `HUMAN_UNDERSTOOD` 或 `APPLIED`。



## Watch 2026-12-07｜上传检查的真实覆盖边界

### 1. 本周最值得学习的问题

`AI_EXPLANATION`：一个返回 allow/deny 的安全 hook，在哪些入口、配置与故障条件下才真正阻止数据进入模型或存储？

本轮定向检查 OpenAI / Anthropic 官方工程索引及开发者更新日志；不是全站文档版本差异扫描。去重包含本地历史队列 OE-001–025、历史保留编号 OE-012–018，以及尚未合并的 PR #33 中 OE-026/027。未搬入历史未提交内容。

### 2. 唯一主推荐

| ID | Publisher | Verified title | Official URL | Published / version | Axes | Verification / last checked | Priority | Status |
|---|---|---|---|---|---|---|---|---|
| OE-028 | Anthropic | File checks (beta) | <https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks> | beta；2026-12-04 官方 release notes 宣布；文档未列独立发表或更新时间 | Evaluation / Security; Context | 2026-12-07：标题、正文、beta 状态及 release notes 核验 | P1 | AI_ANALYZED |

分类：`NEWLY_PUBLISHED` 指 12-04 功能文档发布通知，并非声称本周发表。更新日期未知，不标 UPDATED。日期依据：<https://platform.claude.com/docs/en/release-notes/overview>。

**Part A｜Source Understanding**

- `SOURCE_CLAIM`：文档解决企业在文件进入 Claude 或存储之前，以自有安全服务器作出上传判定的问题；明确表示检查只覆盖部分入口，无法阻止蓄意绕过。
- `SOURCE_MECHANISM`：文档以成员附件上传为流程例子，说明元数据、敏感标签与身份进入 file frame，安全服务器作出裁决；另列项目、连接器与文本路径的覆盖差异。
- `AI_EXPLANATION`：论证链是上传入口 → 可见信息 → 同步等待 → 裁决 → 覆盖例外；它没有证明企业全渠道 DLP、业务授权或安全规则准确率。

**Part B｜Mechanism Reconstruction**

- `SOURCE_MECHANISM`：命中检查条件的附件先检查大小、读取标签，发送 file frame 并等待判定；全文仅在相应开关打开时发送。allow 继续，deny 拒绝该次上传。无响应依赖 Failure handling。文本形式进入的代码/纯文本可能绕开 file check，即使上传副本被拒绝也不能保证文本被拦截。
- `AI_EXPLANATION`：这里是数据入口处的同步闸门，不依赖模型推理判断权限；依赖平台路由、外部规则服务器与配置，不能由 prompt 指令替代。处理耗时也进入用户上传延迟。
- 配置对读 <https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration>：`SOURCE_MECHANISM`：shadow 不阻断；抽样外流量不检查；旧服务器可能允许未知 file frame；测试连接只发 prompt，不能证明能处理文件。

**Part C｜Architecture Variables**

- `RESEARCH_INFERENCE`：应分别测入口覆盖、裁决准确率、等待延迟、误拒率、外部内容暴露、配置权限及日志关联能力。有效条件是入口受覆盖、检查开启、执行裁决且命中 rollout/role 范围、服务支持文件协议。
- `SOURCE_MECHANISM`（配置文档）：Block 模式也有平台无法读取组织资格时文件不经检查的例外，因此不能把 fail closed 理解为所有故障下绝对关闭。
- `RESEARCH_INFERENCE`：长期约束候选是控制点必须覆盖实际数据路径并明确故障语义；beta 入口清单、开关与帧格式属于当前产品实现，不是稳定架构层。替代方案是现有受控文档入口、DLP 或限制连接器；需比较覆盖率和维护负担，未有公开结果证明哪一种最佳。

**Part D｜Enterprise Translation**

- `RESEARCH_INFERENCE`：Context 的输入路径、Governance 的判定规则、平台执行点可作职责映射，不要求建立独立平台。它能帮助审视治理覆盖，不能直接证明 Business Action 的提交权限、幂等或业务状态约束。

**Part E｜Human Learning Packet**

- `AI_EXPLANATION`：掌握四点：数据路径覆盖；策略判定与执行区别；元数据检查与全文检查区别；shadow/抽样/故障语义。前置知识：HTTP 请求、同步 hook、文件与文本路由、fail open/closed。
- 三个自测问题：①同一份代码作为附件与粘贴文本进入，为何可能得到不同检查结果？②连接测试成功且 Block 开启，为何仍不能证明文件策略生效？③只送敏感标签与发送全文，各自能判定什么、增加什么暴露与维护成本？
- 建议精读 20–30 分钟并画出覆盖/不覆盖两条路径，再用自己的话解释判定、执行和故障边界；能回答三个问题即可停止，无需阅读全部 Admin API。
- `HUMAN_TAKEAWAY`：尚未形成，等待研究者回答；不推进人类学习状态。

**Part F｜Candidate Research Bridge**

- `RESEARCH_INFERENCE`：candidate → T-001 / RP-002-04、T-002 / RP-002-02。相对沙箱资料新增数据入站与多路由覆盖反例，可收窄“统一 hook 已意味着完整治理覆盖”的候选解释；不声称现有正式假设持有该强命题，不改写假设。
- 待验证：相同内容走附件、文本、连接器、抽样外路径时，统一策略能否产生一致的拒绝与审计结果？公开方向：基于公开协议构造合成路由与裁决服务，注入超时/未知帧，记录覆盖率、漏检、延迟及日志；区分模拟验证与真实产品验证。只登记候选，不写 Evidence。

### 3. 可选参考资料

仅一份配置对读：*Configure Inference hooks*（上方官方 URL），当前版本无单独日期，不认定 UPDATED。短读 10 分钟，聚焦故障处理、旧协议兼容和测试盲点；适合准备集成或评估控制有效性时使用，不另建重复 ID。

### 4. 暂不推荐资料及排除原因

- OpenAI 12-04 Admin API 组织设置：<https://developers.openai.com/api/docs/changelog>，有新功能通知，但本轮机制/架构增量偏低，不登记。
- Anthropic Terraform beta、OpenAI Health alerts 已在 12-04 运行评估，不重复收录。
- *Inside the Codex sandbox* 与 *Migrating our Messages API to Rust* 已在 PR #33；本轮核验该 PR open、未合并，不重新分配 ID。
- 两家工程索引未见晚于上轮且比本轮主文更合适的新增文章；不外推为全站无更新。

### 5. 候选池变化

评分 1–5；Learning Cost 越高越费力。

| Candidate | Relevance | Mechanism Depth | Architecture Value | Novelty | Learning Cost | Decision |
|---|---:|---:|---:|---:|---:|---|
| File checks (beta) | 5 | 4 | 5 | 4 | 2 | 主推荐；新增 OE-028 |
| Configure Inference hooks | 5 | 5 | 5 | 3 | 3 | 配置对读，不独立登记 |
| OpenAI Admin API 设置更新 | 3 | 2 | 2 | 2 | 1 | 不收录 |

新增 NEWLY_PUBLISHED 1，FOUNDATIONAL 0，已证实 UPDATED 0；新增 NEEDS_REVIEW 0。既有学习状态不变。

### 6. 下一步学习建议

先画两种内容路由并回答三个自测问题，再决定是否需要配置对读。无知识卡写入，无正式研究或 Runner 状态变化；Research Bridge 仅为候选。
