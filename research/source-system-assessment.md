# 信息源体系评估与最小调整

日期：2026-12-19

## 1. 现有机制的有效部分

仓库已经具备四个不应重复建设的基础：

1. `Problem → Evidence → Finding → Hypothesis` 的问题驱动闭环；
2. Research Runner 对 Primary Source、Counter Evidence、Boundary Condition 和 `NO_MATERIAL_UPDATE` 的约束；
3. Industry Roadmap 以 E/G 长期问题组织厂商、产品和案例，而不是把厂商当成研究主线；
4. Official Engineering Learning Stream 对 OpenAI / Anthropic 官方工程资料有独立的来源核验和人工理解边界。

因此，本次不重写 Research Loop，也不把每个开源项目建立成新的 Topic 或 Research Problem。

## 2. 识别出的缺口

| 缺口 | 影响 | 最小修正 |
|---|---|---|
| 信息源注册分散在学习队列、Industry 说明和临时研究记录中 | 无法知道哪些来源属于哪个研究问题，也无法维护开放的初始样本 | 新增 `research/source-registry.yaml` |
| 研究对象与观察面没有分开 | RFC、Issue、PR、Release 和 Roadmap 容易被混成同一类“新闻” | 新增 observation surface 与成熟度标签 |
| Heartbeat 只有证据优先级，没有来源选择和差异化周期 | 容易回到遍历厂商 Blog / Release 的低价值节奏 | 新增按 Gap 过滤、最多 3 个对象 / 3 个观察面的选择规则 |
| 计划、实验、已实现和宣传的边界只在个别研究中人工处理 | 路线图或产品主张可能被误写成 Product Fact | 将 `implemented / experimental / planned / claim_only / unavailable / contradictory` 写入协议 |
| 传统基础设施的 AI 化没有可复用的验证路径 | 可能只看到模型厂商，错过可观测性、调度、数据和治理项目的机制变化 | 用 SkyWalking AI Sessionizer 完成多观察面样本验证 |

## 3. 最小调整方案

- `research/source-registry.yaml`：登记五类来源、可维护的 seed objects、观察面、问题标签、追踪周期和去重规则；
- `ops/research-source-system.md`：定义注册、匹配、选择、证据提升、访问限制和停止条件；
- `research/RESEARCH_STATE.yaml` 与 `REPOSITORY_STATE.yaml`：只登记协议路径和运行模式，不复制浏览历史；
- `ops/research-runner.md`：增加一个信息源选择入口，保留原有 Heartbeat 写权限和 Evidence 规则；
- `research/source-validation/skywalking-ai-sessionizer.md`：记录发现、机制、成熟度、研究关联和后续最小验证。

## 4. 有意保持不变的部分

- 不把信息源清单变成新的研究主线；
- 不要求每次 Heartbeat 遍历全部来源；
- 不自动把来源观察升级为 Evidence、Hypothesis、Judgment 或 Principle；
- 不把 Apache SkyWalking AI Sessionizer 直接提升为新的 Layer、Platform 或 Runtime；
- 不替换现有 Official Engineering Learning Stream，也不把它扩展成所有厂商的第二运行态。

## 5. 验收标准

本轮以以下结果作为最小通过条件：

- 注册表可解析，并能通过标签把 SkyWalking 匹配到 E1 / E4 / G4；
- 协议明确要求先问题后来源、先机制后工程，并区分实现阶段；
- Runner 仍只推进一个 Evidence Gap，且没有扩大写权限；
- SkyWalking 样本至少经过项目文档、设计、版本和开发信号四类观察面；
- 仓库一致性检查、YAML 解析和 `git diff --check` 通过。
