# Runbook：让 on-call 的人不必临场设计处置方案

## 一句话看懂

Runbook 是写给"已经收到告警、正在压力下操作"的人的步骤文档：每一步都能照着敲命令、看到预期结果、失败时知道找谁，目标是让没参与过这个系统设计的同事也能在几分钟内完成标准处置。

## 为什么需要它（场景）

凌晨两点，你被一条告警叫醒：`CheckoutErrorBudgetBurnFast`，下单服务错误率飙升。

你打开聊天记录，发现这件事上一次发生在三个月前，当时的处置步骤散落在十几个人的聊天消息里："好像之前是回滚了一下？""先看看是不是数据库连接满了""上次是谁改的 deployment 来着？"。你花了 20 分钟翻历史，才猜到一个可能有效的命令；又花了 10 分钟确认自己在正确的集群；最后执行了一个 `kubectl rollout undo`，结果因为这不是上一次发布造成的，故障反而扩大了。

问题不在于你不够聪明，而在于：**把处置方案放在人的脑子里或聊天记录里，在压力下必然丢失。** Runbook 解决的就是这个问题——它在系统正常时被写出来并测试过，在事故时只需要被照做。

## 核心概念逐个讲

### Runbook 是操作界面，不是知识库

凌晨两点被叫醒的人认知资源很少。他不需要看架构背景、设计权衡、历史沿革，他需要的是"现在敲什么、看到什么算成功、失败找谁"。

所以 Runbook 的默认读者是**没参与过系统设计的人**，不是作者自己。判断标准：如果一个刚入职三周的同事拿着这份文档，在没人指导的情况下能不能完成处置？

- 背景知识放链接里（架构文档、监控面板、相关 PR）。
- 步骤放正文，命令可以直接复制执行。

### 三种文档的分工

"要写个文档"这句话太模糊。先分清你写的是哪一类：

| 类型 | 回答的问题 | 形态 | 例子 |
| --- | --- | --- | --- |
| Runbook | 这个已知问题具体怎么处置？ | 线性 steps + 命令 + expected result | 把 checkout rollback 到上一版本 |
| Playbook | 这类症状可能是什么，先查哪条？ | 决策树，分支到具体 runbook | 支付成功率下降排查 |
| Checklist | 人容易漏掉什么？ | 勾选项，无分支 | release 前检查、on-call handoff |
| 自动化 | 能否不叫人？ | 脚本 / Operator | 自动扩容、自动 rollback |

类比：Runbook 是"某道菜的食谱"，Playbook 是"客人说菜太咸了怎么办的排查指引"，Checklist 是"出门前关火关窗核对单"，自动化是"自动恒温电饭煲"。四者不是互相替代，而是不同层次。

### 什么值得写成 Runbook

同时满足以下多数条件：

- 会重复发生，或者一次失误后果很高；
- 有时间压力，需要在几分钟到几十分钟内完成；
- 步骤顺序重要且容易错（先做什么后做什么有讲究）；
- 需要特定 permission 或工具；
- 有明确的成功判据和 rollback 方式。

反例：一次性排障、架构说明、纯管理策略。这些写成 Runbook 也会在第一次使用时失效，或者根本没人会打开。

### 解剖结构

```mermaid
flowchart LR
  A[alert / incident] --> B{Trigger 匹配?}
  B -- 否 --> C[转 playbook 排查]
  B -- 是 --> D[Preconditions 检查]
  D --> E[Step 1..N]
  E --> F{Verification 通过?}
  F -- 是 --> G[结束并记录]
  F -- 否 --> H[Rollback]
  H --> I[Escalation]
```

每个部分回答一个问题：

| 部分 | 回答的问题 | 写法要点 |
| --- | --- | --- |
| Trigger | 什么情况下用这份 Runbook？ | 写可观测条件（告警名、时间窗、日志关键字），不写"感觉不对" |
| Preconditions | 执行前必须满足什么？ | permission、工具、输入、审批、backup 状态；缺一不可 |
| Steps | 具体做什么？ | 编号 + 命令 + expected result + failure branch |
| Verification | 怎么确认好了？ | 量化判据（告警恢复、错误率阈值、业务动作成功） |
| Rollback | 处置本身失败怎么办？ | 撤销本次 action 的命令，且保留现场 |
| Escalation | 什么时候找谁？ | 联系人、联系方式、时限 |

### 一条 step 只做一件事

每步固定四段：**目的、命令、expected result、failure branch**。

把"检查 + 修改 + 验证"塞进同一步，执行者在中途失败后不知道该退回哪里。步骤必须编号，便于在 incident channel 里说"我卡在 Step 4"。

正确示例：

> **Step 3：执行 rollback**
> 命令：`kubectl -n checkout rollout undo deploy/checkout --to-revision="$GOOD_REVISION"`
> 预期：`deployment.apps/checkout rolled back`
> 失败：permission 或冲突错误 → 停止并 escalation；不要连续重试。

### 可复制，但不是无脑粘贴

命令要能直接运行：

- 变量在文档开头统一定义；
- 占位符不嵌在管道中间，不让读者自己拼 `grep`/`awk`；
- 命令中的环境、namespace、资源名写明确。

但"可复制"不等于"无保护"：**所有会改变 state 的 action 都必须先 echo target 环境并二次 confirmation。**

## 它怎么工作：标准流程

1. **从真实处置提取**：翻 incident channel 的命令记录、终端历史和 postmortem timeline，按实际顺序还原，而不是凭记忆重写。凭记忆写出来的步骤往往漏掉关键的检查环节。
2. **分类**：确定性步骤 → Runbook；需要判断 → Playbook + 子 Runbook；纯核对 → Checklist。
3. **写元数据**：owner、频率、最后验证时间、适用环境/版本。没有 owner 的 Runbook 等于没有。
4. **实测**：在 staging 或 read-only 环境走一遍，expected result 必须来自真实输出，不能凭想象。
5. **陌生人测试**：找没做过这件事的人照文档执行；他卡住的地方就是文档缺陷。
6. **Publish 并挂接**：放到稳定 URL，把链接写进 alert annotation 和服务目录。
7. **Maintenance**：每次使用后更新 Last Run 和摩擦点；每季度或系统 change 后复审；过时即删。

两个决策点：

- 如果某步需要"看情况"，不要写成大段散文，写成 Runbook 内的小决策表（条件 → 操作）。
- 如果 80% 情况可脚本化，先自动化，Runbook 只保留 break-glass（应急手动）路径。

## 跟着做一遍：写一份 checkout rollback Runbook

下面是一份完整模板，可以直接复制改用。示例场景：prod 环境的 `checkout` Deployment 因新版本发布导致错误率飙升，需要回滚到已知良好版本。

````markdown
## Runbook: checkout rollback 到上一版本
<!-- 标题用"动词 + 对象"，让人从 alert 标题就能判断是否匹配 -->
**Owner:** payments-sre | **Frequency:** 按需 | **Last Updated:** 2026-12-01
**Last Verified:** 2026-12-01（staging） | **适用:** prod / ns=checkout / chart 1.8.x

### Trigger
<!-- 写可观测条件，不写"感觉不对" -->
- alert `CheckoutErrorBudgetBurnFast` 或 `CheckoutTrafficDrop` 持续 5 分钟，且 15 分钟内有过 checkout deployment。
- logs 出现 `CartDeserializationException`，且本次 release 不含 irreversible DB migration。

### Preconditions
<!-- 缺一不可；不满足就 escalation，不要"先试试" -->
- [ ] 具备 prod cluster `rollout undo` permission（已在 staging 验证同等 RBAC）。
- [ ] 已确认本次 release 没有 irreversible schema change；有则转 DB rollback runbook。
- [ ] incident channel 已建立，IC 知晓并同意 rollback。
- [ ] 当前 image 已记录：
  `kubectl -n checkout get deploy checkout -o jsonpath='{.spec.template.spec.containers[0].image}'`

### Steps

#### Step 1: 核对 context 与 target
```bash
kubectl config current-context
kubectl -n checkout get deploy checkout -o wide
```
**Expected:** context 为 `prod-*`，deployment 为 `checkout`，replica 数符合预期。
**If it fails:** context 不对 → 停止，换 kubeconfig；不要在生产 context 里试命令。

#### Step 2: 查 release history，选定 target revision
```bash
kubectl -n checkout rollout history deploy/checkout
kubectl -n checkout get deploy checkout -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}'
kubectl -n checkout get rs -o wide
```
**Expected:** 用 image/change-cause 识别当前版本与已知良好版本；不要按 revision 位置推断（rollback 后位置会反转）。
**If it fails:** 历史缺失或无法判断 → escalation，不要猜。

#### Step 3: 执行 rollback（唯一改变 state 的步骤）
```bash
GOOD_REVISION=3        # 按 image/change-cause 人工核对，不要按位置推断
PREVIOUS_REVISION=4    # 当前 revision，用于撤销本次 rollback
kubectl -n checkout rollout undo deploy/checkout --to-revision="$GOOD_REVISION"
```
**Expected:** 输出 `deployment.apps/checkout rolled back`。
**If it fails:** permission 或冲突错误 → 停止并 escalation；不要连续重试。

#### Step 4: 观察 rollout
```bash
kubectl -n checkout rollout status deploy/checkout --timeout=180s
```
**Expected:** `deployment "checkout" successfully rolled out`。
**If it fails:** timeout → 执行下方撤销 action 并 escalation。

### Verification
- [ ] alert `CheckoutErrorBudgetBurnFast` / `CheckoutTrafficDrop` 在 10 分钟内恢复。
- [ ] Dashboard 上 5xx < 1%，P99 回到 baseline。
- [ ] 用测试账号完成一次下单，logs 无新异常。

### Rollback（撤销本 runbook 的 action）
- 若 rollback 后 error rate 更高：`kubectl -n checkout rollout undo deploy/checkout --to-revision="$PREVIOUS_REVISION"` 回到刚才的 revision，立即 escalation。
- 不删除 Deployment / ReplicaSet；保留现场供分析。

### Escalation
| 情况 | 联系 | 方式 |
| --- | --- | --- |
| 15 分钟未恢复 | payments 二级 on-call | PagerDuty |
| 涉及 DB migration | DBA on-call | #dba-oncall |
| 客户影响扩大 | IC → incident channel | #inc-* |
````

几个设计要点解释：

- **Trigger 用告警名 + 时间条件**，而不是"checkout 有问题时"。这样值班同事看到 alert 就能确定文档是否适用。
- **Step 2 强调"不要按 revision 位置推断"**：`rollout undo` 之后 revision 列表的顺序会变化，按位置猜 target 是常见的二次事故来源。
- **Step 3 是唯一改变 state 的步骤**，所以它前面必须有 Step 1 的 context 核对和 Step 2 的历史核对，后面必须有 Step 4 的观察和 Rollback 段。
- **Rollback 段是"撤销这个 Runbook 的动作"**，不是重复正向流程——如果回滚本身失败，你要能撤回到回滚之前的版本。
- **不删除现场**（Deployment/ReplicaSet），供后续 [Postmortem](16-Postmortem.md) 分析。

### 验证命令的预期输出

在测试环境执行 Step 2 时，典型输出类似：

```text
deployment.apps/checkout
REVISION  CHANGE-CAUSE
3         <none>
4         <none>
```

`CHANGE-CAUSE` 为空说明没有在发布时写 `kubernetes.io/change-cause` annotation，这时要用 `kubectl -n checkout get rs -o wide` 对比 image 来识别版本。这本身也是一个可改进点（在发布流水线里写入 change-cause）。

Step 4 的预期输出：

```text
deployment "checkout" successfully rolled out
```

如果 180 秒内没有就绪，命令会返回超时错误；此时按 Runbook 执行撤销并 escalation，不要反复重试同一个 `rollout undo`。

## 危险命令的护栏

先给命令分类，再决定需要多少保护。默认路径永远是最小 permission 的 read-only 检查。

| 类别 | 例子 | 必需护栏 |
| --- | --- | --- |
| Read-only | `get` / `describe` / `logs` | 无，可随时执行 |
| Dry run | `--dry-run=server`、`terraform plan` | 确认 target 环境，保存输出 |
| Reversible change | `rollout undo`、扩容 | echo context/namespace + 输入名称 confirmation + rollback 路径 |
| Irreversible | 删除 PVC、DB DDL、清空 cache | two-person review + backup + change window + IC 批准，默认不写进快捷区 |

一个可复用的 guard 包装，改变 state 前先自证 target：

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${NS:?export NS first}"
: "${DEPLOY:?export DEPLOY first}"
ctx="$(kubectl config current-context)"
printf 'context=%s namespace=%s deployment=%s\n' "$ctx" "$NS" "$DEPLOY"
case "$ctx" in
  prod-*) ;;                                  # 只在预期生产 context 继续
  *) echo "refusing: not a prod context" >&2; exit 1 ;;
esac
read -r -p "输入 deployment 名称确认: " confirm
[[ "$confirm" == "$DEPLOY" ]] || { echo "aborted"; exit 1; }
: "${GOOD_REVISION:?export GOOD_REVISION first}"
kubectl -n "$NS" rollout undo "deploy/$DEPLOY" --to-revision="$GOOD_REVISION"
```

逐行解释：

- `: "${NS:?export NS first}"`：变量为空时直接报错退出，避免在空 namespace 上执行。
- `printf` 回显 target 三元组：让执行者亲眼确认自己在哪个 context/namespace/资源上。
- `case "$ctx"`：只允许预期生产 context（按实际命名调整），默认拒绝。
- `read -r -p` 二次 confirmation：要求手动输入 deployment 名称，防止复制粘贴时误执行。
- 二次确认后执行唯一的变更命令，失败由 `set -e` 中止。

把"清空生产 cache""批量删除资源""直接执行 DB DDL"之类放进 "Quick Reference" 是不合格 Runbook 的典型特征：irreversible、无 target confirmation、无 backup。确实需要时，单独写成 break-glass 文档，要求 two-person review、先 snapshot、限定 change window，并由 IC 批准。

### 把 Runbook 挂到 alert 上

```yaml
# PrometheusRule / Alertmanager annotation
annotations:
  summary: "checkout 5xx error rate 超过 5%"
  runbook_url: "https://wiki.example.com/runbooks/checkout-rollback"
  dashboard_url: "https://grafana.example.com/d/checkout"
```

Alert 没有可点击的处置入口，就只是噪音；这一点与 [告警](13-告警.md) 直接相关。最好让 `runbook_url` 直接指向文档中的对应小节（锚点），缩短从 alert 到 action 的时间。

### 测试与 maintenance

- **陌生人测试**：每季度让一名未接触过的工程师在 staging 按文档执行一次。
- **Game day**：把 rollback、切流、恢复 backup 放进 drill，记录实际耗时并回填文档。
- **Change 联动**：deployment 方式、permission 模型、服务名变化时，在同一 PR 里更新 Runbook。
- **版本管理**：Markdown 放 Git，PR review + CODEOWNERS；wiki 只做渲染入口。
- **生命周期**：长期未验证（如 180 天）自动标记 stale，由 owner 复审或删除。

## 常见误解与坑

| 症状 | 原因 | 修复 |
| --- | --- | --- |
| on-call 时没人打开 Runbook | 入口藏在 wiki 三级目录 | 链接进 alert annotation、服务目录、handoff 文档 |
| 步骤执行到一半卡住 | 一步含多个 action，失败后无分支 | 拆分步骤，每步一个 expected result 和一个 failure action |
| Expected result 对不上 | 命令/版本已变，文档未更新 | 记录 Last Verified；change 时同 PR 更新 |
| 照做后故障扩大 | 缺少 preconditions 和 target echo | read-only 预检 + 二次 confirmation + 明确停止条件 |
| "问作者"成为唯一信息源 | 关键上下文只在人脑里 | 把决策依据写进 Trigger 和 Preconditions |
| Rollback 本身失败 | 只写了正向流程 | 为 rollback 写 rollback，并保留现场 |
| Runbook 变成架构长文 | 作者想解释一切 | 背景放链接，正文只留可执行内容 |
| 文档写了但没人验证 | 凭记忆写成，没在测试环境跑过 | 陌生人测试 + 真实输出填 expected result |

常见误解：**"Runbook 越详细越好"**。详细不等于冗长；每多一段背景说明，真正需要执行时查找成本就多一分。正确做法是"正文只留可执行内容，背景和原理用链接挂出去"。

## 怎么做选择

### 载体选择

| 方案 | 适用场景 | 代价 |
| --- | --- | --- |
| Wiki 页面 | 跨团队可见、需非工程师阅读 | 易过期，缺少 review 门禁 |
| Git Markdown + PR | 需要版本、审计、与代码同仓 | on-call 时多一步找入口 |
| Alert annotation 直链 | 缩短从 alert 到 action 的时间 | 只覆盖有 alert 的场景 |
| 脚本 / 自动化 | 高频、低判断、后果可控 | 开发维护成本；仍需保留 break-glass |

### 什么时候写 Runbook、Playbook 还是直接自动化

| 情况 | 选择 | 理由 |
| --- | --- | --- |
| 步骤固定、重复发生 | Runbook，能自动化就自动化 | 减少人为失误 |
| 症状多样、需要判断 | Playbook（决策树）+ 子 Runbook | 单份线性文档覆盖不了分支 |
| 检查项容易被忘 | Checklist | 不涉及分支判断 |
| 高频、低判断、后果可控 | 自动化 | 根本不需要叫人 |
| 低概率、高后果、必须人工判断 | Runbook + two-person review | 不能全自动，但必须防误操作 |

## 动手练习

在本地 kind/minikube 集群或测试环境，为一个真实操作写 Runbook（推荐"rollback 一个 Deployment"或"证书 rotation"）。

1. 选一个过去三个月执行过至少两次、或一次失误就高后果的操作。
2. 用上面的模板写全 Trigger、Preconditions、Steps、Verification、Rollback、Escalation。
3. 所有命令在测试环境实测，把真实输出填进 expected result。
4. 找一位没做过该操作的同事，只给文档，不给口头提示，记录每次卡顿。
5. 给改变 state 的步骤加 target echo 与二次 confirmation；补一条 read-only 预检。
6. 把 Runbook 链接写进对应 alert 的 `runbook_url` annotation。

**验收标准**

- 陌生人 15 分钟内完成主流程，全程无需作者口头帮助。
- 每步只有一个 action，均有 expected result 与 failure branch。
- Change 前至少有一条 read-only 预检，change 命令有 target echo 和 confirmation。
- Rollback 路径经过实际 drill，且不删除现场。
- 从 alert annotation 能一步点到正确小节。
- 文末有 owner、Last Updated、Last Verified。

## 自测题

**题 1**：为什么 Runbook 的 Trigger 不能写"服务感觉不太对劲"？

<details>
<summary>答案</summary>

Trigger 必须是可观测条件（告警名、持续时间、日志关键字、最近 change），执行者才能客观判断"这份文档是否适用于当前情况"。主观描述会让不同的人做出不同判断，也容易被误用。

</details>

**题 2**：为什么 Runbook 的模板里单独写了"Rollback（撤销本 runbook 的 action）"？

<details>
<summary>答案</summary>

正向流程也可能出错，比如回滚后发现错误率更高。必须有一步能把 Runbook 自己做的变更撤销（回到之前的 revision），并保留现场供分析。没有 rollback 的 Runbook 只写了一半。

</details>

**题 3**：irreversible 操作（如删除 PVC、DB DDL）需要哪些护栏？

<details>
<summary>答案</summary>

two-person review、先做 backup/snapshot、限定 change window、Incident Commander 批准；并且默认不放进快捷区，需要时单独写 break-glass 文档。原因是这些操作无法撤销，一次误操作可能造成不可恢复的数据损失。

</details>

**题 4**：一份 Runbook 半年没更新，可能会出什么问题？如何避免？

<details>
<summary>答案</summary>

命令、集群 context、权限模型、服务名都可能变化，expected result 对不上，执行者会卡住甚至误操作。避免方式：记录 Last Verified，定期陌生人测试/Game day，change 时在同一 PR 更新，长期未验证自动标 stale 由 owner 复审或删除。

</details>

## 与相邻主题的关系 / 延伸阅读

- 前置：[告警](13-告警.md) 的每条 page 级告警都必须有 `runbook_url` 指向本文档定义的 Runbook；[SLO](12-SLO.md) 的燃烧告警是常见入口。
- 后续：[On-call](15-On-call.md) 交接时需要确认关键 Runbook 可访问；[Postmortem](16-Postmortem.md) 的 action item 常常是"补写/更新 Runbook"。
- 官方资料：
  - Google SRE Book — Being On-Call: <https://sre.google/sre-book/being-on-call/>
  - Kubernetes — `kubectl rollout`: <https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/>
  - Prometheus Alerting — alert rule 与 annotation: <https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/>
- 来源 skill：`/root/.agents/skills/runbook/SKILL.md`
