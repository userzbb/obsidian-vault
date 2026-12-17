# 05 Shell 脚本

> 面试定位：运维工程师校招。Shell 是运维自动化第一工具，面试通常考「读脚本说结果」「找 bug」「手写巡检/备份/批量脚本」。本文覆盖语法、文本处理三剑客、进程控制、工程化写法与高频手写题。

## 1. 环境与基础

### 1.1 指定解释器与执行方式

```bash
#!/bin/bash                 # Shebang，必须第一行；生产更推荐 #!/usr/bin/env bash（可移植但受 PATH 影响）
#!/usr/bin/env bash
set -euo pipefail           # 脚本开头三件套，见 6 节
```

执行方式：

| 方式 | 特点 |
|---|---|
| `bash script.sh` | 子进程执行，不需要执行权限，不需要 shebang |
| `./script.sh` | 需 `chmod +x`，用 shebang 指定解释器，子进程执行 |
| `source script.sh` / `. script.sh` | 在当前 shell 执行，修改环境变量/函数会保留，可用于加载配置 |
| `bash -x script.sh` | 调试打印每行执行（`set -x` 等效） |

查看 shell：`echo $0`、`echo $SHELL`；bash 版本 `bash --version`；`sh` 在 Ubuntu 是 dash，语法更严格，脚本统一写 bash。

### 1.2 变量

- 定义：`name=value`（**等号两边不能有空格**）；默认都是字符串，不需要声明类型。
- 引用：`$name` 或 `${name}`（推荐加花括号，避免与后续字符粘连）。
- 只读：`readonly name=value`；删除：`unset name`。
- 环境变量：`export NAME=value`，子进程可见；`export -p` 查看。
- 特殊变量：

| 变量 | 含义 |
|---|---|
| `$0` | 脚本名 |
| `$1`…`$9`、`${10}` | 位置参数（`${10}` 必须加括号） |
| `$#` | 参数个数 |
| `$@` | 所有参数，作为独立字符串（`"$@"` 推荐） |
| `$*` | 所有参数，合并为一个字符串（`"$*"` 用 IFS 首字符连接） |
| `$?` | 上一条命令退出码（0 成功，非 0 失败） |
| `$$` | 当前 shell PID |
| `$!` | 最近一个后台进程 PID |
| `$-` | 当前 shell 选项 |
| `$LINENO` | 当前行号 |

- 参数处理：`shift`（左移位置参数）、`${1:-default}`（为空或未设置用默认）、`${1:=default}`（同时赋值）、`${1:?msg}`（报错退出）、`${var#pattern}`（去最短前缀）、`${var##pattern}`（去最长前缀）、`${var%pattern}`（去最短后缀）、`${var%%pattern}`（去最长后缀）、`${var/old/new}`（替换第一个）、`${var//old/new}`（替换全部）、`${#var}`（长度）、`${var:offset:length}`（截取）、`${var^^}`/`${var,,}`（大小写，bash4+）。
- 示例：

```bash
name="world"
echo "hello ${name}!"
file="/var/log/nginx/access.log"
echo "${file##*/}"      # access.log
echo "${file%/*}"       # /var/log/nginx
echo "${file##*.}"      # log
log="a b a"; echo "${log//a/x}"   # x b x
echo "${#name}"         # 5
```

### 1.3 引号

| 引号 | 行为 |
|---|---|
| `'...'` | 单引号：完全字面量，不解析变量、命令、转义 |
| `"..."` | 双引号：解析变量、命令替换、反斜杠转义（`\$ \` \" \\`），保留空格 |
| `` `cmd` `` | 反引号：命令替换（旧写法，不推荐嵌套） |
| `$(cmd)` | 命令替换（推荐，可嵌套） |
| `$((...))` | 算术展开 |
| `$'...'` | ANSI-C 引用，支持 `\n \t \xHH` |

规则：**变量一律加双引号** `"$var"`，否则含空格或通配符时会被拆词或展开；`"$@"` 用双引号表示每个参数独立。

### 1.4 数组

```bash
arr=(one two "three four")        # 定义（空格分隔）
arr[3]=five                       # 追加/赋值
echo "${arr[0]}"                  # one
echo "${arr[@]}"                  # 所有元素
echo "${arr[@]:1:2}"              # 切片：从索引1取2个
echo "${#arr[@]}"                 # 元素个数
echo "${!arr[@]}"                 # 所有索引
for x in "${arr[@]}"; do echo "$x"; done
arr+=(six seven)                  # 追加
unset 'arr[1]'                    # 删除元素（索引不连续）
# 关联数组（bash4+）
declare -A map
map[host]=192.168.1.10
map[port]=22
for k in "${!map[@]}"; do echo "$k=${map[$k]}"; done
```

⚠️ `"${arr[@]}"` 加双引号才保留元素内空格；`${arr[*]}` 合并为一个字符串。关联数组 key 为空时用 `${map[$k]-}` 防 `set -u` 报错。

### 1.5 条件判断

**`test` / `[ ]`（POSIX 常用）与 `[[ ]]`（bash 增强，推荐）：**

```bash
if [[ -f /etc/passwd && -r /etc/passwd ]]; then echo ok; fi
if [[ "$a" == "x" || "$a" =~ ^[0-9]+$ ]]; then echo yes; fi
```

- `[[ ]]` 内变量不需要加引号也不会拆词（但仍建议加），支持 `&&`/`||`、`=~` 正则、字符串通配 `==`（右侧通配符生效）和 `<` `>` 字典序。`[ ]` 是命令，必须转义 `\&&` 或用 `-a`/`-o`，且空变量不引号会报错。`(( ))` 用于算术条件。
- 文件测试：`-e` 存在、`-f` 普通文件、`-d` 目录、`-L`/`-h` 符号链接、`-s` 非空、`-r/-w/-x` 可读/写/执行、`-p` 管道、`-S` socket、`-b/-c` 块/字符设备、`-nt`/`-ot` 更新/更旧。
- 字符串：`-z` 为空、`-n` 非空、`==`/`=` 相等、`!=` 不等、`<` `>` 字典序（`[[ ]]`）。
- 数值（不要用 `=` 比较数字字符串）：`-eq`、`-ne`、`-gt`、`-ge`、`-lt`、`-le`。
- 逻辑：`!`、`&&`、`||`（`[[ ]]` 内可用）；`-a`/`-o` 在 `[ ]` 中可用但易错。

```bash
if [[ "$1" =~ ^[0-9]+$ && "$1" -gt 0 ]]; then echo "正整数"; fi
```

### 1.6 循环

```bash
# for 列表
for i in 1 2 3; do echo "$i"; done
for ((i=0; i<5; i++)); do echo "$i"; done
for f in /var/log/*.log; do [[ -e "$f" ]] || continue; echo "$f"; done
# 遍历命令输出（注意：按空白拆分，路径含空格会出错）
while IFS= read -r line; do echo "$line"; done < file.txt
# 管道产生子 shell 陷阱
cat file.txt | while read -r line; do count=$((count+1)); done
echo "$count"      # 0 或空！管道右侧在子 shell 中执行
# 正确写法：进程替换 或 重定向
while read -r line; do count=$((count+1)); done < file.txt
# 按行读取并保留首尾空白 / 处理最后一行无换行
while IFS= read -r line || [[ -n "$line" ]]; do echo "$line"; done < file.txt

while true; do ...; break; done
until [ "$done" = yes ]; do ...; done
for h in host1 host2; do ping -c1 -W1 "$h" & done; wait   # 并发
```

`continue`、`break`、`break 2`（跳出两层）。

### 1.7 函数与 case

```bash
log() {
    local level="$1"; shift
    echo "$(date '+%F %T') [$level] $*"
}
log INFO "start"
```

- 函数内变量默认全局，**用 `local` 声明局部变量**；`return N` 返回状态码（0-255），返回值放 `echo` 再用 `$(func)` 捕获；`$@`/`$#` 在函数内是函数参数。
- `function name {}` 与 `name() {}`，推荐后者。

```bash
case "$1" in
    start|restart) systemctl restart nginx ;;
    stop)          systemctl stop nginx ;;
    status)        systemctl status nginx --no-pager ;;
    *)             echo "Usage: $0 {start|stop|status}"; exit 1 ;;
esac
```

`case` 支持通配符 `*`、`?`、`[a-z]`；`;;` 结束，`;&` 表示继续匹配下一个，`;;&` 继续测试后续模式。

### 1.8 算术与退出码

```bash
a=10; b=3
echo $((a + b)) $((a - b)) $((a * b)) $((a / b)) $((a % b)) $((a ** 2))
echo $(( (a + b) * 2 ))
((count++)) || true           # 注意：((count++)) 当 count=0 时返回 1，配合 set -e 会退出
let "a+=1"
# 浮点：bash 不支持，用 bc / awk / python
echo "scale=2; 10/3" | bc -l
awk 'BEGIN{printf "%.2f\n", 10/3}'
```

退出码：0 成功，1 一般错误，2 用法错误/内建命令误用，126 不可执行，127 命令找不到，128+N 被信号 N 终止（130 = Ctrl-C SIGINT 2+128，137 = kill -9，143 = SIGTERM）。`exit N` 退出脚本；`|| exit 1` 常用于失败退出；管道退出码默认取最后一个命令，`set -o pipefail` 取最右非零。

## 2. 管道与重定向

### 2.1 文件描述符与重定向

Linux 三个标准 fd：0 stdin、1 stdout、2 stderr。

| 写法 | 含义 |
|---|---|
| `cmd > file` | 覆盖 stdout（文件不存在则创建） |
| `cmd >> file` | 追加 stdout |
| `cmd 2> err.log` | stderr 到文件 |
| `cmd > out.log 2>&1` | stdout+stderr 到 out.log（**顺序重要**：先重定向 stdout，再让 stderr 指向 stdout 当前目标） |
| `cmd &> all.log` | bash 简写，stdout+stderr 都到文件（等价 `>all.log 2>&1`） |
| `cmd > /dev/null 2>&1` | 丢弃所有输出 |
| `cmd 2>/dev/null` | 只丢 stderr |
| `cmd < file` | stdin 从文件读 |
| `cmd <<EOF` | here-doc：多行输入 |
| `cmd <<'EOF'` | 引号阻止变量/命令展开（写配置常用） |
| `cmd <<< "string"` | here-string |
| `exec > >(tee -a log) 2>&1` | 将脚本全局输出同时写屏幕和文件（bash4+，进程替换） |
| `cmd > file 2>file` | ⚠️ 两个 fd 竞争写同一文件会覆盖错乱，用 `>file 2>&1` 或 `&>` |
| `a | b` | 管道：a 的 stdout 作为 b 的 stdin；默认只连 stdout，stderr 仍在屏幕 |
| `a 2>&1 | b` | stderr 也进管道 |
| `cmd | tee file` | 同时输出到屏幕并写文件；`tee -a` 追加 |
| `exec 3> /tmp/f` | 打开 fd 3 用于脚本内多路输出（`echo x >&3`） |
| `nohup cmd >/dev/null 2>&1 &` | 后台运行并免疫 HUP |
| `cmd > >(tee log) 2> >(tee err.log >&2)` | 进程替换分流 |

Here-doc 示例：

```bash
cat <<EOF > /etc/nginx/conf.d/app.conf
server {
    listen 80;
    server_name ${DOMAIN};
    location / { proxy_pass http://${UPSTREAM}; }
}
EOF

# 需要字面量 $（如 nginx 变量）时用引号包 EOF
cat <<'EOF' >> /etc/profile
export PATH=$PATH:/usr/local/bin
EOF
```

⚠️ 常见坑：`cmd 2>&1 > file` 错误——stderr 仍到屏幕，因为先复制了 stdout（当时是终端）再改 stdout。用 `> file 2>&1`。

⚠️ `cat file | grep x` 属于无用 cat（UUOC），直接 `grep x file`；但需要并行处理大文件流或 `sort | uniq` 等仍合理。

### 2.2 通配符与正则

- **Shell 通配符（glob，路径名展开）**：`*` 任意长度、`?` 一个字符、`[abc]`、`[a-z]`、`[!a-z]`/`[^a-z]`、`{a,b,c}` 花括号展开（不依赖文件存在）、`{1..10}`、`**`（需 `shopt -s globstar` 递归）。注意未匹配时默认保留原样（bash `nullglob` 关闭），遍历文件时 `[[ -e "$f" ]] || continue` 或 `shopt -s nullglob`。
- **引号保护**：`"*.log"` 不展开，传给命令由命令自己处理；`rm -f *.log` 会展开。
- **正则**：`grep -E`、`sed -E`、`awk`、`[[ =~ ]]` 使用。基础元字符：`^ $ . * + ? [] () | {n,m}`、`\d \w \s`（grep -P 才支持 `\d`，ERE 用 `[0-9]`）。⚠️ `grep` 默认 BRE，`+ ? | ()` 需要转义；用 `-E` 开启 ERE 更直观；`grep -F` 固定字符串最快。
- 区分：glob 是 shell 在命令执行前展开、只用于文件名匹配；正则是文本工具内部匹配、语法更丰富。

## 3. 文本三剑客

### 3.1 grep

```bash
grep "error" app.log
grep -i "error" app.log              # 忽略大小写
grep -n "error" app.log              # 行号
grep -c "error" app.log              # 计数（匹配行数）
grep -v "DEBUG" app.log              # 反选
grep -w "root" /etc/passwd           # 全词匹配
grep -r "timeout" /etc/nginx/        # 递归目录
grep -l "error" *.log                # 只列文件名
grep -L "error" *.log                # 列出无匹配文件
grep -E "error|warn|fatal" app.log   # 扩展正则
grep -A 3 -B 1 "Exception" app.log   # 匹配后3行/前1行
grep -C 2 "Exception" app.log        # 前后各2行
grep -o "ip=[0-9.]+" app.log         # 只输出匹配部分
grep -m 5 "error" app.log            # 最多匹配5行
grep --color=auto -H "x" file        # 高亮/显示文件名
grep -P '(?<=user=)\w+' app.log      # PCRE 后行断言（需要 -P）
grep -f patterns.txt file            # 从文件读模式
grep -q "ok" file && echo yes        # 静默，仅用退出码
```

### 3.2 sed

```bash
sed -n '1,5p' file                   # 打印1-5行（-n 取消默认输出）
sed -n '/error/p' file               # 打印匹配行
sed -n '$p' file                     # 最后一行
sed 's/old/new/' file                # 每行第一个替换
sed 's/old/new/g' file               # 每行全部替换
sed -i 's/old/new/g' file            # 直接改文件（GNU）
sed -i.bak 's/old/new/g' file        # 备份后修改
sed -i '2,4d' file                   # 删除2-4行
sed -i '/^#/d;/^$/d' file            # 删除注释行和空行
sed -n '/start/,/end/p' file         # 打印区间
sed '/pattern/a\new line' file       # 匹配行后追加（a）；i\ 前插；c\ 替换整行
sed 's/^[[:space:]]*//; s/[[:space:]]*$//' file   # 去首尾空白
sed 's/\([0-9]\{4\}\)-\([0-9]\{2\}\)-\([0-9]\{2\}\)/\1\/\2\/\3/' file  # 分组（BRE）
sed -E 's/([0-9]+)\.([0-9]+)/\1_\2/g' file       # ERE 分组
sed 's/foo/bar/2' file               # 替换每行第2个
sed '1i\#!/bin/bash' file            # 首行插入
sed -n '10,20{/error/p}' file        # 区间内筛选
sed 'N;N;s/\n/ /g' file              # 合并三行
```

常用参数：`-n` 安静、`-i` 原地修改、`-e` 多脚本、`-E`/`-r` 扩展正则、`-f scriptfile`。`-i` 在 macOS 需 `sed -i ''`。

### 3.3 awk

awk 按行处理，`pattern { action }`，内置变量：`$0` 整行、`$1..$n` 字段、`NF` 字段数、`NR` 行号、`FNR` 当前文件行号、`FS` 字段分隔符（默认空白）、`OFS` 输出分隔符、`RS`/`ORS` 记录分隔符、`FILENAME`。

```bash
awk '{print $1, $3}' file                    # 打印第1、3列
awk -F: '{print $1, $7}' /etc/passwd         # 指定分隔符冒号
awk -F',' -v OFS=',' '{print $1, $2}' file   # 输入逗号，输出逗号
awk 'NR>1 {print}' file                      # 跳过表头
awk 'NR>=10 && NR<=20' file                  # 行范围
awk '/error/ {count++} END {print count}' app.log   # 统计匹配行数
awk '{sum+=$1} END {print "avg:", sum/NR}' nums
awk '{if ($3 > 100) print $1, $3}' file
awk -F: '{a[$1]=$3} END {for (u in a) print u, a[u]}' /etc/passwd   # 数组
awk -F: '{cnt[$7]++} END {for (s in cnt) print cnt[s], s}' /etc/passwd | sort -rn  # 按 shell 计数
awk '{ip[$1]++} END {for (i in ip) print ip[i], i}' access.log | sort -rn | head -10  # Top IP
awk 'BEGIN{FS=" "} {print $NF}' file         # 最后一列
awk '{print length($0)}' file                # 行长度
awk 'NF==0 {blank++} END {print blank+0}' file
awk -F'[: ]+' '{print $1}' file              # 多分隔符（正则）
awk '/START/{flag=1} flag{print} /END/{flag=0}' file  # 区间提取
awk 'BEGIN{printf "%-10s %-10s\n", "NAME", "SIZE"} {printf "%-10s %-10d\n", $1, $2}' file
awk -v limit=100 '$5+0 > limit {print $0}' file     # 传参
date '+%F %T' | awk '{print $1}'            # 常用
```

典型组合：按时间窗口筛选日志 `awk '$4 >= "[10/Oct/2024:10:00:00" && $4 <= "[10/Oct/2024:11:00:00"' access.log`；计算某列和/均值/最大值；去重统计。

### 3.4 其他文本工具组合

```bash
cut -d: -f1,7 /etc/passwd            # 按分隔符取列（不支持多字符分隔符、不处理连续分隔符）
cut -c1-8 file                       # 按字符位置
sort file                            # 字典序
sort -n file                         # 数值
sort -rn file                        # 数值倒序
sort -k2,2 -t: -n /etc/passwd        # 按第2列数值排序，冒号分隔
sort -u file                         # 排序去重
sort -h file                         # 人类可读大小（1K 2M 排序）
uniq -c                              # 统计相邻重复行（**必须先 sort**）
uniq -d                              # 只输出重复行
tr 'a-z' 'A-Z' < file                # 字符转换
tr -d '\r' < file                    # 删除 Windows 回车
tr -s ' ' < file                     # 压缩连续空格
tr '\n' ' ' < file                   # 换行转空格
wc -l / -w / -c / -m file            # 行/词/字节/字符
xargs -n 1 cmd                       # 每次传1个参数
find /tmp -name "*.log" -mtime +7 -print0 | xargs -0 rm -f   # -0 处理含空格文件名
find . -name "*.sh" -exec chmod +x {} +                      # -exec ... + 批量（比 \; 快）
grep -rl "old" dir | xargs sed -i 's/old/new/g'
paste -d, a.txt b.txt                # 按行合并两文件
comm -12 <(sort a) <(sort b)         # 交集；-23 仅a，-13 仅b（需排序）
diff -u a b; diff -r dir1 dir2
join -t, -1 1 -2 1 a.csv b.csv       # 类 SQL join（需排序）
rev, tac, nl, column -t, expand, fmt, fold, split -l 1000 big.log part_ , head -n, tail -n
```

### 3.5 find 详解

```bash
find /var/log -type f -name "*.log" -size +100M
find / -xdev -type f -mtime +30          # xdev 不跨文件系统
find /data -type f -mmin -60             # 60分钟内修改
find /tmp -type f -atime +7 -delete
find . -type d -name ".git" -prune -o -type f -name "*.py" -print   # 排除目录
find /app -name "*.log" -exec gzip {} \;
find /app -name "*.tmp" -print0 | xargs -0 -r rm -f
find / -perm -4000 -type f 2>/dev/null    # 查 SUID 文件（安全巡检）
find / -nouser -o -nogroup                # 孤立文件
find . -maxdepth 2 -type f -printf "%s %p\n" | sort -rn | head   # 按大小
find /etc -type f -name "*.conf" -newer /tmp/stamp
```

参数：`-type f/d/l`、`-name/-iname`、`-path`、`-size +10M/-10k`、`-mtime/-mmin/-atime/-ctime`、`-user/-group/-perm`、`-maxdepth/-mindepth`、`-prune`、`-delete`、`-exec`、`-print0`。⚠️ `-delete` 自带 -depth，与 `-prune` 冲突需注意；删除前先 `-print` 确认。

## 4. 进程与作业控制

```bash
cmd &                       # 后台运行，输出仍到终端
jobs -l                     # 查看当前 shell 作业
fg %1; bg %1                # 调到前台/后台
kill %1                     # 按作业号
kill -9 PID / kill -15 PID  # 信号：15 TERM 优雅，9 KILL 强杀，1 HUP 重载，2 INT，3 QUIT，18 CONT，19 STOP
kill -USR1 PID              # 自定义信号（Nginx 日志切割、dd 进度）
pkill -f "python app.py"    # 按命令行匹配杀进程（慎用 -f）
pgrep -af nginx
pkill -u test               # 杀某用户进程
nohup cmd >/tmp/out.log 2>&1 &      # 忽略 SIGHUP
setsid cmd &                # 新会话，脱离终端
disown -h %1                # 脱离作业表
# 让后台进程在退出 shell 后继续：nohup/setsid/systemd-run 或 screen/tmux
screen -S work; screen -r work; tmux new -s work; tmux attach -t work
# 查看进程
ps -ef | grep nginx
ps aux --sort=-%mem | head
ps -eo pid,ppid,user,%cpu,%mem,etime,cmd --sort=-%cpu | head
top -p PID; htop; pidstat -p PID 1
# 等待孩子
wait; wait $!
# 信号捕获
trap 'echo cleanup; rm -f "$tmp"' EXIT INT TERM
```

后台并发执行 + 等待：

```bash
pids=()
for host in host1 host2 host3; do
    check_host "$host" &
    pids+=($!)
done
for p in "${pids[@]}"; do wait "$p"; done
```

## 5. 工程化写法与常见脚本模式

### 5.1 set 选项与脚本模板

```bash
#!/usr/bin/env bash
set -euo pipefail
# -e 命令失败即退出（但有例外：if/while 条件、&&/|| 列表、! 取反中不退出）
# -u 使用未定义变量报错
# -o pipefail 管道中任一命令失败即失败
# -x 打印执行命令（调试时加）
# -E errtrace：trap ERR 在函数/子shell中继承
# -o noglob / -f 禁用通配符展开（某些变量安全场景）
IFS=$'\n\t'                 # 可选：限制默认分词，但注意会改变 for 拆分行为，需谨慎

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly SCRIPT_NAME="$(basename "$0")"
```

⚠️ `set -e` 的坑：
- 算术 `((i++))` 当 i=0 时返回 1 导致退出 → 用 `i=$((i+1))` 或 `((i++)) || true`。
- `grep` 无匹配返回 1 导致退出 → `if grep -q ...; then` 或 `grep ... || true`。
- 函数中某命令失败即退出整个脚本，若期望返回状态给调用方，用 `if ! cmd; then return 1; fi` 或在函数内临时 `set +e`。
- 管道中前段失败需 `pipefail`；但 `head` 提前关闭管道可能让前段 SIGPIPE（退出 141），可 `|| true`。
- 变量赋值前的命令替换失败也会退出，如 `x=$(cmd)`。`local x=$(cmd)` 的退出码是 local 的，永远是 0（bash 坑）→ 分开写 `local x; x=$(cmd)`。

### 5.2 trap 与临时文件

```bash
tmpfile=$(mktemp /tmp/backup.XXXXXX)
tmpdir=$(mktemp -d)
cleanup() {
    local rc=$?
    rm -rf -- "$tmpfile" "$tmpdir"
    # 保留原退出码
    exit $rc
}
trap cleanup EXIT
trap 'echo "interrupted"; exit 130' INT TERM
```

- `trap 'handler' EXIT` 无论正常/异常退出都执行；`trap - EXIT` 取消。
- 退出码保留：在 handler 里先 `$?` 记录，最后 `exit $rc`，否则退出码被 handler 最后命令覆盖。
- 常见 trap 信号：EXIT、INT(2)、TERM(15)、HUP(1)、ERR（配合 `set -E` 与 `trap 'echo "line $LINENO failed"' ERR`）、DEBUG。
- ⚠️ `trap` 在子 shell `( )` 中不继承（除非设置）；不要在 trap 中依赖已被删除的变量。

### 5.3 getopts 参数解析

```bash
usage() { echo "Usage: $0 -f file -d days [-n] [-h]"; exit 1; }
file=""; days=7; dry_run=0
while getopts ":f:d:nh" opt; do
    case "$opt" in
        f) file="$OPTARG" ;;
        d) days="$OPTARG" ;;
        n) dry_run=1 ;;
        h) usage ;;
        :) echo "Option -$OPTARG requires an argument" >&2; usage ;;
        \?) echo "Invalid option: -$OPTARG" >&2; usage ;;
    esac
done
shift $((OPTIND - 1))        # 移除已解析选项，剩余位置参数在 $@
[[ -n "$file" ]] || usage
```

- 开头 `:` 表示静默错误（自己输出），`optstring` 末尾带 `:` 表示需要参数。
- 不支持 GNU 长选项 `--file`；需要长选项用 `getopt -o f:d: --long file:,days: -n "$0" -- "$@"` 或手写 `while [[ $# -gt 0 ]]; do case "$1" in --file) ...`。

### 5.4 日志函数

```bash
LOG_FILE="${LOG_FILE:-/var/log/check.log}"
log() {
    local level="$1"; shift
    printf '%s [%s] %s\n' "$(date '+%F %T')" "$level" "$*" | tee -a "$LOG_FILE"
}
log INFO "start check"
log ERROR "disk full"
```

或使用 systemd 捕获 stdout 由 journald 统一管理（`StandardOutput=journal`），脚本不自行写文件；也可以 `logger -t script "msg"` 写入 syslog。

### 5.5 锁 flock

防止定时任务重叠执行：

```bash
exec 9>/var/lock/myjob.lock
flock -n 9 || { echo "already running"; exit 0; }     # -n 非阻塞；不加 -n 等待
trap 'flock -u 9' EXIT
# 或命令行方式
flock -n /tmp/myjob.lock -c "/path/script.sh"
# 等待超时
flock -w 60 /tmp/myjob.lock -c "..."
```

⚠️ 锁文件不要删除（删除后新进程会创建新 inode 导致锁失效）；进程退出后 fd 关闭锁自动释放。

### 5.6 超时控制

```bash
timeout 10 curl -fsS http://127.0.0.1/health
timeout -k 5 30 long_cmd        # 30s 后发 TERM，再过 5s 发 KILL
timeout --preserve-status 5 cmd # 保留子进程退出码
# 或 read -t
if ! read -t 5 -r line; then echo "timeout"; fi
# 循环等待并超时
deadline=$((SECONDS + 60))
while (( SECONDS < deadline )); do
    curl -fsS http://127.0.0.1/health >/dev/null && break
    sleep 2
done
```

### 5.7 常用模板：重试函数

```bash
retry() {
    local n="$1" delay="$2"; shift 2
    local i
    for ((i=1; i<=n; i++)); do
        "$@" && return 0
        echo "attempt $i/$n failed, retry in ${delay}s" >&2
        sleep "$delay"
    done
    return 1
}
retry 3 5 curl -fsS http://127.0.0.1/health
```

### 5.8 锁与防重入 + 临时目录的完整头部

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 027                     # 新建文件默认权限 640/750，避免敏感文件全局可读
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
export PATH
```

## 6. 实用脚本示例

### 6.1 磁盘巡检

```bash
#!/usr/bin/env bash
set -euo pipefail

WARN=80
CRIT=90
LOG="/var/log/disk_check.log"
HOST=$(hostname -f 2>/dev/null || hostname)
alert=0

log() { printf '%s [%s] %s\n' "$(date '+%F %T')" "$HOST" "$*" | tee -a "$LOG"; }

while read -r fs size used avail pct mnt; do
    [[ "$fs" == "tmpfs" || "$fs" == "devtmpfs" || "$fs" == "overlay" ]] && continue
    pct=${pct%\%}
    if (( pct >= CRIT )); then
        log "CRITICAL disk ${mnt} (${fs}) used ${pct}% (${used}/${size})"
        alert=1
    elif (( pct >= WARN )); then
        log "WARNING disk ${mnt} (${fs}) used ${pct}% (${used}/${size})"
        alert=1
    fi
done < <(df -PTh | awk 'NR>1 && $2 !~ /tmpfs|devtmpfs|squashfs/ {print $1,$3,$4,$5,$6,$7}')

# 检查 inode
while read -r fs inode iused ifree ipct mnt; do
    pct=${ipct%\%}
    (( pct >= CRIT )) && log "CRITICAL inode ${mnt} used ${pct}%" && alert=1
done < <(df -PThi | awk 'NR>1 {print $1,$2,$5,$6,$7,$8}')

# 大文件 Top 10
log "Top 10 largest files under /var/log:"
find /var/log -xdev -type f -printf '%s %p\n' 2>/dev/null | sort -rn | head -10 | while read -r sz path; do
    log "  $((sz/1024/1024))MB $path"
done

(( alert == 0 )) && log "OK all filesystems below ${WARN}%"
exit 0
```

要点：`df -P` 保证一行输出不换行，`-T` 显示文件系统类型；用进程替换 `< <(...)` 避免子 shell 中变量丢失；`${pct%\%}` 去百分号；阈值可换成参数/环境变量。

### 6.2 日志关键字统计（Top IP / 状态码 / 错误趋势）

Nginx 默认 combined 日志格式：`$remote_addr - $remote_user [$time_local] "$request" $status $body_bytes_sent "$http_referer" "$http_user_agent"`。

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG="${1:-/var/log/nginx/access.log}"
[[ -r "$LOG" ]] || { echo "cannot read $LOG" >&2; exit 1; }

echo "===== Top 10 Client IP ====="
awk '{print $1}' "$LOG" | sort | uniq -c | sort -rn | head -10

echo "===== Status code distribution ====="
awk '{print $9}' "$LOG" | sort | uniq -c | sort -rn

echo "===== 5xx requests (top 10 URL) ====="
awk '$9 ~ /^5[0-9][0-9]$/ {print $7}' "$LOG" | sort | uniq -c | sort -rn | head -10

echo "===== Top 10 URLs ====="
awk '{print $7}' "$LOG" | sort | uniq -c | sort -rn | head -10

echo "===== Requests per minute (last 10) ====="
awk -F'[][]' '{print substr($2,1,17)}' "$LOG" | sort | uniq -c | sort -k2 | tail -10

# 最近 N 分钟错误数（例如 N=5，按 time_local 字符串可直接比较）
N="${2:-5}"
since=$(date -d "-${N} minutes" '+%d/%b/%Y:%H:%M:%S')
awk -v since="$since" -F'[][]' '$2 >= since && $0 ~ /error|exception/i' "$LOG" | wc -l
```

按关键字统计通用版（适用于 syslog/应用日志）：

```bash
grep -c -i "error" "$LOG"                       # 错误行数
grep -i "error" "$LOG" | awk '{print $5}' | sort | uniq -c | sort -rn
# 按分钟统计 ERROR 数并输出趋势
grep "ERROR" "$LOG" | awk -F'[ :]' '{print $1" "$2":"$3}' | sort | uniq -c | tail -20
```

### 6.3 批量 ping 检测（并发 + 超时 + 结果汇总）

```bash
#!/usr/bin/env bash
set -euo pipefail

HOSTS_FILE="${1:-hosts.txt}"
OUT="${2:-ping_result.txt}"
: > "$OUT"

ping_one() {
    local host="$1"
    if ping -c 2 -W 2 -q "$host" >/dev/null 2>&1; then
        local rtt
        rtt=$(ping -c 2 -W 2 "$host" 2>/dev/null | awk -F'/' '/rtt|round-trip/ {print $5}')
        printf 'UP\t%s\t%s ms\n' "$host" "${rtt:-N/A}" >> "$OUT"
    else
        printf 'DOWN\t%s\t-\n' "$host" >> "$OUT"
    fi
}

while IFS= read -r host; do
    [[ -z "$host" || "$host" =~ ^# ]] && continue
    ping_one "$host" &
    # 控制并发度：简单方式如下，或用 xargs -P
    while (( $(jobs -rp | wc -l) >= 20 )); do wait -n; done
done < "$HOSTS_FILE"
wait

sort -k1,2 "$OUT"
up=$(awk -F'\t' '$1=="UP"' "$OUT" | wc -l)
total=$(wc -l < "$OUT")
echo "Summary: ${up}/${total} up"
(( up == total )) || exit 1
```

更简洁的并发版（利用 xargs）：

```bash
cat hosts.txt | xargs -P 20 -I{} sh -c 'ping -c1 -W1 -q "{}" >/dev/null 2>&1 && echo "UP {}" || echo "DOWN {}"'
```

⚠️ 并发写同一文件有竞态（行级追加通常原子但可能乱序），需结构化输出可让每个任务写独立临时文件或走 `flock`，最终汇总。

### 6.4 备份并保留 N 天

```bash
#!/usr/bin/env bash
set -euo pipefail

SRC_DIR="${1:?source dir required}"
BACKUP_DIR="${2:-/data/backup}"
KEEP_DAYS="${3:-7}"
STAMP=$(date '+%Y%m%d_%H%M%S')
ARCHIVE="${BACKUP_DIR}/$(basename "$SRC_DIR")_${STAMP}.tar.gz"
LOG="/var/log/backup.log"

log() { printf '%s %s\n' "$(date '+%F %T')" "$*" >> "$LOG"; }

mkdir -p -- "$BACKUP_DIR"
tmp=$(mktemp "${BACKUP_DIR}/.tmp.XXXXXX")
cleanup() { local rc=$?; rm -f -- "$tmp"; exit $rc; }
trap cleanup EXIT

log "start backup ${SRC_DIR} -> ${ARCHIVE}"
if tar -C "$(dirname "$SRC_DIR")" -czf "$tmp" -- "$(basename "$SRC_DIR")"; then
    # 校验归档完整性
    if tar -tzf "$tmp" >/dev/null 2>&1; then
        mv -- "$tmp" "$ARCHIVE"
        log "backup ok: $(du -h "$ARCHIVE" | cut -f1)"
    else
        log "ERROR archive verify failed"
        exit 1
    fi
else
    log "ERROR tar failed"
    exit 1
fi

# 清理超过 N 天的备份（只删匹配模式且是普通文件，防误删）
find "$BACKUP_DIR" -maxdepth 1 -type f -name "$(basename "$SRC_DIR")_*.tar.gz" -mtime +"$KEEP_DAYS" -print -delete | while read -r f; do
    log "removed expired backup: $f"
done
log "done"
```

要点：先写临时文件再 `mv` 保证原子；备份后校验 `tar -tzf`；清理用精确 `-name` 模式 + `-type f`，避免 `-mtime +N` 误删目录；生产用 crontab/systemd timer；数据库用 `mysqldump`/`xtrabackup` 一致备份并异地保存；重要数据遵循 3-2-1 原则。

### 6.5 服务健康检查与自动重启

```bash
#!/usr/bin/env bash
set -euo pipefail

SERVICE="${1:-nginx}"
URL="${2:-http://127.0.0.1/health}"
FAIL_FILE="/tmp/${SERVICE}.failcount"
MAX_FAIL=3
LOG="/var/log/healthcheck.log"

log() { printf '%s %s\n' "$(date '+%F %T')" "$*" | tee -a "$LOG"; }

fails=0
[[ -f "$FAIL_FILE" ]] && fails=$(cat "$FAIL_FILE" 2>/dev/null || echo 0)

if curl -fsS --max-time 3 -o /dev/null "$URL" && systemctl is-active --quiet "$SERVICE"; then
    echo 0 > "$FAIL_FILE"
    log "${SERVICE} healthy"
    exit 0
fi

fails=$((fails + 1))
echo "$fails" > "$FAIL_FILE"
log "${SERVICE} unhealthy (${fails}/${MAX_FAIL})"

if (( fails >= MAX_FAIL )); then
    log "restarting ${SERVICE}"
    systemctl restart "$SERVICE" || true
    sleep 3
    if curl -fsS --max-time 3 -o /dev/null "$URL"; then
        echo 0 > "$FAIL_FILE"
        log "${SERVICE} recovered after restart"
    else
        log "CRITICAL ${SERVICE} still unhealthy after restart"
        exit 2
    fi
fi
exit 1
```

注意：连续失败阈值防抖（避免瞬时抖动反复重启）；重启后等待并复检；配合 systemd `Restart=on-failure`、`RestartSec` 更稳；日志接入监控告警。⚠️ 生产慎用 kill -9 或强制重启，优先告警人工确认；容器场景用 livenessProbe 而非脚本重启。

### 6.6 批量添加用户

```bash
#!/usr/bin/env bash
set -euo pipefail

USERS_FILE="${1:?users file required}"       # 每行: username:group[:ssh_pubkey_file]
PASSWORD_LOG="/root/user_passwords_$(date +%F).log"
umask 077
: > "$PASSWORD_LOG"

while IFS=: read -r user group keyfile; do
    [[ -z "$user" || "$user" =~ ^# ]] && continue
    user=$(echo "$user" | tr -d '[:space:]')
    [[ "$user" =~ ^[a-z_][a-z0-9_-]{0,31}$ ]] || { echo "invalid username: $user" >&2; continue; }
    if id "$user" &>/dev/null; then
        echo "skip existing: $user"
        continue
    fi
    if [[ -n "${group:-}" ]] && ! getent group "$group" >/dev/null; then
        groupadd "$group"
    fi
    if [[ -n "${group:-}" ]]; then
        useradd -m -s /bin/bash -g "$group" "$user"
    else
        useradd -m -s /bin/bash "$user"
    fi
    pass=$(openssl rand -base64 18 | tr -d '/+=' | head -c 16)
    echo "${user}:${pass}" | chpasswd
    chage -d 0 "$user"          # 首次登录强制改密
    echo "${user}:${pass}" >> "$PASSWORD_LOG"
    if [[ -n "${keyfile:-}" && -r "$keyfile" ]]; then
        install -d -m 700 -o "$user" -g "${group:-$user}" "/home/${user}/.ssh"
        install -m 600 -o "$user" -g "${group:-$user}" "$keyfile" "/home/${user}/.ssh/authorized_keys"
    fi
    echo "created: $user"
done < "$USERS_FILE"

echo "passwords written to $PASSWORD_LOG (mode 600)"
```

要点：输入校验防注入；已存在跳过（幂等）；随机密码并记录到权限 600 的文件（或走 LDAP/Ansible）；`chage -d 0` 强制改密；SSH 目录权限 700、authorized_keys 600，属主正确。大批量用 `newusers`、Ansible `user` 模块更合适。

### 6.7 Ansible 前的批量清理（预检查/清理不一致环境）

```bash
#!/usr/bin/env bash
set -euo pipefail
# 在批量重装/接管前清理旧配置，支持 -n dry-run
DRY_RUN=0
while getopts "n" opt; do case "$opt" in n) DRY_RUN=1;; esac; done

TARGETS=(
    "/etc/nginx/conf.d/old_*.conf"
    "/etc/systemd/system/legacy-*.service"
    "/opt/oldapp"
    "/var/log/oldapp/*.log"
)
run() {
    if (( DRY_RUN )); then printf '[dry-run] %s\n' "$*"; else "$@"; fi
}

# 先停旧服务
for svc in $(systemctl list-unit-files 'legacy-*.service' --no-legend 2>/dev/null | awk '{print $1}'); do
    run systemctl disable --now "$svc"
done

# 备份而非直接删除（安全）
BACKUP="/root/pre_ansible_backup_$(date +%Y%m%d%H%M%S)"
run mkdir -p "$BACKUP"
for pattern in "${TARGETS[@]}"; do
    while IFS= read -r -d '' f; do
        run cp -a -- "$f" "$BACKUP/"
        run rm -rf -- "$f"
    done < <(find / -path "$pattern" -print0 2>/dev/null)
done

# 清理未使用的包/缓存
run apt-get autoremove -y >/dev/null 2>&1 || true
run systemctl daemon-reload
echo "cleanup completed, backup at ${BACKUP}"
```

要点：先 dry-run 再执行；删除前备份；用 find -print0 处理空格；只匹配明确路径模式；⚠️ 绝对不要拼接用户输入到 `rm -rf`。

### 6.8 监控脚本输出到日志与采集（Prometheus textfile 风格）

```bash
#!/usr/bin/env bash
set -euo pipefail

OUT_DIR="/var/lib/node_exporter/textfile_collector"
OUT_FILE="${OUT_DIR}/custom_check.prom"
TMP_FILE="${OUT_FILE}.$$"
LOG="/var/log/custom_check.log"

log() { printf '%s %s\n' "$(date '+%F %T')" "$*" >> "$LOG"; }

cpu_idle=$(top -bn1 | awk '/Cpu\(s\)/ {print $8}')
mem_total=$(awk '/MemTotal/ {print $2}' /proc/meminfo)
mem_avail=$(awk '/MemAvailable/ {print $2}' /proc/meminfo)
mem_used_pct=$(awk -v t="$mem_total" -v a="$mem_avail" 'BEGIN {printf "%.2f", (t-a)*100/t}')
load1=$(awk '{print $1}' /proc/loadavg)
connected=$(ss -ant state established | tail -n +2 | wc -l)

mkdir -p "$OUT_DIR"
cat > "$TMP_FILE" <<EOF
# HELP custom_mem_used_percent Memory used percent
# TYPE custom_mem_used_percent gauge
custom_mem_used_percent ${mem_used_pct}
custom_load1 ${load1}
custom_tcp_established ${connected}
custom_cpu_idle_percent ${cpu_idle}
EOF
mv "$TMP_FILE" "$OUT_FILE"
log "metrics updated: mem=${mem_used_pct}% load=${load1} established=${connected}"
```

要点：先写临时文件再 `mv` 原子替换，避免采集器读到半截文件；输出规范 `HELP`/`TYPE`/指标名；由 node_exporter `--collector.textfile.directory` 读取。定时用 cron 每分钟。如果要主动上报 HTTP，可用 `curl -X POST -H 'Content-Type: application/json' -d "{\"host\":\"$HOST\",\"mem\":$mem}" http://monitor/api/report`。

### 6.9 Nginx 日志切割脚本（了解 logrotate 替代）

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG_DIR="/var/log/nginx"
KEEP=14
PID_FILE="/run/nginx.pid"

for log in "$LOG_DIR"/access.log "$LOG_DIR"/error.log; do
    [[ -f "$log" ]] || continue
    mv "$log" "${log}.$(date -d yesterday +%Y%m%d)"
done
[[ -f "$PID_FILE" ]] && kill -USR1 "$(cat "$PID_FILE")"    # 通知 Nginx 重新打开日志文件
find "$LOG_DIR" -type f -name "*.log.20*" -mtime +"$KEEP" -delete
```

生产优先用 logrotate：`/etc/logrotate.d/nginx` 配置 `daily rotate 14 compress missingok notifempty sharedscripts postrotate systemctl reload nginx endscript`；用 `logrotate -d` 调试、`-f` 强制执行。

## 7. 调试与规范

### 7.1 调试方法

```bash
bash -n script.sh            # 语法检查
bash -x script.sh            # 跟踪执行（set -x）
bash -x -v script.sh         # 同时打印原始行
# 局部调试：在脚本中 set -x / set +x 包裹片段
# 追踪行号（PS4 定制）
export PS4='+${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}: '
set -x
# shellcheck 静态检查
shellcheck script.sh
# 检查命令是否存在
command -v curl >/dev/null || { echo "curl not found"; exit 1; }
# 打印调用栈（错误时）
trap 'echo "ERR at line $LINENO: $BASH_COMMAND" >&2' ERR
```

推荐工具：shellcheck（apt install shellcheck，VS Code 有插件）、shfmt 格式化、`strace -f -e trace=file` 排查脚本执行失败。

### 7.2 脚本规范

- 开头 shebang + `set -euo pipefail` + 明确 PATH；脚本名 `.sh`；可执行权限 750/755（含敏感操作用 700）。
- 所有变量加双引号；命令替换用 `$(...)`；`[[ ]]` 代替 `[ ]`；`$(( ))` 代替 `expr`；优先 bash 内建/`printf` 而不是 `echo -e`。
- 变量命名：脚本内常量/全局用大写加 readonly，局部用 local 小写；环境变量可覆盖的配置用 `${VAR:-default}`。
- 文件路径处理：引用带空格路径用 `"$path"`；用 `--` 结束选项防止以 `-` 开头文件名被当参数（`rm -- "$file"`、`mv -- "$src" "$dst"`）。
- 错误处理：关键命令检查返回码或 set -e；网络操作加超时（curl `--max-time --connect-timeout`、ping `-W`、timeout 命令）；重试带退避；写日志含时间戳/主机名/级别；退出码有语义（0 成功、1 一般失败、2 用法错误）。
- 幂等性：重复执行结果一致（存在则跳过、用 `mkdir -p`、先备份再改、临时文件原子 mv）；并发安全用 flock。
- 临时文件：`mktemp`，trap 清理；不要用固定 `/tmp/xxx`（符号链接攻击/并发冲突）。
- 正则/模式验证输入；不要依赖 `ls` 解析输出（用 glob/find/`find -print0`）。
- 使用 cron 时显式设置 PATH，使用绝对路径命令；重定向输出到日志；用 `flock` 防重叠；避免 cron 中 `%` 未转义（cron 把 % 当换行）。
- 不需要复杂逻辑时优先 Ansible/Python；脚本保持单一职责，函数拆分，`--help` 说明。

### 7.3 安全注意

- **`rm -rf` 防护**：脚本中永远对变量用 `"${DIR:?}"` 确保非空；`cd` 到目标目录前检查 `cd "$dir" || exit 1`；用 `rm -rf -- "$dir"/*` 而不是 `rm -rf "$dir/"*` 当变量未定义；禁止 `rm -rf $DIR/`（空变量变 `rm -rf /`）；可设 `alias rm='rm -i'` 或使用 `safe-rm`；关键脚本先 dry-run。
- **eval 风险**：`eval "$user_input"` 可执行任意命令（命令注入），避免使用；必须 eval 时严格白名单校验；同样警惕 `bash -c "$var"`、`ssh host "$cmd"` 中拼接输入、`xargs sh -c`。
- **变量注入**：`find ... -exec rm {} \;` 安全（不经 shell）；`find ... | xargs rm` 有空格/换行问题，用 `-print0 | xargs -0`；`for f in $(ls)` 遇空格出错。
- **敏感信息**：不要明文写密码/密钥在脚本中；用权限 600 的配置/环境变量/密钥管理；日志脱敏；`set -x` 会泄露（`BASH_XTRACEFD` 或 set +x 包裹敏感段）；设置 `umask 077`。
- **文件权限**：脚本不设 777；临时目录用 `mktemp -d`；authorized_keys 600；sudo 授权最小化，避免 `NOPASSWD: ALL`。
- **PATH 劫持**：脚本开头重置 PATH，不把当前目录放进 PATH；避免 `source` 不可信文件；cron 环境变量干净但 PATH 默认可能只含 `/usr/bin:/bin`。
- **下载执行**：`curl | bash` 有供应链风险，应下载校验 checksum/签名后再执行。
- **日志/输出**：大量日志要 rotate 或截断，避免打满磁盘。

## 8. 高频面试题与手写题

**Q1：`$@` 和 `$*` 区别？** 不加引号时行为相同（都按 IFS 拆词）；加引号时 `"$@"` 展开为多个独立参数，`"$*"` 合并成一个字符串（以 IFS 首字符连接）。传参给其他命令用 `"$@"` 保留参数边界。

**Q2：`[ ]` 和 `[[ ]]` 区别？** `[` 是外部/内建命令，做普通参数解析，变量不加引号会拆词/需转义 `&&` 等；`[[` 是 bash 关键字，支持正则 `=~`、通配 `==`、逻辑 `&& ||`、不需要转义、不会对空格拆词。数字比较两者都可用 `-eq`，但 `[[ ]]` 中 `<`/`>` 是字符串比较。

**Q3：`cmd > file 2>&1` 与 `cmd 2>&1 > file` 区别？** 前者 stdout/stderr 都进文件；后者 stderr 先复制了终端 stdout，随后 stdout 才重定向到文件，结果 stderr 仍打印到终端、stdout 进文件。

**Q4：管道中的 while 循环为什么改不了外部变量？** 管道每一段在子 shell 中执行，子 shell 变量修改不影响父 shell。解决：重定向读文件 `< file`、进程替换 `< <(cmd)`、或 `lastpipe`（bash `shopt -s lastpipe`，非交互 shell 生效）。

**Q5：`set -e` 有哪些不生效的场景？** 命令出现在 `if`/`while`/`until` 条件、`&&`/`||` 中除最后一个外、`!` 取反、命令本身在函数中调用且调用点在条件中；还有 `local x=$(false)` 因 local 返回 0 被吞；`set -e` 不能识别子 shell/管道前段失败（需 pipefail）。回答时要提这些坑。

**Q6：怎么让脚本防重复执行？** `flock` 文件锁（`exec 9>lock; flock -n 9 || exit`）；注意锁文件不能删；或基于 PID 文件 + 存活检测。

**Q7：脚本中变量未定义报错怎么处理？** `set -u` 配合 `${VAR:-default}`、`${1:?error}`、`${map[$k]-}`；不要用 `set +u` 全局关闭。

**Q8：`$$`、`$!`、`$?`、`$#`、`$0` 分别是什么？** 当前 shell PID、最近后台进程 PID、上一命令退出码、参数个数、脚本名。

**Q9：cron 任务不执行常见原因？** 脚本无执行权限/路径错误；cron 的 PATH 少导致找不到命令；未用绝对路径；脚本在交互 shell 中依赖 `~/.bashrc` 的环境变量；crontab 中 `%` 未转义；文件权限/属主问题；输出被丢弃看不到错误（应重定向日志）；系统时区；cron 服务未启动；`/etc/cron.deny`。排查：`grep CRON /var/log/syslog` 或 `journalctl -u cron`。

**Q10：如何判断文件是否存在、是目录、可读？** `[[ -e "$f" ]]`、`[[ -d "$f" ]]`、`[[ -r "$f" ]]`；注意引用变量。

**手写题 1：统计访问日志中出现次数最多的前 10 个 IP。**

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
# 更稳（大文件/含 IPv6）：awk '{ip[$1]++} END {for (i in ip) print ip[i], i}' access.log | sort -rn | head -10
```

**手写题 2：找出 /var/log 下超过 100M 的 .log 文件并清空（保留文件）。**

```bash
find /var/log -type f -name "*.log" -size +100M -exec truncate -s 0 {} +
# 或 : > file；或 gzip 归档后删除；先 print 确认
```

**手写题 3：写一个检测 192.168.1.1-254 哪些主机在线并输出 IP 的脚本（并发）。**

```bash
seq 1 254 | xargs -P 50 -I{} sh -c 'ping -c1 -W1 192.168.1.{} >/dev/null 2>&1 && echo 192.168.1.{}'
# 或 arping，或 nmap -sn 192.168.1.0/24
```

**手写题 4：统计文件每行长度并输出最长行的行号和长度。**

```bash
awk '{ if (length($0) > max) { max = length($0); line = NR } } END { print line, max }' file.txt
```

**手写题 5：从文本中提取所有邮箱地址并去重。**

```bash
grep -Eo '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' file.txt | sort -u
```

**手写题 6：写一个判断某 TCP 端口是否开放的 bash 函数（超时 2 秒）。**

```bash
check_port() {
    local host="$1" port="$2"
    if timeout 2 bash -c "</dev/tcp/${host}/${port}" 2>/dev/null; then
        echo "${host}:${port} open"
        return 0
    else
        echo "${host}:${port} closed"
        return 1
    fi
}
```

**手写题 7：把目录下所有 `.txt` 文件名改为 `.md`（含空格文件名安全）。**

```bash
find ./dir -maxdepth 1 -type f -name "*.txt" -print0 | while IFS= read -r -d '' f; do
    mv -- "$f" "${f%.txt}.md"
done
```

**手写题 8：解析 `key=value` 配置并导出为变量（安全做法）。**

```bash
while IFS='=' read -r key val; do
    [[ -z "$key" || "$key" =~ ^[[:space:]]*# ]] && continue
    key=$(echo "$key" | tr -d '[:space:]')
    [[ "$key" =~ ^[A-Za-z_][A-Za-z0-9_]*$ ]] || continue
    export "$key=$val"
done < config.env
```

**手写题 9：统计当前服务器 ESTABLISHED 连接数并找出连接数最多的 IP（Top 5）。**

```bash
ss -ant state established | tail -n +2 | awk '{print $4}' | cut -d: -f1 | sort | uniq -c | sort -rn | head -5
```

**手写题 10：检查进程是否存在，不在则拉起并记录日志。**

```bash
if ! pgrep -f "/opt/app/server --config" >/dev/null; then
    nohup /opt/app/server --config /etc/app.conf >> /var/log/app.log 2>&1 &
    echo "$(date '+%F %T') restarted app pid=$!" >> /var/log/app_guard.log
fi
```

**手写题 11：按行读取 CSV 并求和第二列。**

```bash
awk -F',' 'NR>1 {sum += $2} END {printf "%.2f\n", sum}' data.csv
```

**手写题 12：控制并发执行一批命令（最多 5 个并发）。**

```bash
for i in {1..20}; do
    while (( $(jobs -rp | wc -l) >= 5 )); do wait -n; done
    process_item "$i" &
done
wait
```

## 9. 常见坑速查

- 等号两边空格：`a = 1` 会被当作命令执行。
- 未加引号变量：路径含空格/通配符导致参数拆分或文件误匹配（`rm` 灾难）。
- `$(ls *.txt)` 解析 ls 输出遇空格出错；用 glob 或 find -print0。
- `[ $a = x ]` 当 a 为空报错；用 `[[ "$a" == "x" ]]`。
- 数值比较用了 `=` 或 `-gt` 比较字符串。`[[ 2 > 10 ]]` 为真（字典序）。
- `read` 不加 `IFS= -r`：会吞反斜杠、去首尾空白。
- 遍历管道 while + 变量不更新（子 shell）。
- 在 `for f in *.log` 无匹配时 f 变成字面量 `*.log`。
- 忘记 `shift OPTIND-1` 处理 getopts 剩余参数。
- 用 `echo` 输出含 `-e`/`-n` 的变量被解释；用 `printf`。
- 浮点运算直接用 `$(( ))` 报错（只支持整数）。
- `cd` 失败后继续执行导致在错误目录 `rm -rf *`。
- `trap` 里 `exit` 覆盖原始退出码；未清临时文件。
- crontab 中百分号未转义、PATH 缺失、无日志输出。
- `set -e` 与 `((i++))`、`grep` 无匹配、`local x=$(cmd)` 的陷阱。
- 写文件用 `>` 覆盖而非 `>>` 追加；日志无限增长无切割。
- 对 `rm -rf` 变量使用 `${var:?}` 防护；不手动拼 eval。
