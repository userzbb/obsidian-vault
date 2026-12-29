# 06 Python 运维脚本

> 面试定位：运维工程师校招。笔试/面试常考：Python 基础语法与数据结构、常见标准库用法、`subprocess`/`paramiko`/`requests` 写运维脚本、手写巡检/日志分析/批量 SSH/接口健康检查，以及 GIL、深浅拷贝、装饰器等高频概念题。

## 1. Python3 基础

### 1.1 环境与运行

```bash
python3 --version
which python3
python3 script.py
python3 -m pip --version
# 交互调试
python3 -i script.py      # 运行后进入交互
python3 -m pdb script.py  # pdb 调试
```

- 脚本头部：`#!/usr/bin/env python3`；编码默认 UTF-8（Python 3）。
- 代码风格：PEP 8（4 空格缩进、snake_case、常量大写、行宽 79-100、两行空行分隔顶层函数/类），工具 `ruff`/`flake8`/`black`/`mypy`。
- 模块与包：`import os`、`from pathlib import Path`、`import json as j`；避免 `from module import *`；包是含 `__init__.py` 的目录（Python 3.3+ 支持命名空间包）；`if __name__ == "__main__":` 让模块可被导入又有可执行入口。

### 1.2 基本类型

- 数字：`int`（任意精度）、`float`、`complex`、`bool`（True/False 是 int 子类）。`/` 是真除法返回 float，`//` 整除，`%` 取模，`**` 幂，`divmod(a, b)` 返回 (商, 余)。
- 字符串 `str`（不可变）：索引/切片 `s[::2]`、`len`、`in`、`strip`、`split`、`join`、`replace`、`startswith`/`endswith`、`find`、`upper`/`lower`、`format`、f-string（`f"{host}:{port}"`，推荐）、`encode`/`decode`。原始字符串 `r"\d+"`、三引号多行。
- `None`：空值；判断用 `is None`，不要用 `== None`。
- 类型转换：`int("10")`、`str(x)`、`float`、`list`、`tuple`、`set`、`dict`；转换失败抛 `ValueError`。
- 动态类型但强类型：`"1" + 1` 报 TypeError；运行时可注解（3.5+ `def f(x: int) -> str:`，3.9+ 内置泛型 `list[str]`，3.10+ `X | None`）。

### 1.3 容器

| 容器 | 有序 | 可变 | 去重 | 查找 | 说明 |
|---|---|---|---|---|---|
| list | 是 | 是 | 否 | O(n) | `[]`；`append`、`extend`、`insert`、`pop`、`remove`、`sort`、`reverse`、推导式 |
| tuple | 是 | 否 | 否 | O(n) | `()`；不可变、可做字典 key/集合元素、解包 |
| dict | 3.7+保序 | 是 | key 唯一 | O(1) 平均 | `{}`；`get`、`setdefault`、`update`、`items`/`keys`/`values`、`pop` |
| set | 无序 | 是 | 是 | O(1) 平均 | `set()` 注意不能 `{}`（那是 dict）；交并差 `& | - ^`、`add`/`discard` |

```python
# 常用操作
servers = ["web1", "web2", "db1"]
servers.append("cache1")
servers[1:3] = ["web2new"]                  # 切片赋值
first, *rest, last = servers               # 解包
list(zip(["a","b"], [1,2]))                # 并行迭代
reversed(servers); sorted(servers, key=len, reverse=True)
# 推导式
ports = [int(x) for x in line.split(",") if x.strip()]
port_map = {name: 80 for name in servers}
squares = {i: i*i for i in range(5)}
# 字典遍历/合并
d = {"a": 1}; d.get("b", 0); d.setdefault("list", []).append(1)
d2 = d | {"b": 2}                          # 3.9+
# 计数/默认值
from collections import Counter, defaultdict
Counter(["80", "443", "80"])               # Counter({'80': 2, '443': 1})
group = defaultdict(list); group["web"].append("web1")
# 排序多级
rows.sort(key=lambda r: (-r["score"], r["name"]))
```

### 1.4 函数、作用域与闭包

```python
def retry(func, times=3, delay=1):
    """简单装饰器写法示例"""
    def wrapper(*args, **kwargs):
        for i in range(times):
            try:
                return func(*args, **kwargs)
            except Exception:
                if i == times - 1:
                    raise
                time.sleep(delay)
    return wrapper
```

- 参数：位置参数、默认参数（**默认值不要用可变对象** `def f(a=[])` 是经典坑）、`*args` 元组、`**kwargs` 字典、仅关键字参数 `def f(*, timeout=3)`。
- 作用域：LEGB（Local → Enclosing → Global → Built-in）；函数内赋值会创建局部变量，修改全局/外层需 `global`/`nonlocal`。
- 闭包：内部函数引用外层变量；循环中创建闭包要绑定默认参数 `lambda x=i: x`。
- 装饰器：接受函数返回新函数的可调用对象，用于日志、计时、重试、权限、缓存（`@functools.wraps` 保留元信息，`@functools.lru_cache`）。带参数装饰器三层嵌套。
- 生成器：`yield`、生成器表达式 `(x*x for x in range(10))`，懒计算省内存，适合大文件逐行处理；`yield from` 委托子生成器。
- 迭代器协议：`__iter__` 返回迭代器、`__next__` 抛 `StopIteration`。

### 1.5 类简析

```python
class Monitor:
    threshold = 80                         # 类属性

    def __init__(self, host: str, threshold: int = 80):
        self.host = host                  # 实例属性
        self.threshold = threshold

    def check(self, usage: int) -> bool:
        return usage >= self.threshold

    def __repr__(self):
        return f"Monitor(host={self.host!r}, threshold={self.threshold})"

    @property
    def label(self):                      # 属性访问
        return f"{self.host}:{self.threshold}"

    @staticmethod
    def parse(line):                      # 静态方法
        return line.split("=", 1)

    @classmethod
    def from_line(cls, line):             # 类方法，常做备用构造器
        k, v = cls.parse(line)
        return cls(k, int(v))

class DiskMonitor(Monitor):               # 继承
    def check(self, usage: int) -> bool:
        return super().check(usage)
```

- `self` 是实例引用；`__init__` 构造；`super()` 调父类；`@property`、`@classmethod`、`@staticmethod`；魔术方法 `__str__`/`__repr__`/`__len__`/`__enter__`/`__exit__`（上下文管理器 with）。
- 继承与多态、MRO（C3 线性化）；`__slots__` 省内存；`dataclass` 简化数据类：

```python
from dataclasses import dataclass, field

@dataclass
class Host:
    name: str
    ip: str
    tags: list[str] = field(default_factory=list)
    port: int = 22
```

- 组合优于继承；运维脚本中小工具函数优先于类；`with` 自动释放资源。

### 1.6 异常处理

```python
import logging

try:
    with open("/etc/app.conf") as f:
        cfg = f.read()
    port = int(cfg.strip())
except FileNotFoundError:
    logging.error("config not found, use default")
    port = 8080
except (ValueError, KeyError) as e:
    logging.error("invalid config: %s", e)
    raise
except Exception as e:                 # 最后兜底，记录堆栈
    logging.exception("unexpected error")
    raise
else:
    logging.info("loaded config, port=%s", port)
finally:
    logging.info("done")
```

- 内置常用异常：`Exception` 基类、`ValueError`、`TypeError`、`KeyError`、`IndexError`、`FileNotFoundError`/`OSError`、`TimeoutError`、`ConnectionError`、`PermissionError`、`subprocess.CalledProcessError`、`requests.RequestException`。
- `raise`（重新抛出当前异常保留栈）、`raise RuntimeError("msg") from e`（异常链）、自定义异常继承 `Exception`。
- 原则：不要裸 `except:`（会捕获 KeyboardInterrupt/SystemExit）；不要吞异常（至少记录日志）；捕获具体异常；`finally` 用于清理；`try/except` 包最小范围；失败要返回非零退出码并通过 `sys.exit(1)` 通知调用方。
- 断言 `assert` 适合内部不变量，不用于用户输入校验（`python -O` 会移除）。

### 1.7 文件与路径

```python
# 读文件（推荐 with，自动关闭）
with open("access.log", encoding="utf-8", errors="replace") as f:
    for line in f:                        # 逐行迭代，内存友好
        line = line.rstrip("\n")
        if not line:
            continue
        print(line)

# 写文件；newline="" 在 csv 模块常用
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("hello\n")

# 二进制
with open("data.bin", "rb") as f:
    data = f.read()

# 模式：r 读、w 覆盖、a 追加、x 独占新建、r+ 读写、b 二进制、t 文本
# 编码错误处理：errors="ignore"/"replace"
# 大文件按块读取
with open("bigfile", "rb") as f:
    while chunk := f.read(1024 * 1024):   # 海象运算符 3.8+
        process(chunk)
```

- `os.path`：`join`、`basename`、`dirname`、`exists`、`isfile`、`isdir`、`abspath`、`splitext`、`getsize`、`getmtime`。
- `pathlib.Path`（推荐）：`p = Path("/var/log")`；`p / "app.log"`、`p.exists()`、`p.is_file()`、`p.suffix`、`p.stem`、`p.name`、`p.parent`、`p.mkdir(parents=True, exist_ok=True)`、`p.read_text()`/`write_text()`、`p.glob("*.log")`、`p.rglob("*.py")`、`p.stat().st_size`/`.st_mtime`、`p.unlink()`、`p.rename()`、`Path.cwd()`/`home()`。
- `open` 一定要 `with`，否则异常时文件句柄泄漏。

## 2. 运维常用标准库与第三方库

### 2.1 os / sys / shutil / glob / re

```python
import os, sys, shutil, glob, re

# os
os.getenv("HOME", "/root")                  # 读环境变量（不存在给默认）
os.environ["APP_ENV"] = "prod"
os.listdir("/var/log")
os.makedirs("/data/logs", exist_ok=True)    # 递归创建，已存在不报错
os.walk("/var/log")                          # 递归遍历 (root, dirs, files)
os.stat("/etc/hosts").st_size
os.uname().nodename                          # 主机名（Linux）；socket.gethostname() 更通用
os.cpu_count()                               # CPU 核数
os.sep, os.linesep
os.remove("x"); os.rmdir("emptydir")

# sys
sys.argv            # 命令行参数列表（argv[0] 是脚本名）
sys.exit(1)         # 退出并返回码
sys.version
sys.path            # 模块搜索路径
sys.executable      # 当前 Python 解释器路径
sys.stdin / sys.stdout / sys.stderr

# shutil
shutil.copy2("a", "b")                       # 复制内容+元数据
shutil.copytree("/src", "/dst", dirs_exist_ok=True)
shutil.move("/a", "/b")
shutil.rmtree("/tmp/old")                    # 递归删除（谨慎）
shutil.disk_usage("/")                       # 总/已用/剩余（namedtuple, 字节）
shutil.which("nginx")                        # 查找命令路径
shutil.make_archive("/tmp/backup", "gztar", "/data")   # 打 tar.gz

# glob
glob.glob("/var/log/*.log")
glob.glob("/data/**/*.csv", recursive=True)  # 递归（3.5+）

# re
m = re.match(r"(\d+)", "123abc")             # 从开头匹配
m = re.search(r"ip=([0-9.]+)", "x ip=1.2.3.4 y")   # 任意位置
m.group(1)                                    # 分组；group(0) 整个匹配
re.findall(r"\d+", "a1 b22 c333")             # ['1', '22', '333']
re.finditer(r"(\w+)=(\w+)", "a=1 b=2")        # 迭代 match 对象
re.sub(r"\s+", " ", text)                     # 替换
re.split(r"[,;]", "a,b;c")
re.compile(r"\d{1,3}(?:\.\d{1,3}){3}")        # 预编译复用
# 命名分组：re.search(r"(?P<host>[^:]+):(?P<port>\d+)", "web1:8080").groupdict()
```

### 2.2 subprocess（执行外部命令的正确姿势）

```python
import subprocess

# 推荐：参数列表，默认 shell=False，防注入
r = subprocess.run(["df", "-h"], capture_output=True, text=True, timeout=10)
print(r.returncode, r.stdout, r.stderr)
if r.returncode != 0:
    raise RuntimeError(r.stderr)

# 检查返回码，非零抛 CalledProcessError
subprocess.run(["systemctl", "restart", "nginx"], check=True)

# 管道与 shell 特性（如重定向/通配符）才用 shell=True，且不要拼接用户输入
r = subprocess.run("ps -ef | grep nginx | grep -v grep", shell=True,
                   capture_output=True, text=True, timeout=10)

# 逐行读取实时输出
p = subprocess.Popen(["ping", "-c", "3", "127.0.0.1"],
                     stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
for line in p.stdout:
    print(line, end="")
p.wait(timeout=10)

# 超时强杀
try:
    subprocess.run(["sleep", "100"], timeout=2, check=True)
except subprocess.TimeoutExpired:
    print("timeout")

# 环境变量/工作目录
env = os.environ.copy(); env["LC_ALL"] = "C"
subprocess.run(["ls"], cwd="/tmp", env=env, capture_output=True)

# 安全传输入（不拼命令）
subprocess.run(["grep", "-F", "--", user_input, "file"], capture_output=True, text=True)
```

要点：优先参数列表；`capture_output=True, text=True` 代替 `PIPE` + decode；`check=True` + 捕获 `CalledProcessError`；必须设 `timeout` 防挂死；`shell=True` 时绝不要把用户输入拼进命令字符串（命令注入）；`shlex.quote()` 可转义拼接但仍优先列表；输出可能很大时避免 `capture_output` 全量读入，用 `Popen` 流式读取或写文件；`shell=True` 在 `command` 是字符串时必需。

### 2.3 json / csv / 文本解析

```python
import json, csv

# JSON
with open("conf.json", encoding="utf-8") as f:
    data = json.load(f)                       # dict/list
raw = json.dumps(data, ensure_ascii=False, indent=2)   # 中文不转义、格式化
json.loads('{"a": 1}')
# 写 JSON（先写临时文件再原子替换）
with open("conf.json.tmp", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
os.replace("conf.json.tmp", "conf.json")

# CSV
with open("report.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):             # 按表头取列
        print(row["host"], row["status"])

with open("report.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.writer(f)
    w.writerow(["host", "usage"])
    w.writerows([["web1", 80], ["web2", 55]])

with open("report.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["host", "usage"])
    w.writeheader()
    w.writerow({"host": "web1", "usage": 80})
```

- `csv` 一定传 `newline=""`，避免 Windows 空行；大文件逐行处理；Excel 中文乱码可写 UTF-8 BOM（`encoding="utf-8-sig"`）。
- YAML：第三方 `PyYAML`（`yaml.safe_load`，不要 `load`；K8s/Ansible 配置常用）。
- INI：`configparser`（`config.read("app.ini")`、`config["section"]["key"]`、`getint`/`getboolean`）。
- 正则解析日志：先预编译 pattern，用命名分组；复杂嵌套用 `re.VERBOSE` 分行写；大文件逐行匹配。

### 2.4 datetime / time

```python
from datetime import datetime, timedelta, timezone
import time

now = datetime.now()                            # 本地时间（naive）
utc_now = datetime.now(timezone.utc)            # 带时区（aware，推荐跨系统）
ts = time.time()                                # Unix 时间戳（秒）
datetime.fromtimestamp(ts)
datetime.strptime("2026-12-18 10:00:00", "%Y-%m-%d %H:%M:%S")
now.strftime("%Y-%m-%d %H:%M:%S")
now.isoformat()
now - timedelta(days=7)
# 解析 Nginx 时间
datetime.strptime("18/Dec/2026:10:00:00 +0800", "%d/%b/%Y:%H:%M:%S %z")
time.sleep(0.5)
start = time.monotonic(); elapsed = time.monotonic() - start   # 计时用 monotonic 避免时钟回拨
# 文件 mtime 判断
import os
age_days = (time.time() - os.path.getmtime("/data/a.log")) / 86400
```

⚠️ 常见坑：naive 与 aware 不能直接比较；时区转换用 `astimezone`；`%b` 解析英文月份受 `LC_TIME` 影响；`strptime` 失败抛 `ValueError`。

### 2.5 argparse 与 logging

```python
import argparse, logging

def parse_args():
    p = argparse.ArgumentParser(description="Disk check script")
    p.add_argument("-p", "--path", default="/", help="path prefix to check")
    p.add_argument("-w", "--warn", type=int, default=80, help="warning threshold")
    p.add_argument("-c", "--crit", type=int, default=90, help="critical threshold")
    p.add_argument("-n", "--dry-run", action="store_true", help="only print")
    p.add_argument("-v", "--verbose", action="count", default=0)
    p.add_argument("--output", choices=["text", "json"], default="text")
    return p.parse_args()

args = parse_args()
level = logging.DEBUG if args.verbose >= 2 else (logging.INFO if args.verbose else logging.WARNING)
logging.basicConfig(
    level=level,
    format="%(asctime)s %(levelname)s %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
    filename="/var/log/check.log",       # 不写则输出 stderr
    encoding="utf-8",
)
log = logging.getLogger(__name__)
log.info("checking path=%s warn=%s", args.path, args.warn)
```

- argparse：位置参数、可选参数、`type=int/float`、`action="store_true"`/`"append"`/`"count"`、`choices`、`nargs="+"`、`default`、`required=True`、`dest`、`metavar`；自动 `-h`；出错退出码 2。
- logging：级别 DEBUG(10) < INFO(20) < WARNING(30) < ERROR(40) < CRITICAL(50)；用 `%s` 延迟格式化；按模块 `getLogger(__name__)`；生产可配置 `RotatingFileHandler`（按大小轮转）或 `TimedRotatingFileHandler`（按天），也可以 `logging.handlers.SysLogHandler` 发到 syslog；类库不应配置 root logger，只在 `main` 中 `basicConfig`。
- 同时输出屏幕和文件：给 root logger 加 StreamHandler + FileHandler，或用 `dictConfig`。

### 2.6 socket 与并发

```python
import socket

# 端口探测（带超时）
def check_tcp(host: str, port: int, timeout: float = 2.0) -> bool:
    try:
        with socket.create_connection((host, port), timeout=timeout):
            return True
    except OSError:
        return False

# 解析域名
try:
    infos = socket.getaddrinfo("example.com", 80, type=socket.SOCK_STREAM)
    ip = infos[0][4][0]
except socket.gaierror:
    ip = None

# 获取本机 IP（UDP 连接技巧，不真正发包）
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.connect(("8.8.8.8", 80))
local_ip = s.getsockname()[0]
s.close()
```

并发模型对比：

- **多线程 `threading`**：适合 IO 密集型（SSH、HTTP、文件），GIL 限制 CPU 密集；`ThreadPoolExecutor` 更简洁。
- **多进程 `multiprocessing` / `ProcessPoolExecutor`**：绕过 GIL，适合 CPU 密集（压缩、计算）。
- **协程 `asyncio` / `aiohttp`**：单线程事件循环，高并发 IO，适合大量网络请求；运维脚本复杂度高时可选用。
- **`concurrent.futures`**（推荐入门）：

```python
from concurrent.futures import ThreadPoolExecutor, as_completed, TimeoutError

hosts = ["10.0.0.1", "10.0.0.2", "10.0.0.3"]

def task(host):
    return host, check_tcp(host, 80)

with ThreadPoolExecutor(max_workers=10) as pool:
    futures = {pool.submit(task, h): h for h in hosts}
    for fut in as_completed(futures, timeout=30):
        host = futures[fut]
        try:
            h, ok = fut.result()
            print(h, "OK" if ok else "FAIL")
        except Exception as e:
            print(host, "ERROR", e)
```

- 线程安全：共享计数器/字典加 `threading.Lock`；优先“每个任务独立结果，由主线程汇总”。
- 守护线程 `daemon=True`；`thread.join(timeout)`；不要在子线程里 `sys.exit`。
- 注意 `max_workers` 不要过大（IO 任务 20-100 足够，避免打满对端/本机 fd 限制）。

### 2.7 requests（HTTP 客户端）

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

session = requests.Session()
retries = Retry(total=3, backoff_factor=0.5,
                status_forcelist=[500, 502, 503, 504],
                allowed_methods=["GET", "POST"])
session.mount("http://", HTTPAdapter(max_retries=retries, pool_connections=10, pool_maxsize=20))
session.mount("https://", HTTPAdapter(max_retries=retries, pool_connections=10, pool_maxsize=20))

# GET（推荐传 params，自动编码）
r = session.get("https://api.example.com/health",
                params={"host": "web1"},
                headers={"Authorization": "Bearer xxx"},
                timeout=(3, 5),        # (连接超时, 读取超时)，一定设超时
                verify=True)            # 生产不要 verify=False；自签用 verify="/path/ca.pem"
r.raise_for_status()                # 4xx/5xx 抛 HTTPError
data = r.json()
elapsed = r.elapsed.total_seconds()

# POST
r = session.post("https://api.example.com/report", json={"host": "web1", "mem": 70.5}, timeout=5)
# 表单：data={"a": 1}；文件：files={"f": open("a.log","rb")}
# 关闭
session.close()
```

- 异常：`requests.exceptions.Timeout`（ConnectTimeout/ReadTimeout）、`ConnectionError`、`HTTPError`、`RequestException`（基类）。
- 流式下载大文件：`with session.get(url, stream=True, timeout=30) as r: for chunk in r.iter_content(8192): ...`，不把整个文件读入内存。
- 关闭证书校验风险大；内网自签证书用 `verify=ca_bundle`；需要 SNI/指定 IP 可用 `headers={"Host": ...}` + URL 指向 IP。
- 并发请求用 `ThreadPoolExecutor` 复用 `Session`（注意 Session 线程安全一般可用但需小心；简单场景每线程一个 Session）。

### 2.8 paramiko（批量 SSH）

```python
import paramiko, socket

def ssh_exec(host, port, user, key_file, command, timeout=10):
    client = paramiko.SSHClient()
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())  # 生产应使用已知主机 keys 或 RejectPolicy
    try:
        client.connect(
            hostname=host, port=port, username=user,
            key_filename=key_file,
            timeout=timeout, banner_timeout=timeout, auth_timeout=timeout,
            look_for_keys=False, allow_agent=False,
        )
        stdin, stdout, stderr = client.exec_command(command, timeout=timeout)
        out = stdout.read().decode("utf-8", errors="replace")
        err = stderr.read().decode("utf-8", errors="replace")
        rc = stdout.channel.recv_exit_status()    # 等命令结束并拿退出码
        return rc, out, err
    finally:
        client.close()

if __name__ == "__main__":
    rc, out, err = ssh_exec("192.168.1.10", 22, "ops", "/home/ops/.ssh/id_ed25519", "df -h")
    print(rc, out, err)
```

- 密码认证：`client.connect(..., password=password)`（从环境变量/密钥管理读，不硬编码）。
- 已知主机：`client.load_system_host_keys()` + `set_missing_host_key_policy(paramiko.RejectPolicy())` 或 `AutoAddPolicy`（仅测试）。
- 密钥格式：paramiko 支持 RSA/ECDSA/Ed25519 的常见 OpenSSH 私钥；新 OpenSSH 格式若报错，可将密钥转为 PEM：`ssh-keygen -p -m PEM -f key`。
- SFTP 传输：

```python
sftp = client.open_sftp()
sftp.put("/local/app.tar.gz", "/tmp/app.tar.gz")
sftp.get("/var/log/app.log", "/tmp/app.log")
sftp.listdir_attr("/var/log")
with sftp.open("/tmp/remote.txt", "w") as f:
    f.write("content")
```

- 批量执行：`ThreadPoolExecutor(max_workers=20)` 并发连接；失败重试；控制连接超时；大输出流式读避免卡死（注意 `exec_command` 的 stdout 读完后才 `recv_exit_status`，重定向 stderr 到 stdout 或同时读避免管道缓冲死锁）。
- 替代方案：`subprocess` 调系统 `ssh`/`ansible`/`fabric`/`parallel-ssh`。大规模批量操作面试时答“优先 Ansible 幂等编排，脚本适合临时/小规模”；`subprocess` 调 ssh 示例：`ssh -o BatchMode=yes -o ConnectTimeout=5 user@host "cmd"`。
- 安全：不要在命令行参数直接传密码；使用 `sshpass` 也有泄露风险；严格校验 Host Key 防中间人；命令参数用 `shlex.quote`。

## 3. 虚拟环境与 pip

```bash
# 创建/激活（venv 标准库，Python 3.3+）
python3 -m venv .venv
source .venv/bin/activate           # 提示符出现 (.venv)
deactivate

pip install -r requirements.txt
pip install requests==2.32.3        # 固定版本
pip install -U pip
pip list --outdated
pip freeze > requirements.txt       # 导出已装包（会含间接依赖）
pip show requests
pip cache purge
pip index versions requests          # 查看可用版本（新版 pip）
# 离线安装
pip download -r requirements.txt -d wheels/
pip install --no-index --find-links=wheels -r requirements.txt
# 国内镜像
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple requests
# 永久配置：~/.config/pip/pip.conf 或 /etc/pip.conf
# [global]
# index-url = https://pypi.tuna.tsinghua.edu.cn/simple
# trusted-host = pypi.tuna.tsinghua.edu.cn
```

要点：不同项目用独立 venv，避免污染系统 Python；锁定版本（生产建议 `pip-tools`/`uv`/`poetry` 锁定完整依赖 hash）；不要 `sudo pip install` 修改系统包；Linux 系统 Python 常用包由 apt/dnf 管理（`python3-requests`），混用易冲突；离线环境预下载 wheel；`requirements.txt` 与 `pyproject.toml`（PEP 621）；`virtualenv` 比 venv 老但支持更多 Python 版本；`conda` 适合数据科学生态。

## 4. 常用运维脚本

### 4.1 系统巡检（CPU/内存/磁盘，输出文本或 JSON）

```python
#!/usr/bin/env python3
"""system_check.py: collect basic host health metrics"""
import argparse
import json
import os
import shutil
import socket
import time
from datetime import datetime


def cpu_load():
    with open("/proc/loadavg", encoding="utf-8") as f:
        load1, load5, load15 = f.read().split()[:3]
    return {"load1": float(load1), "load5": float(load5), "load15": float(load15),
            "cpu_count": os.cpu_count()}


def cpu_usage(sample=0.5):
    def snap():
        with open("/proc/stat", encoding="utf-8") as f:
            vals = [int(x) for x in f.readline().split()[1:]]
        idle = vals[3] + (vals[4] if len(vals) > 4 else 0)
        total = sum(vals)
        return total, idle
    t1, i1 = snap()
    time.sleep(sample)
    t2, i2 = snap()
    usage = (1 - (i2 - i1) / (t2 - t1)) * 100 if t2 > t1 else 0.0
    return round(usage, 2)


def mem_info():
    info = {}
    with open("/proc/meminfo", encoding="utf-8") as f:
        for line in f:
            k, v = line.split(":", 1)
            if k in ("MemTotal", "MemAvailable", "SwapTotal", "SwapFree"):
                info[k] = int(v.strip().split()[0])   # KB
    total = info["MemTotal"]
    avail = info.get("MemAvailable", 0)
    return {
        "total_mb": round(total / 1024, 1),
        "used_mb": round((total - avail) / 1024, 1),
        "used_pct": round((total - avail) * 100 / total, 2) if total else 0.0,
        "swap_used_pct": round((info.get("SwapTotal", 0) - info.get("SwapFree", 0)) * 100 / info["SwapTotal"], 2)
                         if info.get("SwapTotal") else 0.0,
    }


def disk_info():
    disks = {}
    for path in ("/", "/data", "/var"):
        if os.path.exists(path):
            u = shutil.disk_usage(path)
            disks[path] = {
                "total_gb": round(u.total / 1024**3, 2),
                "used_gb": round(u.used / 1024**3, 2),
                "used_pct": round(u.used * 100 / u.total, 2),
                "free_gb": round(u.free / 1024**3, 2),
            }
    return disks


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--json", action="store_true", help="output JSON")
    ap.add_argument("--warn", type=int, default=80)
    args = ap.parse_args()

    alerts = []
    report = {
        "host": socket.gethostname(),
        "time": datetime.now().isoformat(timespec="seconds"),
        "cpu": {**cpu_load(), "usage_pct": cpu_usage()},
        "memory": mem_info(),
        "disks": disk_info(),
    }
    if report["memory"]["used_pct"] >= args.warn:
        alerts.append(f"memory {report['memory']['used_pct']}%")
    for mnt, d in report["disks"].items():
        if d["used_pct"] >= args.warn:
            alerts.append(f"disk {mnt} {d['used_pct']}%")
    report["alerts"] = alerts

    if args.json:
        print(json.dumps(report, ensure_ascii=False, indent=2))
    else:
        print(f"Host: {report['host']}  Time: {report['time']}")
        print(f"CPU : usage={report['cpu']['usage_pct']}% load1={report['cpu']['load1']} cores={report['cpu']['cpu_count']}")
        m = report["memory"]
        print(f"MEM : {m['used_mb']}M/{m['total_mb']}M ({m['used_pct']}%) swap={m['swap_used_pct']}%")
        for mnt, d in report["disks"].items():
            print(f"DISK: {mnt} {d['used_gb']}G/{d['total_gb']}G ({d['used_pct']}%) free={d['free_gb']}G")
        if alerts:
            print("ALERTS:", "; ".join(alerts))
    return 1 if alerts else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- 读取 `/proc` 免依赖第三方库，性能好；也可以用 `psutil`（`psutil.cpu_percent()`、`virtual_memory()`、`disk_partitions()`）但要装包。
- `loadavg` 与核数比较：load 持续 > 核数说明排队；内存看 `MemAvailable` 而不是 `MemFree`；磁盘看 `disk_usage` 或 `os.statvfs`。
- 退出码用于监控：有告警返回 1。

### 4.2 日志分析统计

```python
#!/usr/bin/env python3
"""log_stats.py: nginx access log top analysis"""
import argparse
import re
from collections import Counter, defaultdict

# 兼容 combined 格式与自定义格式；仅提取 ip、时间和请求路径
LINE_RE = re.compile(r'^(?P<ip>\S+) \S+ \S+ \[(?P<time>[^\]]+)\] "(?P<method>\S+) (?P<path>\S+)[^"]*" (?P<status>\d{3}) (?P<bytes>\d+|-)')

def analyze(path, topn=10):
    ips = Counter()
    status = Counter()
    paths = Counter()
    errors = []
    total = 0
    total_bytes = 0
    with open(path, encoding="utf-8", errors="replace") as f:
        for lineno, line in enumerate(f, 1):
            m = LINE_RE.match(line)
            if not m:
                continue
            total += 1
            d = m.groupdict()
            ips[d["ip"]] += 1
            status[d["status"]] += 1
            paths[d["path"].split("?", 1)[0]] += 1
            if d["bytes"] != "-":
                total_bytes += int(d["bytes"])
            if d["status"].startswith("5"):
                errors.append((lineno, d["ip"], d["status"], d["path"]))
    return {
        "total_requests": total,
        "total_mb": round(total_bytes / 1024 / 1024, 2),
        "top_ips": ips.most_common(topn),
        "status_codes": status.most_common(),
        "top_paths": paths.most_common(topn),
        "top_5xx": errors[:topn],
    }

def main():
    ap = argparse.ArgumentParser(description="Analyze nginx access log")
    ap.add_argument("logfile")
    ap.add_argument("-n", "--top", type=int, default=10)
    args = ap.parse_args()
    result = analyze(args.logfile, args.top)
    print(f"Total requests: {result['total_requests']}")
    print(f"Transferred: {result['total_mb']} MB")
    print("\nTop IPs:")
    for ip, cnt in result["top_ips"]:
        print(f"  {cnt:>8}  {ip}")
    print("\nStatus codes:")
    for code, cnt in result["status_codes"]:
        print(f"  {cnt:>8}  {code}")
    print("\nTop paths:")
    for p, cnt in result["top_paths"]:
        print(f"  {cnt:>8}  {p}")
    if result["top_5xx"]:
        print("\n5xx samples:")
        for line, ip, code, path in result["top_5xx"]:
            print(f"  line {line}: {ip} {code} {path}")

if __name__ == "__main__":
    main()
```

- 大文件流式逐行读；正则预编译；`Counter` 计数 + `most_common`；用 `path.split("?")[0]` 聚合路径；结合时间窗口可在匹配后解析 `strptime` 并按分钟 `Counter`。
- 扩展：按状态码百分比告警（5xx 比例 > 1%）、错误日志关键字聚合、JSON 日志用 `json.loads(line)` 后按字段分组（ELK/Loki 场景也常见）。

### 4.3 批量 SSH 执行命令（并发 + 超时 + 汇总）

```python
#!/usr/bin/env python3
"""batch_ssh.py: run command on multiple hosts concurrently"""
import argparse
import socket
import sys
from concurrent.futures import ThreadPoolExecutor, as_completed

import paramiko


def load_hosts(path):
    hosts = []
    with open(path, encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if not line or line.startswith("#"):
                continue
            # 格式：user@host[:port] 或 host
            user, host = ("root", line)
            if "@" in line:
                user, host = line.split("@", 1)
            port = 22
            if ":" in host:
                host, p = host.rsplit(":", 1)
                port = int(p)
            hosts.append((user, host, port))
    return hosts


def run_remote(user, host, port, command, key_file, timeout=8):
    client = paramiko.SSHClient()
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    try:
        client.connect(hostname=host, port=port, username=user,
                       key_filename=key_file, timeout=timeout,
                       banner_timeout=timeout, auth_timeout=timeout,
                       look_for_keys=False, allow_agent=False)
        stdin, stdout, stderr = client.exec_command(command, timeout=timeout)
        out = stdout.read().decode("utf-8", errors="replace")
        err = stderr.read().decode("utf-8", errors="replace")
        rc = stdout.channel.recv_exit_status()
        return rc, out, err
    finally:
        client.close()


def main():
    ap = argparse.ArgumentParser(description="Parallel SSH runner")
    ap.add_argument("-H", "--hosts", required=True, help="hosts file (user@host[:port] per line)")
    ap.add_argument("-k", "--key", required=True, help="ssh private key file")
    ap.add_argument("-c", "--command", required=True)
    ap.add_argument("-w", "--workers", type=int, default=20)
    ap.add_argument("-t", "--timeout", type=int, default=8)
    args = ap.parse_args()

    hosts = load_hosts(args.hosts)
    results = {}
    with ThreadPoolExecutor(max_workers=args.workers) as pool:
        futs = {pool.submit(run_remote, u, h, p, args.command, args.key, args.timeout): (u, h, p)
                for u, h, p in hosts}
        for fut in as_completed(futs):
            u, h, p = futs[fut]
            try:
                rc, out, err = fut.result()
                results[(u, h, p)] = (rc, out.strip(), err.strip())
            except (paramiko.SSHException, socket.timeout, OSError) as e:
                results[(u, h, p)] = (-1, "", f"connection/command error: {e}")

    failed = 0
    for (u, h, p), (rc, out, err) in sorted(results.items()):
        status = "OK" if rc == 0 else f"FAIL({rc})"
        if rc != 0:
            failed += 1
        print(f"===== {status} {u}@{h}:{p} =====")
        if out:
            print(out)
        if err:
            print("STDERR:", err, file=sys.stderr)
    print(f"\nSummary: {len(results) - failed}/{len(results)} succeeded")
    return 1 if failed else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- 生产建议：使用 SSH config + 已知主机校验；避免把命令拼接用户输入；先在测试机验证；大规模用 Ansible。
- subprocess 版本（无需 paramiko 依赖）：

```python
import subprocess
cmd = ["ssh", "-o", "BatchMode=yes", "-o", "ConnectTimeout=5",
       "-o", "StrictHostKeyChecking=accept-new", f"{user}@{host}", remote_cmd]
r = subprocess.run(cmd, capture_output=True, text=True, timeout=15)
```

⚠️ `ssh` 目标端 `remote_cmd` 会被远端 shell 解释，传参需 `shlex.quote`；`BatchMode=yes` 禁止密码交互避免脚本挂起。

### 4.4 HTTP 接口健康检查

```python
#!/usr/bin/env python3
"""http_health.py: check service endpoints"""
import argparse
import sys
import time
from concurrent.futures import ThreadPoolExecutor, as_completed

import requests


def check(name, url, timeout=5, expect=200, retries=2):
    last_err = ""
    start = time.monotonic()
    for attempt in range(1, retries + 1):
        try:
            r = requests.get(url, timeout=timeout, headers={"User-Agent": "ops-health/1.0"})
            elapsed = (time.monotonic() - start) * 1000
            if r.status_code == expect:
                return {"name": name, "ok": True, "code": r.status_code,
                        "ms": round(elapsed, 1), "attempt": attempt}
            last_err = f"unexpected status {r.status_code}"
        except requests.RequestException as e:
            last_err = f"{type(e).__name__}: {e}"
        if attempt < retries:
            time.sleep(1)
    return {"name": name, "ok": False, "error": last_err, "ms": round((time.monotonic() - start) * 1000, 1)}


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--timeout", type=float, default=5)
    ap.add_argument("--workers", type=int, default=8)
    args = ap.parse_args()

    targets = [
        ("gateway", "http://127.0.0.1/health", 200),
        ("api", "http://127.0.0.1:8080/healthz", 200),
        ("metrics", "http://127.0.0.1:9090/-/healthy", 200),
    ]
    failed = 0
    with ThreadPoolExecutor(max_workers=args.workers) as pool:
        futs = [pool.submit(check, n, u, args.timeout, code) for n, u, code in targets]
        for fut in as_completed(futs):
            res = fut.result()
            if res["ok"]:
                print(f"OK   {res['name']:<10} {res['code']} {res['ms']}ms")
            else:
                failed += 1
                print(f"FAIL {res['name']:<10} {res['error']} {res['ms']}ms")
    return 1 if failed else 0


if __name__ == "__main__":
    sys.exit(main())
```

- 区分 `ConnectTimeout` 与 `ReadTimeout`；健康检查看状态码和业务 JSON 字段（如 `{"status":"UP","db":"UP"}`）而非仅 200；重试避免瞬时抖动误报；检查 HTTPS 证书有效期可加 `verify` 与 `ssl` 模块；上线后用 systemd timer/cron + 告警通道（钉钉/企业微信 Webhook/邮件）。
- 检查证书过期示例：

```python
import socket, ssl
from datetime import datetime, timezone

def cert_days_left(host, port=443):
    ctx = ssl.create_default_context()
    with socket.create_connection((host, port), timeout=5) as sock:
        with ctx.wrap_socket(sock, server_hostname=host) as ssock:
            cert = ssock.getpeercert()
    expire = datetime.strptime(cert["notAfter"], "%b %d %H:%M:%S %Y %Z").replace(tzinfo=timezone.utc)
    return (expire - datetime.now(timezone.utc)).days
```

### 4.5 文件备份与清理

```python
#!/usr/bin/env python3
"""backup_clean.py: tar backup a directory and remove expired archives"""
import argparse
import logging
import os
import shutil
import sys
import tarfile
import tempfile
import time
from datetime import datetime
from pathlib import Path

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger(__name__)


def backup(src: Path, dst: Path):
    dst.mkdir(parents=True, exist_ok=True)
    stamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    final = dst / f"{src.name}_{stamp}.tar.gz"
    fd, tmp_name = tempfile.mkstemp(prefix=".backup_", suffix=".tmp", dir=dst)
    os.close(fd)
    tmp = Path(tmp_name)
    try:
        with tarfile.open(tmp, "w:gz") as tf:
            tf.add(src, arcname=src.name)
        # 验证归档可读
        with tarfile.open(tmp, "r:gz") as tf:
            tf.getnames()
        os.replace(tmp, final)          # 原子改名
        log.info("backup ok: %s (%.1f MB)", final, final.stat().st_size / 1024 / 1024)
        return final
    except Exception:
        log.exception("backup failed")
        tmp.unlink(missing_ok=True)
        raise


def cleanup(dst: Path, prefix: str, keep_days: int, dry_run: bool):
    cutoff = time.time() - keep_days * 86400
    removed = 0
    for p in dst.glob(f"{prefix}_*.tar.gz"):
        if p.is_file() and p.stat().st_mtime < cutoff:
            log.info("%s expired backup: %s", "[dry-run]" if dry_run else "remove", p)
            if not dry_run:
                p.unlink()
            removed += 1
    return removed


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--src", type=Path, required=True)
    ap.add_argument("--dst", type=Path, required=True)
    ap.add_argument("--keep-days", type=int, default=7)
    ap.add_argument("--dry-run", action="store_true")
    args = ap.parse_args()
    if not args.src.is_dir():
        log.error("source is not a directory: %s", args.src)
        return 2
    try:
        if not args.dry_run:
            backup(args.src, args.dst)
        removed = cleanup(args.dst, args.src.name, args.keep_days, args.dry_run)
        log.info("cleanup done, expired=%d", removed)
        return 0
    except Exception:
        log.exception("job failed")
        return 1


if __name__ == "__main__":
    sys.exit(main())
```

- 要点：备份写临时文件→校验→`os.replace` 原子落盘；用 `Path.glob` 精确匹配并只删普通文件；支持 dry-run；空间检查（`shutil.disk_usage`）不足提前失败；跨主机备份用 `rsync`/对象存储（boto3）并保留异地副本；删除操作务必锚定目录（`p.resolve().is_relative_to(dst.resolve())` 3.9+）防路径穿越。
- 清理旧日志示例：按 mtime 删除 `*.log`、超过 N 天的文件，跳过正在写入的文件（或先 gzip 再删）；避免删 `.git`/挂载点等。

### 4.6 调用 API 上报监控

```python
#!/usr/bin/env python3
import logging
import os
import requests

log = logging.getLogger(__name__)

def report(payload: dict, url: str, token: str | None = None) -> bool:
    headers = {"Content-Type": "application/json", "User-Agent": "ops-agent/1.0"}
    if token:
        headers["Authorization"] = f"Bearer {token}"
    for attempt in range(1, 4):
        try:
            r = requests.post(url, json=payload, headers=headers, timeout=(3, 5))
            if r.status_code in (200, 201, 202, 204):
                return True
            log.warning("report attempt %d failed: HTTP %s %s", attempt, r.status_code, r.text[:200])
        except requests.RequestException as e:
            log.warning("report attempt %d error: %s", attempt, e)
    return False

if __name__ == "__main__":
    payload = {"host": os.uname().nodename, "metric": "disk_usage", "value": 78.5, "ts": int(time.time())}
    if not report(payload, "https://monitor.example.com/api/v1/report", os.getenv("MONITOR_TOKEN")):
        logging.error("report failed")
        raise SystemExit(1)
```

- 企业微信/钉钉机器人 Webhook 也是 POST JSON，注意签名/加签与频率限制（每分钟 20 条）；失败本地缓存补报；超时与重试（幂等；上报接口要可去重）；token 放环境变量/密钥管理，不进代码仓库；HTTPS 校验证书。
- 若使用 Prometheus，脚本输出 textfile 指标（参考 Shell 章节），或暴露 HTTP `/metrics` 端点（`prometheus_client`）。

### 4.7 检查 Nginx 配置中重复/无效 server_name（文本解析示例）

```python
import re
from collections import defaultdict
from pathlib import Path

def find_duplicate_server_names(conf_dir="/etc/nginx/conf.d"):
    names = defaultdict(list)
    pat = re.compile(r"^\s*server_name\s+([^;]+);")
    for p in Path(conf_dir).glob("*.conf"):
        for lineno, line in enumerate(p.read_text(encoding="utf-8", errors="replace").splitlines(), 1):
            m = pat.match(line)
            if not m:
                continue
            for name in m.group(1).split():
                if name.startswith("_") or name == "localhost":
                    continue
                names[name].append(f"{p.name}:{lineno}")
    return {k: v for k, v in names.items() if len(v) > 1}

if __name__ == "__main__":
    dups = find_duplicate_server_names()
    for name, locs in dups.items():
        print(f"{name}: {', '.join(locs)}")
```

- 生产用 `nginx -T` 展开配置再解析，避免 include/嵌套遗漏；`nginx -t` 做语法校验；修复前备份并 reload（`nginx -s reload`）。

## 5. 错误处理与工程实践

- **脚本入口统一**：`main()` 返回退出码，`if __name__ == "__main__": raise SystemExit(main())`；捕获异常记录堆栈并返回非零，`KeyboardInterrupt` 返回 130。
- **日志而非 print**：用 `logging`（级别、时间、模块），输出到 stderr 或文件；敏感信息脱敏（密码、token、cookie）。
- **配置外置**：argparse 命令行参数 + 环境变量 + 配置文件（JSON/YAML/INI），不在代码硬编码主机/密码/阈值；密钥用环境变量或 secret 管理。
- **超时与重试**：所有网络调用设 `timeout`；`requests` 用 `Retry`/`urllib3` 或手写指数退避 + 抖动；仅对幂等操作重试（GET、上传覆盖）；不要重试 4xx。
- **资源管理**：`with` 管理文件/socket/连接/session；`ThreadPoolExecutor` 用上下文管理器等待结束；关闭 paramiko client。
- **异常设计**：捕获具体异常；日志包含上下文（host、url、attempt）；错误不静默；批量任务汇总成功/失败并返回非零；区分可重试错误与永久错误。
- **幂等与原子**：写文件用临时文件 + `os.replace`；操作前检查状态；重跑安全；并发用锁文件（`fcntl.flock`）防重叠：

```python
import fcntl
with open("/var/lock/myjob.lock", "w") as lf:
    try:
        fcntl.flock(lf, fcntl.LOCK_EX | fcntl.LOCK_NB)
    except BlockingIOError:
        raise SystemExit("another instance is running")
    run_job()
```

- **安全**：不 `eval`/`exec` 用户输入；`subprocess` 用参数列表；不 `pickle.load` 不可信数据；临时文件用 `tempfile`；文件权限（`umask 0o027`）；日志不打印密钥；`requests` 不关闭证书验证。
- **可观测**：退出码语义化、结构化输出（JSON）、执行耗时、关键计数写入日志；接入监控告警。
- **测试与静态检查**：`pytest` 单元测试（mock `requests`/`subprocess`）、`ruff`/`flake8`、`mypy` 类型检查、`python3 -m py_compile`。
- **部署**：cron/systemd timer 定时执行；脚本用虚拟环境绝对路径解释器（`/opt/app/.venv/bin/python /opt/app/check.py`），cron 中显式 PATH；日志用 logrotate 或日志库轮转。

### 性能小技巧

- 大文件逐行迭代，不 `read()` 全部；流式 `requests(..., stream=True)`。
- 用生成器/推导式代替手写循环 append；`collections.Counter/defaultdict/deque`。
- 成员判断用 `set`/`dict`（O(1)）而非 `list`（O(n)）；批量查重先建 set。
- 频繁拼接字符串用 `"".join(list)`，不要在循环里 `s += x`。
- 正则预编译；文本处理首选 `re`/`str` 方法，复杂解析可用 `csv`/`json` 而不是切字符串。
- IO 密集用线程池/`asyncio`，CPU 密集用进程池；避免在循环内创建连接/Session，复用连接。
- `functools.lru_cache` 缓存纯函数结果；`__slots__` 减少对象内存；大列表用生成器。
- 批量执行外部命令优先一次处理多文件（`subprocess` 传多参数）减少 fork 开销；避免在 Python 中实现本可由 `awk`/`grep` 高效处理的海量文本循环（但注意管道开销权衡）。
- 用 `time.perf_counter()`/`monotonic()` 做微基准；`cProfile` 定位热点。
- 使用 `gzip`/`zlib` 压缩大文本传输/存储；批量写入用缓冲（文件对象自带缓冲；数据库用 `executemany`、批量提交）。

## 6. 高频面试题（带答案）

**Q1：Python 的 GIL 是什么？对运维脚本有什么影响？**
GIL（全局解释器锁）保证同一时刻只有一个线程执行 Python 字节码，CPython 中用于保护内存管理引用计数等。影响：CPU 密集型多线程无法利用多核，应使用多进程（`multiprocessing`/`ProcessPoolExecutor`）或 C 扩展/NumPy 释放 GIL 的库；IO 密集（网络、磁盘、SSH/HTTP 等待）会在 IO 时释放 GIL，多线程仍有效。Python 3.13 提供实验性 free-threaded 构建，暂无 GIL 默认仍存在。

**Q2：列表与元组的区别？**
list 可变、支持增删改、开销略大、不能做 dict key；tuple 不可变、更省内存、可做 dict key/集合元素、可表示固定结构（如返回多值），解包更快。需要不可变数据或常量集合用 tuple，否则 list。

**Q3：字典的底层与特性？**
Python 3.7+ 哈希表实现并保持插入顺序；通过 hash(key) 定位，冲突用开放寻址探测；平均 O(1) 查找/插入/删除。key 必须可哈希（不可变：int/str/tuple/frozenset；list/dict 不可）。Python 3.6+ dict 紧凑设计内存更省。`get` 不存在返回 None（可给默认）；直接 `d[k]` 不存在抛 KeyError。遍历时不能修改字典大小（会 RuntimeError），需 `list(d.keys())` 或新建字典。

**Q4：list 和 set 查找性能？**
list 线性查找 O(n)；set/dict 基于哈希平均 O(1)。去重 `set(list)`；但 set 无序、元素需可哈希。去重保序可用 `list(dict.fromkeys(seq))`。

**Q5：`is` 与 `==` 的区别？**
`==` 比较值相等（调用 `__eq__`），`is` 比较对象身份（是否为同一内存对象，`id()` 相同）。小整数/字符串驻留可能让 `is` 偶然为真，但不可依赖；判断 `None` 用 `is None`；判断相等用 `==`。

**Q6：浅拷贝与深拷贝？**
浅拷贝（`copy.copy`、`list[:]`、`list(x)`、`dict.copy`）只复制最外层容器，内部嵌套的可变对象仍共享引用，修改嵌套对象会互相影响；深拷贝（`copy.deepcopy`）递归复制所有嵌套对象，互不影响（处理循环引用；不可变对象可能复用）。赋值 `b = a` 只是增加引用，不是拷贝。示例：`a = [[1]]; b = a[:]; b[0].append(2)` → a 也变 `[[1,2]]`；deepcopy 则不受影响。

**Q7：装饰器是什么？写一个计时装饰器。**
装饰器是接收函数并返回新函数的高阶函数，用于在不改原函数代码的前提下增强功能（日志、计时、重试、鉴权、缓存）。执行时机：定义时被装饰（`@deco` 等价 `func = deco(func)`）。示例：

```python
import functools, time

def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__} took {time.perf_counter() - start:.4f}s")
    return wrapper

@timer
def work(n):
    time.sleep(n)
```

带参数装饰器需要三层：`def retry(times=3): def deco(func): def wrapper(...): ... return wrapper; return deco`。

**Q8：可变默认参数陷阱？**
`def f(a=[]): a.append(1); return a` 每次调用共享同一个列表对象，会累积。默认值在函数定义时求值一次。正确写法：`def f(a=None): if a is None: a = []`。

**Q9：异常处理最佳实践？**
捕获具体异常；不要裸 except；不要静默吞异常；用 `logging.exception` 保留堆栈；`finally` 做资源清理（或 `with`）；`raise ... from e` 保留异常链；`try` 块尽量小；异常用于异常情况而非流程控制；自定义业务异常继承 Exception；脚本顶层捕获后返回非零退出码。`except Exception as e: raise` 可记录后继续上抛；`else` 在无异常时执行；`finally` 一定执行（即使 return）。

**Q10：`__init__` 和 `__new__` 区别？**
`__new__` 创建实例（返回实例对象，类方法/静态方法语义），`__init__` 初始化实例（无返回值，返回非 None 会报错）。一般只重写 `__init__`；不可变类型子类化/单例/元类场景用 `__new__`。

**Q11：迭代器与生成器区别？**
可迭代对象实现 `__iter__`；迭代器同时实现 `__iter__` 和 `__next__`；生成器是用 `yield` 的函数，自动实现迭代器协议，惰性求值、节省内存、可暂停恢复。生成器表达式 `(x for x in ...)`；`yield from` 委托。

**Q12：Python 垃圾回收机制？**
引用计数为主（对象引用为 0 立即回收，但无法处理循环引用）；分代垃圾回收（三代，0/1/2，基于阈值触发）处理循环引用；`gc` 模块；可用 `gc.collect()`；内存泄漏排查 `tracemalloc`/`objgraph`/`psutil`。

**Q13：`subprocess.run` 和 `Popen` 区别？**
`run` 是高层封装，等待命令结束并返回 `CompletedProcess`，适合一次性命令；`Popen` 启动子进程不阻塞，可交互读写 stdin/stdout、流式读取输出、并发管理多个进程，需 `wait()`/`communicate()` 并注意管道死锁。都要设 `timeout`（Popen 用 `communicate(timeout=)` 或 `wait(timeout=)`）。`os.system` 不安全、`shell=True` 有注入风险。

**Q14：如何在 Python 中安全地执行带用户输入的 shell 命令？**
用参数列表 `subprocess.run(["ls", user_path])`，不拼字符串；必要时 `shlex.quote`，但优先列表；校验/枚举输入；避免 `shell=True`；不 `eval`/`exec`；限制权限运行；日志记录执行内容。

**Q15：多线程、多进程、协程如何选？**
IO 密集且需要等待网络/磁盘 → 多线程（ThreadPoolExecutor）或 asyncio；CPU 密集 → 多进程；大量并发 HTTP → asyncio+aiohttp 或线程池 + requests；简单批量 SSH → 线程池 + paramiko；CPU 核数少进程不要开太多（`os.cpu_count()`）；无共享状态最安全。

**Q16：`requests` 如何设置重试与超时？**
`timeout=(connect, read)` 必须设；用 `requests.Session` + `HTTPAdapter(max_retries=Retry(...))` 或 urllib3 Retry 处理连接/状态码重试；业务层对幂等请求做指数退避+抖动；不要在非幂等 POST 上盲目重试；记录重试次数与最终失败。

**Q17：如何读取大文件（10GB）而不爆内存？**
`for line in f` 逐行；二进制 `f.read(chunk_size)` 循环；`mmap`（随机访问）；生成器管道处理；避免 `read()`/`readlines()` 全量；统计用流式累加或外部 `sort`/`awk`；多进程分片（按字节偏移，注意行边界）。

**Q18：`list.sort()` 与 `sorted()` 区别？**
`list.sort()` 原地排序返回 None；`sorted()` 返回新列表，可用于任意可迭代对象；两者都稳定排序、Timsort，可用 `key` 和 `reverse`；`key` 函数只调用一次/元素（DSU）。

**Q19：`*args` 和 `**kwargs` 是什么？**
用于接收任意数量位置/关键字参数，函数内分别是 tuple 和 dict；调用时 `*` 解包序列、`**` 解包字典；`def f(a, b=1, *args, c=2, **kwargs)` 中 c 为仅关键字参数。

**Q20：`with` 原理？**
上下文管理器协议：`__enter__` 返回资源（as 绑定），`__exit__(exc_type, exc_val, tb)` 无论如何都会调用，返回 True 可抑制异常。`contextlib.contextmanager` 可用生成器写上下文管理器；`contextlib.ExitStack` 动态管理多个资源。

**Q21：怎么写一个简单的守护/重试脚本保证只运行一个实例？**
文件锁 `fcntl.flock` 非阻塞加锁，失败退出；或 PID 文件 + 检查进程存活；配合 `signal.SIGTERM` 处理器优雅退出清理资源；生产用 systemd（`Restart=always`、`Type=simple`）管理守护。

**Q22：`is None` 和 `== None` 区别？**
`is None` 比较身份，None 是单例，速度更快且不受自定义 `__eq__` 影响；PEP 8 推荐 `is None` / `is not None`。

**Q23：`bytes` 与 `str` 区别？**
str 是 Unicode 文本，bytes 是原始字节序列；互相转换用 `encode("utf-8")`/`decode("utf-8")`；文件/网络读写注意编码（`requests` 的 `r.content` 是 bytes，`r.text` 自动解码、`r.encoding` 可能不准，可 `r.content.decode("utf-8")`）；`len(str)` 是字符数，`len(bytes)` 是字节数。

**Q24：Python 中如何判断进程/端口是否存在？**
端口：`socket.create_connection`；进程：读 `/proc/<pid>` 或 `subprocess.run(["pgrep", "-f", ...])`；`psutil.pid_exists(pid)` / `psutil.net_connections()`；服务：`systemctl is-active` 退出码。

**Q25：如何写入 JSON 配置文件而不损坏？**
读取→修改→写临时文件（同目录）→`json.dump(..., ensure_ascii=False, indent=2)`→`os.replace` 原子替换；写前备份；加文件锁防并发写；校验（加载回来）再替换；保留权限（`os.chmod` 与原来一致）。

## 7. 常见坑速查

- 可变默认参数、闭包晚绑定、`is` 比较值、`==` 比较 None。
- 文件未用 `with` 导致句柄泄漏；未指定 encoding 在不同 locale 下乱码。
- `subprocess` 用 `shell=True` 拼用户输入造成命令注入；未设 `timeout` 挂死；`capture_output` 超大输出占满内存。
- `requests` 没设 timeout 永久卡住；`verify=False` 关闭证书校验；循环内新建 Session 不复用连接。
- paramiko 未设 `timeout`/`banner_timeout` 连接挂起；未关闭 client；`AutoAddPolicy` 忽略主机密钥校验；`exec_command` 大输出管道阻塞（stdout/stderr 要读）。
- 多线程共享可变状态无锁导致计数错误；GIL 下用线程做 CPU 密集白白慢。
- 用 `datetime.now()` 存数据库/跨时区；`%b` 解析受 locale 影响。
- 写配置覆盖丢失权限/属组；非原子写入导致半截文件；`json.dump` 中文转义 `\uXXXX` 未设 `ensure_ascii=False`。
- 日志打印密码/token；`print` 代替日志导致无级别无时间。
- 用 `os.system` 而非 `subprocess`；`os.popen` 不关闭；`glob` 结果直接传 `os.remove` 前未校验。
- 删除路径拼接未校验（`../` 路径穿越）；`shutil.rmtree` 前未确认目录。
- cron 中用 `python` 而不是绝对路径 venv 解释器；依赖工作目录相对路径；无日志难以排查。
- 异常裸 `except:` 或 `except Exception: pass` 掩盖问题；错误后继续执行写脏数据。
- 浮点精度（金额用 Decimal）；整数除法 `1/2` 在 Py3 是 0.5 不是 0。
- 循环中 `list.remove`/遍历同时修改列表行为异常；用推导式或复制遍历。
- 超时重试未限制次数/无退避导致重试风暴；对非幂等接口重试产生重复副作用。
