# Postmortem：把 incident 变成可追踪的系统改进

## 一句话看懂

Postmortem（事后复盘）是 incident 结束后的结构化文档：用证据还原时间线、量化影响、区分已确认的 root cause 与 contributing factors，并产出有 owner、有截止日期、可验证的 action item；它分析系统条件，不审判个人。

## 为什么需要它（场景）

一次 SEV2 故障结束后，常见的两种结局：

- **结局 A（追责式）**："这次是谁改的配置？以后注意点。" 会议结束，大家回去继续干活。三个月后同一个故障再次发生，只是换了一个人踩坑。新同事不知道上次发生过什么，因为文档里只有一句"加强 review"。
- **结局 B（形式化）**：有人写了两页文档，写满"系统不够稳定""监控需要加强"，发到群里没人看；action item 没有 owner，两周后无人记得；下次复盘时翻出来发现一件都没做。

Postmortem 要避免这两种结局。它的核心信念是：**事故是系统允许它发生的，改进必须落到系统条件上，并且被跟踪到完成。** 它产出的不是一篇报告，而是一组带负责人和日期的工程任务。

## 核心概念逐个讲

### Blameless culture（无责文化）

| 指责式 | Blameless |
| --- | --- |
| "谁干的？" | "什么条件允许它发生？" |
| "某人犯了错" | "系统允许了这个错误" |
| 惩罚个人 | 改进系统 |
| 隐藏信息 | 公开学习 |
| 不敢说话 | 心理安全 |

需要澄清一个常见误解：**Blameless 不是"不追究事实"**。事实要精确到命令、时间、change；只是结论指向系统条件：为什么这个操作没有护栏、为什么 alert 没提前、为什么测试没覆盖。

为什么必须无责？因为点名批评会让下一场 incident 的信息在发生时就消失——人会隐藏自己刚做的变更、不敢承认误操作、不愿意提供日志。最终团队失去的是发现真实原因的能力。

### 什么事件需要 Postmortem

满足任一条，就应做 Postmortem：

- SEV1 / SEV2（团队若用 P1/P2 命名，按固定映射等价处理）；
- customer-facing 故障超过 15 分钟；
- 数据丢失或 security incident；
- 差一点造成严重后果的 near-miss（险兆事件）；
- 从未见过的新 failure mode；
- 需要非常规手段才恢复的事件。

小 incident 也值得快速 Postmortem，它们往往暴露同一类模式。不要等大事发生才复盘——那时已经太晚。

### Timeline

| 阶段 | 时间 | 做什么 |
| --- | --- | --- |
| Day 0 | incident 发生时 | 保留现场与时间戳 |
| Day 1–2 | 发生后 1–2 天 | 建文档、拉证据、写初稿 |
| Day 3–5 | 发生后 3–5 天 | postmortem meeting（60 分钟） |
| Day 5–7 | 一周内 | 定稿、建 ticket、publish |
| Week 2+ | 之后 | action item 执行与验证 |
| 每季度 | 跨事件 | 看跨 incident 模式，而不是逐篇重读 |

### Root cause 与 contributing factors

这是复盘里最容易混淆的一组概念：

- **Root cause**：被证据确认的、去掉它故障就不发生的条件。确认方式只有两种：复现，或用单一 change 隔离。
- **Contributing factors**：让故障更容易发生或更难恢复的条件，如 alert threshold 过高、staging 流量低、rollback 慢。它们不是根因，但必须记录，因为修复它们同样有价值。
- **未确认假设**：有证据支持但还没复现的解释。只能写成 "not yet confirmed"，并列出支持/反对证据。

关键规则：**只有确认过的原因才能写进 Root Cause 和 5 Whys。** 多个假设并存时，5 Whys 停在最后一步有证据的地方，并新增"确认原因"的 action item。

关于恢复动作还有一条容易违反的规则：**Recovery action 只进 timeline，不归因。** 如果两个 action 在一分钟内先后发生，或者错误在 action 之前就已经恢复了，不能把恢复归功于其中任何一个。相关不等于因果——这是复盘中最常见的错误归因。

### Detection 与 response 分析

把"发现"和"响应"拆开分析，比笼统写"响应及时"有用得多：

- **Detection**：第一个信号是什么？alert 在 deployment 后多久触发？有没有"用户先发现"的缺口？MTTD（Mean Time To Detect，平均发现时间）能否缩短？
- **Response**：ack 用了多久？何时关联到最近 change？rollback / 切流耗时多少？communication 是否及时？哪些工具或 permission 拖慢了 action？

把 "detection gap" 和 "response gap" 写成独立小节。证据通常来自 [告警](13-告警.md) 的告警历史、[Loki logs](10-Loki日志.md) 和 [tracing](11-OpenTelemetry与Tracing.md)。

### Impact 要量化

| 维度 | 指标示例 | 口径 |
| --- | --- | --- |
| 客户 | 受影响用户数、功能、持续时长、support ticket、CSAT | 去重用户，注明估算方法 |
| 业务 | revenue loss、SLA 赔付、support cost、工程人时 | 给出单价与区间 |
| 技术 | 数据丢失、replica lag、下游过载、需人工修复的数据 | 明确是否可逆 |

写"影响了一部分用户"没有信息量。至少写到数量级、估算方法，例如"约 12,000 名用户无法下单，按客单价 × 失败订单估算损失 $45,000（±20%）"。数据缺失时给出区间和假设，而不是省略。

### Action item 的质量

一条合格的 action item 必须满足：

- 具体到可执行的 change（不是"加强意识"）；
- 有单一 owner（具体的人，不是团队名）；
- 有 due date；
- 有 ticket；
- 能验证是否生效。

按目的分三类：

| 类型 | 目的 | 例子 |
| --- | --- | --- |
| prevention | 消除故障条件 | 增加 connection pool 行为的 integration test |
| detection | 更早发现 | connection 数 alert threshold 降到 70% |
| mitigation | 缩短恢复 | 评估 canary release / 自动回滚 |

只写"加强 review""提高警惕"不是 action item，因为无法验证完成。

### Publish 与 follow-up

默认在内部分享；SEV1 或 customer-facing incident 按需对外 publish（经 support / legal 审核，移除个人信息与凭据）。Action item 进入 ticketing system：

- 每周检查 P0/P1；
- 季度看跨 incident 模式；
- 完成后要验证效果，无效则 reopen，而不是勾掉。

## 它怎么工作：标准流程

```mermaid
flowchart LR
  A[触发 & 建单 Day 0-1] --> B[拉证据写 timeline Day 1-2]
  B --> C[量化 impact + 写 detection/response]
  C --> D[Postmortem meeting 60min Day 3-5]
  D --> E[定稿 & 建 ticket Day 5-7]
  E --> F[每周看 action item, 季度看模式]
  F --> G{无效?} -- 是 --> E
  G -- 否 --> H[关闭]
```

1. **触发与建单（Day 0–1）**：incident channel 里指定作者和 facilitator（主持人），从模板建文档，收集 alert history、deployment record、dashboard snapshot、聊天记录、logs 与 trace。
2. **先写 timeline（Day 1–2）**：按时间戳列事实，区分"系统事件"和"人的 action"；每个时间点尽量附来源。
3. **写 impact 与 detection / response**：量化客户、业务、技术 impact；列出 what worked / what didn't / where we got lucky。
4. **Postmortem meeting（Day 3–5，60 分钟）**：5 分钟重申 blameless；15 分钟走 timeline；20 分钟分析；15 分钟定 action item；5 分钟收尾。
5. **定稿与跟进（Day 5–7 起）**：回答遗留问题；未确认的明确标注；建 ticket；状态改为 Final；每周看 action item，季度看模式，无效则 reopen。

三个决策点：

- **完整还是快速**：看 severity 与学习价值；
- **root cause 是否确认**：看证据而非直觉；
- **是否对外 publish**：看客户 impact 与合同义务。

## 跟着做一遍：为 checkout 5xx 故障写 Postmortem

### 完整模板（带注释）

````markdown
# Postmortem: checkout 5xx 故障
**Date:** 2026-12-01 | **Authors:** @alice, @bob | **Status:** Draft
**Severity:** SEV2 | **Duration:** 47 min
<!-- 日期、作者、状态、severity、时长是检索和统计的最小字段 -->

## Executive Summary
2026-12-01，checkout 因 DB connection 耗尽出现 47 分钟 5xx，约 12,000 名用户无法下单。
Rollback v2.3.4 并扩大 connection pool 后恢复。<!-- 3–5 句：发生了什么、impact、如何恢复 -->

**Impact**
- 12,000 名用户下单失败；847 张 support ticket
- 估算 revenue loss $45,000（按客单价 × 失败订单，区间 ±20%）

## Timeline（UTC）
| 时间 | 事件 | 来源 |
| --- | --- | --- |
| 14:23 | v2.3.4 deployment 完成 | CD 记录 |
| 14:31 | `payment_error_rate > 5%` alert | Alertmanager |
| 14:33 | on-call ack | incident channel |
| 14:45 | 定位 connection 耗尽 | dashboard |
| 14:52 | 决定 rollback | incident channel |
| 14:58 | rollback initiated | incident channel |
| 15:10 | rollback 完成，error rate 下降 | monitoring |
| 15:18 | 恢复，宣布结束 | incident channel |

## Root Cause Analysis
<!-- 只有被复现或单一 change 隔离的原因才能写在这里 -->
**Root cause:** v2.3.4 中 `PaymentRepository` 用直连替换了 connection pool，单请求新建 connection 导致 pool 耗尽。
**Evidence:** connection 数在 deployment 后达到 100/100；rollback 该版本后恢复；staging 复现。

### Contributing Factors
- Code review 只关注业务逻辑，未注意 connection 获取方式
- 缺少 connection pool 行为的 integration test

### 5 Whys（停在证据支持处）
1. 为什么服务失败？→ DB connection 耗尽。
2. 为什么耗尽？→ 每个请求新建 connection，未用 pool。
3. 为什么绕过 pool？→ 重构时替换了获取方式（PR #1234）。
4. 为什么没被发现？→ 无 integration test，review 未覆盖基础设施 change。
<!-- 到此证据足够；不要为凑五层编造抽象结论 -->

## Detection
- **Worked:** error rate alert 在 deployment 后 8 分钟触发；dashboard 清楚显示 connection 尖峰。
- **Didn't:** connection 数 threshold 过高；没有 deployment 关联 alert；canary 缺失。
- **Gap:** 14:23 deployment 到 14:31 alert，8 分钟；deployment-aware alert 可更早发现。

## Response
- **Worked:** 快速定位 DB；rollback 决策明确；channel communication 清晰。
- **Improved:** 花 10 分钟才关联到最近 deployment；rollback 耗时 12 分钟。

## Lessons Learned
- **Went well:** alert 先于客户报告；rollback 流程可用；协作顺畅。
- **Went wrong:** review 与 test 缺口；staging 不真实；threshold 未调。
- **Got lucky:** 发生在工作时段，全员在线；DB 没有彻底崩溃。

## Action Items
| 优先级 | Action | 类型 | Owner | Due | Ticket |
| --- | --- | --- | --- | --- | --- |
| P0 | 增加 connection pool 行为的 integration test | prevention | @alice | 12-08 | ENG-1234 |
| P0 | connection 数 alert threshold 降到 70% | detection | @bob | 12-03 | OPS-567 |
| P2 | 评估 canary release | mitigation | @charlie | 12-31 | ENG-1235 |
````

几个要点：

- Timeline 每个时间点都有来源（CD 记录、Alertmanager、dashboard、channel），之后别人可以逐条核对。
- Root cause 有 Evidence 小节，用"复现 + rollback 隔离"确认，而不是猜测。
- 5 Whys 只写了 4 层，因为第 4 层已经有足够证据；不要硬凑第 5 层。
- "Got lucky" 项必须写——这次是工作时段全员在线，下次未必。

### Root cause 未确认时的写法

不是每次事故都能当场确认根因。正确写法是明确标注未确认，并用假设表列出支持/反对证据：

```markdown
## Root Cause Analysis
Root cause: not yet confirmed.

| 假设 | 支持证据 | 反对证据 |
| --- | --- | --- |
| v412 序列化 change | deployment 后开始出现反序列化异常 | cache eviction 在 deployment 前 2 分钟已开始 |
| cache 内存不足触发 eviction | 14:30 起 eviction，logs 有 cache miss | 单凭 miss 解释不了反序列化异常 |

Recovery action 在 timeline 中：rollback 14:44、failover 14:45、错误恢复 14:51；两个 action 相隔 1 分钟，均不归因。
5 Whys（停在证据处）：
- 为什么 checkout 失败？→ 购物车读取出现反序列化异常和 cache miss。
- 为什么读取失败？→ 未确认，见上表。
Action: 在 staging 分别复现两个假设。Owner: @omar，Due: 12-04。
```

注意最后一行：未确认的根因本身就是一个 action item，必须有 owner 和截止日期。

### 收集证据的常用查询

用 `kubectl` 拉 release 记录并对齐事件时间：

```bash
kubectl -n checkout rollout history deploy/checkout
kubectl -n checkout get events --sort-by=.lastTimestamp
```

Tracing 侧用 trace ID 还原单次失败请求的跨服务路径，参见 [分布式 tracing](11-OpenTelemetry与Tracing.md)。日志侧查询见 [Loki](10-Loki日志.md)。所有查询都应附时间窗和 dashboard 链接，别只贴结论。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 文档变成追责材料 | 用"谁"开头 | facilitator 拦截；改写为条件与系统 |
| 修了错的东西 | 把理论当 root cause | 只用复现/隔离确认；否则标未确认 |
| 5 Whys 硬凑五层 | 为了格式编造 | 停在证据处，缺的用 action item 补 |
| Action item 永远完不成 | "加强培训""更小心" | 具体 change + 单一 owner + due date + ticket |
| 把相邻 action 当成恢复原因 | 相关代替因果 | 看 action 与恢复的先后和证据 |
| 只写成功经验 | 怕暴露问题 | 强制写 what didn't work 和 got lucky |
| 复盘文档写完就结束 | 没有跟踪机制 | action item 进 ticketing，每周检查、季度看模式 |
| 对外发布泄露敏感信息 | 直接复制内部文档 | 经 support/legal 审核，移除个人信息与凭据 |

常见误解：**"Postmortem 是给领导看的报告"**。实际上最有价值的读者是未来值班的人和系统本身：它让下一个遇到同类问题的人能查到"上次发生了什么、改了什么、还有什么隐患"。

## 怎么做选择

### 文档类型与发布范围

| 事件类型 | 文档 | Postmortem meeting | Publish 范围 |
| --- | --- | --- | --- |
| SEV1、数据丢失、security incident | 完整 | 必须，60 分钟，跨团队 | 内部全员；对外经审批 |
| SEV2、customer-facing > 15 分钟 | 完整或快速 | 必须 | 团队 + 相关方 |
| SEV3、near-miss、新 failure mode | 快速 | 可选/异步 | 团队内 |
| 重复出现的模式 | 完整 + 专题 | 必须 | 内部 + 季度汇总 |

### Root cause 写法选择

| 证据状态 | Root cause 写法 | 5 Whys |
| --- | --- | --- |
| 已复现或单一 change 隔离 | 直接陈述 root cause | 写到证据支持处 |
| 多个假设/多个 change 同时发生 | "not yet confirmed" + 假设表 | 停在最后有证据的一步 |
| 恢复早于所有修复 action | 不归因任何 action | 停在症状层 |
| 原因永远无法确认 | 记录假设与排除项 | 明确标注未确认 |

### 会议形式

| 方案 | 适用场景 | 代价 |
| --- | --- | --- |
| 60 分钟现场会议 | SEV1/SEV2、跨团队影响 | 协调多人时间成本高 |
| 异步文档评论 + 15 分钟同步 | SEV3、团队内部 | 讨论不充分，容易遗漏分歧 |
| 专题 deep dive | 重复出现的模式 | 需要前期数据整理 |

## 动手练习

用下面的 incident 笔记（或团队最近一次 SEV2 的 channel 记录）在 45 分钟内写一篇 Postmortem。

```text
14:30 Redis cart cache 达到 98% 内存，开始 evict
14:32 deploy v412 完成，改动了 cart 序列化
14:33 checkout error rate alert 触发，logs 出现 CartDeserializationException 和 cache miss
14:44 rollback 到 v411
14:45 Redis failover 到 replica
14:51 错误恢复
尚未复现；团队对原因有分歧，Omar 负责跟进
```

1. 写出带来源的 timeline，区分系统事件与人的 action。
2. 量化 impact（用户数、时长、support ticket；缺失数据给区间和假设）。
3. 写 Root Cause：若未确认，用假设表列支持/反对证据，5 Whys 停在证据处。
4. 分别写 Detection 和 Response 的 worked / didn't / gap。
5. 产出至少 3 个 action item，覆盖 prevention、detection、mitigation，均有 owner、due date、ticket。

**验收标准**

- Timeline 每个时间点有来源，且与笔记不矛盾。
- Root cause 要么被证据确认，要么明确 "not yet confirmed" 并附假设表。
- 不把 14:44 / 14:45 两个相邻 action 归因为恢复原因（错误在 14:51 恢复）。
- Impact 有数量、口径和估算方法。
- Action item 具体可验证，至少一项属于 detection。
- 全文没有个人指责语言。
- 明确写出 detection gap 或 "got lucky" 项。

## 自测题

**题 1**：为什么不能用"最近一次 deployment"直接当 root cause？

<details>
<summary>答案</summary>

时间上相关不等于因果。根因必须通过复现或用单一 change 隔离来确认；如果多个 change 同时发生或者恢复早于任何修复动作，只能标 not yet confirmed，并列假设表和证据。把理论写成结论会导致修错东西。

</details>

**题 2**：为什么 recovery action 只放 timeline，不写成 root cause 或"恢复原因"？

<details>
<summary>答案</summary>

因为两个 action 可能在一分钟内先后发生，或者错误在 action 生效前就已恢复，无法确定是哪个动作起效。把它们写成恢复原因会制造错误的因果认知，掩盖真正起作用的条件。

</details>

**题 3**："加强 code review"为什么不算合格的 action item？应该怎么改写？

<details>
<summary>答案</summary>

它不够具体、无法验证是否完成、没有单一 owner 和截止日期。应改写为可执行 change，例如"在 checkout 服务增加 connection pool 行为的 integration test，owner @alice，due 12-08，ticket ENG-1234"，属于 prevention 类型。

</details>

**题 4**：Blameless 是否意味着不追问谁改了什么？

<details>
<summary>答案</summary>

不是。Blameless 要求事实精确（谁在什么时间做了什么 change 都要记录），但结论指向系统条件：为什么这个操作没有护栏、为什么测试没覆盖、为什么告警没提前。不惩罚个人，是为了让信息不被隐藏。

</details>

**题 5**：一篇 Postmortem 定稿后，如何保证 action item 真的完成？

<details>
<summary>答案</summary>

Action item 进入 ticketing system，有 owner、due date、ticket；每周检查 P0/P1，季度看跨 incident 模式；完成后验证效果，无效则 reopen，而不是勾掉。

</details>

## 与相邻主题的关系 / 延伸阅读

- 上游：[On-call](15-On-call.md) 在事故结束后提名需要 Postmortem 的事件，[告警](13-告警.md) 提供 detection 时间线证据，[Runbook](14-Runbook.md) 是 response 分析的对象，[SLO](12-SLO.md) 的 error budget 解释事故造成的预算损失。
- 证据来源：[Loki](10-Loki日志.md)、[OpenTelemetry tracing](11-OpenTelemetry与Tracing.md)、[Prometheus 与 PromQL](08-Prometheus与PromQL.md)。
- 闭环：Postmortem 的 action item 往往回流为新的告警规则、Runbook 更新或 SLO 目标调整。
- 官方资料：
  - Google SRE Book — Postmortem Culture: <https://sre.google/sre-book/postmortem-culture/>
  - PagerDuty Postmortem Documentation: <https://postmortems.pagerduty.com/>
- 来源 skill：`/root/.agents/skills/postmortem-writing/SKILL.md`
