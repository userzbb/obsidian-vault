# CI/CD 与 DevOps

> 面向运维工程师校招面试整理：DevOps/CI/CD 概念 + Git + Jenkins + GitLab CI + 发布流水线 + 发布策略 + 排错 + 高频问答。  
> 适用：GitLab 16+/GitHub Actions/Jenkins 2.4xx/LTS、Docker、Ansible、Kubernetes 基础场景。

---

## 一、DevOps 与 CI/CD/CD 概念

### 1.1 DevOps

DevOps 是文化、实践与工具链的结合，目标是打破开发（Dev）与运维（Ops）之间的墙，通过自动化与协作实现**快速、可靠、频繁地交付软件**。

核心原则（CALMS 模型）：
- **Culture 文化**：共担责任、无指责复盘（blameless postmortem）、协作。
- **Automation 自动化**：构建、测试、部署、巡检、回滚全部自动化，减少手工与人为失误。
- **Lean 精益**：小批量、减少在制品、缩短反馈环。
- **Measurement 度量**：DORA 四项指标——部署频率、变更前置时间（lead time）、变更失败率、MTTR（平均恢复时间）；辅以可用性、错误预算。
- **Sharing 共享**：知识、工具、责任共享，文档与内部平台。

常见实践：基础设施即代码（IaC）、配置管理、CI/CD、监控告警、日志、混沌工程、SRE、GitOps。

### 1.2 CI / CD / CD 区别

| 缩写 | 全称 | 含义 | 关键动作 |
| --- | --- | --- | --- |
| CI | Continuous Integration 持续集成 | 开发者频繁合入主干，每次提交自动构建、测试、静态检查，尽早发现问题 | 拉代码、构建、单测、代码扫描、制品上传 |
| CD（Continuous Delivery）持续交付 | 在 CI 基础上自动部署到测试/预发，**生产发布仍需人工审批点击** | 自动化流水线到生产门前，可随时一键发布 |
| CD（Continuous Deployment）持续部署 | 通过全部自动化测试与检查后**自动发布到生产**，无需人工干预 | 全自动发布，强依赖灰度、监控、回滚能力 |

面试表述：持续交付保证“随时可发布”，持续部署则“自动完成发布”；两者都建立在 CI 之上。CD 也常泛指持续交付与持续部署（需结合上下文）。

### 1.3 CI/CD 流水线典型阶段

```
代码提交 → 触发（webhook/轮询） → 拉代码
   → 代码检查（lint、SonarQube、secret 扫描）
   → 构建/编译
   → 单元测试 + 测试覆盖率
   → 打包制品（jar/war/二进制/镜像）
   → 制品仓库（Nexus/Harbor/Artifactory）
   → 部署测试环境 → 自动化测试（接口/UI/性能）
   → 部署预发 → 人工审批/冒烟
   → 生产发布（滚动/蓝绿/金丝雀）
   → 健康检查/监控观察 → 完成 或 回滚
```

关键原则：流水线唯一可信源（所有环境用同一制品）、可重复、可回滚、快速反馈（失败尽快通知）、环境一致性（容器/镜像）、最小权限凭据、失败可观测。

### 1.4 流水线设计最佳实践

1. **一切进版本库**：代码、Dockerfile、Jenkinsfile、`.gitlab-ci.yml`、Ansible、K8s manifest、Helm chart 均由 Git 管理。
2. **一次构建，处处部署**：构建产物打不可变版本（git sha/语义化版本），测试、预发、生产用同一制品，不重复构建。
3. **快速失败**：轻量任务（lint/单测）放前面并并行；慢任务（集成/镜像）放后。
4. **缓存与并行**：依赖缓存、分层构建缓存、stage 并行。
5. **幂等与可重复**：任何失败可安全重跑；部署脚本幂等。
6. **安全**：凭据用平台 secret 管理，不写日志；最小权限 token；镜像扫描/SBOM；分支保护与代码评审。
7. **质量门禁**：测试覆盖率阈值、扫描无高危、审批。
8. **可观测**：构建日志、耗时、通知（企业微信/钉钉/邮件）、链路追踪。
9. **回滚优先**：发布前就准备好回滚方案与旧版本制品；部署后健康检查不通过自动回滚。
10. **发布与部署解耦**：发布（feature flag）与部署（上线代码）分离，降低风险。

---

## 二、Git 基础

### 2.1 Git 是什么与三区模型

Git 是分布式版本控制系统，每个克隆都是完整仓库，离线可提交，基于快照与内容哈希（SHA-1/SHA-256）保证完整性。

```
工作区（Working Directory） --git add--> 暂存区（Index/Stage） --git commit--> 本地仓库（.git）
     ↑                                                                              |
     └---------------------------- git checkout / git restore -----------------------┘
                                                                                    |
                                                                         git push → 远程仓库（origin）
                                                                         git pull/fetch ←
```

- **工作区**：当前编辑的文件。
- **暂存区（index）**：下一次提交的内容快照，可选择性暂存部分修改。
- **本地仓库**：`.git` 目录，保存提交历史、分支引用、对象库。
- **远程仓库**：origin/upstream，团队协作与备份。
- **HEAD**：当前检出的提交/分支指针。

### 2.2 配置与常用命令

```bash
# 初始化与配置
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor vim
git config --global pull.rebase false      # 或 true，明确拉取策略
git config --list --show-origin

git init
git clone https://git.example.com/ops/app.git
git clone -b main --depth 1 git@git.example.com:ops/app.git
git remote -v
git remote add upstream https://github.com/foo/bar.git
git remote set-url origin git@git.example.com:ops/app.git

# 状态与历史
git status
git status -s
git diff                 # 工作区 vs 暂存区
git diff --staged        # 暂存区 vs 最新提交
git diff HEAD
git diff main...feature  # 分支差异
git log --oneline --graph --decorate --all
git log -p -n 3 -- path/to/file
git show <commit>
git blame file
git shortlog -sn

# 提交
git add file.txt
git add .
git add -p               # 交互式按块暂存
git commit -m "feat: add login"
git commit --amend       # 修改最近一次提交（已推送需 force push，慎用）
git restore file         # 丢弃工作区修改（旧 git checkout -- file）
git restore --staged file # 取消暂存（旧 git reset HEAD file）
git reset --soft HEAD~1  # 回退提交保留暂存
git reset --mixed HEAD~1 # 回退提交保留工作区（默认）
git reset --hard HEAD~1  # 回退并丢弃修改（危险）
git revert <commit>      # 生成反向提交撤销，历史安全（推荐用于已推送）
git stash push -m "wip"
git stash list
git stash pop / apply
git git stash drop

# 清理
git clean -fd            # 删除未跟踪文件/目录（先 git clean -n 预览）
```

### 2.3 分支与合并

```bash
git branch                     # 本地分支
git branch -a                  # 含远程
git branch -vv                 # 查看跟踪关系
git switch -c feature/login    # 新建并切换（旧 git checkout -b）
git switch main
git branch -d feature/login    # 删除已合并分支
git branch -D feature/login    # 强制删除
git push -u origin feature/login
git push origin --delete feature/login
git branch -m old new          # 重命名
```

合并：

```bash
git switch main
git merge feature/login        # 默认可能 fast-forward
git merge --no-ff feature/login # 强制生成合并提交，保留分支脉络
git merge --squash feature/login # 压缩为单次提交（需再 commit）
```

合并方式对比：

| 方式 | 特点 |
| --- | --- |
| fast-forward | 主线可直接前进时不留 merge commit，历史线性 |
| 3-way merge（--no-ff） | 保留分支合并节点，历史真实但较乱 |
| squash merge | 一个 PR/分支压成一个提交，主线干净，丢失细粒度历史 |
| rebase | 把分支提交逐个“重放”到目标分支上，历史线性 |

### 2.4 冲突解决

冲突产生：两个分支修改了同一文件的同一位置，或一个删除一个修改，或文件模式冲突。

```bash
git merge feature/login
# 输出 CONFLICT (content): Merge conflict in app.py
git status                 # 查看冲突文件（both modified）
# 打开文件，冲突标记：
# <<<<<<< HEAD
# 当前分支内容
# =======
# 合入分支内容
# >>>>>>> feature/login
# 手动编辑为最终正确内容，删除标记
git add app.py
git commit                 # 完成合并提交
# 想放弃合并
git merge --abort
```

```bash
# rebase 冲突
git rebase main
# 解决后
git add <file>
git rebase --continue
# 或跳过该提交
git rebase --skip
# 放弃
git rebase --abort
```

```bash
# 选择某分支版本
git checkout --ours file   # 保留当前分支
git checkout --theirs file # 保留合入分支
git mergetool              # 可视化工具
```

避免冲突：小步提交、频繁同步主干（rebase/merge）、代码模块边界清晰、格式化工具统一、不要多人同时大改同一文件。

### 2.5 rebase 概念与纪律

```bash
git switch feature/login
git rebase main             # 把 feature 的提交重放到 main 最新
# 冲突解决后 continue
git push --force-with-lease origin feature/login  # 仅自己的未合并分支
```

- 作用：保持线性历史、便于 bisect 和 review、减少无意义 merge commit。
- 黄金法则：**不要 rebase 已经共享/被别人基于其工作的公共分支**（重写历史会导致他人分叉）；用 `--force-with-lease` 而不是 `--force`，避免覆盖他人推送。
- 交互式整理提交历史：`git rebase -i HEAD~3`（pick/squash/reword/drop/edit/fixup），提交前整理成逻辑清晰的提交。
- `git cherry-pick <commit>`：把某个提交摘到当前分支，用于热修复跨分支移植。

### 2.6 标签与发布版本

```bash
git tag                          # 列出标签
git tag v1.0.0                   # 轻量标签
git tag -a v1.0.0 -m "release 1.0.0"   # 附注标签（推荐）
git tag -a v1.0.0 <commit> -m "..."    # 给历史提交打标签
git show v1.0.0
git push origin v1.0.0
git push origin --tags
git push origin --delete v1.0.0
# 语义化版本：MAJOR.MINOR.PATCH，如 1.2.3；破坏性变更升 MAJOR，新功能升 MINOR，修复升 PATCH
```

CI 中常以 `git describe --tags --always`、`git rev-parse --short HEAD` 产生版本号或镜像 tag。

### 2.7 远程仓库与拉取策略

```bash
git fetch origin              # 只拉取远程更新，不改工作区
git pull origin main          # fetch + merge
git pull --rebase origin main # fetch + rebase（保持线性）
git push origin main
git push -u origin feature/x
git remote prune origin       # 清理已删除的远程分支引用
git fetch --prune
```

- `fetch` 安全预览：`git log HEAD..origin/main --oneline` 看落后提交；`git diff HEAD...origin/main`。
- `pull` 冲突：resolve → `git add` → `git commit`（merge）或 `git rebase --continue`（rebase）。
- 保护分支：禁止直接 push main/master，必须走 MR/PR + 评审 + CI 通过 + 合并策略（merge/squash/rebase）。

### 2.8 .gitignore

```gitignore
# 依赖与构建产物
node_modules/
dist/
build/
target/
*.class
*.jar
__pycache__/
*.pyc

# 环境与密钥
.env
.env.*
*.pem
*.key
id_rsa*

# 日志与临时文件
*.log
logs/
*.tmp
.DS_Store
.idea/
.vscode/

# 本地配置覆盖
application-local.yml

# 排除反选：忽略所有 conf 但保留 example
*.conf
!example.conf
```

- 已跟踪文件加入 `.gitignore` 不生效，需 `git rm --cached <file>` 后提交。
- 检查为何被忽略：`git check-ignore -v path`。
- 密钥一旦提交，即使后续删除仍在历史中；需立即轮换密钥，并用 `git filter-repo`/BFG 清理历史（影响所有协作者，谨慎）。

### 2.9 MR/PR 流程

1. 从主干拉 feature 分支：`git switch -c feature/xxx main`。
2. 开发、小步提交、`git fetch && git rebase origin/main` 保持最新。
3. push 分支，在 GitLab/GitHub 创建 Merge Request / Pull Request。
4. CI 自动触发 lint/build/test/scan；reviewer 代码评审。
5. 处理评论与冲突；流水线全绿。
6. 合并（需满足分支保护策略、审批数、必过流水线），可 squash 或 merge commit。
7. 合并后删除源分支；主干触发发布流水线。
8. 关联 Issue（`Closes #123`），写清变更说明、测试情况、回滚方案。

---

## 三、GitLab / GitHub / Gitee 概念

| 平台 | 特点 | CI 体系 |
| --- | --- | --- |
| GitLab | 可自建（CE/EE），功能一体：仓库、CI/CD、制品库、容器镜像库、Issue、Wiki、Code Review、安全扫描、K8s 集成 | GitLab CI（`.gitlab-ci.yml` + Runner） |
| GitHub | 全球最大开源社区，Actions 生态丰富，Codespaces、Packages、Dependabot | GitHub Actions（`.github/workflows/*.yml`） |
| Gitee | 国内代码托管，访问快，适合国内团队与合规 | Gitee Go / 自有 Jenkins 对接 webhook |

常见概念：
- **仓库（Repository）**：代码与历史。
- **分支保护（Protected Branch）**：禁止强推/删除，要求 MR、审批、流水线通过。
- **Fork + MR/PR**：外部贡献者或跨团队协作，先 fork 到自己空间再提 PR。
- **Webhook**：仓库事件（push、tag、MR、评论）回调 URL，触发 CI 或部署。
- **Personal Access Token / Deploy Token / SSH Key**：访问与自动化凭据。
- **Issue / Milestone / Board**：需求与任务跟踪。
- **Protected Environment / Secrets**：环境级密钥与审批。
- **Package/Registry**：制品与容器镜像仓库（GitLab Container Registry、GitHub Packages、GHCR）。
- **Runner**：GitLab 执行器；**Actions Runner**：GitHub 自托管执行器。

---

## 四、Jenkins

### 4.1 基础与安装

Jenkins 是基于 Java 的开源自动化服务器，插件生态丰富，常用于 CI/CD。架构：Controller（原 Master）负责调度、UI、配置；Agent/Node 负责执行构建（可容器/VM/物理机/动态 K8s Pod）。支持内建节点与 SSH/Java/JNLP/容器等连接方式。

```bash
# 以 Docker 运行
docker run -d --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /root/.m2:/root/.m2 \
  jenkins/jenkins:lts-jdk17
# 初始密码
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

RHEL 安装（推荐 LTS 2.4xx，JDK17/21）：

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
sudo dnf install -y java-17-openjdk jenkins
sudo systemctl enable --now jenkins
```

生产注意：
- JENKINS_HOME 持久化与备份（`/var/lib/jenkins` 或卷），插件版本固定。
- 反向代理 Nginx + HTTPS，配置 `X-Forwarded-*`，限制外网直接访问。
- 升级前备份、测试插件兼容性；禁用自动升级。
- 权限：矩阵授权策略（Matrix Authorization Strategy）或 Role-based Authorization Strategy，匿名只读或禁登录。
- 推荐插件：Git、Pipeline、GitLab、Docker Pipeline、Kubernetes、Credentials Binding、Blue Ocean、Email Extension、AnsiColor、Timestamper、Role-based Authorization、Configuration as Code (JCasC)、Workspace Cleanup、Build Timeout、SSH Agent、Maven/Node 插件。

### 4.2 节点（Agent）

- 在 Manage Jenkins → Nodes 添加节点，配置远程工作目录、标签（labels）、启动方式（SSH/Inbound Agent/JNLP/WebSocket）。
- 用标签调度：`agent { label 'docker' }`；不同节点装不同工具链；构建隔离与并发。
- 动态节点：Kubernetes plugin 按需创建 Pod agent，用完销毁，适合弹性 CI。
- 节点健康监控、离线原因、磁盘空间；Controller 不跑构建（轻量调度）。

```groovy
pipeline {
    agent { label 'docker && linux' }
    ...
}
```

### 4.3 Pipeline：声明式 vs 脚本式

- **声明式（Declarative）**：`pipeline { ... }` 结构固定，`agent/stages/steps/post/environment/options/triggers/parameters/tools`，易于可视化、语法校验好，推荐新项目使用。
- **脚本式（Scripted）**：`node { stage('...') { ... } }`，本质是 Groovy DSL，灵活、可写复杂逻辑/循环/函数，但结构自由、维护成本高。
- 共同底层：Pipeline 通过 Workflow 插件和 `Jenkinsfile` 实现“流水线即代码”，随代码库版本化。

#### 声明式 Pipeline 示例

```groovy
pipeline {
    agent { label 'docker' }

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    parameters {
        choice(name: 'ENV', choices: ['dev', 'staging', 'prod'], description: '部署环境')
        string(name: 'APP_VERSION', defaultValue: '', description: '版本号，空则用 git sha')
        booleanParam(name: 'DEPLOY', defaultValue: false, description: '是否部署')
    }

    environment {
        REGISTRY = 'registry.example.com'
        IMAGE = 'registry.example.com/app/web'
        VERSION = "${params.APP_VERSION ?: sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()}"
        HARBOR_CRED = credentials('harbor-cred-id')
    }

    triggers {
        cron('H 2 * * *')
        // 配合 GitLab webhook 或 SCM 轮询/多分支自动触发
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Lint & Test') {
            parallel {
                stage('Lint') {
                    steps {
                        sh 'npm ci && npm run lint'
                    }
                }
                stage('Unit Test') {
                    steps {
                        sh 'npm run test:unit -- --coverage'
                    }
                    post {
                        always {
                            junit 'reports/junit.xml'
                            archiveArtifacts artifacts: 'coverage/**', allowEmptyArchive: true
                        }
                    }
                }
            }
        }

        stage('Build Image') {
            steps {
                sh """
                    echo "${HARBOR_CRED_PSW}" | docker login ${REGISTRY} -u "${HARBOR_CRED_USR}" --password-stdin
                    docker build -t ${IMAGE}:${VERSION} --build-arg VERSION=${VERSION} .
                    docker push ${IMAGE}:${VERSION}
                    docker tag ${IMAGE}:${VERSION} ${IMAGE}:latest
                    docker push ${IMAGE}:latest
                """
            }
        }

        stage('Deploy') {
            when { expression { params.DEPLOY } }
            steps {
                script {
                    if (params.ENV == 'prod') {
                        input message: '确认发布到生产？', ok: '发布'
                    }
                    sh "ansible-playbook -i inventory/${params.ENV} deploy.yml -e app_version=${VERSION}"
                }
            }
        }

        stage('Health Check') {
            when { expression { params.DEPLOY } }
            steps {
                sh """
                    for i in \$(seq 1 20); do
                        if curl -fsS http://web.example.com/healthz; then exit 0; fi
                        sleep 3
                    done
                    echo 'health check failed'; exit 1
                """
            }
        }
    }

    post {
        success {
            echo "构建成功: ${env.BUILD_URL}"
        }
        failure {
            echo "构建失败: ${env.BUILD_URL}"
            // 企业微信/钉钉通知
        }
        always {
            sh 'docker logout ${REGISTRY} || true'
            cleanWs()
        }
    }
}
```

#### 脚本式 Pipeline 示例

```groovy
node('docker') {
    def version
    try {
        stage('Checkout') {
            checkout scm
            version = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
        }
        stage('Build') {
            sh "docker build -t app:${version} ."
        }
        stage('Test') {
            sh "docker run --rm app:${version} ./run-tests.sh"
        }
        stage('Deploy') {
            if (env.BRANCH_NAME == 'main') {
                sh "ansible-playbook deploy.yml -e ver=${version}"
            }
        }
    } catch (e) {
        currentBuild.result = 'FAILURE'
        throw e
    } finally {
        cleanWs()
    }
}
```

#### Pipeline 关键语法表

| 关键字 | 作用 |
| --- | --- |
| `agent any / none / { label } / { docker { image ... } } / { kubernetes { yaml ... } }` | 指定执行节点/环境 |
| `stages / stage / steps` | 阶段与步骤 |
| `parallel` | 并行阶段 |
| `matrix` | 矩阵构建（多版本/多平台组合） |
| `when` | 条件执行（branch、tag、expression、environment、changeset、beforeAgent 等） |
| `environment` | 环境变量，`credentials()` 绑定凭据 |
| `options` | 超时、保留数、并发、重试、timestamps、ansiColor |
| `parameters` | 构建参数（string/choice/booleanParam/password/file） |
| `triggers` | cron、pollSCM、upstream |
| `tools` | 自动安装并配置工具（maven/jdk/nodejs/go） |
| `post` | always/success/failure/unstable/changed/aborted/cleanup |
| `script` | 在声明式中执行 Groovy |
| `input` | 人工审批 |
| `retry / timeout / dir / withEnv / withCredentials / lock` | 流程控制步骤 |
| `error / unstable / catchError / warnError` | 结果控制 |
| `build job:` | 触发下游 Job |
| `archiveArtifacts / stash / unstash / junit` | 制品/文件传递/测试报告 |
| `checkout scm` | 检出当前 Pipeline 对应 SCM |

### 4.4 凭据（Credentials）

- 类型：Username with password、SSH Username with private key、Secret text、Secret file、Certificate、GitLab/GitHub token。
- 作用域：全局（System）或文件夹/组织级；限制 Jenkins 权限与凭据可见性。
- 用法：
  ```groovy
  environment {
      HARBOR = credentials('harbor-id')   // 注入 HARBOR_USR、HARBOR_PSW，并生成 HARBOR
  }
  steps {
      withCredentials([usernamePassword(credentialsId: 'harbor-id', usernameVariable: 'U', passwordVariable: 'P'),
                       sshUserPrivateKey(credentialsId: 'deploy-key', keyFileVariable: 'KEY', usernameVariable: 'USER')]) {
          sh 'docker login ... -u $U -p $P'
      }
  }
  ```
- 安全：不要 echo 密码；`set +x`；不要在参数中传密码；凭据 ID 语义化；定期轮换；限制 Jenkins 脚本控制台访问（Groovy 可读所有凭据）。

### 4.5 触发方式

| 方式 | 说明 |
| --- | --- |
| 手动 | “Build with Parameters”/`input` 审批 |
| SCM 轮询 | `pollSCM('H/5 * * * *')` 或 SCM 配置轮询，查看提交变化，延迟高、对仓库有压力 |
| Webhook | GitLab/GitHub push 事件回调 Jenkins（推荐），需网络可达与 token 校验；GitLab 插件 + GitLab 中配置 webhook；GitHub 用 GitHub 插件或 Generic Webhook Trigger |
| 定时 | `triggers { cron('H 2 * * *') }`，H 表示 hash 分散负载 |
| 上游触发 | `upstream` 或 `build job` 下游 |
| 多分支流水线 | Multibranch Pipeline 自动发现分支/PR，为每个分支生成 Job，配合 Jenkinsfile；可对接 GitHub/GitLab Branch Source，支持 PR 构建 |
| 标签/版本发布 | tag 事件触发发布流水线 |
| 远程 API | `curl -X POST http://jenkins/job/xxx/buildWithParameters?token=...` |

Webhook 示例（GitLab → Jenkins）：

```bash
curl -X POST "http://jenkins.example.com/generic-webhook-trigger/invoke?token=xxx" \
  -H 'Content-Type: application/json' \
  -d '{"ref":"refs/heads/main","after":"abc123"}'
```

Jenkins 中 Pipeline 读取参数：`params.REF`、`params.AFTER`，或直接从环境变量 `GIT_BRANCH`、`GIT_COMMIT` 获取。

### 4.6 多分支流水线要点

- 在 Jenkins 创建 Multibranch Pipeline → 配置 Branch Sources（GitLab/GitHub/Git）→ 配置 Jenkinsfile 路径。
- 自动发现分支与新 PR，PR 合并/分支删除后自动清理。
- 用 `when { branch 'main' }`、`when { changeRequest() }` 区分部署与验证；PR 只跑测试不部署生产。
- 结合 `GitLab` 插件可将构建状态回写 MR（Pipeline status）。
- 大团队注意 Jenkinsfile 复用：Shared Library（`@Library('my-shared-lib') _`），把通用构建/部署逻辑抽成 vars/steps 放共享库；或使用 Pipeline Template。

### 4.7 Jenkins 常见排错

| 现象 | 排查 |
| --- | --- |
| 构建卡在 `Waiting for next available executor` | 节点离线/标签不匹配/并发槽位被占；看节点状态与标签，`agent { label }` 是否有人匹配 |
| Agent 离线 | SSH 连接失败/Java 版本/磁盘满/内存不足；看节点日志 `java -jar agent.jar` |
| 端口 50000 不通 | 防火墙/云安全组，或切 WebSocket 模式 |
| 凭据取不到 | 凭据 ID 错、作用域限制、插件未装；`withCredentials` 变量名 |
| `sh: docker: command not found` | 节点未装 Docker 或 PATH 不同；Jenkins 用户未加 docker 组 |
| 权限拒绝 docker.sock | Jenkins 用户不在 docker 组，或容器内跑需映射 socket 并注意安全 |
| Pipeline 语法报错 | 用 `Declarative: Validation`、`Jenkinsfile` 语法检查；`--` 转义 `$` 问题 |
| 脚本中 `$` 被 Groovy 转义 | 双引号字符串用 `\$` 或改单引号/三引号；命令放 sh 脚本文件 |
| 构建成功但部署失败未标红 | 检查 `set -e`/`set -o pipefail`，`sh` 默认遇错即退出；但管道/循环吞错；用 `catchError` 显式 |
| 磁盘满 | 清理旧构建 `buildDiscarder`、`cleanWs`、镜像/workspace 清理、制品归档策略 |
| 插件升级后坏 | 回滚 `jenkins.war`/插件版本，升级前备份 JENKINS_HOME |
| 构建日志太大 | 关闭 `sh` 命令回显敏感输出、减少详细日志、日志轮转 |
| Git clone 失败 | 凭据/SSH host key/网络/仓库权限；`ssh-agent`/`checkout scm` 配置 |
| 构建超时 | 加 `timeout`、优化测试、并行、拆分阶段 |
| 并发构建冲突 | `disableConcurrentBuilds()`、`lock` 资源锁、独立 workspace |
| `input` 审批无人点卡住 | 设置超时 `timeout`，明确审批人/通知 |
| 节点磁盘/内存打满 | 清理 `/tmp`、workspace、Docker 镜像，限制并发与资源 |

---

## 五、GitLab CI

### 5.1 核心概念

- **`.gitlab-ci.yml`**：流水线定义，放在仓库根。
- **Pipeline**：一次流水线运行，由 stage 与 job 组成。
- **Stage**：阶段，按顺序执行；同一 stage 的 job 默认并行。
- **Job**：具体任务，运行在 Runner 上。
- **Runner**：执行器（Shell、Docker、Kubernetes、SSH），分 Shared/Specific/Group Runner，需注册并配置 tag。
- **Artifacts**：job 产物，传给后续 job 或供下载，可设过期时间。
- **Cache**：跨 job/流水线缓存依赖（node_modules、m2、pip），key 按分支/锁文件。
- **Variables**：CI/CD 变量，项目/组/实例级、受保护/屏蔽；预定义变量（`CI_COMMIT_SHA`、`CI_COMMIT_REF_NAME`、`CI_PROJECT_DIR`、`CI_PIPELINE_ID`、`CI_JOB_TOKEN`、`CI_REGISTRY_*`）。
- **Environment**：部署环境记录（dev/staging/production），支持审批与回滚。
- **Rules / only / except**：控制 job 何时执行（`rules` 新写法，`only/except` 已不推荐）。
- **Services**：job 运行期间启动的辅助容器（MySQL、Redis、Docker-in-Docker）。
- **Includes**：拆分复用 CI 模板（local/remote/template/project）。
- **Needs**：DAG 依赖，打破 stage 顺序提前执行。
- **Parallel / Matrix**：并行拆分测试。

### 5.2 `.gitlab-ci.yml` 示例

```yaml
stages:
  - lint
  - test
  - build
  - deploy
  - verify

variables:
  DOCKER_DRIVER: overlay2
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"
  IMAGE_REPO: "$CI_REGISTRY_IMAGE"

default:
  image: node:20-alpine
  interruptible: true
  retry:
    max: 2
    when: [runner_system_failure, stuck_or_timeout_failure]

# 缓存依赖
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/

workflow:
  rules:
    - if: $CI_COMMIT_BRANCH
    - if: $CI_COMMIT_TAG
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

lint:
  stage: lint
  script:
    - npm ci
    - npm run lint
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"

test:
  stage: test
  script:
    - npm ci
    - npm run test:unit -- --coverage
  artifacts:
    when: always
    reports:
      junit: reports/junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
    paths:
      - coverage/
    expire_in: 7 days

build_image:
  stage: build
  image: docker:27
  services:
    - docker:27-dind
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_TAG
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker build -t "$IMAGE_REPO:$IMAGE_TAG" --build-arg VERSION="$CI_COMMIT_SHA" .
    - docker push "$IMAGE_REPO:$IMAGE_TAG"
    - |
      if [ -n "$CI_COMMIT_TAG" ]; then
        docker tag "$IMAGE_REPO:$IMAGE_TAG" "$IMAGE_REPO:$CI_COMMIT_TAG"
        docker push "$IMAGE_REPO:$CI_COMMIT_TAG"
      fi

deploy_staging:
  stage: deploy
  image: alpine:3.20
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  script:
    - apk add --no-cache ansible openssh-client
    - ansible-playbook -i inventory/staging deploy.yml -e app_version="$IMAGE_TAG"
  needs: [build_image]

deploy_prod:
  stage: deploy
  image: alpine:3.20
  environment:
    name: production
    url: https://www.example.com
  rules:
    - if: $CI_COMMIT_TAG
      when: manual
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
  script:
    - ansible-playbook -i inventory/prod deploy.yml -e app_version="$IMAGE_TAG"
  needs: [build_image]

health_check:
  stage: verify
  image: curlimages/curl:8.10.1
  rules:
    - if: $CI_COMMIT_TAG
  script:
    - |
      for i in $(seq 1 20); do
        curl -fsS https://www.example.com/healthz && exit 0
        sleep 3
      done
      exit 1
```

### 5.3 Runner 配置与注册

```bash
# 安装 gitlab-runner
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh | sudo bash
sudo dnf install -y gitlab-runner

# 注册（交互）
sudo gitlab-runner register \
  --url https://gitlab.example.com \
  --token glrt-xxxxxxxx \
  --executor docker \
  --docker-image alpine:latest \
  --description "docker-runner" \
  --tag-list "docker,linux"

# 非交互配置文件 /etc/gitlab-runner/config.toml
```

`/etc/gitlab-runner/config.toml`：

```toml
concurrent = 4
check_interval = 3

[[runners]]
  name = "docker-runner"
  url = "https://gitlab.example.com"
  token = "glrt-xxxx"
  executor = "docker"
  [runners.docker]
    image = "alpine:latest"
    privileged = false
    volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
    network_mode = "host"
    pull_policy = ["if-not-present"]
  [runners.cache]
    Type = "s3"
    Shared = true
    [runners.cache.s3]
      ServerAddress = "s3.example.com"
      BucketName = "gitlab-runner-cache"
      AccessKey = "xxx"
      SecretKey = "xxx"
```

- Executor 类型：`shell`（直接跑在宿主机，需隔离与清理）、`docker`（每个 job 容器，推荐）、`docker-windows`、`kubernetes`（Pod 执行）、`ssh`。
- Docker executor 常用：`privileged = true` 用于 dind（有安全风险，优选 Kaniko/BuildKit rootless 或挂载宿主 docker.sock 也要评估）；`pull_policy`；`volumes` 缓存。
- Tag：job 中 `tags: [docker]` 匹配 Runner 标签，不匹配则 job 一直 pending。
- 受保护 Runner/变量：限制只在保护分支可用。

### 5.4 GitLab CI 常见关键字与进阶

```yaml
# rules 组合
rules:
  - if: '$CI_COMMIT_BRANCH == "main"'
    changes:
      - src/**
    when: on_success
  - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    when: always
  - when: never

# 手动与审批
when: manual
allow_failure: false
# 生产环境审批由 Environment 的 deployment approvals 或受保护环境控制

# needs 形成 DAG
job_b:
  needs: [job_a]
  needs:
    - job: job_a
      artifacts: true

# parallel / matrix
test:
  parallel: 4
  script: ["./run-tests.sh --shard $CI_NODE_INDEX/$CI_NODE_TOTAL"]

test_matrix:
  parallel:
    matrix:
      NODE: ["18", "20"]
      OS: ["alpine", "debian"]
  image: "node:${NODE}-${OS}"
  script: ["npm test"]

# include 复用模板
include:
  - local: .gitlab/ci/build.yml
  - project: 'ops/ci-templates'
    ref: main
    file: '/templates/deploy.yml'
  - template: Security/SAST.gitlab-ci.yml

# services
test_db:
  services:
    - name: mysql:8.0
      alias: mysql
      variables:
        MYSQL_ROOT_PASSWORD: root
        MYSQL_DATABASE: test
  variables:
    MYSQL_HOST: mysql
```

其他常用关键字：`before_script` / `after_script`、`script`、`image`、`services`、`stage`、`tags`、`artifacts`、`cache`、`dependencies`、`needs`、`environment`（`action: stop` 停环境）、`resource_group`（互斥部署，防止并发发布）、`timeout`、`interruptible`、`retry`、`coverage`、`pages`、`release`、`secrets`、`id_tokens`（OIDC）、`trigger`（多项目流水线）、`rules`、`only/except`。

### 5.5 GitLab CI 排错

| 现象 | 排查 |
| --- | --- |
| job 一直 pending | 无匹配 tag 的 Runner、Runner 离线、并发满载、受保护分支但无 protected runner；看 Runner 页面与 job 提示 |
| `no runner can handle this job` | tags 不匹配或 Runner 未注册到项目/组 |
| Runner 连不上 GitLab | 网络/代理/证书/token 失效；`gitlab-runner verify`、看 `/var/log/gitlab-runner` |
| clone 失败 443/timeout | 网络、DNS、证书；Runner 网络与 GitLab 地址可达 |
| `docker: command not found` | job 镜像无 docker，用 docker:cli 镜像或 shell executor；dind 需 service + 变量 `DOCKER_HOST=tcp://docker:2375` |
| dind 报证书/权限错误 | 使用 `docker:27-dind`、`privileged=true`、配置 TLS 或 `DOCKER_TLS_CERTDIR=""` |
| `Cannot connect to the Docker daemon` | service 未启动/别名错/需 `DOCKER_HOST` |
| 缓存不生效 | cache key、paths 错；不同 Runner 无共享 cache（需 S3/分布式缓存）；cache 不保证命中，应可回退 |
| artifacts 缺失 | 路径相对 `$CI_PROJECT_DIR`；`when` 未设置 always；过期清理；needs 未声明 artifacts |
| `rules` 不生效或被跳过 | 规则匹配顺序与优先级；Merge Request pipeline 与 branch pipeline 二选一（workflow rules）；变量值为空；使用 `rules:if` 语法引号 |
| 变量未生效 | 变量作用域/受保护变量在非保护分支不可用；变量名大小写；`$VAR` 需在 shell 展开；变量含 `$` 转义 |
| 受保护变量为空 | job 在非保护分支/标签；Runner 未设置 protected；变量标记 protected |
| 部署并发冲突 | `resource_group` 互斥；`interruptible`；环境锁 |
| 手动 job 无法点 | 权限不足、非受保护环境、规则未命中；环境审批配置 |
| 流水线重复触发两次 | push 与 MR 同时触发；用 workflow rules 排除分支 pipeline 或使用 `CI_OPEN_MERGE_REQUESTS` 判断 |
| 超时 | 增加 `timeout`、拆分 job、缓存依赖、使用 needs 并行 |
| 磁盘满 | 清理 Runner 上 Docker 镜像/卷、`docker system prune`、限制 cache |
| 中文乱码 | 镜像 locale 安装 `C.UTF-8`/`LANG`，或安装字体 |

---

## 六、典型运维发布流水线

### 6.1 端到端流程

```
[Git push / MR] 
   │ webhook
   ▼
CI 触发 → 拉代码 → 依赖安装/缓存 → 静态检查/单测 → 构建
   → 构建镜像（多阶段）→ 漏洞扫描（Trivy）→ 推送私有仓库（带唯一 tag：git sha + 版本）
   → 部署测试环境（Ansible / K8s / docker compose）→ 自动化测试 / 冒烟
   → 人工审批（生产）
   → 生产部署（滚动/蓝绿/金丝雀）
   → 健康检查（探针、接口、关键业务）→ 观察监控指标
   → 成功：记录发布版本、通知；失败：自动/手动回滚到上一个稳定版本
```

### 6.2 关键设计点

- **版本标识**：镜像 tag 使用 `git sha`（不可变），同时打语义化版本 tag 用于发布；禁止用 `latest` 部署生产。
- **制品唯一**：测试/预发/生产用同一个镜像 digest，不在各环境重新构建。
- **配置与镜像分离**：环境差异通过环境变量/ConfigMap/配置中心注入，不打进镜像。
- **构建缓存**：BuildKit 缓存、CI cache、Registry 缓存镜像 `--cache-from`。
- **镜像扫描门禁**：Trivy/Grype 扫 OS 与依赖漏洞，高危阻断；生成 SBOM。
- **凭据安全**：CI 变量 masked/protected、Harbor robot 账号只读/写分离、部署用 SSH 密钥或 Ansible vault、K8s 用 ServiceAccount/RBAC。
- **部署幂等**：Ansible playbook 幂等；K8s `kubectl apply` / Helm `upgrade --install`；失败重跑安全。
- **健康检查**：启动探针 + 就绪探针 + 存活探针；发布后接口/业务冒烟；等待最小就绪时间。
- **回滚方案**：保留上一个稳定版本镜像；一键回滚脚本/流水线（`kubectl rollout undo`、Ansible 指定旧版本、切蓝绿流量、Helm rollback）；数据库变更需兼容回滚（先加列后用、expand-contract）。
- **审批与权限**：生产发布人工确认；审批人/发布窗口；受保护环境。
- **可观测**：发布事件标注到监控（Grafana annotation）、发布记录、错误率/延迟/资源指标对比、日志。
- **通知**：企业微信/钉钉/飞书/邮件通知构建与发布结果。
- **数据库变更**：独立迁移流水线，使用 Flyway/Liquibase/Alembic，向前兼容，备份先行；禁止与应用不可逆耦合。

### 6.3 完整 GitLab CI + Docker + Ansible 部署示例

```yaml
stages: [test, build, deploy_dev, deploy_prod, rollback]

variables:
  APP: web
  REGISTRY: registry.example.com
  IMAGE: $REGISTRY/ops/$APP
  TAG: $CI_COMMIT_SHORT_SHA
  ANSIBLE_HOST_KEY_CHECKING: "False"

test:
  stage: test
  image: node:20-alpine
  cache:
    key: { files: [package-lock.json] }
    paths: [node_modules/]
  script:
    - npm ci
    - npm run lint
    - npm test
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH

build:
  stage: build
  image: docker:27
  services: [docker:27-dind]
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin $REGISTRY
    - docker build --cache-from $IMAGE:latest -t $IMAGE:$TAG -t $IMAGE:latest .
    - docker push $IMAGE:$TAG
    - docker push $IMAGE:latest
  artifacts:
    reports:
      dotenv: build.env

deploy_dev:
  stage: deploy_dev
  image: alpine:3.20
  environment:
    name: dev
    url: https://dev.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  before_script:
    - apk add --no-cache ansible openssh-client
    - eval $(ssh-agent -s)
    - echo "$DEPLOY_SSH_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && ssh-keyscan -H 10.0.0.10 >> ~/.ssh/known_hosts
  script:
    - ansible-playbook -i ansible/inventory/dev ansible/deploy.yml -e "app_image=$IMAGE:$TAG"
  needs: [build]

deploy_prod:
  stage: deploy_prod
  image: alpine:3.20
  environment:
    name: production
    url: https://www.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
  resource_group: production
  before_script:
    - apk add --no-cache ansible openssh-client
    - eval $(ssh-agent -s)
    - echo "$DEPLOY_SSH_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && ssh-keyscan -H 10.0.0.20 >> ~/.ssh/known_hosts
  script:
    - ansible-playbook -i ansible/inventory/prod ansible/deploy.yml -e "app_image=$IMAGE:$TAG"
    - |
      for i in $(seq 1 30); do
        if curl -fsS https://www.example.com/healthz; then exit 0; fi
        sleep 5
      done
      echo "健康检查失败，触发回滚"
      ansible-playbook -i ansible/inventory/prod ansible/rollback.yml -e "app_image=$IMAGE:$PREV_TAG"
      exit 1
  needs: [deploy_dev]
```

对应的 Ansible 部署 playbook（蓝绿/滚动思路）：

```yaml
---
- name: 滚动发布 web
  hosts: web
  become: true
  serial: 1
  max_fail_percentage: 0
  vars:
    health_url: "http://127.0.0.1:8080/health"
  tasks:
    - name: 预检查镜像存在
      ansible.builtin.command: "docker image inspect {{ app_image }}"
      register: img
      changed_when: false
      failed_when: false

    - name: 拉取镜像
      ansible.builtin.command: "docker pull {{ app_image }}"
      when: img.rc != 0
      changed_when: true

    - name: 记录当前版本（用于回滚）
      ansible.builtin.shell: docker inspect -f '{{ '{{' }}.Config.Image{{ '}}' }}' web || true
      register: current_image
      changed_when: false

    - name: 启动新容器（先不替换旧容器则用蓝绿端口，这里演示滚动）
      ansible.builtin.shell: |
        docker rm -f web || true
        docker run -d --name web --restart=always -p 8080:8080 \
          -e TZ=Asia/Shanghai {{ app_image }}
      changed_when: true

    - name: 健康检查
      ansible.builtin.uri:
        url: "{{ health_url }}"
        status_code: 200
      register: hc
      retries: 20
      delay: 3
      until: hc.status == 200
      when: false

    - name: 健康检查（command 重试方式）
      ansible.builtin.command: "curl -fsS {{ health_url }}"
      register: hc2
      retries: 20
      delay: 3
      until: hc2.rc == 0

    - name: 回滚
      ansible.builtin.shell: |
        docker rm -f web || true
        docker run -d --name web --restart=always -p 8080:8080 -e TZ=Asia/Shanghai {{ current_image.stdout }}
      when: hc2.rc != 0
```

（注：`until` 失败会直接标失败，生产中通常用 `block/rescue` 包裹，或 `failed_when: false` 自行判定后再决定回滚。）

### 6.4 制品与版本管理

- **制品类型**：Jar/War、二进制、npm 包、Python wheel、Docker 镜像、Helm Chart、deb/rpm、配置文件包。
- **制品库**：Nexus/Artifactory（通用 + Maven/npm/PyPI/Docker）、Harbor（镜像）、GitLab Package Registry、GitHub Packages、S3/MinIO（大文件）。
- **版本命名**：语义化版本 `MAJOR.MINOR.PATCH` + 构建号/ git sha；镜像 tag `v1.2.3`、`1.2.3-<sha>`，`latest` 仅用于开发环境；保留策略（如保留最近 10 个版本 + 所有正式版本，定期清理）。
- **不可变**：禁止覆盖已发布版本；镜像启用不可变 tag 或使用 digest 部署；制品签名（cosign、GPG）与 SBOM（Syft）便于审计与漏洞追溯。
- **制品晋级**：dev → test → staging → prod 使用同一制品晋级（promotion），不重复构建；环境间只改配置。
- **元数据**：记录构建来源（commit、分支、构建号、触发人）、构建时间、依赖清单，便于回溯。

### 6.5 蓝绿 / 金丝雀 / 滚动发布

| 策略 | 原理 | 优点 | 缺点 | 适用 |
| --- | --- | --- | --- | --- |
| 滚动发布（Rolling） | 分批替换旧实例，每批健康检查通过再继续（K8s Deployment 默认） | 资源占用小、实现简单 | 新旧版本共存、回滚需再滚动、数据库兼容要求高 | 大多数无状态服务 |
| 蓝绿发布（Blue-Green） | 维护两套环境：蓝（旧）与绿（新）；新版本全部部署在绿并验证，流量一次性切到绿；蓝保留用于秒级回滚 | 切换快、回滚快、风险可控 | 需要双倍资源、数据库与有状态服务复杂、切换瞬间可能丢连接 | 关键服务、资源充足、要求低停机 |
| 金丝雀发布（Canary） | 先把少量流量（1%/5%）引到新版本，观察指标（错误率、延迟、业务）逐步扩大到 100% | 风险最小、基于真实流量验证 | 需要流量治理（网关/LB/Service Mesh）与完善监控、发布周期长 | 高风险改动、核心链路、有灰度能力 |
| 灰度/暗发布 | 按用户标签/地域/请求特征定向放量；影子流量比对 | 精细控制 | 实现复杂 | 大厂/ToC |
| 回滚 | 切回旧版本（蓝绿切蓝、滚动/K8s `rollout undo`、金丝雀流量归零） | — | 需版本兼容与制品保留 | 所有发布必备 |

K8s 中实现要点：

```yaml
# 滚动发布
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0
  minReadySeconds: 10
  progressDeadlineSeconds: 300

# 蓝绿/金丝雀常用 Service selector / Ingress 权重 / Argo Rollouts / Flagger
```

面试回答要点：滚动是“逐步替换”，蓝绿是“两套环境一次性切换”，金丝雀是“按流量比例逐步验证”。选择依据：资源成本、流量治理能力、监控成熟度、回滚要求、应用有状态与否。数据库/消息队列兼容性是所有策略的前提，变更需向前/向后兼容（先扩后缩）。

---

## 七、Ansible 与 CI/CD 结合

### 7.1 常见结合模式

1. **CI 构建 → CD 用 Ansible 部署**：GitLab CI/Jenkins 构建并推送镜像，调用 `ansible-playbook` 完成目标机拉镜像、滚动重启、健康检查；适合 VM/裸机 + 容器混合场景。
2. **Ansible 做环境准备**：在流水线中先初始化服务器、安装 Docker、配置用户/密钥/监控 agent。
3. **Ansible 做配置管理**：部署 Nginx、systemd 服务、配置文件模板；配合 `serial` 滚动。
4. **动态 Inventory**：流水线按环境从 CMDB/云 API 获取主机清单，或传 `-l` 限制目标。
5. **Ansible Tower/AWX**：将 playbook 封装为 API 任务，CI 通过 API 触发，统一凭据与日志审计。
6. **K8s 场景**：Ansible 负责集群节点初始化（kubeadm）、基础组件；应用发布用 `kubectl/helm`，也可用 `kubernetes.core.k8s` 模块。
7. **GitOps**：Argo CD/Flux 监听 Git 仓库中的 K8s manifest，实现声明式持续部署；CI 只负责构建镜像并更新 manifest 仓库。

### 7.2 CI 中运行 Ansible 的实践

```yaml
deploy:
  image: alpine:3.20
  before_script:
    - apk add --no-cache ansible openssh-client
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
    - ssh-keyscan -H "$TARGET_HOST" >> ~/.ssh/known_hosts
  script:
    - ansible-playbook -i inventory/prod site.yml -e app_version="$CI_COMMIT_SHORT_SHA" --check --diff
    - ansible-playbook -i inventory/prod site.yml -e app_version="$CI_COMMIT_SHORT_SHA"
```

要点：
- CI 环境最好用固定镜像（含 ansible + 依赖 collection + ssh），避免每次安装耗时/版本漂移。
- SSH 密钥放 CI Secret，`ssh-agent` 加载，known_hosts 用 `ssh-keyscan`（验证指纹更安全）或配置。
- `ansible.cfg` 中 `host_key_checking=False` 仅内网可接受，注意安全。
- 生产发布人工门禁、`serial` 滚动、`--check --diff` 预演、健康检查/回滚。
- Vault 密码通过 CI 变量传入（masked），或用 CI 的 secret 文件、外部 Vault 动态获取。
- 输出敏感任务 `no_log: true`；控制 CI 日志长度。
- 部署失败退出码非 0 让流水线失败；注意 shell 管道退出码（`set -o pipefail`）。
- Ansible 版本、collection 版本在 requirements 中锁定，CI 缓存/vendoring。

### 7.3 结合中的常见问题

- CI Runner 无权限访问目标机：私钥格式（CRLF 去除）、权限 600、安全组/防火墙、跳板机 `ProxyCommand`。
- 部署任务并发：`resource_group` / Jenkins `lock` / Ansible `serial` 防止同时发布。
- 凭据泄露：重定向日志打印、`set -x`、`ansible-playbook -vvv` 输出 secrets；加 `no_log`，审核脚本。
- 制品版本不一致：镜像 tag 用 commit sha，playbook 中明确 `-e app_version`，避免 `latest`。
- 回滚不彻底：先备份当前版本，声明式回滚 playbook 或 `kubectl rollout undo`。
- 长时间执行超时：Ansible 任务加 `async`、CI job 设置合理超时、拆分阶段。
- 幂等性差导致重跑失败：部署 play 必须可重复执行；数据库迁移加版本检查。

---

## 八、常见流水线排错方法论

### 8.1 系统化排查步骤

1. **定位失败阶段**：看流水线阶段状态与失败 job 日志（完整日志、退出码、出错命令）。
2. **看触发与变量**：是否触发了预期分支/标签？变量（CI_COMMIT_SHA、环境变量、secret）是否为空或作用域不对？
3. **看依赖与缓存**：依赖安装失败（私有源/网络/证书/锁文件）、缓存污染（key 未随 lock 变化）。
4. **看权限与凭据**：Registry 登录、Git 拉取、SSH 部署、K8s kubeconfig、云 API 权限；token 过期、protected 变量限制。
5. **看资源与并发**：Runner 磁盘/内存/并发排队、Docker 空间、锁/资源组、超时。
6. **本地复现**：使用相同镜像/命令本地执行；`docker run --rm -it image sh`；最小化变量排查。
7. **检查变更**：最近是否改了 CI 配置、基础镜像、依赖版本、Runner 配置、网络/证书。
8. **回归与通知**：修复后重跑；补充检查与告警；记录根因。

### 8.2 高频问题速查

| 现象 | 常见原因 | 解决 |
| --- | --- | --- |
| 流水线未触发 | webhook 未配/失败、分支规则不匹配、仓库无 CI 文件、Runner 无匹配 | 看 webhook 投递日志、workflow/rules、Runner tags |
| 拉代码失败 | 凭据/权限/网络/证书/仓库地址 | 更新 token/SSH key、配置 CA、检查代理 |
| 依赖装不上 | 私有源认证、网络不通、锁文件与版本冲突、缓存损坏 | 校验 registry、清缓存重试、固定版本、代理 |
| 构建镜像慢/缓存失效 | 未用 BuildKit cache、COPY 顺序导致层失效、每次 `--no-cache` | 优化 Dockerfile 层、`--cache-from`、CI 缓存 |
| 推送镜像 401/403 | 凭据过期、仓库名/项目权限、token 类型不对 | 重新登录、robot 账号权限、项目路径 |
| 部署后 502/健康检查失败 | 镜像坏、端口/配置错、依赖未就绪、启动慢、探针参数 | 看容器日志、`docker inspect`、调 `start_period`、回滚 |
| 发布后部分实例异常 | 滚动批次/节点问题、配置未同步、连接池 | 排查单节点、`serial` 控制、配置统一 |
| 权限不足 applied | K8s RBAC/ServiceAccount、文件权限、SELinux | 检查角色绑定、权限、标签 |
| 磁盘满 | Runner 镜像/容器/日志、制品/缓存、workspace 未清理 | `docker system prune`、清理 artifacts/builds、buildDiscarder、独立大盘 |
| 内存 OOM | 构建/测试占用大、Runner 并发过高 | 降并发、限制内存、用更大节点、优化构建 |
| 偶发超时/flaky | 网络抖动、测试不稳定、Runner 资源竞争 | 重试、拆 job、超时设置、固定并发、隔离 |
| 发布后回滚不生效 | 回滚脚本错、旧制品被删、配置/数据库不兼容 | 验证回滚演练、保留制品、兼容变更 |
| 敏感信息出现在日志 | 打印变量/命令回显/`set -x` | mask 变量、`no_log`、关闭调试、轮换密钥 |
| 审批卡住 | 手动 job/环境审批无人处理 | 通知审批人、设置超时与替代流程 |
| 流水线结果与预期不符 | 脚本吞错（管道/循环）、`|| true`、子 shell | `set -euo pipefail`、显式退出码、检查步骤输出 |

### 8.3 发布事故处理流程（面试加分）

1. **止血**：优先回滚/切流/降级/扩容，先恢复业务再定位。
2. **确认范围**：哪些实例/用户/接口受影响，监控指标（错误率、5xx、延迟、日志）。
3. **保留现场**：保存日志、镜像版本、配置、监控快照。
4. **定位根因**：对比变更（代码/配置/基础设施/依赖/流量），逐步二分。
5. **修复验证**：回滚或修复后重新发布，验证冒烟与监控。
6. **复盘**：时间线、根因、影响、改进项（检查项、监控、自动化、流程），无指责文化，跟踪闭环。
7. **预防**：增加发布前检查/灰度/自动回滚/健康检查/告警阈值，更新 Runbook。

---

## 九、高频面试题与答案

**Q1：DevOps 是什么？和 CI/CD 什么关系？**  
DevOps 是文化+实践+工具，打破开发与运维壁垒，实现快速可靠交付；CI/CD 是 DevOps 的核心工程实践之一，通过自动化流水线实现频繁集成、测试、交付与部署。还有 IaC、监控、SRE 等实践配合。度量用 DORA 指标。

**Q2：CI、持续交付、持续部署区别？**  
CI 是频繁合并代码并自动构建测试；持续交付是流水线自动到生产可发布状态，但生产发布需人工批准；持续部署是测试通过后自动上线生产。核心差别在最后一步是否人工审批。

**Q3：Git 工作区、暂存区、仓库区别？常见撤销操作？**  
工作区是当前文件；暂存区是下一次提交的索引；仓库是 `.git` 历史。撤销：`git restore <file>` 丢弃工作区修改；`git restore --staged` 取消暂存；`git reset --soft/--mixed/--hard HEAD~1` 回退提交；已推送用 `git revert` 安全撤销。

**Q4：merge 和 rebase 区别？什么时候用？**  
merge 保留分叉历史并生成合并提交；rebase 把提交重放到目标分支之上，历史线性。个人 feature 分支同步主干用 rebase 保持整洁；公共分支不要 rebase；合并到主干可用 merge --no-ff 或 squash。rebase 冲突需 `--continue`，force push 只能对个人分支并用 `--force-with-lease`。

**Q5：如何解决 Git 冲突？**  
`git status` 找冲突文件，编辑去掉 `<<<<<<< ======= >>>>>>>` 标记并保留正确内容，`git add` 后 `git commit`（merge）或 `git rebase --continue`；可 `--abort` 放弃；用 `--ours/--theirs` 或 mergetool 辅助；预防靠小步提交与频繁同步。

**Q6：Git 如何找回误删提交/分支？**  
`git reflog` 查看 HEAD 移动历史，`git reset --hard <sha>` 或 `git cherry-pick <sha>` 恢复；已删除分支也可从 reflog 或 `git fsck --lost-found` 找回。已 push 的用远端引用/恢复 PR。

**Q7：Jenkins 声明式与脚本式 Pipeline 区别？**  
声明式用 `pipeline {}` 固定结构，可读性好、语法校验与可视化强，推荐；脚本式基于 Groovy `node/stage`，灵活可写复杂逻辑，但维护难度大。二者都能用 Jenkinsfile 版本化，共享库复用。

**Q8：Jenkins 如何触发构建？**  
手动、定时 cron、SCM 轮询、Webhook（GitLab/GitHub push/MR）、上游任务、多分支流水线自动发现、远程 API、参数化构建。生产推荐 webhook 实时触发，PR 构建做校验，tag 触发发布。

**Q9：Jenkins 凭据如何管理？**  
使用 Credentials 插件存储用户名密码/SSH key/secret text/file，`withCredentials` 或 `credentials()` 注入，作用域限定，任务 `no_log`，权限最小化，定期轮换，禁止在脚本/日志明文输出；更高级用 HashiCorp Vault 插件动态获取。

**Q10：GitLab CI 中 Runner、Stage、Job、Artifact、Cache 关系？**  
Pipeline 包含按顺序执行的 stages，每个 stage 有若干并行 job，job 由匹配 tags 的 Runner 执行。Artifacts 是 job 产物上传给后续 job/用户下载，可设过期；Cache 是依赖缓存加速，不保证存在，不能当制品传递。Job 失败默认阻塞后续 stage（除非 `allow_failure`/`when` 调整）。

**Q11：artifacts 和 cache 区别？**  
artifacts 用于流水线内传递构建结果（如 jar、dist）和保留报告，支持依赖关系和过期策略，可被 needs 下载；cache 用于保存依赖目录（node_modules、m2）加速后续 job，key 控制复用，存放位置由 Runner 配置（本地/S3），可能未命中或污染，需可重建。

**Q12：如何设计一个生产发布流水线？**  
拉代码 → 检查/单测 → 构建镜像（唯一版本 tag）→ 扫描 → 推送仓库 → 部署测试/预发并冒烟 → 人工审批 → 生产滚动/蓝绿/金丝雀 → 健康检查与监控观察 → 失败自动回滚。要求同一制品晋级、幂等、凭据安全、有回滚、有通知与审计。

**Q13：蓝绿、金丝雀、滚动发布区别与适用场景？**  
滚动分批替换旧实例，资源省、简单，适合多数服务；蓝绿两套环境一次性切流量，切换与回滚快但资源翻倍；金丝雀按小比例流量验证再放量，风险最低但依赖流量治理与监控。选择看资源、监控、流量能力、回滚要求。数据库需兼容新旧版本。

**Q14：如何实现回滚？**  
保留上一个稳定版本制品；镜像不可变 tag/digest；K8s `kubectl rollout undo` 或 `helm rollback`；蓝绿切回旧环境；Ansible 回滚 playbook 指定旧版本；金丝雀把流量切回旧版本。发布流水线健康检查失败自动触发回滚；数据库迁移需向前兼容并先备份。

**Q15：什么是制品管理？为什么不能在每环境重新构建？**  
制品是构建产物（镜像/jar/包），集中存储在制品库并版本化、不可变、可追溯、可保留清理。每环境重新构建会引入依赖/工具链差异，无法保证测试通过的版本就是生产版本；正确做法是一次构建、制品晋级、各环境只注入配置。

**Q16：如何保证流水线安全？**  
最小权限 token/凭据、platform secret 管理并 masked/protected、不在日志输出密钥、隔离 Runner（不共享宿主机 docker.sock）、镜像扫描与签名、依赖锁定/供应链安全、分支保护与代码评审、审计流水线与发布记录、生产人工审批、受保护环境。

**Q17：流水线很慢怎么优化？**  
并行 job（同一 stage、parallel/matrix）、缓存依赖、Docker 层缓存/BuildKit、`needs` 提前依赖、拆分阶段、按文件变更触发（rules:changes）、使用更快的 Runner/就近区域、减少无关步骤、Test 分片、跳过文档变更构建、预热镜像。

**Q18：webhook 触发失败如何排查？**  
看平台 webhook 投递记录与响应码（超时、401、404、5xx）；检查 Jenkins/GitLab 地址外网可达、防火墙/反代、token/secret 校验、插件配置、分支过滤规则；测试用 curl 手动触发；看 Jenkins 系统日志。轮询可作为临时兜底但延迟高。

**Q19：Ansible 如何与 CI/CD 结合？**  
CI 负责构建测试制品，CD 流水线中调用 `ansible-playbook` 做环境准备、配置下发、滚动部署、健康检查与回滚；动态 inventory 获取主机；SSH 密钥/Vault 密码放 CI 凭据；AWX 提供 API 化执行与审计；K8s 场景也可用 Ansible 管理集群初始化、kubectl/helm 发布。

**Q20：GitOps 是什么？和传统 CI/CD 区别？**  
GitOps 以 Git 为唯一事实源，集群状态由 Argo CD/Flux 等持续同步 Git 中声明的期望状态，变更通过 PR 审核后合入自动生效，天然可审计、可回滚、防漂移。传统 CI/CD 是流水线主动推送部署；GitOps 是集群内 operator 拉取/调和（pull）。CI 仍负责构建镜像并更新部署清单。

**Q21：如何保证部署幂等与可重复？**  
使用声明式工具（Ansible/K8s/Helm）；部署脚本可重复执行；版本/配置显式固定；资源命名与状态检查；数据库迁移带版本记录；重跑不产生重复副作用；环境一致（容器镜像）；基础设施即代码。

**Q22：流水线中如何处理数据库变更？**  
独立迁移步骤与审批；使用 Flyway/Liquibase/Alembic 等版本化迁移工具；遵循向前兼容原则（先加列、双写、再切读、最后删旧列）；发布前备份与回滚脚本；大数据量 DDL 用在线工具（gh-ost/pt-osc）；迁移与代码发布解耦，避免不可回滚。

**Q23：如何衡量 CI/CD 效果？**  
DORA 指标：部署频率、变更前置时间、变更失败率、MTTR；辅以流水线平均时长、成功率、排队时间、测试覆盖、缺陷逃逸率、回滚率。持续监控并针对瓶颈改进。

**Q24：Jenkins 和 GitLab CI 如何选型？**  
Jenkins 插件生态成熟、灵活、可管理复杂混合环境、历史项目多，但需要自行维护和插件治理；GitLab CI 与代码仓库/制品/环境审批一体化、配置简单、维护成本低，适合已用 GitLab 的团队；GitHub Actions 生态丰富适合开源/云原生。选择看现有平台、团队能力、集成需求与运维成本。

**Q25：发布失败但流水线显示成功，怎么排查？**  
脚本吞错（管道、循环、`|| true`、后台进程）、健康检查不严谨、部署命令异步未等待、退出码未透传、Shell 默认不因管道失败退出。解决：`set -euo pipefail`、检查每步输出与退出码、真正的业务/接口验证、等待就绪、失败显式 exit 非 0。

**Q26：什么是不可变基础设施？**  
服务器/容器镜像一旦部署不再原地修改，变更通过构建新镜像/新实例替换，保证一致性与可回滚，避免配置漂移。容器+K8s 天然支持，VM 场景用 Packer 构建镜像 + 自动伸缩组替换；配置通过注入而非登录修改。

**Q27：CI/CD 中如何做版本号与镜像 tag 管理？**  
使用语义化版本 + git sha：如 `v1.2.3`、`1.2.3-a1b2c3d`；tag 不可变，禁止覆盖已发布版本；生产按 digest 部署或不可变 tag；`latest` 仅供开发；制品库设置保留清理策略；发布记录关联 commit、构建号、审批人。

**Q28：Git 中如何撤销已推送到远端的错误提交？**  
推荐 `git revert <sha>` 生成反向提交再 push，保留历史、协作安全；若必须改写历史（如误提交密钥且仓库私有），先轮换密钥，再用 `git filter-repo`/BFG 清理并通知所有协作者重新克隆，强推保护分支需管理员操作。禁止在共享分支随意 `reset --hard` + force push。

**Q29：GitLab CI 的 `rules` 和 `only/except` 区别？**  
`rules` 是新一代条件语法，支持 if/changes/exists/when/allow_failure/variables，可精细控制 job 是否加入流水线及执行方式；`only/except` 旧语法能力有限、组合行为复杂，已不推荐，新项目统一用 rules + workflow。

**Q30：如何做 CI 流水线的测试分层？**  
单元测试（快、每次提交、并行分片）→ 集成测试（依赖容器 services）→ 端到端/冒烟（部署测试环境后）→ 性能/安全扫描（定时或发布前）。快速反馈优先，慢测试不阻塞开发主流程或只对 MR/主干触发；测试稳定（隔离环境、随机端口、数据清理），flaky 测试要治理。

---

## 十、命令速查表

### Git

```bash
git status / diff / log --oneline --graph --all
git switch -c feature/x
git add -p && git commit -m "feat: xxx"
git fetch --prune && git rebase origin/main
git push -u origin feature/x
git revert <sha> / git reset --hard <sha>
git stash / pop / list
git tag -a v1.0.0 -m "msg" && git push origin v1.0.0
git reflog
git cherry-pick <sha>
git clean -fd
git check-ignore -v file
git rm --cached file
```

### Jenkins

```groovy
pipeline { agent { label 'docker' } stages { stage('Build') { steps { sh 'make' } } } post { always { cleanWs() } } }
```

```bash
# 触发带参数构建
curl -X POST "http://jenkins/job/deploy/buildWithParameters?ENV=prod&APP_VERSION=1.2.3" --user user:token
# 查看 CLI/重启
java -jar jenkins-cli.jar -s http://jenkins/ list-jobs
```

### GitLab CI（本地校验）

```bash
# 校验 .gitlab-ci.yml（GitLab 15.10+ 可配合 CI Lint API）
curl --header "PRIVATE-TOKEN: $TOKEN" \
  --header "Content-Type: application/json" \
  --data "{\"content\": $(jq -Rs . < .gitlab-ci.yml)}" \
  "https://gitlab.example.com/api/v4/projects/$PROJECT_ID/ci/lint"
# Runner
gitlab-runner verify
gitlab-runner list
gitlab-runner restart
```

### 发布常用

```bash
# K8s 滚动与回滚
kubectl set image deployment/web web=registry/web:1.2.3
kubectl rollout status deployment/web --timeout=300s
kubectl rollout undo deployment/web
kubectl rollout history deployment/web
# Helm
helm upgrade --install web ./chart --set image.tag=1.2.3 --wait --timeout 5m
helm rollback web 1
# 健康检查
curl -fsS https://www.example.com/healthz
```

---

## 十一、常见坑清单

- 生产用 `latest` 镜像或流水线每次重新构建，测试版本与生产版本不一致。
- 流水线没有 `set -euo pipefail`，中间命令失败但 job 仍成功；管道失败被忽略。
- 把密码/token 写进 Jenkinsfile/.gitlab-ci.yml 或 `echo` 到日志。
- 受保护变量在非保护分支/MR 中为空，job 静默失败或部署错环境。
- 缓存 key 不含 lock 文件，依赖升级后仍用旧缓存导致奇怪错误；缓存被污染。
- `depends_on`/stage 顺序误以为保证服务就绪，部署后立即请求导致失败。
- 健康检查只检查端口/进程，不检查业务接口与依赖，假健康上线。
- 没有回滚方案或旧镜像已被清理，事故时无法快速恢复。
- 生产发布与测试/开发共用同一 Runner/tag/凭据，权限过大。
- Runner 的 Docker socket 挂载给所有 job，恶意流水线可控制宿主机。
- 流水线并发发布同一环境，互相覆盖；未用 `resource_group`/`lock`。
- 定时任务/轮询重复触发，或 MR 与 push 同时触发双流水线。
- 制品/构建产物未设过期与保留策略，制品库和 Runner 磁盘被撑爆。
- 直接在生产服务器上手工改配置，与 IaC/仓库漂移。
- 回滚只回滚代码，不回滚数据库/配置/缓存，导致版本不兼容。
- 数据库迁移与应用发布强耦合且不可逆，失败无法回滚。
- 蓝绿切换后旧环境未清理或未更新，长期双倍成本与配置漂移。
- 金丝雀放量无监控指标阈值判断，靠人工肉眼看日志。
- Jenkins 插件自动升级/未固定版本，升级后流水线不可用。
- 脚本中变量未加引号含空格/特殊字符导致命令拆分错误；变量为空时命令语义变化（如 `rm -rf $DIR/`）。
- Git 仓库误提交 `.env`/密钥，未及时轮换仅删除文件不够。
- 强制推送共享分支覆盖他人提交，引发团队事故。
- `git pull` 在分叉分支自动产生 merge commit 或冲突未处理，历史混乱。
- 大文件/二进制提交进 Git 仓库，仓库体积暴涨（应使用 Git LFS 或制品库）。
- 流水线日志无时间戳/无阶段划分，排错困难。
- 审批流形同虚设（任何人可自审自批生产发布）。
- 未对发布/回滚做演练，真出事时脚本不可用。
- 忽略 DORA 度量与复盘，问题反复发生。
