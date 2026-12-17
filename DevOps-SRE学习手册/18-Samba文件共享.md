# Samba 文件共享

## 一句话看懂

Samba 在 Linux/Unix 上实现 SMB/CIFS 协议，让 Windows、macOS、Linux 客户端像访问本地磁盘一样访问服务器上的共享目录。它适合内网文件共享、跨平台协作、备份落地和打印服务，**不适合直接暴露到公网**。

## 为什么需要它：一个很常见的场景

团队里有一台 Linux 文件服务器，里面放着设计素材和备份。Windows 同事想用资源管理器直接打开，macOS 同事想用 Finder 挂载，Linux 同事希望也能像目录一样读写。用 FTP 或 rsync 都要“先同步到本地”，协作体验差；把目录直接挂给所有人，又担心权限失控。

Samba 解决的正是这个“跨平台访问 Linux 目录”的问题。但不要把它理解成“把目录映射给 Windows”这么简单——它实际上是**协议服务 + 认证 + Linux 文件权限**三件事的组合，可以类比成一座仓库：

- **SMB 协议**是通用的取货语言，让不同系统的客户端都能沟通。
- **Samba 认证**是门口的刷卡机，决定你是谁。
- **share 配置**是房间门牌规则，决定这个房间谁能进、能不能放东西。
- **Linux 权限**是仓库里每一把实际的锁，最终说了算。

任何一层没通过，访问就会失败。

## 核心概念逐个讲

### 1. SMB、CIFS 与端口

| 名词 | 含义 |
| --- | --- |
| SMB | Server Message Block，现代文件共享协议，默认端口 445 |
| CIFS | Common Internet File System，SMB 的旧称，历史文档里仍会出现 |
| NetBIOS | 旧式局域网名称/会话机制，使用 137/138/139 端口 |

现代 Windows、macOS、Linux 客户端都直接走 SMB over TCP 445。139 是旧式 NetBIOS 会话服务端口，`smbd` 仍兼容它；137/138 是 NetBIOS 名称解析，由 `nmbd` 负责。现代网络通常不需要 NetBIOS。

### 2. Samba 的组件分工

```mermaid
flowchart LR
  C[Windows / macOS / Linux 客户端] -->|SMB TCP 445| S[smbd]
  S --> A[认证: tdbsam / AD]
  S --> F[/srv/samba/share/]
  S --> L[Linux 权限 + ACL]
  N[nmbd] -. NetBIOS 137/138 .-> C
```

| 组件 | 作用 |
| --- | --- |
| `smbd` | 文件和打印服务，监听 445，兼容 139；**必须启用** |
| `nmbd` | NetBIOS 名称解析，监听 137/138；现代网络通常不需要 |
| `winbind` | 对接 AD/LDAP 身份；独立文件服务器通常不需要 |
| `smb.conf` | 全局和 share 级配置 |
| `tdbsam` | 默认本地 Samba 用户数据库，由 `smbpasswd`/`pdbedit` 管理，存放独立的 Samba 密码 |
| `smbpasswd` | 添加、启用、禁用、删除 Samba 用户或修改 Samba 密码 |
| `pdbedit` | 查看/管理 Samba 用户数据库 |
| `smbclient` | 命令行 SMB 客户端，用于在本机验证共享 |

### 3. 认证和权限是两层（实际是三道关）

访问一个共享时，客户端要连续通过三道关：

```text
客户端
  → ① SMB 认证：Samba 用户是否存在、是否启用、密码是否正确
  → ② share 配置：valid users / read only / write list 等是否允许
  → ③ Linux 权限：目录 owner / group / mode / ACL 是否允许
```

```mermaid
flowchart LR
  C[客户端请求] --> A{① Samba 认证<br/>smbpasswd / tdbsam}
  A -->|通过| B{② share 配置<br/>valid users / read only}
  B -->|通过| D{③ Linux 权限<br/>owner / group / mode}
  D -->|通过| OK[读 / 写成功]
  A -->|失败| X1[NT_STATUS_LOGON_FAILURE]
  B -->|失败| X2[NT_STATUS_ACCESS_DENIED]
  D -->|失败| X2
```

常见错误是只改一处：

- 只配了 `smb.conf` 的 `valid users`，没把用户加入 Linux 目录所属组 → 认证通过但 `ACCESS_DENIED`。
- 只改了 Linux 目录权限，没执行 `smbpasswd -a` 创建 Samba 用户 → `LOGON_FAILURE`。
- 改了 Linux 登录密码，但 Samba 密码是独立的，客户端仍用旧密码 → 需要重新 `smbpasswd alice`。

### 4. 路径约定与 setgid

`/srv` 是 FHS（Filesystem Hierarchy Standard）约定用来放“本机服务对外提供的数据”的目录。`/srv/samba/share` 只是推荐路径，不是硬性要求——Samba 的 `path` 可以指向任何目录，真正起作用的是权限和配置。

共享已有目录不需要复制文件，直接把 `path` 指过去即可。例如源材料里的例子：

```ini
[root]
   path = /root
   read only = yes
```

改完 `read only` 后要 `testparm -s` 并重启 `smbd`。但注意：`/root` 里有 `.ssh`、`.aws` 等敏感目录，**只读也挡不住别人读走密钥**，生产环境不要这样共享。

目录权限里常见的 `2770`：

```text
drwxrws---  root sambashare  /srv/samba/share
```

- `770`：owner 和 group 可读写执行，其他人无权限。
- 前导的 `2` 是 **setgid**：在这个目录里新建的文件和子目录会继承 `sambashare` 组，避免多人协作时文件属组混乱。

### 5. 默认值与“看起来像故障”的正常现象

- Ubuntu 26.04 默认 `disable netbios = yes`，所以 `nmbd` 显示 inactive 是正常的，不是故障。
- SMB1 默认禁用。老设备连不上时优先升级设备，不要轻易打开 SMB1。
- 防火墙只允许内网网段访问 445，绝不要对公网开放。

## 它怎么工作：标准流程

1. **安装**：安装 `samba`（提供服务）和 `smbclient`（用于本机验证）。
2. **决定共享模型**：认证共享还是 guest 共享；只读还是读写；用独立用户还是用户组。这是第一个决策点。
3. **准备目录**：建目录、建组，设置 setgid 和最小权限。
4. **准备身份**：系统用户必须已存在，再用 `smbpasswd` 设置独立的 Samba 密码并启用。
5. **写 share 配置**：设置 `path`、`valid users`、`read only`、`create mask`/`directory mask` 等。
6. **校验配置**：先跑 `testparm -s`，不要直接重启一个语法错误的配置。
7. **启动/重启服务**：`smbd` 必须启用；`nmbd` 只在需要 NetBIOS 时启动。
8. **放行防火墙**：只允许内网网段，不要对公网开放 445。
9. **从客户端验证**：列共享、读、写、删除、拒绝路径都要测。
10. **接日志和监控**：看 `journalctl`、`/var/log/samba/`、`smbstatus`。

## 跟着做一遍：一台 Ubuntu 测试机上的完整示例

> 以下命令和 IP 示例（如 `192.168.159.130`）来自源文档，请按你的实际网段替换，涉及客户端连接的部分需按环境验证。

### 第 1 步：安装并检查服务

```bash
sudo apt update
sudo apt install -y samba smbclient

sudo systemctl enable --now smbd
# 只有旧版 Windows 网络发现/NetBIOS 需要时才启用 nmbd
# sudo systemctl enable --now nmbd

systemctl is-active smbd
ss -tlnp | grep -E ':(139|445)\b'
```

预期结果：

- `systemctl is-active smbd` 输出 `active`。
- `ss` 能看到 `smbd` 监听 445（以及兼容的 139）端口；具体输出格式随系统版本略有差异，需按环境验证。

### 第 2 步：准备目录、组和 Linux 权限

```bash
sudo groupadd -f sambashare
sudo install -d -o root -g sambashare -m 2770 /srv/samba/share
sudo usermod -aG sambashare alice

ls -ld /srv/samba/share
```

预期结果类似：

```text
drwxrws--- 2 root sambashare 4096 ... /srv/samba/share
```

注意 `s`（setgid）和 `2770` 的权限位。

### 第 3 步：创建 Samba 用户

系统用户 `alice` 必须先存在，再设置独立的 Samba 密码：

```bash
id alice
sudo smbpasswd -a alice     # 添加 Samba 用户并设置密码（不是 Linux 登录密码）
sudo smbpasswd -e alice     # 启用该 Samba 用户
sudo pdbedit -L             # 列出 Samba 用户
```

禁用和删除：

```bash
sudo smbpasswd -d alice     # 禁用
sudo smbpasswd -x alice     # 删除
```

预期结果：`pdbedit -L` 的输出里能看到 `alice`。如果提示用户不存在，先 `useradd`/`adduser alice`（按发行版习惯，需按环境验证）。

### 第 4 步：配置 `smb.conf`

编辑 `/etc/samba/smb.conf`，在文件末尾添加共享段。建议先备份原配置（`sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak`，需按环境验证）：

```ini
[share]
   path = /srv/samba/share
   browseable = yes
   read only = no
   valid users = @sambashare
   force group = sambashare
   create mask = 0660
   directory mask = 2770
   guest ok = no
   hosts allow = 192.168.159.0/24
```

| 参数 | 作用 |
| --- | --- |
| `path` | 共享目录，必须是绝对路径 |
| `browseable` | 是否在网络邻居/共享列表里可见 |
| `valid users` | 允许访问的用户或组，`@` 表示组 |
| `read only` | `no` 才允许写；仍然受 Linux 权限限制 |
| `force group` | 新建文件统一归到该组 |
| `create mask` / `directory mask` | 新文件/目录的权限 |
| `guest ok` | `no` 表示不允许匿名 |
| `hosts allow` | 来源网段限制，降低误暴露风险 |

> `hosts allow = 192.168.159.0/24` 是示例网段；如果你的测试机不在该网段，请改成实际内网网段，否则本机/客户端可能被拒绝。

### 第 5 步：校验配置并重启

```bash
sudo testparm -s
sudo systemctl restart smbd
```

预期结果：`testparm -s` 输出解析后的配置，能看到 `[share]` 段，且没有语法错误或 `ERROR` 提示。**配置校验不通过时不要重启**，先修语法。

### 第 6 步：在本机验证共享与写入

```bash
smbclient -L //127.0.0.1 -U alice
smbclient //127.0.0.1/share -U alice -c 'ls'
sudo smbstatus
```

写入测试：

```bash
printf 'samba test\n' > /tmp/samba-test.txt
smbclient //127.0.0.1/share -U alice \
  -c 'put /tmp/samba-test.txt samba-test.txt; ls; del samba-test.txt'
```

预期结果：

- `smbclient -L` 列出共享名（包含 `share`）。
- `put` 能成功上传，`ls` 能看到 `samba-test.txt`，`del` 能删除。
- `smbstatus` 能看到当前连接、锁和共享信息。
- 若客户端和服务器同名用户或凭据缓存干扰验证，参数以实际环境为准。

错误密码测试：

```bash
smbclient //127.0.0.1/share -U 'alice%wrong-password' -c 'ls'
```

预期结果：返回 `NT_STATUS_LOGON_FAILURE`。

### 第 7 步：从其他客户端访问

| 客户端 | 访问地址 / 命令 |
| --- | --- |
| Windows | `\\192.168.159.130\share` |
| macOS | `smb://192.168.159.130/share`（Finder → 前往 → 连接服务器） |
| Linux | `smbclient //192.168.159.130/share -U alice` |

远端连不上时按顺序排查：

```bash
ping -c 3 192.168.159.130
nc -vz 192.168.159.130 445
```

Windows 客户端如果连旧凭据，先执行：

```text
net use * /delete
```

### 第 8 步：日志与防火墙

```bash
sudo journalctl -u smbd -n 50 --no-pager
sudo tail -f /var/log/samba/log.smbd

sudo ufw allow Samba
sudo ufw status
```

预期结果：日志里能看到启动、认证成功/失败和连接记录；`ufw status` 显示 Samba 规则。生产环境建议把规则收窄到内网来源，而不是无差别放行（需按环境验证）。

## 常见误解与坑

| 症状 | 常见原因 | 修复 |
| --- | --- | --- |
| `NT_STATUS_LOGON_FAILURE` | 没有 `smbpasswd -a`、用户被禁用、用户名错误 | `pdbedit -L` 检查；重新 `smbpasswd -a/-e` |
| `NT_STATUS_ACCESS_DENIED` | `valid users` 不含该用户、Linux mode 不允许、SELinux/AppArmor 拦截 | 同时检查 share 配置和 `ls -ld`；必要时查审计日志 |
| 能读不能写 | `read only = yes` 或目录没有组写权限 | 改 `read only = no`，补 `chmod 2770` |
| `nmbd` 起不来或被禁用 | Ubuntu 默认 `disable netbios = yes` | 不需要旧网络发现就保持关闭 |
| 端口不通 | 防火墙、云安全组、监听地址 | `ss -tlnp`、`ufw status`、检查安全组 |
| 匿名能进 | `guest ok = yes` 或 `map to guest = bad user` | 设 `guest ok = no`，必要时 `map to guest = never` |
| 改 Linux 密码后 SMB 仍用旧密码 | Samba 密码独立存储 | 再执行 `smbpasswd alice` |
| 旧设备连不上 | SMB1 默认禁用 | 优先升级设备，不要轻易开 SMB1 |
| 文件属主混乱 | `force user` / `force group` 配置不一致 | 明确共享模型，统一 mask 和组 |
| 公网暴露 445 | 直接做端口映射 | 只开内网，通过 VPN/跳板机访问 |

反模式：为了省事直接用 `root` 共享、`guest ok = yes` + `read only = no`、把 445 暴露到公网、只改 `smb.conf` 不看 Linux 权限、配置后不跑 `testparm`。

### 常见误解澄清

- **“Samba 密码就是 Linux 密码”**：不是。`smbpasswd` 维护的是独立 Samba 用户数据库，改 Linux 密码不会同步。
- **“设了只读就安全了”**：只读只限制写入，能读到的敏感文件（如 `/root/.ssh`）照样泄露。
- **“`nmbd` 没起来就是装坏了”**：现代 Ubuntu 默认禁用 NetBIOS，只跑 `smbd` 完全正常。
- **“guest 共享方便又无害”**：guest 无法审计到具体的人，而且很容易被误配成可写。

## 怎么做选择

| 选择 | 适用场景 | 代价 |
| --- | --- | --- |
| 认证共享 | 绝大多数内网共享 | 需要维护 Samba 用户和密码 |
| Guest 共享 | 临时投放、公开只读 | 无法审计到人，容易误开放写权限 |
| 专用用户 | 生产文件共享 | 多一个账号要管理 |
| `root` 共享 | 临时实验 | 文件归 root，权限过大，不建议生产 |
| `/srv/samba/share` | 服务器统一管理 | 需要单独规划磁盘和备份 |
| `/home/<user>/share` | 个人目录共享 | 受 home 权限和配额影响 |
| 只启 `smbd` | 现代 Windows/macOS/Linux | 不支持旧版网络邻居发现 |
| 启 `smbd` + `nmbd` | 旧设备、NetBIOS 依赖 | 增加广播和解析面，现代网络通常不需要 |
| 独立文件服务器 | 小团队、内网 | 需要自己管认证、备份、权限 |
| Samba AD DC | 需要域认证、集中身份 | 复杂度和运维成本显著上升 |

**SMB 和 NFS 怎么选**：需要跨 Windows/macOS 访问时优先 SMB；纯 Linux 环境的高性能共享通常 NFS 更简单。

## 动手练习

在一台测试机完成：

1. 创建系统用户 `smbuser1`、`smbuser2`，加入 `sambashare` 组。
2. 配置两个共享：
   - `[rw]` → `/srv/samba/rw`，组内可读写。
   - `[ro]` → `/srv/samba/ro`，只读。
3. 用 `smbuser1` 在 `rw` 上传、读取、删除文件。
4. 用 `smbuser2` 尝试写 `ro`，应失败。
5. 匿名访问两个共享，应失败。
6. 运行 `testparm -s`、`smbstatus`，查看一次 `journalctl -u smbd`（需要时加 `sudo`）。

参考命令骨架（按自己的目录和用户调整）：

```bash
sudo groupadd -f sambashare
sudo useradd -M -s /usr/sbin/nologin smbuser1
sudo useradd -M -s /usr/sbin/nologin smbuser2
sudo usermod -aG sambashare smbuser1
sudo usermod -aG sambashare smbuser2

sudo install -d -o root -g sambashare -m 2770 /srv/samba/rw
sudo install -d -o root -g sambashare -m 2750 /srv/samba/ro

sudo smbpasswd -a smbuser1
sudo smbpasswd -e smbuser1
sudo smbpasswd -a smbuser2
sudo smbpasswd -e smbuser2
```

在 `smb.conf` 中添加：

```ini
[rw]
   path = /srv/samba/rw
   read only = no
   valid users = @sambashare
   force group = sambashare
   create mask = 0660
   directory mask = 2770
   guest ok = no

[ro]
   path = /srv/samba/ro
   read only = yes
   valid users = @sambashare
   guest ok = no
```

验证：

```bash
sudo testparm -s
sudo systemctl restart smbd

smbclient -L //127.0.0.1 -U smbuser1
printf 'hello samba\n' > /tmp/rw-test.txt
smbclient //127.0.0.1/rw -U smbuser1 -c 'put /tmp/rw-test.txt rw-test.txt; ls; del rw-test.txt'
smbclient //127.0.0.1/ro -U smbuser2 -c 'put /tmp/rw-test.txt should-fail.txt'
smbclient -L //127.0.0.1 -N
```

**验收标准**：

- `smbclient -L` 能看到两个共享。
- `rw` 写入成功，`ro` 写入返回 `ACCESS_DENIED`。
- 匿名访问返回 `LOGON_FAILURE` 或 `ACCESS_DENIED`。
- `testparm -s` 无错误。
- 目录权限符合 `2770` 或你设计的最小权限。

## 自测题

1. **`smbd` 和 `nmbd` 分别负责什么？需要都启动吗？**
   答：`smbd` 负责文件和打印服务，监听 445（兼容 139），必须启用；`nmbd` 负责 NetBIOS 名称解析，监听 137/138，只在旧设备/网络发现需要时启用。Ubuntu 26.04 默认禁用 NetBIOS，只跑 `smbd` 正常。

2. **客户端看到 `NT_STATUS_ACCESS_DENIED`，可能涉及哪些层？**
   答：至少检查三层：Samba share 配置（`valid users`、`read only`）、Linux 目录权限/ACL、SELinux/AppArmor 等强制访问控制。

3. **为什么设置了 `2770` 还要配 `force group` / `create mask`？**
   答：setgid 让新建文件和子目录继承组，但具体权限位还取决于 umask 和 Samba 的 `create mask`/`directory mask`；配合 `force group` 可以保证文件属组一致。

4. **为什么新增/修改了 Linux 密码后，SMB 登录仍然失败？**
   答：Samba 密码存在独立的 `tdbsam` 数据库里，需要用 `smbpasswd` 单独设置或更新，并确认用户已启用。

5. **`guest ok = no` 之后为什么还可能被匿名进入？有没有别的相关参数？**
   答：还要检查 `map to guest` 是否把未知用户映射成 guest；必要时设 `map to guest = never`。

6. **为什么不能为了旧设备方便就打开 SMB1？**
   答：SMB1 存在已知安全风险，默认禁用是有意为之；应优先升级旧设备或使用兼容的中间方案。

7. **445 端口该如何暴露？**
   答：只对内网网段开放，通过防火墙/安全组和 `hosts allow` 双重限制；跨网访问用 VPN 或跳板机，不要直接映射到公网。

## 与相邻主题的关系 / 延伸阅读

- **Linux 基础**：需要先掌握用户、组、`chmod`/`chown`、setgid，以及 systemd 的 `enable`/`start`/`status`/`journalctl`。
- **Kubernetes 交付**：那部分管 Pod/Deployment；本文管主机上的系统服务，二者边界不同。
- **Secrets 管理**：本文只讲服务自身认证配置，不展开 Vault/云密钥体系；不要把 Samba 密码或共享里的密钥当普通文件管理。
- **可观测性**：本文只讲服务日志和连通性；连接数、磁盘空间、认证失败的持续监控应接入监控体系。
- **SRE 与事故响应**：本文讲单机服务排障；如果共享故障升级成事故，应按事故响应流程处理。
- **Agent 开发流程**：同目录的 [SpecKit 与 Agent 开发流程](17-SpecKit与Agent开发.md) 讲如何把 agent 开发流程化，与主机服务运维属于不同主题，但都强调最小权限与可验证。

本文不对应已安装的 DevOps/SRE skill；内容来自 Samba 官方文档和 Ubuntu Server 文档。

- [smb.conf(5)](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [smbpasswd(8)](https://www.samba.org/samba/docs/current/man-html/smbpasswd.8.html)
- [testparm(1)](https://www.samba.org/samba/docs/current/man-html/testparm.1.html)
- [Ubuntu Server: Samba](https://documentation.ubuntu.com/server/how-to/samba/)
- [Samba: Setting up a standalone server](https://wiki.samba.org/index.php/Setting_up_Samba_as_a_Standalone_Server)
- 本机手册：`man smb.conf`、`man smbpasswd`、`man testparm`
