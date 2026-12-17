# Docker 与 Podman 容器

> 面向运维工程师校招面试整理：概念原理 + 常用命令 + 配置示例 + 排错流程 + 高频面试问答 + 常见坑。  
> 适用环境：CentOS/Rocky/Ubuntu + Docker 20.10+/24+、Podman 4+。

---

## 一、容器是什么：核心原理

容器是操作系统级虚拟化：多个隔离的进程共享同一个宿主机内核，通过内核提供的隔离与限制机制实现“看起来像独立机器”的环境。容器本质是**被隔离的进程**，不是轻量虚拟机。

### 1.1 Namespace（命名空间）——隔离“看得见什么”

Linux namespace 让进程拥有独立的全局资源视图。Docker 默认启用的 namespace：

| Namespace | 隔离内容 | 典型表现 |
| --- | --- | --- |
| pid | 进程 ID | 容器内进程 PID 1，看不到宿主机其他进程 |
| net | 网络设备、协议栈、端口 | 容器有独立 IP、网卡、iptables、端口空间 |
| mnt | 挂载点与文件系统 | 容器看到自己的根文件系统 |
| uts | 主机名与域名 | 可独立设置 hostname |
| ipc | System V IPC、POSIX 消息队列 | 独立共享内存段 |
| user | 用户与组 ID 映射 | rootless 基础，容器内 root 映射为宿主机普通用户 |
| cgroup | cgroup 根视图 | 容器只能看到自己的 cgroup 层级 |
| time | 时钟偏移/启动时间（较新内核） | 可独立设置时间偏移 |

关键命令：

```bash
# 查看进程的 namespace
lsns
ls -l /proc/<pid>/ns/
# 手动用 unshare 进入隔离环境（理解原理）
unshare --pid --fork --mount-proc bash
unshare --net --fork bash
```

容易忽略的点：
- 容器隔离不彻底：同一内核，内核漏洞可逃逸；`/proc/sys`、`/dev` 等部分资源仍可能共享，需要按需挂载或屏蔽（如只读根文件系统、drop capabilities）。
- `--privileged` 会放开几乎全部设备与能力，等同宿主机 root，生产禁止随意使用。
- `--pid=host`、`--net=host`、`--ipc=host` 会共享对应 namespace，降低隔离性。

### 1.2 Cgroups（控制组）——限制“能用多少”

cgroup 负责资源计量与限制，Docker 通过 cgroup 实现 CPU、内存、IO、PID 数限制。

- cgroup v1：多层级，每个子系统独立挂载（`/sys/fs/cgroup/cpu`、`memory` 等）。
- cgroup v2：统一层级，单挂载点 `/sys/fs/cgroup`，文件 `cpu.max`、`memory.max` 等。现代发行版（RHEL 9+/Ubuntu 22.04+）默认 v2，Docker 20.10+ 支持。
- 常见参数对应：
  - `--cpus=1.5` → CPU 配额
  - `--cpu-shares=512` → 相对权重（仅竞争时生效）
  - `--cpuset-cpus="0-1"` → 绑定核
  - `-m 512m` → 内存硬限制，超限触发 OOM Killer
  - `--memory-swap` → 内存+swap 总限制
  - `--pids-limit=200` → 限制进程/线程数，防 fork 炸弹
  - `--blkio-weight` / `--device-read-bps` → IO 限制（v2 下部分映射为 io.max）

查看：

```bash
cat /sys/fs/cgroup/cgroup.controllers        # v2 可用控制器
docker stats --no-stream
systemd-cgtop
```

内存超限典型现象：容器退出码 `137`（128+9，SIGKILL），`docker inspect` 的 `State.OOMKilled=true`。

### 1.3 联合文件系统（UnionFS / OverlayFS）——分层镜像

镜像由多层只读层叠加而成，容器启动时在最上面加一个可写层（container layer）。写时复制（Copy-on-Write）：

- 读文件：从上层往下找，找到即返回。
- 修改文件：把文件从只读层复制到可写层再改（copy-up）。
- 删除文件：在可写层生成 whiteout 标记文件，不删除下层。
- 因此容器删除后，可写层数据丢失，必须用 volume 持久化。

常见驱动：
- `overlay2`（默认、推荐，需要内核 4.x+ 与 xfs 的 ftype=1 或 ext4）
- `fuse-overlayfs`（rootless 场景）
- `vfs`（兼容性兜底，性能差、占空间，不要用于生产）
- 旧驱动 `aufs`、`devicemapper` 已淘汰。

查看：

```bash
docker info | grep -i storage
docker image inspect nginx --format '{{.GraphDriver.Data}}'
```

### 1.4 chroot 与 pivot_root

- `chroot`：改变进程的根目录视图，是最早的“隔离”手段，但只是路径隔离，不隔离进程、网络、挂载，且 root 可逃逸。
- 容器运行时通常使用 `pivot_root` / `MS_MOVE`，把新 root 挂载点切换并卸载旧 root，防止进程通过旧根路径逃逸。
- 可以理解为：namespace + cgroups + chroot/pivot_root + capabilities/seccomp 共同组成“容器”。

### 1.5 Capabilities、Seccomp、AppArmor/SELinux

- Capabilities：把 root 特权拆分成细粒度能力（如 `NET_ADMIN`、`SYS_TIME`）。Docker 默认只给部分能力；`--cap-drop=ALL --cap-add=NET_BIND_SERVICE` 是最小权限写法。
- Seccomp：限制系统调用集合，Docker 默认 profile 禁用了约 40+ 危险 syscall。
- AppArmor / SELinux：强制访问控制。RHEL 系注意 SELinux 与 bind mount 的 `:z`/`:Z` 标签。

```bash
docker run --rm --cap-drop=ALL --cap-add=NET_BIND_SERVICE nginx
docker inspect --format '{{.HostConfig.CapDrop}} {{.HostConfig.CapAdd}}' <container>
```

---

## 二、容器 vs 虚拟机

| 对比项 | 容器 | 虚拟机 |
| --- | --- | --- |
| 隔离级别 | 进程级（namespace/cgroup） | 硬件虚拟化（Hypervisor） |
| 内核 | 共享宿主机内核 | 每个 VM 独立内核 |
| 启动速度 | 秒级甚至毫秒级 | 数十秒~分钟 |
| 资源开销 | 几乎无额外开销 | 每 VM 需完整 OS，内存/磁盘开销大 |
| 密度 | 单机可跑成百上千 | 单机几十台 |
| 安全性/隔离强度 | 较弱，内核共享 | 强，硬件隔离 |
| 迁移/镜像 | 镜像小、易分发 | 镜像大、迁移慢 |
| 适用场景 | 微服务、CI、弹性扩缩、无状态应用 | 强隔离多租户、异构 OS、遗留系统、内核定制 |

面试回答补充：容器不是“小虚拟机”，区别核心在**是否共享内核**；容器更偏向应用打包与交付单元，VM 更偏向基础设施隔离单元；生产中常组合使用（K8s 跑在 VM 上，VM 提供强隔离，容器提供部署效率）。Windows 容器需要 Windows 内核或 Hyper-V 隔离，Linux 容器不能直接在 Windows 内核上跑。

---

## 三、Docker 架构与组件

### 3.1 核心组件

- **docker CLI / client**：用户命令行，通过 REST API 与 daemon 通信（默认 `/var/run/docker.sock`，或 `DOCKER_HOST=tcp://...`）。
- **dockerd**：守护进程，管理镜像、容器、网络、卷、日志、API。
- **containerd**：行业标准容器运行时，负责镜像拉取/解压、容器生命周期管理。dockerd 创建容器后实际交给 containerd。
- **containerd-shim**：每个容器一个 shim 进程，作为容器进程的父进程，负责回收、stdio、让容器在 dockerd 重启后存活。
- **runc**：遵循 OCI Runtime 规范，真正调用 namespace/cgroup 创建容器进程；创建后退出。
- **docker-proxy**：端口映射在 userland 的代理进程（iptables DNAT 之外，用于本机回环等场景；userland-proxy 可关闭）。
- **libnetwork / CNM**：Docker 网络模型（bridge/host/overlay/macvlan 等）。
- **存储驱动**：overlay2 等，管理镜像层和容器可写层。
- **OCI 标准**：image spec + runtime spec，使镜像与运行时互通（Podman、containerd、CRI-O 都遵循）。

### 3.2 运行流程（docker run 发生了什么）

1. CLI 解析参数，调用 daemon API（`POST /containers/create`）。
2. daemon 检查本地是否有镜像，没有则去 registry 拉取（按 layer 校验 digest、并发下载、解压）。
3. 创建容器可写层，生成容器配置（rootfs、mount、network、cgroup、security）。
4. 调用 containerd 创建 task，containerd 启动 shim，shim 调用 runc。
5. runc 按 OCI spec 设置 namespace、cgroup、挂载、capabilities、seccomp，`execve` 启动 ENTRYPOINT/CMD，然后退出。
6. shim 接管容器进程的父子关系与 IO；容器退出后 shim 回传退出码给 containerd/dockerd。

---

## 四、安装与配置

### 4.1 安装（以 CentOS/Rocky 为例）

```bash
# 1. 卸载旧版本
sudo dnf remove -y docker docker-client docker-common docker-engine podman-docker

# 2. 添加 Docker CE 源
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# 国内可换阿里云镜像源
# sudo dnf config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

# 3. 安装
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 4. 启动
sudo systemctl enable --now docker
sudo systemctl status docker
docker version
docker info
```

Ubuntu：

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

普通用户使用 docker（加入 docker 组等于给了 root 级权限，注意风险）：

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### 4.2 daemon.json 配置

路径 `/etc/docker/daemon.json`，修改后 `systemctl reload docker` 或 `restart`（部分字段需 restart）。

```json
{
  "data-root": "/data/docker",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "live-restore": true,
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 65535, "Soft": 65535 }
  },
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://mirror.ccs.tencentyun.com"
  ],
  "insecure-registries": ["192.168.1.100:5000"],
  "dns": ["223.5.5.5", "8.8.8.8"],
  "iptables": true,
  "userland-proxy": false,
  "max-concurrent-downloads": 10,
  "max-concurrent-uploads": 5
}
```

常用字段说明：

| 字段 | 作用 |
| --- | --- |
| data-root | 镜像/容器/卷数据目录，默认 `/var/lib/docker`，迁移时先停服务再迁移并更新配置 |
| registry-mirrors | 镜像加速器，仅对 Docker Hub 生效；私有仓库需配 insecure-registries 或证书 |
| insecure-registries | 允许 HTTP 或自签证书的私有 registry |
| live-restore | daemon 重启时保持容器运行（不支持 swarm 模式） |
| exec-opts native.cgroupdriver=systemd | K8s 环境要求与 kubelet 一致，避免重复 cgroup 管理 |
| log-opts | 全局日志轮转，**只对新建容器生效** |
| default-ulimits | 默认 nofile/nproc 限制 |
| userland-proxy | 关闭后端口映射仅靠 iptables，减少进程，但某些回环场景可能受影响 |
| iptables | 是否管理 iptables 规则；与 firewalld 冲突时需谨慎 |
| bip / fixed-cidr | 自定义 docker0 网段，避免与内网冲突，如 `"bip": "172.30.0.1/16"` |

镜像加速也可通过 `/etc/docker/daemon.json` 配；Docker 24+ 若配了多个 mirror 会依次尝试，全部失败才回源（部分版本行为不同，需实测）。

### 4.3 网络与防火墙注意

- docker 默认创建 `docker0` 网桥和 `DOCKER`/`DOCKER-USER` 链，可能绕过 firewalld 的 INPUT 规则，导致“防火墙开了但容器端口照样能访问”。生产建议：
  - 端口只绑定 `127.0.0.1`：`-p 127.0.0.1:8080:80`
  - 在 `DOCKER-USER` 链做白名单
  - 或用 firewalld 的 `docker` zone、或关闭 `iptables: false` 自行管理（不推荐新手）
- 容器内默认 DNS 继承宿主机 `/etc/resolv.conf`，但宿主机使用 `127.0.0.53`（systemd-resolved）时 Docker 会特殊处理；容器在自定义网络内使用内嵌 DNS `127.0.0.11` 做服务名解析。
- 内核参数：`net.ipv4.ip_forward=1`、`bridge-nf-call-iptables=1`（K8s 必备）。

---

## 五、镜像与容器命令全集

### 5.1 镜像管理

```bash
# 搜索/拉取/查看
docker search nginx
docker pull nginx:1.25
docker pull registry.example.com/base/nginx:1.25
docker images                 # 列出本地镜像
docker image ls -a
docker image inspect nginx:1.25
docker history nginx:1.25     # 查看镜像分层历史
docker image prune -a         # 清理未被使用的镜像（-a 包括悬空以外的）

# 打标签与推送
docker tag nginx:1.25 registry.example.com/web/nginx:1.25
docker login registry.example.com -u admin -p ***
docker push registry.example.com/web/nginx:1.25
docker logout

# 导出/导入（注意区分）
docker save -o nginx.tar nginx:1.25          # 保存镜像（含层、元数据）
docker load -i nginx.tar                     # 导入镜像
docker export -o ct.tar <container>          # 导出容器文件系统快照（丢元数据/历史）
docker import ct.tar myimage:latest          # 导入为单层镜像
```

- `docker save` vs `docker export`：前者面向镜像，保留层与配置，适合离线分发；后者面向容器文件系统，丢失 CMD/ENV/分层历史，一般用于做基础镜像或取证。
- 离线迁移完整操作：`save` → 拷贝 → `load` → 重新 `tag` → `push`。

### 5.2 容器生命周期

```bash
docker run -d --name web -p 8080:80 -v /data/html:/usr/share/nginx/html:ro --restart=always nginx:1.25
docker ps -a                       # 查看所有容器
docker ps -q                       # 只输出 ID
docker start web
docker stop -t 30 web              # 默认 10s 后 SIGKILL
docker restart web
docker kill web                    # 默认 SIGKILL，可 -s SIGTERM
docker rm web                      # 删除已停止容器
docker rm -f web                   # 强制删除运行中容器
docker container prune             # 清理已停止容器
docker update --restart=no web     # 修改运行中容器重启策略（部分资源限制可更新）
```

`docker run` 高频参数：

| 参数 | 说明 |
| --- | --- |
| `-d` | 后台运行 |
| `--name` | 容器名（唯一） |
| `-p 8080:80` / `-p 127.0.0.1:8080:80/udp` | 端口映射，宿主机:容器 |
| `-P` | 随机映射 EXPOSE 端口 |
| `-e KEY=VALUE` / `--env-file` | 环境变量 |
| `-v` / `--mount` | 数据卷或绑定挂载 |
| `--network` | 指定网络，默认 bridge |
| `--restart` | no / on-failure[:N] / always / unless-stopped |
| `--rm` | 退出后自动删除 |
| `-it` | 交互 + TTY，调试常用 |
| `--entrypoint` | 覆盖 ENTRYPOINT |
| `-w` | 工作目录 |
| `-u` | 用户/UID |
| `--hostname` | 主机名 |
| `--add-host` | 追加 hosts 记录 |
| `--dns` | 自定义 DNS |
| `--init` | 用 tini 做 PID1，正确回收僵尸进程、转发信号 |
| `--memory` / `--cpus` / `--pids-limit` | 资源限制 |
| `--cap-add` / `--cap-drop` / `--privileged` | 能力控制 |
| `--read-only` / `--tmpfs` | 只读根文件系统 / 临时挂载 |
| `--log-driver` / `--log-opt` | 单容器日志配置 |
| `--health-cmd` 等 | 健康检查覆盖 |
| `--platform` | 指定架构，如 `linux/amd64` |
| `--label` | 标签，便于筛选与运维管理 |
| `--pull always` | 每次运行前拉取最新镜像 |

⚠注意：`-it` 与 `-d` 同时用时，容器退出可能不正常；脚本中慎用 `-t`（无 TTY 时可能报错 `the input device is not a TTY`）。

### 5.3 日志、exec、inspect、stats、events

```bash
# 日志
docker logs -f --tail 100 web
docker logs --since 10m --until 2026-01-01T10:00:00 web
docker logs -t web                 # 带时间戳
docker logs --details web

# 进入容器/执行命令
docker exec -it web bash            # 镜像无 bash 用 sh
docker exec web nginx -t
docker exec -u root web id
docker exec -e FOO=bar web env
docker attach web                   # 附着到容器主进程 stdio（Ctrl+C 可能导致容器退出，慎用）

# 查看详情
docker inspect web
docker inspect -f '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}' web
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
docker inspect -f '{{json .Mounts}}' web | jq
docker inspect -f '{{json .Config.Env}}' web | jq
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' web

# 统计与事件
docker stats                       # 实时资源使用
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.PIDs}}'
docker top web                     # 容器内进程树
docker port web                    # 端口映射
docker diff web                    # 容器可写层变更
docker events --since 1h --filter container=web
docker system df                   # 磁盘占用
docker system df -v
docker system prune -a --volumes   # 谨慎：清理无用镜像/容器/网络/卷
```

### 5.4 文件拷贝

```bash
docker cp web:/etc/nginx/nginx.conf ./nginx.conf
docker cp ./index.html web:/usr/share/nginx/html/index.html
docker cp web:/var/log/nginx ./logs
```

注意容器内目标父目录必须存在；`docker cp` 不适用于运行中正在写入的关键进程文件（可能复制到不一致数据）。

### 5.5 批量清理

```bash
docker container prune -f
docker image prune -f
docker volume prune -f
docker network prune -f
# 带过滤条件
docker image prune -a --filter "until=168h"
docker rm -f $(docker ps -aq --filter "status=exited")
```

---

## 六、Dockerfile 指令与最佳实践

### 6.1 指令全集

| 指令 | 作用与要点 |
| --- | --- |
| `FROM` | 基础镜像；`FROM x AS builder` 用于多阶段构建；`scratch` 空镜像 |
| `RUN` | 构建期执行命令并生成层；用 `&&` 合并减少层，末尾清理缓存 |
| `CMD` | 容器默认启动命令，可被 `docker run` 附加参数覆盖；只有最后一条生效；exec 形式更推荐（PID1 直接收信号） |
| `ENTRYPOINT` | 容器固定入口；exec 形式推荐；与 CMD 配合时 CMD 作为默认参数 |
| `ENV` | 设置环境变量，构建期与运行期都生效，会留在镜像元数据中（敏感信息不要写 ENV） |
| `ARG` | 构建参数，仅在构建期生效，`--build-arg` 传入；可在 FROM 前使用但需重新声明 |
| `LABEL` | 元数据标签，如 maintainer、version |
| `EXPOSE` | 声明端口（文档作用，不实际映射） |
| `VOLUME` | 声明匿名卷挂载点，镜像层之后的写入不保留在容器层；生产更推荐显式 `-v` 或 compose 管理 |
| `WORKDIR` | 工作目录，不存在会创建；后续 RUN/CMD/ENTRYPOINT 相对路径基于此 |
| `USER` | 切换运行用户（可 UID:GID），非 root 运行关键 |
| `COPY` | 复制本地文件，支持 `--chown`、`--chmod`；不自动解压（`.tar` 不会自动解压） |
| `ADD` | 类似 COPY，额外支持自动解压 tar、URL 下载（不推荐用 URL，不可控且无法校验）；优先 COPY |
| `HEALTHCHECK` | 定义健康检查命令，`--interval`、`--timeout`、`--start-period`、`--retries`；`HEALTHCHECK NONE` 禁用 |
| `SHELL` | 指定 shell 形式 RUN/CMD/ENTRYPOINT 使用的 shell |
| `STOPSIGNAL` | 容器停止时发送的信号，默认 SIGTERM |
| `ONBUILD` | 触发子镜像构建时执行的指令 |
| `MAINTAINER` | 已废弃，用 LABEL |

### 6.2 ENTRYPOINT vs CMD

```dockerfile
# 推荐写法：ENTRYPOINT 固定可执行程序，CMD 给默认参数
ENTRYPOINT ["nginx", "-g", "daemon off;"]
# 或
ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["nginx"]
```

| 组合 | ENTRYPOINT | CMD | 运行结果 |
| --- | --- | --- | --- |
| 仅 CMD | 无 | `["nginx"]` | 启动 nginx；`docker run img bash` 可覆盖为 bash |
| 仅 ENTRYPOINT | `["nginx"]` | 无 | 启动 nginx；额外参数追加到 nginx 后 |
| 两者都有 | `["nginx"]` | `["-g","daemon off;"]` | 默认启动 nginx；`docker run img -s reload` 替换 CMD 为 `-s reload` |
| 无 | 无 | 无 | 基础镜像继承；scratch 无则报错 |

- Shell 形式（`CMD nginx -g "daemon off;"`）会以 `/bin/sh -c` 启动，PID1 是 sh，信号无法直接传给 nginx，可能导致 `docker stop` 等待 10s 后强杀。必须用 exec 形式（JSON 数组）。
- 覆盖 ENTRYPOINT 只能用 `docker run --entrypoint`。

### 6.3 多阶段构建

```dockerfile
# 阶段一：构建
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /app/server ./cmd/server

# 阶段二：运行
FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app
COPY --from=builder /app/server /app/server
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app/server"]
```

好处：构建工具链不进入运行镜像，镜像从 800MB+ 降到 10~20MB，攻击面小，层更少。前端 Node 构建同理：`node:20 AS builder` → `nginx:alpine` 只拷贝 `dist`。

### 6.4 层缓存机制与优化

Docker 对每条 `RUN/COPY/ADD` 检查缓存：只要指令文本和上游层未变，就复用缓存；一旦某层失效，其后所有层全部重建。

- 先 COPY 依赖清单并安装依赖，再 COPY 源码：`COPY package.json package-lock.json ./` → `RUN npm ci` → `COPY . .`。改源码不会重装依赖。
- 合并 RUN：`RUN dnf install -y nginx && dnf clean all && rm -rf /var/cache/dnf`。
- 不要 `RUN yum update` 无版本基线；需要固定版本便于复现。
- 利用 BuildKit 缓存挂载（BuildKit 默认开启）：

```dockerfile
RUN --mount=type=cache,target=/root/.cache/go-build go build -o /app/server .
RUN --mount=type=cache,target=/var/cache/dnf dnf install -y nginx
```

- `docker build --no-cache` 强制不用缓存；`--cache-from` 拉远端缓存镜像（CI 场景）。
- 注意 `ARG` 值会参与缓存键；`ENV` 值变化也会使后续层失效。

### 6.5 .dockerignore

构建上下文会整体发送给 daemon，太大或含敏感文件会拖慢构建甚至泄密。`.dockerignore` 语法类似 `.gitignore`，同时支持 `!` 排除反选：

```gitignore
.git
.gitignore
node_modules
dist
*.log
.env
.env.*
**/.DS_Store
docker-compose*.yml
__pycache__
*.pyc
```

### 6.6 非 root 运行与 HEALTHCHECK

```dockerfile
FROM alpine:3.20
RUN addgroup -S app && adduser -S -G app app \
    && apk add --no-cache curl
WORKDIR /app
COPY --chown=app:app app /app/app
USER app
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=20s --retries=3 \
  CMD curl -fsS http://127.0.0.1:8080/health || exit 1
ENTRYPOINT ["/app/app"]
```

- 非 root 无法绑定 <1024 端口，容器内可改用 8080 再映射。
- HEALTHCHECK 状态在 `docker ps` 显示 `healthy/unhealthy`，`docker inspect .State.Health` 查看历史；Compose 可用 `depends_on: condition: service_healthy`。
- `start-period` 给应用启动预热时间，期间失败不计入 retries。

### 6.7 完整最佳实践清单

1. 固定基础镜像版本/摘要（`nginx:1.25.4-alpine` 或 `@sha256:...`），避免 `latest` 漂移。
2. 减少层数、清理包管理器缓存、合并 RUN。
3. 多阶段构建 + 精简基础镜像（alpine/distroless）。
4. 使用 `.dockerignore`。
5. 非 root 用户运行 + 只读根文件系统 + 最小 capabilities。
6. 敏感信息用 build secret 或运行时环境变量/secret 注入，禁止硬编码进镜像层。
7. 一个容器一个主进程；日志输出到 stdout/stderr，不写文件（交给日志驱动）。
8. 正确处理 PID1 信号：exec 形式入口，或使用 `--init`/tini。
9. 添加 HEALTHCHECK（或由 K8s probe 负责）。
10. 显式 VOLUME 与数据持久化方案。
11. 构建可复现：锁定依赖、`--pull`、CI 中按 git sha 打 tag。
12. 定期扫描漏洞：`docker scout cves`、Trivy、Grype。

```bash
# BuildKit 相关
DOCKER_BUILDKIT=1 docker build -t web:1.0 .
docker buildx build --platform linux/amd64,linux/arm64 -t registry/web:1.0 --push .
docker build --build-arg VERSION=1.0 --secret id=npmrc,src=$HOME/.npmrc -t web .
```

---

## 七、数据卷与持久化

### 7.1 三种挂载方式

| 方式 | 语法 | 特点 | 适用 |
| --- | --- | --- | --- |
| volume（命名卷/匿名卷） | `-v mydata:/data` 或 `--mount type=volume,src=mydata,dst=/data` | Docker 管理，位于 data-root/volumes，跨容器共享方便，性能好，可备份 | 数据库、应用数据 |
| bind mount | `-v /host/path:/data` 或 `--mount type=bind,src=/host/path,dst=/data` | 直接映射宿主机路径，依赖宿主机目录权限/SELinux | 配置文件、开发代码、日志目录 |
| tmpfs | `--tmpfs /run:size=64m` 或 `--mount type=tmpfs,dst=/tmp` | 内存文件系统，容器停止即丢 | 临时文件、敏感缓存 |

```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune
```

- 命名卷首次挂载到非空目录时，会把镜像内该目录内容复制进卷（bind mount 不会）。
- 多个容器可挂载同一卷；并发写需应用自身保证一致性。
- bind mount 宿主机目录不存在时，Docker 会以 root 创建空目录；建议提前创建并设置权限。
- SELinux 环境：`:z` 共享标签，`:Z` 私有标签，如 `-v /data:/data:Z`；否则容器内可能 Permission denied。
- `:ro` 只读挂载；`:rw` 默认。
- 备份命名卷：

```bash
docker run --rm -v mydata:/from -v /backup:/to alpine tar czf /to/mydata-$(date +%F).tar.gz -C /from .
# 恢复
docker run --rm -v mydata:/to -v /backup:/from alpine tar xzf /from/mydata-2026-01-01.tar.gz -C /to
```

常见坑：
- 容器删除后匿名卷仍残留在 `/var/lib/docker/volumes`，占用磁盘，需 `docker volume prune`。
- 数据库开启 `VOLUME /var/lib/mysql` 后，若未显式挂载，数据进入匿名卷；重建容器若未复用卷会“数据丢失”。
- bind mount 覆盖容器内目录会导致原内容不可见（如挂载空目录到 `/etc/nginx/conf.d` 使默认配置消失）。

---

## 八、网络

### 8.1 网络模式

| 模式 | 命令 | 原理 | 场景 |
| --- | --- | --- | --- |
| bridge（默认） | `--network bridge` | 通过 docker0 网桥 + veth pair + NAT，容器有独立 IP | 默认单机容器互通、端口映射 |
| 自定义 bridge | `docker network create mynet` | 同 bridge，但提供内嵌 DNS，可用容器名解析，隔离性更好 | 推荐替代默认 bridge 做服务编排 |
| host | `--network host` | 共享宿主机网络命名空间，无 veth/NAT，性能最好 | 高性能、需要宿主机端口直通、监控 agent |
| none | `--network none` | 只有 lo，无网络 | 纯计算、安全隔离、离线任务 |
| container | `--network container:<name>` | 共享另一个容器网络命名空间 | sidecar 类场景（较少用） |
| overlay | `docker network create -d overlay` | 跨主机 VXLAN 网络，依赖 Swarm | Swarm 集群（K8s 用 CNI 不用此） |
| macvlan | `docker network create -d macvlan --subnet ... --gateway ... -o parent=eth0` | 容器直接获得二层 MAC 与局域网 IP | 需要容器像物理机一样接入二层网络（注意宿主与容器通信问题） |

```bash
docker network ls
docker network create -d bridge --subnet 172.28.0.0/16 --gateway 172.28.0.1 mynet
docker network inspect mynet
docker network connect mynet web
docker network disconnect mynet web
docker network rm mynet
docker network prune
```

自定义网络内 DNS 解析容器名与别名：

```bash
docker run -d --name db --network mynet mysql:8
docker run --rm --network mynet alpine nslookup db
```

### 8.2 端口映射原理

`-p 8080:80` 实际在宿主机 `DOCKER` 链写入 DNAT 规则，把访问宿主机 8080 的流量转到容器 IP:80；`docker-proxy` 额外监听宿主机端口，处理回环/本机访问的兼容问题。

```bash
iptables -t nat -S DOCKER
docker port web
```

注意：
- 端口映射只支持宿主机一个端口对应一个容器端口，多次映射用多个 `-p`（不能“负载均衡”）。
- `-P` 随机映射已 EXPOSE 的端口。
- host 网络不需要 `-p`，且 `-p` 会被忽略。
- 容器之间通过自定义网络直接容器 IP:端口通信，不需要暴露到宿主机。

### 8.3 网络排错

```bash
# 1. 查看容器网络配置与 IP
docker inspect -f '{{json .NetworkSettings.Networks}}' web | jq
# 2. 进入容器测试 DNS、连通性
docker exec -it web sh
cat /etc/resolv.conf
getent hosts db
ping -c 2 172.28.0.2
nc -zv db 3306
curl -v http://api:8080/health
# 3. 宿主机抓包/看 veth
ip a | grep veth
tcpdump -i any -nn port 8080
# 4. iptables
iptables -t nat -L DOCKER -n -v
```

常见原因：容器不在同一网络；默认 bridge 不支持容器名解析；容器内无 ping/curl 工具（换 busybox 或安装）；端口监听在 127.0.0.1 导致仅容器内可达；SELinux/防火墙；网段与内网冲突；MTU 不一致（overlay/VXLAN 场景，常见需调 1400）。

---

## 九、Docker Compose

### 9.1 语法示例

Compose v2 使用 `docker compose` 插件（旧版 `docker-compose` 独立二进制，v1 已停止维护）。文件默认名 `compose.yaml`/`docker-compose.yml`。

```yaml
services:
  web:
    image: nginx:1.25-alpine
    container_name: web
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - html:/usr/share/nginx/html
    environment:
      TZ: Asia/Shanghai
    depends_on:
      api:
        condition: service_healthy
    networks:
      - appnet
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 10s
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "3"

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
      args:
        VERSION: "1.0"
    image: registry.example.com/app/api:1.0
    env_file:
      - .env
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8080/health || exit 1"]
      interval: 10s
      retries: 5
    networks:
      - appnet

  db:
    image: mysql:8.0
    command: --default-authentication-plugin=mysql_native_password
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: app
      TZ: Asia/Shanghai
    volumes:
      - dbdata:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - appnet

volumes:
  html:
  dbdata:

networks:
  appnet:
    driver: bridge
```

### 9.2 常用命令

```bash
docker compose up -d                 # 创建并后台启动
docker compose up -d --build         # 重新构建镜像后启动
docker compose down                  # 停止并删除容器/网络（卷默认保留）
docker compose down -v               # 连同命名卷一起删除（数据会丢）
docker compose ps
docker compose logs -f --tail 100 web
docker compose restart web
docker compose stop / start
docker compose exec web sh
docker compose run --rm web nginx -t
docker compose pull
docker compose build --no-cache
docker compose config                # 校验并展开最终配置
docker compose -f compose.prod.yml up -d
docker compose -p myproject up -d    # 指定项目名，默认取目录名
```

常见坑：
- `depends_on` 默认只保证启动顺序，不保证服务可用；用 `condition: service_healthy` 或应用重试。
- 项目名决定容器/网络/卷前缀，改变目录名或 `-p` 会导致“看起来数据丢了”（实际是新卷）。
- 修改 `image`/`environment` 后需 `up -d` 重建；仅 `restart` 不应用新配置。
- `.env` 与 `env_file` 区别：`.env` 用于 compose 文件变量替换（`${VAR}`），`env_file` 注入容器环境。
- `version:` 顶层字段在 Compose Spec 中已废弃，可省略。

---

## 十、资源限制、重启策略、日志驱动

### 10.1 资源限制

```bash
docker run -d --name app \
  --cpus=1.5 \
  --cpu-shares=512 \
  --cpuset-cpus="0-1" \
  --memory=512m --memory-swap=1g \
  --memory-reservation=256m \
  --pids-limit=200 \
  --ulimit nofile=65535:65535 \
  nginx
```

- `--memory-swap` 必须 ≥ `--memory`；`-1` 表示不限 swap；不指定时默认与 memory 相同（等于无额外 swap）。
- `--memory-reservation` 软限制，内存紧张时回收。
- 内存超限容器被杀：`docker inspect -f '{{.State.OOMKilled}}' <c>` 为 true，退出码 137；`dmesg | grep -i oom` 可确认。
- CPU 超限不会杀进程，只是节流（throttling），表现为延迟升高；`--cpus` 是配额，`--cpu-shares` 只是相对权重。
- Java 容器需注意旧版本 JDK 可能读到宿主机内存而看不到 cgroup 限制；JDK 10+ 默认容器感知，旧版加 `-XX:+UseContainerSupport` 或 `-XX:MaxRAMPercentage`。

### 10.2 重启策略

| 策略 | 行为 |
| --- | --- |
| no（默认） | 不自动重启 |
| on-failure[:N] | 非 0 退出时重启，最多 N 次；也包含 daemon 重启 |
| always | 无论退出原因都重启；手动 `docker stop` 后 daemon 重启也会拉起 |
| unless-stopped | 类似 always，但手动停止后 daemon 重启不会拉起 |

注意：`docker stop` 的停止状态与重启策略交互；对于容器内命令错误立即退出，`always` 会疯狂重启，需配合日志和退避观察。生产更多用 systemd 或 K8s 管理。

### 10.3 日志驱动

- 默认 `json-file`，日志写宿主机 `/var/lib/docker/containers/<id>/<id>-json.log`，**默认不轮转，会撑爆磁盘**。
- 推荐全局配置 `max-size`/`max-file`，或设置 `log-driver: local`（rhel 推荐，默认按大小轮转）。
- 其他：`journald`（进 systemd journal，用 journalctl 查看）、`syslog`、`fluentd`、`awslogs`、`gelf`、`none`。
- 注意：日志驱动配置只对新建容器生效；修改全局配置后必须重建容器。
- 应用应把日志打到 stdout/stderr，而不是容器内文件；若写文件，需要配合挂载卷和 logrotate，否则容器层持续增长。

```bash
docker inspect -f '{{.HostConfig.LogConfig}}' web
docker logs web 2>&1 | head
# 紧急清理某容器日志（不建议直接 rm 打开中的文件，需 truncate）
truncate -s 0 /var/lib/docker/containers/<cid>/<cid>-json.log
```

---

## 十一、容器内排错

### 11.1 标准排错流程

1. **看状态与退出码**：`docker ps -a`、`docker inspect -f '{{.State}}' <c>`。
2. **看日志**：`docker logs --tail 200 <c>`；注意应用可能写到文件而非 stdout。
3. **看事件**：`docker events --since 30m`。
4. **进容器**：`docker exec -it <c> sh`（容器已退出则 `docker run -it --entrypoint sh <image>` 或 `docker commit` 后调试，不推荐）。
5. **看配置**：环境变量、挂载、网络、restart、资源限制。
6. **看资源**：`docker stats`、OOM、磁盘 inode、ulimit。
7. **看宿主机**：`dmesg`、`journalctl -u docker`、`iptables`、`df -h`/`df -i`。

### 11.2 退出码

| 退出码 | 含义 | 常见原因 |
| --- | --- | --- |
| 0 | 正常退出 | 命令执行完；后台服务需前台运行 |
| 1 | 应用错误 | 配置错误、端口占用、依赖未就绪 |
| 126 | 命令不可执行 | 无执行权限或文件损坏 |
| 127 | 命令未找到 | 入口脚本不存在、PATH 问题、shebang 错误 |
| 128+N | 被信号 N 杀死 | 143=TERM，137=KILL（OOM/强杀），139=SEGV |
| 255 | 容器启动失败/应用自定义 | 配置解析失败等 |

### 11.3 DNS 与网络不通

- 默认 bridge 无 DNS，容器间只能用 IP 或 `--link`（已废弃）；用自定义网络通过容器名解析。
- `/etc/resolv.conf` 出现 `127.0.0.11` 是 Docker 内嵌 DNS；若 `ndots`/search domain 导致解析慢，检查 `dns` 配置。
- 宿主机使用 systemd-resolved：容器内 127.0.0.53 不可达，Docker 会改写；若手动配 `dns: 127.0.0.53` 会失败。
- 容器访问外网失败：检查 `ip_forward`、iptables MASQUERADE、宿主机代理、DNS。公司网络需代理时可传 `HTTP_PROXY` 环境变量。
- 容器访问宿主机服务：用 `host.docker.internal`（Linux 需 `--add-host=host.docker.internal:host-gateway`）或 docker0 网关 IP，或 `--network host`。

```bash
docker run --rm --add-host=host.docker.internal:host-gateway alpine ping -c1 host.docker.internal
```

### 11.4 磁盘占满

```bash
df -h; df -i
docker system df -v
du -sh /var/lib/docker/*
# 常见位置
# /var/lib/docker/containers/*/*-json.log   容器日志
# /var/lib/docker/overlay2                   镜像层与容器可写层
# /var/lib/docker/volumes                    命名卷
# /var/lib/docker/tmp                        build 临时文件
```

处理：
1. 清理停止容器、悬空镜像、无用卷、构建缓存：`docker system prune -a --volumes`（⚠ 确认数据）；`docker builder prune`。
2. 日志截断 + 配置轮转后重建容器。
3. 迁移 data-root 到大盘（停 docker → rsync → 改 daemon.json → 启动）。
4. 检查容器内写文件是否未清理/未挂载到外部。

---

## 十二、常见生产问题

### 12.1 时区问题

- 容器默认 UTC，日志时间比北京时间差 8 小时。
- 解决：
  - 运行参数：`-e TZ=Asia/Shanghai`
  - 挂载：`-v /etc/localtime:/etc/localtime:ro -v /etc/timezone:/etc/timezone:ro`
  - 镜像构建：`ENV TZ=Asia/Shanghai` + `RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone`（alpine 需先装 tzdata）
- 注意只设 TZ 对不读取 TZ 的旧程序无效；Java 用 `-Duser.timezone=Asia/Shanghai`。

### 12.2 中文乱码

- 基础镜像（尤其 alpine）缺中文字符体与 locale。
- 解决：`ENV LANG=C.UTF-8 LC_ALL=C.UTF-8`；debian/ubuntu 安装 `locales` 与 `fonts-noto-cjk`（如需要）；alpine 安装 `tzdata`、`font-noto-cjk`（中文渲染场景）。多数服务端应用仅需 UTF-8 locale。

### 12.3 文件句柄限制

- 容器继承 daemon 默认 ulimit（常为 1024），高并发报 `too many open files`。
- 解决：`--ulimit nofile=65535:65535`；daemon.json `default-ulimits`；compose `ulimits`。同时注意 systemd 的 `LimitNOFILE`（dockerd 由 systemd 启动时）。
- 内核级 `fs.file-max`、`fs.inotify.max_user_instances` 也需关注（inotify 耗尽表现为 `insufficient inotify watch`）。

### 12.4 日志过大

- 见日志驱动章节：全局 `max-size`/`max-file`，只对新建容器生效；已有容器可修改 daemon 配置后重建，或临时 truncate。
- 应用不写日志到容器内文件；如必须写，使用绑定的日志目录 + logrotate + `copytruncate`。

### 12.5 数据丢失

根因高发：
1. 数据写在容器可写层，未挂载 volume，`docker rm`/重建后丢失。
2. `docker compose down -v` 删除命名卷。
3. bind mount 宿主机目录被覆盖/误删，或容器以 root 写文件导致权限混乱。
4. 数据库未做备份，卷损坏/误操作。
5. `docker system prune --volumes`。
6. 镜像重新构建后用 `docker run` 新容器挂载匿名卷，旧匿名卷未复用。

规范：有状态服务必须显式命名卷并定期备份；生产将数据放外部存储/独立数据库；变更前备份；使用编排工具管理卷生命周期。

### 12.6 容器启动后立即退出

- 主进程是后台服务（如 `nginx` 未加 `daemon off;`、`systemctl` 在容器内不可用）；容器需要前台进程。
- 命令拼写错、脚本无执行权限、shebang 指向不存在的 shell（如 `#!/bin/bash` 但 alpine 无 bash）。
- 配置错误、端口被占用、连不上依赖。
- `docker run` 覆盖了 ENTRYPOINT/CMD。
- 排查：去掉 `-d` 直接前台运行看输出；`docker run -it --entrypoint /bin/sh img` 进去手动执行入口脚本。

### 12.7 PID 1 与僵尸进程

- 容器内第一个进程是 PID1，需要负责回收孤儿进程。应用若作为 PID1 不回收子进程，会产生僵尸进程。
- Linux 对 PID1 忽略未注册 handler 的信号（SIGTERM/SIGINT），所以 shell 脚本入口可能收不到 SIGTERM 导致 `docker stop` 等 10s 才 KILL。
- 解决：入口用 `exec` 启动主进程（`exec "$@"`）；或 `docker run --init`；镜像装 tini 作 ENTRYPOINT。

```dockerfile
ENTRYPOINT ["/docker-entrypoint.sh"]
# docker-entrypoint.sh 末尾
exec "$@"
```

---

## 十三、私有仓库 Registry

### 13.1 部署 registry:2

```yaml
# docker-compose.yml
services:
  registry:
    image: registry:2
    restart: always
    ports:
      - "5000:5000"
    environment:
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /var/lib/registry
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry Realm
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
    volumes:
      - /data/registry:/var/lib/registry
      - ./auth:/auth
    labels:
      - "traefik.enable=false"
```

启用 basic auth：

```bash
docker run --rm --entrypoint htpasswd httpd:2 -Bbn admin 'StrongPass' > auth/htpasswd
```

配置 HTTP 或自签证书：客户端 daemon.json 加 `"insecure-registries": ["192.168.1.100:5000"]`，或把 CA 放入 `/etc/docker/certs.d/192.168.1.100:5000/ca.crt`（HTTPS）。

```bash
docker tag nginx:1.25 192.168.1.100:5000/nginx:1.25
docker login 192.168.1.100:5000
docker push 192.168.1.100:5000/nginx:1.25
curl -u admin:pass http://192.168.1.100:5000/v2/_catalog
curl -u admin:pass http://192.168.1.100:5000/v2/nginx/tags/list
```

生产建议：Harbor（带 UI、RBAC、复制、扫描、清理策略）替代原生 registry；镜像命名规范 `registry/项目/服务:版本`；定期 GC：`registry garbage-collect /etc/docker/registry/config.yml`（需只读或停写，注意慎删 manifest 引用）。

### 13.2 registry 镜像清理

DEI（docker-registry-cli）或 Harbor API、Harbor 自带清理策略。原生 registry 删除需先删 tag 再 GC，且 `delete.enabled: true`。

---

## 十四、Docker 安全基础

1. **最小镜像**：alpine/distroless/scratch，减少 CVE 面；不用来源不明镜像。
2. **非 root 运行**：`USER` 指令 + `--user`；只读根文件系统 `--read-only` + `--tmpfs /tmp`。
3. **最小权限**：`--cap-drop=ALL` 按需 `--cap-add`；禁用 `--privileged`；`--security-opt no-new-privileges:true`。
4. **隔离增强**：seccomp 默认 profile 不关；AppArmor/SELinux 启用；不要挂载 `/var/run/docker.sock` 进容器（等于给宿主机 root）。
5. **镜像扫描与签名**：Trivy/Grype/Clair；cosign 签名；Docker Content Trust（`DOCKER_CONTENT_TRUST=1`）。
6. **网络**：只暴露必要端口，默认不公开；使用自定义网络；宿主防火墙在 `DOCKER-USER` 链控制。
7. **敏感信息**：不在 Dockerfile/ENV/镜像层写密码密钥；用运行时 secret、Docker secrets（Swarm）或 K8s Secret/Vault；`docker history` 能还原 ENV 和部分 ARG。
8. **宿主机加固**：docker.sock 仅 root 可访问；限制 docker 组人员；定期更新 Docker/内核；审计 `docker events`；cgroup v2 + user namespace remapping（`userns-remap`）。
9. **日志与监控**：集中日志、异常容器行为告警、资源异常检测。
10. **漏洞响应**：建立镜像基线、重建更新、滚动替换。

---

## 十五、Podman 与 Docker

### 15.1 区别总览

| 维度 | Docker | Podman |
| --- | --- | --- |
| 架构 | client-server，需 dockerd 常驻 | 无 daemon，直接 fork/exec 容器（daemonless） |
| root 权限 | 默认 root daemon；rootless 需配置 | 原生支持 rootless，普通用户即可跑容器 |
| 命令兼容 | `docker` | 大部分 `docker` 命令直接替换为 `podman`（兼容 alias） |
| 编排 | docker compose / swarm | podman-compose / Quadlet（systemd 生成单元）/ Pods |
| 容器组 | 无原生 pod（compose 可模拟） | 原生 pod 概念，共享网络/IPC，类似 K8s pod |
| 镜像构建 | docker build（BuildKit） | buildah（`podman build` 封装 buildah），无需 daemon |
| 镜像搬运 | save/load | skopeo（直接 registry↔registry、本地↔registry，无需拉全量） |
| 系统集成 | systemd 单元需手写 | `podman generate systemd` / Quadlet 自动生成 |
| 安全性 | daemon 以 root 运行，docker.sock 高风险 | 无 root daemon；rootless 用用户 namespace，攻击面小 |
| 守护进程故障影响 | dockerd 挂会影响容器管理/可能影响容器 | 无单点 daemon；每个容器独立 |
| 生态/编排 | 成熟，K8s 早期使用 dockershim，现用 containerd/CRI-O | RHEL 默认；与 K8s/CRI-O 同源（都遵循 OCI） |
| 日志 | json-file/journald 等，`docker logs` | journald 默认（rootless 用 file），`podman logs` |

面试要点：Docker 的“daemon 依赖”既是优势（集中管理、API、网络/卷自动化）也是安全/单点隐患；Podman 更贴合 systemd 与安全基线。K8s 从 1.24 起移除 dockershim，直接使用 CRI（containerd/CRI-O），但 Docker 构建的镜像仍遵循 OCI，完全兼容。

### 15.2 Podman 常用命令

```bash
# 安装
sudo dnf install -y podman podman-compose

podman run -d --name web -p 8080:80 nginx:alpine
podman ps -a
podman logs web
podman exec -it web sh
podman images
podman pull nginx:alpine
podman build -t myapp:1.0 .
podman push myapp:1.0 registry.example.com/myapp:1.0
podman inspect web
podman stats
podman rm -f web
podman rmi myapp:1.0
podman volume ls
podman network ls
podman system prune -a
```

Pod 与系统服务：

```bash
# Pod 管理
podman pod create --name mypod -p 8080:80
podman run -d --pod mypod --name web nginx
podman pod ps
podman pod stop mypod

# 生成 systemd 单元（旧方式）
podman generate systemd --new --name web > ~/.config/systemd/user/container-web.service
systemctl --user daemon-reload
systemctl --user enable --now container-web

# Quadlet（推荐，Podman 4.4+）
mkdir -p ~/.config/containers/systemd
cat > ~/.config/containers/systemd/web.container <<'EOF'
[Unit]
Description=Web container
[Container]
Image=nginx:1.25-alpine
PublishPort=8080:80
Volume=/data/html:/usr/share/nginx/html:ro
[Service]
Restart=always
[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user start web
```

Rootless 注意：
- 普通用户无法绑定 <1024 端口，需 `net.ipv4.ip_unprivileged_port_start=80` 或改用高位端口。
- 依赖 `fuse-overlayfs`、`slirp4netns`/`pasta`（4.x 用 pasta）、`newuidmap`/`newgidmap`（`/etc/subuid`、`/etc/subgid`）。
- cgroup v2 对 rootless 资源限制更好；`podman info` 可看 rootless 支持。
- 容器内 root 映射到宿主机普通用户（user namespace），挂载卷权限需注意 uid 映射。

### 15.3 buildah 与 skopeo

- **buildah**：无 daemon 的镜像构建工具，可脚本化构建（Dockerfile 或命令式 `buildah bud`/`buildah from`/`buildah run`/`buildah commit`）。`podman build` 内部调用 buildah。
- **skopeo**：镜像搬运/检查工具，不下载全部层到本地即可操作：
  ```bash
  skopeo inspect docker://registry.example.com/nginx:alpine
  skopeo copy docker://nginx:alpine docker://registry.example.com/nginx:alpine
  skopeo copy docker://nginx:alpine dir:/tmp/nginx-image
  skopeo sync --src yaml --dest dir images.yaml /tmp/mirror
  skopeo delete docker://registry.example.com/old:tag
  ```
- 三者关系：Buildah 构建 → Podman 运行 → Skopeo 搬运/检查，均属 containers 项目、遵循 OCI，无需 daemon。

---

## 十六、命令速查表

### 镜像

| 操作 | 命令 |
| --- | --- |
| 拉取 | `docker pull nginx:1.25` |
| 列镜像 | `docker images` |
| 查看详情 | `docker inspect nginx:1.25` |
| 历史层 | `docker history nginx:1.25` |
| 打标签 | `docker tag src dst` |
| 推送 | `docker push repo/img:tag` |
| 保存/加载 | `docker save -o x.tar img` / `docker load -i x.tar` |
| 删除 | `docker rmi img` / `docker image prune -a` |
| 构建 | `docker build -t img:tag .` |

### 容器

| 操作 | 命令 |
| --- | --- |
| 运行 | `docker run -d --name c -p 8080:80 -v d:/data -e TZ=Asia/Shanghai img` |
| 列表 | `docker ps -a` |
| 启停 | `docker start/stop/restart/kill c` |
| 删除 | `docker rm -f c` |
| 日志 | `docker logs -f --tail 100 c` |
| 进入 | `docker exec -it c sh` |
| 拷贝 | `docker cp c:/path ./` |
| 资源 | `docker stats --no-stream` |
| 详情 | `docker inspect c` |
| 进程 | `docker top c` |
| 文件变更 | `docker diff c` |
| 事件 | `docker events --since 1h` |
| 更新重启策略 | `docker update --restart=always c` |

### 清理

```bash
docker system df -v
docker system prune -a --volumes
docker container prune
docker image prune -a
docker volume prune
docker network prune
docker builder prune
```

### Compose

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f svc
docker compose down [-v]
docker compose exec svc sh
docker compose config
```

---

## 十七、高频面试题与答案

**Q1：容器和虚拟机有什么区别？容器为什么快？**  
容器共享宿主机内核，隔离的是进程（namespace/cgroup），没有硬件虚拟化和完整 guest OS 启动开销，所以启动秒级、资源开销小；VM 通过 Hypervisor 虚拟硬件、每台有独立内核与 OS，隔离更强但更重。容器快还因为镜像分层复用与写时复制。

**Q2：Docker 的架构组成？docker run 的执行流程？**  
Client → dockerd（API、镜像/网络/卷管理）→ containerd → shim → runc（按 OCI 规范创建 namespace/cgroup 并 exec 进程）。run 时先检查/拉镜像，创建可写层，配置网络挂载与安全，再交给 containerd 启动。

**Q3：namespace 和 cgroup 分别做什么？**  
namespace 做资源视图隔离（pid/net/mnt/uts/ipc/user/cgroup），cgroup 做资源使用限制与计量（CPU、内存、IO、PID）。前者决定“看得见什么”，后者决定“能用多少”。

**Q4：镜像分层和写时复制是什么？容器删除后数据为什么丢？**  
镜像由只读层叠加，容器在其上多一个可写层。修改文件时 copy-up 到可写层，删除用 whiteout。容器删除时可写层被删，所以数据丢失；持久化要用 volume 或 bind mount。

**Q5：ENTRYPOINT 和 CMD 的区别？**  
ENTRYPOINT 是固定入口，CMD 是默认参数/命令。CMD 可被 `docker run` 参数覆盖，ENTRYPOINT 只能 `--entrypoint` 覆盖。两者都用 exec 形式（JSON）避免 shell 吞信号。CMD 在 Dockerfile 中多条只有最后一条生效。

**Q6：多阶段构建的好处？**  
构建环境与运行环境分离，运行镜像只包含产物和必要运行时，体积小、层少、攻击面小、构建缓存更可控；CI 构建更快、推送更省流量。

**Q7：如何减小镜像体积？**  
选精简基础镜像（alpine/distroless）；多阶段构建；合并 RUN 并清理缓存；`.dockerignore` 排除无关文件；删除不需要的包/文档；避免把源码和构建工具带入运行阶段；使用 `--mount=type=cache` 不把缓存写进层。

**Q8：Docker 层缓存怎么工作？如何利用？**  
每条构建指令与上游层内容决定缓存键，命中则复用；一旦某层变化，后续层全部失效。把变化频率低的放前面（依赖清单先 COPY 并安装，再 COPY 源码），减少无效重建；`--no-cache` 可强制重建，`--cache-from` 可在 CI 复用远端缓存。

**Q9：Docker 网络模式有哪些？默认 bridge 和自定义 bridge 区别？**  
bridge/host/none/container/overlay/macvlan。默认 bridge 无内嵌 DNS，容器间只能用 IP，隔离性弱；自定义 bridge 提供 127.0.0.11 内嵌 DNS，支持容器名/别名解析，可自定义子网，推荐使用。host 共享宿主网络，无 NAT 性能好但端口冲突；none 仅 lo；overlay 跨主机（Swarm）；macvlan 让容器接入二层网络。

**Q10：端口映射原理？为什么开了防火墙还能访问容器端口？**  
Docker 通过 iptables DNAT 将宿主机端口转到容器 IP 端口，并在 FORWARD 链放行；流量经过 PREROUTING/FORWARD 而不经过 INPUT，所以 firewalld 的 INPUT 规则可能拦不住。可用绑定 127.0.0.1、DOCKER-USER 链、firewalld docker zone 解决。

**Q11：volume 和 bind mount 区别？**  
volume 由 Docker 管理（/var/lib/docker/volumes），可移植、可备份、跨容器共享、性能好，首次挂载会初始化镜像目录内容；bind mount 直接映射宿主机目录，便于改配置/看日志，但依赖宿主机目录和权限、SELinux，空目录会覆盖容器目录。

**Q12：容器退出码 137、143、127 分别是什么？**  
137=128+9 SIGKILL，常见 OOM 或 `docker kill`/stop 超时强杀；143=128+15 SIGTERM，正常 stop；127=命令未找到（入口脚本路径、shebang、PATH 错误）；126=权限不足或文件不可执行。1 为应用自身错误。

**Q13：容器内存超限会怎样？如何排查？**  
cgroup 触发 OOM Killer 杀容器内进程，容器退出、ExitCode=137、`State.OOMKilled=true`，dmesg 可见 oom-kill。排查应用内存泄漏、堆大小配置、`--memory` 是否过小、是否未设 JVM 容器感知参数。

**Q14：如何让容器优雅停止？**  
使用 exec 形式 ENTRYPOINT/CMD 使主进程为 PID1 直接收信号；应用捕获 SIGTERM 做 graceful shutdown；Dockerfile 设 `STOPSIGNAL`；`docker stop -t 30` 给足超时；入口脚本用 `exec "$@"`；必要时 `--init`/tini 处理信号和僵尸进程。

**Q15：容器日志太大怎么办？**  
daemon.json 配 `log-opts max-size/max-file` 或使用 `local` 驱动（对新建容器生效）；Compose 中按服务配置 logging；应用日志打到 stdout 由驱动轮转；紧急可 truncate 日志文件；修改后需重建现有容器。

**Q16：容器时区不对怎么解决？**  
`-e TZ=Asia/Shanghai`，或挂载 `/etc/localtime:/etc/localtime:ro`，或构建时写 `/etc/localtime` 并装 tzdata。注意 Java 用 `-Duser.timezone`。

**Q17：容器内 DNS 解析失败怎么排查？**  
看 `/etc/resolv.conf`（127.0.0.11 为内嵌 DNS）；确认容器是否在自定义网络且服务名正确；`getent hosts`/`nslookup` 测试；检查宿主机 resolv.conf、systemd-resolved、防火墙；出网问题检查 ip_forward/iptables/代理。

**Q18：如何限制容器资源？CPU 限制和 shares 区别？**  
`--cpus`、`--cpu-shares`、`--cpuset-cpus`、`-m/--memory`、`--memory-swap`、`--pids-limit`、`--blkio-weight`。`--cpus` 是硬配额（时间片上限），超了被节流；shares 是相对权重，仅在 CPU 竞争时按比例分配，空闲时可超用。

**Q19：重启策略有哪些？always 和 unless-stopped 区别？**  
no、on-failure[:N]、always、unless-stopped。always 在宿主机/daemon 重启后也会拉起即使之前手动 stop；unless-stopped 手动 stop 后重启 daemon 不再拉起。生产容器异常退出且策略 always 可能无限重启，需结合健康检查与告警。

**Q20：Dockerfile 中 COPY 和 ADD 区别？**  
ADD 支持自动解压 tar 和 URL 下载，行为隐晦且 URL 无法校验；COPY 只复制文件，语义清晰，生产优先 COPY。需要解压时显式 `RUN tar`。

**Q21：HEALTHCHECK 用什么做？和 K8s probe 区别？**  
Dockerfile 的 HEALTHCHECK 或 run `--health-cmd`，Docker 只记录 healthy/unhealthy 状态，不会自动重启容器（Swarm 可结合）；K8s 的 liveness/readiness/startup probe 由 kubelet 执行并根据结果重启/摘流量，能力更强。

**Q22：如何安全运行容器？**  
非 root 用户、只读根文件系统、drop capabilities、禁 privileged、seccomp/AppArmor/SELinux、最小镜像与漏洞扫描、不挂载 docker.sock、限制资源、网络最小暴露、敏感信息运行时注入、及时更新、日志审计。

**Q23：Podman 和 Docker 区别？为什么 RHEL 默认 Podman？**  
Podman 无守护进程、原生 rootless、支持 pod、与 systemd 集成（Quadlet/generate systemd）、使用 buildah/skopeo，安全性和 systemd 原生管理更契合 RHEL；Docker 有成熟的生态与 API。K8s 已不用 dockershim，容器镜像遵循 OCI 仍互通。

**Q24：rootless 容器有什么限制？**  
不能绑定低端口（除非调 sysctl）、cgroup 资源限制依赖 cgroup v2、需要 subuid/subgid 映射、网络用 slirp4netns/pasta（性能略低）、部分需要特权的操作不可用、存储用 fuse-overlayfs。优点是无 root daemon，安全性高。

**Q25：如何实现容器数据备份？**  
命名卷用临时容器 tar 到宿主机备份目录并转存异地；数据库用逻辑备份（mysqldump/pg_dump）或物理备份工具；定期演练恢复；备份文件校验与保留策略；应用配置纳入版本管理。

**Q26：docker compose 和 docker run 关系？depends_on 能否保证依赖就绪？**  
compose 是声明式编排多个容器/网络/卷，最终转为 run/create 调用。depends_on 默认只保证启动顺序，不保证服务可用；需配合 healthcheck + `condition: service_healthy`，应用层仍应做重试与超时。

**Q27：容器时间/时钟隔离？容器内改时间会影响宿主机吗？**  
默认共享内核时钟，容器内改系统时间需要 CAP_SYS_TIME（通常没有）或 `--privileged`，且会影响宿主机；不要靠容器内改时间，用 NTP 在宿主机同步。time namespace 可隔离部分时钟偏移（较新内核，Docker 支持有限）。

**Q28：Docker 存储驱动 overlay2 的原理和常见问题？**  
overlay2 把 lowerdir（只读层）与 upperdir（可写层）合并挂载为 merged 目录。常见问题：xfs 未开 ftype=1 导致不支持；inode 耗尽（大量小文件镜像/容器）；已删除但仍被进程占用文件导致空间不释放（需重启进程/容器）；copy-up 大文件写性能下降；嵌套容器需特殊配置。

**Q29：如何排查容器启动失败？**  
`docker ps -a` 看状态退出码 → `docker logs` → `docker inspect`（State/Error/Config/Mounts/Env）→ 看 events 和 dockerd 日志（`journalctl -u docker`）→ 前台运行或 `--entrypoint sh` 手动执行入口 → 检查挂载路径/权限、端口占用、配置、依赖。

**Q30：镜像 tag 和 digest 区别？为什么生产建议用 digest？**  
tag 是可变指针（同一 tag 可被重新推送），digest 是内容哈希不可变。生产用 digest 或不可变 tag 规则（含 git sha）保证部署可复现，避免 `latest` 漂移。

---

## 十八、常见坑清单

- 用 `latest` 标签，重建环境版本漂移。
- `docker stop` 要等 10 秒，因为 PID1 是 shell 或应用不处理 SIGTERM。
- 挂载空目录覆盖了容器内原配置（如 `/etc/nginx/conf.d`）。
- 容器内以 root 写宿主机 bind 目录，导致宿主机文件权限变 root 难处理。
- 日志驱动默认不轮转，磁盘被 `-json.log` 打满。
- `docker system prune -a --volumes` 误删有用卷/镜像。
- 修改 daemon.json 后未重启或已存在容器未重建，配置不生效。
- `docker cp` 拷到不存在的父目录失败；拷运行中数据库文件不一致。
- Compose 项目目录名变化导致新项目名/新网络/新卷，误以为数据丢失。
- firewalld 与 Docker iptables 冲突，端口暴露面超出预期。
- 容器内 `systemctl` 不可用（无 systemd 或未 privileged），服务应前台运行。
- 时区/编码未设置，日志时间差 8 小时、中文乱码。
- 容器 ulimit 默认 1024，高并发服务句柄耗尽。
- 使用 `--privileged` 或挂载 docker.sock，等同宿主 root，安全风险极高。
- 镜像构建 COPY 整个上下文未配 `.dockerignore`，构建慢且泄密。
- alpine 镜像无 bash/curl/ping，脚本需适配 sh/busybox。
- 依赖 `depends_on` 认为数据库已就绪，应用启动即崩。
- 把数据库数据放容器层，容器重建后“数据全没”。
- 多阶段构建忘记 `--from=builder` 或拷贝路径错，运行镜像缺文件。
- rootless Podman 端口 <1024 失败，误以为是 bug。
- `docker exec` 进入的 shell 不是入口脚本环境，环境变量/工作目录可能不同。
- 删除镜像报 `image is being used by running container`，需先删容器或 `-f`（可能导致容器无法管理，不建议）。
- 手动改 `/var/lib/docker` 下文件，导致元数据不一致；应通过 API/CLI 操作。
- daemon 存储目录磁盘满后，容器创建/镜像拉取失败甚至 daemon 异常。
- SELinux 未加 `:z`/`:Z`，卷挂载 Permission denied。

---

## 十九、常用配置文件模板

### /etc/docker/daemon.json 生产模板

```json
{
  "data-root": "/data/docker",
  "storage-driver": "overlay2",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": { "max-size": "100m", "max-file": "3" },
  "registry-mirrors": ["https://docker.m.daocloud.io"],
  "insecure-registries": ["registry.internal:5000"],
  "live-restore": true,
  "iptables": true,
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 65535, "Soft": 65535 }
  },
  "max-concurrent-downloads": 10
}
```

### 多阶段 Java 示例

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -q -B dependency:go-offline
COPY src ./src
RUN mvn -q -B clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
ENV TZ=Asia/Shanghai LANG=C.UTF-8
RUN addgroup -S app && adduser -S -G app app && apk add --no-cache tzdata curl
WORKDIR /app
COPY --from=build --chown=app:app /src/target/app.jar /app/app.jar
USER app
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=30s --retries=5 \
  CMD curl -fsS http://127.0.0.1:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app/app.jar"]
```

### Nginx 容器化示例

```dockerfile
FROM nginx:1.25-alpine
ENV TZ=Asia/Shanghai
COPY nginx.conf /etc/nginx/nginx.conf
COPY dist/ /usr/share/nginx/html/
RUN sed -i 's/worker_processes.*/worker_processes auto;/' /etc/nginx/nginx.conf
EXPOSE 80
STOPSIGNAL SIGQUIT
HEALTHCHECK --interval=10s --timeout=2s --retries=3 \
  CMD wget -qO- http://127.0.0.1/healthz || exit 1
# 官方镜像已设 ENTRYPOINT ["/docker-entrypoint.sh"] 与 CMD ["nginx","-g","daemon off;"]
```
