# 10 · Loki 日志：用标签索引集中管理海量日志

## 一句话看懂

Loki 是一个“只给标签建索引、不给日志正文建索引”的日志聚合系统；它让你用可控的成本集中存储和查询来自多个服务、多个集群的日志，并用 LogQL 在日志上过滤、统计和告警。

## 为什么需要它：日志比指标多得多，还更难存

先回忆一下上一篇的全局地图：metrics 是体检仪上的数字曲线，logs 是病历本上的一行行事件，traces 是检查流程单。metrics 告警告诉你“checkout 服务错误率从 02:13 开始升高”，但你仍然要知道“具体报了什么错”，这时候必须看日志。

真实痛点在于日志的体量：一个中等规模的服务，一天可能产生几十 GB 甚至上 TB 的日志，比 metrics 高一到两个数量级。同时你查日志的方式其实很固定：

1. 先确定范围：“看 checkout 服务、prod 环境、02:10 到 02:20 之间的日志”。
2. 再在少量日志里做文本过滤：“找包含 `timeout` 或 `error` 的行”。

传统全文检索系统（比如 Elasticsearch）会给**每一个词**建立倒排索引，就像给整座图书馆的每一页、每一个词都做了目录卡片。查词确实快到毫秒级，但代价是写入时要做大量分词和索引、存储体积膨胀（可能比原始日志大好几倍）、集群运维复杂。

Loki 换了一个思路：**只给“这本书属于哪个书架”建目录，不索引书里的内容**。它把日志的 `app`、`env`、`cluster` 这类元信息做成标签（label）建索引，正文压缩后整块存放。查询时先通过标签快速定位到少量数据块（chunk），再并行扫描这些块做文本过滤。

- 收益：写入便宜、存储便宜（正文压缩）、运维简单。
- 代价：**没有标签的查询会非常慢**，因为它要扫所有数据；标签设计错了会造成海量小数据块，拖垮系统。

理解了这条核心取舍，后面所有关于 label 设计、LogQL 写法和成本控制的原则，其实都是它的推论。

## 核心概念逐个讲

### 1. 写路径与读路径：一条日志经历了什么

```mermaid
flowchart LR
  C[日志采集 Agent] --> D[Distributor]
  D --> I[Ingester]
  I --> O[(对象存储 chunks)]
  QF[Query Frontend] --> Q[Querier]
  Q --> I
  Q --> O
  I -.flush.-> O
  CO[Compactor] -.删除过期 chunk 与索引.-> O
```

- **Distributor（分发器）**：校验租户和 label 是否合法，计算 stream 的哈希，按复制因子把数据写入多个 Ingester。限流（rate limit）和单行大小检查也在这里拒绝不合规的日志。
- **Ingester（写入器）**：在内存中把同一条 stream 的日志压成 chunk，写入 WAL（预写日志）防丢，定期 flush 到对象存储；查最近的“热数据”时优先问它。
- **Query Frontend（查询前端）**：把一个大查询按时间切片、并行下发、失败重试、缓存结果；它是慢查询的第一道缓冲。
- **Querier（查询器）**：合并 Ingester 和对象存储的结果，执行 LogQL。
- **Compactor（压缩器）**：压缩索引、去重、执行 retention（保留期）。**retention 不是写入时过期，而是 compactor 删除过期的 chunk 和索引**——这一点经常被误解。
- **Ruler（可选）**：用 LogQL 的 metric query 做告警，思路与 Prometheus alerting rule 一致。

### 2. 一条日志的身份：stream label、structured metadata 和解析字段

Loki 里不要把所有“看起来有用的字段”都塞进 label。字段按三层组织：

| 层 | 是否进索引 | 是否决定 stream | 典型字段 | 查询方式 |
| --- | --- | --- | --- | --- |
| stream label | 是 | 是 | `app`、`env`、`cluster`、`namespace` | `{app="api"}` |
| structured metadata | 否（随日志行存储） | 否 | `trace_id`、`pod`、`level` | parser 后或直接 label filter（Loki 2.9+，按版本验证） |
| 正文解析字段 | 否 | 否 | `status`、`duration`、`path` | `\| json` / `\| logfmt` 后过滤 |

**关键区别：每增加一个 stream label，就多一个索引维度。** stream 的总数近似于所有 label 取值的笛卡尔积。举例：`app` 有 10 个取值、`env` 有 3 个、`pod` 有 200 个，组合起来就是 6000 条 stream；如果再把 `request_id`（每秒上千个新值）做 label，几小时就能造出百万级 stream，Ingester 的内存和索引直接崩掉。

所以判断标准是：**取值受控、排障时一定用来缩小范围**的字段（环境、区域、服务名、命名空间）适合做 label；**随请求或实例变化**的字段（`trace_id`、`user_id`、pod 名、原始 URL）放 structured metadata 或查询时解析；**中间态**（`level`、`status`）取值少但会成倍放大 stream 数，多数场景放 structured metadata 更稳。

另外要记住：metrics 看**趋势与告警**，logs 看**单次事件的细节**，traces 看**单请求跨服务的路径**。排障时先用 metrics 发现异常并缩小到服务和分钟级时间窗，再用 logs 过滤出几行错误，必要时结合 trace_id 看完整调用链。

## 它怎么工作：从日志产生到可查询的标准流程

1. **确定查询维度**：列出排障时一定会用来缩小范围的 3–6 个字段（服务、环境、集群、命名空间），只把它们设为 label。
2. **采集**：Kubernetes 用 Alloy DaemonSet 抓取容器的 stdout；虚拟机用 Promtail（已 EOL，仅维护存量）或 Fluent Bit 读取日志文件。
3. **处理**：解析 JSON/logfmt、统一时间戳、规范化 `level` 取值、丢弃健康检查噪声、把高基数（high cardinality）字段放进 structured metadata。
4. **写入**：`loki.write` 指向 Loki 或 Grafana Cloud，并附带 `cluster` 等 external labels，方便跨集群区分。
5. **查询**：按“stream selector → line filter → parser → metric aggregation”的顺序写 LogQL；先窄时间窗，再逐步放宽。
6. **告警**：把错误率、日志缺失（`absent_over_time`）写成 Ruler 规则。

## 跟着做一遍

### 配置采集端：Alloy（推荐，用于 Kubernetes）

Grafana Alloy 是 Loki 官方推荐的新一代采集器，同时支持 metrics、logs、traces，配置用 HCL 写。下面是一份抓取 Kubernetes Pod stdout、解析 JSON、把 trace_id 放进 metadata 的最小配置：

```hcl
discovery.kubernetes "pods" {
  role = "pod" // 发现 Pod 及其 __meta_* 元数据
}

loki.source.kubernetes "pods" {
  targets    = discovery.kubernetes.pods.targets
  forward_to = [loki.process.app.receiver]
}

loki.process "app" {
  forward_to = [loki.write.backend.receiver]

  stage.json { // 只解析需要的字段，避免无谓开销
    expressions = { level = "level", msg = "message", trace_id = "trace_id" }
  }

  stage.structured_metadata { // high cardinality 字段不建索引
    values = { trace_id = "" }
  }

  stage.labels { // 仅取值受控的字段升为 label
    values = { level = "" }
  }

  stage.drop { // 用足够具体的正则丢弃健康检查噪声
    expression = ".*(/healthz|/readyz|healthcheck).*"
  }
}

loki.write "backend" {
  endpoint { url = "http://loki.monitoring.svc:3100/loki/api/v1/push" }
  external_labels = { cluster = "prod" } // 跨集群区分，不随日志正文变化
}
```

注意 `stage.labels` 把 `level` 升为 label 只在取值固定（`debug/info/warn/error`）时才成立。如果日志里同时混有 `WARN`、`warning`，必须先在 pipeline 里规范化，否则用 `level="warn"` 查询会漏掉大写或拼写不同的行。Alloy 自带一个 Web UI（默认端口 `:12345`），组件健康状态和最近错误是排查“采集到了但没写进去”的第一站。

### 配置采集端：Promtail（存量虚拟机文件采集）

```yaml
server: { http_listen_port: 9080 }
positions: { filename: /var/lib/promtail/positions.yaml } # 记录读取偏移，重启不重复
clients: [{ url: http://loki:3100/loki/api/v1/push }]
scrape_configs:
  - job_name: app
    static_configs:
      - targets: [localhost]
        labels: { job: app, __path__: /var/log/app/*.log }
    pipeline_stages:
      - json:
          expressions: { ts: ts, level: level, msg: message, trace_id: trace_id }
      - timestamp: { source: ts, format: RFC3339Nano } # 用日志内时间，避免延迟错位
      - structured_metadata: # 直接写 key；key 值省略时取同名 extracted 字段
          trace_id:
      - labels: { level: } # 仅当 level 取值有限
      - drop: { expression: ".*healthcheck.*" }
```

关于采集器选型的两个重要事实：

- **Promtail 已于 2026-03 EOL（停止生命周期支持）**，新部署必须用 Alloy；仍在用 Promtail 的环境应该规划迁移。
- structured metadata 需要 schema v13+，且租户开启 `allow_structured_metadata`（**具体字段和版本行为需按环境验证**）。
- Fluent Bit 适合已有 Fluent 生态或边缘资源受限的场景；它的 `loki` output 用 `Labels` 放 low cardinality label、`Label_keys` 从 Kubernetes 元数据挑选字段，字段名和开关随版本变化，**需按环境验证**。

### LogQL：从选择到过滤、解析、统计

把 LogQL 想成一条流水线：左边先用 `{}` 选出 stream，后面每一步都用 `|` 连接。

```logql
{app="nginx", env="prod"}                    # stream selector：花括号内至少一个非空匹配
{app="nginx"} |= "error" != "healthcheck"    # 行过滤放在 parser 前
{app="api"} | json | status >= 500 and method != "OPTIONS"
{app="api"} | logfmt | duration > 1s
{app="api"} | json | line_format "{{.method}} {{.path}} -> {{.status}}"
```

- `|=` 表示包含子串，`!=` 表示不包含，`|~` / `!~` 是正则匹配。
- parser（`| json`、`| logfmt`、`| regexp`）把一行日志拆成字段，之后才能按字段过滤或格式化。
- `line_format` 可以重新排列输出内容。

**metric query（指标查询）**把日志行变成数值，像 PromQL 一样可以聚合：

```logql
# error rate 按 service（按 service 聚合的比例）
sum by (service) (rate({env="prod"} | json | level="error" [5m]))
/
sum by (service) (rate({env="prod"}[5m]))

# unwrap：把数值字段提取出来算分位数
quantile_over_time(0.95, {app="api"} | logfmt | unwrap duration_seconds(duration) [5m]) by (route)

absent_over_time({app="checkout"}[10m])      # logs 缺失告警
```

几点使用提醒：

- `unwrap` 前必须确认字段是数字；如果日志里 `duration` 是 `"1.2s"` 这样的字符串，需要用 `unwrap duration_seconds(duration)` 转换（函数可用性按版本验证）。`unwrap` 会扫描并解析所有命中行，成本高于简单计数。
- `count_over_time` / `rate` 这类 metric query 可以用于告警；`absent_over_time` 用于检测“本该有日志却一条都没有”。
- 查询慢时，先看时间窗是否太大、selector 是否太宽、parser 是否解析了不需要的字段。

### 本地练习：单机 Loki 跑通查询闭环

```bash
# 1. 启动单机 Loki（镜像版本按环境选择）
docker run -d --name loki -p 3100:3100 grafana/loki:3.5.0 \
  -config.file=/etc/loki/local-config.yaml

# 2. 推送 20 行 JSON：i 为 6 的倍数是 error，i=5/12 是 slow request
for i in $(seq 1 20); do
  lvl=info; dur=0.12
  [ $((i % 6)) -eq 0 ] && lvl=error
  case $i in 5|12) dur=1.8;; esac
  line=$(printf '{"level":"%s","msg":"req %s","duration":%s,"trace_id":"abc%03d"}' "$lvl" "$i" "$dur" "$i")
  curl -s -X POST localhost:3100/loki/api/v1/push -H 'Content-Type: application/json' \
    -d "{\"streams\":[{\"stream\":{\"app\":\"demo\",\"env\":\"dev\"},\"values\":[[\"$(date +%s%N)\",$(printf '%s' "$line" | jq -Rs .)]]}]}"
done
```

在 Grafana Explore（添加数据源 `http://localhost:3100`）或 `logcli` 中执行：

```logql
{app="demo"} | json | level="error"
{app="demo"} | json | duration > 1
sum by (level) (count_over_time({app="demo"} | json [1h]))
```

预期结果与验收标准：

1. `curl -s localhost:3100/ready` 返回 `ready`。
2. `{app="demo"}` 返回 20 行，时间戳与推送时间一致。
3. `| json | level="error"` 恰好返回 3 行（i=6、12、18）；`| json | duration > 1` 恰好返回 2 行（i=5、12）。
4. `count_over_time` 聚合得到 `info=17`、`error=3`。
5. `curl -s localhost:3100/loki/api/v1/labels` 只出现 `app`、`env`，没有 `level` 和 `trace_id`——证明高基数或在查询时解析的字段没有被做成索引标签。

如果第 5 步发现多了标签，回去检查采集配置或推送时的 `stream` 对象：stream 对象里的每个 key 都会变成 label。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 查询为空，但采集器显示已发送 | label 名或值与写入时不一致；多租户请求头不一致 | 查 `/loki/api/v1/labels`、`/series`；核对 `X-Scope-OrgID` |
| 时间线错位、查不到刚写入的行 | 用了采集时间而非日志内时间；机器时钟漂移；未来时间戳被拒绝 | 配 `timestamp` 解析 stage；配置 NTP；查看 distributor 拒绝日志 |
| 写入返回 429 | 超过 ingestion rate limit 或 burst 限制 | 提高 limit、减少噪声日志、增加丢弃或采样 |
| 写入返回 400 | 单行超长、label 名不合法、时间戳乱序 | 截断超长行；规范 label 命名；检查乱序策略 |
| stream 数暴涨、Ingester OOM | 把 `pod`、`request_id` 做成了 label | 迁移到 structured metadata，重建 stream |
| 查询超时 | 时间窗过大、正则以 `.*` 开头、没有有效的 stream selector | 缩小窗口、加行过滤、改写成 metric query |
| 老日志突然消失 | retention 到期，或 compactor 删除了过期数据 | 查 compactor 日志与租户 override |

### 常见误解

- **“Loki 不建全文索引，所以查询一定很慢”**：只要 stream selector 选得足够窄（比如 `{app="api", env="prod"}`），实际扫描的数据量很小，查询在秒级完成；慢的是没有有效标签、被迫全量扫描的查询。
- **“把更多字段做成 label 是为了查得更快”**：恰恰相反。label 是索引维度，组合爆炸会让 stream 数暴涨，写入、内存、查询全部变差。想要快速按 `status` 过滤，应该用 `| json` / `| logfmt` 在查询时解析，而不是升级为 label。
- **“日志保留期是写入时设置的”**：retention 由 compactor 在后台删除 chunk 和索引来执行。`limits_config.retention_period` 设置默认保留期，per-tenant 通过 runtime config 覆盖，compactor 需要开启 `retention_enabled` 并配置 `delete_request_store`。对象存储的生命周期规则只能作为兜底，不能替代 Loki 自己的索引清理（字段名按版本核对官方文档）。
- **“有 Fluent Bit 就行，Promtail 和 Alloy 随便选”**：新部署用 Alloy；Promtail 已经 EOL；Fluent Bit 的 Loki 输出插件字段随版本变化，接入前要按目标版本验证。

### 查询性能要点

- Stream selector 必须具体：`{app="api"}` 优于 `{namespace="prod"}`，**绝不要用 `{app=~".*"}`**。
- 行过滤放在 parser 前：先用 `|= "error"` 把行数降下来，再 `| json` 解析。parser 也只解析需要的字段（`| json status="status"` 比全量 `| json` 便宜）。
- 尽量缩小时间范围；大范围查询仍受 `max_query_series`、`max_entries_limit_per_query` 等限制。
- high cardinality label 是慢查询和 OOM 的根源，靠查询写法补救不了，只能改 label 设计。

## 怎么做选择

### label 设计

| 字段 | 是否做 stream label | 理由与替代方案 |
| --- | --- | --- |
| `app` / `service` | 是 | 排障第一维度，取值受控 |
| `env` / `cluster` / `namespace` | 是 | 边界清晰，组合数有限 |
| `level` | 谨慎 | 会放大 stream 数（尤其日志里取值不统一时）；优先放 structured metadata |
| `pod` / `instance` | 否 | 滚动更新导致 label 值频繁变化（churn）；用 metadata 或 k8sattributes |
| `trace_id` / `request_id` | 否 | 每行唯一，必然爆炸；放 structured metadata |
| `path` / URL、`status` | 否 | high cardinality；用 `pattern`/`regexp` 或 `\| json` 查询时提取 |
| `version` | 视情况 | 灰度期取值少可做 label，长期膨胀就改 metadata |

### 采集器与 retention 方案

| 方案 | 适用场景 | 代价 / 注意事项 |
| --- | --- | --- |
| Alloy | 新部署、Kubernetes、统一 metrics/logs/traces 管线 | HCL 配置需要学习；组件化调试直观 |
| Promtail | 已有部署、纯文件采集 | 已 EOL，不要在新项目使用 |
| Fluent Bit | 边缘、已有 Fluent 生态、资源受限 | Loki 输出插件字段随版本变化，需按环境验证 |
| 全局 retention | 大多数集群的默认设置 | 所有租户相同周期，冷数据也占空间 |
| 按租户/按 stream retention | 合规要求不同、核心服务需保留更久 | 依赖 runtime overrides 与 compactor，复杂度更高 |

### 什么时候用 logs，而不是 metrics 或 traces

| 你的问题 | 首选信号 | 原因 |
| --- | --- | --- |
| 错误率涨了 5%，持续多久了？ | Metrics | 数值序列便宜、可长期保存、适合聚合与告警 |
| checkout 这条 500 具体报了什么异常？ | Logs | 需要单条事件的完整文本 |
| 为什么这次下单请求花了 8 秒？ | Traces（辅以 logs） | 需要看跨服务的调用路径与每一跳耗时 |
| 某个后台任务今天有没有跑过？ | Logs 的 `absent_over_time` 或 metrics | 事件是否发生的判断 |
| 哪个接口的错误最多、Top 10？ | Logs 的 metric query 或 metrics | 聚合统计都可以，长期看板优先 metrics |

## 自测题

1. Loki 为什么不给日志正文建全文索引？这个决定对“怎么查日志”和“怎么设计标签”分别有什么影响？
2. 一条日志的 stream label、structured metadata 和正文解析字段有什么区别？`trace_id` 应该放哪一层？
3. 画一下 Loki 的写路径和读路径，并说明 compactor 在 retention 中扮演什么角色。
4. `{app="demo"} | json | level="error"` 和 `{app="demo", level="error"}` 有什么本质区别？
5. 如果日志查询返回空，但采集端日志显示发送成功，你会按什么顺序排查？
6. 至少说出 5 个“查不到日志”的可能原因。

### 参考答案

1. 日志正文量大且查询模式固定（先按服务/环境缩小范围，再文本过滤）。不建全文索引让写入和存储成本大幅降低；代价是没有有效 label 的查询要扫描大量数据，因此标签必须只选“排障必用、取值受控”的维度，高基数字段放在查询时解析或 structured metadata。
2. stream label 会进入索引并决定 stream 的划分；structured metadata 随日志行存储、不进索引、不决定 stream；正文解析字段是在查询时通过 parser 从日志文本里提取的。`trace_id` 每行几乎唯一，绝不能做 label，应放 structured metadata，方便与 trace 关联。
3. 写路径：Agent → Distributor（校验、算哈希、按复制因子分发）→ Ingester（内存聚合 chunk、写 WAL、flush 到对象存储）。读路径：Query Frontend（切分、并行、重试、缓存）→ Querier（合并 Ingester 与对象存储结果、执行 LogQL）。Compactor 负责压缩索引、去重，并删除超过 retention 期的 chunk 与索引，所以 retention 实际由它执行。
4. 前者 `app` 和 `env` 等 label 选择 stream，`level` 是日志正文里的 JSON 字段，在查询时解析后过滤；后者要求 `level` 本身是 stream label，才会被索引。把 `level` 做成 label 会成倍增加 stream 数量，且日志中 level 写法不统一时会漏查。
5. 先查 `/loki/api/v1/labels` 和 `/series` 确认实际写入的标签名与取值；再核对查询时间窗与日志内时间戳（是否时区/时钟漂移）；再检查多租户租户头 `X-Scope-OrgID`；最后看 distributor 是否因 400/429 拒绝了写入。
6. label 名/值不匹配；时间窗不对（用了采集时间或时钟漂移）；时间戳来自未来被拒；租户 ID 不一致；采集器 pipeline 的 drop 规则误删；超过 ingestion limit 被限流；label 是动态字段（`pod` 名）导致查不到；旧日志已被 retention 清理。

## 与相邻主题的关系 / 延伸阅读

- 指标基础：[08 Prometheus 与 PromQL](08-Prometheus与PromQL.md)——metrics 负责“是否异常、影响多大”，logs 负责“具体发生了什么”。
- 展示层：[09 Grafana 看板](09-Grafana看板.md)——在 Grafana 中用 Loki 数据源建 logs panel 和 Explore 查询，并通过 `$__from`/`$__to` 与指标共享时间窗。
- 链路追踪：[11 OpenTelemetry 与 Tracing](11-OpenTelemetry与Tracing.md)——应用在日志中输出 `trace_id` 并放入 Loki structured metadata，就能从 trace 直接跳到对应的日志行。
- 告警：Ruler 中的 LogQL metric query 可以接入告警流程，但“为什么要告警、告警发给谁”仍属于 [13 告警](13-告警.md) 与 [12 SLO](12-SLO.md) 的范畴。
- 官方文档：[Grafana Loki 文档](https://grafana.com/docs/loki/latest/)、[LogQL 参考](https://grafana.com/docs/loki/latest/query/)、[Labels 与 structured metadata](https://grafana.com/docs/loki/latest/get-started/labels/)、[Retention 配置](https://grafana.com/docs/loki/latest/operations/storage/retention/)、[Alloy `loki.source.kubernetes`](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.kubernetes/)
- 源 skill：`~/.agents/skills/loki/SKILL.md`
