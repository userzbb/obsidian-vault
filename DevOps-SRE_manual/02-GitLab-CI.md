# GitLab CI：把 `.gitlab-ci.yml` 写成可维护、可排障的流水线

## 一句话看懂

上一篇已经想清楚「需要哪些阶段、门禁放在哪、失败怎么退」；这一篇把这些想法翻译成 GitLab 能执行的 `.gitlab-ci.yml`：怎么让 job 只在需要的时机创建，怎么用 `needs` 提前并行、缩短反馈时间，怎么让缓存稳定命中，以及 job 失败时该看哪里、怎么排查。

## 为什么需要它

你以为写完 `.gitlab-ci.yml` 就结束了，但真实团队最常遇到的是这些问题：

- 每次打开 MR 或推一个分支，都会多出一条重复的 pipeline，明明只想在 MR 和 main 上跑检查。
- 明明配了 `cache`，日志里却总是 `cache not found`；查半天才发现 cache key 用了 `$CI_COMMIT_SHA`，每次提交都是新 key，永远不可能命中。
- 构建 job 产出了 `dist/`，下一个 test job 却找不到——因为它被放进了 cache，而不是 artifacts。
- review app 为每个 MR 建了预览环境，合并之后环境一直挂着，没人清理，集群里的 namespace 越积越多。
- 两个 MR 同时合并到 main，生产部署 job 竟然并发执行，两个版本互相覆盖。
- 受保护变量在普通分支上读出来是空的；Docker build 报 TLS 或 daemon 错误；`needs` 指向的 job 因为 `rules` 被跳过，整条 pipeline 创建失败。

要解决这些问题，不能靠「多跑几次试试」，而是要看懂 GitLab CI 的执行模型和几个关键字段的语义。读完这一章，你应该能够：

- 解释 pipeline → stage → job 的关系，以及 runner 如何挑选并执行 job。
- 用 `rules` 控制何时创建 job，用 `needs` 建立 DAG 并缩短反馈时间。
- 区分 cache 与 artifacts，知道各自存在哪里、什么时候会丢。
- 写出带 Docker 构建、Kubernetes 部署、environment 和 review app 的配置。
- 按症状排查 runner 与 cache 问题，而不是盲目重跑。

## 核心概念逐个讲

### 1. 一条 Pipeline 是怎么跑起来的

```mermaid
flowchart LR
  C[commit / MR 提交] --> P[Pipeline 流水线]
  P --> S1[stage: build]
  P --> S2[stage: test]
  P --> S3[stage: deploy]
  S1 --> R[Runner 执行器]
  S2 --> R
  S3 --> R
  R --> E[Executor: docker / k8s / shell]
```

先把几个角色分清：

- **Pipeline（流水线）**：一次提交触发的一整套执行计划。
- **Stage（阶段）**：默认的顺序屏障。同一个 stage 里的 job 并行执行；下一个 stage 要等上一个 stage 的所有 job 都成功。比如 `build`、`test`、`deploy` 依次排开。
- **Job（任务）**：真正跑脚本的单元，比如 `test:unit`。
- **Runner（执行器）**：一台机器或进程，负责领取 job 并按配置执行。`.gitlab-ci.yml` 只是图纸，runner 才是干活的工人。
- **Executor（执行环境）**：runner 用哪种方式跑 job：
  - `docker`：每个 job 在独立容器里跑，最常见；
  - `shell`：直接在 runner 主机上跑，隔离差；
  - `kubernetes`：每个 job 起一个 Pod，适合已经在 K8s 上的团队。
- **tags**：job 上的 `tags: [docker]` 会筛选 runner；runner 必须配置了同名 tag 才能接这个 job，否则 job 一直 pending（等待中）等不到人。

### 2. 打破 Stage 顺序：`needs` 与 DAG

默认情况下，`test` stage 的 job 要等 `build` stage 全部结束才开始。但现实中很多任务只需要等某一个前置 job。**DAG（有向无环图）**就是用 `needs` 声明「我只等这几个 job」，不必等整个 stage。

类比：做一顿饭，炖汤要 40 分钟，切菜 5 分钟，炒菜只需要切完菜。如果按 stage 走，炒菜必须等炖汤结束；用 `needs` 就是告诉流水线「炒菜只等切菜」，于是能更早完成。

两个关键语义：

- **`needs` 默认会下载被依赖 job 的 artifacts**。如果你只需要顺序、不需要文件，要显式写 `artifacts: false`。
- **`needs` 依赖的 job 如果被 `rules` 跳过**，DAG 引用了不存在的 job，pipeline 创建会失败。解决方法是让依赖双方的 `rules` 对齐，或者用 `needs:optional`。

### 3. 控制 Job 何时存在：`rules` 与 `workflow`

`rules` 决定一个 job 在什么条件下被创建，**自上而下匹配，第一条匹配的规则生效**；它已经替代了旧版的 `only/except`。常见写法：

```yaml
rules:
  - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
    when: manual
    allow_failure: false
```

除了 `if`，`rules` 里还可以写 `changes`（文件变化时才跑）、`exists`（文件存在时）、`when`（`on_success`/`manual`/`always`/`never`）和 `allow_failure`。

`workflow: rules` 控制的是「整条 pipeline 要不要创建」。这能避免同一个提交既触发 branch pipeline 又触发 MR pipeline 的重复浪费：

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

注意一个容易忽略的点：**`rules` 里的 `when: manual` 仍然会让 pipeline 停下来等**。如果没有审批人通知和超时策略，pipeline 会静默悬挂。

### 4. Cache 与 Artifacts：最容易混的一对

| 概念 | 作用 | 关键事实 |
| --- | --- | --- |
| stage | 默认顺序屏障 | 同 stage 的 job 并行；下一 stage 等上一 stage 全部成功 |
| `needs` | 打破 stage 顺序的 DAG | 只等指定 job；可跨 stage 提前开始 |
| `rules` | 是否创建 job | 自上而下首个匹配生效；替代 `only/except` |
| cache | 加速重复下载/编译 | 默认存 runner 本地，可能 miss；不保证存在 |
| artifacts | 在 job 间传递文件 | 由 GitLab 存储，下游 job 默认下载；可设过期 |
| environment | 部署目标与记录 | 提供 URL、历史、停止动作；不是资源本身 |

心智模型再强调一遍：**cache 是性能优化，artifacts 是正确性依赖**。需要保证下游拿到的文件用 artifacts；可以重建的依赖目录才用 cache。

几个具体细节：

- **cache 存在哪**：默认在 runner 本地磁盘；多台 runner 或自动扩缩环境下，下次 job 可能落到另一台机器，于是 miss。跨 runner 共享需要配置 S3/GCS/Azure 等分布式 cache。
- **cache key**：`cache:key:files: [package-lock.json]` 表示 lockfile 变了才换 key，源码变化不影响依赖缓存；用 `$CI_COMMIT_SHA` 则每次都是新 key，等于没有缓存。
- **cache policy**：`pull-push`（默认，既下载又上传）、`pull` 只下载、`push` 只上传。如果所有 job 都 `pull`，就没人上传缓存。
- **artifacts 过期**：`expire_in: 1 day` 控制保留时间；测试报告可以用 `when: always` 保证失败时也上传，`reports:junit` 让 GitLab 展示测试结果。

### 5. Environment、Review App 与并发锁

`environment` 不是资源本身，而是 GitLab 里的**部署记录**：它记录这个 job 部署到哪个环境、对应 URL、历史部署版本，并支持停止动作。配合 `on_stop` 和 `action: stop`，就会形成可停止的 review app——只写 URL 不会自动清理资源。

`resource_group: production` 则是一把**跨 pipeline 的锁**：同一个 resource_group 同一时刻只允许一个 job 运行。它不是 stage 内并行限制，而是防止两个 pipeline 同时部署生产。生产部署必须设置。

### 6. 变量与复用

- **protected variable**：只在受保护分支或 tag 上注入。如果普通分支上变量为空，先检查变量是否被设为 protected、分支是否在保护范围内。
- **masked variable**：只在日志里隐藏符合格式的单行值；如果变量被拼接、编码或变成多行，mask 可能匹配不到。证书、多行内容应该用 **file 类型变量**。
- **YAML 锚点与 `extends`**：`extends: .deploy` 可以继承并覆盖 job 的键，是复用部署前置步骤的常用方式；`include` 可以引入 `local`/`template`/`project` 配置。模板随 GitLab 版本变化，需锁定版本。

### 7. 在 Job 里构建镜像

在 Docker executor 里构建镜像通常有两种方式：

- **dind（Docker-in-Docker）**：job 内再起一个 Docker daemon，配 `services: [docker:24-dind]`。需要正确的 `DOCKER_TLS_CERTDIR`，以及 runner 侧相应的特权配置；否则会报 TLS 或 daemon 连接错误。
- **Kaniko / Buildah**：不需要特权 daemon，适合 Kubernetes executor 或受限环境；代价是缓存和兼容性需要额外配置。

## 它怎么工作 / 标准流程

1. **MR 打开**：`rules` 创建 build、test 等非部署 job；安全扫描可按团队模板加入。
2. **合并到 main**：创建完整 pipeline，构建镜像并推送。
3. **部署 staging**：使用 `environment: staging`，运行 smoke/E2E（冒烟与端到端测试）。
4. **生产**：manual job 或受保护环境审批；`resource_group` 保证串行。
5. **MR 预览**：review app 按分支创建，合并或关闭后通过 `on_stop` 自动或手动停止。
6. **失败**：先看 job log 里 cache/artifact 的提示，再决定重跑、清缓存还是改配置。

每个 job 设计时先回答四个决策点：**这个 job 在哪些 ref（Git 引用，如分支或 tag）上跑**（rules）、**它依赖谁的产物**（needs/artifacts）、**它是否允许并发**（resource_group）、**失败是否阻塞**（allow_failure）。

## 跟着做一遍

下面是一份覆盖常用能力的 `.gitlab-ci.yml`，镜像版本、runner tag、集群凭据需按环境替换。先整体扫一遍结构，再看后面的要点说明。

```yaml
# 只对 MR 和默认分支建 pipeline，避免重复的 branch pipeline
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

stages: [build, test, package, deploy]

default:
  image: node:20
  interruptible: true          # 新 commit 可取消旧 pipeline
  tags: [docker]               # 必须匹配 runner 的 tag
  cache:
    key:
      files: [package-lock.json]   # lockfile 变则换 key
    paths: [node_modules/]
    policy: pull-push

build:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths: [dist/]
    expire_in: 1 day

test:unit:
  stage: test
  needs: [build]
  script: [npm run lint, npm test]
  artifacts:
    when: always
    reports:
      junit: junit.xml
      coverage_report: {coverage_format: cobertura, path: coverage/cobertura-coverage.xml}

package:
  stage: package
  needs: [test:unit]
  rules: [{if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'}]
  image: docker:24
  services: [docker:24-dind]
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
  script:
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA"

# 用 YAML 锚点复用部署前置；也可用 extends 或 !reference
.deploy:
  image: bitnami/kubectl:1.31
  before_script:
    - kubectl config set-cluster k8s --server="$KUBE_URL" --certificate-authority="$KUBE_CA_CERT_FILE" --embed-certs=true
    - kubectl config set-credentials ci --token="$KUBE_TOKEN"
    - kubectl config set-context ci --cluster=k8s --user=ci
    - kubectl config use-context ci

deploy:staging:
  extends: .deploy
  stage: deploy
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  environment: {name: staging, url: https://staging.example.com}
  script:
    - kubectl apply -f k8s/ -n staging
    - kubectl rollout status deploy/app -n staging

deploy:review:
  extends: .deploy
  stage: deploy
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.review.example.com
    on_stop: stop:review
    auto_stop_in: 2 days
  script:
    - export REVIEW_NS="review-$(echo "$CI_COMMIT_REF_SLUG" | cut -c1-55)"
    - kubectl create namespace "$REVIEW_NS" --dry-run=client -o yaml | kubectl apply -f -
    - kubectl apply -f k8s/ -n "$REVIEW_NS"
    - kubectl rollout status deploy/app -n "$REVIEW_NS"

stop:review:
  extends: .deploy
  stage: deploy
  rules: [{if: '$CI_PIPELINE_SOURCE == "merge_request_event"', when: manual, allow_failure: true}]
  environment: {name: "review/$CI_COMMIT_REF_SLUG", action: stop}
  script:
    - export REVIEW_NS="review-$(echo "$CI_COMMIT_REF_SLUG" | cut -c1-55)"
    - kubectl delete namespace "$REVIEW_NS" --ignore-not-found

deploy:production:
  extends: .deploy
  stage: deploy
  needs: [deploy:staging]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
      allow_failure: false
  environment: {name: production, url: https://app.example.com}
  resource_group: production       # 同一环境一次只跑一个部署
  script:
    - kubectl set image deploy/app app="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA" -n production
    - kubectl rollout status deploy/app -n production --timeout=10m
```

逐块理解：

1. `workflow:rules` 只允许 MR 和默认分支创建 pipeline，避免分支推送和 MR 事件各触发一次。
2. `default.cache` 用 lockfile 内容决定 cache key，`node_modules/` 可在多次 pipeline 间复用；`interruptible: true` 让新提交可以取消旧 pipeline，节省 runner。
3. `build` 把 `dist/` 放进 `artifacts`；`test:unit` 用 `needs: [build]` 提前开始并自动下载 `dist/`。测试报告通过 `reports:junit` 和 coverage 报告在 GitLab 界面展示。
4. `package` 只在默认分支运行，用 dind 构建并推送镜像。注意 `echo "$CI_REGISTRY_PASSWORD"` 的写法依赖 masked variable 隐藏；更稳妥的是用 `--password-stdin` 且避免其他输出。
5. `.deploy` 是隐藏 job（以点开头），只作为模板被 `extends`；它配置 kubectl 集群凭据。
6. `deploy:review` 与 `stop:review` 通过 `environment` 的 `on_stop` 和 `action: stop` 关联，才形成可停止的 review app；`auto_stop_in: 2 days` 到期自动停止（按 GitLab 版本行为验证）。
7. `deploy:production` 用 `when: manual` 等人审批，`allow_failure: false` 表示等待而不是可选失败，`resource_group: production` 防止两个 pipeline 并发部署生产。

### 预期结果与排障线索

正常命中缓存时，job log 会出现类似：

```text
Checking cache for default-protected-... 
Successfully extracted cache
```

cache miss 时会出现：

```text
Checking cache for default-protected-...
WARNING: file does not exist
cache not found
```

Runner 侧常用检查命令：

```bash
gitlab-runner list
gitlab-runner verify
sudo grep -A8 '\[runners.cache\]' /etc/gitlab-runner/config.toml
```

预期能看到 runner 名称、URL/executor 和 `[runners.cache]` 段的配置（`Type`、`ServerAddress` 等）。如果 `gitlab-runner verify` 报错，先修 runner 与 GitLab 的连接，再谈缓存。

### 动手练习与验收

在一个测试 GitLab 项目（可用本地 GitLab 或 gitlab.com 私有项目）完成：

1. 用上面的 YAML 建 pipeline，让 `build` 产出 `dist/`，`test:unit` 通过 `needs` 读取它。
2. 连续跑两次 pipeline，确认第二次 `npm ci` 命中 cache（日志出现 `Successfully extracted cache`）。
3. 把 cache key 改成 `$CI_COMMIT_SHA`，再跑一次，观察 cache miss 并解释原因。
4. 制造两个 pipeline 同时进入 `deploy:production`，确认 `resource_group` 让它们排队而不是并发。
5. 建一个 MR，确认 review app 创建；关闭 MR 后手动执行 `stop:review`，确认 namespace 被删除。

验收标准：

- 能指着 job log 说明 cache 命中/未命中的证据。
- `dist/` 通过 artifacts 传递，删除 cache 后 pipeline 仍能成功。
- 生产部署不会并发执行，审批 job 有明确的手动触发记录。
- review app 的环境 URL 可访问，停止 job 执行后资源被清理。
- 能说出一次 cache miss 的三个可能原因及对应检查命令。

## Runner 与 Cache 排障顺序

遇到「cache 不生效」时，不要盲目清缓存重跑，按下面顺序查：

1. **job 是否落在同一 runner**：本地 cache 存在 runner 的磁盘上。共享 runner 池或 autoscaling 环境下，下一次可能换机器。看 job log 顶部的 runner 名称/ID。
2. **是否配置了分布式 cache**：多 runner 需要 S3/GCS/Azure 等共享存储。检查 runner 的 `config.toml`（用上面三条命令）。
3. **key 是否稳定**：`$CI_COMMIT_SHA`、`$CI_JOB_ID` 会让每次 key 都不同；分支间是否共享由你设计。
4. **policy 是否只 pull 不 push**：所有 job 都是 `policy: pull` 时，没有任何 job 上传 cache。
5. **路径是否相对项目目录**：`paths` 相对 `$CI_PROJECT_DIR`；子目录里的文件要用正确相对路径。
6. **job 是否在缓存上传前失败**：cache 在 job 结束时归档；失败得太早可能没上传。
7. **确认不是 artifacts 问题**：cache 不保证存在，关键产物一律用 artifacts；受保护分支的 cache 隔离也可能是预期行为。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| 每次 pipeline 都重新 `npm ci` | cache key 用了 `$CI_COMMIT_SHA`，每次都是新 key | 用 lockfile 的 `cache:key:files` 或 `${CI_COMMIT_REF_SLUG}` |
| 下游 job 找不到 `dist/` | 把构建产物放进了 cache 而非 artifacts | 构建产物用 artifacts；cache 只放可重建依赖 |
| 受保护变量在分支上为空 | protected variable 只在受保护分支/tag 可用 | 保护 `main`/`develop`，或把变量放到正确的 environment scope |
| Docker build 报 TLS/daemon 错误 | dind 未启用 privileged 或证书目录配置不对 | 配置 `DOCKER_TLS_CERTDIR`；或改用 Kaniko |
| `needs` 指向的 job 被 rules 跳过 | DAG 依赖了不存在的 job，pipeline 创建失败 | 让依赖 job 的 rules 对齐，或用 `needs:optional` |
| 生产部署并发执行 | 没设 `resource_group` | 给生产部署加 `resource_group: production` |
| review app 不清理 | 只写了 environment URL，没配 `on_stop`/`action: stop` | 增加 stop job 并在 environment 上配置 `on_stop` |
| 审批 job 永远挂着 | `when: manual` 默认等待，没人知道超时多久 | 明确审批人、通知和超时策略；定期检查 pending job |

补充几个容易忽略的点：

- **masked 变量并不等于安全**：拼接、编码、多行内容都可能绕过隐藏；真正的秘密不要 `echo`，用 file 变量并缩短 token 寿命。
- **`include`/`extends` 的模板随版本变化**：模板内容可能升级，生产团队要锁定版本或把模板复制进自己的仓库。
- **runner 的 tag/executor/cache 后端必须与配置一致**：一个 job 写 `tags: [docker]`，但只有带 `k8s` tag 的 runner，它就会永久 pending。

## 怎么做选择

| 选择 | 适用 | 代价/风险 |
| --- | --- | --- |
| cache 依赖目录 | `node_modules`、`vendor`、包管理器缓存 | 跨 runner 可能 miss；不应作为正确性依赖 |
| artifacts 传构建产物 | `dist/`、二进制、测试报告 | 占用存储；默认下游全量下载，注意 `expire_in` |
| shared runner | 通用构建、开源项目 | 资源竞争；敏感部署不宜 |
| group/project runner | 需要固定网络、GPU、更大机器 | 运维成本；需自己升级和监控 |
| Kaniko/Buildah | 无特权构建、K8s executor | 缓存/兼容性需额外配置 |
| `needs` 做 DAG | 需要提前并行、缩短反馈 | 依赖规则要对齐，否则 pipeline 创建失败 |
| manual job | 生产审批 | 会静默等待；必须有超时和通知 |

## 自测题

<details>
<summary>1. cache 和 artifacts 最核心的区别是什么？</summary>

cache 是性能优化，默认存 runner 本地，可能 miss，不保证存在；artifacts 是正确性依赖，由 GitLab 存储，下游 job 默认下载。构建产物和测试报告放 artifacts，可重建的依赖目录放 cache。
</details>

<details>
<summary>2. `needs` 和 stage 是什么关系？用 `needs` 时 artifact 会自动下载吗？</summary>

stage 是默认顺序屏障，同 stage 内并行、下一 stage 等上一 stage 全部成功。`needs` 建立 DAG，让 job 只等指定 job，可跨 stage 提前开始。`needs` 默认会下载所依赖 job 的 artifacts；如果只要顺序不要文件，要写 `artifacts: false`。
</details>

<details>
<summary>3. 为什么日志里总是 `cache not found`？列出至少三个可能原因。</summary>

① cache key 不稳定（用了 `$CI_COMMIT_SHA`/`$CI_JOB_ID`）；② 下一次 job 落到了另一台 runner 且没配分布式 cache；③ 所有 job 的 policy 都是 `pull`，没人上传；④ paths 写错或相对目录不对；⑤ job 在上传 cache 前就失败了。
</details>

<details>
<summary>4. `resource_group` 解决什么问题？它和 stage 内并行有什么区别？</summary>

它是一把跨 pipeline 的锁，保证同一个组（例如 production）同一时刻只有一个 job 运行，防止两个 pipeline 同时部署同一环境。它不是 stage 内的并行限制——stage 内并行控制的是同时跑几个 job，而 resource_group 控制的是跨 pipeline 对同一环境的互斥。
</details>

<details>
<summary>5. 为什么 `deploy:review` 配了 environment URL 还不会自动清理？</summary>

因为 environment 只是部署记录，要形成可停止的 review app，需要配置 `on_stop: stop:review`，并且停止 job 的 environment 写明 `action: stop`（或让 GitLab 停止该环境时触发它）。只写 URL 不会触发任何资源删除。
</details>

<details>
<summary>6. 为什么 `deploy:production` 的 `when: manual` 可能让 pipeline 永远挂着？</summary>

`rules` 里 `when: manual` 仍然会创建 job 并等待手动触发。如果审批人不知道、没有通知，或者受保护环境规则缺少审批人，job 就静默 pending。需要配置真实审批人和超时处理（超时策略按 GitLab 版本实现）。
</details>

## 与相邻主题的关系 / 延伸阅读

- 上游模型：[01-流水线设计](01-流水线设计.md) 讲阶段、gate、部署策略和 rollback，应先读。
- 部署方式：[03-GitOps与ArgoCD](03-GitOps与ArgoCD.md) 讲 CI 构建镜像后，CD 如何持续同步到集群。
- 凭据处理：[04-密钥管理](04-密钥管理.md) 讲为什么不能把 token 直接写在 CI 变量里长期使用。
- 交付物：[05-Helm](05-Helm.md)、[06-Kubernetes清单](06-Kubernetes清单.md)。
- 原文：[01-cicd-gitops/02-gitlab-ci.md](https://github.com/userzbb/personal-skills/blob/main/01-cicd-gitops/02-gitlab-ci.md)。
- 官方文档：[GitLab CI/CD YAML 参考](https://docs.gitlab.com/ee/ci/yaml/)、[`rules`](https://docs.gitlab.com/ee/ci/yaml/#rules)、[`needs`](https://docs.gitlab.com/ee/ci/yaml/#needs)、[Cache](https://docs.gitlab.com/ee/ci/caching/)、[Runner 配置](https://docs.gitlab.com/runner/configuration/advanced-configuration/)、[Review apps](https://docs.gitlab.com/ee/ci/review_apps/)。
