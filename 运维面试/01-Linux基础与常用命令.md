# 01 Linux 基础与常用命令

> 面向运维校招：覆盖高频理论 + 常用命令、参数、示例与排错。命令默认以 RHEL/CentOS 系为准，Debian/Ubuntu 差异会单独注明。

---

## 1. FHS 目录结构

FHS（Filesystem Hierarchy Standard）规定了 Linux 各目录的职责，面试常问「/etc、/var、/usr 区别」「/proc 是什么」。

| 目录 | 用途 | 常见内容/注意点 |
| --- | --- | --- |
| `/` | 根目录 | 所有路径起点 |
| `/bin` `/sbin` | 基础命令、管理命令 | 现代发行版多为 `/usr/bin`、`/usr/sbin` 的软链接 |
| `/usr` | 用户级只读程序与数据 | `/usr/bin`、`/usr/lib`、`/usr/local`（源码安装默认位置）、`/usr/share` |
| `/etc` | 系统与软件配置文件 | `/etc/passwd`、`/etc/ssh/sshd_config`、`/etc/fstab`、`/etc/systemd/system` |
| `/var` | 经常变化的数据 | `/var/log` 日志、`/var/lib` 状态数据（如 MySQL 数据目录常见）、`/var/cache`、`/var/spool/cron`、`/var/run`（常链接到 `/run`） |
| `/home` | 普通用户家目录 | `/home/user` |
| `/root` | root 家目录 | 不在 `/home` 下 |
| `/tmp` | 临时文件 | 通常 10 天左右清理，可被 `systemd-tmpfiles` 管理；不要存重要数据 |
| `/opt` | 第三方软件安装目录 | 如 `/opt/app` |
| `/srv` | 服务数据目录 | 较少用 |
| `/dev` | 设备文件 | `/dev/sda`、`/dev/null`、`/dev/zero`、`/dev/tcp`（bash 特性） |
| `/proc` | 内核/进程运行时信息的虚拟文件系统 | `/proc/cpuinfo`、`/proc/meminfo`、`/proc/<pid>/`、`/proc/loadavg` |
| `/sys` | 内核设备和驱动的 sysfs 接口 | 调优、查看设备树、cgroup 挂载 |
| `/run` | 运行时数据（tmpfs，重启清空） | PID 文件、socket、lock 文件 |
| `/mnt` `/media` | 临时挂载点/可移动介质 | |
| `/lib` `/lib64` | 动态库与内核模块 `/lib/modules` | 常为 `/usr/lib` 软链 |
| `/boot` | 引导文件 | 内核 `vmlinuz`、`initramfs`、GRUB 配置 |
| `/lost+found` | ext 文件系统 fsck 恢复出的碎片 | |

高频区分：
- `/var`：运行时会变；`/usr`：安装后基本只读。
- 磁盘满排查通常先看 `/var/log`、`/var/lib`、`/tmp`、应用日志。
- `/proc`、`/sys` 不占磁盘，是内存里的虚拟文件系统。

---

## 2. 文件与目录操作

### 2.1 查看与切换

```bash
pwd                 # 当前路径
cd /var/log         # 进入目录
cd -                # 回到上一次目录
cd ~                # 家目录
ls -lah             # 全部（含隐藏）、长格式、人类可读大小
ls -lt              # 按修改时间倒序
ls -ltr             # 按时间正序（旧的在前），看最新日志常用
ls -ld /etc         # 看目录本身而非目录内容
ls -li              # 显示 inode
ls -lhS             # 按大小排序
tree -L 2 /etc      # 树形显示 2 层
```

### 2.2 创建/复制/移动/删除

```bash
mkdir -p /data/app/logs          # 递归创建，存在不报错
mkdir -m 755 /data/backup        # 创建时指定权限
touch file && touch -t 202601010000 file   # 创建空文件/修改时间戳
cp -a src/ dst/                  # 归档复制：保留权限、属主、时间，递归
cp -r dir1 dir2                  # 递归复制
cp -f a b                        # 强制覆盖
cp -i a b                        # 覆盖前确认
cp -v a b                        # 显示过程
mv old new                       # 重命名/移动，同文件系统内是改目录项
rm -rf /tmp/test                 # 递归强制删除（危险命令，执行前先 pwd/ls 确认）
rm -f file                       # 强制不提示
rmdir empty_dir                  # 只能删空目录
```

注意：
- `cp -a` 比 `cp -r` 更完整（`-a` = `-dpR`，保留链接、属性、递归）。
- 跨文件系统 `mv` 实际是复制+删除，大目录会慢，源文件权限/时间可能变化。
- 生产禁止无脑 `rm -rf`；可用 `rm -rf --` 处理以 `-` 开头的文件名，或 `find . -name '*.log' -delete`。
- 删除前可用 `ls` 先看，或者用 `trash-cli`、先 `mv` 到临时目录。
- 避免 `rm -rf $DIR/` 当变量为空时变成 `rm -rf /`，脚本中要加 `${DIR:?}` 保护。

### 2.3 查找与统计

```bash
which java               # 命令路径（查 PATH）
whereis java             # 程序及 man 等
type -a ls               # 判断是内置、别名还是外部命令
stat file                # 查看 inode、权限、时间（atime/mtime/ctime）
wc -l file               # 行数；wc -c 字节；wc -w 单词
du -sh /var/log/*        # 各文件/目录占用
df -h                    # 文件系统使用率
file xxx                 # 文件类型
```

---

## 3. 文本处理

### 3.1 查看文件

```bash
cat file                 # 全文输出；cat -n 带行号；cat -A 显示不可见字符
tac file                 # 倒序输出
less file                # 分页查看，推荐；/ 搜索，n 下一个，G 末尾，g 开头，F 跟踪（类似 tail -f），q 退出
more file                # 分页，只能向下
head -n 20 file          # 前 20 行；head -c 100 取前 100 字节
tail -n 100 file         # 后 100 行
tail -f app.log          # 实时跟踪新增内容
tail -F app.log          # 跟踪并处理日志轮转（文件被 rename/重建后继续跟）
tail -f app.log | grep -i error
```

### 3.2 管道与重定向

管道 `|` 把前一个命令的 stdout 作为后一个命令的 stdin；默认只传 stdout，stderr 需要 `2>&1`。

```bash
cmd > file          # 覆盖 stdout
cmd >> file         # 追加 stdout
cmd 2> err.log      # 重定向 stderr
cmd > out.log 2>&1  # stdout+stderr 都写入 out.log（旧写法，等价于 &>）
cmd &> all.log      # bash 用法：stdout+stderr 写入
cmd 2>/dev/null     # 丢弃错误输出
cmd < input.txt     # 输入重定向
cmd <<EOF           # Here Document
hello
EOF
cmd > /dev/null 2>&1 &   # 丢弃输出后台运行
```

注意顺序：`cmd 2>&1 > out.log` 是先让 stderr 指向当前 stdout（终端），再把 stdout 改到 out.log，stderr 仍输出终端。顺序很重要。

其他技巧：
- `tee file`：既输出到屏幕又写文件，`cmd | tee -a log` 追加。
- `| xargs`：把输入变成参数，见下。
- 进程替换：`diff <(cmd1) <(cmd2)`。
- `/dev/null` 黑洞；`/dev/zero` 提供无限零字节。

### 3.3 grep

```bash
grep 'error' app.log
grep -i 'error' app.log        # 忽略大小写
grep -v 'debug' app.log        # 反选，不含 debug 的行
grep -n 'error' app.log        # 显示行号
grep -r 'timeout' /etc/        # 递归目录
grep -rn --include='*.conf' 'timeout' /etc/
grep -c 'error' app.log        # 匹配行数
grep -o 'uid=[0-9]*' app.log   # 只输出匹配的部分
grep -E 'error|warn' app.log   # 扩展正则（等价 egrep）
grep -F 'a.b' file             # 固定字符串，不当正则
grep -A 3 -B 2 'error' app.log # 匹配行前后几行
grep -w 'root' /etc/passwd     # 整词匹配
grep -l 'pattern' *.conf       # 只列文件名
grep -L 'pattern' *.conf       # 列出不匹配的文件
grep -q 'ok' file && echo ok   # 静默，仅用返回码
grep -P '\d+' file             # Perl 正则（支持 \d、\s 等）
grep --color=auto 'x' file
```

### 3.4 sed

sed 是流式行编辑器，默认不修改原文件（除非 `-i`）。

```bash
sed -n '10,20p' file                 # 打印 10-20 行（-n 抑制默认输出）
sed -n '/start/,/end/p' file         # 打印范围
sed -i 's/old/new/g' file            # 原地替换所有
sed -i 's/old/new/g' file.bak        # 备份后替换（GNU：带后缀）
sed -i 's/old/new/' file             # 每行只替换第一个
sed '2d' file                        # 删除第 2 行
sed '/^#/d' file                     # 删除注释行
sed '/^$/d' file                     # 删除空行
sed 's/^/prefix /' file              # 行首添加
sed 's/$/suffix/' file               # 行尾添加
sed -n '5p' file
sed '/error/s/INFO/ERR/g' file       # 只处理含 error 的行
sed 's/[[:space:]]\+$//' file        # 去行尾空白
```

常用命令：`s` 替换、`d` 删除、`p` 打印、`a` 追加行、`i` 插入行、`c` 替换行。多行修改注意 `-i` 备份。

### 3.5 awk

awk 按行处理，字段默认按空白分隔，`$0` 整行，`$1..$n` 字段，`NR` 行号，`NF` 字段数，`FS`/`OFS` 输入/输出分隔符。

```bash
awk '{print $1, $3}' file
awk -F: '{print $1, $7}' /etc/passwd          # 冒号分隔，打印用户与 shell
awk -F: '$3 >= 1000 {print $1}' /etc/passwd   # 条件过滤
awk 'NR>=10 && NR<=20' file
awk '/error/ {print $0}' app.log
awk '{sum+=$1} END {print sum}' nums.txt      # 求和
awk '{cnt[$1]++} END {for (k in cnt) print k, cnt[k]}' access.log   # 统计词频
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head    # Top N
awk -F'"' '{print $2}' access.log | sort | uniq -c | sort -rn | head  # 统计 URL
awk 'BEGIN {FS=","; OFS="\t"} {print $1,$2}' data.csv
awk -v threshold=100 '$5 > threshold {print}' file
awk '{printf "%-10s %5d\n", $1, $2}' file
awk '!seen[$0]++' file                        # 去重且保持顺序
```

### 3.6 find 与 xargs

```bash
find /var/log -name '*.log'                   # 按名字
find /tmp -type f -mtime +7                   # 普通文件，7 天前修改（+7 大于7天，-7 小于7天）
find /tmp -type f -mmin -30                   # 30 分钟内修改
find /data -size +100M                        # 大于 100M
find . -type d -name 'node_modules' -prune -o -type f -name '*.js' -print
find /var/log -name '*.log' -mtime +7 -delete  # 删除 7 天前日志
find /data -name '*.tmp' -exec rm -f {} \;
find /data -name '*.sh' -exec chmod +x {} +
find /etc -perm -4000 -type f                 # 找 SUID 文件
find /root -maxdepth 2 -user nginx
find . -type f -print0 | xargs -0 grep -l 'xxx'
```

`-mtime +7` 表示修改时间在 7 天前（`+` 是大于，`-` 是小于）；`-newer file` 比某文件新；`-empty` 空文件；`-perm` 权限匹配。

```bash
cmd | xargs rm -f                      # 接管道参数
cmd | xargs -n 1 echo                  # 每次传 1 个参数
cmd | xargs -I{} mv {} /backup/{}      # 占位符
find . -name '*.log' -print0 | xargs -0 -P 4 -n 10 gzip -q  # 处理含空格文件名，4 进程并行，避免参数过长
```

坑：`xargs` 不带 `-0` 按空白切分，文件名含空格会出错；`find -exec {} +` 是更省 exec 的写法；`rm` 找不到文件会报错，可 `-r` 或 `-f`。

### 3.7 正则基础

| 符号 | 含义 | 例 |
| --- | --- | --- |
| `.` | 任意单字符 | `a.c` 匹配 abc |
| `*` | 前一个字符 0 次或多次 | `ab*c` |
| `+` | 1 次或多次（ERE） | `[0-9]+` |
| `?` | 0 或 1 次（ERE） | `colou?r` |
| `^` `$` | 行首/行尾（行内anchors） | `^root`、`$` |
| `[abc]` `[^abc]` | 字符集/取反 | `[0-9]` |
| `[a-z]` | 范围 | |
| `()` | 分组（ERE） | `(ab)+` |
| `|` | 或（ERE） | `error|warn` |
| `{}` | 次数（ERE） | `[0-9]{1,3}` |
| `\d` `\s` `\w` | 数字/空白/单词（Perl/PCRE，grep -P） | |
| `\` | 转义 | `\.` 匹配点 |

grep 默认 BRE，需加 `-E` 或 `egrep` 才支持 `+ ? | () {}`；awk 的正则即 ERE；sed 默认 BRE，`-E` 支持 ERE。

### 3.8 其他文本工具

```bash
sort -n file            # 数值排序；sort -h 人类可读大小；sort -r 倒序；sort -k2 -t: 按第二字段
sort -u file            # 排序去重
uniq -c                 # 计数（必须先用 sort）；uniq -d 只显示重复行
cut -d: -f1 /etc/passwd # 按分隔符取字段
cut -c1-10 file         # 取每行前 10 个字符
tr 'a-z' 'A-Z'          # 大小写转换；tr -d '\r' 去 Windows 换行
paste a b               # 横向合并
diff -u a b             # 差异；diff -r 目录比较；diff -y -W 120 并排
cmp a b                 # 字节比较
column -t file          # 对齐输出
iconv -f gbk -t utf-8 file
base64 file
sha256sum file && md5sum file
```

---

## 4. 权限与属主

### 4.1 rwx 含义

| 对象 | r | w | x |
| --- | --- | --- | --- |
| 文件 | 读内容 | 修改内容 | 执行 |
| 目录 | 列出目录项（ls） | 在目录内新建/删除/重命名 | 进入目录（cd）、访问内部文件元数据 |

- 文件的权限由文件本身的 mode 决定；删除/重命名文件取决于父目录的写权限 + 执行权限。
- 目录的 `x` 必不可少：只有 `r` 没有 `x` 只能看到文件名无法 `ls -l`/stat/进入；只有 `x` 可进入但无法列目录。
- root 基本绕过 DAC 权限（但执行文件仍需 x 位，且受只读文件系统等限制）。

### 4.2 权限表示

```text
-rwxr-xr--  1 root root 1234 Jan 1 00:00 test.sh
类型(u/g/o)
```

- 第 1 位：`-` 普通文件、`d` 目录、`l` 软链接、`c` 字符设备、`b` 块设备、`s` socket、`p` 管道。
- 共 9 位：属主 u、属组 g、其他 o，每组 rwx。
- 数字：r=4 w=2 x=1。`rwxr-xr--` = 754。
- 111=1(x), 555=5(r-x), 644=rw-r--r--（文件默认常见）, 755=rwxr-xr-x（目录/脚本）, 600=只属主读写, 700=只属主, 777=全权限（不安全）, 1777=/tmp（加 sticky）。

### 4.3 chmod / chown / chgrp / umask

```bash
chmod 755 deploy.sh              # 数字
chmod u+x deploy.sh              # 符号
chmod g-w,o-r file               # 去掉组写、其他读
chmod -R 750 /data/app           # 递归（注意对目录与文件同时改可能不合适）
chmod a+r file                   # 所有人可读
chmod +s /path/prog              # 加 SUID/SGID（按对象）
chmod u+s /path/prog             # SUID
chmod g+s /shared                # 目录 SGID：新文件继承目录属组
chmod +t /shared                 # Sticky：只有属主/目录主/root 可删文件
chmod --reference=a b            # 复制权限

chown nginx:nginx /data/web      # 改属主:属组
chown -R app:app /opt/app        # 递归
chown :devops file               # 仅改属组
chgrp devops file                # 仅改属组
chown 1000:1000 file             # 数字 uid/gid
```

umask：默认权限掩码，创建文件 `666 & ~umask`，创建目录 `777 & ~umask`。常见 umask 022 → 文件 644、目录 755；umask 027 → 文件 640、目录 750；umask 077 → 文件 600、目录 700。

```bash
umask              # 查看当前
umask 027          # 当前 shell 生效，写 ~/.bashrc 持久
umask -S
```

### 4.4 特殊权限

- SUID（4xxx）：可执行文件运行时以文件属主身份执行，如 `/usr/bin/passwd`（root 所有，普通用户改密码时临时以 root 权限写 shadow）。`ls -l` 显示在属主 x 位为 `s`。
- SGID（2xxx）：可执行文件运行时以文件属组身份；对目录设置后，目录内新建文件继承该目录属组（团队协作目录常用）。
- Sticky（1xxx）：对目录设置，目录内文件只有属主、目录属主或 root 可删除/重命名，`/tmp` 典型 `drwxrwxrwt`。
- 设置：`chmod u+s`、`chmod g+s`、`chmod +t`，或数字 `4755`、`2775`、`1777`。
- 风险：SUID root 的程序若有漏洞可提权，排查异常 SUID 文件：`find / -perm -4000 -type f 2>/dev/null`。

### 4.5 sudo 与 sudoers

```bash
sudo command                    # 以 root 执行
sudo -i                         # 切换 root 登录 shell
sudo -u nginx command           # 以指定用户执行
sudo -l                         # 查看当前用户被授予的权限
sudo -v / sudo -k               # 刷新/清除凭据缓存
visudo                          # 编辑 /etc/sudoers，带语法检查（必须用 visudo）
visudo -f /etc/sudoers.d/app    # 编辑子配置文件
```

sudoers 规则语法：`用户 主机=(可切换用户) 命令`，例如：

```text
# 允许 ops 组免密执行 systemctl restart nginx、查看日志
%ops ALL=(root) NOPASSWD: /bin/systemctl restart nginx, /usr/bin/journalctl
# 允许 alice 所有命令
alice ALL=(ALL:ALL) ALL
# 给 deploy 用户重启某服务
deploy ALL=(root) NOPASSWD: /bin/systemctl restart myapp
# 拒绝某命令（放在允许规则后面）
bob ALL=(ALL) ALL, !/bin/su
```

- 推荐在 `/etc/sudoers.d/` 放独立文件（`#includedir /etc/sudoers.d` 默认已启用），权限 440。
- `NOPASSWD` 免密；`Defaults env_reset`、`secure_path` 注意 sudo 下 PATH 可能变化。
- 审计：sudo 日志在 `/var/log/secure`（RHEL）或 `/var/log/auth.log`（Debian）。
- 常见坑：`sudo` 找不到命令——`secure_path` 不包含某目录，用绝对路径或 `sudo env PATH=...`。
- 不要随意 `chmod 777 /etc/sudoers`；必须 `visudo` 验证。

### 4.6 ACL 概念

ACL（Access Control List）在传统 ugo 权限之外为单个用户/组设置权限，适合「同一目录下多个不同用户需要不同权限」。

```bash
getfacl /data/shared
setfacl -m u:alice:rwx /data/shared         # 给 alice rwx
setfacl -m g:dev:rx /data/shared            # 给组 dev rx
setfacl -m d:u:alice:rwx /data/shared       # 默认 ACL，目录内新文件继承
setfacl -x u:alice /data/shared             # 移除
setfacl -b /data/shared                     # 清除全部 ACL
setfacl -R -m u:app:rx /opt/app
```

`ls -l` 权限位末尾出现 `+` 表示有 ACL。ACL 需要文件系统挂载支持 `acl`（ext4 默认支持）。mask 是 ACL 中有效权限上限，`setfacl` 会自动调整。

---

## 5. 用户与组管理

```bash
whoami; id; id nginx; groups            # 我是谁、uid/gid/附加组
useradd -m -s /bin/bash -G wheel,dev alice   # 创建用户：家目录、shell、附加组
useradd -r -s /sbin/nologin appuser     # 系统用户（-r），不可登录
useradd -u 1500 -d /data/alice alice    # 指定 uid/家目录
passwd alice                            # 设置密码
echo 'Passw0rd!' | passwd --stdin alice # 非交互（RHEL）；Debian 用 chpasswd
usermod -aG wheel alice                 # 追加附加组（-a 必须，否则覆盖）
usermod -L alice / -U alice             # 锁定/解锁（在 shadow 密码前加 !）
usermod -s /sbin/nologin alice          # 改 shell 禁止登录
usermod -d /newhome -m alice            # 改家目录并迁移
userdel -r alice                        # 删除用户及家目录（慎用）
groupadd devops
groupmod -n newname oldname
groupdel devops
gpasswd -a alice devops                 # 加组；-d 移除
newgrp devops                           # 临时切换当前组（需重新登录或 newgrp 生效）
chage -l alice                          # 密码有效期
chage -M 90 alice                       # 90 天过期
chage -d 0 alice                        # 下次登录强制改密
```

关键文件：
- `/etc/passwd`：`用户名:x:uid:gid:说明:家目录:shell`。`x` 表示密码在 shadow。uid 0 为 root；普通用户通常 uid>=1000（RHEL）/1000（Debian）；系统用户 1-999。
- `/etc/shadow`：只 root 可读，`用户名:加密密码:最后修改:最小间隔:最大有效期:警告:宽限:失效:保留`。密码字段 `!` 或 `*` 表示锁定/无密码。
- `/etc/group`：`组名:x:gid:成员列表`。
- `/etc/gshadow`：组密码与管理。
- `/etc/login.defs`：默认 uid 范围、密码策略、umask。
- `/etc/skel`：新用户家目录初始化文件来源。
- `/etc/nologin`：存在时普通用户不能登录（root 除外）。
- `/etc/default/useradd`：useradd 默认参数。

坑：`usermod -G` 不加 `-a` 会把用户从其他附加组中移除；修改组后需重新登录才在 `id` 中生效；删除用户前确认其进程：`pkill -u alice` 或 `userdel` 报「user is currently used by process」。

---

## 6. 软链接与硬链接

| 对比项 | 硬链接 hard link | 软链接/符号链接 symbolic link |
| --- | --- | --- |
| 实质 | 目录项指向同一 inode，多个文件名共享一份数据 | 独立 inode，内容是目标路径字符串 |
| inode | 相同 | 不同 |
| 创建 | `ln source hardlink` | `ln -s source softlink` |
| 跨文件系统 | 不可以 | 可以 |
| 链接目录 | 不允许（普通用户不能硬链目录，防目录环） | 可以 |
| 源删除后 | 数据仍可访问（链接数减一，直到为 0 才删数据） | 成为悬空链接（dangling），报 No such file |
| 大小 | `ls -l` 大小同源文件，链接数增加 | 大小为路径字符串长度 |
| 注意 | 源文件必须存在，不能跨分区 | 建议用绝对路径；相对路径相对链接所在目录解析 |

```bash
ln /data/a /data/b        # 硬链接
ln -s /data/a /data/link  # 软链接
ls -li                    # 查看 inode 和硬链接计数
stat file                 # Links 计数
readlink -f link          # 解析最终目标
ln -sfn /new/target /app/current   # 强制更新软链（-n 防止把链接放进目录里）
find -L /path -type l -xtype l     # 找悬空软链
```

坑：`ln -s target dir` 当 `dir` 是已存在目录时，会在 `dir` 下创建同名链接；脚本里常用 `ln -sfn`；删除软链 `rm link` 不要加 `/`（`rm link/` 会删目标内容）。硬链接数含义：普通文件 1，每多一个硬链接 +1；目录链接数通常为 2 + 子目录数。

---

## 7. 归档与压缩

```bash
tar -czvf backup.tar.gz /data/app            # 创建 gzip 压缩归档
tar -cjvf backup.tar.bz2 dir/                # bzip2，更慢但更小
tar -cJvf backup.tar.xz dir/                 # xz，压缩率更高
tar -xzvf backup.tar.gz                      # 解压到当前目录
tar -xzvf backup.tar.gz -C /data/restore     # 解压到指定目录
tar -tzvf backup.tar.gz                      # 只查看不解压
tar -tzf backup.tar.gz | grep 'pattern'
tar -czf - /data/app | ssh root@host 'cat > /backup/app.tar.gz'   # 远程备份
tar --exclude='*.log' --exclude='node_modules' -czf app.tar.gz /data/app
tar -xzf file.tar.gz -C /opt --strip-components=1  # 去掉顶层目录
```

参数组合记忆：`c` 创建、`x` 解包、`t` 列表、`z` gzip、`j` bzip2、`J` xz、`v` 显示过程、`f` 指定文件（通常放最后）、`C` 切换目录、`p` 保留权限、`--exclude` 排除。

```bash
gzip file.log                # 压缩后生成 file.log.gz，原文件消失
gzip -d file.log.gz          # 解压（gunzip）
gzip -k file.log             # 保留原文件
zcat file.log.gz             # 不解压查看
zgrep 'error' file.log.gz
zip -r backup.zip dir/       # zip 归档（跨平台）
unzip backup.zip
unzip backup.zip -d /opt/
unzip -l backup.zip          # 列出内容
```

坑：`tar` 打包绝对路径默认会警告；解压前用 `-t` 检查；覆盖文件会直接覆盖；`tar` 处理大文件耗时长，可用 `pigz` 多核压缩（`tar -I pigz -cf ...`）；备份关键数据后要验证可解压。

---

## 8. 进程管理

### 8.1 查看进程

```bash
ps aux                    # 所有进程，BSD 风格：USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND
ps -ef                    # 全格式，显示 PPID
ps -eo pid,ppid,stat,%cpu,%mem,cmd --sort=-%cpu | head
ps -p 1234 -o pid,ppid,stat,cmd
ps -ef | grep nginx | grep -v grep
pgrep -a nginx            # 按名查 PID
pstree -p 1234            # 进程树
top                        # 交互：P 按 CPU 排序，M 按内存，T 按时间，1 展开 CPU，c 显示完整命令，k kill，r renice
top -p 1234 -H            # 查看线程
htop                       # 更友好（可能需要安装），F6 排序，F5 树状，F9 kill
```

`ps` STAT 代码：`R` 运行/可运行、`S` 可中断睡眠、`D` 不可中断睡眠（通常等 IO）、`Z` 僵尸、`T` 暂停/跟踪停止、`I` 空闲内核线程；后缀 `<` 高优先级、`N` 低优先级、`s` 会话首进程、`l` 多线程、`+` 前台进程组。

### 8.2 信号与 kill

```bash
kill -l                    # 列出信号
kill -15 PID               # SIGTERM，默认，优雅退出（进程可捕获清理）
kill -9 PID                # SIGKILL，强制杀死，不可捕获，可能导致数据/锁问题
kill -1 PID                # SIGHUP，常让进程重载配置（如 nginx -s reload、sshd reload）
kill -2 PID                # SIGINT，Ctrl+C
kill -3 PID                # SIGQUIT，Java 线程栈 dump
killall nginx              # 按名字杀所有
pkill -f 'java.*app.jar'   # 按完整命令行匹配，危险，先用 pgrep -af 确认
pkill -u alice             # 杀某用户所有进程
kill -0 PID               # 探测进程是否存在（不发信号）
```

- 优先 `-15`（TERM），等待几秒仍不退出再 `-9`（KILL）。比如 systemd 的 `systemctl stop` 先发 SIGTERM，超时 `TimeoutStopSec` 后发 SIGKILL。
- `-9` 杀不掉的常见原因：进程处于 D 状态等内核 IO、僵尸进程已死只是父进程未回收（杀父进程或等父进程 wait）、权限不足。僵尸无法被 kill。
- 优雅重载：`nginx -s reload`、`kill -HUP $(cat /run/nginx.pid)`、`systemctl reload nginx`。

### 8.3 前后台作业

```bash
cmd &                      # 后台运行
jobs -l                    # 查看当前 shell 作业
fg %1                      # 调到前台
bg %1                      # 后台继续
Ctrl+Z                     # 暂停前台作业
nohup cmd > out.log 2>&1 & # 忽略 SIGHUP，退出终端仍运行
disown -h %1               # 让作业不接收 SIGHUP
setsid cmd &               # 新会话运行
screen -S work             # 会话保持；Ctrl+A D 分离；screen -r 恢复
tmux new -s work           # tmux；Ctrl+B D 分离；tmux attach -t work
```

注意：`nohup` 不重定向时输出到 `nohup.out`；直接 `cmd &` 在关闭 shell 时可能收到 SIGHUP；生产长期运行推荐 systemd service 而不是 nohup。

### 8.4 优先级与资源

```bash
nice -n 10 cmd             # 启动时设置 nice（-20 最高，19 最低）
renice 10 -p PID           # 调整运行中进程
renice +5 -u alice
taskset -cp 0-3 PID        # 查看/绑定 CPU 亲和性
ulimit -a                  # 当前资源限制
ulimit -n 65535            # 临时提高文件描述符
ionice -c3 -p PID          # 设置 IO 优先级（idle）
```

`/proc/<pid>/` 常用：`cmdline`、`environ`、`cwd`（软链）、`exe`、`fd/`、`status`、`limits`、`maps`、`stat`、`io`。

---

## 9. systemd 服务管理

### 9.1 unit 文件结构

unit 文件位于 `/usr/lib/systemd/system/`（发行版自带）、`/etc/systemd/system/`（管理员覆盖/自定义，优先级更高）、`/run/systemd/system/`（运行时）。

常见 unit 类型：`.service` 服务、`.socket` 套接字、`.target` 目标（类似运行级别）、`.timer` 定时器、`.mount`、`.path`、`.device`。

示例 `/etc/systemd/system/myapp.service`：

```ini
[Unit]
Description=My Web App
Documentation=https://example.com/docs
After=network-online.target mysql.service
Wants=network-online.target
Requires=mysql.service     # 强依赖，mysql 失败本服务也失败
Conflicts=oldapp.service

[Service]
Type=simple                # 默认；exec 主进程；forking 传统守护进程；oneshot 执行一次；notify 需 sd_notify；dbus
User=app
Group=app
WorkingDirectory=/opt/app
Environment="JAVA_HOME=/usr/lib/jvm/java-17" "SPRING_PROFILES_ACTIVE=prod"
EnvironmentFile=-/etc/sysconfig/myapp    # 前面的 - 表示文件不存在不报错
ExecStartPre=/bin/mkdir -p /var/log/myapp
ExecStart=/usr/bin/java -jar /opt/app/app.jar
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/bin/kill -TERM $MAINPID
Restart=on-failure        # no/on-success/on-failure/on-abnormal/on-abort/always
RestartSec=5
TimeoutStartSec=30
TimeoutStopSec=30
KillMode=control-group    # 停止时杀整个 cgroup
LimitNOFILE=65535
Nice=0
# 安全加固
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ReadWritePaths=/var/log/myapp /var/lib/myapp

[Install]
WantedBy=multi-user.target
```

- `After`/`Before` 只定顺序，不等于依赖；`Requires`/`Wants` 定依赖（Wants 弱依赖，失败不影响）。
- `Restart=always` 需谨慎，若配置错误会无限重启；配合 `StartLimitIntervalSec`/`StartLimitBurst`（在 `[Unit]`）限流。
- 修改 unit 后必须 `systemctl daemon-reload`；enable 才会开机自启。
- 查看某个 unit 的最终配置：`systemctl cat myapp`；查看覆盖：`systemctl edit myapp`（生成 drop-in 到 `/etc/systemd/system/myapp.service.d/override.conf`）。
- `Type=forking` 常配合 `PIDFile=`；Type=simple 时 ExecStart 的进程不能自己 daemonize 退出。
- 环境变量也可用 `systemctl set-environment` 或 `EnvironmentFile`。

### 9.2 systemctl 常用

```bash
systemctl start|stop|restart|reload|try-restart nginx
systemctl enable|disable nginx             # 开机自启
systemctl enable --now nginx               # 启用并立即启动
systemctl is-active nginx; systemctl is-enabled nginx; systemctl is-failed nginx
systemctl status nginx -l                   # 详细状态和最近日志
systemctl daemon-reload                     # unit 文件变化后重载
systemctl list-units --type=service --state=running
systemctl list-unit-files --state=enabled
systemctl list-timers
systemctl show nginx -p MainPID -p ExecMainStatus
systemctl reset-failed nginx               # 清除失败计数，重启限制
systemctl mask nginx                       # 屏蔽（链接到 /dev/null），比 disable 更彻底
systemctl unmask nginx
systemctl cat nginx
systemctl edit nginx
```

### 9.3 journalctl

```bash
journalctl -u nginx -f                  # 跟踪某服务日志
journalctl -u nginx --since '10 min ago' --no-pager
journalctl -u nginx --since "2026-01-01 10:00:00" --until "2026-01-01 11:00:00"
journalctl -p err -b                    # 本次启动的错误级别以上日志
journalctl -b -1                        # 上一次启动日志
journalctl -xe                          # 最近日志 + 解释
journalctl -k                           # 内核日志（等价 dmesg）
journalctl -n 100 --no-pager
journalctl _PID=1234
journalctl --disk-usage                 # 日志占用
journalctl --vacuum-size=100M           # 清理到 100M
journalctl --vacuum-time=7d
journalctl -o json-pretty -u nginx
```

`/etc/systemd/journald.conf` 配置 `SystemMaxUse`、`MaxRetentionSec`、`Storage=persistent/volatile`、`ForwardToSyslog`。日志持久化目录 `/var/log/journal`，未开启时在 `/run/log/journal`（重启丢失）。

### 9.4 target 与运行级别

```bash
systemctl get-default
systemctl set-default multi-user.target     # 字符界面
systemctl isolate multi-user.target         # 立即切换
systemctl list-units --type=target
```

| 传统 runlevel | systemd target | 含义 |
| --- | --- | --- |
| 0 | poweroff.target | 关机 |
| 1 / S | rescue.target | 单用户救援 |
| 2 | multi-user.target | 多用户无网络（部分体系） |
| 3 | multi-user.target | 多用户命令行 |
| 4 | multi-user.target | 保留 |
| 5 | graphical.target | 图形界面 |
| 6 | reboot.target | 重启 |
| — | emergency.target | 紧急 shell（更小） |

---

## 10. 软件包管理

### 10.1 RHEL/CentOS/Fedora（dnf / yum）

```bash
dnf install nginx -y
dnf remove nginx -y
dnf update nginx            # 升级指定包；dnf update 升级全部
dnf upgrade -y              # 同上
dnf search nginx
dnf info nginx
dnf list installed | grep nginx
dnf provides /etc/nginx/nginx.conf      # 哪个包提供该文件
dnf repoquery -l nginx                  # 包内文件列表（dnf-utils）
dnf clean all                          # 清缓存
dnf makecache
dnf history                            # 事务历史
dnf history undo <id>
dnf group install "Development Tools"
rpm -ivh package.rpm                   # 安装本地 rpm
rpm -Uvh package.rpm                   # 升级
rpm -e package                         # 卸载
rpm -qa | grep nginx                   # 已安装列表
rpm -qf /usr/sbin/nginx                # 文件属于哪个包
rpm -ql nginx                          # 包安装文件列表
rpm -qc nginx                          # 配置文件
rpm -qi nginx                          # 包信息
rpm -V nginx                           # 校验文件是否被改
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-xxx
```

### 10.2 Debian/Ubuntu（apt）

```bash
apt update                              # 更新软件源索引
apt upgrade -y                          # 升级已安装包
apt full-upgrade -y
apt install nginx -y
apt remove nginx                        # 卸载保留配置
apt purge nginx                         # 卸载并删配置
apt autoremove                          # 清理无用依赖
apt search nginx
apt show nginx
apt list --installed | grep nginx
apt-cache depends nginx
apt-cache policy nginx
dpkg -i package.deb
dpkg -l | grep nginx
dpkg -L nginx                           # 包内文件
dpkg -S /usr/sbin/nginx                 # 文件属于哪个包
dpkg -r nginx; dpkg -P nginx            # 卸载（保留/清除配置）
dpkg --configure -a                     # 修复中断的安装
```

坑：`apt install` 前先 `apt update`；锁冲突 `Could not get lock /var/lib/dpkg/lock` 检查是否有 apt 进程，或删 lock 前确认无进程；`rpm -ivh` 与 `-Uvh` 区别（已安装会冲突）；`yum` 在 RHEL8+ 是 dnf 兼容软链；离线环境用本地源/`createrepo`、`rpm --import` 等。

---

## 11. SSH 原理与配置

### 11.1 原理

SSH（Secure Shell）默认 TCP 22 端口。连接流程简述：
1. 服务端发送自己的公钥/主机密钥指纹，客户端确认并记录到 `~/.ssh/known_hosts`（首次连接提示 yes）。
2. 双方协商加密算法，通过 Diffie-Hellman 密钥交换生成会话密钥，后续通信对称加密；MAC/ AEAD 保证完整性。
3. 用户认证：
   - 密码认证：加密通道内传密码；
   - 公钥认证：客户端用自己的私钥对服务端给的 challenge 签名，服务端用 `authorized_keys` 中对应公钥验证；私钥不出本机。

免密登录：`ssh-keygen` 生成密钥对 → 公钥追加到目标机 `~/.ssh/authorized_keys` → 权限正确即可。

```bash
ssh-keygen -t ed25519 -C "ops@example.com"         # 推荐 ed25519；-t rsa -b 4096 兼容老系统
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_prod -N ''   # 指定文件名、空密码
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host
# 手动复制
cat ~/.ssh/id_ed25519.pub | ssh user@host 'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

权限要求：`~/.ssh` 700，`authorized_keys` 600，私钥 600；家目录不能被组/其他人写（否则 sshd 拒绝 `StrictModes`）。

### 11.2 客户端配置 ~/.ssh/config

```text
Host prod-web
    HostName 10.0.0.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_prod
    ServerAliveInterval 60
    ServerAliveCountMax 3
    StrictHostKeyChecking accept-new

Host 10.0.0.*
    User ops
    ProxyJump bastion
```

`ssh prod-web` 即可。`ProxyJump` 跳板机；`ssh -J user@bastion user@target`。

### 11.3 sshd_config 关键项（/etc/ssh/sshd_config）

```text
Port 22
ListenAddress 0.0.0.0
PermitRootLogin no                  # 禁止 root 直接密码登录；可 prohibit-password（仅密钥）
PasswordAuthentication no          # 禁用密码，强制密钥
PubkeyAuthentication yes
PermitEmptyPasswords no
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3
MaxSessions 10
LoginGraceTime 30
ClientAliveInterval 60             # 服务端每 60 秒探测客户端
ClientAliveCountMax 3              # 3 次无响应断开（防僵尸会话）
UseDNS no                          # 减少登录慢（不反向解析客户端 IP）
GSSAPIAuthentication no            # 减少登录慢
AllowUsers deploy ops@10.0.0.0/24
AllowGroups ops
DenyUsers baduser
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding yes
GatewayPorts no
Subsystem sftp /usr/lib/openssh/sftp-server
```

修改后：`sshd -t` 检查语法，再 `systemctl reload sshd`（RHEL 为 `sshd`，Debian 为 `ssh`）。**不要直接 restart 正在远程使用的连接前不留后路**，reload 一般不断现有连接，但先确认有另一个会话/控制台可登录。

### 11.4 scp / rsync / sftp

```bash
scp file user@host:/tmp/              # 上传
scp user@host:/var/log/app.log .      # 下载
scp -r dir user@host:/data/           # 递归
scp -P 2222 -i ~/.ssh/key file user@host:/tmp/   # 注意 -P 大写端口
sftp user@host                        # 交互式
```

```bash
rsync -avz --progress /data/app/ user@host:/backup/app/   # 增量同步，-a 归档，-v 详细，-z 压缩
rsync -avz --delete /src/ /dst/       # 让目标与源完全一致（危险，会删目标多余文件），路径末尾 / 很重要
rsync -avzn --delete /src/ /dst/      # --dry-run 演练
rsync -avz --exclude='*.log' --exclude='tmp/' /src/ /dst/
rsync -avz -e "ssh -p 2222 -i ~/.ssh/key" /src/ user@host:/dst/
rsync -avz --bwlimit=5000 /src/ /dst/ # 限制 5MB/s（单位 KB/s）
rsync -avz --inplace --append ...     # 大文件续传有风险，谨慎
```

`rsync` 优势：增量（只传差异）、断点续传（部分）、保留权限属主时间软链、可排除、可删除目标多余文件。**路径加 `/` 表示同步目录内容，不加表示同步目录本身**。生产删除前先用 `-n` dry-run 确认。`scp` 基于 SSH，简单但不是增量。

### 11.5 端口转发

```bash
# 本地转发 -L：本地端口 -> 通过 SSH 主机转发到远端可达目标
ssh -L 8080:127.0.0.1:80 user@host          # 外部访问本地 8080 = host 上的 80
ssh -L 5432:db.internal:5432 user@jump      # 访问 jump 内网的 db

# 远程转发 -R：远端端口 -> 转发回本地
ssh -R 9000:127.0.0.1:3000 user@public       # 在 public 的 9000 访问本地 3000

# 动态转发 -D：SOCKS5 代理
ssh -D 1080 user@host                       # 本地 1080 作为 SOCKS5 代理
# 也可以做 -NTf 后台、-N 不执行命令；-g 允许其他主机使用转发
ssh -NTf -D 1080 user@host
```

配置：`~/.ssh/config` 或 `sshd_config` 中 `AllowTcpForwarding`、`GatewayPorts`（远程转发绑 0.0.0.0）。

### 11.6 常见排错点

- `Connection refused`：sshd 未启动/端口错/被防火墙拒绝（RST）？`Connection timed out`：网络/防火墙 DROP。
- `Permission denied (publickey)`：密钥未加到 authorized_keys、权限太宽、指定了错误用户/密钥（`ssh -v` 看用了哪个 key）、sshd 禁用 pubkey。
- `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED`：目标重装或中间人，确认后用 `ssh-keygen -R host` 删除旧记录。
- 登录慢：`UseDNS yes` 导致反向 DNS 超时、GSSAPI 认证超时、DNS 解析慢、PAM 模块。修 `UseDNS no`、`GSSAPIAuthentication no`。
- 登录失败看：`journalctl -u sshd -n 50`、`/var/log/secure`、`/var/log/auth.log`。
- 安全：禁止 root 密码、改端口不是根本安全但能减日志、配合 fail2ban、密钥+passphrase、堡垒机审计。

---

## 12. 磁盘与挂载

### 12.1 查看

```bash
lsblk                       # 块设备树；lsblk -f 看文件系统/UUID/挂载
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID
df -h                       # 文件系统使用率；df -i 看 inode；df -T 看类型
df -h /data                 # 某挂载点
du -sh /var/log             # 目录总大小；du -h --max-depth=1 / | sort -h
du -sh /* 2>/dev/null | sort -h | tail
mount | column -t
findmnt /data
blkid                       # 设备 UUID/类型
fdisk -l                    # 磁盘分区表
parted -l
```

### 12.2 分区、格式化、挂载

```bash
fdisk /dev/sdb              # 交互：n 新建 p 主分区，w 保存；gdisk/parted 用于 GPT
partprobe /dev/sdb          # 通知内核重读分区表
mkfs.ext4 /dev/sdb1
mkfs.xfs /dev/sdb1          # XFS 不能缩容
mkfs.ext4 -L data /dev/sdb1
mount /dev/sdb1 /data       # 挂载
mount -t xfs -o defaults,noatime /dev/sdb1 /data
umount /data                # 卸载；busy 时 lsof +f -- /data 或 fuser -vm /data 查占用
mount -o remount,rw /        # 根分区只读时尝试重挂读写（只在特定情况）
```

`/etc/fstab` 格式：`设备 挂载点 文件系统 选项 dump fsck顺序`

```text
UUID=xxxx-xxxx /data ext4 defaults,noatime,nofail 0 2
/dev/sdb1 /data xfs defaults 0 0
10.0.0.10:/export /mnt/nfs nfs4 defaults,_netdev 0 0
```

- 推荐用 UUID（设备名可能变化）；`nofail` 防止磁盘缺失导致开机卡住；`_netdev` 表示网络就绪后再挂；`defaults` = rw,suid,dev,exec,auto,nouser,async。
- 修改 fstab 后先 `mount -a` 测试；出错会导致启动进 emergency 模式。
- 常见选项：`ro` 只读、`rw`、`noatime`（不更新访问时间，提升性能）、`nodev`、`nosuid`、`noexec`、`sync/async`、`nofail`、`x-systemd.automount`（NFS 自动挂载避免开机卡）。
- `umount: target is busy`：有进程占用，`lsof +D /data`、`fuser -vm /data`、`cd` 离开目录，或 `umount -l`（lazy，谨慎）。
- 扩容：LVM `lvextend -L +10G /dev/vg/lv && xfs_growfs /data`（XFS）或 `resize2fs`（ext4）；普通分区需先扩分区再扩文件系统。
- swap：`mkswap /dev/sdb2; swapon /dev/sdb2`；`/etc/fstab` 加 `UUID=... swap swap defaults 0 0`。

### 12.3 磁盘满排查

```bash
df -h
du -xh --max-depth=1 / | sort -h | tail
lsof +L1                    # 已删除但仍被进程占用的文件（空间未释放）
lsof | grep deleted
# 找到 PID 后重启服务或 > /proc/PID/fd/N 释放；注意别直接截断正在追加的重要日志
df -i                       # inode 是否满
find /var -xdev -type f -size +500M -exec ls -lh {} \;
```

`du` 与 `df` 不一致常见原因：已删除但被进程打开的文件、挂载覆盖（目录下隐藏文件）、稀疏文件、保留块（ext4 默认 5% root 预留）、NFS 延迟。

---

## 13. 环境变量与 PATH

```bash
echo $PATH
export NAME=value           # 当前 shell 及子进程生效
env | sort
printenv PATH
unset NAME
NAME=value cmd              # 仅对这条命令生效
```

- `PATH` 是冒号分隔的命令搜索目录，bash 从左到右找第一个可执行文件。顺序决定同名命令用哪个（如 `/usr/local/bin` 优先于 `/usr/bin`）。
- 配置文件加载顺序（bash 登录 shell / 交互 shell 有差异）：
  - `/etc/profile` → `/etc/profile.d/*.sh` → `~/.bash_profile`（或 `~/.bash_login`、`~/.profile`）
  - 交互非登录 shell：`~/.bashrc`
  - 退出登录 shell：`~/.bash_logout`
  - 所有用户 shell 级：`/etc/bashrc`（RHEL）
- 常见坑：`/etc/profile` 改了不生效，需要 `source /etc/profile` 或重新登录；sudo 默认 `env_reset` + `secure_path` 会重置 PATH；cron 环境变量很少，脚本中应使用绝对路径或显式 source；systemd 不读 `.bashrc`，需 `EnvironmentFile`/`Environment`。
- 持久修改 PATH：`export PATH=$PATH:/opt/bin` 写入 `~/.bashrc` 或 `/etc/profile.d/app.sh`，不要覆盖原有 `$PATH`。
- 其他常用变量：`HOME`、`USER`、`SHELL`、`LANG`（UTF-8 防中文乱码）、`TZ`、`HISTFILE`、`HISTSIZE`、`JAVA_HOME`、`LD_LIBRARY_PATH`（动态库搜索路径，谨慎）、`http_proxy/https_proxy/no_proxy`（注意大小写）。
- `LD_LIBRARY_PATH` 与 `ldconfig`、`/etc/ld.so.conf`：链接器查找动态库；`ldd binary` 查看依赖。

---

## 14. crontab 与 at

### 14.1 crontab

```bash
crontab -e                  # 编辑当前用户计划任务
crontab -l                  # 查看
crontab -r                  # 删除全部（危险）
crontab -u alice -l         # root 查看其他用户
cat /etc/crontab            # 系统级
ls /etc/cron.{hourly,daily,weekly,monthly}
ls /etc/cron.d/
```

crontab 格式：`分 时 日 月 周 命令`，5 个时间字段：

| 字段 | 范围 | 说明 |
| --- | --- | --- |
| 分 | 0-59 | |
| 时 | 0-23 | |
| 日 | 1-31 | |
| 月 | 1-12 | 或 jan..dec |
| 周 | 0-7 | 0 和 7 都是周日，或 sun..sat |

符号：`*` 任意、`,` 列表（1,3,5）、`-` 范围（1-5）、`/` 步长（*/10 每 10 分钟）。日和周是「或」关系：两者都指定时满足任一即执行。

```cron
# 每天 2:30 备份
30 2 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
# 每 5 分钟检查
*/5 * * * * /usr/local/bin/check.sh
# 工作日 9 点到 18 点每小时
0 9-18 * * 1-5 /opt/job.sh
# 每周日 3 点
0 3 * * 0 /opt/cleanup.sh
# 每月 1 号 0 点
0 0 1 * * /opt/monthly.sh
# 每 30 秒？crontab 最低分钟级，需 * * * * * 里 sleep 30 或 systemd timer
```

常用系统环境变量（在 crontab 顶部可设置）：
```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO="ops@example.com"      # 有输出时发邮件；MAILTO="" 不发
```

坑：cron 环境变量和 PATH 与登录 shell 不同，脚本里命令必须用绝对路径；`%` 在 crontab 命令中是特殊字符（换行），需转义 `\%`；命令输出一定要重定向，否则默认发邮件；脚本必须有执行权限且换行符 LF；修改时区/系统时间可能影响触发；`cron` 服务需运行 `systemctl status crond`（Debian 为 cron）；日志在 `/var/log/cron`（RHEL）或 `journalctl -u cron`/`syslog`。

### 14.2 at 一次性任务

```bash
at 23:00                    # 交互输入命令，Ctrl+D 结束
at now + 10 minutes
at -f script.sh 02:00 tomorrow
at -l                       # 等价 atq，列出任务
at -c 3                     # 查看任务内容
at -r 3                     # 删除；atrm 3
echo '/usr/bin/backup.sh' | at 03:00
```

`atd` 服务需运行；权限文件 `/etc/at.allow`、`/etc/at.deny`（allow 存在时只有其中用户可用）。

systemd timer 替代方案：`/etc/systemd/system/backup.timer` + `.service`，`OnCalendar=*-*-* 02:30:00`，`Persistent=true` 可补跑错过的任务，`systemctl list-timers` 查看。

---

## 15. 时间与时区

```bash
date                            # 当前时间
date +%Y-%m-%d_%H:%M:%S
date -s "2026-01-01 12:00:00"   # 修改时间
timedatectl                     # 查看时间、时区、NTP 状态
timedatectl list-timezones | grep Asia
timedatectl set-timezone Asia/Shanghai
timedatectl set-ntp true         # 开启 NTP 同步（chronyd/systemd-timesyncd）
timedatectl set-time "..."       # 手动设时间（需先关闭 NTP）
hwclock --show                  # 硬件时钟
hwclock --systohc               # 系统时间写入硬件时钟
tzselect
TZ=UTC date                     # 临时指定时区
ntpq -p                         # chrony 用 chronyc sources -v
chronyc tracking; chronyc sources -v
```

- 系统时间（内核时钟）与硬件/RTC 时间可能不同；Linux 常设 `/etc/adjtime` 第三行 `UTC` 表示硬件时钟为 UTC。
- NTP 端口 UDP 123；chrony 配置文件 `/etc/chrony.conf`；`ntpd` 较老。
- 时间不一致会导致日志时间错乱、TLS/认证失败、分布式集群异常、cron 调度异常。
- 容器/虚拟机需确认宿主机时间同步；容器内通常共享宿主机内核时钟。

---

## 16. 日志位置与日志系统

### 16.1 常见日志

| 日志 | 内容 |
| --- | --- |
| `/var/log/messages` | RHEL 系统常规日志（syslog 汇总） |
| `/var/log/syslog` | Debian/Ubuntu 系统日志 |
| `/var/log/secure` | RHEL 认证/SSH/sudo 日志 |
| `/var/log/auth.log` | Debian 认证日志 |
| `/var/log/cron` | RHEL 计划任务 |
| `/var/log/dmesg` | 内核启动日志（`dmesg` 命令看内核环形缓冲） |
| `/var/log/boot.log` | 启动服务日志 |
| `/var/log/yum.log` / `dnf.log` | 包管理历史 |
| `/var/log/nginx/` | nginx access.log/error.log |
| `/var/log/messages` | 系统级 |
| `/var/log/wtmp` | 登录成功记录（`last` 读取，二进制） |
| `/var/log/btmp` | 登录失败记录（`lastb`） |
| `/var/log/lastlog` | 每个用户最后登录（`lastlog`） |
| `/var/log/audit/audit.log` | auditd 审计日志 |

### 16.2 rsyslog 与 journald 关系

- **journald**：systemd 日志组件，收集内核和服务的 stdout/stderr、syslog，二进制存储，`journalctl` 查看；配置 `/etc/systemd/journald.conf`。
- **rsyslog**：传统 syslog 守护进程，提供规则路由到文件/远程服务器；配置 `/etc/rsyslog.conf` 和 `/etc/rsyslog.d/*.conf`。
- 关系：journald 可以把消息转发给 rsyslog（`ForwardToSyslog=yes`），由 rsyslog 按规则写 `/var/log/messages`、`secure` 等；也可以只用 journald 或只用 rsyslog。RHEL7+ 默认两者并存。
- syslog 设施/级别：facility（kern、user、mail、daemon、auth、local0-7）与 severity（emerg 0、alert 1、crit 2、err 3、warning 4、notice 5、info 6、debug 7）。示例规则：
  ```text
  authpriv.*      /var/log/secure
  mail.*          /var/log/maillog
  *.info;mail.none;authpriv.none;cron.none   /var/log/messages
  local0.*        /var/log/myapp.log
  *.* @@10.0.0.20:514      # 远程 TCP 转发（@ 为 UDP，@@ 为 TCP）
  ```
- 日志轮转：logrotate，配置 `/etc/logrotate.conf` 和 `/etc/logrotate.d/*`，按大小/时间切割、压缩、保留份数、`postrotate` 通知服务重开日志。`logrotate -d /etc/logrotate.d/nginx` 调试，`-f` 强制执行。
- 日志暴涨处理：先 `du`/`tail` 定位来源；必要时截断 `> app.log`（会丢历史）；配置 logrotate；检查应用错误循环刷日志。

---

## 17. 网络配置命令（ip/ss 简表）

> 网络协议、TCP/IP 细节见 HTTP/网络专题文件，这里只列运维常用配置与观测命令。

```bash
ip addr show                 # 查看 IP；简写 ip a
ip -br addr                  # 简洁
ip link show                 # 网卡链路状态
ip route show                # 路由表；ip r
ip route get 8.8.8.8         # 到目标走哪条路由
ip neigh                     # ARP 表
ip addr add 192.168.1.10/24 dev eth0
ip addr del 192.168.1.10/24 dev eth0
ip link set eth0 up/down
ip link set eth0 mtu 9000
ip route add default via 192.168.1.1
ip route add 10.0.0.0/8 via 192.168.1.254
ip route del 10.0.0.0/8
ip -s link                   # 网卡收发统计、错误丢包

ss -tulnp                    # 监听端口（TCP/UDP）和进程
ss -antp                     # 所有 TCP 连接
ss -s                        # 汇总统计
ss -tn state established
ss -tn 'state time-wait' | wc -l
ss -tnp dst 10.0.0.5:3306
ss -lntp | grep 8080
netstat -tulnp               # 老命令，可能未安装（iproute2 替代）
cat /etc/resolv.conf         # DNS 配置
cat /etc/hosts               # 本地解析
cat /etc/hostname; hostnamectl set-hostname web01
nmtui / nmcli connection show     # NetworkManager
ping -c 4 8.8.8.8
traceroute / tracepath
dig @8.8.8.8 example.com +short
```

网卡配置：RHEL 传统 `/etc/sysconfig/network-scripts/ifcfg-eth0`，新版本 NetworkManager 用 `nmcli`/keyfile `/etc/NetworkManager/system-connections/`；Debian `/etc/network/interfaces` 或 netplan（Ubuntu `/etc/netplan/*.yaml`）。配置后 `nmcli con reload && nmcli con up eth0` 或 `systemctl restartNetworkManager`。

---

## 18. 高频面试题与答案

### Q1：Linux 文件权限 755、644 分别是什么？目录为什么需要 x 权限？
755：属主 rwx（读、写、执行/进入）、属组 r-x、其他人 r-x。644：属主 rw-、属组 r--、其他 r--。目录的 x 表示可以进入目录并可访问其中已知文件名（stat/打开文件），没有 x 无法进入目录；r 仅能读取目录项列表。删除文件看父目录写权限，文件本身权限不控制删除。

### Q2：软链接与硬链接的区别？
硬链接与源共享同一 inode，删除源文件不影响硬链接，不能跨文件系统，不能链接目录；软链接是独立文件保存路径，源删除后悬空，可跨文件系统、可链接目录。`ls -li` 看 inode 是否相同，`ls -l` 软链接会显示 `->`。

### Q3：`kill -9` 和 `kill -15` 区别？为什么 -9 杀不掉进程？
-15 发 SIGTERM，进程可捕获并优雅退出/保存；-9 发 SIGKILL，强制立即终止，不可捕获。杀不掉可能处于 D（不可中断睡眠）等内核 IO 完成、僵尸进程（已退出待父进程回收，不再接收信号）、权限不足或 PID 已变。D 状态需排查 IO/内核问题，僵尸需处理父进程。

### Q4：`ps aux` 中 D、Z、S、R 状态代表什么？
R 运行/可运行；S 可中断睡眠（等待事件，可被信号唤醒）；D 不可中断睡眠（等待宿主要求的 IO/内核锁，不响应信号，常伴随高 iowait）；Z 僵尸（已结束但父进程未 wait，几乎不占资源但占 PID）；T 停止/被跟踪；I 空闲内核线程。

### Q5：磁盘满了怎么排查？删了文件 `df` 还是满怎么办？
先 `df -h` 看哪个挂载点、`df -i` 看 inode 是否耗尽；`du -xh --max-depth=1 /` 逐层找大目录；`find / -xdev -size +500M`；`lsof +L1` 或 `lsof | grep deleted` 查已删除但被进程打开的文件；找到后重启服务或清空 proc 文件描述符（`> /proc/PID/fd/N`）释放。inode 满通常是大量小文件（如 session/cache/邮件），用 `find /path -xdev -type f | wc -l` 和 `du --inodes` 定位。还要检查 `/var/log`、日志未轮转、挂载覆盖、根目录预留块。

### Q6：`umask 022` 下创建文件与目录的默认权限？
文件默认基权限 666，目录 777；与 umask 取反后按位与。022 → 文件 644、目录 755。umask 是「屏蔽掉的权限」。

### Q7：SUID、SGID、Sticky 的作用与例子？
SUID：执行文件时以文件属主身份运行，例 `/usr/bin/passwd`（普通用户可改 shadow）；SGID：执行时以属组身份，或目录中新建文件继承目录的组（团队共享目录用 `chmod g+s`）；Sticky：目录中文件只能由属主/目录属主/root 删除，例 `/tmp` 的 `t` 位。数字分别 4、2、1。

### Q8：`ps`、`top`、`htop` 区别？`top` 中 load average、wa、si、us、sy 是什么？
`ps` 静态快照，`top`/`htop` 实时刷新（htop 更友好、可鼠标、树状）。load average 是 1/5/15 分钟平均可运行+不可中断任务数（含 R 和 D），并非纯 CPU 使用率；us 用户态 CPU，sy 内核态，wa 等待 IO，si 软中断，hi 硬中断，id 空闲，st 被偷时间（虚拟化）。

### Q9：systemd 中 `enable` 和 `start` 区别？`daemon-reload` 什么时候用？
`start` 立即启动服务；`enable` 设置开机自启（创建 wants 软链）。只 `enable` 不启动，只 `start` 不持久。修改 unit 文件后必须 `systemctl daemon-reload`，再 restart；仅 restart 不会加载新 unit 定义。

### Q10：如何查看某服务日志并实时跟踪？服务启动失败怎么排查？
`journalctl -u xxx -f`、`journalctl -u xxx -b --no-pager`、`systemctl status xxx -l`；`journalctl -xe`；传统日志 `/var/log/messages`、`/var/log/secure`、应用日志。排查：`systemctl status` 看退出码和错误摘要；`journalctl -u` 看完整输出；`systemctl cat` 核对 ExecStart、用户、工作目录权限、环境变量；手动用相同用户执行 ExecStart 命令验证；检查端口占用、依赖服务、SELinux/AppArmor、磁盘空间、配置文件语法；`systemd-analyze verify unit` 检查 unit 语义。

### Q11：SSH 免密登录怎么配置？为什么配了还让输密码？
`ssh-keygen` 生成密钥对；`ssh-copy-id` 或把公钥写入目标 `~/.ssh/authorized_keys`；确保 `~/.ssh` 700、authorized_keys 600、家目录权限不要对组/其他可写；`sshd_config` 中 `PubkeyAuthentication yes`，不能禁用 `authorized_keys`；`ssh -v` 看客户端尝试了哪个 key；检查是否用了错误用户、该用户被 `AllowUsers` 限制、SELinux 上下文、sshd 未 reload。私钥权限 600 且没有 group/other 权限。

### Q12：SSH 登录慢可能是什么原因？
常见 `UseDNS yes` 导致服务端反查客户端 DNS 超时，`GSSAPIAuthentication yes` 导致 GSSAPI 认证超时；还有 DNS 服务器不可达、PAM 模块（如 pam_systemd 等）超时、`LoginGraceTime`、客户端网络问题。解决：`sshd_config` 设 `UseDNS no`、`GSSAPIAuthentication no`，重载 sshd；`ssh -v` 看卡在哪一步。

### Q13：如何让程序后台运行且退出终端不挂？nohup 和 systemd 怎么选？
`nohup cmd > out.log 2>&1 &`（nohup 忽略 SIGHUP，输出重定向），`disown`、`setsid`，或用 `screen`/`tmux` 会话。长期生产服务应写 systemd unit（自动重启、日志进 journal、依赖管理、开机自启），nohup 适合临时任务。注意后台程序标准输入要重定向（`< /dev/null`）。

### Q14：crontab 不执行怎么排查？
看 cron 服务状态（`systemctl status crond/cron`）；日志 `/var/log/cron`、`journalctl -u cron`；检查语法（5 个时间字段、`%` 转义）；命令用绝对路径（cron PATH 与交互不同）；脚本可执行权限和 LF 换行；输出重定向查看错误；检查 `/etc/cron.allow`/`deny`、用户权限、SELinux/AppArmor；确认脚本手动执行是否正常；`MAILTO` 邮件没配置导致看不到输出。测试可临时设每分钟运行。

### Q15：`df` 和 `du` 结果不一致的原因？
已删除但被进程打开的文件（`lsof +L1`，重启进程释放）；挂载点覆盖（挂载到有文件的目录，原文件被隐藏）；稀疏文件（`du` 按实际块，`ls` 按表观大小）；ext 保留块（5% 保留给 root，df 可见 Used 与 Avail 差异）；NFS 服务器端延迟或客户端缓存；`du` 未跨文件系统（加 `-x`）误统计挂载的其他文件系统。

### Q16：如何查找大文件、按时间清理日志？
```bash
find /var/log -xdev -type f -size +100M -exec ls -lh {} \;
find /var/log -type f -name '*.log' -mtime +7 -delete
du -ah /var/log | sort -rh | head -20
```
生产删除前确认日志是否被进程打开（建议用 logrotate 通知重开日志，直接 rm 会像「删文件空间未释放」）。

### Q17：rsync 与 scp 区别？rsync 末尾斜杠含义？
rsync 增量传输、压缩、保留属性、可排除、可删除镜像、支持断点续传，适合大目录/重复同步；scp 是完整复制（基于 SSH），简单但不增量。`rsync -a src/ dst/` 同步 src 的内容到 dst；`rsync -a src dst/` 同步 src 目录本身到 dst/src。`--delete` 会删除目标多余文件，需先 `-n` dry-run。

### Q18：ip 与 ifconfig、ss 与 netstat 的关系？
`ifconfig`/`netstat` 属于 net-tools，较老且可能与新内核特性支持不完整；`ip`/`ss` 属于 iproute2，现代默认工具。`ss -tulnp` 看监听端口与进程，`ip -br a` 看地址，`ip r` 看路由。

### Q19：如何查看端口被哪个进程占用？
`ss -lntp | grep :8080` 或 `ss -ltnp 'sport = :8080'`；`lsof -i :8080`；`fuser 8080/tcp`；`netstat -tulnp | grep 8080`。若没有权限看不全 PID，用 root/sudo。

### Q20：压缩 tar.gz 与 zip 的区别？
tar 是打包工具，本身不压缩，配合 gzip/bzip2/xz（`.tar.gz` 等）是归档+压缩；zip 既归档又压缩，跨平台好。tar 保留 Linux 权限/属主/软链更好，运维备份常用 tar/zstd；zip 在 Windows 交流方便。解压前用 `tar -t`/`unzip -l` 检查。
