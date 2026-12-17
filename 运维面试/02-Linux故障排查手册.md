# 02 Linux 故障排查手册

> 按「现象 → 排查思路 → 具体命令 → 常见原因 → 解决与验证」组织，覆盖校招面试与一线值班常见场景。命令以 RHEL/CentOS 为主，Debian/Ubuntu 差异单独标注。

---

## 0. 排障通用方法论

### 0.1 原则

1. **先止损，再定位，后复盘**：影响业务时先恢复（重启/切流量/回滚/扩容），保留现场（日志、`top` 截图、`ps` 输出、`dmesg`、监控曲线）再分析。
2. **先确认现象与范围**：单机还是集群？从什么时候开始？之前有什么变更（发版、配置、扩容、证书、网络、上游）？能否复现？
3. **自顶向下分层**：业务层 → 应用层 → 系统层（CPU/内存/磁盘/网络）→ 依赖层（DB/缓存/上游）→ 基础设施（网络/存储/虚拟化/云）。
4. **用数据说话，不猜**：每个结论有指标/命令输出支撑；区分「相关」与「因果」。
5. **最小变更验证**：一次只改一个变量，改前备份，改后验证并观察。
6. **不要销毁现场**：避免直接 `kill -9`、清日志、重启前先收集 `top -b -n1`、`ps`、`/var/log/messages`、`dmesg`、`ss`、`iostat` 等。
7. **闭环**：确认恢复标准（监控曲线、业务成功率、日志无报错），并写复盘/根因/改进项。

### 0.2 排障「黄金三问」

- **What changed?** 最近发布/配置/容量/证书/上游/网络策略/定时任务。
- **How big is the blast radius?** 单机、单可用区、全集群、特定用户/接口。
- **What does the evidence say?** 指标（CPU/mem/disk/net）、日志（应用/systemd/内核/安全）、链路（`ss`/`tcpdump`/`curl -v`）。

### 0.3 常用「一分钟体检」命令

```bash
uptime                     # 负载
free -h                    # 内存，buff/cache、available
df -h; df -i               # 磁盘空间、inode
vmstat 1 5                 # r/b、si/so、wa、us/sy
top -b -n1 | head -20      # CPU 大户
ps -eo pid,ppid,stat,%cpu,%mem,etime,cmd --sort=-%cpu | head
iostat -xz 1 3             # 磁盘（sysstat 包）
ss -s; ss -lntp            # 连接、监听端口
dmesg -T | tail -50        # 内核/OOM/磁盘错误
journalctl -p err -b --no-pager | tail -50
systemctl --failed
ip -br a; ip r
last; who
```

### 0.4 工具准备与指标映射

```bash
# RHEL
dnf install -y sysstat lsof tcpdump strace net-tools bind-utils httpd-tools \
    iotop iftop htop nmap telnet mtr perf
# Debian/Ubuntu
apt install -y sysstat lsof tcpdump strace net-tools dnsutils curl iputils-ping \
    iotop iftop htop nmap telnet mtr linux-perf
```

| 维度 | 命令/文件 | 说明 |
| --- | --- | --- |
| CPU | `top`、`mpstat -P ALL 1`、`pidstat 1`、`perf top` | `us/sy/wa/si/hi/st` |
| 负载 | `uptime`、`/proc/loadavg` | 1/5/15 分钟 |
| 内存 | `free -h`、`/proc/meminfo`、`vmstat`、`smem` | available 比 free 重要 |
| 磁盘空间 | `df -h`、`df -i`、`du` | 空间与 inode |
| 磁盘 IO | `iostat -xz`、`iotop`、`pidstat -d` | `%util`、`await`、`aqu-sz` |
| 网络 | `ss`、`ip`、`ping`、`traceroute`、`tcpdump`、`iftop`、`nstat` | 连通性/端口/丢包 |
| 进程 | `ps`、`pgrep`、`/proc/PID`、`strace -p` | 状态/系统调用 |
| 日志 | `journalctl`、`/var/log/*`、`dmesg` | 应用与内核 |
| 启动 | `systemd-analyze blame`、`journalctl -b` | 启动耗时/失败 |
| 资源限制 | `ulimit -a`、`/proc/PID/limits` | fd/进程数 |

---

## 1. CPU 使用率高

### 现象
监控 CPU 使用率持续 90%+；业务响应变慢；`top` 显示某些进程占用高；负载也可能同时升高。

### 排查思路
1. 确认是整体高还是单核高（`top` 按 `1` 展开，或 `mpstat -P ALL 1`）。
2. 区分用户态 `us`、内核态 `sy`、IO 等待 `wa`、软中断 `si`、硬中断 `hi`、被虚拟化偷取 `st`。
3. 找占用最高的进程/线程，进一步看代码或系统调用。
4. 对比历史基线与最近变更；判断是正常业务增长、异常死循环、流量攻击、还是系统内核行为。

### 具体命令

```bash
top                          # 按 P 按 CPU 排序；按 1 看每核；按 H 看线程
top -b -n1 -o %CPU | head -20
mpstat -P ALL 1 5            # 每核细分；观察 us/sy/wa/si
pidstat -u 1 5               # 进程/线程级 CPU
pidstat -t -p PID 1          # 线程级
ps -eo pid,ppid,user,stat,%cpu,%mem,etime,cmd --sort=-%cpu | head -20
ps -L -p PID -o pid,tid,pcpu,stat,comm --sort=-pcpu | head   # 线程
top -H -p PID
perf top -p PID              # 内核/用户函数热点（需要 perf）
strace -c -p PID             # 统计系统调用（短时间）
cat /proc/PID/stat           # 进程状态与 utime/stime
```

### 常见原因
- **业务流量突增 / 压测 / 定时任务集中**：全核均匀高，QPS 上升。
- **死循环 / 低效代码 / GC 频繁**：单进程/单线程打满；Java 看 GC 日志、`jstack`；Python 注意 GIL。
- **正则回溯 / 序列化 / 加密计算**。
- **系统调用/中断风暴**：`sy`、`si` 高（另见软中断章节）。
- **短命进程频繁创建**：`fork` 高、`sy` 高。
- **恶意进程/挖矿**：陌生进程名、高 CPU、隐藏命令行；检查定时任务、SSH 密钥、异常端口。
- **容器未设 CPU limit**：容器内进程打满宿主机。

### 解决与验证
- 业务增长：扩容、限流、水平扩展、升配、优化索引/缓存。
- 异常进程：先取证（`ps` 完整命令、`/proc/PID/exe`、`straces`、`lsof -p`、`crontab -l`），确认为恶意则隔离主机、杀进程、清持久化（cron、systemd、authorized_keys、启动项）、改密码、修复漏洞。
- 代码问题：回滚/重启、限流、`jstack`/`perf` 找热点、开发修复。
- 验证：`top`、`mpstat` 回落，业务 RT、错误率、监控曲线恢复正常；持续观察 10–30 分钟。

### 坑
- 不要只见 CPU 高就 `kill -9` 业务主进程；先看是不是正常流量。
- 容器场景确认是宿主机还是容器内；`docker stats` / cgroup `cpu.stat`。
- `top` 的 `%CPU` 是按单核计（100% = 1 核），多核机器 800% 是可能的。

---

## 2. 负载高但 CPU 不高（D 状态 / iowait）

### 现象
`uptime` 的 load average 很高（如 30+），但 CPU 使用率低、`id` 高；`vmstat` 中 `b`（阻塞进程数）大、`wa` 高；进程处于 `D` 状态；SSH 卡顿、业务变慢。

### 排查思路
Linux load average = 正在运行（R）+ 不可中断睡眠（D）的进程数平均值，**不只是 CPU**。负载高 CPU 低通常说明大量任务阻塞在 IO 或内核锁/资源上。
1. 看 `vmstat` 的 `r`、`b`、`wa`、`si/so`。
2. 找 D 状态进程：`ps -eo pid,stat,wchan,cmd | awk '$2 ~ /^D/'`。
3. 看磁盘 IO：`iostat -xz 1` 的 `%util`、`await`、`aqu-sz`；`iotop`。
4. 看是否 NFS/网络存储卡死、swap 抖动、内存回收、内核锁、进程数/线程数过多、cgroup IO 限速。

### 具体命令

```bash
uptime; cat /proc/loadavg
vmstat 1 5
ps -eo pid,ppid,user,stat,wchan:32,etime,cmd | awk '$4 ~ /^D/'
ps -eo state,pid,ppid,wchan:32,cmd | grep '^D'
cat /proc/PID/stack             # 内核栈（root，需内核配置）
cat /proc/PID/wchan             # 等待的内核函数
iotop -oP                       # 只看有 IO 的进程
iostat -xz 1 5                  # await 高、util 高、w/s 大
pidstat -d 1 5                  # 进程磁盘 IO
dmesg -T | tail -50             # 块设备超时、IO error、hung task
cat /proc/PID/status | grep -i state
# 检查挂载存储
mount | grep -E 'nfs|cifs|iscsi'
nfsstat -m 2>/dev/null
# 检查内存是否在回收 / swap
grep -E 'pgscan|pgsteal|allocstall' /proc/vmstat
```

### 常见原因
- **磁盘慢/故障/IO 饱和**：机械盘随机 IO、云盘限速或 burst 用尽、RAID 降级、磁盘坏道（dmesg 有 I/O error / reset）。
- **NFS 挂载点不可达**：进程访问 NFS 卡在 D 状态；`df -h`、`ls /mnt/nfs` 也卡死。
- **swap 抖动**：内存不足频繁换入换出，`si/so` 非 0。
- **大量进程同时 IO 或内存回收**：日志写入、big query、备份、`find` 大目录。
- **内核 bug/文件系统锁**、`flock` 争用、DM/multipath 问题。
- **进程数过多**：负载包含线程/进程数量，`ps -eLf | wc -l` 很大也会推高 load。
- **负载指标口径变化**：Linux load 包含 D，和 Windows 不同。

### 解决与验证
- 磁盘/存储：云盘扩容/升配 IOPS、换盘、修复 RAID、优化 IO 模式、错峰备份、限流。
- NFS 卡死：先恢复网络/服务端，或 `umount -f -l`（谨慎；`-l` lazy 立即卸载但引用未释放，应用可能仍需重启）；对 NFS 使用 `hard` vs `soft`、`timeo`、`retrans`、`nofail`、`x-systemd.automount`。
- swap 抖动：扩内存/限制内存/加 swap 并分析 OOM（见后）。
- 验证：`uptime` load 下降、D 状态进程消失、`iostat await` 恢复、业务 RT 正常。

### 坑
- D 状态进程无法 `kill -9`，必须等内核 IO 完成或恢复底层存储/重启机器。
- `umount` 时若 `df` 卡在 NFS，也可能卡住，先看 `/proc/mounts`。
- 云服务器 load 高但 CPU 低，有时是宿主机/虚拟化 steal（`st` 高）或云盘限速，需看监控。

---

## 3. 内存不足与 OOM

### 现象
`free -h` 显示 available 很低；应用被系统杀死（无 Java/服务日志）；`dmesg` 出现 `Out of memory: Killed process ...`；系统卡顿、SSH 无法登录；容器 `OOMKilled`。

### 排查思路
1. 看 `free -h`（重点 `available`，不是 `free`）、`/proc/meminfo`。
2. 看谁在吃内存：`ps`/`smem`/`top` 按 RSS；注意多线程共享内存、page cache 统计。
3. 看 OOM 日志与 victim：`dmesg`/`journalctl -k`/`/var/log/messages`。
4. 看是否应用内存泄漏、缓存无上限、JVM 堆外、容器 limit、cgroup。
5. 临时缓解 vs 根治；恢复被误杀业务。

### 具体命令

```bash
free -h
cat /proc/meminfo | grep -E 'MemTotal|MemFree|MemAvailable|Buffers|Cached|SwapTotal|SwapFree|Dirty|Writeback|Slab|SReclaimable|SUnreclaim'
vmstat 1 5
ps -eo pid,ppid,user,rss,vsz,%mem,cmd --sort=-rss | head -20
ps -eo pid,user,rss,vsz,cmd --sort=-rss | awk 'NR==1||$3>102400'   # >100MB(rss KB)
smem -tk -c "pid user name rss" 2>/dev/null | tail
top -b -n1 -o %MEM | head -20
dmesg -T | grep -i -E 'out of memory|oom|killed process'
grep -i oom /var/log/messages
journalctl -k --since '1 hour ago' | grep -i -E 'oom|killed process'
cat /proc/PID/smaps_rollup       # 进程内存明细（Rss/Pss/Shared 等）
# 容器
docker stats --no-stream
cat /sys/fs/cgroup/memory.events 2>/dev/null || cat /sys/fs/cgroup/memory/memory.oom_control
# 查看 OOM score
cat /proc/PID/oom_score /proc/PID/oom_score_adj
cat /proc/PID/cgroup
cat /proc/sys/vm/overcommit_memory
```

### 常见原因
- **应用内存泄漏 / 缓存无上限**：RSS 持续上涨不回落。
- **JVM 堆设置过大或未设 `-Xmx`**：容器内 JVM 读宿主机内存导致 OOM；堆外/元空间/direct buffer。
- **突发流量 / 大数据量查询**。
- **Page cache 很多不等于泄漏**：Linux 会用空闲内存做 cache，`available` 够就没问题；但脏页/回收压力会导致卡顿。
- **容器未设 memory limit 或 limit 太小**：触发 cgroup OOM。
- **大量进程/线程栈**、`tmpfs`（如 `/dev/shm`）占用、内核 slab 泄漏。
- **NFS/网络文件缓存**、mmap 大文件。

### 解决与验证
- 止损：重启/摘流/扩容/加内存/调大容器 limit（先确认宿主机余量）。
- 应用：修复泄漏、设置合理 JVM `-Xmx` 和 `-XX:MaxRAMPercentage`、限制缓存大小、增加 swap 作为缓冲（不能替代内存）。
- 系统：配置合理 `oom_score_adj` 保护关键进程（如 sshd、systemd 设 -1000），或使用 systemd `MemoryMax`；不要随意 `echo 3 > /proc/sys/vm/drop_caches`（见下）。
- 验证：`available` 恢复、业务进程存活、监控无 OOM 报警。

### 坑：buff/cache 与 drop_caches
- `free` 的 `buff/cache` 是可回收的页缓存 + 缓冲区；`available` 是内核估算的「还能给新进程用多少」。**cache 多用不是问题**。
- `echo 1 > /proc/sys/vm/drop_caches`（清 page cache）、`2`（dentries/inodes）、`3`（两者）。会带来 IO 抖动和性能下降，只在测试/排障特定场景用；不要写进自动脚本。
- OOM killer 选择基于 `oom_score`（受内存用量和 `oom_score_adj` 影响），会优先杀内存占用大且可牺牲的进程，可能杀掉数据库或业务进程。
- 容器 OOM 退出码常见 137（128+SIGKILL）。

---

## 4. swap 占用高

### 现象
`free -h` 中 Swap used 很高；`vmstat` 的 `si`/`so` 持续非 0；系统响应慢、IO 高。

### 排查思路
1. 区分「swap 曾经用出去且一直没换回」与「正在频繁换页」：看 `si/so` 是否持续为 0。静态占用高不一定有问题，但活跃换页会严重拖慢系统。
2. 看谁占用 swap：`smem`、`/proc/PID/status` 的 `VmSwap`。
3. 看内存是否不足（available）及 swappiness 配置。
4. 查是否云主机/容器、是否 NUMA、是否有内存泄漏。

### 具体命令

```bash
free -h; swapon --show; cat /proc/swaps
vmstat 1 5                   # si/so（KB/s）
cat /proc/sys/vm/swappiness
for f in /proc/[0-9]*/status; do awk '/VmSwap/ {if ($2>10240) print FILENAME, $0}' "$f" 2>/dev/null; done
smem -tk --sort swap 2>/dev/null | tail
grep -E 'pgpgin|pgpgout|pswpin|pswpout' /proc/vmstat
cat /sys/kernel/mm/transparent_hugepage/enabled 2>/dev/null
```

### 常见原因
- 内存压力大：应用 RSS 高、缓存过大、容器限额、内存不足导致换出。
- `vm.swappiness` 默认 60（cloud 镜像可能 60 或 30）；高 swappiness 让内核更早换出匿名页。
- 大页/THP、KSM、内存碎片。
- 容器或进程长期闲置被换出，随后访问又换入导致抖动。

### 解决与验证
- 临时缓解：扩容内存、释放业务缓存、重启异常进程、增加 swap（应急）。
- 调优：内存充足且追求性能可降低 `vm.swappiness`（如数据库/缓存服务器设 10 甚至 1，但不要完全禁用，避免突发时直接 OOM；具体看场景）。
- 定位内存大户后按「内存不足」根因处理。
- 验证：`si/so` 归零，`free` available 充足，业务延迟恢复。
- 注意：Linux 的 swap 文件/分区可在 `fdisk`+`mkswap`+`swapon` 创建；宿主机/容器场景检查是否禁止 swap。

---

## 5. 磁盘空间满

### 现象
`df -h` 或监控提示使用率 100%；应用写入失败 `No space left on device`；日志报错；服务异常；`df -i` 显示 inode 100%。

### 排查思路
1. 先确定哪个文件系统满（`df -hT`/`df -i`）。区分「空间满」与「inode 满」。
2. 找大目录/大文件（`du`），逐层下钻，注意 `-x` 不跨挂载点。
3. 查是否存在已删除但被进程占用的大文件（`lsof +L1`）。
4. 查是否有挂载覆盖（挂载后原目录内容看不见但占空间）。
5. 查日志、数据库、备份、临时文件、core dump、Docker overlay、应用缓存。
6. 清理前确认哪些能删，避免删正在写的活跃文件（会用空间不释放）。

### 具体命令

```bash
df -hT; df -ih
du -xh --max-depth=1 / 2>/dev/null | sort -h | tail
du -xh /var/log | sort -h | tail
find / -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null
find /var/log -type f -name '*.log' -size +100M -exec ls -lh {} \;
lsof +L1                      # 已删除但仍打开的文件
lsof | grep -i deleted
lsof +D /data                 # 某目录下被打开的文件
fuser -vm /data
# inode 满：找小文件集中目录
for d in /var/* /home/* /tmp; do echo "$(find "$d" -xdev -type f 2>/dev/null | wc -l) $d"; done | sort -rn | head
du --inodes -x --max-depth=2 / 2>/dev/null | sort -n | tail
# 挂载覆盖
mount | grep -E '/data|/var|/home'
ls -la /data | head
# 日志/缓存
journalctl --disk-usage
du -sh /var/lib/docker /var/lib/containerd 2>/dev/null
# 查看是否有 reserved 块
tune2fs -l /dev/sda1 | grep -i reserved
```

### 常见原因
- 日志未轮转/日志暴涨（`/var/log/journal`、nginx/应用日志、`/var/log/messages`）。
- 应用写临时文件/上传文件/导出文件未清理。
- 数据库 binlog、慢查询日志、数据文件增长、未清理的备份/归档。
- 大量小文件占满 inode（session 文件、queue、mail、cache）。
- 已删除文件被进程持有（deleted but open）。
- 挂载覆盖、Docker 镜像/容器日志占满 `/var/lib/docker`。
- 根分区预留 5% 给 root（`df` 显示 avail 为 0 但 root 仍可写少量）。
- 快照/LVM thin pool 满。

### 解决与验证
- **删已删除但占用的文件**：找到 PID 和 fd：
  ```bash
  lsof +L1 | head
  # 释放方式一：重启对应服务/进程（最安全）
  # 释放方式二：清空 fd（对已删除文件截断，空间立即释放）
  : > /proc/PID/fd/FD
  ```
  注意不要对日志用 `rm` 后不通知进程；用 `truncate -s 0` 或 logrotate 的 `postrotate kill -HUP` 让进程重开文件。
- 清理日志：配置 logrotate（`/etc/logrotate.d/`）、`journalctl --vacuum-size=500M`；清缓存、旧内核（`package-cleanup --oldkernels --count=2`）、yum/dnf cache（`dnf clean all`）。
- inode 满：删小文件/归档，检查是否程序生成大量 session/tmp 文件；`find /path -type f -mtime +30 -delete`（先确认）。
- 扩容：LVM/云盘扩容 + 文件系统 grow（`xfs_growfs`/`resize2fs`），根因上设置磁盘监控与日志轮转。
- 验证：`df -h` 和 `df -i` 使用率下降；应用写入成功；`lsof +L1` 无大文件。

---

## 6. 磁盘 IO 高

### 现象
`iostat` 的 `%util` 接近 100%、`await` 大、`aqu-sz` 高；`vmstat` 的 `wa` 高；业务变慢；可能 load 高。

### 排查思路
1. 确认哪块盘（`iostat -xz` 看 `r/s w/s rkB/s wkB/s await %util`）。
2. 找 IO 大户（`iotop`、`pidstat -d`）；区分读/写、顺序/随机、IO 大小。
3. 看是否日志、备份、数据库、大文件复制、`find`/`du`、swap 换页。
4. 看底层：云盘 IOPS/吞吐限制、磁盘故障（`dmesg` 有 error/timeout）、RAID 重建、文件系统碎片、`nr_requests`/调度器。
5. 看是否 NFS 等网络存储延迟。

### 具体命令

```bash
iostat -xz 1 5              # 关注 r_await/w_await, %util, avgqu-sz, r/s, w/s
iotop -oP                   # 进程级 IO（需 root）
iotop -o -b -n 3
pidstat -d 1 5
cat /proc/PID/io            # read_bytes/write_bytes
dmesg -T | tail -50 | grep -i -E 'i/o error|timeout|reset|ata|sd'
lsblk -o NAME,ROTA,RO,SCHED,SIZE
cat /sys/block/sda/queue/scheduler
cat /sys/block/sda/queue/nr_requests
# 文件读写系统调用跟踪
strace -f -e trace=read,write,openat -p PID 2>&1 | head
# NFS/网络盘
mount | grep -E 'nfs|cifs'
nfsstat -m
```

### 常见原因
- 日志大量写入/异常循环刷日志。
- 备份/压缩/解压、数据库全表扫描、sort 大文件、`find /`、`tar`、`dd`。
- swap 抖动（内存不足）。
- 磁盘老化/坏道/RAID 降级/云盘超限。
- 应用随机小 IO 太多（如小文件写入、未批量提交）。
- 文件系统满导致扩展/回收困难。

### 解决与验证
- 找进程限流/暂停/优化；把备份挪到低峰期或限速（`ionice -c3`、`rsync --bwlimit`、`pv`）。
- 数据库优化批量写入、增加缓存、调整刷盘策略（需业务与数据安全评估）。
- 硬件：换 SSD/升云盘规格/修复 RAID。
- 验证：`iostat %util` 和 `await` 回落、应用 RT 恢复。

---

## 7. 端口被占用 / 端口不通

### 现象
服务启动报 `Address already in use`、`bind: address already in use`；本机 `telnet`/`curl` 端口不通；监听正常但外部访问不了。

### 排查思路
1. 先本机确认监听：`ss -lntp`，看端口、绑定地址（0.0.0.0 vs 127.0.0.1）、进程。
2. 本机访问测试 `127.0.0.1` 与 `本机IP`。
3. 从客户端测连通：`nc -vz`/`telnet`/`curl`/`ping`；用 `tcpdump` 看包到没到、回没回。
4. 排查防火墙：本机 firewalld/iptables/nftables、云安全组、网络 ACL、中间代理、iptables DROP。
5. 检查服务是否真正监听、是否只监听 IPv6、是否异常退出、是否被 SELinux 拦截端口（如 8080 不在 http_port_t）。
6. 端口范围/临时端口耗尽：`ss -s`、`cat /proc/sys/net/ipv4/ip_local_port_range`。

### 具体命令

```bash
# 谁在占用
ss -lntp | grep -E ':8080\b'
ss -ltnp 'sport = :8080'
lsof -iTCP:8080 -sTCP:LISTEN -P -n
fuser 8080/tcp
netstat -tunlp | grep 8080
# 释放：停服务或杀进程（先确认是否业务进程）
systemctl stop xxx
kill -15 PID
# 确认端口是否通
nc -vz 10.0.0.5 8080
telnet 10.0.0.5 8080
curl -v telnet://10.0.0.5:8080 --connect-timeout 3
timeout 3 bash -c '</dev/tcp/10.0.0.5/8080' && echo open
# 本机测试
curl -v http://127.0.0.1:8080/health
# 防火墙
firewall-cmd --list-all
firewall-cmd --add-port=8080/tcp --permanent && firewall-cmd --reload
iptables -L -n -v; iptables -t nat -L -n -v
nft list ruleset 2>/dev/null
# 抓包两端
tcpdump -i any -nn 'tcp port 8080' -c 20
tcpdump -i eth0 -nn host 10.0.0.5 and port 8080
# 内核/SELinux
ausearch -m avc -ts recent 2>/dev/null; tail -20 /var/log/audit/audit.log
getenforce
```

### 常见原因
- 上一次进程未退干净/重复启动/端口被其他服务占用。
- 服务只监听 `127.0.0.1`，外部访问需绑 `0.0.0.0` 或通过反代。
- 防火墙/安全组/网络 ACL 拦截。
- 只监听 IPv6（`[::]:80`）而客户端用 IPv4（一般 `net.ipv6.bindv6only=0` 会兼容）。
- 服务未启动/启动失败/端口配置改错。
- SELinux 阻止非标准端口（`semanage port -a -t http_port_t -p tcp 8080`）。
- 客户端到服务端网络不通或路由不对。

### 解决与验证
- 占用：确认旧进程后停止/替换端口；启动系统服务用 `systemctl` 管理。
- 防火墙：精确放行来源 IP，避免全放开；云上同时放安全组。
- 验证：`ss -lntp` 看到监听、`nc -vz` 通、`curl` 业务返回正常、`tcpdump` 看到 SYN/SYN-ACK/数据交互。

---

## 8. 服务启动失败

### 现象
`systemctl start app` 失败；`systemctl status` 显示 `failed`、`Result: exit-code` 或 `timeout`；应用端口没起来；重启后恢复不了。

### 排查思路
1. `systemctl status -l` 看退出码与最近日志。
2. `journalctl -u app` 看完整日志（含依赖、启动前错误）。
3. `systemctl cat` 看 unit 定义（ExecStart、User、WorkingDirectory、Environment、Type）。
4. 按 ExecStart 手动以相同用户执行，验证二进制、配置、目录权限、端口、依赖。
5. 查依赖服务（DB/Redis）、配置语法、磁盘满、SELinux、文件权限、库缺失（`ldd`）。
6. 修改 unit 后是否 `daemon-reload`；是否触发启动频率限制（start limit）。

### 具体命令

```bash
systemctl status myapp -l --no-pager
journalctl -u myapp -n 200 --no-pager
journalctl -u myapp --since '10 min ago' --no-pager
journalctl -xe -n 100 --no-pager
systemctl cat myapp
systemctl show myapp | grep -E 'ExecMain|Result|ActiveState|SubState|ExitCode'
systemd-analyze verify /etc/systemd/system/myapp.service
# 手动模拟执行（以服务用户）
sudo -u app /usr/bin/java -jar /opt/app/app.jar
sudo -u app test -r /etc/app/config.yml && echo readable
namei -l /opt/app/app.jar          # 逐级检查路径权限
ldd /usr/local/bin/app             # 缺库检查
# 依赖与端口
ss -lntp | grep 8080
systemctl status mysql redis -l --no-pager
# 启动限制
systemctl is-failed myapp
systemctl reset-failed myapp
# SELinux
grep -i avc /var/log/audit/audit.log | tail
ausearch -m avc -ts recent
# 资源/内存
free -h; df -h
```

### 常见原因
- 配置语法错误、配置路径不对（WorkingDirectory/相对路径）。
- 权限不足：服务用户无目录/文件读写权限、HOME 不可写。
- 端口占用、依赖未启动、数据库连接失败。
- 二进制缺失/动态库缺失/Java 环境变量没配置。
- `Type` 配错（forking 但程序不 fork，或 simple 程序自己 daemonize 后 systemd 以为退出）。
- 磁盘满/inode 满/内存不足导致无法启动。
- systemd unit 改了没 `daemon-reload`；`EnvironmentFile` 路径不存在导致启动失败（无 `-` 前缀）。
- `StartLimitBurst` 触发（频繁重启后被拒绝），需 `reset-failed` 并修根因。
- SELinux/AppArmor 拒绝；防火墙不是启动失败但会影响外部访问。
- PID 文件残留/锁文件残留。

### 解决与验证
- 修配置/权限/依赖/端口后 `systemctl restart`，看 `systemctl status` active (running)。
- 若是重启风暴，先停服务、查日志、再修；`systemctl reset-failed myapp` 清除失败计数。
- 验证：`status` active、`journalctl` 无新错误、端口监听、健康检查通过、监控恢复。
- 记录：unit 文件变更走配置管理/版本控制，避免手工漂移。

---

## 9. 进程无法杀掉

### 现象
`kill -9 PID` 后进程仍在；`ps` 仍显示；端口仍被占；服务无法重启。

### 排查思路
1. 确认 PID 是否真是目标进程、是否已变成 zombie、是否在 D 状态。
2. 看进程状态和 wchan：`ps -o pid,ppid,stat,wchan:32,cmd -p PID`。
3. 是否内核不可中断等待（D）：通常 IO/NFS/驱动问题。
4. 是否僵尸（Z）：杀不死，需要父进程回收或父进程退出。
5. 是否被杀后父进程立即重启（supervisor/systemd Restart=always）导致 PID 变了。
6. 是否有同名多进程；kill 的 PID 是否过期。

### 具体命令

```bash
ps -eo pid,ppid,stat,wchan:32,etime,cmd | grep -E 'PID|app'
cat /proc/PID/status | grep -E 'State|PPid|Threads'
cat /proc/PID/wchan; cat /proc/PID/stack
ps -p PID -o pid,ppid,stat,wchan,cmd
# 僵尸检查
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
# 查找父进程
ps -p PPID -o pid,ppid,stat,cmd
# 系统日志看是否 D 状态/IO 卡住
dmesg -T | grep -i -E 'hung task|blocked for more than|i/o error|nfs'
cat /proc/PID/io
# 查 cgroup 里是否还有
cat /proc/PID/cgroup
```

### 常见原因
- **D 状态**：磁盘/ NFS/驱动 IO 卡住；无法被信号杀死，待 IO 完成或恢复/重启。
- **僵尸进程 Z**：进程已退出但父进程未 `wait()`；只有父进程退出或调用 wait 才回收；不能 kill 僵尸本身。
- **父进程/服务管理器自动拉起**：systemd `Restart=always`、supervisord、cron 守护。
- **PID 复用/看错**：`ps` 时进程已退出，PID 被新进程占用。
- **权限/命名空间**：容器/namespace 中 PID 视图不同；`kill` 不在同一 namespace。
- **信号被阻塞/捕获忽略**：SIGTERM 被程序忽略；SIGKILL 不可忽略但 D 状态仍无法立即终止。
- **内核线程**：`[kworker]` 等不能被 kill。

### 解决与验证
- D 状态：恢复底层存储（NFS/云盘/RAID），否则只能重启主机；先确保数据安全并通知业务。
- 僵尸：处理父进程（重启或 `kill -15 父进程`，确保有 init/systemd 接管）；查代码是否遗漏 `wait`。
- systemd 服务：用 `systemctl stop`，并检查 `Restart=`；`systemctl mask` 临时防拉起。
- 容器：`docker kill/rm`、检查容器内 PID、宿主机进程。
- 验证：`ps` 不再显示、端口释放、服务启动成功。

---

## 10. SSH 登录失败 / 登录慢

### 现象
`ssh` 报 `Connection refused`、`Connection timed out`、`Permission denied (publickey,password)`；能连但卡 5–30 秒才出密码提示；登录后掉线。

### 排查思路
1. 区分网络层（端口 22 通不通）与认证层（能到 sshd 但认证失败）。
2. **失败**：服务端 `sshd` 是否运行、端口、防火墙/安全组；认证日志 `/var/log/secure` 或 `auth.log`、`journalctl -u sshd`；`ssh -vvv` 看客户端流程。
3. **慢**：常见 `UseDNS yes`、`GSSAPIAuthentication yes`、DNS 超时、PAM 模块、客户端允许列表等。
4. **权限问题**：`~/.ssh`、`authorized_keys`、家目录权限；SELinux 上下文。
5. 资源：CPU/内存高、fd 满、连接数满、磁盘满导致 sshd 无法 fork 会话；`MaxStartups`。

### 具体命令

```bash
# 客户端
ssh -vvv user@host
nc -vz host 22
telnet host 22
# 服务端
systemctl status sshd
ss -lntp | grep :22
# RHEL
tail -100 /var/log/secure | grep -i sshd
journalctl -u sshd -n 100 --no-pager
# Debian
tail -100 /var/log/auth.log
# 配置检查
sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|pubkeyauthentication|usedns|gssapi|allowusers|maxstartups'
sshd -t
# 登录慢关键配置
grep -Ei 'UseDNS|GSSAPIAuthentication' /etc/ssh/sshd_config
# 权限
ls -ld ~/.ssh ~; ls -l ~/.ssh/authorized_keys ~/.ssh/id_*
namei -l ~/.ssh/authorized_keys
# SELinux
ls -Z ~/.ssh/authorized_keys
restorecon -Rv ~/.ssh
# 资源/fd/连接
ulimit -n; cat /proc/sys/fs/file-nr
ss -tn state established '( sport = :22 )' | wc -l
dmesg -T | tail; df -h
# 连接跟踪/防火墙
firewall-cmd --list-all
iptables -L -n -v | grep 22
```

### 常见原因
- sshd 未启动/被改端口/监听地址不对。
- 云安全组/防火墙未放行 22；fail2ban 封禁了 IP（`fail2ban-client status sshd`）；hosts.deny。
- 密钥未安装、权限太宽（strict modes）、用户/密钥不匹配、`PasswordAuthentication no` 但未装密钥。
- root 登录被 `PermitRootLogin no` 拒绝。
- SELinux 上下文不正确（`restorecon`）。
- 登录慢：`UseDNS` 反向解析超时、GSSAPI 认证超时、DNS 服务器不可达、PAM/systemd-logind 问题、`X11Forwarding` 异常。
- 磁盘满导致无法创建 session；内存耗尽 fork 失败；连接数打满（`MaxStartups`）。
- 网络问题（MTU、丢包、中间设备断开）导致登录卡或断开；`ClientAliveInterval` 未设导致 NAT 超时断连。

### 解决与验证
- 网络：放行安全组/防火墙，检查 sshd 端口与监听。
- 认证：修复权限（`chmod 700 ~/.ssh`、`chmod 600 authorized_keys`）、`ssh-keygen -R` 处理 known_hosts 冲突、`restorecon`。
- 慢：`sshd_config` 设置 `UseDNS no`、`GSSAPIAuthentication no`，`systemctl reload sshd`，`sshd -t` 验证；检查 PAM 模块和 DNS。
- 容错：保持一个活动会话再 reload/restart sshd；改配置先用 `sshd -t` 验证。
- 验证：`ssh -vvv` 连接快速成功；服务端日志出现 Accepted；安全审计确认变更。

---

## 11. 系统卡顿

### 现象
SSH 延迟大、敲命令半天才回；业务全面变慢；鼠标/界面卡（桌面）；系统看似「假死」。

### 排查思路
卡顿是症状，根因可能是资源（CPU/内存/IO/网络）或系统事件。按「资源 → 内核 → 存储/网络 → 应用 → 计划任务/备份 → 安全」排查。
1. 先 `uptime`、`free`、`vmstat`、`iostat`、`top`、`dmesg` 快速看全局。
2. 看是否 load 高、D 多、swap 抖动、IO 饱和、内存不足/OOM、CPU 打满。
3. 看是否 CPU 软中断/网络、连接数、TIME_WAIT、fd 耗尽、进程数打满。
4. 看最近任务：备份、logrotate、updatedb、巡检、cron、容器/镜像构建、数据库大查询。
5. 看系统日志/内核：hung task、NFS 超时、磁盘错误、OOM、RCU stall、soft lockup。
6. 若系统接近无响应：尽量保留一个 root 会话；必要时通过云控制台/串口查看；最后才 consider reboot（先保存现场）。

### 具体命令

```bash
uptime; free -h; vmstat 1 5
iostat -xz 1 3
top -b -n1 | head -25
ps -eo pid,ppid,stat,wchan:24,%cpu,%mem,etime,cmd --sort=-%cpu | head -15
ps -eo state | sort | uniq -c
dmesg -T | tail -80
journalctl -k -n 80 --no-pager
journalctl -p err -n 50 --no-pager
systemctl list-units --state=failed
systemctl list-timers --all
ps aux | grep -E 'tar|gzip|rsync|find|updatedb|backup|mysqldump|docker|cp' | grep -v grep
ss -s
cat /proc/loadavg; cat /proc/pressure/cpu /proc/pressure/io /proc/pressure/memory 2>/dev/null
```

### 常见原因
- 内存不足 + swap 抖动、page cache 回收压力、D 状态 IO。
- 磁盘 IO 饱和（备份/大查询/日志/坏盘）。
- CPU 被挖矿/异常进程/业务突增打满。
- 网络卡顿（丢包、NFS 卡住、DNS 超时）；SSH 本身慢（UseDNS）。
- 进程/线程数太多、fork 风暴、fd 耗尽。
- 内核问题（RCU stall、soft lockup、驱动 bug）；虚拟化宿主机超卖（steal 高）。
- 定时任务/监控采集/杀毒扫描同时运行。

### 解决与验证
- 定位单一根因后按对应章节处理；临时摘流/扩容/限流；重启异常进程/服务；坏盘/NFS 恢复。
- 不要无脑 `reboot`：先保留日志（`journalctl --since`、`dmesg`、`top` 输出到文件、`/proc` 快照）。
- 验证：SSH 响应恢复、`vmstat` 的 r/b/wa 正常、业务监控恢复、无内核报错持续刷屏。

---

## 12. 网络不通（分层排查）

### 现象
客户端无法访问服务；`ping` 不通或通但端口连不上；时通时断；丢包；跨网段/跨机房不通。

### 排查思路（自底向上 / 自顶向下选一，面试推荐分层）
1. **物理/链路层**：网卡状态 `ip link`、`ethtool`、虚拟化/云网络；`ip -s link` 看 RX/TX errors/dropped。
2. **网络层**：本机 IP/掩码、网关、路由、ARP、`ping` 网关/对端/公网；`traceroute` 看路径断点；MTU/分片。
3. **传输层**：端口监听、TCP 连接状态、`nc`/`telnet`、`ss`；防火墙/安全组/ACL；`tcpdump` 抓包判断 SYN 是否到达、是否回 RST/SYN-ACK。
4. **应用层**：服务是否监听、反代/健康检查、TLS/证书、HTTP 状态码、应用日志。
5. **DNS**：域名解析是否正确（见下一节）。
6. **其他**：conntrack 满、iptables 规则、路由不对称、VLAN/安全策略、网卡 offload/驱动、丢包、TCP 重传。

### 具体命令

```bash
# 本机配置
ip -br a; ip link show; ip -s link
ip route; ip route get 8.8.8.8
cat /etc/resolv.conf; cat /etc/hosts
ip neigh
ethtool eth0 2>/dev/null | grep -E 'Link detected|Speed|Duplex'
# 连通性
ping -c 4 网关IP
ping -c 4 8.8.8.8
ping -c 4 -M do -s 1472 目标IP     # MTU 1472+28=1500 测试不分片
traceroute -n 目标IP; mtr -rwzc 10 目标IP
# 端口
nc -vz 目标IP 端口
timeout 3 bash -c '</dev/tcp/目标IP/端口' && echo ok
curl -v --connect-timeout 3 http://目标IP:端口/
# 连接与监听
ss -lntp; ss -tnp; ss -s
# 抓包（非常关键）
tcpdump -i any -nn host 目标IP and port 端口 -c 30
tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn|tcp-ack) != 0'
tcpdump -i any -nn -w /tmp/cap.pcap     # 保存后用 Wireshark 分析
# 防火墙/安全组/连接跟踪
firewall-cmd --list-all
iptables -L -n -v; iptables -t nat -L -n -v
nft list ruleset 2>/dev/null
conntrack -L 2>/dev/null | wc -l
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max 2>/dev/null
# 丢包/重传
nstat -az | grep -E 'TcpRetransSegs|IpInDiscards|IpOutDiscards'
netstat -s | grep -i retrans
```

### 常见原因
- 网线/网卡 down、VLAN 配置错误、IP/掩码冲突、网关错误。
- 路由缺失或走错、路由不对称、多网卡策略路由、iptables NAT/forward 未开。
- 防火墙（本机 firewalld/iptables、云安全组、网络 ACL、WAF）拦截。
- 服务只监听 127.0.0.1 或未启动。
- 端口不通但 ping 通：防火墙 DROP 端口、SELinux、服务未监听。
- 丢包/MTU：大包不通（PMTUD 被 ICMP 阻断）、VPN/隧道 MTU。
- DNS 解析到错误 IP（见 DNS 章节）。
- 连接跟踪表满、本地端口耗尽、TIME_WAIT 过多。
- 代理配置错误（`http_proxy`）、目标服务限流/连接数满。

### 解决与验证
- 逐层修复；防火墙精确放行并确认规则顺序；云安全组同步；服务绑定正确地址与端口。
- 抓包验证：客户端发 SYN → 服务端收 SYN → 回 SYN-ACK → 客户端收；若只在一边看到说明中间丢/拦；若 SYNs 被 RST 是端口没监听/被 reject；若 SYN 到但无 SYN-ACK 可能防火墙 DROP/半开队列满。
- 验证：`mtr` 无丢包、`nc`/`curl` 通、抓包三次握手成功、业务成功率恢复。

---

## 13. DNS 解析失败

### 现象
`ping 域名` 报 `Name or service not known` / `Temporary failure in name resolution`；应用连接数据库域名失败；登录/curl 超时；解析到错误 IP 或老 IP。

### 排查思路
1. 确认 `/etc/resolv.conf` 的 nameserver、`search`、`options`；是否被 NetworkManager/systemd-resolved 覆盖。
2. 本机解析：`getent hosts`（走 NSS 配置、受 `/etc/nsswitch.conf`、`/etc/hosts` 影响）vs `dig`/`nslookup`（直接问 DNS）。
3. 询问 DNS 服务器 53 端口通不通（UDP/TCP）；`dig @server 域名` 看响应码（NXDOMAIN、SERVFAIL、REFUSED）与耗时。
4. 看是否本地 hosts 覆盖、缓存（nscd/systemd-resolved/dnsmasq）、内部 DNS 与外部 DNS 分离、搜索域。
5. 若返回错误 IP：检查 DNS 记录、负载均衡、缓存 TTL、安全劫持。

### 具体命令

```bash
cat /etc/resolv.conf
getent hosts example.com
getent ahosts example.com
dig example.com +short
dig @8.8.8.8 example.com A +noall +answer
dig @8.8.8.8 example.com +trace
dig example.com MX / TXT / AAAA
nslookup example.com 8.8.8.8
host example.com
systemd-resolve --status 2>/dev/null || resolvectl status 2>/dev/null
ss -lntup | grep :53
nc -vzu 8.8.8.8 53         # UDP 测试不一定准，用 dig 更可靠
nc -vz 8.8.8.8 53
# 看解析耗时/失败
time dig @10.0.0.2 example.com
# 检查是否被 hosts 影响
cat /etc/hosts
cat /etc/nsswitch.conf | grep hosts
# 缓存
systemctl status nscd systemd-resolved dnsmasq 2>/dev/null
resolvectl flush-caches 2>/dev/null
```

### 常见原因
- `/etc/resolv.conf` 为空、nameserver 指向不可达/错误 DNS。
- DNS 服务器故障、被杀/被防火墙拦 UDP 53；要求 TCP 回退但 TCP 不通。
- 域名不存在/记录被删/拼写错误（NXDOMAIN）。
- 本机 `/etc/hosts` 写错覆盖；NSS `hosts` 配置顺序问题。
- 内部域名必须用内部 DNS，但机器用的是公网 DNS。
- 搜索域导致短域名解析到意外域名；`ndots` 设置。
- 本地 DNS 缓存残留（TTL 未过）或系统/容器 DNS 不一致。
- Cloud/容器场景（Docker 127.0.0.11、K8s CoreDNS）需要看对应组件。

### 解决与验证
- 修 `/etc/resolv.conf` 或网络配置（NetworkManager/ systemd-resolved/云控制台 DNS），确保指向可用 DNS。
- 测试 `dig` 正确、耗时正常；问题若在服务端 DNS，切换备用 DNS 或修 DNS 服务。
- 验证 `getent hosts domain`、`curl`、应用连接均恢复；清理缓存。
- 长期：配置监控 DNS 解析成功率/耗时；容器/K8s 确认 CoreDNS 与 Service 配置。

---

## 14. CPU 软中断高（si 高 / 网卡中断）

### 现象
`top`/`mpstat` 显示 `%si` 很高（例如 30%+），`%us` 不高；网络吞吐大或小包多；单核跑满；丢包；CPU 软中断进程 `ksoftirqd` 高；网络延迟。

### 排查思路
1. 看 `mpstat -P ALL 1` 是 `si` 还是 `hi` 高；`top` 看 `ksoftirqd/N` 进程。
2. 看 `/proc/softirqs` 增长，判断是 NET_RX/NET_TX、TIMER、RCU、SCHED、BLOCK 等。
3. 网络总包量/PPS：`sar -n DEV 1`、`ip -s link`、`ethtool -S`、`nstat`。
4. 中断分布：`/proc/interrupts` 看是否集中在 CPU0；`irqbalance` 是否运行；RPS/RFS/XPS 配置。
5. 是否 DDoS/小包攻击、连接数暴增、网卡队列/offload 配置、内核问题。

### 具体命令

```bash
mpstat -P ALL 1 5
top -b -n1 | grep -E 'ksoftirqd|si|hi|Cpu'
grep -E 'softirq' /proc/stat
watch -n1 'grep -E "NET_RX|NET_TX|TIMER|RCU|SCHED|BLOCK" /proc/softirqs'
cat /proc/interrupts | head -30
systemctl status irqbalance 2>/dev/null
sar -n DEV 1 5 2>/dev/null
ip -s link
ethtool -S eth0 2>/dev/null | grep -i -E 'drop|error|queue'
ethtool -l eth0; ethtool -k eth0 | head -30
nstat -az | head -40
ss -s
# 抓包看包量与类型
tcpdump -i eth0 -nn -c 1000 2>/dev/null | awk '{print $1,$3,$5}' | sort | uniq -c | sort -rn | head
cat /sys/class/net/eth0/queues/rx-0/rps_cpus 2>/dev/null
cat /proc/sys/net/core/netdev_max_backlog
cat /proc/sys/net/core/somaxconn
```

### 常见原因
- 高 PPS 小包（正常大流量、压测、DDoS、扫描、重传风暴）。
- 中断全部集中在 CPU0（未开启多队列/未运行 irqbalance/虚拟机限制）。
- 网卡驱动/固件问题、offload 配置；虚拟机虚拟网卡性能瓶颈。
- 连接数/TCP 重传多、TIME_WAIT 多。
- 非网络软中断：BLOCK/RCU/TIMER 高（磁盘、定时器密集、内核 RCU 压力）。
- 容器/宿主机共享，宿主网络打满。

### 解决与验证
- 定位来源：合法流量则扩容/升配/多队列/RSS/RPS/irqbalance/优化应用连接复用；攻击则清洗/限流/封禁。
- 网络参数：增大 `netdev_max_backlog`、`somaxconn`、`tcp_max_syn_backlog` 等需谨慎并结合基线。
- 升级驱动/内核、开启网卡多队列；排查异常重传。
- 验证：`%si` 回落、ksoftirqd 正常、丢包/延迟恢复。

---

## 15. 僵尸进程

### 现象
`ps` 出现 `Z` / `<defunct>` 进程；数量持续增加；进程表/PID 可能耗尽（`fork: Cannot allocate memory`、无法创建新进程）；但一般不占 CPU/内存。

### 排查思路
1. 找僵尸进程及其父进程。
2. 判断父进程是否正常（服务可能未处理 SIGCHLD / 未调用 wait）。
3. 如果父进程异常，尝试让父进程处理/退出；如果父进程是 PID 1（systemd/init），通常 systemd 会回收，若大量僵尸且父进程 PID 1 可能容器/PID 1 进程设计问题。
4. 查 PID 是否接近 `pid_max`，线程数限制。

### 具体命令

```bash
ps -eo pid,ppid,stat,etime,cmd | awk '$3 ~ /^Z/'
ps -eo stat | grep -c '^Z'
# 找父进程
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/ {print $2}' | sort | uniq -c | sort -rn
ps -fp $(ps -eo ppid,stat | awk '$2 ~ /^Z/ {print $1}' | sort -u | tr '\n' ',')
# 父进程详情
cat /proc/PPID/cmdline | tr '\0' ' '; echo
cat /proc/PPID/status | grep -E 'State|Threads|Sig'
# PID 上限
cat /proc/sys/kernel/pid_max
cat /proc/sys/kernel/threads-max
ulimit -u
ps -eLf | wc -l
# 内核日志/是否 fork 失败
dmesg -T | tail -50
```

### 常见原因
- 父进程未调用 `wait()/waitpid()` 回收子进程，或忽略 SIGCHLD 但未处理。
- 父进程本身卡死/被调试器暂停，导致子进程无法回收。
- PID 1 容器中应用不是 init，不会回收孤儿僵尸（容器常见）。
- 程序大量 fork 子进程短时间退出。
- 极少量僵尸通常无影响；大量累积才导致问题。

### 解决与验证
- 修复父进程代码（正确 wait、信号处理）；重启父进程（子进程会被 init/systemd 接管并回收，父进程退出后僵尸通常消失）。
- 容器：使用 `tini`/`dumb-init` 或正确 init 进程；排查应用是否泄漏子进程。
- 不要试图 `kill -9` 僵尸本身（无效）。
- 若发现大量进程且无法登录：通过控制台/串口处理，或重启服务/主机（先保留现场）。
- 验证：`ps` 中 Z 数量归零/稳定在个位数、无 fork 失败、业务正常。

---

## 16. Timed out waiting / TIME_WAIT 多

### 现象
应用报 `Timed out waiting for ...`、`Connection timed out`、`connect timeout`；或监控显示 `TIME_WAIT` 连接数很多；高并发下端口耗尽/连接建立失败；服务重启「waiting for」超时。

> 面试中可能是两类问题：① 客户端/下游连接超时、等待资源（服务启动等待端口/依赖超时）；② TCP TIME_WAIT 堆积。以下分别说明。

### 16.1 连接/等待超时排查

**排查思路**：确认超时发生在哪一跳（本机服务、依赖 DB/Redis/上游、DNS、连接池），用 `curl -v`/`telnet`/`strace`/应用日志定位；看网络延迟与丢包；看目标是否过载/连接数满/防火墙丢包。

```bash
# 从应用机测试目标
curl -v --connect-timeout 3 --max-time 5 http://target:port/health
nc -vz target port
timeout 3 bash -c '</dev/tcp/target/port' && echo ok
ping -c 4 target; mtr -rwzc 10 target
# 查本机连接与端口
ss -tnp dst target:port
ss -s; ss -tan state time-wait | wc -l
cat /proc/sys/net/ipv4/ip_local_port_range
cat /proc/sys/net/ipv4/tcp_max_tw_buckets
# 抓包看握手
tcpdump -i any -nn host target and port port -c 20
# 应用/依赖日志
journalctl -u app --since '5 min ago'
tail -f /var/log/app/error.log
# 系统日志
dmesg -T | grep -i -E 'timeout|nf_conntrack|drop'
```

常见原因：
- 服务启动时等待依赖（DB/网络）未就绪、健康检查超时、端口未监听；K8s 中 readiness/liveness 超时。
- 连接池耗尽、线程池满、下游慢导致等待超时。
- 网络不通/防火墙丢包（SYN 重传默认 1s,3s… 导致 connect timeout）；安全组/ACL 未放行。
- DNS 解析超时。
- `nf_conntrack` 满导致新连接丢包（`dmesg: nf_conntrack: table full, dropping packet`）。
- iptables/网络策略丢包；目标服务 backlog 满（`SYN queue` 满丢包）。
- 系统资源卡死（CPU/IO/内存）导致进程调度延迟。

解决：先恢复依赖/扩容/修网络/调连接池/超时；K8s 看 events 与 probe；增加监控。验证：请求成功、延迟正常、抓包可见握手。

### 16.2 TIME_WAIT 过多

**现象**：`ss -tan | grep TIME-WAIT | wc -l` 很大（数万）；短连接高并发时本地端口耗尽，报 `Cannot assign requested address`；高并发压测下连接建立失败。

**原因**：
TIME_WAIT 是主动关闭方（先发 FIN）在收到对端 FIN 后等待 2MSL 的状态，用于保证最后一个 ACK 到达对端、并让旧连接的重复报文在网络中消逝，防止影响新连接（同一四元组）。**是 TCP 正常机制，不是 bug**。
- 应用大量短连接、未复用连接（HTTP 客户端每次新建、未用连接池/keepalive）。
- 主动关闭方太多：反向代理/负载均衡到后端短连接；服务端主动关闭。
- 本地端口范围小（默认 32768–60999 约 2.8 万）；高并发短连接迅速耗尽。
- 可能伴随 TIME_WAIT 占用端口导致 `Address already in use`（服务器 bind 时一般可复用，除非 `SO_REUSEADDR` 未开）。

**排查**：
```bash
ss -tan state time-wait | wc -l
ss -tan state time-wait | awk '{print $4}' | cut -d: -f2 | sort | uniq -c | sort -rn | head
ss -tan state time-wait | awk '{print $5}' | cut -d: -f2 | sort | uniq -c | sort -rn | head   # 对端端口
ss -tanp | grep TIME-WAIT | head
cat /proc/sys/net/ipv4/ip_local_port_range
cat /proc/sys/net/ipv4/tcp_fin_timeout
cat /proc/sys/net/ipv4/tcp_tw_reuse
```

**解决**：
- 根治：应用使用长连接/连接池/keepalive（HTTP keep-alive、数据库连接池、Nginx upstream keepalive）。这是最正确的方式。
- 避免服务端成为主动关闭方，或使用连接复用。
- 扩容本地端口范围：`net.ipv4.ip_local_port_range = 10240 65535`（增大可用端口）；需评估。
- `net.ipv4.tcp_tw_reuse = 1`（仅对发起连接的新 SYN 复用处于 TIME_WAIT 的端口，需要时间戳支持，默认开启情况下谨慎用于客户端）；`tcp_fin_timeout` 缩短 FIN_WAIT2 而非 TIME_WAIT。**不要用 `tcp_tw_recycle`（已在内核 4.12 移除，NAT 环境有严重问题）**。
- 负载均衡后端用长连接；LVS/HAProxy/Nginx 配置连接复用与合理空闲超时。
- 应用侧 HTTP 客户端开启 keep-alive，避免每次请求短连接。

**验证**：TIME_WAIT 数量下降到合理范围、本地端口不再耗尽、`ss -s` 正常、压测连接建立成功率恢复。

---

## 17. 文件描述符耗尽

### 现象
应用报 `Too many open files`、`accept failed: EMFILE`；服务无法处理新连接或无法写入；`lsof` 数量极大；`/proc/sys/fs/file-nr` 高。

### 排查思路
1. 区分**进程级限制**（`ulimit -n` / systemd `LimitNOFILE`）与**系统级限制**（`fs.file-max`、`file-nr`）。
2. 看哪个进程 fd 多：`lsof -p PID | wc -l`、`ls /proc/PID/fd | wc -l`、`/proc/PID/limits`。
3. 看 fd 类型：socket、日志文件、管道、epoll；是否有连接泄漏、日志句柄泄漏、句柄未关。
4. 看是不是 systemd 启动的服务限制默认 1024（旧默认/RHEL 可能 1024，需设 `LimitNOFILE`）；`/etc/security/limits.conf` 只对 PAM 登录会话生效，systemd 服务需在 unit 中设置。
5. 查看日志/内核：`journalctl`、`dmesg`（`VFS: file-max limit reached`）。

### 具体命令

```bash
ulimit -n
cat /proc/sys/fs/file-nr       # 已分配 / 未用 / 最大
cat /proc/sys/fs/file-max
cat /proc/PID/limits | grep -i 'open files'
ls /proc/PID/fd | wc -l
lsof -p PID | wc -l
lsof -p PID | awk '{print $4, $5}' | sort | uniq -c | sort -rn | head   # fd 类型统计
ls -l /proc/PID/fd | awk '{print $NF}' | sed 's/:.*//' | sort | uniq -c | sort -rn | head
lsof -p PID | grep -E 'TCP|UDP|sock|pipe|REG' | head -30
# 找全局 fd 大户
for p in /proc/[0-9]*; do c=$(ls "$p/fd" 2>/dev/null | wc -l); [ "$c" -gt 100 ] && echo "$c ${p#/proc/} $(tr '\0' ' ' < "$p/cmdline")"; done | sort -rn | head
# 连接/套接字
ss -s; ss -tnp | head
# 系统日志
dmesg -T | tail -50 | grep -i -E 'file|nf_conntrack'
journalctl -u app -n 100 --no-pager | grep -i 'too many'
# 限制配置
grep -R 'LimitNOFILE\|nofile' /etc/systemd/system/app.service /usr/lib/systemd/system/app.service 2>/dev/null
systemctl show app -p LimitNOFILE
cat /etc/security/limits.conf | grep -v '^#'
cat /etc/systemd/system.conf | grep -i nofile
```

### 常见原因
- 应用连接/文件泄漏（未 close、未释放 socket、异常路径漏关）。
- fd 限制太小（默认 1024），高并发服务不够。
- 每个连接占多个 fd（epoll、日志、管道），估算不足。
- 请求量突增/慢客户端导致连接堆积；上游 Connection 不复用。
- 日志文件轮转后进程仍持有旧句柄（虽不直接造成 fd 耗尽但占用）。
- 系统级 `fs.file-max` 过小（老系统）；`file-nr` 接近上限。
- systemd 服务未通过 `LimitNOFILE` 单独设置（只改 limits.conf 不生效）。

### 解决与验证
- 临时：调大限制（`ulimit -n 65535` 仅当前 shell；服务改 systemd `LimitNOFILE=65535` + `daemon-reload` + restart）。注意：已运行进程不能直接改 limits（可 `prlimit --pid PID --nofile=65535:65535` 临时）。
- 系统：`fs.file-max` 调大（`sysctl -w fs.file-max=...` 持久化到 `/etc/sysctl.d/`），RHEL 默认已较大。
- 应用：修复泄漏、连接池、合理超时、限制并发、慢客户端断开；用 `lsof`/`/proc` 验证 fd 增长趋势。
- 验证：`ulimit -n`/`/proc/PID/limits` 新值生效、`lsof` 数量稳定不涨、无 `Too many open files`、业务恢复。

---

## 18. 日志暴涨

### 现象
日志文件迅速增大、磁盘空间告急、日志量超出日志系统承载；`/var/log` 或 journal 占用飙升；应用 RT 受影响；磁盘 IO 高。

### 排查思路
1. 先确认哪个日志/哪个进程在写：`ls -lh`、`du`、`lsof | grep deleted/log`、`journalctl --disk-usage`。
2. 采样看内容（不要 cat 大文件）：`tail -n 100`、`head`、`grep` 聚合、`awk` 统计高频日志。
3. 判断是正常业务日志（需要归档/采样/压缩）还是异常刷屏（循环报错、重试、依赖挂了、攻击扫描）。
4. 检查 logrotate 是否配置/执行、应用是否在轮转后未重开句柄、journald 是否限流。
5. 检查磁盘满导致的下游影响，先清空间恢复业务。

### 具体命令

```bash
ls -lhS /var/log | head
du -sh /var/log/* | sort -h | tail
find /var/log -type f -size +100M -exec ls -lh {} \;
lsof +L1 | grep -i log
journalctl --disk-usage
ls -lh /var/log/journal/*/ 2>/dev/null | head
# 内容采样
tail -n 50 /var/log/app/error.log
tail -n 10000 /var/log/app/app.log | awk '{print $1}' | sort | uniq -c | sort -rn | head
grep -oE '(ERROR|Exception|WARN|timeout|refused)[^ ]*' /var/log/app/*.log | sort | uniq -c | sort -rn | head
# 日志写入进程
lsof /var/log/app/app.log | head
# logrotate 状态
logrotate -d /etc/logrotate.d/myapp 2>&1 | head -50
cat /var/run/logrotate.status 2>/dev/null | tail
ls -l /var/lib/logrotate/status 2>/dev/null
# journald 配置与清理
grep -v '^#' /etc/systemd/journald.conf
journalctl --vacuum-size=200M
journalctl --vacuum-time=7d
# 确认磁盘/IO
df -h; df -i; iostat -xz 1 3
```

### 常见原因
- 应用死循环刷错误日志（依赖不可用、连接池满、配置错误、重试风暴）。
- 访问日志/调试日志级别开成 DEBUG、打印请求体。
- 外网扫描/攻击（大量 404/400）写入 access.log。
- 定时任务/守护进程频繁异常（cron 每分钟报错）。
- 日志轮转未配置、轮转后进程未重开句柄（空间不释放）、保留份数太多。
- journald 未设置 `SystemMaxUse`，持久日志无限增长。
- 大量异常堆栈日志（OOM、GC、DNS 超时）。

### 解决与验证
- 应急：清空间（`truncate -s 0` 或 `> file`，避免 `rm` 正在写的日志；或 logrotate `-f`）；`journalctl --vacuum-size`。
- 控量：logrotate 配置 `size`/`daily`、`rotate`、`compress`、`maxsize`、`create`、`postrotate`；应用关闭 debug 级别、错误重试加退避、限流日志采样、敏感/重复日志聚合。
- 若攻击：WAF/限流/封 IP；若依赖故障：修复依赖、熔断重试。
- 验证：日志增长速率下降、磁盘使用恢复、业务 RT 正常、logrotate `-d` 正常。
- 长期：日志集中化（ELK/Loki/云日志）、设置日志量与磁盘告警；定期检查 `journalctl --disk-usage`。

---

## 19. 系统启动失败（救援模式 / 单用户）

### 现象
开机卡在 GRUB、内核 panic、systemd 进入 emergency mode、`Welcome to emergency mode`、`Failed to mount ...`、登录后循环、根文件系统只读或损坏、云主机无法连接（但控制台 VNC 有输出）。

### 排查思路
1. 看控制台/串口（云 VNC/串口日志）最后输出：卡在哪一步（GRUB、内核、initramfs、挂载 fstab、某个服务、target）。
2. 常见「fstab 写错导致进入 emergency」；磁盘损坏/文件系统错误；GRUB 配置错误/内核升级失败；initramfs 缺失驱动；根分区满/只读；升级中断；服务依赖失败。
3. 进入 rescue/emergency 或单用户模式修复：需要 root 密码（rescue 需要 root 密码；emergency 可能直接 shell 或需密码）。
4. 修复 fstab、fsck、重建 initramfs/GRUB、修复权限、禁用故障服务、检查磁盘满。
5. 若无法进入系统：用安装介质/ISO 进入 rescue 环境，挂载根分区 chroot 修复。

### 具体命令与步骤

**GRUB 临时编辑**：启动菜单按 `e` 编辑内核行，在 `linux` 行末尾加参数：
- `single` 或 `init=/bin/bash`（进入单用户 shell 或直接 bash）
- `rd.break`（RHEL/CentOS：在 initramfs 阶段中断，适合改 root 密码/检查根分区，需 `mount -o remount,rw /sysroot` + `chroot /sysroot`）
- `systemd.unit=rescue.target` 或 `emergency.target`
- `rd.debug`、`systemd.log_level=debug` 调试
按 `Ctrl+X` 或 `F10` 启动。改完需重新生成 grub 配置才持久化的（`grub2-mkconfig -o /boot/grub2/grub.cfg`，RHEL；Debian `update-grub`）。

**systemd 救援模式内**：
```bash
# 查看失败单元
systemctl --failed
journalctl -xb -p err --no-pager
journalctl -b -1 -p err --no-pager     # 上次启动
cat /proc/cmdline
mount -o remount,rw /                   # 根只读时尝试重挂读写
# fstab 排查
cat /etc/fstab
blkid                                    # 核对 UUID
mount -a                                 # 看具体报错
# 修复 fstab 后
systemctl daemon-reload
# 禁用故障服务
systemctl disable bad.service
# 检查磁盘/文件系统
df -h; df -i; lsblk -f
fsck -n /dev/sda1                       # 检查（只读预览）
# 修复后继续启动
systemctl default 或 exec /sbin/init 或 reboot
```

**rd.break 改密码/修复（RHEL8+）**：
```bash
# GRUB 内核行加 rd.break，启动后
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel          # 若之前改过 passwd，SELinux 上下文需重打标签，否则可能无法登录
exit
exit                         # 继续启动
```
**单用户/init=/bin/bash**：
```bash
mount -o remount,rw /
# 修复工作...
exec /sbin/init              # 或 reboot -f（注意先 sync）
```

**从安装介质救援**：
1. 用 ISO 启动选 Troubleshooting → Rescue a system，或 live 环境。
2. `lsblk` 找根分区；`mount /dev/sda2 /mnt/sysroot`（LVM 需 `vgscan/vgchange -ay` 再挂 `/dev/mapper/...`）；`mount --bind /dev /mnt/sysroot/dev` 等（`chroot /mnt/sysroot` 通常自动或需手动挂 proc/sys/dev）。
3. `chroot /mnt/sysroot` 后修配置/重装内核/重建 initramfs（`dracut -f`）、`grub2-install /dev/sda`、`grub2-mkconfig`。
4. 用 `fsck` 修损坏文件系统（先 unmount 或只读）。

**initramfs 缺失/内核升级失败**：启动菜单选择旧内核；进系统后重装/重建（`dracut -f /boot/initramfs-$(uname -r).img $(uname -r)` RHEL；`update-initramfs -u` Debian）；`grub2-editenv list` 看默认内核。

**常见原因**：
- `/etc/fstab` UUID/设备写错、磁盘换盘 UUID 变、NFS 不可达且没有 `nofail` 导致卡/进 emergency。
- 文件系统损坏（断电、坏盘）、根分区满 100% 导致服务启动失败。
- 内核升级后 GRUB/initramfs 缺失驱动（如 RAID/LVM 驱动）。
- 修改 `/etc/passwd`、`/etc/shadow`、`/etc/pam.d`、`/etc/sudoers` 错误。
- SELinux 标签错误（改密码后未 `/.autorelabel`）。
- 磁盘/RAID 故障、云盘未挂载、引导顺序错误。
- systemd unit 依赖循环/失败（`systemd-analyze`）。

**解决与验证**：修复后 `reboot`，观察启动日志无 failed；`systemctl --failed` 空；`systemd-analyze blame` 无明显异常；业务自启服务恢复。
**预防**：改 fstab 后先 `mount -a`；保留一个可用旧内核；定期验证备份与启动盘；生产变更先在测试机/快照验证；开启串口/控制台日志便于云上排障。

---

## 20. 忘记 root 密码

### 思路（合法授权场景）
利用启动时进入单用户/救援/initramfs 环境，重新设置 root 密码；或从其他 sudo 用户提权（`sudo passwd root`，若已配置 sudo）；云主机可在控制台通过云厂商「重置密码」功能（本质是注入或挂载修复）。容器/虚拟机也可以挂载磁盘离线改 shadow。

> 必须有物理/控制台权限或授权；生产环境要通过变更流程。

### 方法 A：rd.break（RHEL/CentOS 7/8/9，SELinux 需 autorelabel）
1. 重启，在 GRUB 菜单选内核按 `e`。
2. 找到 `linux`/`linux16` 行，末尾加 `rd.break`（或 `rd.break enforcing=0`），`Ctrl+X` 启动。
3. 进入 switch_root 提示符：
   ```bash
   mount -o remount,rw /sysroot
   chroot /sysroot
   passwd root
   touch /.autorelabel       # 关键：否则 SELinux 上下文错可能登录异常
   exit
   exit                      # 继续启动
   ```
4. 启动后验证 root 登录；首次重启可能因 selinux relabel 稍慢。

### 方法 B：单用户 / init=/bin/bash（通用，需注意 SELinux）
1. GRUB 内核行末尾加 `single` 或 `init=/bin/bash`（RHEL8 可能需 `rw` 或 `rd.break`）。
2. 启动后：
   ```bash
   mount -o remount,rw /
   passwd root
   touch /.autorelabel         # 如启用 SELinux
   sync
   exec /sbin/init             # 或 reboot -f
   ```
   注：`init=/bin/bash` 启动很快，但部分服务/PAM 未启动；直接用 `single`/`rescue.target` 通常更完整。

### 方法 C：已有 sudo 用户
```bash
sudo passwd root
sudo -i
```

### 方法 D：离线挂载（live CD/云盘挂载）
```bash
# 在 live 环境
lsblk
mount /dev/sda2 /mnt
chroot /mnt /bin/bash
passwd root
# LVM 需先 vgscan; vgchange -ay; 再挂 /dev/mapper/vg-lv
```
若无法 chroot（挂载路径复杂），可编辑 `/mnt/etc/shadow` 清空 root 密码字段或用 `openssl passwd -6` 生成新哈希写入（需理解字段格式，且修改后需 `touch .autorelabel` 或重新打 SELinux 标签；风险高，校招优先掌握 `passwd` 思路）。

### 方法 E：云主机
云控制台「重置密码」/「修改密码」→ 依赖云 agent 或重新注入；若实例无法启动可挂载系统盘到救援实例处理。

### 注意与排错
- 修改后无法登录：确认 root 未被锁定（`passwd -u root` 解锁，检查 `/etc/shadow` 中 `!`/`*`）；sshd 是否允许 root 登录（`PermitRootLogin`）；SELinux `autorelabel`；PAM 配置；确认不是改错系统盘。
- 如果 GRUB 有密码或启用了 UEFI Secure Boot，需对应密码/关闭安全启动。
- 忘记账密同时又是云/物理机无控制台：联系基础设施/硬件运维或恢复备份，避免暴力绕过。
- 生产方案：root 密码托管、紧急账号+堡垒机、sudo 权限、配置管理；改密走审计公告。

---

## 21. 文件系统只读 / 损坏

### 现象
`touch`/写文件报 `Read-only file system`；`mount` 显示 `ro`；dmesg 出现 `EXT4-fs error`、`I/O error`、`Remounting filesystem read-only`；系统无法正常启动；`fsck` 提示错误。

### 排查思路
1. 确认是否文件系统被内核因错误强制 remount 为只读：看 `dmesg`/`journalctl -k` 和 `mount | grep ' ro,'`。
2. 查底层磁盘/RAID/云盘状态：`lsblk`、`dmesg`、`smartctl`、云监控；坏盘或 IO 错误会导致只读。
3. 查是否人为/管理配置挂载为 `ro`（fstab、mount 命令）。
4. 只读多由文件系统错误或底层 IO 失败触发，**先保护数据，不要急着重启或 fsck 写入**。
5. 文件系统修复只能在**卸载**状态下进行（或只读检查）；根分区需救援模式/umount 后处理。

### 具体命令

```bash
mount | grep ' ro,'
findmnt /
dmesg -T | tail -100
dmesg -T | grep -i -E 'EXT4-fs|XFS|I/O error|read-only|remount|error'
journalctl -k -p err -n 100 --no-pager
lsblk -f; blkid
# 硬盘健康
smartctl -a /dev/sda 2>/dev/null | head -50
# 磁盘错误计数
cat /proc/diskstats
# 文件系统检查（卸载状态）
umount /data
fsck -n /dev/sdb1                  # 只读检查（ext4；-n 不修改）
fsck -y /dev/sdb1                  # 修复（危险，确认备份与卸载）
xfs_repair -n /dev/sdb1            # XFS 检查
xfs_repair /dev/sdb1               # XFS 修复（需卸载；XFS 不推荐 fsck）
# 根分区只读时尝试 remount（如果是误挂载/临时保护，底层无错）
mount -o remount,rw /
```

### 常见原因
- 断电/强制断电、内核崩溃、拔盘导致文件系统不一致。
- 磁盘坏道/RAID 降级/云盘 IO 故障。
- ext4 检测到元数据错误自动 remount ro（`errors=remount-ro` 为默认之一）；XFS 错误。
- 根分区空间满（写入失败可能伴随）或 inode 满。
- 挂载选项配置为 `ro`；NFS 服务端禁用写或网络故障。
- LVM 设备问题、多路径设备问题。
- 云盘只读模式/配额/欠费保护、磁盘被挂载两次（只读第二次挂载？通常不会导致根 ro）。
- 文件系统不支持/驱动 bug。

### 解决与验证
- **先备份重要数据**（如果还能读）；记录 dmesg。
- 非根分区：`umount /data`（如果 busy，找占用进程 `fuser -vm`/`lsof`），`fsck -y` 或 `xfs_repair`；如果写保护是硬件，则不能继续写。
- 根分区：重启进入救援/单用户（`rd.break` 或 ISO rescue），不要挂载根分区，运行 `fsck`（ext4）；LVM 先激活逻辑卷；修复后 `reboot`。XFS 用 `xfs_repair` 且需在干净卸载状态，XFS 有日志回放。
- 若底层盘故障：换盘/恢复快照/从备份重建；RAID 替换重建。
- `fsck` 概念：File System Check，检查 inode、块映射、链接计数、目录结构、位图等一致性；ext2/3/4 用 `e2fsck`/`fsck.ext4`，XFS 用 `xfs_repair`（`fsck.xfs` 实际调用它或 no-op）。运行时机：卸载后，或启动时按 fstab 第 6 字段/`fsck` 自动检查；`fsck -n` 只读检查，`-y` 自动修复，`-f` 强制即使看似干净。现代日志文件系统减少全量 fsck 需求，靠 journal 回放恢复一致性。
- SELinux `autorelabel` 在救援修改文件后使用。
- 验证：`mount` 为 rw、写入测试成功、`dmesg` 无新错误、`fsck` 无错误、业务恢复。
- 预防：UPS/优雅关机、磁盘 SMART 监控、RAID 监控、云盘快照/备份、避免强行断电、文件系统错误告警、同机不要双挂载同一块盘。

---

## 22. NFS 挂载卡死

### 现象
访问挂载点 `ls /mnt/nfs` 卡住；`df -h` 卡住；进程处于 D 状态且 `wchan` 是 NFS 相关；`umount` 卡住；`mount` 命令无响应；系统 load 高、SSH 慢。

### 排查思路
1. 确认卡的是哪个挂载点、NFS 服务端是否可达、网络是否通。
2. 看客户端 `mount` 参数（`hard`/`soft`、`timeo`、`retrans`、`intr`、`nfsvers`）与 `nfsstat`。
3. 服务端：NFS 服务是否运行、export 是否正常、服务端网络/防火墙（2049、111 等）、存储是否故障、服务端负载。
4. 客户端 D 状态进程不能 kill，`umount` 也可能卡住；需要恢复服务端/网络，或使用 `umount -f/-l`。
5. 禁止在关键路径（如 root 或业务必须目录）依赖不可靠 NFS 而不加容错；`nofail`、`_netdev`、`x-systemd.automount`、`soft`+合理超时（注意 soft 可能数据损坏风险）。

### 具体命令

```bash
mount | grep -E 'nfs|cifs'
cat /proc/mounts | grep nfs
findmnt -t nfs,nfs4
nfsstat -m
# 服务端连通性/端口
ping -c 3 nfs-server
nc -vz nfs-server 2049
rpcinfo -p nfs-server 2>/dev/null
showmount -e nfs-server 2>/dev/null
# 本机 D 状态/NFS
ps -eo pid,stat,wchan:32,cmd | awk '$2 ~ /^D/'
cat /proc/PID/stack 2>/dev/null
dmesg -T | tail -50 | grep -i -E 'nfs|rpc|timeout|not responding'
# 网络/防火墙
ss -tnp | grep 2049
tcpdump -i any -nn host nfs-server and port 2049 -c 20
# 服务端
systemctl status nfs-server rpcbind
exportfs -v
cat /etc/exports
# 强制卸载（谨慎）
umount -f /mnt/nfs        # 强制，可能仍卡
umount -l /mnt/nfs        # lazy，立即从命名空间剥离，后台清理；旧引用仍可能占用
```

### 常见原因
- NFS 服务端宕机/重启/网络中断，客户端 `hard` 挂载无限重试（传统默认 hard 保证数据一致性）。
- 防火墙未放行 NFS/portmap/动态端口；云安全组问题。
- 服务端导出权限/root_squash 配置、NFS 版本不匹配（v3/v4）、锁服务（NLM/rpc-statd）异常。
- 服务端存储/负载故障。
- 客户端 `mount` 参数超时过长、DNS 解析 NFS 主机名失败。
- NFS 端口因防火墙阻断导致 `mount` 卡住（mount.nfs 需 portmapper）。
- 大量小文件 IO/客户端缓存/属性缓存异常。

### 解决与验证
- 优先恢复服务端/网络；重启 nfs-server/ rpcbind（服务端）；放行端口（2049 TCP/UDP、111、动态端口或使用 NFSv4 简化）。
- 客户端：`umount -f` 或 `-l`；不能卸载时重启卡在 D 的进程/服务，最坏重启客户端。重启前确保业务切换，避免数据损坏。
- 配置改进：`_netdev,nofail`、`x-systemd.automount`+`x-systemd.idle-timeout`（按需挂载）、`timeo`/`retrans`、版本固定 `nfsvers=4.1`、合理 `soft` 策略（但数据库/重要数据慎用 soft）；监控 NFS 可用性、避免在系统关键路径挂载。
- 验证：`ls`/`stat` 挂载点快速响应、`mount` 正常、D 状态消失、`df -h` 不卡、业务 IO 正常。

---

## 23. 计划任务不生效

### 现象
cron 任务到点没执行；日志/备份没生成；手动跑脚本正常；任务偶尔漏执行；容器里 cron 不工作。

### 排查思路
1. 服务是否运行：`crond`/`cron` 状态；容器内是否启动 cron。
2. 任务是否加载：`crontab -l`、`/etc/crontab`、`/etc/cron.d/`、用户权限（`/etc/cron.allow`、`/etc/cron.deny`）。
3. 日志：`/var/log/cron`（RHEL）、`journalctl -u cron`、`/var/log/messages`、`syslog`。
4. 环境差异：cron 的 PATH、SHELL、环境变量、HOME 与登录 shell 不同；脚本内用相对路径、依赖环境变量会失败。
5. 语法：5 个时间字段、日/周、`%` 需要转义、用户字段（系统 crontab）、换行符（Windows CRLF 导致 `/bin/bash^M`）。
6. 权限：脚本可执行 `chmod +x`、SELinux/AppArmor、目录权限、用户（root vs 普通用户）。
7. 输出：cron 默认把输出发邮件到本地 mail，无 MTA/没看邮件会以为没执行；脚本报错信息看不到。
8. 系统时间/时区、任务是否被注释、`cron` 是否被 `systemd timer` 覆盖。
9. 容器：容器不自动运行 cron 服务，镜像可能没装 cron；K8s CronJob 看 Job/Pod events。

### 具体命令

```bash
systemctl status crond 2>/dev/null || systemctl status cron
systemctl is-enabled crond
crontab -l
crontab -u app -l
ls -l /etc/cron.d/ /etc/cron.daily/
cat /etc/crontab
cat /var/log/cron 2>/dev/null | tail -50
journalctl -u crond -n 50 --no-pager
journalctl -u cron -n 50 --no-pager
grep -i cron /var/log/messages | tail -20
ls -l /etc/cron.allow /etc/cron.deny 2>/dev/null
# 手动以 cron 环境执行
sudo -u app env -i PATH=/usr/bin:/bin SHELL=/bin/sh HOME=/home/app /bin/sh -c '/opt/scripts/job.sh >> /tmp/debug.log 2>&1'
# 检查脚本
file /opt/scripts/job.sh          # 是否 CRLF
head -1 /opt/scripts/job.sh       # shebang
ls -l /opt/scripts/job.sh
bash -n /opt/scripts/job.sh
# 看是否有报错输出邮件
ls -l /var/spool/mail/ /var/mail/ 2>/dev/null
# 测试：临时改成每分钟，输出重定向到文件
# * * * * * /bin/date >> /tmp/cron_test.log 2>&1
# cron 日志级别/配置
grep -E '^\s*(SHELL|PATH|MAILTO)' /etc/crontab
cat /etc/anacrontab 2>/dev/null
# 检查 anacron（cron.daily 可能由 anacron 执行且系统需运行足够久）
systemctl status anacron 2>/dev/null
```

### 常见原因
- cron 服务没运行/被 disable；容器未启动 cron。
- 任务写在 `/etc/cron.d/` 但缺少**用户字段**（系统 crontab 格式是 `分 时 日 月 周 用户 命令`），导致语法错误不执行。
- 脚本路径/命令非绝对路径，cron 的 PATH 只有 `/usr/bin:/bin` 等，找不到 `java`/`python`。
- 环境变量缺失（JAVA_HOME、LANG、自定义变量、`http_proxy`）。
- 权限不够、脚本不是可执行、文件 CRLF、shell 不兼容。
- `%` 未转义被 cron 解释为换行。
- 分钟/小时字段写错（如 `*/5` 写成 `*5`）、日和周逻辑、任务时间超长与上次重叠。
- 系统时间/时区不对；cron 任务在上次宕机期间错过（anacron 可补）。
- SELinux 阻止脚本执行（`audit.log` 有 avc）。
- 输出邮件失败/塞满 `/var/spool/mail`。
- `cron.allow` 存在但没列该用户，或 `cron.deny` 拒绝。

### 解决与验证
- 启动并 enable cron 服务；修正配置；脚本用绝对路径并显式设置 PATH/环境或 `source /etc/profile`；在 crontab 中输出重定向 `>> /var/log/cronjob.log 2>&1`。
- 每步加日志（`date`、`whoami`、退出码）方便排查；用 `flock` 防止任务重叠（`flock -n /tmp/job.lock -c /opt/job.sh`）。
- 用 `systemd timer` 替代 cron（更可控、可查 journal、`Persistent=true`），尤其是容器/云主机。
- 验证：临时设为每分钟确认执行并看日志；之后恢复原时间；监控任务成功指标/告警。
- 注意：`/etc/cron.d` 文件权限/名字不能带点（如 `backup.cron` 可能被忽略，用 `backup`，且不能含 `.`）；不同发行版 cron 实现（cronie vs cron）略有差异。

---

## 24. 权限拒绝（Permission denied）排查

### 现象
执行脚本/命令 `Permission denied`；应用报 `EACCES` / `Permission denied` 打开文件、绑定端口、写日志；访问目录失败；明明 `ls -l` 看起来有权限仍失败。

### 排查思路
按 Linux 权限模型逐项核对：
1. 谁在执行（`id`、`sudo -u app id`）？不是你以为的用户。
2. 文件/目录权限是否允许（r/w/x 对文件与目录含义不同）。
3. 路径上每一级目录是否有 x（进入）权限；用 `namei -l` 一次看清。
4. 所属用户/组是否正确（数字 uid/gid 是否与宿主机/容器一致）。
5. 父目录写权限决定新建/删除；SELinux/AppArmor、文件系统 mount 选项 `noexec`/`nosuid`/`ro`。
6. 文件 capability/immutable 属性（`chattr +i`）、ACL、sudoers 限制。
7. 端口权限：非 root 不能 bind <1024（需 capability 或 `net.ipv4.ip_unprivileged_port_start`）。
8. 脚本执行失败：无 x 位、脚本 shebang 解释器不可执行/CRLF、`noexec`。
9. 时钟/证书/密钥文件权限太宽（如 SSH key 拒绝）属于「权限过宽」而非拒绝。
10. 容器中 UID 映射/挂载权限/SELinux 标签。

### 具体命令

```bash
id; whoami
sudo -u app id
# 逐级路径权限
namei -l /opt/app/config/app.yml
ls -ld /opt /opt/app /opt/app/config /opt/app/config/app.yml
# 目标用户实际访问测试
sudo -u app test -r /etc/app/config.yml && echo readable || echo denied
sudo -u app test -x /opt/scripts/job.sh && echo executable || echo noexec
sudo -u app ls /data/app
# 目录权限细节
stat /opt/app/config/app.yml
getfacl /opt/app/config/app.yml 2>/dev/null
# 文件系统挂载选项/SELinux
findmnt /opt; mount | grep ' / '
getenforce
ls -Z /opt/app/config/app.yml
cat /var/log/audit/audit.log | grep -i avc | tail
ausearch -m avc -ts recent 2>/dev/null
# immutable/attr
lsattr /etc/passwd 2>/dev/null
# 文件系统只读
findmnt -no OPTIONS /
# 版本/exec
file /opt/scripts/job.sh
head -1 /opt/scripts/job.sh
# sudo 问题
sudo -l
# 端口 <1024（非 root）
cat /proc/sys/net/ipv4/ip_unprivileged_port_start
```

### 常见原因
- 运行用户不对（systemd 服务默认可能是 root 或指定 User；`sudo` 下 PATH/环境变化；cron 是另一个用户）。
- 目录缺 x 权限（最常见）：文件本身可读但路径中间目录没 x，`ls -l file` 看起来正常仍无法打开。
- 文件属主/属组错误（`chown` 后属主变了；root 创建的文件，app 用户改不了）。
- 文件缺 r 或 w/x；脚本缺 x（`chmod +x`）。
- 父目录不可写导致无法创建/删除（即使文件可写）。
- SELinux 拒绝（默认 enforcing，例如 web 服务访问错误目录、非标准端口）；查看 audit.log avc。
- 挂载 `noexec` 导致无法执行；`ro` 导致只读。
- 不可变属性 `chattr +i`、ACL 拒绝/顺序问题。
- sudoers 未授权该命令或 `secure_path` 问题。
- 端口 <1024 非 root 绑定失败（EACCES）。
- 容器 UID/GID 与挂载目录权限不匹配、rootless 映射、SELinux 容器标签。
- 文件被 `chmod 000`/父目录变更；umask 导致新建文件权限不符。

### 解决与验证
- 按最小权限修正：`chown app:app`、`chmod 750/640`、`chmod +x`、补目录 x（`chmod o+x` 慎用递归）、加入正确组后重新登录/重启服务（组变化需重开进程）。
- SELinux：`restorecon -Rv /path` 恢复默认标签，或 `semanage fcontext` 添加规则；临时 `setenforce 0` 只用于验证（生产不长期关闭）。
- 挂载：改 fstab 去掉 `noexec`/改 `rw` 后 remount；权限敏感目录缩小范围。
- 端口：改高端口 + 反代/iptables 转发，或 `setcap` 授权（`setcap 'cap_net_bind_service=+ep' /path/bin`），或调 `ip_unprivileged_port_start`。
- 容器：对齐 uid/gid、初始化目录属主、注意 volume 权限。
- 验证：以目标用户执行测试（`sudo -u app`）、应用无 EACCES 日志、审计无新 avc、业务操作成功。

---

## 25. 故障演练与排查建议

### 25.1 演练场景清单（建议在测试机/容器中做）

| 场景 | 制造方式 | 观察与验证 |
| --- | --- | --- |
| CPU 打满 | `stress-ng --cpu 4 --timeout 60s` / `yes > /dev/null &` | `top`、load、`mpstat`；区分 us/sy |
| 内存不足 | `stress-ng --vm 2 --vm-bytes 80%` 或分配大数组 | `free`、OOM 日志、`dmesg`、oom_score |
| 磁盘满 | `dd if=/dev/zero of=/tmp/big bs=1M count=...` | `df`、`du`、应用报错、写入测试 |
| inode 满 | 创建大量空文件 `for i in $(seq 1 100000); do touch /tmp/f$i; done` | `df -i`、`ls` 报错 |
| 删文件空间不释放 | 进程打开大文件后 `rm` | `df` 不变、`lsof +L1`、截断 fd |
| IO 高 | `stress-ng --hdd 4` 或 `dd` 写盘 | `iostat -xz`、`iotop`、`wa` |
| 端口占用 | `python3 -m http.server 8080 &` 再起同端口 | `ss -lntp`、`bind: address already in use` |
| 网络不通 | 加 iptables DROP / 停服务 / 改错网关 | ping/traceroute/`nc`/`tcpdump` 分层定位 |
| DNS 故障 | 改 `/etc/resolv.conf` 为无效 DNS | `dig` vs `getent`、`resolvectl` |
| 服务失败 | 改 unit ExecStart 指向不存在文件，或配置写错 | `systemctl status`/`journalctl` |
| 文件描述符耗尽 | `ulimit -n 64` 后跑打开文件的程序 | `Too many open files`、`/proc/PID/fd` |
| 僵尸进程 | 父进程 fork 子进程不 wait | `ps` 找 Z、父进程关系 |
| TIME_WAIT | 短连接压测 `ab`/`wrk` 到本机 | `ss -tan state time-wait`、端口耗尽 |
| 权限拒绝 | 建目录 700，用另一用户访问；`namei -l` | EACCES、SELinux avc |
| 计划任务 | crontab 配置错误 PATH 的脚本 | `/var/log/cron`、输出日志 |
| SSH 登录慢 | 设置 `UseDNS yes` 并模拟 DNS 不可达 | `ssh -vvv`、`sshd -T` |
| 只读文件系统/启动失败 | 测试机改 fstab 错误 UUID | 救援/单用户、`mount -a` |
| 日志暴涨 | 循环写日志的脚本 | `df`、`lsof`、logrotate |
| NFS 卡死 | 测试 NFS 挂载后停服务端 | `df`/`ls` 卡住、D 状态、`umount -l` |

### 25.2 演练注意事项

- 只在**隔离环境**（虚拟机/容器/云测试机/临时快照）执行，绝不在生产或共享环境做破坏性测试。
- 先做好快照/备份，知道如何回滚；预留控制台/VNC 访问。
- 控制资源上限与超时（`timeout 60`），避免测试机失控。
- 每次只注入一个故障，记录「假设 → 观测指标 → 定位命令 → 修复 → 验证」。
- 每次演练后清理：删大文件、停压测进程、恢复配置、删除测试 crontab/防火墙规则。
- 用监控和日志记录演练，复盘「如果发生在生产怎么更快定位」。

### 25.3 面试回答框架

**问：线上服务变慢，你怎么排查？**
1. 先确认影响范围与变更（监控、发布记录、单点/全局），必要时止损。
2. 登录机器/看监控，按资源四件套：`uptime/free/vmstat/iostat/df/ss`。
3. 结合应用日志、错误率、依赖服务、数据库慢查询、网络链路。
4. 定位后修复，保留现场，复盘根因和监控告警改进。

**问：CPU 高和 load 高的关系？**
load 统计可运行 + D 状态任务；CPU 高会推高 load，但 load 高不一定 CPU 高（可能是 IO/不可中断阻塞/NFS/锁/大量进程）；要看 `vmstat` 的 `r/b/wa` 和 D 进程。

**问：怎么判断磁盘问题是空间还是 inode？**
`df -h` 空间，`df -i` inode；若空间满看 `du`/大文件/删文件未释放；inode 满看大量小文件目录。另外看 `lsof +L1` 与挂载覆盖。

**问：服务启动失败怎么快速定位？**
`systemctl status -l` → `journalctl -u` → `systemctl cat` → 手动以服务用户执行 → 检查权限/端口/依赖/配置/SELinux/磁盘内存。

**问：网络不通怎么分层排查？**
链路（`ip link`）→ 网络层（IP/路由/网关/ARP/ping/MTU）→ 传输层（端口监听/`nc`/防火墙/`tcpdump`）→ 应用层（curl/日志）→ DNS。抓包看 SYN/SYN-ACK/RST/无响应，区分中间拦截、未监听、丢包。

**问：为什么不能直接 `kill -9`？**
-9 不可捕获，进程无法清理临时文件、连接、锁、事务，可能丢数据/残留锁；优先 -15 给优雅退出机会，只有卡死/不响应才 -9；D 状态和僵尸 -9 也无效。

**问：线上严禁哪些操作？**
无备份改配置、无 `daemon-reload` 改 unit、直接 `rm` 正在写的日志、`kill -9` 数据库/业务主进程、生产 `chmod -R 777`、关闭 SELinux/防火墙排障后不恢复、`tcpdump` 抓全量长时间、直接 `drop_caches`、无 dry-run 的 `rsync --delete`、无确认的 `fsck -y`、无规划重启。
