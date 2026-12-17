# GitOps 与 ArgoCD：让集群持续向 Git 对齐

## 一句话看懂

CI 负责构建镜像，**CD 负责让集群的期望状态和 Git 里声明的一致**。GitOps 不是「写个脚本 apply 一下」，而是把 Git 当作唯一真相，由集群里的控制器持续发现差异、自动纠正；ArgoCD 就是最常用的那类控制器。

## 为什么需要它

假设你们已经按 [01-流水线设计](01-流水线设计.md) 和 [02-GitLab-CI](02-GitLab-CI.md) 搭好了 CI：合并代码后，流水线构建镜像并执行 `kubectl apply -f k8s/`。一开始很顺，但很快会出现这些情况：

- **线上和仓库对不上**：半夜有人为了紧急止血，直接 `kubectl edit deployment` 把副本数从 3 改成 5；第二天大家看 Git 还是 3，不知道线上到底有几个副本。HPA（自动扩缩）也会改副本数，和 Git 里的声明互相打架。
- **不知道谁在什么时候改了什么**：`kubectl apply` 是一次性动作，没有「持续对账」。上一个版本发布了什么、回滚到哪里，只能翻 CI 日志或问人。
- **CI 权限太大**：想让 CI 能部署，就得给 CI 集群写权限；任何能合并代码或偷到 CI token 的人，都可能直接改生产。
- **回滚不可信**：手改集群后，再用 Git 里的旧提交 apply，可能把别人刚做的紧急修复也覆盖掉。

GitOps 的解法是把「部署」从一次性命令变成**持续调谐（reconcile）**：

- 期望状态全部写在 Git 里，有历史、可评审、可审计。
- 集群里的 agent 主动拉取 Git，持续比较「期望状态」和「实际状态」，发现漂移（drift）就纠正。
- CI 只负责构建和测试、产出不可变镜像；它**不需要也不应该持有集群写权限**。
- 有人手工改了集群，会被自动改回 Git 的样子——这正是期望行为；要改配置就去改 Git。

读完这一章，你应该能够：

- 用 OpenGitOps 四条原则判断一个流程是否真的算 GitOps。
- 安装 ArgoCD，写出可用的 `Application` 和 `AppProject`。
- 解释 `automated`、`prune`、`selfHeal`、`syncOptions` 的行为和风险。
- 用 app-of-apps 管理一组应用，用 ApplicationSet 管理多集群。
- 识别 drift、选择正确的 rollback 方式，并把 secret 排除在 Git 之外。

## 核心概念逐个讲

### 1. OpenGitOps 四条原则

这是社区对「什么才算 GitOps」的定义，值得逐条理解：

1. **Declarative（声明式）**：系统整体以「我想要什么状态」来描述，而不是「先执行 A 再执行 B」的命令序列。类比：告诉导航目的地，而不是背每个路口怎么拐。
2. **Versioned and Immutable（版本化且不可变）**：期望状态存在 Git 中，每次变更都有提交历史，可审计、可回退。
3. **Pulled Automatically（自动拉取）**：集群内的 agent 主动拉取期望状态，而不是外部 CI 把变更推进集群。
4. **Continuously Reconciled（持续调谐）**：agent 持续比较实际状态和期望状态并收敛。这是「一次性脚本」和「GitOps」的本质区别。

### 2. 谁负责什么：CI 与 CD 的分工

```mermaid
flowchart LR
  Dev[开发者] -->|commit| Git[(Git 仓库)]
  CI[CI pipeline] -->|build & push image| Reg[(镜像仓库)]
  CI -->|更新镜像 tag 的提交 / PR| Git
  Git -->|watch / pull| Argo[ArgoCD]
  Reg -.->|image tag / digest| Git
  Argo -->|apply / diff| K8s[Kubernetes]
  K8s -->|live state| Argo
  Argo -->|OutOfSync / Degraded| Alert[告警通知]
```

关键分工：

- **CI**：构建、测试、扫描、推送不可变镜像，然后把新镜像的 tag/digest 更新到 GitOps 仓库（通常是自动提交或开 PR）。
- **GitOps 仓库**：按环境/应用组织目录，里面是 Kustomize（用 base + overlay 打补丁生成清单的工具）/Helm 的渲染入口或 manifests（交付物本身见 [05-Helm](05-Helm.md) 和 [06-Kubernetes清单](06-Kubernetes清单.md)）。
- **ArgoCD**：监听 Git 仓库，把期望状态同步到 Kubernetes；对外暴露 `Synced`/`OutOfSync` 和 `Healthy`/`Degraded` 状态。

### 3. ArgoCD 的几个核心对象

- **Application**：一张「调货单」。它描述：从哪个 Git 仓库、哪个路径、哪个 revision 取期望状态，同步到哪个集群（`destination.server`）和哪个 namespace，以及同步策略是什么。
- **AppProject**：权限边界。规定这个项目下的应用能用哪些 Git repo、能部署到哪些集群/namespace、能不能操作集群级资源、哪些时间段禁止同步。它相当于给团队划定的仓库和门店范围，避免一个团队的应用误改别人的资源。
- **Synced / OutOfSync**：同步状态——集群实际状态和 Git 期望状态一致 / 不一致。
- **Healthy / Degraded / Progressing**：健康状态——应用资源都正常 / 有资源异常 / 还在推进中（例如等待 Deployment 就绪）。
- **Drift（漂移）**：实际状态偏离期望状态。常见原因是人手工 `kubectl edit`、HPA 改了 replicas、某个 controller 往对象里写了默认值或 caBundle。
- **Finalizer**：删除 Application 时用来做级联清理的钩子，比如 `resources-finalizer.argocd.argoproj.io` 表示删 Application 时也删除它管理的集群资源。

### 4. Sync 策略：自动化到什么程度

这是 GitOps 里最容易出事故的地方，每个开关都要有意识地选择：

| 配置 | 行为 | 适用 | 风险 |
| --- | --- | --- | --- |
| 手动 sync | 只有人/CI 触发才应用 | 生产核心服务、合规要求 | drift 会一直存在，需告警提醒 |
| `automated` 无 prune | 自动应用新增/修改，不删资源 | 保守的自动同步 | Git 删除资源后集群残留 |
| `automated` + prune | 完全以 Git 为准，Git 删了集群也删 | 非生产、成熟团队 | 误删风险，渲染为空可能清空 namespace |
| `automated` + selfHeal | 撤销手工改动 | 禁止手改的环境 | 与 HPA/operator 写字段冲突时反复同步 |
| syncWindows deny | 时间窗外禁止同步 | 变更窗口、冻结期 | 紧急修复可能被挡，需保留 manual 覆盖 |

逐项解释：

- **`automated`**：Git 一变化就自动 sync，不需要人点按钮。可以只开 auto-sync，再单独决定是否 prune/selfHeal。
- **`prune: true`**：同步时把 Git 里已经删除、但集群里还残留的资源也删掉。它是「Git 是唯一真相」的完整形态，也是误删风险的来源。
- **`selfHeal: true`**：发现有人手工改了集群，就按 Git 改回来。这会让「手改线上」失效，所以团队必须习惯改 Git。
- **`allowEmpty: false`**：如果渲染结果为空（比如路径配错、Kustomize 渲染失败），拒绝同步，防止把整个 namespace 清空。
- **`syncOptions`**：常用项包括 `CreateNamespace=true`（namespace 不存在就创建）、`PrunePropagationPolicy=foreground`（决定删除资源的传播策略）、`ApplyOutOfSyncOnly=true`（只 apply 有差异的资源，减少 API 压力）。
- **`retry`**：同步失败后的重试次数和退避策略。
- **`revisionHistoryLimit`**：保留多少条历史 revision；这是应急 rollback 的依据。
- **`syncWindows`**：在 AppProject 上设置允许/禁止同步的时间窗口，例如夜间禁止同步，但 `manualSync: true` 仍允许人工应急。

### 5. 规模化：app-of-apps 与 ApplicationSet

- **app-of-apps**：建一个根 Application，它的 source 指向存放其他 Application YAML 的目录。ArgoCD 同步根应用时会递归创建这些子应用。类比：一本总目录，里面夹着一叠分店调货单。注意根应用开 `prune` 后，删掉目录里一个 Application 文件会删除对应子应用及其资源；生产常见做法是根应用自动同步，子应用按环境手动/审批。
- **ApplicationSet**：用生成器（如 cluster generator）根据集群列表或标签批量生成 Application，适合多集群。它会自动创建、更新、清理对应的 Application。
- **多集群**：`destination.server` 指向不同集群（先 `argocd cluster add <context>` 注册集群）。
- **渐进式发布**：把 `Deployment` 换成 Argo Rollouts 的 `Rollout`，由 ArgoCD 同步，Rollouts 控制器执行 canary/blueGreen 和 `AnalysisTemplate` 指标判定；分析逻辑和 [01-流水线设计](01-流水线设计.md) 里的 gate 一脉相承。

### 6. Secret 怎么处理

**不要把明文 Secret 提交进 Git。** 这是 GitOps 最常见的反模式：一旦提交，Git 历史里永久留痕。可选方案：External Secrets Operator 从 Vault/AWS 拉取并生成集群 Secret，或 Sealed Secrets/SOPS 加密后提交。详见 [04-密钥管理](04-密钥管理.md)。

### 7. Rollback 的正确姿势

GitOps 下有两种 rollback：

- **首选 `git revert`**：让 Git 的期望状态回到旧版本，ArgoCD 自动把集群同步过去。状态一致、可审计。
- **应急用 ArgoCD history rollback**：`argocd app rollback my-app 3` 能把集群临时退到历史 revision，但它**不会改变 Git**。如果自动同步和 selfHeal 还开着，下一次同步又会把新版本推回来。所以应急 rollback 前应先暂停 auto-sync，事后用 `git revert` 同步 Git。

## 它怎么工作 / 标准流程

1. 应用仓库的 CI 构建镜像并推送，更新 GitOps 仓库中的镜像 tag/digest（可用 CI 提交或 PR）。
2. GitOps 仓库按环境/应用组织目录；每个目录包含 Kustomize/Helm 渲染入口。
3. ArgoCD 注册仓库，创建 `AppProject` 限定可用的 repo 和 destination。
4. 创建 `Application`（或 app-of-apps 根应用），选择自动或手动 sync。
5. 观察 `Synced/Healthy`；用 `argocd app diff` 定位 drift。
6. rollback 时优先 `git revert`，让期望状态回到旧版本；必要时用 ArgoCD history 应急（先暂停 auto-sync）。
7. 同步失败/降级接入告警，而不是只盯 UI。

决策点：**自动同步还是手动**、**是否 prune**、**是否 selfHeal**、**哪些字段忽略差异**、**多集群用 Application 还是 ApplicationSet**。

## 跟着做一遍

环境：本地 kind 集群，可访问 GitHub 或本地 Git 服务。以下命令与配置中的仓库地址、域名、密码均为占位符，需按环境替换。

### 第 1 步：安装并登录 ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# 生产考虑 HA：
# kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/ha/install.yaml

kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
kubectl port-forward svc/argocd-server -n argocd 8080:443
argocd login localhost:8080 --username admin
```

预期输出：`argocd login` 提示输入密码，用上面解码出的初始密码登录，返回 `'admin:login' logged in successfully`。装完应立刻修改初始密码并启用 SSO（单点登录），而不是长期用 admin。Helm 安装、Ingress（集群 HTTP 入口路由）、SSO、RBAC（基于角色的访问控制）的细节见源 skill 的 `references/argocd-setup.md`，以当前官方文档为准。

### 第 2 步：创建 AppProject（权限边界）

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: my-team
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/org/gitops-repo.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: "my-team-*"
  clusterResourceWhitelist: []          # 默认禁止改集群级资源
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
  syncWindows:
    - kind: deny
      schedule: "0 22 * * *"
      duration: 8h
      applications: ["*"]
      manualSync: true                  # 窗口内仍允许人工应急
```

逐项理解：`sourceRepos` 限制能读哪些仓库；`destinations` 用 `namespace: "my-team-*"` 限定只能部署到本团队的 namespace；`clusterResourceWhitelist: []` 表示不允许改集群级资源；`namespaceResourceBlacklist` 禁止动 `ResourceQuota`；`syncWindows` 在每天 22:00 起 8 小时内禁止自动同步，但 `manualSync: true` 保留人工覆盖。

### 第 3 步：创建 Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # 删除 Application 时级联删除资源
spec:
  project: my-team
  source:
    repoURL: https://github.com/org/gitops-repo.git
    targetRevision: main
    path: apps/production/my-app
    # 若用 Helm：helm.valueFiles: [values-prod.yaml]
  destination:
    server: https://kubernetes.default.svc
    namespace: my-team-production
  syncPolicy:
    automated:
      prune: true        # Git 中删除的资源也从集群删除
      selfHeal: true     # 手工改动会被纠正
      allowEmpty: false  # 渲染结果为空时拒绝同步，防误删
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - ApplyOutOfSyncOnly=true
    retry:
      limit: 5
      backoff: {duration: 5s, factor: 2, maxDuration: 3m}
  revisionHistoryLimit: 10
```

`spec.project` 绑定到上面的 AppProject；`source.path` 指向 GitOps 仓库里的目录；`destination` 指定集群和 namespace；`syncPolicy` 是上面概念部分的实际落地。

### 第 4 步：常用操作与预期输出

```bash
argocd app list
argocd app get my-app
argocd app diff my-app                 # 实际状态 vs Git 期望
argocd app sync my-app                 # 手动同步
argocd app sync my-app --prune         # 同时删除 Git 中已移除的资源
argocd app history my-app              # 同步历史（含 revision）
argocd app rollback my-app 3           # rollback 到历史 ID 3（应急）
argocd app terminate-op my-app         # 终止卡住的 sync
```

`argocd app get my-app` 的输出会包含类似字段（具体格式随版本略有差异）：

```text
Sync Status:        Synced to main (abc1234)
Health Status:      Healthy
```

`argocd app diff my-app` 在同步前会列出期望状态和集群实际状态的差异；如果为空，说明已经一致。手动 `kubectl scale deploy/demo --replicas=5` 后等一个同步周期，再看 `kubectl get deploy demo -o jsonpath='{.spec.replicas}'` 应回到 Git 中的值（selfHeal 生效）。

### 第 5 步：app-of-apps

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo.git
    targetRevision: main
    path: argocd/applications        # 该目录下全是 Application YAML
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated: {prune: true, selfHeal: true}
```

注意：根应用开 `prune` 后，删掉目录里的一个 Application 文件会删除对应子应用及其资源；生产上常见做法是根应用自动同步，子应用按环境手动/审批。

### 第 6 步：动手练习与验收

1. 安装 ArgoCD，修改 admin 密码，创建一个 `AppProject`，限制只能部署到 `demo-*` namespace。
2. 准备一个 Git 仓库，包含 `apps/demo/deployment.yaml` 和 `service.yaml`，创建 Application 指向它，开启 `automated: {prune: true, selfHeal: true}`。
3. 同步后手动 `kubectl scale deploy/demo --replicas=5`，等待一个同步周期，确认被改回 Git 中的副本数。
4. 在 Git 中删除 Service 并 push，确认 ArgoCD prune 掉它；再从 Git 恢复。
5. 把镜像 tag 改成一个不存在的值，观察 `Degraded/Progressing`，然后 `git revert` 并确认恢复。
6. 用 `argocd app diff` 在同步前查看一次差异。

验收标准：

- `argocd app get` 显示 `Synced` 且 `Healthy`，UI/CLI 都能看到资源树。
- 手工改动被 selfHeal 撤销，日志中能看到对应 sync 记录。
- prune 行为符合预期，且你设置了 `allowEmpty: false` 防止空渲染。
- rollback 通过 Git revert 完成，集群状态与 revert 后的 commit 一致。
- 能说出至少两个需要 `ignoreDifferences` 的字段及原因。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 永远 OutOfSync | 控制器/webhook 改写字段（副本数、默认值、caBundle） | 用 `ignoreDifferences` 指定 jsonPointer/jqPath，或 `managedFieldsManagers` |
| 自动同步后 HPA 失效 | Git 里写死 replicas，selfHeal 反复改回 | 移除 replicas 或忽略该字段 |
| 删除文件导致整站消失 | 根应用 prune + 渲染为空 | `allowEmpty: false`；目录变更走 PR 审核 |
| rollback 后又被同步回新版本 | 自动同步 + selfHeal，history rollback 不是期望状态 | GitOps 下用 `git revert`；应急 rollback 先暂停 auto-sync |
| Secret 出现在 Git 历史 | 直接提交 Secret 或 Helm values 明文 | 改用 ESO/Sealed Secrets；轮换已泄露凭据 |
| 同步卡在 Progressing | CRD（自定义资源定义）无 health check，ArgoCD 不知道何时完成 | 配置 custom health check 或资源钩子 |
| 生产被误同步 | 所有环境共用自动同步 + 同一分支 | 环境分目录/分支，生产手动或 syncWindow |
| CI 需要集群管理员权限 | 让 CI 直接 `kubectl apply` | 只让 ArgoCD 写集群；CI 只更新 Git 里的镜像版本 |

补充误解：

- **「GitOps 就是让 CI 去 apply Git 仓库」**：那还是一次性推送。GitOps 的关键是集群内 agent 持续拉取、持续调谐。
- **「selfHeal 很烦，关掉吧」**：关掉 selfHeal 意味着线上可以被人手改而 Git 不知道，drift 会永久存在。正确做法是接受「改配置必须改 Git」的规则，并对 HPA 等确实会写字段的场景使用 `ignoreDifferences`。

## 怎么做选择

### 同步策略取舍

| 配置 | 行为 | 适用 | 风险 |
| --- | --- | --- | --- |
| 手动 sync | 只有人/CI 触发才应用 | 生产核心服务、合规要求 | drift 会一直存在，需告警提醒 |
| `automated` 无 prune | 自动应用新增/修改，不删资源 | 保守的自动同步 | Git 删除资源后集群残留 |
| `automated` + prune | 完全以 Git 为准 | 非生产、成熟团队 | 误删风险，渲染为空可能清空 namespace |
| `automated` + selfHeal | 撤销手工改动 | 禁止手改的环境 | 与 HPA/operator 写字段冲突时反复同步 |
| syncWindows deny | 时间窗外禁止同步 | 变更窗口、冻结期 | 紧急修复可能被挡，需保留 manual 覆盖 |

### ArgoCD 与 Flux

| 维度 | ArgoCD | Flux |
| --- | --- | --- |
| 形态 | 有 UI/API 的中心化控制器 | 一组 GitOps Toolkit 控制器 |
| 多租户 | AppProject + RBAC 成熟 | 依赖 Kubernetes RBAC 组合 |
| 学习曲线 | 概念多但可视化强 | 更「原生」，调试偏控制器日志 |
| 渐进式发布 | 配合 Argo Rollouts 顺滑 | 配合 Flagger |
| 适合 | 平台团队统一管理多团队/多集群 | 偏声明式、轻量、无 UI 需求 |

## 自测题

<details>
<summary>1. OpenGitOps 四条原则是什么？哪一条把 GitOps 和「一次性 kubectl apply」区分开？</summary>

Declarative（声明式）、Versioned and Immutable（版本化且不可变）、Pulled Automatically（自动拉取）、Continuously Reconciled（持续调谐）。最后一条是本质区别：一次性 apply 不会持续比较和纠正 drift，而 GitOps 控制器会。
</details>

<details>
<summary>2. `prune`、`selfHeal`、`allowEmpty` 各自解决什么风险？</summary>

`prune` 让 Git 删除的资源在集群也被删除，解决「Git 删了集群还残留」；风险是误删，常配合 `allowEmpty: false`。`selfHeal` 撤销集群里的手工改动，解决 drift；风险是与 HPA/operator 写字段冲突。`allowEmpty: false` 防止渲染结果为空时把 namespace 清空。
</details>

<details>
<summary>3. 为什么 GitOps 下推荐用 `git revert` 而不是 `argocd app rollback`？</summary>

`argocd app rollback` 只把集群临时退到历史 revision，不改变 Git。在自动同步 + selfHeal 开启时，下一次同步会把新版本推回来。`git revert` 让期望状态本身回到旧版本，集群持续同步后保持稳定，并且变更可审计。
</details>

<details>
<summary>4. 为什么 Application 一直显示 OutOfSync，即使已经同步成功？</summary>

通常是某个控制器或 webhook 改写了对象字段，比如 HPA 改 replicas、API server 填默认值、证书注入 caBundle。期望状态和实际状态永远有一个字段不同。用 `ignoreDifferences` 指定要忽略的字段（jsonPointer/jqPath），或用 `managedFieldsManagers`。
</details>

<details>
<summary>5. app-of-apps 的根应用开了 `prune: true` 有什么危险？</summary>

删掉 Git 目录里的一个 Application 文件，根应用同步时会把对应的子 Application 及其管理的集群资源一起删掉；如果目录渲染为空，风险更大。因此生产要设 `allowEmpty: false`、目录变更走 PR 审核，常见做法是根应用自动同步、子应用按环境手动或审批。
</details>

<details>
<summary>6. 为什么不应该让 CI 直接持有集群写权限？</summary>

因为那样部署又退回一次性推送，Git 与集群可能漂移，权限也扩散到 CI。正确分工是 CI 只构建镜像、更新 GitOps 仓库；ArgoCD 在集群内拉取并同步，权限边界收在 AppProject/RBAC 上。
</details>

## 与相邻主题的关系 / 延伸阅读

- 前置模型：[01-流水线设计](01-流水线设计.md)、[02-GitLab-CI](02-GitLab-CI.md)。
- 交付物：[05-Helm](05-Helm.md)、[06-Kubernetes清单](06-Kubernetes清单.md)。
- Secret 不进 Git：[04-密钥管理](04-密钥管理.md)。
- 观测与告警：同步失败接入 [13-告警](13-告警.md)，指标来源 [08-Prometheus与PromQL](08-Prometheus与PromQL.md)。
- 原文：[01-cicd-gitops/03-gitops-argocd.md](https://github.com/userzbb/personal-skills/blob/main/01-cicd-gitops/03-gitops-argocd.md)。
- 官方文档：[ArgoCD 文档](https://argo-cd.readthedocs.io/)、[Application 与 syncPolicy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)、[AppProject](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)、[ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/)、[Argo Rollouts](https://argoproj.github.io/argo-rollouts/)、[OpenGitOps](https://opengitops.dev/)。
