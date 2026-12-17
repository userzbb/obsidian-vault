# On-call：一套可 handoff 的工程系统

## 一句话看懂

On-call 不是"谁手机响谁上"，而是一套从告警路由、分级响应、escalation 到交接（handoff）与复盘的运行机制；它的目标是稳定地缩短确认时间（MTTA）和恢复时间（MTTR），同时不把值班的人烧穿。

## 为什么需要它（场景）

一个典型的值班混乱现场：

- 新人第一周被排进值班表，不知道哪些告警必须立即处理、哪些可以等到上班。
- 半夜收到一条 P1，不敢叫醒任何人，自己硬扛两小时，最后用户投诉才升级。
- 换班时上一班只在群里说"没什么事"，结果漏了一个正在调查的问题，下一班从头开始查。
- 某位同事连续两周每晚被叫醒三次，第三周直接提出离职。
- 事故进行中，最懂系统的人在埋头 debug，没人对客户发状态更新，也没人记录时间线。

这些问题不是"某个人不够负责"，而是缺少一套机制。On-call 系统要解决三件事：**让该被叫的人被叫到、让响应有明确的时限和升级路径、让上下文在换班时不丢失。**

## 核心概念逐个讲

### On-call 的三条主线

值班期间其实同时在跑三条线：

| 主线 | 具体内容 | 产出 |
| --- | --- | --- |
| Response | ack alert、判断 impact、按 Runbook 缓解、决定 rollback | 恢复的服务 + timeline |
| Communication | 声明 incident、指定 IC、按节奏更新 status page 和相关方 | 一致的对外口径 |
| Record | 记录关键决策与时间戳、写 handoff、提名 postmortem | 可 handoff 的上下文 |

新手往往只关注第一条（修东西），忽略后两条，导致事故中对外口径混乱、复盘时时间线缺失、下一班接手困难。

### Alert 必须可行动

每一条 page 都应该带三样东西：

1. **Impact**：影响哪个用户功能（"用户无法下单"而不是"错误率 5%"）。
2. **处置入口**：Runbook 链接。
3. **证据入口**：Dashboard 或查询链接。

没有 Runbook 的 page 是待办事项，不是规范。Alert 质量直接决定 on-call 负担，参见 [告警](13-告警.md) 与 [Runbook](14-Runbook.md)。如果某条告警连续几次被 ack 后无事可做，它应该被降级或删除，而不是让值班人员继续忍受。

### Severity 与响应时限

下面的表是**示例基线**，必须按团队规模、SLO 和合同校准；与 [SLO](12-SLO.md) 的 error budget burn rate 对齐时，分级会更客观。

| Severity | 典型判定（示例） | Response | Ack 目标 | Auto-escalation | Communication |
| --- | --- | --- | --- | --- | --- |
| P1 | 全站或核心链路不可用、数据丢失、security incident | 立即 page + 声明 incident + 指定 IC | 5 分钟 | 10 分钟未 ack → 二级；30 分钟未缓解 → 经理/IC | 每 30 分钟 status page |
| P2 | 核心功能显著降级，或 error budget 快速燃烧 | page | 15 分钟 | 30 分钟未 ack → 二级 | 每 1 小时 |
| P3 | 局部降级、有可用 workaround | 工作时间 ticket，不 page | 1 个工作日 | 3 天未处理 → team lead | 按需 |
| P4 | 无用户影响的技术债/观察项 | 进 backlog | 不适用 | 不适用 | 无 |

两个容易误解的词：

- **Ack** 指人已在 incident channel 回应并开始判断，不等于已修复。
- **Incident** 指需要协调响应的故障事件，P1/P2 通常要走正式 incident 流程。

Severity 一旦确定就写进 channel 标题（如 `[P1] checkout 5xx spike`），避免每个人心里有不同的级别。有的团队用 SEV1–SEV4 命名，与 P1–P4 的映射必须在团队内固定，不能混用。

### Escalation 是正确 action，不是失败

Escalation（升级）分两类：

- **Auto-escalation**：系统自动触发，如 ack 超时、告警重复未恢复。
- **手动 escalation**：需要无 permission 的系统、影响跨服务、涉及数据/security、决策超出个人授权。

团队要明确说"escalation 不扣分"，否则 on-call 的人会拖到无法收拾才叫人。

Escalation chain（升级链）保持短而确定：

```
Primary → Secondary → 团队负责人/IC → 相关方（security、legal、厂商）
```

Grafana IRM 建议 chain 不超过 4 级，并且最后一步必须是确定 action（通知到人、转 ticket 或自动恢复），不能悬空成"再等一会儿看看"。

### Rotation 与 fatigue 控制

排班和疲劳管理不是福利，是系统的一部分：

- **Primary / Secondary**：二级不是"备用手机"，而是能在 ack 超时后接手并具备同等 permission 的人；如果二级没有权限，升级链就是摆设。
- **Rotation**：以一周为单位、单班不超过 12 小时；跨时区团队用 follow-the-sun，避免长期夜班。
- **Load 红线**：若某人一夜被 page 超过 2 次、或连续两周 on-call，必须 review alert 质量，而不是要求"再坚持一下"。
- **Compensation 与保护**：on-call 后的调休、on-call 津贴、非 on-call 时间的免打扰，是机制的一部分，不是福利点缀。

### Handoff 的五个组件

换班交接不是"说一句没事"，而是传递五类上下文：

| 组件 | 回答的问题 |
| --- | --- |
| Active incidents | 现在什么还坏着？谁在负责？下次更新何时？ |
| Ongoing investigations | 哪些问题在查？查到哪一步？下一步是什么？ |
| Recent changes | 过去 7 天 deployment / config / 基础设施改了什么？ |
| Known issues & workarounds | 有哪些已知坑和临时绕法？ |
| Upcoming events | 下一班将遇到哪些 maintenance、release、流量高峰？ |

推荐 **30 分钟重叠**：outgoing（交班人）提前 15 分钟写文档；重叠前 15 分钟 incoming（接班人）读文档，后 15 分钟双方同步并验证 alert routing。时间不够时可以用异步模板，但**验证 page 能到达 incoming** 这一步不能省。

为什么要重叠而不是"发个文档就行"？因为文档里写不下的隐性信息（"这个告警其实是误报，但下周会修"）只有通过问答才能传递；而 incoming 复述风险可以发现文档里的歧义。

### Incident Commander（IC）做什么

IC 对**协调**负责，不对具体修复负责：

- 宣布 severity；
- 指定 Ops Lead（负责操作）、Comms Lead（负责对外沟通）、Scribe（负责记录时间线）；
- 控制节奏，决定是否 escalation 或 rollback；
- 维护单一信息源（incident channel）；
- 在结束时宣布恢复。

IC 亲自 debug 会让 communication 和记录同时断档。小团队里 IC 可以兼操作，但必须在 channel 里明确声明"我现在兼任 Ops"。

## 它怎么工作：标准工作流

```mermaid
flowchart LR
  A[Shift 前: 读 handoff + 测 alert] --> B[Shift 中: ack + 判 severity]
  B --> C[P1/P2: 开 incident channel + 指定角色]
  C --> D[按 Runbook 处置 + 按节奏更新]
  D --> E[Handoff: 写文档 + 30 分钟重叠 + 测试 page]
  E --> F[Shift 后: ticket + 更新 runbook + postmortem]
```

1. **Shift 开始前**：读 handoff 文档，确认 PagerDuty/Slack routing（发一条测试 alert），检查 VPN、cluster permission、dashboard 和近期 change 日历。
2. **Shift 中 ack**：在目标时间内 ack；判断 impact 和 severity；P1/P2 立即开 incident channel 并声明 severity。
3. **Shift 中处置**：指定角色，按 Runbook 缓解；每个关键 action 在 channel 留时间戳；按 severity 节奏更新 status page。
4. **Handoff**：提前 15 分钟写文档，重叠 30 分钟（前 15 分钟读/问，后 15 分钟复述与验证）；outgoing 离线后 15 分钟内仍可被联系。
5. **Shift 后**：把模糊项转成 ticket，更新失效的 Runbook，提名需要 postmortem 的 P1/P2，标记噪音 alert。

三个决策点：

- **page 还是 ticket** 看 severity 表；
- **继续处理还是 escalation** 看时间盒（例如 P1 15 分钟无进展就叫人）；
- **是否声明 incident** 看是否有客户 impact 或不确定性——宁可早声明后降级，也不要晚声明。

## 跟着做一遍：把 On-call 配置起来

### Step 1：Alertmanager → IRM 集成

```yaml
# alertmanager.yml：把 alert 送进 IRM，由它做 routing 和 escalation
receivers:
  - name: grafana-oncall
    webhook_configs:
      - url: https://<stack>.grafana.net/integrations/v1/alertmanager/<id>/
        send_resolved: true     # 恢复时自动关闭 alert group
        max_alerts: 100         # 防止超大 payload 被丢弃

route:
  receiver: grafana-oncall
  group_by: [alertname, cluster]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
```

解释：

- `webhook_configs.url`：IRM 提供的 integration URL，`<stack>` 和 `<id>` 需按实际环境替换。
- `send_resolved: true`：告警恢复时通知 IRM 关闭对应 alert group，值班人员不用手动关。
- `max_alerts: 100`：单次 webhook payload 的告警数量上限，避免一次大故障产生超大请求被丢弃。
- `group_by`：按 alertname + cluster 聚合，减少重复通知；具体维度按团队规模调整。

版本说明：Grafana OnCall OSS 已进入 maintenance mode，云上用户使用 Grafana IRM；integration、route、escalation chain、schedule 的概念相同。

### Step 2：配置 escalation chain

示例链路（在 IRM UI 或 API 中配置，字段名以当前产品文档为准）：

```text
1. 通知 Primary On-Call（Important Notifications）
2. 5 分钟未 ack → 再次通知 Primary On-Call
3. 10 分钟未 ack（P1）→ Secondary；30 分钟未 ack（P2）→ Secondary
4. 30 分钟未缓解 → 经理/IC 与相关方
5. 触发 webhook（转 PagerDuty / ticket）
```

上线前用 UI 的 "Send demo alert" 或注入测试告警确认路由、on-call 人、Slack channel 都对：

```bash
amtool alert add foo severity=critical team=platform
```

Grafana IRM 的 Slack 消息支持 Acknowledge / Resolve / Silence 按钮；在 channel 里可用 `/escalate` 与 `/oncall` 快捷操作。这些按钮背后的本质都是状态变更，需要确认操作人权限。

### Step 3：用 Terraform 管理 rotation

把排班写进代码，避免每次换人手动改、节假日漏排：

```hcl
resource "grafana_oncall_schedule" "platform" {
  name   = "Platform On-Call"
  type   = "calendar"
  shifts = [grafana_oncall_on_call_shift.weekday.id]
}
resource "grafana_oncall_on_call_shift" "weekday" {
  name           = "Weekday"
  type           = "rolling_users"
  start          = "2026-01-05T09:00:00"
  duration       = 3600 * 8
  frequency      = "weekly"
  users_per_slot = 1
  rolling_users  = [["user-a"], ["user-b"], ["user-c"]]
  # 字段名、start 与 duration 需按当前 Grafana provider 文档验证
}
```

`rolling_users` 表示轮转人员列表，每个 slot 依次取一组；`duration = 3600 * 8` 即 8 小时一班；`frequency = "weekly"` 控制轮转周期。字段名和语义可能随 provider 版本变化，**需按当前 Grafana provider 文档验证**。

### Step 4：确认"现在谁 on-call"

```bash
TOKEN=<api-key>
curl -s "https://<stack>.grafana.net/api/v1/schedules/<schedule_id>/next_oncall/" \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Grafana-URL: https://<stack>.grafana.net" | jq '.users[0]'
```

预期输出类似：

```json
{
  "username": "user-a",
  "email": "user-a@example.com"
}
```

用于值班开始前的自动检查、告警路由排障、或写进 handoff 文档时确认下一班人员。

### Step 5：写 Handoff 文档

```markdown
# On-Call Handoff：platform / 2026-12-13 09:00 UTC
**Outgoing:** @alice（12-06 → 12-13） | **Incoming:** @bob（12-13 → 12-20）
<!-- 时间统一 UTC；shift 边界写清，避免"今天"歧义 -->

## 1. Active incidents
- 无。<!-- 写"无"，不要删小节：空小节与漏写无法区分 -->

## 2. Ongoing investigations
### checkout 间歇 timeout（ENG-1234）— Investigating
- Impact：约 0.1% 请求 timeout，集中在 02:00–03:00 UTC
- 已做：增加 logs（PR #567）；已排除 release 相关
- 下一步：对比 backup 窗口 logs；若确认，调整 backup 时间
- 链接：dashboard / runbook / thread / ticket
<!-- "已做 / 下一步 / 证据链接"三件套，避免下一位重复劳动 -->

## 3. Recent changes（近 7 天）
| 时间 | Change | 风险 |
| --- | --- | --- |
| 12-12 | api-gateway v3.2.1 | 低，已观察 24h |
| 12-11 | rate limit 1000 → 1500 RPS | 中，关注 429 |

## 4. Known issues & workarounds
- Grafana 周一早晨加载慢：等 08:00 UTC cache 预热；OPS-456

## 5. Upcoming events
| 时间 | 事件 | Impact | 联系人 |
| --- | --- | --- | --- |
| 12-15 02:00 | DB maintenance | 5 分钟 read-only | @dba |
| 12-16 | v5.0 release | 重点 monitoring | @release |

## 6. Escalation reminders
| 问题 | 一线 | 二线 |
| --- | --- | --- |
| 支付 | @payments-oncall | @payments-lead |
| 数据库 | @dba | @infra-lead |

## 7. Handoff 前验证
- [ ] 测试 alert 已发，incoming 在 PagerDuty + Slack 收到
- [ ] incoming 能复述 top 3 风险
- [ ] permission / VPN / dashboard 可用
<!-- 未完成以上项不算 handoff 完成 -->
```

要点：

- 时间统一写 UTC，shift 边界写清楚（别写"今天"）。
- 每一节必须有内容或显式"无"，空着会被理解为"忘了写"。
- 每个 investigation 都写"已做 / 下一步 / 证据链接"三件套，避免下一位重复劳动。
- 第 7 节的检查项没勾完，交接就没完成。

### 进行中的 incident handoff

如果换班时 incident 还没结束，除上述模板外必须额外写：

- current state（当前状态：是否还在影响用户、影响范围）
- 已知事实（what we know）
- 已做的 action（what we've done）
- 接下来必须做什么（what needs to happen）
- 关键角色（IC、Ops、Comms、Scribe 是谁）
- 对外 communication 状态（status page 最后更新时间、下次更新时间）

Outgoing 即使下线，也应保持 15 分钟可联系。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| Incoming 漏掉关键问题 | handoff 文档只写"无异常" | 每节必须有内容或显式"无"；设 handoff 门禁 |
| Incident 中没人对外 communication | IC 同时在 debug | 明确 IC 只协调；指定 Comms Lead |
| Alert 半夜狂响却无人处理 | alert 不可行动、无 runbook | alert 评审，降噪并补处置入口 |
| On-call 的人越来越疲惫 | 长期夜班、无 load 红线 | rotation、follow-the-sun、按 page 量整改 |
| Escalation 拖到不可收拾 | 文化上把 escalation 当失败 | 公开说"escalation 是正确 action"，设时间盒 |
| 二级 on-call 接了手却做不了事 | Secondary 没有同等 permission | 为 Secondary 配齐 permission 并做培训 |
| Handoff 只靠嘴说 | 没有文档，没有重叠时间 | 30 分钟重叠：15 分钟读、15 分钟同步验证 |

常见误解：**"on-call 就是个人抗压能力测试"**。当值班压力大到令人疲惫时，正确反应是修改排班和告警质量，而不是换一个"更能扛"的人——否则被换掉的人只是下一个。

## 怎么做选择

| 方案 | 适用 | 代价 |
| --- | --- | --- |
| 单一 Primary + auto-escalation | 小团队、alert 量低 | 单点 fatigue；节假日风险高 |
| Primary + Secondary | 有明确 backup 责任人 | 需要两套 permission 与培训 |
| Follow-the-sun | 跨时区、7×24 服务 | 协调成本高，handoff 质量要求高 |
| 工作时间 on-call（P3/P4 转 ticket） | 非核心业务 | 夜间故障恢复慢，需明确合同边界 |

### 交班方式的取舍

| 方案 | 适用场景 | 风险 |
| --- | --- | --- |
| 同步 30 分钟重叠 | P1 多、正在调查的问题多 | 占用两班人的时间 |
| 异步文档 + 轻量确认 | 低告警量、跨时区 | 容易漏掉隐性信息，需严格模板 |
| 面对面现场交接 | 大型事故中、战情室模式 | 只适合短期事件，不适合日常轮班 |

## 自测题

**题 1**：Ack 和解决（resolve）有什么区别？为什么 ack 时限不能省？

<details>
<summary>答案</summary>

Ack 表示值班人员已经看到告警并在 incident channel 开始判断；resolve 表示问题已经修复、告警恢复。Ack 有严格时限（如 P1 5 分钟）是为了配合 auto-escalation——如果人没有响应，系统能在 10 分钟内升级到二级，避免告警无人处理。

</details>

**题 2**：为什么 escalation chain 建议不超过 4 级，且最后一步必须是确定 action？

<details>
<summary>答案</summary>

链路过长会导致升级时间累积，事故已经扩大还没找到人；最后一步如果是"再看看"之类悬空动作，等于没有闭环。最后一步必须落到具体接收人或系统动作（通知到人、转 ticket、自动恢复）。

</details>

**题 3**：Handoff 时写"无异常"和"各小节写无"有什么区别？

<details>
<summary>答案</summary>

"无异常"把整个状态压缩成一个模糊结论，漏掉的问题无法被发现，也无法区分"确实没有"和"忘了写"。每节显式写"无"（保留小节），下一班能确认交班人逐项检查过，且缺项一眼可见。

</details>

**题 4**：某位同事连续两周 on-call，每晚被 page 4 次。按本文原则应该怎么做？

<details>
<summary>答案</summary>

按 load 红线（一夜 > 2 次 page 或连续两周 on-call）必须触发 alert 质量 review，而不是要求个人继续承受。检查告警是否可行动、是否有 Runbook、是否重复触发；删除或降级噪音告警，并调整 rotation（如增加 follow-the-sun 或调休）。

</details>

**题 5**：IC 应该负责修 bug 吗？

<details>
<summary>答案</summary>

IC 对协调负责：宣布 severity、指定 Ops/Comms/Scribe、控制节奏、决定 escalation/rollback、维护单一信息源、结束时宣布恢复。亲自 debug 会导致沟通和记录断档。小团队可以兼任，但必须在 channel 中明确声明兼任 Ops。

</details>

## 与相邻主题的关系 / 延伸阅读

- 前置：[告警](13-告警.md) 决定哪些信号会 page 人，[Runbook](14-Runbook.md) 决定 ack 之后做什么。
- 目标来源：[SLO](12-SLO.md) 的 error budget 与 burn rate 是 severity 分级的重要依据。
- 后续：[Postmortem](16-Postmortem.md) 接收 P1/P2 与 handoff 中标记的模糊项，转化为可追踪改进。
- 官方资料：
  - Grafana OnCall 文档: <https://grafana.com/docs/oncall/latest/>
  - Grafana Cloud IRM: <https://grafana.com/docs/grafana-cloud/alerting-and-irm/>
  - Google SRE Book — Being On-Call: <https://sre.google/sre-book/being-on-call/>
- 来源 skill：`/root/.agents/skills/on-call-handoff-patterns/SKILL.md`、`/root/.agents/skills/oncall-irm/SKILL.md`
