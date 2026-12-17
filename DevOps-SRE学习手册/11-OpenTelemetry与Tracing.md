# 11 · OpenTelemetry 与 Tracing：看清一次请求跨服务的完整路径

## 一句话看懂

OpenTelemetry（简称 OTel）是一套厂商中立的可观测性标准：应用用 SDK 产生 span，通过 OTLP 协议发给 Collector（或 Alloy），再导入 Tempo、Jaeger 等后端。它主要解决一个问题——**一次请求经过多个服务时，到底慢在哪一跳、错在哪一跳**。

## 为什么需要它：有了 metrics 和 logs，为什么还需要 trace

先看一个非常典型的线上场景：

用户点“下单”，前端请求 `frontend`，`frontend` 调用 `api`，`api` 调用 `checkout`，`checkout` 同时调用 `payment` 和 `inventory`，`payment` 再查数据库。接口耗时从平时的 200ms 涨到了 3 秒。

你在 Prometheus 里看到 `checkout` 的 p95 延迟变成了 3 秒，在 Loki 里看到 `checkout` 打出了“order timeout”日志。但你还是不知道：**是 checkout 自己慢了，还是它调用的 payment 慢了？如果是 payment 慢，是 payment 的计算慢还是数据库查询慢？** 这是“一对多”的调用树，metrics 只知道每个服务各自的耗时，logs 只知道每个服务自己记录的事件，它们没有把“同一次请求在不同服务里的记录”串起来。

Trace（链路追踪）就是那根线。你可以把一次请求想象成一个快递包裹的旅程：它先到分拣中心（frontend），再到区域站点（api），再到派送站（checkout），最后到各个仓库（payment/inventory）和货架（db）。**Trace 记录的是这个包裹完整走过的路线**，每一段停留的时间、每一次交接、哪里卡住了，都清清楚楚。

在数据量上，logs 和 traces 的关系也值得说清楚：一次请求可能产生几十行日志和十几个 span，全量保存成本很高。所以 traces 通常配合**采样（sampling）**使用：正常请求只留 5%–10%，错误和慢请求全留。

### 三种 signal 的分工：metrics、logs、traces 一次讲透

| Signal | 回答的问题 | 数据形态 | 成本驱动 | 查询语言 |
| --- | --- | --- | --- | --- |
| Metrics | 整体趋势、是否越界、是否该告警 | time series，low cardinality | 序列数 × retention | PromQL（[08](08-Prometheus与PromQL.md)） |
| Logs | 单次事件的具体细节 | 文本行 + label | 日志量 × retention | LogQL（[10](10-Loki日志.md)） |
| Traces | 单请求跨服务的路径与耗时分布 | 结构化 span 树 | span 数 × sampling rate | TraceQL / Jaeger Query |

三个例子说明它们如何配合：

- Metrics 说：“02:13 起 checkout 的 error rate 从 0.1% 涨到了 4%。”
- Traces 说：“这些错误请求里，80% 在 checkout → payment 这一跳耗时超过 2 秒。”
- Logs 说：“payment 那一跳返回 `connection pool exhausted`，时间戳正好对上。”

它们通过三类“胶水”关联起来：

1. `trace_id`：日志、trace 里都携带同一个 `trace_id`，可以互相跳转。
2. Exemplar：Prometheus histogram 样本可以附带一个 `trace_id`，看板上的异常点能直接打开对应的 trace。
3. 对齐的 label 与时间窗：`service`、`env`、`version` 命名一致，Grafana 查询时使用同一时间范围。

**什么时候不该用 tracing？** 需要长期统计错误率并触发告警时，用 metrics；需要审计每一条业务事件、查某条完整日志内容时，用 logs；只有需要理解“一次请求在服务间的调用路径和延迟分解”时才用 tracing。给一个纯定时批处理任务、或用 tracing 来统计全站 QPS，都是选错了工具。

## 核心概念逐个讲

### 1. Trace、Span 与 Context

```text
trace_id=4bf92f...（一次请求的全局 ID）
frontend 120ms → api 90ms → payment 80ms → db 40ms
                            └→ auth 10ms
```

- **Trace（链路）**：一次端到端请求的完整记录，由同一个 `trace_id`（16 字节）串联起来。
- **Span（跨度）**：链路中的一段工作，比如“处理一个 HTTP 请求”“执行一次 SQL 查询”“调用一次下游 RPC”。每个 span 包含：
  - `span_id` 和 `parent_span_id`：构成树形父子关系；
  - 起止时间（start/end timestamp）；
  - `kind`：`server`、`client`、`producer`、`consumer`、`internal`；
  - `name`：通常是 `HTTP 方法 + 路由` 或 `服务名.操作`；
  - `attributes`：键值对，记录这次操作的细节。
- **Resource / Attribute**：Resource 描述“谁产生了这个 span”，例如 `service.name`、`service.namespace`、`deployment.environment`，它决定后端如何按服务聚合；Attribute 描述“这次操作经历了什么”，如 `http.response.status_code`。**业务属性必须保持 low cardinality**：不要把 user_id、原始 URL（带查询参数和 ID）、SQL 全文塞进 attribute，否则 trace 后端的存储和索引会爆炸，和 metrics 的 cardinality 问题是一样的道理。
- **Event / Status**：event 是 span 内带时间戳的事件，异常用 `exception` event 记录堆栈；status 只有三种值：`Unset`、`Ok`、`Error`，**只有真正失败时才设为 `Error`**，不要用 Error 表示“有点慢”。
- **Link**：关联另一条 trace。典型场景是消息队列：生产者发送消息产生一条 trace，消费者处理消息产生另一条 trace，用 Link 把“生产”和“消费”关联起来；批处理作业也常用。

### 2. Context 传播：让跨服务的 span 串成一棵树

Trace 之所以能跨服务，是因为每个服务在调用下游时，把当前的上下文（trace_id、当前 span_id、采样标记）塞进请求头或消息属性里。标准由 W3C Trace Context 定义，HTTP 头叫 `traceparent`：

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ^版本 ^trace_id（32 位十六进制）       ^parent span_id（16 位） ^flags（采样位）
```

- 同进程内：用框架的 context 机制传递——Go 用 `context.Context`，Python 用 `contextvars`，Node 用 async hooks。不要新起一个脱离 context 的 goroutine 或线程，否则下游生成的 span 会变成“孤儿”，和上游连不上。
- 跨进程：确保 HTTP client、消息 producer/consumer 被自动 instrument，或者手动调用 instrumentation 提供的 `inject` / `extract`。
- **Baggage** 也会随每个请求跨服务传播，适合传递少量与业务相关、非敏感的上下文（如租户 ID、实验分组），但必须控制大小和敏感性，不要把它当成日志或密钥通道。

### 3. SDK、OTLP、Collector 与 Backend

| 组件 | 运行位置 | 职责 |
| --- | --- | --- |
| SDK | 应用进程内 | 创建 span、做 head sampling、通过 exporter 批量发送 |
| OTLP | 传输协议 | OpenTelemetry Protocol；gRPC 默认 `4317`，HTTP/protobuf 默认 `4318`，路径 `/v1/traces`、`/v1/metrics`、`/v1/logs` |
| Collector / Alloy | 独立进程或 DaemonSet | 接收数据、batching、resource detection、sampling、redaction、重试与导出；换后端时不用改应用 |
| Backend | 存储与查询 | Tempo（对象存储、TraceQL、Grafana 原生）或 Jaeger（自带 UI、依赖 Elasticsearch/Cassandra） |

Auto-instrumentation 的本质是给框架自动装上 SDK 插件：你不用改业务代码就能拿到 HTTP server/client、数据库驱动、消息队列的 span。但它给出的 span name 和 attributes 不一定符合你的业务语义，所以通常采用 **hybrid（混合）模式**：auto 打底 + 关键业务路径手动加 span。

## 它怎么工作：从给服务接入 trace 到可查询的标准流程

1. **定义 resource attributes**：统一 `service.name`、`service.namespace`、`deployment.environment`，这是后端按服务聚合、Grafana 按服务跳转的前提。
2. **选择 instrumentation 方式**：先用 auto-instrumentation 覆盖 HTTP/DB/框架 span，再在关键业务路径上补 manual span（尤其是异步边界和消息处理）。
3. **指向 collector**：应用设置 `OTEL_EXPORTER_OTLP_ENDPOINT`；collector 负责 batching、内存限制、resource detection，把应用与后端解耦。
4. **决定 sampling 策略**：开发环境全采；生产按流量与存储预算选择 head 比例采样或 tail 策略采样。
5. **导出并验证**：Collector 用 OTLP 写入 Tempo/Jaeger；用 TraceQL 按 service 查询，检查 span 层级是否完整；在 logs 中注入 `trace_id`，在 Grafana 中配置双向跳转。

**一个关键决策点：在哪里采样？** 在 SDK 里决定叫 head sampling（请求开始时就知道留不留），在 Collector 里看完整个 trace 再决定叫 tail sampling（可以看到是否报错、是否慢）。前者便宜简单，但可能丢弃罕见错误；后者保留率高，但需要缓冲和路由。

## 跟着做一遍

### Collector：OTLP 接收 + tail sampling + 导出（Alloy 写法）

```hcl
otelcol.receiver.otlp "default" {
  grpc { endpoint = "0.0.0.0:4317" } // 应用首选 gRPC
  http { endpoint = "0.0.0.0:4318" } // HTTP/protobuf 备用
  output { traces = [otelcol.processor.tail_sampling.default.input] }
}

otelcol.processor.tail_sampling "default" {
  decision_wait = "10s"    // 等齐一条 trace 的 span 再决策
  policy {                 // error trace 全留，排障价值最高
    name = "keep-errors"
    type = "status_code"
    status_code { status_codes = ["ERROR"] }
  }
  policy {
    name = "keep-slow"
    type = "latency"
    latency { threshold_ms = 500 }
  }
  policy {
    name = "sample-rest"
    type = "probabilistic"
    probabilistic { sampling_percentage = 10 }
  }
  output { traces = [otelcol.exporter.otlphttp.backend.input] }
}

otelcol.exporter.otlphttp "backend" {
  client { endpoint = sys.env("OTEL_BACKEND_ENDPOINT") } // 如 http://tempo:4318
}
```

生产环境要在 receiver 之后加 `otelcol.processor.memory_limiter`（如 `limit_mib=512`、`spike_limit_mib=128`），并用 `num_traces` 限制缓存上限，超过阈值时拒绝新 trace 而不是 OOM。

**Tail sampling 有一个硬性要求**：同一条 trace 的所有 span 必须到达**同一个 collector 实例**做决策。如果 collector 有多副本且前面用普通负载均衡，同一条 trace 的 span 会被分散到不同实例，每个实例只看到半条 trace，判断就会出错、trace 也会变成残片。多副本时必须用按 `traceID` 哈希的 load-balancing exporter。

### 上游 OTel Collector：等价的 pipeline 写法

如果团队使用标准 OpenTelemetry Collector 而不是 Alloy，配置等价如下：

```yaml
receivers:
  otlp:
    protocols: { grpc: { endpoint: 0.0.0.0:4317 }, http: { endpoint: 0.0.0.0:4318 } }
processors:
  memory_limiter: { check_interval: 5s, limit_mib: 512, spike_limit_mib: 128 }
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    policies:
      - { name: keep-errors, type: status_code, status_code: { status_codes: [ERROR] } }
      - { name: keep-slow, type: latency, latency: { threshold_ms: 500 } }
      - { name: sample-rest, type: probabilistic, probabilistic: { sampling_percentage: 10 } }
  batch: { send_batch_size: 1000, timeout: 10s }
exporters:
  otlphttp/backend: { endpoint: ${env:OTEL_BACKEND_ENDPOINT} }
service:
  pipelines:
    traces: { receivers: [otlp], processors: [memory_limiter, tail_sampling, batch], exporters: [otlphttp/backend] }
```

顺序很重要：`memory_limiter` 必须在 pipeline 第一位（在数据进入其他 processor 之前就限流），`batch` 放在最后；顺序错了会在高流量下 OOM 或放大内存峰值。

### 应用侧：环境变量与 Kubernetes 自动注入

```bash
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES="service.namespace=shop,deployment.environment=prod"
export OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy.observability:4317
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_TRACES_SAMPLER=parentbased_traceidratio # 保证各 service 采样决策一致
export OTEL_TRACES_SAMPLER_ARG=0.1
```

`parentbased_traceidratio` 的含义是：如果上游已经做了采样决定就沿用，只有根 span 才按 10% 的比例采样。这样不会出现“前端决定留、后端又随机丢”的不一致。

在 Kubernetes 上如果安装了 OTel Operator，可以用 CRD 自动注入 instrumentation：

```yaml
apiVersion: opentelemetry.io/v1alpha1 # 按 Operator 安装的 CRD 版本核对
kind: Instrumentation
metadata: { name: default }
spec:
  exporter: { endpoint: http://otelcol:4317 }
  propagators: [tracecontext, baggage]
  java:   { image: ghcr.io/grafana/grafana-opentelemetry-java:latest } # 镜像以官方发布为准
  nodejs: {}
  python: {}
# 在 Pod 模板上加注解 instrumentation.opentelemetry.io/inject-java: "true"；用 kubectl describe pod 验证注入
```

### 本地练习：起 Tempo + Collector，验证采样效果

把上面的 Collector YAML 保存为 `otelcol.yaml`，`tempo.yaml` 最小配置如下：

```yaml
server: { http_listen_port: 3200 }
distributor:
  receivers:
    otlp:
      protocols: { grpc: { endpoint: 0.0.0.0:4317 }, http: { endpoint: 0.0.0.0:4318 } }
storage:
  trace: { backend: local, local: { path: /tmp/tempo/blocks }, wal: { path: /tmp/tempo/wal } }
```

启动并生成测试流量：

```bash
# 1. Tempo（本地存储，仅用于练习）
docker run -d --name tempo -p 3200:3200 -p 4317:4317 -p 4318:4318 \
  -v $PWD/tempo.yaml:/etc/tempo.yaml grafana/tempo:2.7.2 -config.file=/etc/tempo.yaml

# 2. Collector：用 --link 访问 tempo，error 全留、其余 10%
docker run -d --name otelcol -p 14317:4317 --link tempo \
  -e OTEL_BACKEND_ENDPOINT=http://tempo:4318 -v $PWD/otelcol.yaml:/etc/otelcol.yaml \
  otel/opentelemetry-collector-contrib:latest --config=/etc/otelcol.yaml

# 3. 生成正常与 error 流量（参数按 telemetrygen 版本验证）
TG=ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest
docker run --rm --network host $TG traces --otlp-endpoint localhost:14317 --otlp-insecure --traces 10
docker run --rm --network host $TG traces --otlp-endpoint localhost:14317 --otlp-insecure --traces 3 --status-code Error
```

预期结果与验收标准：

1. `curl -s localhost:3200/ready` 返回 `ready`。
2. Collector 自身的 metrics 显示 `otelcol_receiver_accepted_spans > 0`，且 exporter 没有持续失败（指标名称按版本核对）。
3. Tempo 的 `/api/search`（或 Grafana Explore → Tempo 数据源）能查到 trace，span 的父子层级完整。
4. 把 tail 策略改成“只保留 error”后重放：正常的 10 条 trace 不再入库，3 条 error trace 仍可查到；用 TraceQL `{ status = error }` 能筛出它们，并能按 `trace_id` 在 Loki 里找到对应的日志（前提是日志里注入了 `trace_id`）。

### 排查“span 不出现”的固定顺序

遇到“应用说发了，但后端查不到 span”，不要乱猜，按这个顺序排查：

1. **应用侧日志**：SDK 有没有报错？exporter 是否连接失败、认证失败？
2. **Collector 自身指标**：`otelcol_receiver_accepted_spans`、`otelcol_exporter_sent_spans` 是否增长？先确认“收到”，再确认“导出”，最后才怀疑 backend。
3. **Backend 查询**：查的时间范围、`service.name` 是否正确，TraceQL 语法是否正确。
4. 本地调试时，可以临时把 exporter 换成 debug exporter 打印收到的 span，确认数据是否到达。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| OTLP 返回 401 / 404 | 凭据或 token scope 错；endpoint 少了 `/otlp` | 核对 Basic auth；Grafana Cloud 使用 `https://otlp-gateway-<region>.grafana.net/otlp` |
| 完全看不到 span | 协议不匹配（gRPC vs HTTP/protobuf）、防火墙拦截、endpoint 写错 | 统一 `OTEL_EXPORTER_OTLP_PROTOCOL`；本地先用 debug exporter 验证 |
| 只有部分 service 有 span | context 没传播，异步/消息边界断链 | 检查 HTTP client 是否 instrument；手动 inject/extract |
| trace 残缺、只有前半段 | tail sampling 多副本把同一 trace 分到不同实例 | 按 traceID 做负载均衡，或让单实例决策 |
| 进程退出时丢最后一批 span | 没调用 SDK 的 `Shutdown` / `ForceFlush` | 注册优雅退出逻辑，先 flush 再退出 |
| Python/Node 打包或多 worker 后没有 span | fork 后 provider 失效；bundler 破坏了 require hook | post-fork 重新初始化；把 OTel 包外部化（不打包） |
| 后端按 service 查不到 | 缺少 `service.name` 或各服务取值不统一 | 统一 `OTEL_SERVICE_NAME` 或 resource attributes |

### 常见误解

- **“tail sampling 百分比 10% 就是保留 10% 的 span”**：tail sampling 的单位是 trace，不是单个 span。它等整条 trace 的 span 到齐后决定整条留或丢，所以同一个 trace 的 span 要么全留要么全丢（这也是它要求同实例路由的原因）。同理，head sampling 在根 span 决定，下游用 `parentbased` 继承，保证整条 trace 一致。
- **“把 user_id 放进 span attribute，方便查某用户的请求”**：这会让 trace 的 cardinality 爆炸，而且用户数据涉及隐私合规。要查某用户的请求，应该用业务日志或专门的业务索引，而不是把高基数字段塞进 trace attribute。
- **“所有请求都应该 100% 采样”**：高流量下 span 存储成本非常高。正确做法是让错误、慢请求全留，正常请求按 5%–10% 采样，并用 tail sampling 保证排障时“想查的都在”。
- **“span 数量多就是 tracing 做得好”**：没有传播、断链的 span 再多也没用；有意义的 trace 是层级完整、关键路径都有覆盖的 trace。
- **“采样比例可以在每个服务各配各的”**：如果每个服务独立随机采样，很难得到完整 trace；要么由根节点决定并用 `parentbased` 传递，要么统一放到 Collector 做 tail sampling。

## 怎么做选择

### Sampling 策略

| 策略 | 决策位置 / 时机 | 典型配置 | 优点 | 代价 |
| --- | --- | --- | --- | --- |
| Head 固定比例 | SDK/Collector，请求开始时 | `parentbased_traceidratio` + `0.1` | 便宜、不需要缓冲、下游决策一致 | 罕见 error 可能被丢掉 |
| Tail：error 全留 | Collector，等整条 trace | `status_code=ERROR` | 排障命中率高 | 需要缓冲，且要同实例路由 |
| Tail：slow request 全留 | Collector | `latency > 500ms` | 直接对齐服务延迟 SLO | 阈值附近可能抖动 |
| Tail：其余按比例 | Collector | `probabilistic 10%` | 仍能看整体分布 | 配置复杂、内存开销高 |

生产常见组合：**error + slow request 全留，其余 5%–10%**；开发环境全采（`always_on`）；压测环境用低比例并关闭 tail sampling 以节省资源。

### Instrumentation 方式与后端

| 选择 | 适用场景 | 代价 |
| --- | --- | --- |
| Auto-instrumentation（agent / Operator / Beyla eBPF） | 快速覆盖 HTTP/gRPC/DB/框架 | span name 与 attributes 不可控，业务语义弱 |
| Manual span | 关键业务路径、跨异步边界 | 开发成本，质量依赖团队规范 |
| Hybrid（推荐） | auto 打底 + 关键路径 manual | 需要团队约定 span name 与 attributes |
| Tempo | 对象存储 + TraceQL，与 Grafana 原生集成 | 需要自行运维 compactor/querier |
| Jaeger | 独立 UI，适合已有 ES/Cassandra 的团队 | 无 TraceQL，存储成本高 |

### 三种 signal 怎么关联

| 关联方向 | 做法 | 解决的问题 |
| --- | --- | --- |
| trace ↔ logs | 应用日志输出 `trace_id`/`span_id`（放 Loki structured metadata），Grafana 配 derived field 双向跳转 | 从慢 span 直接看到那一跳的报错日志 |
| metrics → trace | histogram 配 exemplar，样本携带 `trace_id`；Tempo metrics-generator 生成 span metrics 与 service graph，可用 PromQL 查询 | 从告警/看板上的异常点直接打开 trace |
| trace → metrics | 从慢 span 找到对应 service 的 RED metrics，回到看板确认是否全局现象 | 区分“单次请求偶发慢”和“整体退化” |

## 自测题

1. 用一句话说清 metrics、logs、traces 各自最适合回答什么问题，并举出一个“不该用 tracing”的场景。
2. 写出 `traceparent` 头的各个字段，并解释 `flags` 的采样位有什么作用。
3. Head sampling 和 tail sampling 的区别是什么？tail sampling 多副本部署时为什么必须按 traceID 路由？
4. 为什么 Collector pipeline 里 `memory_limiter` 要放第一位、`batch` 要放最后？
5. 一个请求经过 frontend → api → db，结果 db 的 span 在后端查不到，你会按什么顺序排查？
6. 怎样把 traces、logs、metrics 三者在 Grafana 里关联起来？至少说出两种关联方式。

### 参考答案

1. Metrics 回答“整体趋势、是否越界、要不要告警”；logs 回答“某次事件具体发生了什么、错误内容是什么”；traces 回答“一次请求跨服务的调用路径以及耗时分布”。不该用 tracing 的场景：统计全站 QPS 或计算长期错误率（用 metrics）、审计每条业务事件（用 logs）、纯定时批处理任务（用 metrics 或普通日志即可）。
2. 格式为 `version-trace_id-parent_span_id-flags`。`version` 目前是 `00`；`trace_id` 是 32 位十六进制（16 字节）；`parent_span_id` 是 16 位十六进制（8 字节）；`flags` 最低位表示采样决策（`01` 表示已采样）。下游服务读取它来延续同一个 trace，并让采样决策保持一致。
3. Head sampling 在请求开始时由 SDK 决定是否采样，实现简单、不需要缓冲，但看不到后续是否出错，可能丢掉罕见错误；tail sampling 在 Collector 中等到整条 trace 的 span 到齐后再决定，可以按状态码、延迟等条件保留，但需要内存缓冲。多副本时如果同一条 trace 的 span 被分到不同实例，任何实例都看不到完整 trace，会做出错误决策并产生残缺 trace，所以必须按 traceID 哈希路由到同一实例。
4. `memory_limiter` 必须最先执行，这样在数据进入 tail sampling 等需要大量内存的 processor 前就拒绝超限数据，避免上游把内存打满导致 OOM；`batch` 应放在最后，先攒批再一次性导出，减少网络请求数；如果放前面，批量产生的内存峰值和其他 processor 叠加，可能放大内存压力。
5. 先看应用日志：SDK 是否报错、exporter 是否连接失败；再看 Collector 自身指标：`otelcol_receiver_accepted_spans` 是否增长（收到没有）、`otelcol_exporter_sent_spans` 是否增长且无持续失败（导出没有）；再看后端：时间范围、`service.name`、TraceQL 是否正确；本地可用 debug exporter 验证。先确认收到，再确认导出，最后才怀疑后端。
6. 方式一：日志注入 `trace_id` 并存入 Loki structured metadata，Grafana 配 derived field 实现 trace ↔ logs 双向跳转。方式二：Prometheus histogram 配 exemplar，让 metrics 的异常样本携带 `trace_id`，可从图表跳到 trace。方式三：Tempo metrics-generator 从 span 生成 span metrics/service graph，用 PromQL 在 Grafana 中查询，实现 trace → metrics 的反向定位。

## 与相邻主题的关系 / 延伸阅读

- 指标：[08 Prometheus 与 PromQL](08-Prometheus与PromQL.md)——用 metrics 发现异常、确定时间窗和服务，再进入 trace 定位单次请求。
- 看板：[09 Grafana 看板](09-Grafana看板.md)——Trace 与 Loki 通常都在 Grafana 里通过 Explore 或 panel 查看，drill-down link 和时间范围要对齐。
- 日志：[10 Loki 日志](10-Loki日志.md)——日志里的 `trace_id` 放 structured metadata，不要做成 label；这是 trace 与 logs 关联的关键设计。
- 告警与事故响应：trace 帮你定位原因，但“是否告警、告警怎么升级、事后怎么复盘”仍属于 [12 SLO](12-SLO.md)、[13 告警](13-告警.md) 与 [16 Postmortem](16-Postmortem.md) 等 SRE 主题。
- 官方文档：[OpenTelemetry 文档](https://opentelemetry.io/docs/)、[OTLP 规范](https://opentelemetry.io/docs/specs/otlp/)、[W3C Trace Context](https://www.w3.org/TR/trace-context/)、[Grafana Alloy OTel 组件](https://grafana.com/docs/alloy/latest/reference/components/otelcol/)、[Tempo](https://grafana.com/docs/tempo/latest/)、[TraceQL](https://grafana.com/docs/tempo/latest/traceql/)、[OTel Operator](https://opentelemetry.io/docs/kubernetes/operator/)
- 源 skill：`~/.agents/skills/opentelemetry/SKILL.md`、`~/.agents/skills/opentelemetry/references/collector-config.md`、`~/.agents/skills/opentelemetry/references/instrumentation.md`、`~/.agents/skills/distributed-tracing/SKILL.md`
