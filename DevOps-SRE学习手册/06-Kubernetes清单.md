# 06 Kubernetes 清单：从「能跑」到「能扛」

## 一句话看懂

Kubernetes 清单（manifest）就是你写给集群的「期望状态说明书」：一份 YAML 描述 Deployment、Service、配置、自动扩缩容和网络策略，集群里的控制器会不断把现实拉回到你写的状态。

## 为什么需要它（真实场景）

假设你已经能用 `kubectl run` 或一份最简 YAML 把服务跑起来了。某天凌晨两点，监控告警：

- 滚动发布时，新 Pod 还没准备好就被切进流量，用户看到一批 502；
- 节点内存吃紧，系统随机杀掉了你的容器（`OOMKilled`），重启后循环失败；
- 运维在维护窗口 `kubectl drain` 节点，三个副本被同时驱逐，服务直接中断；
- 业务方说数据库连不上，后来发现是 `ConfigMap` 改了之后 Pod 根本没重启；
- 上了 `NetworkPolicy` 之后，所有请求都超时，因为连 DNS 也被拦了。

这些问题的共同点是：**YAML 能跑起来，不代表它能扛住生产环境**。一个合格的清单需要回答：

1. 怎么判断 Pod 活着、能不能接流量？（probe）
2. 它需要多少资源、超过怎么办？（requests/limits）
3. 以什么身份运行、能不能写文件系统？（`securityContext`）
4. 升级时一次最多动几个、怎么优雅退出？（strategy、preStop）
5. 别人怎么找到它、流量从哪进来？（Service、Ingress、labels）
6. 节点维护或负载变化时怎么保持可用？（PDB、HPA）
7. 谁能访问它？（NetworkPolicy）

### Kubernetes 的基本心智模型

Kubernetes（下称 K8s）是一个**声明式控制器系统**：你提交「期望状态」，比如「我要 3 个跑 `api@sha256:...` 的 Pod」；控制器在后台不断循环，观察实际状态，发现不一致就去修正。所以清单不是一次性脚本，你写的每个字段都应该代表「长期期望是什么」，而不是一条临时命令。

几个核心对象，先用类比建立直觉：

| 对象 | 是什么 | 类比 |
| --- | --- | --- |
| Pod | 最小调度单位，包含一个或多个共享网络/存储的容器 | 一个集装箱 |
| Deployment | 管理无状态 Pod 的副本数、滚动更新和回滚 | 调度员，保证始终有 N 个集装箱在运转 |
| Service | 给一组 Pod 一个稳定的虚拟 IP / DNS 名和端口 | 总机号码，后面谁接听由 selector 决定 |
| EndpointSlice | Service 后面当前就绪的 Pod 地址列表 | 总机维护的「当前可接听分机表」 |
| ConfigMap / Secret | 注入配置/凭据的对象 | 贴在集装箱上的配置卡片 / 保险箱里的密码 |
| Namespace | 逻辑隔离分区 | 同一栋楼里的不同楼层 |
| Ingress | 七层 HTTP 路由规则（域名、路径 → Service） | 大楼前台，根据来访目的把人引到不同部门 |

### 资源之间靠 labels/selectors 串联

K8s 对象之间很少写死名字互相引用，而是靠 **labels（标签）** 和 **selectors（选择器）** 松散耦合。理解这张图，就理解了运维中一大半「配置不生效」类故障：

```mermaid
flowchart LR
  I["Ingress"] --> S["Service"]
  S --> E["EndpointSlice"] --> P["Pod"]
  D["Deployment"] --> P
  H["HPA"] --> D
  PDB["PDB"] --> P
  CM["ConfigMap / Secret"] --> P
```

对应三类高频故障：

- Service 的 selector 和 Pod 的 labels 不一致 → Service 的 Endpoints 为空，访问超时；
- Ingress 的 backend 指向不存在的 Service 或端口名 → 404/502；
- PDB 的 selector 选不到 Pod → 节点驱逐时没有任何保护。

还有一条硬约束：**Deployment 的 `spec.selector` 创建后不能修改**。所以 selector 里只能放稳定标识（`app.kubernetes.io/name`、`app.kubernetes.io/instance`），版本号放在 Pod 模板的普通 labels 里。

## 核心概念逐个讲

### 1. Probe：三种「健康检查」各管什么

| Probe | 回答的问题 | 失败后果 |
| --- | --- | --- |
| `startupProbe` | 容器是否已经**启动完成**？ | 在它成功前，readiness/liveness 不接管；启动慢的服务靠它避免被误杀 |
| `readinessProbe` | 现在**能不能接用户请求**？ | 失败只把 Pod 从 Service 的 Endpoints 摘除，**不重启** |
| `livenessProbe` | 进程是不是**卡死了**？ | 失败会重启容器 |

最常见的错误是把「数据库连不上」放进 liveness probe：数据库抖一下，所有 Pod 以为自己是死进程然后集体重启，雪崩。正确分工是：依赖是否可用放 readiness（暂时不接流量，等恢复自动回来）；liveness 只判断进程自身是否卡死。`startupProbe` 用较高的 `failureThreshold` 给慢启动应用留时间（例如每 5 秒一次、允许失败 30 次，即最多等 150 秒）。

### 2. Resources：requests 与 limits

- **requests**：调度依据，也是 QoS 的依据。调度器只会把 Pod 放到「剩余可分配资源 ≥ requests」的节点上；节点资源紧张时，requests 高的 Pod 更晚被驱逐。
- **limits**：上限。CPU 超过会在 CFS 周期内被限流（throttling）；**内存超过会被内核直接 `OOMKilled`**。

CPU 单位 `m` 是千分之一核（`250m` = 0.25 核）；内存 `Mi` 是二进制兆字节。limits 太低会 OOM，太高则失去隔离意义——它应该基于实际观测而不是拍脑袋。

### 3. securityContext：容器以什么身份、能做什么

- Pod 级 `podSecurityContext`：`runAsNonRoot: true`、`runAsUser: 1000`、`fsGroup: 1000`、`seccompProfile: {type: RuntimeDefault}`。
- 容器级 `securityContext`：`allowPrivilegeEscalation: false`（禁止提权）、`readOnlyRootFilesystem: true`（根文件系统只读）、`capabilities: {drop: [ALL]}`（丢弃所有 Linux capabilities）。
- Namespace 可加 `pod-security.kubernetes.io/enforce: restricted` 标签，要求集群启用 Pod Security Admission（PSA）。

注意 `readOnlyRootFilesystem: true` 后，应用所有需要写的目录（`/tmp`、缓存目录）必须挂成 `emptyDir` 或 PVC，否则程序一启动就因权限失败。这是「安全基线」在真实项目里最常踩的坑。

### 4. ConfigMap 与 Secret：配置外置

ConfigMap 存非敏感配置，Secret 存密码/token/证书。Secret 的 `data` 只是 **base64 编码，不是加密**——有权限读 Secret 的人都能解码，etcd 里默认也未必加密。生产建议由 Vault / External Secrets / sealed-secrets 之类受控流程注入，Git 仓库里只保留引用。

一个关键行为：**修改 ConfigMap 或 Secret 不会自动触发 Deployment 滚动更新**。已经启动的 Pod 里，环境变量形式注入的值也不会变（挂载卷最终会同步，但应用得自己热加载）。常见做法二选一：

1. 模板里给 Pod 加 `checksum/config` 注解（如 Helm 的 `include (print $.Template.BasePath "/configmap.yaml") . | sha256sum`），配置内容变 → 注解变 → 触发滚动更新；
2. 主动执行 `kubectl rollout restart deployment/<name>`，但要接受它不保留旧配置。

### 5. PDB、HPA、NetworkPolicy：可用性、弹性与边界

- **PDB（PodDisruptionBudget）**：限制**主动驱逐**（drain、节点升级等自愿中断）时至少保留几个 Pod。`minAvailable: 2` 表示 3 副本时最多一次驱逐 1 个。它**不保护**节点宕机、OOM 这类非自愿中断。如果 `minAvailable` 等于副本数，drain 会永远卡住。
- **HPA（HorizontalPodAutoscaler）**：按指标（如 CPU 70%）在 `minReplicas` 到 `maxReplicas` 之间调整 Deployment 的副本数。依赖 metrics-server 和容器的 `requests`——没有 requests 就算不出利用率。开启 HPA 后清单模板里不要再写死 `replicas`，否则两边互相覆盖。
- **NetworkPolicy**：Pod 级别的防火墙规则。默认集群里 Pod 之间全通；一旦某个 Pod 被某个策略选中，该方向（Ingress/Egress）就变成「只放行策略里列出的」。依赖支持 NetworkPolicy 的 CNI（Calico、Cilium 等），**Flannel 默认不执行策略**。写 Egress 时别忘了放行 kube-dns 的 UDP/TCP 53，否则 DNS 全挂。

### 6. Ingress：七层入口

Ingress 只是一份路由规则，实际生效要靠集群里安装的 ingress controller（如 ingress-nginx）。`ingressClassName` 指定用哪个 controller；`annotations` 是 controller 私有的（例如 `nginx.ingress.kubernetes.io/proxy-body-size`），换 controller 必须重新验证，不要把它当成 K8s 标准 API。TLS 证书放在 Secret 里，由 cert-manager 或证书流程创建。

## 它怎么工作 / 标准流程

写一套上生产清单的顺序（也是排查时的逆序）：

1. **建 namespace**：先定边界和 Pod Security 级别。
2. **配置先行**：ConfigMap/Secret 先于 Deployment 创建；引用不存在的配置会让 Pod 卡在 `CreateContainerConfigError`。
3. **写 Deployment**：镜像用 digest 或不可变 tag；probe、resources、`securityContext` 一次写全；设好 `terminationGracePeriodSeconds` 与 `preStop`。
4. **写 Service**：用 named `targetPort`，selector 与 Pod 模板 labels 严格一致。
5. **补策略**：PDB 保可用性、HPA 处理负载、NetworkPolicy 收窄流量、Ingress 暴露入口。
6. **静态验证**：`kubectl diff`、`kubectl apply --dry-run=server`，可再跑 kubeconform / kube-linter。
7. **发布与观察**：`kubectl rollout status` → 看 EndpointSlice → 看 metrics/logs；失败按 `rollout undo` 或 Git revert 处理。

关于优雅退出：K8s 删除 Pod 时会先从 Endpoints 摘除，然后向容器发 SIGTERM，等 `terminationGracePeriodSeconds`（默认 30 秒）后仍未退出就 SIGKILL。`preStop` 里 `sleep 10` 的目的是给 kube-proxy/ingress 更新转发规则留时间，避免「新请求还打到正在关闭的 Pod」。它和 `terminationGracePeriodSeconds` 要配合设置：应用需要的时间 + preStop 时间不能超过后者。

## 跟着做一遍

前置：一个本地 kind 集群（最好 1 个 control-plane + 1 个 worker）、`kubectl`。HPA 部分可选，需要 metrics-server。以下文件放在 `deploy/` 目录，按顺序 `apply`。

### 第 1 步：Namespace 与配置

```yaml
# deploy/00-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted   # 需集群启用 PSA
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
  namespace: shop
data:
  LOG_LEVEL: info
  APP_MODE: production
```

Secret 不要写进仓库，用命令创建：

```bash
kubectl create secret generic api-secret -n shop --from-file=API_KEY=/secure/path/api-key
kubectl create secret docker-registry regcred -n shop \
  --docker-server=registry.example.com \
  --docker-username=robot \
  --docker-password="$REGISTRY_TOKEN"
```

预期：`kubectl get ns shop` 显示 Active；`kubectl get configmap api-config -n shop` 存在。

### 第 2 步：生产级 Deployment

```yaml
# deploy/10-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: shop
spec:
  replicas: 3
  strategy: {type: RollingUpdate, rollingUpdate: {maxSurge: 1, maxUnavailable: 0}}   # 先起新 Pod 再停旧 Pod
  progressDeadlineSeconds: 600
  selector:
    matchLabels: {app.kubernetes.io/name: api, app.kubernetes.io/instance: shop-prod}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: api
        app.kubernetes.io/instance: shop-prod
        app.kubernetes.io/version: "1.8.3"
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9090"
        prometheus.io/path: /metrics
    spec:
      serviceAccountName: api
      imagePullSecrets: [{name: regcred}]
      terminationGracePeriodSeconds: 30
      securityContext: {runAsNonRoot: true, runAsUser: 1000, fsGroup: 1000, seccompProfile: {type: RuntimeDefault}}
      containers:
        - name: api
          image: registry.example.com/shop/api@sha256:REPLACE_ME   # digest 比 tag 可复现
          ports: [{name: http, containerPort: 8080}, {name: metrics, containerPort: 9090}]
          resources:
            requests: {cpu: 250m, memory: 256Mi}   # 决定调度与 QoS
            limits: {cpu: 500m, memory: 512Mi}     # memory limit 过低会 OOMKilled
          securityContext: {allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: {drop: [ALL]}}
          startupProbe: {httpGet: {path: /health/startup, port: http}, periodSeconds: 5, failureThreshold: 30}
          readinessProbe: {httpGet: {path: /health/ready, port: http}, periodSeconds: 5}
          livenessProbe: {httpGet: {path: /health/live, port: http}, periodSeconds: 10}
          lifecycle: {preStop: {exec: {command: ["sh", "-c", "sleep 10"]}}}
          volumeMounts: [{name: tmp, mountPath: /tmp}]
      volumes:
        - name: tmp
          emptyDir: {}
```

练习时把镜像换成你自己的服务（或 `nginx` 等可访问的镜像），并补上对应的 health 路径。`serviceAccountName: api` 需要单独创建 ServiceAccount（简单练习可以先删掉该行或建一个同名 SA）。

### 第 3 步：Service

```yaml
# deploy/20-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: shop
spec:
  type: ClusterIP
  selector: {app.kubernetes.io/name: api, app.kubernetes.io/instance: shop-prod}
  ports:
    - {name: http, port: 80, targetPort: http}   # targetPort 用端口名 http，指向容器 8080
```

应用并确认：

```bash
kubectl apply -f deploy/
kubectl rollout status deployment/api -n shop --timeout=120s
kubectl get pods -n shop
kubectl get endpointslices -n shop -l kubernetes.io/service-name=api
kubectl port-forward -n shop svc/api 8080:80
```

预期：`rollout status` 输出 `deployment "api" successfully rolled out`；EndpointSlice 的 `ENDPOINTS` 列有 3 个地址；`port-forward` 后 `curl http://localhost:8080/` 返回应用响应。

### 第 4 步：PDB、HPA、NetworkPolicy

```yaml
# deploy/30-pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api
  namespace: shop
spec:
  minAvailable: 2    # 3 个 replica 时最多主动驱逐 1 个
  selector:
    matchLabels: {app.kubernetes.io/name: api, app.kubernetes.io/instance: shop-prod}
---
# deploy/31-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
  namespace: shop
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: api}
  minReplicas: 3
  maxReplicas: 12
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
---
# deploy/32-networkpolicy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-traffic
  namespace: shop
spec:
  podSelector:
    matchLabels: {app.kubernetes.io/name: api}
  policyTypes: [Ingress, Egress]   # 未列出的方向一律拒绝
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: ingress-nginx}
          podSelector:
            matchLabels: {app.kubernetes.io/name: ingress-nginx}
      ports: [{protocol: TCP, port: 8080}]
  egress:   # 仅示例放行 DNS；数据库等依赖需按实际追加
    - to:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: kube-system}
          podSelector:
            matchLabels: {k8s-app: kube-dns}
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
```

验证 NetworkPolicy 时用 `busybox` 测试 Pod 验证 DNS 能解析、其他 namespace 访问被拒绝；验证 PDB 时给节点打标签、让 api 通过 `nodeSelector` 落到该节点，然后 `kubectl drain <node>`，观察驱逐被 PDB 限制。如果集群 CNI 不支持 NetworkPolicy（如 Flannel 默认），策略会被接受但**不生效**，必须用实际流量验证。

### 第 5 步：Ingress（可选）

```yaml
# deploy/40-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  namespace: shop
  annotations: {nginx.ingress.kubernetes.io/proxy-body-size: "8m"}   # nginx controller 私有注解
spec:
  ingressClassName: nginx
  tls: [{hosts: [api.example.com], secretName: api-tls}]   # Secret 由证书流程创建
  rules:
    - host: api.example.com
      http:
        paths:
          - {path: /, pathType: Prefix, backend: {service: {name: api, port: {name: http}}}}
```

需要集群先装好 ingress controller 且域名解析到入口地址；本地练习可用 `curl -H "Host: api.example.com" http://<入口IP>/` 验证。

### 第 6 步：故意搞坏，练习定位

```bash
# 1) 破坏 readiness：把路径改成不存在的 /health/nope 并 apply
#    预期：新 Pod 一直 NotReady，rollout 卡住（maxUnavailable: 0），Service 不把请求切过去
kubectl rollout status deployment/api -n shop --timeout=60s

# 2) 用一个不存在的镜像 tag 触发更新（模拟镜像错误）
kubectl set image deployment/api api=registry.example.com/shop/api:does-not-exist -n shop
kubectl rollout status deployment/api -n shop --timeout=60s   # 超时
kubectl rollout undo deployment/api -n shop                    # 回到上一个 revision
kubectl rollout history deployment/api -n shop

# 3) 看崩溃前的日志
kubectl logs -n shop deploy/api --previous

# 4) 先看差异再提交，避免误改
kubectl diff -f deploy/
kubectl apply --server-side -f deploy/
```

`kubectl rollout undo` 默认回滚到上一个 revision，`--to-revision=3` 指定具体版本。关键限制：**它只回滚 Deployment 的 Pod 模板，不会回滚 ConfigMap、Secret、CRD、PVC 或数据库 schema**。所以涉及配置或 schema 的变化，回滚方案必须单独设计（见 [07-数据库迁移](07-数据库迁移.md)）。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| Service 的 Endpoints 为空 | selector 与 Pod labels 不一致，或 readiness 一直失败 | 对比 labels；`kubectl get endpointslices` 与 `kubectl describe pod` |
| Pod 反复重启，日志正常 | liveness probe 过激或检查了外部依赖 | 放宽阈值；liveness 只判进程，依赖放 readiness |
| `OOMKilled` | memory limit 太低，或应用内存泄漏 | 看 `kubectl describe pod` 的 `lastState`；按实际用量调 limit，修泄漏 |
| rollout 一直不完成 | `maxUnavailable: 0` 但集群没容量，或 readiness 不通过 | 加节点/调大 surge；`rollout status` 看卡点 |
| 上了 NetworkPolicy 后 DNS 失败 | egress 没放行 53 端口 | 放行 kube-dns 的 UDP/TCP 53 |
| ConfigMap 改了但 Pod 没变 | 配置变更不触发 rolling update | checksum 注解或 `kubectl rollout restart` |
| Ingress 502/404 | backend 名称/端口错误，或 pathType 不匹配 | 检查 Service 的 port name 与 controller 日志 |
| 节点 drain 卡住 | PDB 的 `minAvailable` 等于副本数 | 留出至少 1 个可驱逐 replica |
| 容器启动即退出，报权限错误 | 开启 `readOnlyRootFilesystem` 但没挂可写目录 | 给 `/tmp`、缓存目录挂 `emptyDir` 或 PVC |

另一个反模式是 `image: repo/app:latest` + `imagePullPolicy: Always`：每次重启可能拉到不同代码，rollback 也失去意义。正确做法是用 digest 或不可变 tag（如 `1.8.3` 且禁止覆盖），并在 CI 中把 digest 写进交付物。Secret 也不要在仓库里 base64 一下就当作安全，详见 [04-密钥管理](04-密钥管理.md)。

## 怎么做选择

| 维度 | 原生 manifests | Kustomize | Helm |
| --- | --- | --- | --- |
| 环境差异 | 复制文件，易漂移 | base + overlay，patch 可审查 | values 分层，参数即契约 |
| release / rollback | 只靠 `rollout undo` | 同原生 | release revision，一键 rollback |
| 分发与依赖 | 手工拷贝 | 可复用 base，但跨团队分发弱 | 打包、OCI、子 chart 依赖 |
| 可读性 / debugging | 所见即所得 | 需理解 patch 合并 | 需理解模板与 values 合并 |
| 适用场景 | 小型、稳定、学习 | 内部多环境、平台 base | 对外分发、多团队、第三方依赖 |

选择顺序建议：先用原生 YAML 把字段写对；环境开始分叉时上 Kustomize；需要分发、依赖或 release 历史时再上 Helm。GitOps 三种方式都能接，ArgoCD 对它们做差异对比的方式不同，见 [03-GitOps与ArgoCD](03-GitOps与ArgoCD.md)。

再给几个单点取舍：

| 选择 | 建议 |
| --- | --- |
| 是否写 liveness | 只在进程确实可能死锁/卡死且重启能恢复时写；否则宁可不写，靠 readiness 摘流量 |
| `maxUnavailable: 0` 还是允许降容量 | 3 副本以上、容量充足用 `maxUnavailable: 0, maxSurge: 1`；资源紧张的小集群需权衡发布速度 |
| 是否上 HPA | 负载有明显峰谷、且应用能水平扩展时上；依赖 `requests` 写准，否则 HPA 会乱扩 |
| 是否上 PDB | 有 ≥2 副本且需要保护节点维护时上；单副本服务设 PDB 反而会卡死 drain |

## 自测题

**1. readiness 失败和 liveness 失败分别会发生什么？为什么数据库连通性不能放进 liveness？**

<details>
<summary>查看答案</summary>

readiness 失败只把 Pod 从 Service Endpoints 摘除，不重启容器，恢复后自动加回；liveness 失败会重启容器。数据库故障是所有 Pod 共有的外部依赖，放进 liveness 会导致所有 Pod 同时被重启，故障被放大；放在 readiness 只是暂时不接流量。
</details>

**2. 为什么 `readOnlyRootFilesystem: true` 之后应用需要挂 `emptyDir`？**

<details>
<summary>查看答案</summary>

开启后容器根文件系统只读，任何写 `/tmp`、缓存、运行时文件的尝试都会失败。需要把可写路径挂成 `emptyDir` 或 PVC，只让必要的目录可写，其余保持只读。
</details>

**3. 画出从外部请求到 Pod 的解析链，并列出每一环可能坏在哪。**

<details>
<summary>查看答案</summary>

Ingress → Service → EndpointSlice → Pod。Ingress 坏了可能是 host/path 规则、backend 名称或端口名、controller 未安装；Service 坏了可能是 selector 不匹配、port/targetPort 写错；EndpointSlice 为空说明没有 Ready 的 Pod；Pod 本身则看 probe、镜像、资源与配置注入。
</details>

**4. HPA、PDB、NetworkPolicy 各自依赖什么前置条件？**

<details>
<summary>查看答案</summary>

HPA 依赖 metrics-server 和容器 `requests`（否则算不出 CPU 利用率）；PDB 只对主动驱逐生效且需要 selector 能选中 Pod，`minAvailable` 不能等于副本数；NetworkPolicy 依赖支持它的 CNI（如 Calico/Cilium），Flannel 默认不执行，且 Egress 需显式放行 DNS 53。
</details>

**5. `kubectl rollout undo` 不会回滚哪些东西？**

<details>
<summary>查看答案</summary>

只回滚 Deployment 的 Pod 模板（镜像、标签、探针等），不会回滚 ConfigMap、Secret、CRD、PVC 或数据库 schema 等其他对象或外部状态。
</details>

**6. 修改 ConfigMap 后 Pod 为什么没变化？有哪些解决办法？**

<details>
<summary>查看答案</summary>

K8s 不会因为 ConfigMap 变化自动触发滚动更新；以环境变量注入的值也不会在运行中的容器里更新。解决：在 Pod 模板加配置文件的 checksum 注解，配置变则注解变，触发滚动更新；或显式 `kubectl rollout restart`，但需知道它不会保留旧配置。
</details>

## 与相邻主题的关系 / 延伸阅读

- **Helm**：这些清单就是 Helm 模板渲染出来的目标产物，理解字段后才能看懂模板和排查渲染错误，见 [05-Helm](05-Helm.md)。
- **CI/CD 流水线**：镜像构建、digest 写入清单、发布门禁，见 [01-流水线设计](01-流水线设计.md)。
- **GitOps 与 ArgoCD**：把 `kubectl apply` 换成持续同步和漂移检测，见 [03-GitOps与ArgoCD](03-GitOps与ArgoCD.md)。
- **可观测性**：清单里的 `prometheus.io/*` 注解、metrics 端口、health endpoint 是被监控系统抓取的基础，见 [08-Prometheus与PromQL](08-Prometheus与PromQL.md)。
- **数据库迁移**：通过 initContainer/Job 做初始化与迁移的边界，见 [07-数据库迁移](07-数据库迁移.md)。

延伸阅读：

- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- 源 skill：`~/.agents/skills/k8s-manifest-generator/`（`SKILL.md`、`references/deployment-spec.md`、`references/service-spec.md`、`references/details.md`）
