# 09 · Grafana 看板：把 query 变成 on-call 能一眼读懂的视图

## 一句话看懂

Grafana 是一个把数据源里的查询结果画成图表、表格和状态卡的 Web 工具；看板（dashboard）本质是一份 JSON 文档。它负责展示和帮助定位问题，不负责决定告警策略。

## 为什么需要它：查询能跑，为什么还是不知道发生了什么

上一篇文章里，你已经能在 Prometheus 里写出 `sum by (service) (rate(http_requests_total[5m]))`。但凌晨两点值班时，没人愿意在查询框里一个个手敲 PromQL，还要自己心算“0.0007 算不算高”“这个数字比昨天同时段高了多少”。

真实场景是这样的：告警响铃，你打开 Grafana，5 秒内要回答三个问题：

1. **现在是否故障？** 是只有 checkout 报错，还是整个集群都挂了？
2. **影响哪个服务、哪个版本、哪个机房？** 是某次发布引入的，还是某个下游依赖超时？
3. **从哪里开始查？** 哪张图点进去能看日志、看链路、看 runbook？

如果团队没有统一看板，每个人临时拼查询、口径不一、时间范围不同，排障会变成“开会念数字”。Grafana 把 Prometheus 的查询、阈值颜色、部署变更事件（annotation）和跳转链接（link）组织成一屏，让值班的人不需要写查询也能快速判断。

需要先明确一条边界：**看板不是告警系统**。看板告诉你“现在多糟、从什么时候开始”，是否叫醒人、叫醒谁，由 Prometheus alerting rule 和 Alertmanager（或 Grafana unified alerting）根据 SLO 决定。Grafana 11 已经移除了面板级的 legacy alert，旧教程里的“在 panel 上配 alert”已经过时。

## 核心概念逐个讲

### 1. dashboard 是一份 JSON 文档

你在 Grafana UI 上拖拽、改颜色、加 panel，Grafana 在背后编辑的是一份 JSON。UI 只是编辑器。理解这一点，才能理解本篇文章后面所有的实践：**把 JSON 放进 Git、由 CI 校验并推送**，叫做 dashboard as code（看板即代码）。

```text
dashboard { uid, title, schemaVersion, time, refresh, templating, panels[], annotations, links }
panel     { id, type, title, gridPos, datasource, targets[], fieldConfig, options, transformations, links }
target    { refId, expr, legendFormat, instant }
```

几个关键字段的身份：

- `uid`：稳定标识，链接、HTTP API、Git 文件名都用它。不要复用，也不要在重建时换掉。
- `id`：数据库内部数字，新建时为 `null`，更新时由服务端维护。
- `version`：每次保存递增，用于乐观锁。
- `targets`：一个 panel 里的查询列表，每个查询的 `refId`（A/B/C）在 panel 内唯一，`expr` 是 PromQL，`legendFormat` 用 `{{label}}` 渲染图例。
- `fieldConfig.defaults`：单位（unit）、阈值（thresholds）、小数位等显示配置。
- `options`：图例位置、tooltip、reduce 计算方式等组件级配置。
- `transformations`：在查询结果返回之后，按数组顺序做二次加工（合并、重命名、计算错误率、过滤 Top N）。

### 2. 布局：24 列网格 gridPos

Grafana 的页面宽度被划分成 24 列。每个 panel 用 `gridPos: {x, y, w, h}` 定位：

- `x` 是起始列（0–23），`w` 是宽度（1–24）。
- 常用宽度：整行 `w: 24`、半行 `w: 12`、三分之一 `w: 8`、四分之一 `w: 6`。
- `y` 是起始行，`h` 是高度（一格约 30px）；panel 不能重叠。

建议显式写出每个 panel 的 `x/y/w/h`，不要依赖 Grafana 的自动排版——自动排版在数据或版本变化时可能换位置，显式坐标才能保证在每台电脑上长得一样。

### 3. Panel 类型的选型

| panel 类型 | 适合表达 | 典型用法 |
| --- | --- | --- |
| `timeseries` | 随时间变化的趋势 | QPS、错误率曲线、延迟分位数 |
| `stat` | 一个当前值 + 颜色 | “所有 target 是否 UP”“剩余 error budget” |
| `gauge` | 一个值在量程中的占比 | CPU 使用率、磁盘占用百分比 |
| `table` | 多列当前状态 | 每个服务的错误率排名、每个实例的状态 |
| `logs` / `traces` | 日志行 / 链路列表 | 从看板直接跳到 Loki / Tempo |
| `heatmap` | 分布随时间变化 | 延迟直方图 |

`table` panel 通常配 `instant: true` 取当前瞬时值；日志和链路 panel 用 `${__from}` / `${__to}` 把当前 dashboard 的时间范围带过去，保证你看到的日志和图上的尖峰是同一时间段。

### 4. Variable：一份看板适配多个服务/集群

如果给每个服务、每个集群都复制一份 dashboard，维护会很快失控。**Variable（模板变量）**让同一份看板跟随下拉框切换：

```text
label_values(up, job)                                     取 job 的所有取值作为下拉项
label_values(kube_pod_info{namespace="$namespace"}, pod)  级联变量：先选 namespace 再取 pod
```

要点：

- `multi: true` + `includeAll: true` 时，Grafana 会把 `$job` 展开成一组正则 OR 形式的值（配合 `allValue: ".*"`）。所以查询里 **必须写 `job=~"$job"`，不能写 `job="$job"`**，否则多选时直接无数据。
- 数据源也可以用 variable（`${datasource}`）表示，这样迁移 Prometheus 地址时不需要改每个 panel 的查询。
- `templating.list` 里的 `refresh: 1` 表示加载时取一次，`2` 表示时间范围变化时重新取。

### 5. Transformation：在查询结果上做计算

有些指标 Prometheus 里没有直接暴露，比如“错误请求占总请求的百分比”。可以在 panel 里发两个 query（`Value #A` 是错误数，`Value #B` 是总数），再用 transformation 计算：

```json
"transformations": [
  {"id": "merge", "options": {}},
  {"id": "organize", "options": {"excludeByName": {"Time": true}, "renameByName": {"Value #A": "errors", "Value #B": "total"}}},
  {"id": "calculateField", "options": {"alias": "Error %", "mode": "binary", "binary": {"left": "errors", "right": "total", "operator": "/"}}}
]
```

把这段数组放进 panel 对象的 `transformations` 字段。注意**顺序重要**：

1. `merge` 把两个 query 的结果按行合并。
2. `organize` 隐藏时间列，并把默认列名 `Value #A`、`Value #B` 重命名为 `errors`、`total`。
3. `calculateField` 的 `binary` 模式按“字段名”取左右值，所以必须在 `organize` 改名之后才能用 `"left": "errors"`。

之后还可以继续加 `filterByValue`（只保留 Error % > 1% 的行）、`sortBy` 和 `limit`（做 Top N）。

### 6. 单位、阈值、注解、链接

| 元素 | 关键点 | 常见错误 |
| --- | --- | --- |
| `unit` | `reqps`（每秒请求）、`percentunit`（0–1 的小数）、`percent`（0–100 的百分数）、`ms`、`s`、`bytes`、`short` | 把 0–1 的比值配成 `percent`，坐标轴直接差 100 倍 |
| `thresholds` | 第一步必须是 `value: null`；`mode: absolute` 按绝对值，`percentage` 相对 min/max | 忘了 `value: null` 这一步导致阈值不生效 |
| `annotations` | 在时间轴上叠加事件：部署、feature flag 切换、target 变化 | 每个 annotation 都会额外跑一次 query，配太多会拖慢看板 |
| `links` | 支持 `${__field.labels.service}`、`${__value.raw}`、`${__from}`/`${__to}` 变量 | 跳转日志/链路时没带时间范围，对不上尖峰 |

阈值颜色的语义要固定下来：**绿色 = 正常，黄色 = 接近 SLO 边界，红色 = 已违反或需要立即处理**。颜色只用于“可行动”的状态；普通曲线不要用彩虹色，否则同一个 metric 在不同看板上颜色含义不一致，值班的人会被误导。

### 7. on-call 看板的信息层级

一张给值班人用的看板，信息顺序比图表美观重要：

- **第一行回答“现在是否故障”**：SLO/可用性、error budget 剩余、burn rate、当前活跃告警。
- **第二行按 RED 展示服务入口**：Rate（请求速率）、Errors（错误率）、Duration（延迟）；资源层用 USE：Utilization（使用率）、Saturation（饱和度）、Errors（错误数）。
- **默认时间范围**：故障排查 `now-1h`，看趋势 `now-6h`；refresh 30s–1m，不要 5s（Prometheus 本来就是 15s 抓一次，5s 刷新只会白耗 CPU）。
- 用 row 折叠细节，首屏不超过约 12 个 panel。
- 每个异常 panel 都要有 **drill-down link**：runbook、Loki 日志查询、Tempo 链路搜索，并带上 service 和时间范围。
- 部署/feature flag 用 annotation 叠加在图上，才能回答“是不是这次发布引起的”。

## 它怎么工作：从需求到上线的标准流程

1. **定义观众与问题**：on-call 关心“是否故障、下一步点哪里”；容量评审关心“未来趋势”。两者不要塞进同一屏。
2. **选 metric**：优先使用已有的 recording rule，确认 cardinality 和查询开销；没有合适的 metric 时先回到 [08 Prometheus 与 PromQL](08-Prometheus与PromQL.md) 补指标。
3. **画布局**：先在纸上（或文字里）列 row 和 panel 清单，再确定 `gridPos`；首屏只放做判断用的信息。
4. **搭 JSON 骨架**：先定 `uid`、`title`、`time`、`refresh`、data source variable、job/service variable。
5. **填 panel 并交付**：补 query、legend、unit、threshold、description、transformation、link；用 `jq empty` 校验 JSON，再通过 provisioning 或 API 推送，`GET /api/dashboards/uid/<uid>` 回读确认，最后和值班同事走一遍“看到异常后点哪里”。

**决策点**：provisioning 适合“文件是唯一真相”的自建 Grafana；HTTP API 适合多环境、Grafana Cloud 或按服务动态推送；Terraform 适合已有 IaC 流程的团队。**三者不要混用同一份 dashboard**，否则会出现“UI 改了、文件又覆盖”的漂移。

## 跟着做一遍

### 一份可以推送的最小 dashboard JSON

下面这份 JSON 定义了两个 panel（一个 stat 判断所有 target 是否在线，一个 timeseries 看请求速率），一个 `job` 下拉变量，一个 `Target changes` annotation 和一条外部链接：

```json
{
  "uid": "lab-api", "id": null,
  "title": "Lab Overview",
  "schemaVersion": 40,
  "time": {"from": "now-1h", "to": "now"}, "refresh": "30s",
  "templating": {"list": [
    {"name": "job", "label": "Job", "type": "query",
     "datasource": {"type": "prometheus", "uid": "prometheus"}, "query": {"query": "label_values(up, job)", "refId": "A"},
     "refresh": 1, "includeAll": true, "multi": true, "allValue": ".*", "current": {"selected": true, "text": ["All"], "value": ["$__all"]}}
  ]},
  "panels": [
    {"id": 1, "type": "stat", "title": "All targets up",
     "gridPos": {"x": 0, "y": 0, "w": 6, "h": 4}, "datasource": {"type": "prometheus", "uid": "prometheus"},
     "targets": [{"refId": "A", "expr": "min(up{job=~\"$job\"})", "instant": true}],
     "options": {"reduceOptions": {"calcs": ["lastNotNull"]}, "colorMode": "background"}, "fieldConfig": {"defaults": {"unit": "short", "thresholds": {"mode": "absolute", "steps": [
       {"value": null, "color": "red"}, {"value": 1, "color": "green"}]}}}},
    {"id": 2, "type": "timeseries", "title": "Prometheus request rate",
     "gridPos": {"x": 6, "y": 0, "w": 18, "h": 8}, "datasource": {"type": "prometheus", "uid": "prometheus"},
     "targets": [{"refId": "A", "expr": "sum by (job) (rate(prometheus_http_requests_total{job=~\"$job\"}[$__rate_interval]))", "legendFormat": "{{job}}"}],
     "fieldConfig": {"defaults": {"unit": "reqps"}}, "options": {"legend": {"displayMode": "table", "placement": "bottom", "calcs": ["lastNotNull"]}}}
  ],
  "annotations": {"list": [
    {"name": "Target changes", "enable": true, "datasource": {"type": "prometheus", "uid": "prometheus"}, "expr": "changes(up{job=~\"$job\"}[5m]) > 0", "step": "60s", "iconColor": "blue", "titleFormat": "{{job}} changed"}
  ]},
  "links": [{"title": "Prometheus targets", "url": "http://localhost:9090/targets", "targetBlank": true, "type": "link"}]
}
```

字段说明与容易踩错的地方：

| 字段 | 说明 |
| --- | --- |
| `uid` | 稳定标识，link 和 API 都用它，不要复用 |
| `schemaVersion` | Grafana 11.3 用 40；11.6+/12 用 41；旧版本打开时会被自动迁移 |
| `templating.list` | variable 定义；`refresh: 1` 加载时取一次，`2` 时间变化时再取 |
| `targets` | `refId` 唯一，`expr` 是 PromQL，`legendFormat` 用 `{{label}}` |
| `fieldConfig.defaults` | unit 与 threshold；`percentunit` 是 0–1，不是 0–100 |
| `$__rate_interval` | Grafana 自动计算的窗口，比固定 `[5m]` 更适配当前缩放级别，避免短窗口下 rate 出现锯齿/空值 |

`min(up{job=~"$job"})` 在任意一个 target 掉线时变成 0，所以 threshold 第一步 `value: null` 是红色（0 未达到 1），达到 1 变绿，正好适合做一个“全部 target 是否健康”的 stat。如果想看每个 target 的状态，应该改成 `sum by (job, instance) (up)` 并用 `table`。

### 让 Grafana 自动加载：provisioning

Grafana 支持启动时从文件目录自动加载数据源和看板。先建数据源：

```yaml
# grafana/provisioning/datasources/prometheus.yml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus        # 与 JSON 里的 datasource.uid 对应
    type: prometheus
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 15s    # 与 scrape_interval 对齐，决定 $__rate_interval 的下限
      httpMethod: POST
```

再声明看板目录：

```yaml
# grafana/provisioning/dashboards/dashboards.yml
apiVersion: 1
providers:
  - name: lab
    folder: Lab
    type: file
    disableDeletion: false
    updateIntervalSeconds: 10
    allowUiUpdates: false   # Git 是唯一 source of truth
    options:
      path: /var/lib/grafana/dashboards
```

几个行为要理解清楚：

- `allowUiUpdates: false` 时 UI 不能保存，文件修改会在 `updateIntervalSeconds` 内自动重新加载。
- `disableDeletion: false` 允许在 UI 删除看板，但文件还在，所以重启或下次扫描后会重新出现。它不解决“UI 与文件不一致”，只是允许删除。
- `uid` 必须和 JSON 里一致，否则 API 和跳转链接找不到。

### 用 HTTP API 推送与回读

```bash
jq empty lab-api.json
jq -n --slurpfile d lab-api.json '{dashboard: $d[0], folderUid: "", overwrite: true, message: "ci: lab-api"}' > payload.json
curl -s -u admin:admin -X POST -H 'Content-Type: application/json' \
  http://localhost:3000/api/dashboards/db -d @payload.json | jq '{status, uid, url, version}'
curl -s -u admin:admin http://localhost:3000/api/dashboards/uid/lab-api | jq '{title: .dashboard.title, panels: (.dashboard.panels | length)}'
```

预期返回类似 `{"status":"success","uid":"lab-api","url":"/d/lab-api/lab-overview","version":1}`，回读时 `title` 为 `"Lab Overview"`、`panels` 为 2。

生产环境的注意事项：

- 不要用 admin 用户名密码，创建 service account token，用 `Authorization: Bearer $TOKEN` 请求头，权限 scope 设为 `dashboards:write`。
- `overwrite: true` 会忽略 `version` 冲突（后写的覆盖先写的）；需要乐观锁时，把 `GET` 到的 `version` 放进 payload 并设 `overwrite: false`，别人先改过就会失败而不是静默覆盖。
- 新建时 `id` 填 `null`，更新时保留同一个 `uid` 即可。

### 完整练习：接入上一节课的环境

复用 [08 Prometheus 与 PromQL](08-Prometheus与PromQL.md) 的 Compose 环境，增加 Grafana。目录结构：

```text
lab/
├── docker-compose.yml
├── prometheus.yml
├── rules/lab.yml
└── grafana/
    ├── provisioning/datasources/prometheus.yml
    ├── provisioning/dashboards/dashboards.yml
    └── dashboards/lab-api.json
```

在 `docker-compose.yml` 的 `services` 下追加：

```yaml
  grafana:
    image: grafana/grafana:11.3.0
    environment: {GF_SECURITY_ADMIN_PASSWORD: admin}
    ports: ["3000:3000"]
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
```

把前面的 JSON 保存为 `grafana/dashboards/lab-api.json`，两个 provisioning YAML 按上文保存。然后：

1. `docker compose up -d`，等 10–20 秒，浏览器打开 `http://localhost:3000`（账号 `admin`，密码 `admin`），确认左侧 Dashboards 的 `Lab` 文件夹里出现 `Lab Overview`，Connections → Data sources 里 Prometheus 是 default。
2. 展开顶部的 `Job` 下拉框，应能看到 `prometheus` 和 `node` 两个值；切换后两个 panel 的查询结果跟着变化（`node` 的 rate panel 因为没有 `prometheus_http_requests_total` 会显示 No data，这是正常的）。
3. 修改 JSON 里的 `title`（例如改成 `Lab Overview v2`），等约 10 秒刷新页面，确认已自动重载；尝试在 UI 中保存，确认保存被禁用或不会持久化。
4. 用 API 推一份 copy（避免覆盖 provisioning 管理的看板）：

   ```bash
   jq '.uid="lab-api-copy" | .title="Lab Overview (API)"' grafana/dashboards/lab-api.json > /tmp/api.json
   jq -n --slurpfile d /tmp/api.json '{dashboard:$d[0],folderUid:"",overwrite:true,message:"lab"}' > /tmp/payload.json
   curl -s -u admin:admin -X POST -H 'Content-Type: application/json' \
     http://localhost:3000/api/dashboards/db -d @/tmp/payload.json | jq '{status,uid,version}'
   curl -s -u admin:admin http://localhost:3000/api/dashboards/uid/lab-api-copy | jq '{title:.dashboard.title,panels:(.dashboard.panels|length)}'
   ```

   预期第一次返回 `{"status":"success","uid":"lab-api-copy","version":1}`，回读返回 `{"title":"Lab Overview (API)","panels":2}`。
5. `docker compose stop node-exporter`，等 1–2 分钟，刷新看板：`All targets up` 应该变成红色（值为 0），时间轴上出现蓝色的 `Target changes` annotation；重新 `docker compose start node-exporter`，等下一次抓取成功后恢复绿色。

验收标准：

- [ ] `GET /api/dashboards/uid/lab-api` 返回 `title=Lab Overview`、至少 2 个 panel；`lab-api-copy` 返回 `version=1` 且标题已更新。
- [ ] `Job` variable 至少有两个值，切换后 panel 查询随之变化。
- [ ] 修改 provisioning 文件后 10 秒内生效；在 UI 中保存不会覆盖文件。
- [ ] 停掉 node-exporter 后 stat 变红并出现 annotation；能解释 `min(up)` 与 threshold 的对应关系。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 改完 UI 后第二天恢复原样 | 看板由 provisioning 管理，文件覆盖了 UI 修改 | 改 JSON 并提交，UI 只用来预览 |
| 迁移 Prometheus 后所有 panel 空白 | 数据源名称或 uid 被硬编码 | 用 `${datasource}` variable，或固定 data source `uid` |
| 选中多个 service 后无数据 | query 用了 `job="$job"`，多值需展开为正则 | 改成 `job=~"$job"`，并设置 `allValue` |
| 短窗口下 rate 出现锯齿或空值 | 固定 `[5m]` 与 scrape interval、缩放级别不匹配 | 用 `$__rate_interval`，并在 data source 中设置 `timeInterval` |
| 坐标轴差 100 倍 | `percentunit` 与 `percent` 混用 | 0–1 的比值用 `percentunit`，0–100 的百分数用 `percent` |
| 打开看板后 Prometheus 变慢 | 首屏几十个 panel、全部 30s 刷新 | 减少 panel、改用 recording rule、延长 refresh 间隔 |
| 看板上的 alert 不生效 | 面板级 legacy alert 在 Grafana 11 已移除 | 用 Prometheus alerting rule 或 Grafana unified alerting |

### 几个容易混淆的点

- **“看板能看告警状态，是不是就不需要 Alertmanager 了？”** 看板只是展示。谁被叫醒、多久升级、静默规则，属于 alerting 策略；值班时先看板确认情况，但叫醒人的链路必须在监控系统里可靠存在。
- **“overwrite 会递增 version 吗？”** 会。每次保存（包括 overwrite 和 provisioning 重新加载）version 都会增加；用 overwrite 时你不需要关心旧 version，但会失去冲突检测。
- **“为什么我的 annotation 图上没有？”** annotation 的 query 返回的是数值或时间序列，`changes(up[5m]) > 0` 只在状态变化时产生点；在 `now-1h` 窗口里如果 target 一直稳定，自然没有 annotation。
- **“refresh 越频繁数据越实时？”** 不是。Prometheus 15s 抓一次，Grafana 5s 刷一次只是重复查同样的数据，还会给 Prometheus 带来额外查询压力。

## 怎么做选择

### 交付方式

| 交付方式 | 适用场景 | 代价 |
| --- | --- | --- |
| provisioning file + Git | 自建 Grafana、文件即真相 | UI 不可编辑；生效依赖扫描周期 |
| HTTP API + CI | 多环境、Grafana Cloud、按服务动态推送 | 需要 token 和权限管理；要处理 `version`/`overwrite` |
| Terraform | 已有 IaC、多团队统一管理 | 需要管理 state；JSON 变更仍要 review |
| 只在 UI 编辑 | 临时探索、个人草稿 | 不可审计、不可回滚、容易与文件漂移 |

### 看板类型与受众

| 看板类型 | 主要受众 | 首屏内容 | 时间范围 / 刷新 |
| --- | --- | --- | --- |
| Service overview | on-call | SLO、burn rate、RED 三指标、活跃告警 | `now-1h` / 30s |
| Capacity planning | SRE/平台团队 | 资源使用趋势、增长速率、容量余量 | `now-7d` / 5m |
| Debug / drill-down | 排障工程师 | 单服务分实例、分版本、分下游的延迟与错误 | `now-15m` / 15s |
| Demo / 个人草稿 | 开发者 | 随便画 | 不固定 |

### Panel 类型选型

| 你想表达 | 用这个 panel | 不要用 |
| --- | --- | --- |
| 随时间变化 | `timeseries` | `gauge` |
| 当前值是/否正常 | `stat` + threshold | 折线图（看不出当前状态） |
| 多个对象的多列状态 | `table` + `instant: true` | 一堆 stat（占满屏幕） |
| 占比/容量 | `gauge` | `table` |
| 分布随时间 | `heatmap` | 多条分位数曲线（只能看近似） |

## 自测题

1. 解释 `uid`、`version`、`overwrite` 在 API 推送中的关系；什么时候该用 `overwrite: false`？
2. 写出一个级联 variable：先按 `namespace` 选，再取该 namespace 下的 `pod`。查询里应该怎么写引用？
3. 用 transformation 生成 `Error %` 时，为什么 `merge`、`organize`、`calculateField` 的顺序不能乱？
4. 为什么 `job=~"$job"` 不能用 `job="$job"` 替代？
5. Grafana 11 里面板级告警发生了什么变化？现在应该把告警放在哪里？
6. provisioning 管理的看板，在 UI 中点了删除，重启后会怎样？

### 参考答案

1. `uid` 是看板身份，创建后保持不变；`version` 每次保存递增；`overwrite: true` 无条件覆盖（忽略版本冲突），适合 CI 每次推送最新版本。需要防止覆盖他人修改时，把 GET 到的 `version` 放进 payload 并设 `overwrite: false`，版本不一致会返回冲突错误。
2. variable `namespace`: `label_values(up, namespace)` 或 `label_values(kube_pod_info, namespace)`；variable `pod`: `label_values(kube_pod_info{namespace="$namespace"}, pod)`（具体 metric 名按环境验证）。查询中引用 `pod=~"$pod"` 并使用 `multi`/`includeAll`。
3. 因为 `calculateField` 的 binary 模式按字段名取左右值，而两个 query 的默认列名是 `Value #A`、`Value #B`；必须先 `merge` 合并成一张表、再用 `organize` 改名成 `errors`/`total`，计算才能找到字段。顺序反了会提示找不到字段或计算结果为空。
4. 当 variable 启用 `multi: true` 和 `includeAll: true` 时，`$job` 会展开成类似 `(job1|job2|.*)` 的正则表达式；`=` 做精确匹配，匹配不上；`=~` 才做正则匹配。
5. 面板级 legacy alert 在 Grafana 11 已被移除；告警应放在 Prometheus 的 alerting rule（配合 Alertmanager），或使用 Grafana 的 unified alerting。
6. 如果 `disableDeletion: false`，UI 删除会暂时生效，但因为文件仍在 `path` 目录里，下次扫描/重启后看板会重新出现。真正删除需要删掉 JSON 文件（或改由 API 管理）。

## 与相邻主题的关系 / 延伸阅读

- 上一篇：[08 Prometheus 与 PromQL](08-Prometheus与PromQL.md)——看板只是展示层，底层的 metric 与 recording rule 决定了看板是否准确、是否快。
- 日志：[10 Loki 日志](10-Loki日志.md)——看板里的 logs panel 和 drill-down link 通常指向 Loki 查询。
- 链路追踪：[11 OpenTelemetry 与 Tracing](11-OpenTelemetry与Tracing.md)——从异常 panel 跳到 Tempo 的 trace 搜索，需要 trace 与 metrics/logs 的关联字段对齐。
- 告警策略与 SLO：看板的 threshold 颜色是“给人看”的提示，真正叫醒人的规则与阈值应来自 [12 SLO](12-SLO.md) 和 [13 告警](13-告警.md)。
- 官方文档：[Dashboard JSON model](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/view-dashboard-json-model/)、[HTTP API — dashboards](https://grafana.com/docs/grafana/latest/developers/http_api/dashboard/)、[Variables](https://grafana.com/docs/grafana/latest/dashboards/variables/)、[Transformations](https://grafana.com/docs/grafana/latest/panels-visualizations/query-transform-data/transform-data/)、[Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)
- 源 skill：`~/.agents/skills/grafana-dashboards/`、`~/.agents/skills/dashboarding/`
