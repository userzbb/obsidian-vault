# 05 Helm：把 Kubernetes 应用打包成可发布的 Chart

## 一句话看懂

Helm 是 Kubernetes 的「应用包管理器」：它把一组 YAML 模板和可调参数打包成 Chart，用一条命令把应用安装到集群里，并记住每一次安装/升级的历史，出错时可以一键回滚到上一个版本。

## 为什么需要它（真实场景）

先想象一个很常见的过程。

你写好了服务 `shop-api`，本地用 Docker 跑通了。要部署到 Kubernetes（下称 K8s），你需要提交一堆 YAML：一个 `Deployment` 告诉集群「用哪个镜像、起几个副本、资源给多少」，一个 `Service` 给这组副本一个稳定访问入口，可能还有 `ConfigMap`、`Secret`、`Ingress`、`HorizontalPodAutoscaler`……第一次在开发环境 `kubectl apply -f` 成功了。

然后问题接踵而至：

- **dev、staging、prod 三套环境**：副本数分别是 1、2、5，域名不同，日志级别不同，镜像仓库不同。你开始复制三份 YAML，改着改着就不知道哪份是对的。
- **每次发版要改镜像版本**：得钻进 Deployment 的 YAML 改 `image:`，再 apply，再检查有没有生效。上一个版本是什么？没人记得，只能翻 Git 历史。
- **升级失败想回退**：`kubectl apply` 一个新版本，Pod 起不来。你要手工把 YAML 改回去，但 ConfigMap 也一起变了，数据库迁移已经跑过了，回退并不简单。
- **第三方组件**：想装一个 PostgreSQL 或 Redis，官方给了十几份互相引用的 YAML，你得逐个下载、改 namespace、改密码。
- **多团队共用**：A 团队想复用你的部署模板，只能拷贝目录。

Helm 就是为了解决这类「**同一组资源要反复交付、带参数、带版本、能回滚**」的问题。官方也常把它类比成 Linux 的 `apt`/`yum`：apt 把程序文件、依赖和版本信息打包成 deb 包，用一条命令安装、升级、卸载；Helm 把 K8s 资源打包成 Chart，用 `helm install/upgrade/rollback` 管理一个 release。

### 先补一点 K8s 前置知识

如果你还没接触过 K8s，下面这几个词是读懂本文的最低要求（详细写法见 [06-Kubernetes清单](06-Kubernetes清单.md)）：

| 概念 | 通俗解释 | 类比 |
| --- | --- | --- |
| Pod | K8s 调度的最小单位，里面跑一个或多个容器 | 一个装着应用的「集装箱」 |
| Deployment | 声明「我要 N 个某个镜像的 Pod」，由控制器维持实际数量、滚动更新 | 管集装箱的调度员 |
| Service | 给一组 Pod 一个固定的虚拟 IP / DNS 名称和端口 | 前台总机，客人不用知道后面是哪位员工 |
| Namespace | 集群里的逻辑隔离分区，放不同团队或环境 | 大楼里不同的楼层 |
| image tag 与 digest | tag 是可变标签（如 `1.8.3`、`latest`），digest 是内容哈希（`sha256:...`） | 文件名 vs 文件指纹 |
| `kubectl` | 与 K8s API 交互的命令行工具 | 遥控器 |

Helm 本身**不运行容器、也不让集群收敛**。它只做三件事：

1. **渲染（render）**：把 Go template 模板和 values 参数合成为普通 YAML；
2. **打包（package）**：把 Chart 目录打成 `.tgz`，可放进仓库分发；
3. **记账（release history）**：记录每次安装/升级产生的新 revision，支持回滚。

渲染完之后的 `apply`、控制器不断把实际状态拉向期望状态，这些都属于 Kubernetes 和 GitOps 的工作。

## 核心概念逐个讲

### 概念一：Chart —— 应用安装包

Chart 就是一个按约定目录组织起来的文件夹，里面是模板、默认参数和元数据。可以把它想成一份**菜谱**：菜谱本身不是菜，配上你选的食材（values），才能做出具体一桌菜（渲染出的 YAML）。

一个 Chart 的典型结构：

| 路径 | 作用 | 注意点 |
| --- | --- | --- |
| `Chart.yaml` | 元数据、类型、依赖 | `version` 每次发布必须递增 |
| `values.yaml` / `values.schema.json` | 默认值 + JSON Schema 校验 | 每个键写注释；schema 能挡住类型与拼写错误 |
| `templates/` + `_helpers.tpl` | 资源模板与命名/labels 复用 | 下划线开头的文件不渲染成资源 |
| `templates/NOTES.txt` | 安装完成后打印的提示信息 | 不是资源 |
| `templates/tests/` | `helm test` 用的测试 Pod | 用 `helm.sh/hook: test` 标记 |
| `charts/` | 打包后的子依赖 | 由 `helm dependency update` 生成 |
| `crds/` | CustomResourceDefinition（自定义资源定义） | **不模板化、不随 upgrade 更新、不随 uninstall 删除** |

两个容易混淆的版本号：

- **Chart version（`version`）**：**交付物本身**的版本，遵循 SemVer（如 `0.2.0`）。只要改了模板、默认 values、依赖，就要递增它。
- **appVersion（`appVersion`）**：你部署的**应用**的版本（通常和镜像 tag 对齐）。它只是写进 labels 的元数据，**不会自动修改镜像 tag**，镜像 tag 仍由模板和 values 决定。

### 概念二：values —— 可调参数

values 是一棵键值树，用来覆盖模板里的默认值。模板里用 `.Values.xxx` 读取它。设计 Chart 的核心工作其实就是设计「参数契约」：哪些旋钮允许使用者调（副本数、资源、镜像、域名），哪些行为必须固定（安全上下文、端口名）。

values 的合并优先级从低到高：

1. Chart 自带的 `values.yaml`
2. 父 Chart 的覆盖（如果它被当作依赖）
3. 多个 `-f values-xxx.yaml`（后加载的覆盖先加载的）
4. 命令行 `--set` / `--set-string` / `--set-file`（最高）

一个常见陷阱：`--set image.tag=1.8.3` 里 Helm 可能把 `1.8.3` 解析成数字/奇怪类型，导致镜像拉取失败。所以 tag 建议加引号或用 `--set-string`。

### 概念三、四：release 与 revision —— 安装实例与历史快照

- **release** = 给这个 Chart 起个名字，装进某个 namespace 的**一次安装实例**。同一个 Chart 可以在同一 namespace 装两次，只要 release 名不同（如 `demo-prod`、`demo-staging`）。
- **revision** = 对这个 release 的第几次操作。`helm install` 是 revision 1，每次 `helm upgrade` 加 1，`helm rollback` 也会生成一个新的 revision（内容回到旧版本，但版本号是新的）。

Helm 3 不再像 Helm 2 那样依赖集群里的 Tiller，而是把每个 revision 的状态存成同 namespace 里的一个 **Secret**，名字形如 `sh.helm.release.v1.<release名>.v<revision>`。这带来一个重要后果：**删掉 namespace，等于同时删掉了 release 记录**，历史就找不回来了。

整体数据流：

```mermaid
flowchart LR
  C["Chart + 默认 values"] --> R["helm template 渲染"]
  V["-f / --set 覆盖"] --> R
  R --> M["生成的 manifests"] --> A["提交给 Kubernetes API"]
  A --> Rel["Release revision N"]
  Rel -->|rollback| Old["revision N-1"]
```

### 概念五：模板与 helpers —— 命名和 labels 只写一次

模板是带 Go template 语法的 YAML。最典型的是 `_helpers.tpl`：把资源名、selector labels、通用 labels 定义成命名模板，其他文件用 `include "名字" .` 引用。这样改一处，全 Chart 生效，也不会出现 Deployment 的 selector 和 Service 的 selector 写得不一致导致流量断掉的问题。

一个关键约束：`selectorLabels`（用于 Deployment 的 `spec.selector.matchLabels` 和 Service 的 `spec.selector`）是**创建后不可修改**的。所以它只能包含稳定标识（`app.kubernetes.io/name`、`app.kubernetes.io/instance`），版本号只能放在 Pod 模板的普通 labels（`app.kubernetes.io/version`）里，否则下次升级会被 API server 以 `field is immutable` 拒绝。

常用模板函数：

| 函数 | 用途 | 典型错误 |
| --- | --- | --- |
| `include` | 渲染命名模板并返回字符串，可继续接管道 | 用 `template` 导致结果不能 `nindent` |
| `required` | 值为空时渲染失败并给出提示 | 对可选字段滥用，导致 Chart 不通用 |
| `quote` | 给字符串加引号 | 版本号被 YAML 解析成数字 |
| `toYaml` + `nindent` | 把 map/list 展开成 YAML 并缩进 | 只用 `indent` 导致首行不换行 |
| `lookup` | 查询集群现有对象 | 让渲染依赖集群状态，破坏 GitOps 可复现性，慎用 |

### 概念六：依赖、hook 与测试

- **依赖（dependencies）**：Chart 可以在 `Chart.yaml` 声明依赖其他 Chart，例如 PostgreSQL。`helm dependency update` 按声明下载到 `charts/` 并生成 `Chart.lock`（锁文件应当提交到 Git；CI 中用 `helm dependency build` 按锁文件重建）。依赖最好写**精确版本**，否则不同时间渲染出的结果会变。
- **hook**：给资源加注解 `helm.sh/hook`，让它在 release 生命周期的特定阶段（如 `pre-install`、`pre-upgrade`、`post-install`、`test`）执行。典型用途是安装前跑一次数据库迁移 Job。hook 资源**不属于 release 的正常清单**，`helm uninstall` 不会清理它；而 `hook-delete-policy: hook-succeeded` 会在成功后删掉 Job，连带日志一起消失——排障时要注意。
- **test**：`templates/tests/` 下带 `helm.sh/hook: test` 注解的 Pod，由 `helm test <release>` 创建并运行，用来做安装后的冒烟检查（例如 curl 一下 `/health`）。

## 它怎么工作 / 标准流程

一次负责任的 Helm 发布，大致是这七步：

1. **定契约**：先想清楚哪些参数允许环境覆盖，先写 `values.yaml` 并补 `values.schema.json`。image、replica、resources、暴露方式是第一批。
2. **搭骨架**：`helm create demo` 生成脚手架，删掉自己用不到的 ingress/hpa 模板，避免「脚手架即架构」。
3. **写 helpers 和模板**：命名与 labels 只定义一处；模板里只做取值、条件判断、循环，不要把业务逻辑塞进模板。
4. **本地验证**：`helm lint --strict` → `helm template` 渲染 → 与上一版渲染结果 diff，确认差异符合预期。
5. **服务端预演**：`helm upgrade --install --dry-run`；较新版本的 Helm 支持 `--dry-run=server`，会走 API server 校验。
6. **发布与验证**：用 `--atomic --wait --timeout` 让失败自动回滚；`helm test` 冒烟；`helm history` 确认 revision。
7. **分发**：`helm package` 后推送到 OCI registry（如 Harbor、云厂商镜像仓库），使用者通过 `oci://` 地址安装，而不是 `git clone` 你的 Chart 目录。

升级时有一个关键行为：Helm 3 默认会以 **Chart 自带的 `values.yaml` 为基线**重新计算，而不是沿用上一次 release 里存的值。只有显式加 `--reuse-values` 才会复用旧值。在 GitOps 场景**不要用 `--reuse-values`**：它会让集群里的旧值反向污染声明式配置，制造出 Git 里看不出来的漂移。

## 跟着做一遍

以下命令在装有 `helm`（v3）和 `kubectl`、已连到一个测试集群（kind/minikube/云上开发集群）的环境里执行。下面很多 YAML 是用来放进 `helm create` 生成的 Chart 里的，不是一次性 apply 的文件。

### 第 1 步：生成脚手架并看目录

```bash
helm create demo
cd demo
find . -maxdepth 2 -type f | sort
```

预期输出大致包含：`Chart.yaml`、`values.yaml`、`templates/deployment.yaml`、`templates/service.yaml`、`templates/_helpers.tpl`、`templates/NOTES.txt`、`templates/tests/test-connection.yaml`。

### 第 2 步：写 `Chart.yaml`

```yaml
apiVersion: v2
name: demo
type: application          # library 类型不能直接安装，只能被其他 Chart 当作依赖
version: 0.2.0             # chart 版本：模板/默认值变更时递增
appVersion: "1.8.3"        # 应用版本：通常与 image tag 对齐，只是元数据
kubeVersion: ">=1.24.0"    # 明确支持的集群版本范围，避免装到不兼容 API
dependencies:
  - name: postgresql
    version: "12.0.0"      # 精确固定；范围版本会让不同时间渲染出不同结果
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled   # 只有 postgresql.enabled=true 时才启用该依赖
```

### 第 3 步：设计 `values.yaml`（带生产安全基线）

```yaml
replicaCount: 3
autoscaling:
  enabled: false           # 开启后副本数由 HPA 管理，模板里不应再固定 replicas
image:
  repository: registry.example.com/demo/api
  tag: ""                  # 留空时模板回退到 .Chart.AppVersion
  pullPolicy: IfNotPresent
service: {type: ClusterIP, port: 80, targetPort: http}   # named port：改 containerPort 时 Service 不用动
resources:                 # requests 决定调度与 QoS，limits 防止单 Pod 拖垮节点
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
podSecurityContext: {runAsNonRoot: true, runAsUser: 1000, fsGroup: 1000, seccompProfile: {type: RuntimeDefault}}
securityContext: {allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: {drop: [ALL]}}
livenessProbe: {httpGet: {path: /health/live, port: http}}
readinessProbe: {httpGet: {path: /health/ready, port: http}}
```

这些字段对应的故障模式会在 [06-Kubernetes清单](06-Kubernetes清单.md) 里详细展开：非 root 运行减少容器逃逸影响；`readOnlyRootFilesystem` 防止运行时篡改镜像文件系统；`requests/limits` 避免资源争抢与 OOM。

### 第 4 步：写 `templates/_helpers.tpl`

```yaml
{{- define "demo.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- define "demo.fullname" -}}
{{- printf "%s-%s" .Release.Name (include "demo.name" .) | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- define "demo.selectorLabels" -}}
app.kubernetes.io/name: {{ include "demo.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end -}}
{{- define "demo.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" }}
{{ include "demo.selectorLabels" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}
```

读法提示：`{{-` 和 `-}}` 会「吃掉」两侧空白/换行，用来避免渲染结果里出现多余空行；但用错位置会把两个 YAML 字段粘到同一行，后面排障时会遇到。`trunc 63` 是因为 K8s 的 label 值最长 63 个字符。

### 第 5 步：写 Deployment 模板

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "demo.fullname" . }}
  labels:
    {{- include "demo.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}   # HPA 开启时不要固定 replicas，否则两边打架
  {{- end }}
  selector:
    matchLabels:
      {{- include "demo.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "demo.selectorLabels" . | nindent 8 }}
    spec:
      securityContext:
        {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          ports: [{name: http, containerPort: 8080}]
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          securityContext:
            {{- toYaml .Values.securityContext | nindent 12 }}
          livenessProbe:
            {{- toYaml .Values.livenessProbe | nindent 12 }}
          readinessProbe:
            {{- toYaml .Values.readinessProbe | nindent 12 }}
```

注意 `image` 那一行：tag 为空时 `default .Chart.AppVersion` 会回退到 `1.8.3`。但生产上更推荐在 values 或 CI 中写明确 tag 甚至 digest，而不是依赖默认值「碰巧对上」。

### 第 6 步：加一个迁移 hook（可选）

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "demo.fullname" . }}-migrate
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "-5"   # 数字越小越先执行
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          command: ["sh", "-c", "echo migrate here"]   # 换成真实迁移命令
```

生产上，数据库迁移更容易出错且需要独立观测和重试，更推荐放到 CI 的独立步骤，而不是 hook（详见 [07-数据库迁移](07-数据库迁移.md)）；hook 只适合「必须和 release 同生命周期」的短任务。

### 第 7 步：本地渲染与校验

```bash
helm lint ./demo --strict
helm template demo ./demo -f values-prod.yaml --debug > /tmp/rendered.yaml
# 检查渲染结果到底长什么样
less /tmp/rendered.yaml
```

预期：`lint` 输出 `1 chart(s) linted, 0 chart(s) failed`；`helm template` 退出码 0，`/tmp/rendered.yaml` 里能看到完整 Deployment 和 Service。如果报 `error converting YAML to JSON: did not find expected key`，多半是 `toYaml` 用了 `indent` 导致首行没换行，改成 `nindent`。

### 第 8 步：安装、升级、回滚与测试

```bash
# 安装；--create-namespace 在 namespace 不存在时自动创建
helm install demo ./demo -n demo --create-namespace -f values-prod.yaml

# 升级；--atomic 隐含 --wait，等资源 Ready，失败自动回滚到上一个成功 revision
helm upgrade --install demo ./demo -n demo \
  -f values.yaml -f values-prod.yaml \
  --set-string image.tag=1.8.3 \
  --atomic --wait --timeout 5m

# 冒烟测试（跑 templates/tests 下带 helm.sh/hook: test 的 Pod）
helm test demo -n demo --logs

# 查看历史与当前状态
helm history demo -n demo
helm status demo -n demo

# 回滚到指定 revision
helm rollback demo 3 -n demo --wait
```

预期输出：`helm history` 里能看到每次操作对应一行，STATUS 列为 `deployed` 或 `failed`；执行 `helm rollback` 后会新增一个版本号更大但内容等于目标 revision 的记录。`--atomic` 能挡住「镜像拉不下来、Pod 起不来却继续算发布成功」的情况，但它**不能替代业务指标观察**——Pod Ready 不等于功能正常。

### 第 9 步：依赖、打包与 OCI 分发

```bash
# 拉取依赖并生成 Chart.lock（lock 文件要提交到 Git）
helm dependency update ./demo
# CI 中按 lock 精确重建
helm dependency build ./demo

# 打包：生成 demo-0.2.0.tgz
helm package ./demo

# 推送到 OCI registry（需要 Helm 3.8+）
helm registry login registry.example.com
helm push demo-0.2.0.tgz oci://registry.example.com/charts

# 从 OCI 安装
helm install demo oci://registry.example.com/charts/demo --version 0.2.0 -n demo
```

本地演练可以用 `docker run -d -p 5000:5000 registry:2` 起一个无 TLS 的 registry，推送和安装时加 `--plain-http`：

```bash
helm push demo-0.2.0.tgz oci://localhost:5000/charts --plain-http
```

重要：`helm push` 默认会覆盖 registry 里同名 tag 的内容。所以**每次改 Chart 都必须递增 `version`**，否则同一个版本号会对应不同内容，回滚和审计都失去依据（除非 registry 开启了 immutable tags）。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| `error converting YAML to JSON: did not find expected key` | `toYaml` 用了 `indent` 而非 `nindent`，首行没换行 | 统一用 `nindent`；`helm template --debug` 看渲染结果 |
| 渲染出的两个字段粘在一行 | `{{-` 把必要换行也 trim 了 | 只在块边界用 `-`，对比渲染前后 |
| `nil pointer evaluating interface {}.hosts` | 父级 map 不存在就直接取子键 | 用 `if`/`with` 保护，或给空默认值 |
| 升级报 `field is immutable` | 改了 Deployment/StatefulSet 的 selector | selector 只用稳定 labels；确需改只能删除重建 |
| `ImagePullBackOff`，tag 看起来正常 | tag 被 YAML 解析成数字，或私有仓库缺凭据 | tag 加引号或用 `--set-string`；配置 `imagePullSecrets` |
| Job hook 第二次升级失败 | 旧 Job 同名且未删除 | 设置 `before-hook-creation` 删除策略 |
| GitOps 永久 OutOfSync | 模板里有 `lookup` 或随机函数 | 移除集群查询/随机值，保证渲染结果确定 |
| 生产 values 放在 CI 变量里 | 仓库只剩默认值，渲染结果无法 review、无法复现 | 每环境一个 values 文件提交进 Git，CI 只负责传入镜像版本 |

另一个反模式：**把 Secret 明文写进 values**。values 会进入 release Secret 和 Git 历史，等于双重泄漏，而且 base64 编码不是加密。正确做法是 values 只引用外部注入的 Secret 名称，由 Vault/External Secrets 等管理，详见 [04-密钥管理](04-密钥管理.md)。

还有两个「以为是 Helm 做的，其实不是」的误解：

- `helm rollback` 回滚的是 Helm 管理的 release 资源（Deployment/Service 等），**不会回滚数据库 schema，也不会自动回滚集群外状态**；hook 资源不在 release 清单里，回滚也不会帮你清理。
- `helm uninstall` 默认删除 release 创建的资源，但 `crds/` 下的 CRD 不会被删除。

## 怎么做选择

### Helm、Kustomize 与原生 YAML

| 维度 | 原生 manifests | Kustomize | Helm |
| --- | --- | --- | --- |
| 环境差异 | 复制文件，易漂移 | base + overlay，patch 可审查 | values 分层，参数即契约 |
| release / rollback | 只有 `rollout undo` | 同原生 | release revision，一键 rollback |
| 分发与依赖 | 手工拷贝 | 可复用 base，但跨团队分发弱 | 打包、OCI、子 chart 依赖 |
| 可读性 / 调试 | 所见即所得 | 需理解 patch 合并 | 需理解模板与 values 合并 |
| 适用场景 | 小型、稳定、学习 | 内部多环境、平台 base | 对外分发、多团队、第三方依赖 |

三者不是互斥的。常见组合是 Kustomize base 被 Helm chart 引用，或 Helm 渲染后交给 ArgoCD 同步。团队落地顺序建议：**先用原生 YAML 把字段写对 → 环境开始分叉时上 Kustomize → 需要分发、依赖或 release 历史时再上 Helm**。团队没有能力维护模板时，硬上 Helm 只会多一层抽象故障。

### Helm 内部的具体决策

| 决策 | 选项 A | 选项 B | 选择依据 |
| --- | --- | --- | --- |
| 参数化方式 | Helm values | Kustomize overlay | 需对外分发、依赖管理、release 历史 → Helm；只做内部环境差异 → Kustomize |
| 数据库迁移 | Helm pre-upgrade hook | CI 独立 Job | 迁移需可重试、可观测、与 rollback 解耦 → 独立 Job；强绑定 release → hook |
| 依赖管理 | 子 chart 依赖 | 外部 Operator / 托管服务 | 一键起完整栈 → 子 chart；生产数据库 → 托管服务或 Operator |
| 环境差异 | 每环境一个 values 文件 | 一个 values + 大量 `--set` | 文件可审查、可复现；`--set` 只用于临时调试 |

Helm 的代价是**多一层抽象**：模板错误要到渲染期才暴露，`lookup` 和 hook 还会让结果依赖集群状态。这不是「Helm 不好」，而是要在团队能力和需求之间取平衡。

## 自测题

**1. Chart version 和 appVersion 分别在什么时候递增？**

<details>
<summary>查看答案</summary>

`version` 是 Chart 交付物版本，改模板、改默认值、改依赖后必须递增（OCI 推送时尤其重要）；`appVersion` 是应用版本元数据，通常和镜像版本对齐，改它不会自动改变镜像 tag。
</details>

**2. `helm upgrade --install demo ./demo -f prod.yaml --set-string image.tag=1.8.3`，最终生效的 values 合并顺序是什么？**

<details>
<summary>查看答案</summary>

从低到高：Chart 内 `values.yaml` → 父 chart 覆盖（若有）→ `-f prod.yaml` → `--set-string image.tag=1.8.3`。注意默认不会复用上一次 release 保存的 values，除非显式加 `--reuse-values`。
</details>

**3. Helm 3 的 release revision 状态存在哪里？删掉 namespace 会怎样？**

<details>
<summary>查看答案</summary>

存在同 namespace 中名为 `sh.helm.release.v1.*` 的 Secret 里。删除 namespace 会连同这些 Secret 一起删除，release 历史丢失。
</details>

**4. 为什么 selector labels 不能包含版本号？**

<details>
<summary>查看答案</summary>

Deployment/StatefulSet 的 `spec.selector` 创建后不可修改。版本号放进 selector 后，每次升级改镜像版本就会改 selector，被 API server 拒绝（`field is immutable`）。版本号应放 Pod 模板的普通 labels。
</details>

**5. hook 资源和普通 release 资源有什么不同？**

<details>
<summary>查看答案</summary>

hook 资源不属于 release 的正常清单，`helm uninstall` 不会清理；`hook-delete-policy: hook-succeeded` 会在成功后删除资源（如 Job 及其日志）。失败时会保留以便排查。
</details>

**6. 为什么生产环境不建议 `--reuse-values`？**

<details>
<summary>查看答案</summary>

`--reuse-values` 会沿用集群中上一次 release 的值，导致集群里的历史值覆盖 Git 中的声明，渲染结果不可复现，GitOps 下产生难以察觉的漂移。
</details>

## 与相邻主题的关系 / 延伸阅读

- **Kubernetes 清单**：Helm 模板最终渲染成 manifests。没读懂 Deployment/Service/Probe/PDB 这些字段，模板报错就只能靠猜，见 [06-Kubernetes清单](06-Kubernetes清单.md)。
- **CI/CD 与流水线**：镜像由 CI 构建并推送，Chart 的打包、升级也可以放在流水线里，见 [01-流水线设计](01-流水线设计.md)。
- **GitOps 与 ArgoCD**：ArgoCD 消费 Helm Chart 并持续比对集群状态，适合替代手工 `helm upgrade`，见 [03-GitOps与ArgoCD](03-GitOps与ArgoCD.md)。
- **密钥管理**：Chart 里只引用 Secret 名字，不存明文，见 [04-密钥管理](04-密钥管理.md)。
- **数据库迁移**：迁移应作为独立步骤，而不是藏在应用启动里，见 [07-数据库迁移](07-数据库迁移.md)。

延伸阅读：

- [Helm Chart Template Guide](https://helm.sh/docs/chart_template_guide/)
- [Helm Best Practices](https://helm.sh/docs/chart_best_practices/)
- [Helm Hooks](https://helm.sh/docs/topics/charts_hooks/)
- [Helm OCI Registries](https://helm.sh/docs/topics/registries/)
- [Helm Values Schema](https://helm.sh/docs/topics/charts/#schema-files)
- 源 skill：`~/.agents/skills/helm-chart-scaffolding/`（`SKILL.md`、`references/chart-structure.md`、`references/details.md`）
