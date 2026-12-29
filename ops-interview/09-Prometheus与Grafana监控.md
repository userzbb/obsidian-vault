# Prometheus 与 Grafana 监控

## 一、监控体系总览

### 1.1 可观测性三大支柱

| 类型 | 解决的问题 | 代表技术 | 特点 |
| --- | --- | --- | --- |
| Metrics 指标 | 系统“好不好、忙不忙” | Prometheus、Zabbix、VictoriaMetrics | 聚合、低存储成本、适合告警和趋势 |
| Logs 日志 | “发生了什么、为什么” | ELK/EFK、Loki | 高基数、全文检索、成本高 |
| Traces 链路 | “请求慢在哪一跳” | Jaeger、SkyWalking、Tempo | 微服务调用链，需要埋点/探针 |

实际企业通常三者结合：指标负责发现和告警，日志负责定位细节，链路负责定位微服务调用瓶颈。

### 1.2 黑盒监控与白盒监控

- 黑盒监控（Black-box）：从外部看服务是否可达、响应是否正确，类似“用户视角”。典型工具：Blackbox Exporter（HTTP/TCP/ICMP/DNS 探测）、拨测、curl。只能知道“出故障了”，很难知道“为什么”。
- 白盒监控（White-box）：采集系统内部暴露的指标，如 CPU、内存、连接数、GC、业务 QPS，是“被监控对象主动暴露自身状态”。典型：node_exporter、mysql_exporter、应用 /metrics 接口。知道原因，但需要目标暴露指标。

### 1.3 Pull 与 Push 模型

- Pull（拉取）：Prometheus 主动按周期向目标 `GET /metrics` 抓取。优点：天然知道目标存活（up 指标）、配置集中在服务端、防止服务端被压垮、易于服务发现。缺点：目标要能被 Prometheus 访问（NAT 后、短任务不方便），不适合秒级短生命周期任务。
- Push（推送）：被监控端主动推送到服务端。Pushgateway 用于 Prometheus 生态中补偿短任务、批处理、无法被拉取的场景。注意：Pushgateway 只做中转缓存，不会自动删除推送数据，需自行清理或使用 job 清理接口，且单实例不是高可用。

## 二、Prometheus 架构与组件

### 2.1 核心组件

| 组件 | 作用 |
| --- | --- |
| Prometheus Server | 拉取指标、存储 TSDB、执行 PromQL、触发告警规则 |
| TSDB | 时序数据库，本地磁盘存储，按 2 小时 block 切分，支持 retention |
| Exporters | 把各种系统/中间件指标转为 HTTP `/metrics` 暴露：node_exporter、mysqld_exporter、nginx_exporter、redis_exporter 等 |
| Alertmanager | 接收 Prometheus 告警，做分组、抑制、静默、路由、通知 |
| Pushgateway | 接收短任务 push 的指标，供 Prometheus 抓取 |
| Service Discovery | 自动发现目标：静态配置、file_sd、Consul、Kubernetes、DNS、EC2 等 |
| Web UI / API | 表达式浏览器、Graph、HTTP API 供 Grafana 查询 |

### 2.2 数据模型

- 时间序列 = 指标名 + 一组标签（labels），例如 `http_requests_total{method="GET",status="200"}`。
- 样本 = (timestamp, value)，默认抓取间隔 15s 左右。
- 标签基数（cardinality）要可控：不要使用用户 ID、请求 ID 等高基数字段做标签，会导致内存暴涨。
- 指标名匹配 `[a-zA-Z_:][a-zA-Z0-9_:]*`，标签名 `[a-zA-Z_][a-zA-Z0-9_]*`。

### 2.3 TSDB 与存储

- 默认本地 TSDB，数据按 block 存储，后台压缩，默认保留 15 天（`--storage.tsdb.retention.time=15d`）。
- 可设置 `--storage.tsdb.path=/var/lib/prometheus`。
- 大规模/长期存储可用远程写（remote_write）到 VictoriaMetrics、Thanos、Mimir。
- 可用 `--storage.tsdb.retention.size` 限制磁盘占用。

### 2.4 告警流程

Prometheus 按 evaluation_interval 计算告警规则，pending 持续 `for` 时间后变为 firing，推送给 Alertmanager；Alertmanager 完成去重、分组、抑制、静默，然后按 route 发送到邮件/Webhook/钉钉/飞书等。

## 三、安装与配置

### 3.1 二进制安装示例（systemd）

```bash
# 创建用户与目录
useradd --no-create-home --shell /usr/sbin/nologin prometheus
mkdir -p /etc/prometheus /var/lib/prometheus
wget https://github.com/prometheus/prometheus/releases/download/v2.54.1/prometheus-2.54.1.linux-amd64.tar.gz
tar xf prometheus-2.54.1.linux-amd64.tar.gz
cp prometheus-2.54.1.linux-amd64/{prometheus,promtool} /usr/local/bin/
cp -r prometheus-2.54.1.linux-amd64/{console_libraries,consoles} /etc/prometheus/
chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
```

systemd 单元 `/etc/systemd/system/prometheus.service`：

```ini
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
Group=prometheus
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=30d \
  --web.enable-lifecycle \
  --web.enable-admin-api
Restart=always

[Install]
WantedBy=multi-user.target
```

> ⚠️ 注意：`--web.enable-lifecycle` 开启后可通过 `curl -X POST http://localhost:9090/-/reload` 热加载配置；生产环境谨慎开启 admin API，避免被远程删除数据。

### 3.2 prometheus.yml 示例

```yaml
global:
  scrape_interval: 15s      # 默认抓取间隔
  evaluation_interval: 15s  # 规则计算间隔
  scrape_timeout: 10s       # 单次抓取超时（必须 <= scrape_interval）
  external_labels:
    cluster: prod-hz
    region: cn-hangzhou

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['10.0.0.10:9093']

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    file_sd_configs:
      - files: ['/etc/prometheus/targets/node_*.json']
        refresh_interval: 30s

  - job_name: 'nginx-exporter'
    static_configs:
      - targets: ['10.0.0.21:9113']
        labels:
          env: prod
          service: nginx
```

file_sd 目标文件示例 `/etc/prometheus/targets/node_prod.json`：

```json
[
  {
    "targets": ["10.0.0.11:9100", "10.0.0.12:9100"],
    "labels": {"env": "prod", "role": "app", "region": "hz"}
  }
]
```

### 3.3 relabel_configs 概念

relabel 在抓取前对目标标签做转换，常见动作：

| action | 说明 |
| --- | --- |
| `replace` | 默认动作，正则匹配 source_labels 拼接后替换 target_label |
| `keep` | 只保留匹配正则的目标 |
| `drop` | 丢弃匹配正则的目标 |
| `labelmap` | 将匹配的标签名映射为新标签名 |
| `labeldrop` | 删除匹配的标签名 |
| `hashmod` | 按 hash 分片，用于大集群分片采集者 |
| `labelkeep` | 只保留匹配的标签名 |
| `lowercase` / `uppercase` | 转换大小写 |

示例：只采集 role=app 的主机，并重命名 instance 标签：

```yaml
relabel_configs:
  - source_labels: [role]
    regex: app
    action: keep
  - source_labels: [__address__]
    regex: '([^:]+):\d+'
    target_label: host
  - source_labels: [__meta_kubernetes_pod_name]
    target_label: pod
```

metric_relabel_configs（抓取后、入库前）用于过滤指标、降基数：

```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: 'go_.*|process_.*'
    action: drop
```

> ⚠️ 注意：`relabel_configs` 作用于服务发现得到的原始标签（`__meta_*`、`__address__` 等），`metric_relabel_configs` 作用于样本指标；不要混用。

### 3.4 配置检查与热加载

```bash
promtool check config /etc/prometheus/prometheus.yml
promtool check rules /etc/prometheus/rules/*.yml
curl -X POST http://localhost:9090/-/reload
```

## 四、node_exporter 与常用 Exporter

### 4.1 node_exporter 安装与启动

```bash
useradd --no-create-home --shell /usr/sbin/nologin node_exporter
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xf node_exporter-1.8.2.linux-amd64.tar.gz
cp node_exporter-1.8.2.linux-amd64/node_exporter /usr/local/bin/
```

systemd 单元：

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter \
  --web.listen-address=:9100 \
  --collector.systemd \
  --collector.processes \
  --collector.diskstats \
  --collector.filesystem.mount-points-exclude='^/(dev|proc|sys|run|var/lib/docker/.+)($|/)'
Restart=always

[Install]
WantedBy=multi-user.target
```

常用参数：

- `--web.listen-address=:9100` 监听地址
- `--collector.disable-defaults` 禁用默认采集器（1.4+ 需显式开启）
- `--collector.textfile.directory=/var/lib/node_exporter/textfile_collector` 采集自定义 textfile 指标
- `--collector.filesystem.ignored-mount-points` / `--collector.filesystem.mount-points-exclude`
- `--collector.netdev.device-exclude`
- `--no-collector.<name>` 关闭某采集器

验证：

```bash
curl -s http://localhost:9100/metrics | head
systemctl status node_exporter
```

常见关键指标：

| 指标 | 含义 |
| --- | --- |
| `node_cpu_seconds_total` | CPU 各模式累计秒数，计算使用率 |
| `node_load1/5/15` | 负载 |
| `node_memory_MemTotal_bytes` / `MemAvailable_bytes` | 内存总量/可用 |
| `node_memory_SwapTotal_bytes` / `SwapFree_bytes` | swap |
| `node_filesystem_size_bytes` / `avail_bytes` | 文件系统容量 |
| `node_filesystem_readonly` | 文件系统是否只读（0/1） |
| `node_disk_io_time_seconds_total` | 磁盘 IO 繁忙时间 |
| `node_network_receive_bytes_total` / `transmit_bytes_total` | 网卡流量 |
| `node_network_up` | 网卡状态 |
| `node_timex_sync_status` | NTP 是否同步（1 已同步） |
| `node_time_seconds` | 节点当前时间 |
| `node_boot_time_seconds` | 开机时间 |
| `node_exporter_build_info` | exporter 版本 |
| `node_uname_info` | 主机信息 |
| `node_systemd_unit_state` | systemd 服务状态（需开启 collector） |
| `node_textfile_mtime_seconds` | 自定义 textfile 指标 |

### 4.2 常用 Exporter 一览

| Exporter | 端口 | 监控对象 |
| --- | --- | --- |
| node_exporter | 9100 | Linux 主机 |
| windows_exporter | 9182 | Windows |
| mysqld_exporter | 9104 | MySQL |
| postgres_exporter | 9187 | PostgreSQL |
| redis_exporter | 9121 | Redis |
| nginx-vts-exporter / nginx_exporter | 9113 | Nginx |
| blackbox_exporter | 9115 | 黑盒探测 HTTP/TCP/ICMP/DNS |
| snmp_exporter | 9116 | 网络设备 |
| jmx_exporter | 9404 等 | Java 应用（JMX） |
| cadvisor | 8080 | 容器 |
| kube-state-metrics | 8080 | K8s 资源状态 |
| node_exporter textfile | - | 自定义业务/脚本指标 |
| nvidia dcgm-exporter | 9400 | GPU |

### 4.3 blackbox_exporter 示例

```yaml
scrape_configs:
  - job_name: 'blackbox-http'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets: ['https://www.example.com', 'http://10.0.0.30:8080/health']
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115
```

对应 blackbox.yml 模块：

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_status_codes: [200, 204]
      method: GET
      preferred_ip_protocol: ip4
  tcp_connect:
    prober: tcp
    timeout: 3s
  icmp:
    prober: icmp
```

## 五、指标类型

| 类型 | 含义 | 典型用法 | 示例 |
| --- | --- | --- | --- |
| Counter | 单调递增累计值 | 配合 rate/increase 计算速率 | `http_requests_total` |
| Gauge | 瞬时值，可增可减 | 直接查询或聚合 | `node_memory_MemAvailable_bytes`、温度 |
| Histogram | 直方图，分桶统计 + sum + count | 计算分位数（服务端聚合） | `http_request_duration_seconds_bucket` |
| Summary | 客户端计算分位数，直接暴露 quantile | 单实例分位数，不可跨实例聚合 | `rpc_duration_seconds{quantile="0.99"}` |

- Histogram 会自动生成 `_bucket{le="..."}`、`_sum`、`_count`。分位数用 `histogram_quantile(0.99, sum(rate(..._bucket[5m])) by (le))` 计算，可跨实例聚合。
- Summary 的 quantile 是客户端滑动窗口计算，跨实例无法直接聚合，通常需分别看或只做单机告警。
- 常见选择：需要全局 P99 用 Histogram；低基数、只需单机分位可用 Summary。
- ⚠️ Histogram bucket 边界需要按业务延迟分布设计，否则分位数不准（如全部落在 +Inf 桶）。

## 六、PromQL 基础与常用查询

### 6.1 基础语法

- 选择器：`metric_name{label="value", label2=~"regex"}`；`!=`、`!~` 反向匹配。
- 区间向量：`metric[5m]`，只能用于函数，不能直接作为结果展示。
- 偏移：`metric offset 5m`，`metric[5m] offset 1h`。
- 运算符：`+ - * / % ^`、`== != > < >= <=`、`and or unless`、`on() ignoring() group_left() group_right()`。
- 聚合运算符：`sum avg min max count stddev topk bottomk quantile count_values by without`。
- 内置函数：`rate irate increase delta idelta deriv predict_linear abs ceil floor round clamp clamp_min clamp_max absent absent_over_time changes resets label_replace label_join sort sort_desc time vector scalar histogram_quantile`。

### 6.2 常用查询速查

CPU 使用率（整机，排除 idle）：

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

或按核数：

```promql
(1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (instance)) * 100
```

CPU 各模式占用：

```promql
sum by (instance, mode) (rate(node_cpu_seconds_total{mode!="idle"}[5m])) * 100
```

内存使用率：

```promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

Swap 使用率：

```promql
(1 - node_memory_SwapFree_bytes / node_memory_SwapTotal_bytes) * 100
```

磁盘使用率（按挂载点）：

```promql
(1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs", mountpoint!~"/boot.*"} / node_filesystem_size_bytes) * 100
```

磁盘可用空间 GB：

```promql
node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / 1024^3
```

磁盘 IO 利用率：

```promql
rate(node_disk_io_time_seconds_total[5m]) * 100
```

磁盘读写速率 MB/s：

```promql
rate(node_disk_read_bytes_total[5m]) / 1024 / 1024
rate(node_disk_written_bytes_total[5m]) / 1024 / 1024
```

磁盘 IOPS：

```promql
rate(node_disk_reads_completed_total[5m])
rate(node_disk_writes_completed_total[5m])
```

磁盘 IO 平均延迟（ms）：

```promql
rate(node_disk_read_time_seconds_total[5m]) / rate(node_disk_reads_completed_total[5m]) * 1000
```

网卡流量 Mbps：

```promql
rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*"}[5m]) * 8 / 1024 / 1024
```

网卡丢包/错误：

```promql
rate(node_network_receive_drop_total[5m])
rate(node_network_transmit_errs_total[5m])
```

负载：

```promql
node_load1
node_load5
node_load15
```

运行时间（天）：

```promql
(time() - node_boot_time_seconds) / 86400
```

时间同步差（秒）：

```promql
abs(node_time_seconds - time())
```

目标存活：

```promql
up
up == 0
```

### 6.3 rate / irate / increase 区别

- `rate()`：区间内平均每秒增长率，适合告警和长期趋势。Counter 重置会自动处理。
- `irate()`：取区间内最后两个采样点计算瞬时速率，对突变敏感，适合实时看毛刺，不适合告警（可能抖动）。
- `increase()`：区间内增量总量，约等于 `rate() * 区间秒数`，适合统计“过去 1 小时请求数”。
- `delta()` / `idelta()` 用于 Gauge 的差值；`deriv()` 线性回归斜率。
- ⚠️ 区间 `[5m]` 应至少覆盖 2 个采样点；抓取周期 15s 时 `[1m]` 只有 4 个点勉强够用，太短会得到空值。区间长度需 >= 4 倍 scrape_interval。

### 6.4 聚合与排序

```promql
# 按实例求和，再取全局 Top5
topk(5, sum by (instance) (rate(node_cpu_seconds_total[5m])))

# 按 job 求平均
avg by (job) (up)

# 统计 up==1 的目标数量
count(up == 1)

# 有而不含某标签用 without
sum without (cpu, mode) (node_cpu_seconds_total)
```

### 6.5 histogram_quantile

```promql
# 全局 P99 请求延迟（需要 sum by (le) 保留 le 维度）
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# 按服务分组 P95
histogram_quantile(0.95,
  sum by (le, service) (rate(http_request_duration_seconds_bucket[5m]))
)

# 平均延迟
sum(rate(http_request_duration_seconds_sum[5m]))
/
sum(rate(http_request_duration_seconds_count[5m]))
```

> ⚠️ 注意：做 histogram_quantile 聚合时只能保留 `le` 和希望分组的标签，不能丢掉 `le`；不要对 `_bucket` 做 rate 前先 sum 掉 le。

### 6.6 predict_linear 磁盘预测

```promql
# 预测 4 小时后磁盘可用空间（字节），< 0 表示会满
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[6h], 4 * 3600) < 0
```

常用窗口 6h/1d/4h，预测时间 4h/24h，按业务写入速度调整。

### 6.7 offset / 环比

```promql
# 与 1 天前同时刻比较 QPS
sum(rate(http_requests_total[5m])) - sum(rate(http_requests_total[5m] offset 1d))

# 与 1 小时前比较
sum(rate(http_requests_total[5m])) / sum(rate(http_requests_total[5m] offset 1h))
```

### 6.8 label_replace / label_join

```promql
# 从 instance 提取主机 IP 到 host 标签
label_replace(up, "host", "$1", "instance", "(.*):.*")

# 将多个标签拼接
label_join(up, "endpoint", "-", "job", "instance")
```

label_replace 的四个参数依次为：原指标、目标标签、替换值（正则分组 `$1`）、源标签、正则表达式。不匹配时保留原标签值。

### 6.9 absent / 缺数据检测

```promql
absent(up{job="node"})
absent_over_time(up{job="node"}[10m])
```

> ⚠️ 注意：`absent()` 常用于“目标不存在”的告警；如果只是目标 down，应使用 `up == 0`，两者含义不同。

### 6.10 常用二次计算

```promql
# 过去 24 小时最大值
max_over_time(node_memory_MemAvailable_bytes[24h])
```

## 七、告警规则

### 7.1 规则文件结构

```yaml
groups:
  - name: host-alerts
    interval: 30s
    rules:
      - alert: HostHighCpuUsage
        expr: 100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 80
        for: 5m
        labels:
          severity: warning
          team: infra
        annotations:
          summary: "主机 CPU 使用率高 ({{ $labels.instance }})"
          description: "CPU 使用率 {{ $value | humanizePercentage }}，持续超过 5 分钟"
```

字段说明：

- `expr`：告警表达式，结果为向量且值为 true 时进入 pending。
- `for`：持续满足时长才 firing，避免瞬时抖动误报；设为 `0m` 立即触发（慎用）。
- `labels`：附加/覆盖标签，可用于路由和抑制；常用 severity、team、service。
- `annotations`：通知内容模板，可引用 `{{ $labels.xxx }}`、`{{ $value }}`，支持 `humanizePercentage`、`humanize`、`printf` 等。
- `keep_firing_for`：恢复后继续保持 firing 的时长（如 5m），避免抖动频繁 resolve。
- `interval`：组级别计算间隔，覆盖全局 evaluation_interval。

### 7.2 常见告警表达式

**CPU 使用率过高：**

```yaml
- alert: HostHighCpuUsage
  expr: 100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 85
  for: 10m
  labels:
    severity: warning
  annotations:
    summary: "主机 CPU 使用率超过 85%"
    description: "{{ $labels.instance }} CPU 使用率 {{ $value | printf \"%.1f\" }}%"
```

**内存使用率过高：**

```yaml
- alert: HostHighMemoryUsage
  expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 90
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "主机内存使用率超过 90%"
```

**磁盘空间不足：**

```yaml
- alert: HostDiskSpaceLow
  expr: (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} / node_filesystem_size_bytes) * 100 > 85
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "磁盘使用率超过 85% ({{ $labels.mountpoint }})"
```

**磁盘 4 小时内将满（预测）：**

```yaml
- alert: HostDiskWillFillIn4Hours
  expr: predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[6h], 4 * 3600) < 0
  for: 10m
  labels:
    severity: critical
  annotations:
    summary: "磁盘预计 4 小时内写满 ({{ $labels.mountpoint }})"
```

**目标宕机：**

```yaml
- alert: TargetDown
  expr: up == 0
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "监控目标不可达 {{ $labels.instance }}"
    description: "job={{ $labels.job }} 连续 2 分钟抓取失败"
```

**主机宕机（区分网络/实例）：**

```yaml
- alert: HostDown
  expr: up{job="node"} == 0
  for: 1m
  labels:
    severity: critical
  annotations:
    summary: "主机 {{ $labels.instance }} 无法抓取"
```

**节点重启/异常重启检测：**

```promql
# 开机时间 1 小时内（说明刚重启）
time() - node_boot_time_seconds < 3600
```

```yaml
- alert: HostRecentlyRebooted
  expr: time() - node_boot_time_seconds < 600
  labels:
    severity: warning
  annotations:
    summary: "主机 {{ $labels.instance }} 10 分钟内发生过重启"
```

也可以检测时间序列 reset：`changes(node_boot_time_seconds[15m]) > 0`。

**NTP 时间不同步：**

```yaml
- alert: HostClockNotSync
  expr: node_timex_sync_status == 0
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "主机 {{ $labels.instance }} 时间未同步"
```

```promql
# 节点时间与 Prometheus 时间偏差超过 60 秒
abs(node_time_seconds - time()) > 60
```

```yaml
- alert: HostClockSkew
  expr: abs(node_time_seconds - time()) > 60
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "主机 {{ $labels.instance }} 时间偏差超过 60s"
    description: "偏差 {{ $value | printf \"%.1f\" }} 秒"
```

**磁盘只读：**

```yaml
- alert: HostFilesystemReadOnly
  expr: node_filesystem_readonly == 1
  for: 1m
  labels:
    severity: critical
  annotations:
    summary: "文件系统变为只读 {{ $labels.mountpoint }}"
```

**网卡 down：**

```yaml
- alert: HostNetworkDown
  expr: node_network_up{device!~"lo|docker.*|veth.*"} == 0
  for: 2m
  labels:
    severity: critical
```

**磁盘 IO 高延迟：**

```yaml
- alert: HostDiskHighLatency
  expr: rate(node_disk_read_time_seconds_total[5m]) / rate(node_disk_reads_completed_total[5m]) > 0.1
  for: 10m
```

**配置/规则验证：**

```bash
promtool check rules /etc/prometheus/rules/*.yml
promtool test rules test.yml
```

## 八、Alertmanager

### 8.1 核心概念

- 分组（Grouping）：同类告警合并成一条通知，如相同 alertname+cluster 合并，避免告警风暴。参数：`group_by`、`group_wait`、`group_interval`、`repeat_interval`。
- 抑制（Inhibition）：高级别告警存在时压制低级别告警，例如“主机宕机”时抑制该主机的 CPU/内存告警；按 `source_matchers` 和 `target_matchers` 及 `equal` 标签匹配。
- 静默（Silence）：按 matcher 和起止时间临时屏蔽告警，通常通过 UI/API 创建，用于维护窗口。
- 路由（Route）：树形匹配，根据 labels 匹配 regex 决定通知给谁；`continue: true` 允许继续匹配后续路由。
- 接收器（Receiver）：email、webhook、pagerduty、slack、webhook 转发钉钉/飞书/企业微信、victorops、opsgenie 等。
- 去重（Dedup）：基于标签指纹和通知日志。

### 8.2 alertmanager.yml 示例

```yaml
global:
  resolve_timeout: 5m
  smtp_smarthost: 'smtp.example.com:587'
  smtp_from: 'alert@example.com'
  smtp_auth_username: 'alert@example.com'
  smtp_auth_password: 'xxxxxx'

route:
  receiver: 'default-receiver'
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s        # 首次等待，聚合同组告警
  group_interval: 5m     # 同组新增告警的发送间隔
  repeat_interval: 4h    # 未恢复告警重复提醒间隔
  routes:
    - matchers:
        - severity="critical"
      receiver: 'dingtalk-critical'
      group_wait: 10s
      repeat_interval: 1h
      continue: false
    - matchers:
        - team="database"
      receiver: 'email-dba'
      continue: true
    - matchers:
        - alertname=~"Watchdog|InfoInhibitor"
      receiver: 'null'

inhibit_rules:
  - source_matchers:
      - alertname="HostDown"
    target_matchers:
      - severity=~"warning|critical"
    equal: ['instance']

receivers:
  - name: 'null'
  - name: 'default-receiver'
    webhook_configs:
      - url: 'http://10.0.0.20:8060/dingtalk/webhook/send?key=xxx'
        send_resolved: true
  - name: 'dingtalk-critical'
    webhook_configs:
      - url: 'http://127.0.0.1:8060/dingtalk/dingtalk/send/'
        send_resolved: true
  - name: 'email-dba'
    email_configs:
      - to: 'dba@example.com'
        send_resolved: true
        headers:
          Subject: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
```

> ⚠️ 注意：Alertmanager 的 `receiver` 本身不会自动发钉钉/飞书，需搭配 webhook 转发器（如 prometheus-webhook-dingtalk、alertmanager-webhook-feishu、PrometheusAlert）或自建 webhook 服务。新版用 `matchers` 替代旧版 `match/match_re`。

### 8.3 路由与时间参数理解

- `group_wait`：新组第一次通知前等待，让同组告警收齐。
- `group_interval`：同组已发送后，新告警加入或值变化时的最小发送间隔。
- `repeat_interval`：告警一直未恢复时重复发送间隔。
- 三者都满足后才会再次通知；若告警恢复，直接发送 resolved（`send_resolved: true`）。

### 8.4 静默与抑制 API

```bash
# 创建静默（amtool）
amtool silence add alertname="HostHighCpuUsage" instance="10.0.0.11:9100" \
  --duration=2h --comment="计划内变更" --alertmanager.url=http://localhost:9093

# 查看/过期静默
amtool silence query --alertmanager.url=http://localhost:9093
amtool silence expire <silence-id> --alertmanager.url=http://localhost:9093
```

### 8.5 高可用

Alertmanager 多实例通过 gossip（成员发现）同步静默和通知日志，部署 2 个以上实例避免单点；Prometheus 同时向多个 Alertmanager 发送告警，Alertmanager 之间去重。配置 `--cluster.peer` 指定 peer。

## 九、Grafana 使用

### 9.1 安装与启动

```bash
# 以 apt 为例
sudo apt-get install -y adduser libfontconfig1
wget https://dl.grafana.com/oss/release/grafana_11.1.0_amd64.deb
sudo dpkg -i grafana_11.1.0_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable --now grafana-server
```

默认端口 3000，初始账号 admin/admin，首次登录强制修改密码。

### 9.2 数据源配置

Configuration -> Data Sources -> Add Prometheus：

- URL：`http://10.0.0.10:9090`（Grafana 与 Prometheus 内网互通）
- Access：Server（默认）
- Scrape interval：15s
- 可配置 HTTP headers、Basic Auth、TLS
- 点击 Save & Test，提示 “Successfully queried the Prometheus API” 即成功

也可用 provisioning 文件：

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://127.0.0.1:9090
    isDefault: true
    jsonData:
      timeInterval: 15s
      httpMethod: POST
```

### 9.3 Dashboard 与面板

- 新建 Dashboard -> Add visualization -> 选择数据源 -> 输入 PromQL -> 选择可视化类型（Time series、Stat、Gauge、Bar gauge、Table、Heatmap、Pie chart）。
- 常用配置：Legend 使用 `{{instance}}`、`{{job}}`；Unit 选择百分比/字节/秒；Thresholds 设置颜色阈值；Min/Max、Null value（connected/no value）、Overrides 按标签重写样式。
- Transform：Reduce、Merge、Labels to fields、Filter data by value。
- 导入社区 Dashboard：ID 8919（Node Exporter Full）通过 Grafana.com 导入；选择对应 Prometheus 数据源即可。
- 保存时注意 Folder 和 UID；Dashboard JSON 可用于版本管理（GitOps）。

### 9.4 变量（Variables）

Dashboard settings -> Variables -> New variable：

```text
Name: instance
Type: Query
Query: label_values(node_uname_info, instance)
Refresh: On Time Range Change
```

然后在查询里使用 `instance=~"$instance"`。支持 `$__rate_interval`、`$__interval`、`$__from`、`$__to`、`$__range` 等全局变量。`$__rate_interval` 是 Grafana 为 rate 计算的推荐区间，比手写 `[5m]` 更适配缩放。

> ⚠️ 注意：`label_values(metric, label)` 会向 Prometheus 发查询，大基数标签可能拖慢；变量过多时注意刷新策略选 On Dashboard Load。

### 9.5 Grafana 告警

- Grafana Alerting（Unified Alerting）：在 Alert rules 创建规则，查询 PromQL/LogQL，配置 Reduce（threshold）、Evaluate every、Pending period、Labels、Annotations、Notification policies/Contact points。
- 适合与 Grafana 已有数据源结合；但多数企业仍以 Prometheus Rule + Alertmanager 为主，Grafana 告警作为补充或可视化告警管理。
- 注意 Grafana 8+ 的统一告警与旧版面板告警不互通，面试时区分即可。

## 十、监控实战搭建步骤

### 10.1 目标

一台 Prometheus/Alertmanager/Grafana 服务器 + 多台被监控 Linux 主机，采集节点指标，配置邮件/webhook 告警，Grafana 展示 Node Exporter Full 面板。

### 10.2 步骤清单

1. 规划 IP/主机名/防火墙：Prometheus 允许被监控机访问 9090（反向），被监控机允许 Prometheus 访问 9100；Grafana 访问 3000；Alertmanager 9093。实际部署时通常仅 Prometheus 能访问各 exporter 9100。
2. 各节点部署 node_exporter（systemd），`curl localhost:9100/metrics` 验证。
3. Prometheus 服务器部署 Prometheus，配置 `prometheus.yml`，targets 加入全部 node_exporter 地址，`rule_files` 指向告警规则。
4. `promtool check config` -> `systemctl restart prometheus` -> Web UI 检查 Status/Targets 全部 UP，Graph 查询确认有数据。
5. 部署 Alertmanager，配置路由、接收器、抑制规则；Prometheus 的 `alerting.alertmanagers` 指向它。测试 `amtool alert` 或在 Prometheus 手动触发一条测试规则，确认收到通知。
6. 编写 rules/host.yml，包含 CPU、内存、磁盘、目标 down、重启、时间不同步、磁盘预测等规则；`promtool check rules` 校验。
7. 部署 Grafana，添加 Prometheus 数据源，导入 8919 面板，设置告警和通知渠道。
8. 验证：人为停掉一个 node_exporter，等待 `for` 后确认告警触发并在 Alertmanager 收到；恢复后确认 resolved。
9. 运维收尾：配置 Prometheus 数据保留期、磁盘空间监控、Prometheus 自身监控（`up{job="prometheus"}`、`prometheus_tsdb_*`），配置 Alertmanager 高可用/备份，防火墙白名单，限制 9090/9093 对外暴露。

### 10.3 验证命令

```bash
# 目标状态
curl -s 'http://localhost:9090/api/v1/targets' | jq '.data.activeTargets[] | {job:.labels.job, instance:.labels.instance, health:.health}'

# 立即查询
curl -sG 'http://localhost:9090/api/v1/query' --data-urlencode 'query=up' | jq .

# 规则状态
curl -s http://localhost:9090/api/v1/rules | jq '.data.groups[].rules[] | {name:.name, state:.state, health:.health}'

# 告警状态
curl -s http://localhost:9090/api/v1/alerts | jq .
curl -s http://localhost:9093/api/v2/alerts | jq .
```

## 十一、监控设计原则与常见指标

### 11.1 USE 方法（资源维度）

针对每个资源（CPU、内存、磁盘、网络、连接池）关注：

- Utilization 使用率：CPU 使用率、磁盘使用率、带宽利用率
- Saturation 饱和度：load、内存 swap 使用、磁盘 IO 队列、网络丢包重传
- Errors 错误：CPU steal、OOM、磁盘 IO error、网卡 errs/drop

### 11.2 RED 方法（服务维度）

针对每个服务/接口关注：

- Rate 请求速率（QPS）
- Errors 错误率（5xx / 总请求）
- Duration 延迟（P50/P95/P99）

### 11.3 四大黄金信号

延迟、流量、错误、饱和度（Latency, Traffic, Errors, Saturation）。

### 11.4 告警设计原则

- 告警要可行动（actionable）：每条告警都应告诉值班人下一步做什么，不要为纯观察指标告警。
- 分级：critical（立即处理）、warning（工作时间/趋势）、info（仅记录）。避免 phone/短信轰炸。
- 用症状告警（用户受影响、SLO 违反），资源阈值告警作为辅助；避免只做阈值告警导致误报/漏报。
- 必须设置 `for` 去抖；尽量使用 `predict_linear` 做磁盘提前量；对关键业务加黑盒拨测。
- 避免告警风暴：合理 group_by、抑制规则、inhibit、repeat_interval；变更窗口用 silence。
- 指标命名与标签规范统一（env、service、role、cluster），控制基数。
- 监控系统自身也要监控：Prometheus TSDB 健康、抓取失败、规则评估失败、Alertmanager 通知失败。
- 定期复盘告警：哪些是噪音、哪些没被发现，持续优化阈值和规则。

### 11.5 常见业务/中间件监控项

- Nginx：QPS、4xx/5xx、活跃连接、upstream 响应时间、等待连接。
- MySQL：QPS/TPS、连接数、慢查询、主从延迟（Seconds_Behind_Master）、InnoDB buffer pool、锁等待。
- Redis：内存使用、命中率、evicted keys、连接数、持久化耗时、主从偏移。
- JVM：堆内存、GC 次数/时间、线程数、类加载。
- 容器/K8s：Pod 重启次数、OOMKilled、节点资源、Deployment 可用副本、PVC 使用率。
- 网络：接口流量、丢包、错误、TCP 重传、连接状态（TIME_WAIT）。

## 十二、日志监控简介

### 12.1 Loki

- Grafana 出品，轻量日志聚合，索引日志标签而非全文，成本低。
- 组件：loki（写/读）、promtail（/Alloy，采集 agent）、Grafana（查询展示）。
- LogQL 示例：`{job="nginx"} |= "error" | json | status >= 500`，指标派生 `rate({job="nginx"}[5m])`。
- 与 Prometheus 标签模型一致，适合与指标联动（exemplar/日志跳转）。

### 12.2 ELK/EFK

- Elasticsearch 存储与检索、Logstash/Fluentd/Fluent Bit 采集与解析、Kibana 展示。
- 架构：Filebeat/Filebeat -> Kafka（削峰）-> Logstash -> ES -> Kibana；ES 需要分片、副本、ILM 生命周期管理、JVM 堆与磁盘水位控制。
- 适合全文检索、复杂分析和审计；资源消耗比 Loki 高，运维复杂度更高。

### 12.3 日志与监控关系

- 日志用于排障与审计，指标用于趋势与告警；常见做法是告警触发后在 Grafana 中跳转 Loki/ES 查询同一时间窗日志。
- 日志采集需注意：不要采集时丢失（多行日志、文件切割 inode 变化）、脱敏、保留期、磁盘限速。

## 十三、Zabbix 对比与简介

### 13.1 Zabbix 简介

- 传统企业级监控，C/S 架构，有 Web UI，内置数据库（MySQL/PostgreSQL/TimescaleDB）。
- 组件：Zabbix Server、Zabbix Agent/Agent2、Proxy（分布式代理）、Web Frontend、数据库。
- 数据采集方式：Agent 主动/被动、SNMP、IPMI、JMX、ICMP、HTTP Agent、脚本、自动发现（LLD）。
- 告警：触发器（Trigger）、动作（Action）、媒介（Email/Webhook/脚本）、升级（Escalation）、维护周期（Maintenance）。
- 优势：开箱即用、主机模板丰富、网络设备/SNMP/Windows 支持好、自带告警和权限、适合传统 IDC。
- 劣势：时序存储扩展性不如 Prometheus、PromQL 灵活度低、配置通过 DB/UI 不便于 GitOps、K8s/云原生动态发现弱、采集压力在 Server/Proxy。

### 13.2 Zabbix vs Prometheus

| 维度 | Prometheus | Zabbix |
| --- | --- | --- |
| 架构 | Pull 为主、无中心 DB 依赖、TSDB 本地 | C/S，Server+DB+Web |
| 采集 | Exporter /metrics | Agent、SNMP、脚本、LLD |
| 查询 | PromQL，灵活强大 | 触发器函数、SQL 报表 |
| 告警 | Alertmanager 独立，路由/抑制/静默成熟 | 内置 Action/媒介/升级，开箱即用 |
| 扩展 | 联邦、远程写、分片 | Proxy 分布式 |
| 动态发现 | K8s/Consul/DNS 服务发现强 | 自动发现+模板，云原生略弱 |
| 长期存储 | 需 Thanos/Mimir/VictoriaMetrics | DB 分区/TimescaleDB |
| 适用 | 云原生、容器、DevOps | 传统主机、网络设备、企业统一监控 |

> ⚠️ 注意：企业常混合使用——Prometheus 管 K8s/应用，Zabbix 管网络设备/Windows/存量主机，或通过 exporter 把 Zabbix 数据接入 Grafana。

## 十四、常见故障排查

### 14.1 Target Down（抓取失败）

排查顺序：

1. Prometheus UI -> Status -> Targets，看 Error 内容（connection refused、context deadline exceeded、401、404、no such host 等）。
2. 在 Prometheus 服务器上直接访问目标：`curl -v http://target:9100/metrics`，确认网络、防火墙、端口。
3. 检查 exporter 进程：`systemctl status node_exporter`、`ss -lntp | grep 9100`、`journalctl -u node_exporter -n 100`。
4. 检查 config：`promtool check config`，确认 targets 拼写、端口、relabel 是否误删目标。
5. 检查 scrape_timeout 是否过小、指标量是否过大导致超时；看 Prometheus 自身指标 `prometheus_target_scrapes_exceeded_sample_limit_total`、`scrape_duration_seconds`。
6. DNS 解析问题：Prometheus 容器内 DNS 与宿主机不同，尝试改用 IP。
7. 若是 K8s 目标，查 RBAC、Service/Pod 端口名、Pod 是否 Running、networkpolicy。

### 14.2 数据断点

1. `up` 指标是否有 0 的时段；查看 TSDB 是否磁盘满、Prometheus 是否重启/OOM。
2. 查询 Grafana 时间范围、时区是否一致；采集间隔与面板 min interval 是否导致稀疏。
3. 检查 `prometheus_tsdb_head_series`、`prometheus_tsdb_wal_fsync_duration_seconds`、磁盘 IO、时钟漂移。
4. 排查 Prometheus 日志：`journalctl -u prometheus | grep -Ei "error|warn|corrupt|out of order"`。
5. 检查是否因规则/relabel 变化导致 series 被丢弃；检查 `--storage.tsdb.retention.time` 是否数据被提前清理。
6. 网络抖动导致连续抓取失败，查看抓取 duration 和失败计数。
7. 若使用远程写，检查队列 `prometheus_remote_storage_samples_pending`、remote write 失败重试。

### 14.3 告警风暴

1. 现象：大量主机/服务同时告警，通知渠道被刷爆。
2. 常见原因：网络抖动/机房故障、Prometheus 自身宕机或抓取失败导致全部 `up==0` 误报、大规模重启、下游依赖故障引发连锁业务告警、错误阈值/无 for、配置变更。
3. 处理：
   - 先止血：给通知渠道降噪（临时 silence 明显噪音告警，或调整 Alertmanager repeat/group；对全局故障用 inhibit_rules 抑制衍生告警）。
   - 快速定位根因：看 Grafana 总览、网络/核心依赖、Prometheus 自身 up 与抓取失败、变更记录。
   - 修复根因后恢复：清理 silence，确认 resolved 通知。
4. 预防：分组（group_by 加 cluster/service）、抑制（下游依赖故障抑制上游业务告警）、分级路由（critical 才电话/短信）、去抖 for、控制单告警负责人的数量和重复间隔、对 Prometheus/Alertmanager 做高可用、设置 Watchdog 死信告警（Alertmanager 自身告警）。

### 14.4 其它常见问题

- **Prometheus 内存持续上涨**：高基数（label 值过多）或抓取目标激增；看 `/tsdb-status` 和 `prometheus_tsdb_head_series`，用 metric_relabel_configs 丢弃无用指标，避免高基数标签。
- **Grafana 面板 No data**：数据源 URL 不对、时间范围无数据、PromQL 标签不匹配、dashboard 变量选项为空、时钟不同步。
- **规则不触发**：检查 rule_files 路径、`promtool check rules`、Prometheus 是否成功加载规则、表达式结果是否为向量、for 时间是否未到、Alertmanager 是否可达。
- **Alertmanager 收不到告警**：查 Prometheus `/api/v1/alerts` 是否有 firing，Alertmanager `/api/v2/alerts` 是否收到，路由匹配、receiver 配置、webhook 转发服务可用性、网络/证书。
- **磁盘写满**：Prometheus retention 设置过大或 WAL 未压缩，及时调小 retention 和 size，清理旧数据；监控 Prometheus 自身磁盘。

## 十五、高频面试题与答案

**Q1：Prometheus 的架构和核心组件？**
A：Prometheus Server（采集、TSDB 存储、PromQL 查询、规则评估）、Exporters（暴露指标）、Alertmanager（告警分组/路由/抑制/静默/通知）、Pushgateway（短任务推送中转）、服务发现（K8s/Consul/DNS/file_sd 等）。数据流：服务发现/静态配置 -> 抓取 `/metrics` -> TSDB -> PromQL/规则 -> Alertmanager -> 通知渠道；Grafana 通过 Prometheus HTTP API 展示。

**Q2：Prometheus 为什么用 Pull 而不是 Push？**
A：Pull 让服务端控制采集频率和负载，天然通过 `up` 判断目标存活，配置集中，便于服务发现和统一标签；Push 适合短生命周期任务（配合 Pushgateway）、NAT 后目标等。Pushgateway 的局限是数据不会自动清理、单点、无法替代 pull 的主体地位。

**Q3：Counter、Gauge、Histogram、Summary 区别？**
A：Counter 只增累计，用 rate/increase 算速率；Gauge 瞬时值可增可减；Histogram 服务端分桶，暴露 bucket/sum/count，可用 histogram_quantile 聚合算全局分位；Summary 客户端算分位（quantile 标签），不可跨实例聚合。需要跨实例聚合的分位数选 Histogram。

**Q4：rate、irate、increase 区别？用哪个告警？**
A：rate 是区间平均速率，平滑且处理 counter reset，适合告警；irate 取最后两个点瞬时速率，适合看实时毛刺但不适合告警（抖动）；increase 是区间总量（rate*秒数），适合统计请求量。告警一般用 rate。

**Q5：PromQL 怎么算 CPU 使用率和内存使用率？**
A：CPU：`100 - avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m]))*100`；内存：`(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100`。注意内存用 MemAvailable 而不是 MemFree。

**Q6：什么是 relabel_configs 和 metric_relabel_configs？**
A：relabel_configs 在抓取前作用于服务发现目标及其 `__meta_*`/`__address__` 标签，用于筛选目标、改写 instance/job、添加标签；metric_relabel_configs 在抓取后入库前作用于指标样本，用于丢弃高基数/无用指标、改写标签。两者 regex 都默认全匹配，replace 用 `$1` 引用分组。

**Q7：告警规则的 for、labels、annotations 作用？如何防抖？**
A：expr 满足后先进入 pending，持续 for 时间才 firing，防止瞬时抖动；labels 用于路由、分组、抑制和去重；annotations 是通知模板内容；防抖还可用 keep_firing_for、合理 group_wait/group_interval/repeat_interval 和抑制规则。

**Q8：Alertmanager 的分组、抑制、静默区别？**
A：分组是把同组告警合并成一条通知减少噪音（group_by）；抑制是在高级别告警存在时压制相关低级别告警（如 HostDown 抑制该主机 CPU 告警，靠 inhibit_rules 的 equal 标签匹配）；静默是按 matcher 和时间段人为屏蔽，用于维护，通过 UI/API/amtool 创建。

**Q9：告警风暴怎么处理？**
A：先通过分组/抑制/静默止血，避免通知渠道被打爆；定位根因（网络、核心依赖、Prometheus 自身故障、批量变更）；降噪设计：合理 group_by 和 repeat_interval、分级通知、inhibit_rules、for 去抖、症状告警优先、Watchdog 监控告警链路本身；事后复盘规则。

**Q10：Prometheus 数据存储和保留策略？大规模怎么办？**
A：本地 TSDB 按 block 存储，2 小时 block + 压缩，默认保留 15d，可通过 `--storage.tsdb.retention.time/size` 调整；大规模用联邦（federation）、分片（hashmod）、远程写 VictoriaMetrics/Thanos/Mimir 做长期存储与全局查询；控制高基数标签。

**Q11：Histogram 如何算 P99？为什么需要 by(le)？**
A：`histogram_quantile(0.99, sum by(le)(rate(http_request_duration_seconds_bucket[5m])))`。histogram_quantile 需要输入每个桶的累计计数并按 le 分组，聚合时必须保留 le，否则无法插值。多个实例的 bucket 要先 rate 再 sum 才能算全局分位；不能用平均 P99 代替全局 P99。

**Q12：磁盘告警怎么做更合理？**
A：除使用率阈值（如 >85%）外，用 `predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0` 预测 4 小时内写满，提前处理；排除 tmpfs/overlay 等虚拟文件系统；结合 inode 使用率告警（`node_filesystem_files_free / node_filesystem_files`）。

**Q13：如何监控一台主机是否重启、时间是否同步？**
A：重启：`time() - node_boot_time_seconds < 600` 或 `changes(node_boot_time_seconds[15m]) > 0`；时间同步：`node_timex_sync_status == 0` 未同步，或 `abs(node_time_seconds - time()) > 60` 偏差告警（需 node_exporter 的 timex collector，部分系统需 chrony/ntpd 正常运行）。

**Q14：Grafana 中 `$__rate_interval` 和 `[5m]` 区别？**
A：`$__rate_interval` 由 Grafana 根据当前时间范围和面板宽度动态计算，保证 rate 至少覆盖 4 个抓取点，避免缩放时数据点不足或过度平滑；`[5m]` 是固定窗口，范围很大时可能平滑掉毛刺、范围很小时数据点不足。

**Q15：Prometheus 和 Zabbix 怎么选？**
A：Prometheus 适合云原生/K8s/容器、服务发现、PromQL 灵活查询、告警生态成熟、可用 GitOps 管理配置；Zabbix 适合传统主机、网络设备 SNMP、Windows、开箱即用的模板/告警媒介和权限管理、IDC 存量环境。两者可共存，Zabbix 管基础资源和网络设备，Prometheus 管应用与云原生，Grafana 统一展示。

**Q16：监控体系怎么设计？**
A：按 USE（资源）和 RED（服务）建模，覆盖主机、中间件、应用、业务、网络；指标+日志+链路结合；建立分级告警和值班流程；控制指标基数和采集成本；监控自身（Prometheus/Alertmanager/Grafana）；定期告警复盘和容量规划，关注 SLO。

**Q17：Prometheus 抓不到数据如何一步步排查？**
A：看 Targets 页 Error -> 在 Prometheus 主机 curl 目标 `/metrics` 验证网络/端口 -> 检查 exporter 进程和日志 -> 检查防火墙/SELinux/安全组 -> 检查配置与 relabel（是否被 drop）-> 检查抓取超时和指标量 -> 检查 DNS -> 检查 Prometheus 自身日志与资源。K8s 环境额外查 RBAC/网络策略/端口名。

**Q18：Pushgateway 的使用场景和坑？**
A：用于批处理任务、短生命周期 Job、无法被拉取的 NAT 后服务；任务结束前 push 结果，Prometheus 抓取 Pushgateway。坑：数据不会自动删除（需 `DELETE /metrics/job/xxx` 或定时清理），会掩盖目标宕机（Pushgateway 仍在，up 指标不反映真实任务），不适合高频高基数指标，本身单点，生产需配合 cleanup 和监控。
