# 08 · Prometheus 与 PromQL：把 metrics 变成可查询的事实

## 一句话看懂

Prometheus 是一个专门存放“带标签的数字时间序列”的数据库：它定时去各个服务拉取（scrape）指标，用 PromQL 查询这些数字，并在数字越过阈值时产生告警。它回答的是“服务现在正常吗、错误率多高、慢到什么程度、趋势往哪走”，而不是“某一条请求具体报了什么错”。

## 为什么需要它：从一个真实故障说起

凌晨两点，值班同事在群里说：“用户反馈下单很慢，偶尔 500。”

你 SSH 到服务器上，开始 `tail -f` 应用日志。日志每秒刷几万行，你翻了十分钟，看到几条 timeout，却回答不了三个最基本的问题：

1. 这个现象是从几点开始的？是刚才某次发布之后，还是持续了一整晚？
2. 到底有多少请求受影响？1% 还是 100%？
3. 是所有接口都慢，还是只有“下单”这一个接口慢？

日志能告诉你“某一次请求发生了什么”，但它给不出全局的、连续的、可比较的数字。你需要的是**指标（metrics）**：每隔 15 秒记录一次“总请求数、错误数、每个接口的响应耗时分布”，长期保存，随时能用一条查询算出“过去 5 分钟的错误率”或“p95 延迟”。

在没有统一指标系统之前，团队通常各自为战：有人写脚本定时 `ps aux` 再发邮件，有人用 `top` 截图，口径不一致、历史查不到、告警没人管。Prometheus 解决的就是这件事：把“采集什么、怎么算、何时告警”变成一份可版本化、可复用、可测试的配置。

### 先建立全局地图：metrics、logs、traces 到底是什么关系

在继续之前，先把可观测性（observability）里最常被混在一起的三类数据说清楚。你可以想象去医院看病：

- **Metrics（指标）**像体检仪上的数字：体温、血压、心率，每隔几秒自动量一次，形成一条曲线。便宜、连续、适合看趋势和触发报警。它不会记录“你昨晚吃了什么”。
- **Logs（日志）**像病历本上的文字记录：某年某月某日几点几分，医生说了什么、患者做了什么。它保留了单次事件的完整细节，但量非常大，不适合直接拿来做趋势统计。
- **Traces（链路追踪）**像一张检查流程单：你从挂号到抽血、到拍片、到最后拿药，每一步花了多久、中间有没有出错。它把“一次请求跨多个服务的完整路径”串起来。

| 维度 | Metrics | Logs | Traces |
| --- | --- | --- | --- |
| 回答的问题 | 是否异常、异常多大、趋势如何 | 具体发生了什么、错误内容是什么 | 一次请求慢在哪个服务/调用 |
| 数据形态 | 带 label 的数值时间序列 | 带时间戳的文本/结构化事件 | 带 trace_id 的 span 树 |
| 存储成本 | 低，可长期聚合 | 高，通常随流量线性增长 | 中，通常采样保存 |
| 查询方式 | PromQL | LogQL / 全文检索 | TraceQL / Jaeger Query |
| 典型工具 | Prometheus、Mimir、Thanos | Loki、Elasticsearch | Tempo、Jaeger、OTel Collector |
| 适合做的判断 | 告警、SLO、看板趋势 | 查某条错误、审计、业务事件 | 定位跨服务延迟与调用链 |

三者不是互相替代的关系，而是一条**从粗到细的排查路径**：

```mermaid
flowchart LR
  M[Metrics：哪个服务、什么时候开始异常] --> T[Traces：慢在哪一次请求、哪一跳调用]
  T --> L[Logs：那一跳具体报了什么错]
  M -.->|exemplar 链接 trace_id| T
  T -.->|span 里带 trace_id| L
```

- metrics 负责**发现**：告警响了，告诉你 checkout 服务从 02:13 开始错误率升高。
- traces 负责**缩小范围**：点开一条异常请求的 trace，发现是 checkout 调 payment 的那一跳变慢，耗时 8 秒。
- logs 负责**确认原因**：按同一个 `trace_id` 去查日志，看到 payment 返回了“数据库连接池耗尽”。

要让这条路径连续，三个信号的“身份标签”必须对齐：metrics 里的 `service`、`env`、`version`，logs 里的 `service`、`env`、`version`，trace 里的 `service.name`，命名要一致；trace 的 `trace_id` 要出现在 logs 里；metrics 的 exemplar 要能把某次异常采样指向 trace。后面四篇文档会分别把这三根支柱讲透。

本篇先讲最基础、也是所有告警和看板的底座：Prometheus 与 PromQL。

## 核心概念逐个讲

### 1. 数据模型：series 才是身份，metric name 只是标签之一

Prometheus 里存的一条样本长这样：

```text
http_requests_total{job="api", instance="10.0.0.5:8080", method="GET", status="500"} 42 1760000000
# metric 名字 + 一组 label        名称 + 一组标签 value   timestamp
```

先记住一句话：**一个 metric 名称加上一组完整的 label 取值，才唯一确定一条时间序列（series）**。任何 label 的值发生变化，都会产生一条新 series——`status="500"` 和 `status="200"` 是两条不同的序列。

metric 名称本身其实也存在一个叫 `__name__` 的 label 里。`job` 和 `instance` 是 Prometheus 抓取时自动附加的：`job` 来自配置里的 `job_name`，`instance` 是目标的 `host:port`。

**为什么 series 数量这么重要？** 因为 Prometheus 的内存、查询速度和磁盘占用基本和“活跃 series 数”成正比。这个数量就叫 **cardinality（基数）**。举个直观的例子：如果一个 metric 的 label 里有 `user_id`，一万个用户就是一万条 series；如果同时还有 `request_id`，那几秒内就能膨胀到几百万条，Prometheus 会直接 OOM。所以 label 只能放**取值有限**的维度（service、method、status、region），绝对不能放 user_id、request_id、原始 URL、错误消息全文。

### 2. 四种 metric 类型：选错类型，后面的查询全是错的

| 类型 | 特征 | 典型例子 | 正确查询方式 |
| --- | --- | --- | --- |
| Counter（计数器） | 只增不减，进程重启会归零 | 请求总数、错误总数 | `rate()` / `increase()` |
| Gauge（仪表） | 可升可降 | 当前内存占用、在线连接数、温度 | `avg_over_time()` / `delta()` |
| Histogram（直方图） | 在服务端按桶（bucket）计数，产生 `_bucket{le}`、`_sum`、`_count` 三组序列 | 请求耗时、响应大小 | `histogram_quantile()` + 保留 `le` |
| Summary（摘要） | 在客户端直接算好分位数 | 请求耗时（较少用） | 直接读分位数；**不能跨 instance 聚合** |

Histogram 和 Summary 都能算分位数，为什么更推荐 Histogram？因为 Histogram 把“每个桶里有多少次请求”暴露出来，多个实例的桶可以相加后再算分位数；Summary 是每个实例自己算好的 p95，你没法把两个 p95 相加得到整体的 p95。这个差异在后面讲 `histogram_quantile` 时会反复遇到。

### 3. Prometheus 怎么工作：pull、TSDB、rule evaluation

```mermaid
flowchart LR
  A[应用 /metrics 端点] -->|定时 scrape| P[Prometheus]
  B[node-exporter] -->|定时 scrape| P
  P -->|本地 TSDB 持久化| D[(磁盘)]
  P -->|按 evaluation_interval 评估规则| R[recording / alerting rules]
  R -->|firing alerts| AM[Alertmanager]
  P -->|PromQL /api/v1| G[Grafana]
  P -->|remote_write / sidecar| T[(Thanos / Mimir)]
```

Prometheus 自己只做四件事：**服务发现（service discovery）、按周期去目标拉 `/metrics`、写入本地时序数据库（TSDB）、按 `evaluation_interval` 评估告警和记录规则**。它**不负责**告警分组与路由（那是 Alertmanager）、可视化（那是 Grafana）、长期全局存储（那是 Thanos/Mimir）。线上排障时，先分清楚问题出在哪一段：是目标没被抓到（target 段）、存储写满了（storage 段），还是查询太慢（query 段）。

**Pull（拉取）模型带来的三个后果**，这是初学者最容易忽略的：

1. `up` 这个指标是 Prometheus 自己合成的健康信号：抓取成功为 `1`，失败为 `0`。它不需要应用自己暴露。
2. `scrape_interval` 就是数据分辨率的极限。每 15 秒抓一次，就不可能看到持续 1 秒的流量尖峰（它会变成两次采样之间的平均值）。
3. 目标必须网络可达。如果监控系统在公网、服务在内网 NAT 后面，Prometheus 拉不到，就要由服务侧的 agent 用 `remote_write` 推出去，或者用 Pushgateway。**但 Pushgateway 只适合批处理任务（跑完就退出的 job）**，它不会自动清理旧指标，常驻服务不要用。

### 4. PromQL：四种返回类型与几条必须理解的原则

PromQL 是一门专门处理时间序列的查询语言。它的表达式返回四种类型：

- **Instant vector（瞬时向量）**：某一时刻的一组 series，如 `up`。
- **Range vector（区间向量）**：一段时间窗口内的样本，如 `up[5m]`。区间选择器只能跟在向量选择器后面。
- **Scalar（标量）**：一个数字，如 `1 - x` 的结果。
- **String（字符串）**：很少用。

如果要对一个已经算出来的表达式再开时间窗口，要用 **subquery（子查询）**：

```promql
avg_over_time(rate(http_requests_total[5m])[1h:5m])
```

意思是：先每 5 分钟算一次 5 分钟窗口的 rate，再把这些结果在 1 小时内求平均。

几条必须理解的原则：

**原则一：counter 必须先 `rate()` 再聚合。** 因为 counter 会因进程重启归零，`rate()` 知道如何处理这种 reset（归零前的值不计入，重新开始累加）。如果你先 `sum(counter)` 再 `rate()`，某台机器重启时总额会骤降，算出来的速率变成负数或巨大的错误值。正确写法：

```promql
sum by (service) (rate(http_requests_total[5m]))
```

**原则二：`rate` 平滑整个窗口，`irate` 只看最后两个样本，`increase` 是窗口总增量。** 看板、告警、SLO 都用 `rate`（更稳定，不会因为最后一个点抖动）；`irate` 只适合肉眼观察瞬时趋势，**不能用于告警**（容易误报/漏报）；`increase` 适合算“这小时一共涨了多少”，注意它带外推，可能出现小数。gauge 不要用 `rate`，用 `delta` 或 `avg_over_time`。另外，窗口长度至少是 scrape interval 的 4 倍：15 秒抓取，最少用 `[1m]`，实践中常用 `[5m]`。

**原则三：`histogram_quantile` 的内层聚合必须保留 `le`。** `le` 是“小于等于这个耗时”的桶边界，丢了它就没有桶的边界信息，函数只能返回 NaN 或错误的值：

```promql
histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))
```

**原则四：`absent()` 和 `up == 0` 是两种不同的故障。**

- `absent(up{job="api"})`：只在**完全没有任何匹配 series** 时返回 1，比如 api 这个 target 被删了、service discovery 没发现它。
- `up{job="api"} == 0`：target 还在，但抓取失败（进程挂了、端口不通、超时）。
- `avg_over_time(up{job="api"}[5m]) < 0.9`：目标大部分时间不可用，容忍偶发抖动。

实例宕机时，`up{job="api"}` 这条 series 往往还在（值是 0），所以 `absent()` 不会触发；反之如果整个 job 消失，`up == 0` 也没有可比较的样本。两者不能互相替代。

**原则五：SLO burn rate 的含义。** 假设服务承诺 99.9% 的可用性（30 天内的错误预算就是 0.1% 的请求）。burn rate 表示“你当前消耗错误预算的速度是正常速度的多少倍”：

```promql
# 1h error ratio / (1 - 0.999)
(sum(rate(http_requests_total{status=~"5.."}[1h])) / sum(rate(http_requests_total[1h]))) / 0.001
```

burn rate = 1 表示按当前速度，30 天窗口结束时刚好用完预算；burn rate = 14.4 表示 1 小时就烧掉了 30 天预算的 2%（因为 30 天 = 720 小时，720 / 1 ≈ 720，而 2% × 720 ≈ 14.4）。生产上通常用**多窗口**：长窗口（1h/6h/3d）确认趋势，短窗口（5m/30m）确认故障仍在发生。注意：直接对 30 天做 `increase` 样本量非常大，应该改用 recording rule 或 Thanos 预聚合。

## 它怎么工作：从指标到告警的标准流程

1. **定义 SLI（服务水平指标）**：写清楚用户眼中什么算“坏”，例如“5xx 请求占全部请求的比例”或“p95 延迟超过 300ms”。这一步属于 SRE 的 SLO 话题，可参考 [12 SLO](12-SLO.md) 与 [13 告警](13-告警.md)。
2. **设计 metric 与埋点（instrumentation）**：命名遵循 `<namespace>_<subsystem>_<name>_<unit>`，counter 以 `_total` 结尾，时间用秒、大小用 bytes。label 只放有界维度（service、method、status、region）。
3. **配置 scrape 与 relabel**：选择服务发现方式（静态、文件、Kubernetes），设置 `scrape_interval` 和 `scrape_timeout`；通过 relabel 丢弃无用 target、补充 `env`/`cluster` 标签、从元数据提取 `namespace`/`pod`，并在 `metric_relabel_configs` 中删除高基数 label。
4. **验证抓取**：查看 `up`、`scrape_duration_seconds`、`scrape_samples_scraped`；`up=0` 时先看 target 页面上的 `lastError`。
5. **固化查询**：dashboard 和告警里反复使用的表达式写成 **recording rule（记录规则）**，命名格式 `<聚合层级>:<metric>:<操作与窗口>`，比如 `job:http_requests:rate5m`。
6. **接告警**：**alerting rule（告警规则）** 只判断条件，分组、抑制、静默、路由交给 Alertmanager（策略见 [13 告警](13-告警.md)）。

**关键决策点**：能用聚合后的 metric 回答的问题，不要引入日志；只有需要单次请求细节时才上 trace/log。metric 设计错了，后面所有看板和告警都建立在错误的事实上。

## 跟着做一遍

### 第一步：写 prometheus.yml

```yaml
global:
  scrape_interval: 15s        # 抓取周期，决定分辨率与写放大
  scrape_timeout: 10s         # 单次抓取超时，必须小于 scrape_interval
  evaluation_interval: 15s    # 规则评估周期
  external_labels: {cluster: prod-sh, replica: prom-a}  # 集群标识；replica 供 Thanos 去重
rule_files: ["rules/*.yml"]   # 路径相对 prometheus.yml 所在目录，不是当前工作目录
alerting:
  alertmanagers: [{static_configs: [{targets: ["alertmanager:9093"]}]}]
scrape_configs:
  - job_name: prometheus
    static_configs: [{targets: ["localhost:9090"]}]
  - job_name: node
    static_configs: [{targets: ["node-exporter:9100"], labels: {env: prod}}]
  - job_name: kubernetes-pods
    kubernetes_sd_configs: [{role: pod}]
    relabel_configs:
      - {source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape], action: keep, regex: "true"}
      - {source_labels: [__meta_kubernetes_namespace], target_label: namespace}
      - {source_labels: [__meta_kubernetes_pod_name], target_label: pod}
    metric_relabel_configs:
      - {regex: "container_id|pod_uid", action: labeldrop}
```

两个 relabel 必须分清：

- `relabel_configs` 作用在**刚发现、还没抓取的 target** 上，此时可用的是 `__meta_*`、`__address__`、`__scheme__` 等内部 label。它决定“抓不抓、抓哪个地址、带什么 label”。
- `metric_relabel_configs` 作用在**抓回来后、入库前的样本** 上，用来丢弃或改写高基数 label。

`keep`/`drop` 会把 `source_labels` 用 `;` 拼接后做整串正则匹配；`replace` 是默认动作。如果 Pod 的指标端口不是 9100 而是由注解指定，需要重写 `__address__`：

```yaml
- source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
  regex: "([^:]+)(?::\d+)?;(\d+)"
  replacement: "$1:$2"
  target_label: __address__
```

### 第二步：写 recording rule 和 alerting rule

```yaml
# rules/http.yml
groups:
  - name: recording
    rules:
      - {record: job:http_requests:rate5m, expr: 'sum by (job) (rate(http_requests_total[5m]))'}
      - {record: job:http_errors:ratio5m, expr: 'sum by (job) (rate(http_requests_total{status=~"5.."}[5m])) / sum by (job) (rate(http_requests_total[5m]))'}
      - {record: job:http_request_duration:p95, expr: 'histogram_quantile(0.95, sum by (job, le) (rate(http_request_duration_seconds_bucket[5m])))'}
  - name: alerting
    rules:
      - alert: HighErrorBurnRate
        expr: (sum by (job) (rate(http_requests_total{status=~"5.."}[1h])) / sum by (job) (rate(http_requests_total[1h]))) / 0.001 > 14.4
        for: 5m
        labels: {severity: page}
        annotations: {summary: '{{ $labels.job }} 1h burn rate {{ printf "%.1f" $value }}x', runbook_url: 'https://runbooks.example.com/high-error-rate'}
```

`for: 5m` 控制告警从 pending 变成 firing 前要持续满足条件的时间；`keep_firing_for` 可以减少条件短暂恢复时的反复抖动。Prometheus 只会把 firing 状态的告警推给 Alertmanager：**没有 Alertmanager 就不会发出任何通知**，但 `/alerts` 页面上仍然能看到 pending/firing 状态。

### 第三步：调试查询与规则的常用命令

```bash
# 1. 查看 target 健康状态与最近错误
curl -s localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health, lastError}'

# 2. 查某个 metric/label 是否存在（查询返回空结果时先查这里）
curl -sG --data-urlencode 'match[]=http_requests_total{job="api"}' localhost:9090/api/v1/series | jq '.data | length'

# 3. 固定一个历史时间点求值，排除“现在正好没流量”的干扰
curl -sG --data-urlencode 'query=sum(rate(http_requests_total[5m])) by (job)' \
  --data-urlencode 'time=2026-12-13T10:00:00Z' localhost:9090/api/v1/query | jq '.data.result'

# 4. 校验配置与规则语法
promtool check config prometheus.yml && promtool check rules rules/*.yml

# 5. 查看 series 数量最多的 metric，排查高基数
curl -s localhost:9090/api/v1/status/tsdb | jq '.data.seriesCountByMetricName[:5]'
```

如果查询很慢，常见原因就四个：series 太多、时间范围太大、正则太宽（比如 `{__name__=~".+"}`）、在大量 series 上做聚合。处理顺序是先把 selector 和时间窗缩小，再把稳定表达式变成 recording rule；**不要靠调大 `--query.timeout` 来掩盖问题**。

### 第四步：本地实验

在任意空目录建如下 `docker-compose.yml`、`prometheus.yml`（用上面那份，保留 `prometheus` 和 `node` 两个 job）和 `rules/lab.yml`：

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.2.1
    working_dir: /etc/prometheus
    command: ["--config.file=/etc/prometheus/prometheus.yml", "--storage.tsdb.path=/prometheus", "--storage.tsdb.retention.time=15d", "--web.enable-lifecycle"]
    ports: ["9090:9090"]
    volumes: ["./prometheus.yml:/etc/prometheus/prometheus.yml:ro", "./rules:/etc/prometheus/rules:ro", "prom-data:/prometheus"]
  node-exporter:
    image: prom/node-exporter:v1.8.2
    ports: ["9100:9100"]
volumes:
  prom-data:
```

新增一条 CPU 使用率记录规则和一条实例下线告警（如果不想用上面的告警规则，可只保留这两条）：

```yaml
# rules/lab.yml
groups:
  - name: lab
    rules:
      - {record: instance:node_cpu:utilization, expr: '100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100'}
      - alert: InstanceDown
        expr: up{job="node"} == 0
        for: 1m
        labels: {severity: warning}
        annotations: {summary: "node-exporter down: {{ $labels.instance }}"}
```

再写一个规则单元测试 `tests/lab_test.yml`（**不要放进 `rules/`**，否则会被 `rule_files: rules/*.yml` 当成正式规则加载）：

```yaml
rule_files: ["../rules/lab.yml"]
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'node_cpu_seconds_total{instance="lab",mode="idle"}'
        values: '0+60x10'
    promql_expr_test:
      - {expr: instance:node_cpu:utilization, eval_time: 10m, exp_samples: [{labels: 'instance:node_cpu:utilization{instance="lab"}', value: 0}]}
```

操作步骤与预期结果：

1. 执行 `docker compose up -d`，打开 `http://localhost:9090/targets`，两个 target（`prometheus`、`node`）的 State 都应该是 `UP`。
2. 执行 `promtool check config prometheus.yml && promtool check rules rules/*.yml && promtool test rules tests/lab_test.yml`，预期输出 `SUCCESS`。
3. 在 Prometheus UI 的查询框依次执行 `up`、`rate(node_cpu_seconds_total{mode="idle"}[5m])`、`instance:node_cpu:utilization`，第三条的值应与手写表达式一致。
4. 执行 `docker compose stop node-exporter`，等 1–2 分钟，在 `/alerts` 页面看到 `InstanceDown` 从 pending 变成 firing；对比 `up{job="node"}` 变成 0 的时间与 `absent(up{job="node"})` 变成 1 的时间，体会两者差别。

验收标准：

- [ ] `/api/v1/targets` 中两个 job 的 `health` 都是 `up`，`promtool test rules` 通过，recording metric 与手写表达式误差小于 0.01。
- [ ] 停掉 node-exporter 后 2 分钟内告警进入 firing，并且能解释为什么 `absent()` 不会立刻触发。
- [ ] 能指出实验中 series 最多的 metric，并说明哪类 label 最可能造成 cardinality 问题。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| error rate 量级明显偏大或偏小 | 先 `sum(counter)` 再 `rate`，或者对已经聚合过的值再套 `rate` | 永远先 `rate` 再 aggregate |
| p95 返回 NaN 或明显偏低 | 内层聚合丢了 `le`；或者 bucket 太少、缺少 `+Inf` 桶 | 写成 `sum by (le, ...)`；检查 bucket 布局 |
| query 返回空 | 时间窗口小于 4 倍 scrape interval；label 拼错；target 根本没被抓取 | 先查 `/api/v1/series`，再核对窗口与 `up` |
| alert 不触发 | 只写了 `absent()`，但 instance 还在、只是抓取失败（`up=0`） | 区分 `absent(up)` 与 `up == 0` |
| Prometheus 内存持续上涨 | label 带了高基数字段（user_id、path、error message） | 在 `metric_relabel_configs` 中丢弃，或改存日志 |
| 磁盘被写满 | 只设置了 `retention.time`，没设 `retention.size` | 两个上限都设，并监控实际磁盘增长 |
| HA 环境下 query 结果翻倍 | 两个 replica 都被查询且没有去重 | Thanos 配置 `--query.replica-label` 或 Mimir 去重 |
| scrape 持续超时 | `scrape_timeout` 接近或大于 interval | timeout 降到 interval 的 50%–80%，并优化 `/metrics` 响应速度 |

几个高频误解也要单独纠正：

- **“p95 就是 95% 的请求都快于这个值”**：严格说 histogram 的 p95 是从桶边界估算出来的近似值，桶粒度决定精度；桶太少时 p99 会严重失真。
- **“Prometheus 挂了就收不到告警，那就多起一个”**：双副本的关键不是起两个进程，而是**去重**。两个 replica 要用相同的 `external_labels`、不同的 `replica` 标签，查询层（例如 Thanos 的 `--query.replica-label=replica`）只保留一份，否则 `sum` 会翻倍。告警侧还要用 `alert_relabel_configs` 去掉 `replica`，否则 Alertmanager 会把同一告警当成两条。
- **federation 不是“全局查询”**：`/federate` 只返回 `match[]` 匹配到的 series（通常配 `honor_labels: true`），适合汇总子集群的 recording rule，不适合拉取原始的高基数 metric。

## 怎么做选择

### 服务发现方式

| 方式 | 适用场景 | 代价与风险 |
| --- | --- | --- |
| `static_configs` | 少量固定 target、本地实验 | 改配置要 reload；机器增减容易漏改 |
| `file_sd_configs` | 由 CMDB 或脚本生成 target 列表 | 需要原子写文件；文件格式错误会让整批 target 消失 |
| `kubernetes_sd_configs` | Pod/Service/Endpoints 动态变化 | 需要 RBAC；`__meta_*` label 很多，必须 relabel 收窄 |

### 存储与高可用方案

| 方案 | 适用场景 | 代价 |
| --- | --- | --- |
| 单机本地 TSDB | 单集群、保留 15–30 天 | 无 HA；磁盘损坏即丢历史 |
| 双 replica + Alertmanager cluster | 中小规模高可用 | 双倍存储；查询必须去重，否则 `sum` 翻倍 |
| federation（`/federate`） | 分层聚合、跨集群汇总 | 只返回 `match[]` 匹配的 series，不是全局原始查询 |
| Thanos | 长期存储、全局查询、降采样 | 组件多（sidecar/querier/store/compactor）；对象存储成本 |
| Mimir / Cortex | 多租户、大规模、水平扩展 | 运维复杂，依赖对象存储与缓存 |

### 查询函数怎么选

| 函数 | 计算方式 | 适合 | 不要用于 |
| --- | --- | --- | --- |
| `rate(x[5m])` | 窗口内平均每秒增长率，处理 counter reset | 看板、告警、SLO | 瞬时尖峰观测 |
| `irate(x[5m])` | 只看窗口最后两个样本 | 肉眼观察瞬时趋势 | 告警（抖动大） |
| `increase(x[1h])` | 窗口内总增量（带外推，可能是小数） | 计数、错误预算消耗 | 需要平滑速率时 |
| `delta(gauge[5m])` | gauge 在窗口内的变化量 | gauge 趋势 | counter |

## 自测题

1. 为什么 PromQL 里必须先 `rate()` 再 `sum()`，顺序反过来会发生什么？
2. `histogram_quantile(0.95, sum(rate(x_bucket[5m])))` 错在哪？为什么？
3. 一台机器的 node-exporter 进程挂了但 Pod 还在，`absent(up{job="node"})` 和 `up{job="node"} == 0` 哪个会触发？为什么？
4. 一个 99.9% SLO 的服务，1 小时窗口内 burn rate 等于 14.4 意味着什么？
5. `rate` 和 `irate` 的窗口有何不同？为什么告警不用 `irate`？
6. 某个 label 该不该放进 metric？请用 cardinality 的概念给出判断标准。

### 参考答案

1. 因为 `rate()` 需要看到原始 counter 的连续样本才能识别进程重启造成的归零。先 `sum()` 会把多个实例的 counter 混在一起，某个实例重启时总和骤降，`rate()` 会把这当成 reset 处理，导致速率错误。必须对每条原始序列先算 rate，再按维度聚合。
2. 内层 `sum()` 没有 `by (le)`，把不同桶边界（`le`）的序列加在了一起，丢失了桶边界信息，函数无法构造累积分布，只能返回 NaN 或错误值。应写成 `sum by (le) (...)`。
3. `up{job="node"} == 0` 会触发。因为 target 仍然存在，Prometheus 只是抓取失败，`up` 序列值为 0；`absent()` 只在没有任何匹配 series 时返回 1，所以不会触发。
4. burn rate 表示消耗错误预算的速度是正常速度的 14.4 倍。30 天 = 720 小时，1 小时烧掉 720/14.4 = 2% 的 30 天错误预算，按这个速度约 50 小时就会用完。通常会触发快速告警（page）。
5. `rate` 用整个窗口（至少包含两个样本）算平均每秒增长率并处理 reset，曲线平滑；`irate` 只用最后两个样本计算瞬时速率，对最后一个点极其敏感，容易产生抖动和误报，所以只用于人工观察趋势，不能用于告警。
6. 看这个 label 的不同取值数量是否**有界且可预期**：service、method、status、region 这类取值有限的维度适合做 label；user_id、request_id、原始 URL、错误消息这类随请求或用户增长的维度绝不能做 label，应该删掉或改存 logs/traces。判断标准就是它会放大多少 cardinality（活跃 series 数）。

## 与相邻主题的关系 / 延伸阅读

- 下一篇：[09 Grafana 看板](09-Grafana看板.md)——把本篇写出的 PromQL 组织成 on-call 能一屏读完的 dashboard。
- 日志：[10 Loki 日志](10-Loki日志.md)——当聚合指标不够、需要看具体一条错误内容时使用。
- 链路追踪：[11 OpenTelemetry 与 Tracing](11-OpenTelemetry与Tracing.md)——当需要定位“一次请求慢在哪个服务”时使用。
- 告警策略（threshold、分组、路由、on-call）属于 SRE 事故响应主题，见 [12 SLO](12-SLO.md) 与 [13 告警](13-告警.md)，与采集配置分开维护；把 SLO 的 burn rate 查询接到 Alertmanager，需要同时理解两边的配置。
- 官方文档：[PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)、[PromQL functions](https://prometheus.io/docs/prometheus/latest/querying/functions/)、[Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)、[Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)、[Thanos](https://thanos.io/tip/thanos/getting-started.md/)
- 源 skill：`~/.agents/skills/prometheus-configuration/`、`~/.agents/skills/promql/`
