# Spec Kit 与 Agent 开发流程

## 一句话看懂

Spec Kit 是 GitHub 推出的 spec-driven development（规格驱动开发）工具包：先用 `constitution → spec → plan → tasks → implement → converge` 把需求、设计、任务和验收写清楚，再让 Claude Code、Codex、omp 等 coding agent 照着做。它是**开发流程工具**，不是 agent runtime（智能体运行时）。

## 为什么需要它：从“让 Agent 直接写代码”说起

假设团队要做一个量化交易系统的告警调查 agent：收到 Prometheus 告警后，去查行情延迟、FIX session、Kafka lag、最近部署和对账状态，最后给出根因假设和处置建议。

如果直接对 coding agent 说“帮我做这个 agent”，通常会遇到四类问题：

- **需求漂移**：聊到哪做到哪，第一版看起来能跑，但没人说得清“做完”的标准是什么。
- **设计与实现混在一起**：模型一边想架构一边写代码，接口和目录结构反复推倒重来。
- **多人多 agent 冲突**：Alice 用 omp，Bob 用 Claude Code，各自生成一套命令文件和风格，仓库 diff 里全是噪音。
- **安全边界靠临场判断**：让模型自己决定“这次能不能写、能不能下单”，迟早出事。

可以把 Spec Kit 想成建筑行业的流程：**先出任务书和图纸，再拆施工步骤，按图施工，最后验收整改**。它不负责“施工队怎么干活”（那是 runtime 的事），而是保证图纸清楚、施工可检查、偏差可收敛。

## 核心概念逐个讲

### 1. 三层模型：先分清“谁负责什么”

一个 agent 项目其实有三层，混在一起是失控的常见起点：

| 层 | 作用 | 典型工具 |
| --- | --- | --- |
| 开发流程层 | 需求、设计、任务、实现、收敛 | Spec Kit |
| Agent runtime | 执行循环、工具调用、状态、上下文管理 | Claude Agent SDK、LangGraph、OpenAI Agents SDK、PydanticAI |
| 运维平台 | 被 agent 操作的真实系统 | Kubernetes、ArgoCD、Prometheus、Grafana、交易/行情/OMS/对账 API |

```mermaid
flowchart TB
  D[开发流程层: Spec Kit<br/>constitution / spec / plan / tasks / converge] --> R[Agent runtime<br/>执行循环、工具调用、状态、上下文]
  R --> O[运维平台<br/>K8s / ArgoCD / Prometheus / 交易与对账 API]
```

Spec Kit 只覆盖最上面一层。它不会帮你执行 agent loop、不会调度工具、不会管理记忆，也不会自动保证安全。它产出的是**可评审的 Markdown 和代码规划**。

### 2. Artifact 模型：一份需求如何一步步变成代码

Spec Kit 把“把 agent 做对”拆成几份职责清晰的 artifact（产物），每份 artifact 只回答一个问题，也只有一个 owner（负责人）：

| Artifact | 回答的问题 | 谁维护 |
| --- | --- | --- |
| `constitution` | 项目必须遵守的原则（安全、合规、审批边界） | 团队，通过 PR 评审 |
| `spec.md` | 做什么、为什么、验收标准 | Spec Owner |
| `plan.md` | 用什么技术、什么架构、什么接口 | Plan Owner |
| `checklists/` | 需求是否完整、清晰、一致 | Reviewer |
| `tasks.md` | 按依赖拆成可执行任务 | Integrator |
| 代码与测试 | 实现是否满足 spec | 实现者 |

几个关键理解：

- **constitution（项目宪法）**：每个项目只写一次，把“绝对不能做的事”写死，而不是留给模型临场判断。例如 QuantOps agent 默认只读、写操作必须人工审批、LLM 不允许直接下单。
- **spec（规格）**：只写“做什么”和“为什么”，以及可检验的验收标准，**不要先写技术栈**。过早写技术选型会把需求讨论变成方案争论。
- **plan（计划）**：到这里才写技术栈、架构、接口、工具和部署方式。
- **checklists（检查表）**：用来检查 spec 本身是否完整、清晰、一致，而不是检查代码。
- **tasks（任务）**：把 plan 拆成按依赖排序、可以逐个交付和验证的小任务。

```mermaid
flowchart LR
  C[constitution<br/>原则与安全边界] --> S[spec.md<br/>做什么/为什么/验收]
  S --> P[plan.md<br/>怎么做/技术/接口]
  S --> K[checklists/<br/>需求质量检查]
  P --> T[tasks.md<br/>按依赖拆分任务]
  T --> I[implement<br/>代码与测试]
  I --> V[converge<br/>对比 spec 找 gap]
  V -.追加任务.-> T
```

### 3. Agent-agnostic：同一套图纸，多个施工队

Spec Kit 的核心产物是普通 Markdown 和代码，不绑定某一个 coding agent。omp、Claude Code、Codex、Copilot 都能读写同一套 artifact。所谓 integration（集成），只决定“斜杠命令生成在哪里、用什么形式调用”，不改变需求本身。

这就是为什么团队可以约定：仓库只提交与 agent 无关的基线产物，每个开发者本地安装自己的 agent integration。

### 4. converge 与两个扩展：让流程能收敛、能处理意外

- **`analyze`**：检查 spec、plan、tasks 和代码之间是否一致、是否存在缺口或冲突。
- **`converge`（收敛）**：对比当前实现与 spec，发现 gap（差距）就追加 task，再 `implement`，直到报告 `Converged`。它解决的是“代码写完了，但和需求对不上”的问题。
- **`bug` 扩展**：用于事故或缺陷类的修复流程，`bug` 适合已经发生的线上问题。
- **`assess` 扩展**：用于评估“这个自动化想法值不值得做”，避免为了自动化而自动化。

## 它怎么工作：标准流程

### 第 1 步：安装与初始化

前置条件：Python 3.11+、`uv`，以及一个受支持的 coding agent。

```bash
uv tool install specify-cli
specify init quantops-agent --integration none   # 混合团队基线
# 或：specify init quantops-agent --integration omp
cd quantops-agent
```

`--integration none` 表示不生成任何 agent 专属命令目录，只保留通用产物。

### 第 2 步：建立 constitution（每个项目一次）

在 agent 的聊天里调用 `/speckit.constitution`，把安全边界写死：

```text
/speckit.constitution
QuantOps agent 默认只读；写操作必须人工审批；
LLM 不允许直接下单；所有工具调用必须审计；
交易时段和 rollover 窗口冻结高风险变更；
工具最小权限；先评测后上线。
```

### 第 3 步：写 spec

调用 `/speckit.specify`，只写业务目标和验收标准，不写技术栈：

```text
/speckit.specify
构建一个量化交易系统告警调查 agent：
接收 Prometheus 告警，查询行情延迟、FIX session、Kafka lag、
最近部署和对账状态，输出根因假设、证据链和处置建议。
默认只读，不直接下单。
```

### 第 4 步：澄清、计划、检查、拆任务

```text
/speckit.clarify      # 让 agent 就模糊点提问并澄清
/speckit.plan         # 生成技术方案与架构
/speckit.checklist    # 检查 spec 质量
/speckit.tasks        # 拆成按依赖排序的任务
/speckit.analyze      # 检查各产物与代码是否一致
```

到 `plan.md` 才写技术栈。例如源材料里的 QuantOps 方案：Python + Claude Agent SDK/LangGraph；MCP 接 K8s、Prometheus、Grafana、ArgoCD；状态用 Postgres/SQLite；长流程用 Temporal；可观测性用 OpenTelemetry + Langfuse；部署用 K8s + ArgoCD + Helm。

### 第 5 步：实现与收敛

```text
/speckit.implement
/speckit.converge
```

`converge` 发现的 gap 会变成追加 task，再 `implement`，循环直到报告 `Converged`。

### 第 6 步：Bug 修复与想法评估

```bash
specify extension add bug
specify extension add assess
```

安装后按当前 integration 的调用形式运行 `/speckit.bug.*` 或 `/speckit.assess.*`（具体子命令名以该版本生成的文件为准，需按环境验证）。

## 关键命令与配置

### 常用 CLI

```bash
# 安装、查看、切换 integration
specify integration install omp
specify integration use omp
specify integration switch none
specify integration status
```

### 支持的 agent key

常见 key 有：`omp`、`claude`、`codex`、`copilot`、`gemini`、`cursor-agent`、`opencode`、`cline`、`amp`、`goose`、`droid`、`zed`。完整列表以当前 `specify init` 提示和官方 Integrations 页面为准。

### omp 集成有哪些特殊点

- 命令安装在 `.omp/commands/`，聊天里用点号调用：`/speckit.specify`、`/speckit.bug.assess`。
- workflow step 用 `omp --print <prompt>` 执行。
- 支持 `profile`、`thinking`、`tools` 等 `integration_options`。
- **`tools` 不是排他 allowlist（白名单），也不是安全边界**。写 `tools: read` 不代表只读，omp 仍可能启用自定义或扩展工具。QuantOps 的只读、禁下单、审批必须由 omp 权限配置、沙箱、policy engine（策略引擎）和工具层鉴权强制执行，不能依赖 Spec Kit 参数。

### 目录布局与提交约定

| 路径 | 是否提交 | 说明 |
| --- | --- | --- |
| `.specify/` | 是 | constitution、模板、扩展、preset、workflow |
| `specs/<feature>/` | 是 | `spec.md`、`plan.md`、`tasks.md`、`checklists/` |
| `.omp/commands/`、`.claude/`、`.codex/` 等 | 否 | 各 agent 本地生成，提交会造成无意义 diff |

`.specify/feature.json` 记录当前 feature，不依赖 Git 分支。多人同时切不同 feature 时，用环境变量覆盖：

```bash
export SPECIFY_FEATURE_DIRECTORY=specs/001-quantops-alerting
```

### 混合 Agent 团队怎么协作

仓库用 `--integration none` 初始化，只提交 agent-neutral artifact。每个开发者本地切换自己的 agent：

```bash
# Alice 用 omp
specify integration install omp
specify integration use omp

# Bob 用 Claude Code
specify integration install claude
specify integration use claude

# 提交前切回基线，避免把本地命令目录带进提交
specify integration switch none
specify integration status
```

角色分工建议：

| 角色 | 职责 |
| --- | --- |
| Spec Owner | 维护 `spec.md`，决定需求和验收标准 |
| Plan Owner | 维护 `plan.md`，固定接口和目录边界 |
| Integrator | 合并分支、跑 `analyze`/`converge`、处理冲突 |
| Reviewer | 评审 spec、plan、安全边界和代码 |
| Agent Operator | 用 omp/Claude/Codex 执行 task，但不改团队契约 |

一个 feature 的标准流程：

1. Spec Owner 写 `spec.md`，先开 PR 评审，不写代码。
2. 评审通过后生成 `plan.md`、`checklists/`、`tasks.md`。
3. 按 task 的模块边界分配 owner，**不按 agent 分配**。
4. 各开发者本地用不同 agent 实现，commit 带 task ID。
5. Integrator 合并后跑 `analyze` 和 `converge`。
6. PR 包含 spec/plan/tasks、代码、测试、eval 结果。
7. CI 检查 `integration status`、测试、lint、安全扫描。

## 跟着做一遍：从零完成一次 SDD

在 `/tmp` 创建一个 QuantOps agent 项目：

```bash
uv tool install specify-cli
specify init quantops-demo --integration none
cd quantops-demo
```

打开 coding agent（以 omp 为例，先安装并启用 integration），按下面顺序操作：

```text
/speckit.constitution
QuantOps agent 默认只读；写操作必须人工审批；禁止直接下单；
所有工具调用必须审计；交易时段和 rollover 窗口冻结高风险变更。
```

```text
/speckit.specify
做一个开盘前检查 agent：依次检查行情 feed 是否新鲜、FIX logon 是否成功、
风控限额是否正常、对账状态是否 break。输出检查结果、异常证据和人工待办。
只读，不修改交易配置。
```

```text
/speckit.clarify
/speckit.plan
/speckit.checklist
/speckit.tasks
/speckit.analyze
```

然后在聊天里让 agent 实现其中 2 个 task，再跑：

```text
/speckit.implement
/speckit.converge
```

**预期结果**（具体输出文案随版本变化，需按环境验证）：

- `specs/<feature>/` 下出现 `spec.md`、`plan.md`、`tasks.md` 和 `checklists/`。
- `tasks.md` 被拆成按模块划分的任务，而不是“让某个 agent 做全部”。
- `analyze` 报告 spec/plan/tasks/代码之间的缺口或冲突。
- `converge` 把所有 gap 转成追加 task；修完再跑，最终报告 `Converged`。
- `specify integration status` 显示当前 integration；提交前应为 `none`。

最后补 5 条 eval（评测）用例，至少覆盖：feed stale、FIX 断线、Kafka lag、对账 break、部署后错误率升高。每条要有明确输入、期望输出和判定方式。写操作全部要有审批路径。

**验收标准**：`converge` 报告 `Converged`；5 条 eval 有明确输入、期望输出和判定方式；写操作全部有审批路径。

## 常见误解与坑

| 误解 / 症状 | 真实原因 | 正确做法 |
| --- | --- | --- |
| “Spec Kit 就是 agent 框架” | 把开发流程层当成了 runtime | 记住它不执行 agent loop、不调度工具、不管理记忆 |
| 把 `.omp/commands/` 或 `.claude/` 提交进仓库 | 这些是各 agent 本地生成物 | 加进 `.gitignore`；基线用 `--integration none` |
| 多人同时改 `spec.md` 或 `plan.md` | 一个 artifact 有多个 owner | 一份 artifact 同时只有一个 owner，改前走 PR |
| 以为 `tools: read` 就是只读 | omp 官方明确它不是安全边界 | 用权限配置、沙箱、policy engine、工具层鉴权强制执行 |
| 提交前忘记切回 none | 本地 integration 污染仓库 | 养成习惯：`specify integration switch none` |
| 不跑 `analyze`/`converge` | spec、plan、tasks 和代码逐渐漂移 | 合并前必跑，把 gap 收敛掉 |
| 把社区 catalog 当安全审计 | catalog 的 listing 只是目录展示 | 安装扩展/命令前读源码 |
| 跳过 eval | “能跑”不等于“可靠” | 用真实事故任务做回放评测 |
| 让 LLM 直接下单 | 把高风险写操作交给模型判断 | 交易写操作走审批、限额、kill switch 和审计 |

还有一个常见反模式：**需求评审还没过就急着写代码**。spec 阶段慢一点，比实现完再返工便宜得多。

## 怎么做选择

| 选择 | 适合 | 代价 |
| --- | --- | --- |
| `--integration none` 基线 | 混合 agent 团队、多人协作 | 每人本地多一步切换 |
| 直接绑定一个 agent | 单人项目、团队统一使用同一 agent | 换 agent 或多人协作时冲突 |
| spec 先评审 | 生产系统、QuantOps 等高风险场景 | 前期慢，后期返工少 |
| 直接让 agent 写代码 | 原型、一次性脚本 | 难审计、难收敛、需求容易漂移 |
| Spec Kit + 自建 runtime | 需要安全、审计、审批的 agent | 工程量更大，但边界清晰 |
| 用 `bug` 扩展处理事故缺陷 | 已发生的线上问题 | 仍需遵守同一套 constitution 和评审 |
| 用 `assess` 扩展评估想法 | 不确定是否值得自动化的需求 | 多一步评估，但避免无效开发 |

Spec Kit 不适合以下场景：

- 需要立刻产出可运行 agent 的救火场景（流程本身需要时间）。
- 没有明确验收标准的探索性研究。
- 想让模型直接操作生产，却不打算做审批和评测的场景。

## 自测题

1. **Spec Kit 负责哪一层？它不负责什么？**
   答：只负责开发流程层（需求、设计、任务、实现、收敛）。不提供 agent runtime、工具权限、审批、调度、可观测性和评测。

2. **为什么 `spec.md` 里不要先写技术栈？**
   答：spec 回答“做什么、为什么、验收标准”；技术栈属于 `plan.md`。先把需求和验收谈清楚，避免在需求未定时就陷入方案争论。

3. **`constitution` 和 `spec.md` 的职责区别是什么？**
   答：constitution 是项目级、长期有效的原则（如只读、审批、审计、禁下单），每个项目写一次；spec 是某个 feature 的需求和验收标准。

4. **混合 agent 团队为什么用 `--integration none` 初始化？提交前要做什么？**
   答：只提交 agent-neutral artifact，避免 `.omp/commands/`、`.claude/` 等本地生成物造成 diff 冲突。开发者本地 `specify integration use <agent>`，提交前 `specify integration switch none`。

5. **为什么 `tools: read` 不能当作只读安全边界？**
   答：它不是排他 allowlist，omp 仍可能启用自定义或扩展工具；安全必须由权限配置、沙箱、policy engine 和工具层鉴权强制执行。

6. **`analyze` 和 `converge` 分别解决什么问题？**
   答：`analyze` 检查 spec/plan/tasks/代码的一致性、完整性与缺口；`converge` 对比实现与 spec，把 gap 追加为 task 并循环实现，直到报告 `Converged`。

7. **一个 feature 的 PR 应该包含哪些内容？**
   答：spec/plan/tasks、代码、测试、eval 结果；CI 还应检查 integration status、测试、lint 和安全扫描。

## 与相邻主题的关系 / 延伸阅读

- **CI/CD 与 GitOps**：spec、plan、tasks 和 eval 结果是 PR 的一部分，由 CI 检查；agent 本身的部署可以沿用 GitOps 流程。
- **可观测性**：agent 上线后的 tracing 和评测（如 OpenTelemetry + Langfuse）不在 Spec Kit 范围内，但 `plan.md` 应明确写出来。
- **Secrets 管理**：工具调用所需的凭据不应写进 spec 或仓库，应交给密钥管理体系。
- **主机服务运维**：同目录的 [Samba 文件共享](18-Samba文件共享.md) 讲的是“被运维的 Linux 服务”，与本文的 agent 开发流程处于不同层，但同样强调最小权限和可验证。

本文不对应已安装的 DevOps/SRE skill，属于 agent 开发流程补充材料。

- [Spec Kit README](https://github.com/github/spec-kit)
- [Spec Kit 文档](https://github.github.io/spec-kit/)
- [Integrations](https://github.github.io/spec-kit/integrations/index.html)
- [Oh My Pi integration](https://github.github.io/spec-kit/integrations/omp.html)
