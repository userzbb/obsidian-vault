# DevOps / SRE 学习手册（人话重写版）

这套文档把 [userzbb/personal-skills](https://github.com/userzbb/personal-skills) 里那套「逆向 skills 生成」的学习材料重写成**给人从头学、能顺畅读懂**的版本。

原版的问题不是内容不对，而是写得太紧：一句话塞进五六个术语，默认你懂 Kubernetes、GitOps、Prometheus、SRE 的全部背景，像速查表而不是教材。这个版本做三件事：

1. **先讲为什么**：每章从真实痛点场景开始，而不是从定义开始。
2. **把黑话翻译成人话**：术语首次出现给中文解释和类比，完整术语表见 [00-术语表与阅读指南](00-术语表与阅读指南.md)。
3. **保留全部技术细节**：命令、配置、字段、坑都保留，并补上「怎么执行、看到什么算对」。

> 原文仓库：https://github.com/userzbb/personal-skills
> 版本说明：原文整理于 2026-12；命令与配置用于生产前，请按当前版本官方文档和目标环境复核。

## 怎么读

**不要按文件夹顺序硬啃。** 先读 [00-术语表与阅读指南](00-术语表与阅读指南.md) 建立整体地图，然后选一条路线。

### 路线 A：CI/CD 与交付（后端/平台方向）

1. [01-流水线设计](01-流水线设计.md) —— 先建立「阶段、门禁、部署策略、回滚」的整体模型
2. [02-GitLab-CI](02-GitLab-CI.md) —— 把模型写成具体 pipeline
3. [03-GitOps与ArgoCD](03-GitOps与ArgoCD.md) —— 部署变成 Git 声明式同步
4. [05-Helm](05-Helm.md) / [06-Kubernetes清单](06-Kubernetes清单.md) —— Kubernetes 上的交付物长什么样
5. [04-密钥管理](04-密钥管理.md) —— 把密码从流水线里拿出去
6. [07-数据库迁移](07-数据库迁移.md) —— 部署里最容易造成不可逆损坏的一环

### 路线 B：可观测性

1. [08-Prometheus与PromQL](08-Prometheus与PromQL.md) —— 指标模型、抓取、查询
2. [09-Grafana看板](09-Grafana看板.md) —— 把指标变成可操作视图
3. [10-Loki日志](10-Loki日志.md) —— 日志聚合与 LogQL
4. [11-OpenTelemetry与Tracing](11-OpenTelemetry与Tracing.md) —— 跨服务追踪与定位

### 路线 C：SRE 与事故响应

1. [12-SLO](12-SLO.md) —— 用 error budget 定义「多可靠才算够」
2. [13-告警](13-告警.md) —— 从症状出发，而不是从资源阈值出发
3. [14-Runbook](14-Runbook.md) —— 把处置步骤写成可执行文档
4. [15-On-call](15-On-call.md) —— 交接、升级、上下文传递
5. [16-Postmortem](16-Postmortem.md) —— 复盘、根因、行动项

### 路线 D：Agent 开发

1. [17-SpecKit与Agent开发](17-SpecKit与Agent开发.md) —— 用 constitution/spec/plan/tasks 开发 agent，组织混合团队协作

### 路线 E：Linux 服务运维

1. [18-Samba文件共享](18-Samba文件共享.md) —— SMB/CIFS、认证共享、Linux 权限、445/139、常见故障与安全基线

## 每篇的结构

1. 一句话看懂
2. 为什么需要它（真实场景）
3. 核心概念逐个讲（心智模型、图、表）
4. 它怎么工作 / 标准流程
5. 跟着做一遍（完整命令与配置、预期结果）
6. 常见误解与坑
7. 怎么做选择（取舍表）
8. 自测题与答案
9. 与相邻主题的关系 / 延伸阅读

## 和原版的关系

- 原版仓库：https://github.com/userzbb/personal-skills
- 这里不复制 skill 原文；所有示例与结论来自原版文档及对应官方概念，再重排、扩写解释。发现与官方文档冲突时，以官方文档和实际环境验证为准。
- 如果原版更新了，可以对照原版 diff 再同步本手册。
