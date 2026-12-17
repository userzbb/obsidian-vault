# Ansible 自动化运维

> 面向运维工程师校招面试整理：原理架构 + 配置语法 + 模块命令 + 实战示例 + 排错与优化 + 高频问答。  
> 适用版本：ansible-core 2.14+（Python 3.8+）；企业常用 ansible 9/10。

---

## 一、Ansible 架构与原理

### 1.1 核心特点

- **无代理（Agentless）**：被管节点不需要安装 Ansible 客户端，只要 SSH 可达、有 Python（通常 2.7/3.6+，现代要求 3.8+）即可。
- **基于 SSH + Python**：控制节点把模块代码通过 SSH 传到被管节点临时目录，执行后删除并返回 JSON 结果。
- **声明式 + 幂等**：描述目标状态（如“nginx 已安装并运行”），重复执行结果一致，不会重复做无意义变更。
- **推模式（Push）**：由控制节点主动推送配置（相对 SaltStack 默认 pull 模式）。
- **YAML 描述**：Playbook 用 YAML 编写，Jinja2 做模板与表达式。
- **无需数据库**：状态由每次执行实时采集（facts）驱动，不维护中央状态库。
- **编排能力强**：支持滚动（serial）、委托（delegate_to）、一次执行（run_once）、错误处理（block/rescue）、角色复用（roles/galaxy）。

### 1.2 架构组件

```
控制节点（Control Node）
 ├── ansible / ansible-playbook / ansible-galaxy / ansible-vault / ansible-doc 等 CLI
 ├── Inventory（主机清单，静态 ini/yaml 或动态插件脚本）
 ├── Playbook（YAML 任务编排）
 ├── Roles（可复用任务集合）
 ├── Modules（模块库，随 Ansible 安装）
 ├── Plugins（连接、过滤、查找、回调、vars 等插件）
 └── SSH/Paramiko/WinRM 连接
        │ SSH 通道
        ▼
被管节点（Managed Node）
 ├── Python 解释器
 ├── 临时目录 ~/.ansible/tmp 或 /tmp（执行模块时上传、执行、清理）
 ├── SSH 服务
 └── 实际系统资源（包、服务、文件、用户…）
```

### 1.3 一次任务执行流程

1. 解析 inventory，确定目标主机与组变量、主机变量。
2. 解析 playbook，加载 play、roles、vars、handlers。
3. 对目标主机建立 SSH 连接（可复用 ControlPersist），收集 facts（默认开启 `gather_facts`，可关闭以提速）。
4. 评估 `when`、循环、变量模板，生成实际命令参数。
5. 把所选模块（如 `ansible.builtin.yum` 对应 `yum.py`/`dnf.py`）打包为 Python 脚本（AnsiballZ zip），通过 SSH 上传到临时目录。
6. 被管节点上执行 Python 脚本，返回 JSON（changed、failed、ansible_facts、msg 等）。
7. 控制节点根据返回结果判断：失败则终止该主机（或按 `ignore_errors`/`rescue`/`any_errors_fatal` 策略）；changed 则触发手头 notify 的 handler。
8. 清理临时文件，写日志/回调输出。

关键理解：**Ansible 模块不是常驻服务**，而是临时推过去执行的脚本；“模块幂等”是模块内部实现的（例如 yum 模块先查询已装版本，已满足就返回 `changed=false`）。

### 1.4 连接方式

- 默认 `ssh` 连接插件（ControlPersist 复用连接，速度快）。
- 可选 `paramiko`（无 sshpass/特殊环境，慢）、`local`（本机）、`docker`、`winrm`/`psrp`（Windows）、`network_cli`（网络设备）。
- 常用选项：`ansible_host`、`ansible_port`、`ansible_user`、`ansible_password`、`ansible_ssh_private_key_file`、`ansible_ssh_common_args`、`ansible_python_interpreter`。

---

## 二、安装与配置

### 2.1 安装

```bash
# RHEL/Rocky
sudo dnf install -y ansible-core
# 或 pip（可控版本）
python3 -m pip install ansible==9.6.0
# Ubuntu
sudo apt update && sudo apt install -y ansible
# 验证
ansible --version
ansible localhost -m ping
```

### 2.2 ansible.cfg

查找顺序：`ANSIBLE_CONFIG` 环境变量 → 当前目录 `ansible.cfg` → `~/.ansible.cfg` → `/etc/ansible/ansible.cfg`。

```ini
[defaults]
inventory = ./inventory
remote_user = ops
private_key_file = ~/.ssh/id_ed25519
host_key_checking = False
retry_files_enabled = False
forks = 20
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400
stdout_callback = yaml
callbacks_enabled = timer, profile_tasks
log_path = /var/log/ansible/ansible.log
roles_path = ./roles:/etc/ansible/roles
interpreter_python = auto_silent
deprecation_warnings = True

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o PreferredAuthentications=publickey
control_path = /tmp/ansible-ssh-%%h-%%p-%%r
```

### 2.3 Inventory（静态清单）

默认 `/etc/ansible/hosts`，可以是 INI 或 YAML。

INI：

```ini
# 单主机
web1 ansible_host=192.168.10.11 ansible_user=ops
web2 ansible_host=192.168.10.12

# 组
[web]
web1
web2

[db]
db1 ansible_host=192.168.10.21 ansible_port=2222

# 子组
[web:children]
nginx
tomcat

[nginx]
nginx1
nginx2

# 组变量
[web:vars]
ansible_user=ops
http_port=8080

# 全局 vars（特殊组 all）
[all:vars]
ansible_ssh_common_args='-o StrictHostKeyChecking=no'

# 范围主机
[app]
app[01:10].example.com
app-prod-[a:c]

# 排除/组合
[prod:children]
web
db
```

YAML：

```yaml
all:
  vars:
    ansible_user: ops
    ansible_ssh_common_args: "-o StrictHostKeyChecking=no"
  children:
    web:
      hosts:
        web1:
          ansible_host: 192.168.10.11
        web2:
          ansible_host: 192.168.10.12
      vars:
        http_port: 8080
      children:
        nginx:
          hosts:
            nginx1:
    db:
      hosts:
        db1:
          ansible_host: 192.168.10.21
          ansible_port: 2222
```

```
# 主机范围写法还支持：
db-[01:03].example.com
web-[a:c].example.com
```

**inventory 常用主机/连接变量**：

| 变量 | 说明 |
| --- | --- |
| `ansible_host` | 实际 IP/域名（inventory 主机名可只作别名） |
| `ansible_port` | SSH 端口，默认 22 |
| `ansible_user` | 登录用户 |
| `ansible_password` | 密码（不建议明文，配合 vault） |
| `ansible_ssh_private_key_file` | 私钥路径 |
| `ansible_ssh_common_args` | 附加 ssh 参数，如跳板机 `-o ProxyCommand="ssh -W %h:%p bastion"` |
| `ansible_connection` | 连接类型：ssh/local/docker/winrm |
| `ansible_python_interpreter` | 指定被管节点 Python 路径 |
| `ansible_become` / `ansible_become_user` / `ansible_become_method` | 提权配置 |
| `ansible_shell_type` | shell 类型（sh/bash） |
| `inventory_dir` / `inventory_file` | 内置变量，指向清单路径 |

### 2.4 动态 Inventory

云主机/CMDB 主机频繁变化时，用动态 inventory 脚本或插件（`aws_ec2`、`gcp_compute`、`openstack`、`vmware_vm_inventory`、`cmdb` 自定义）。

脚本要求：可执行，支持 `--list`（返回 JSON 全量）和 `--host <name>`（返回单主机变量，较新版本可不实现）。

输出 JSON 结构：

```json
{
  "_meta": {
    "hostvars": {
      "web1": { "ansible_host": "10.0.0.11", "ansible_user": "ops" }
    }
  },
  "web": { "hosts": ["web1"], "vars": { "http_port": 80 } },
  "prod": { "children": ["web"] }
}
```

```bash
chmod +x inventory.py
ansible -i inventory.py all -m ping
# 配置文件或目录方式
ansible-inventory -i inventory/ --graph
ansible-inventory -i inventory/ --list
```

YAML 动态插件示例：

```yaml
# inventory/aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions: [ap-east-1]
filters:
  tag:Environment: prod
keyed_groups:
  - prefix: tag
    key: tags.Role
```

```INI
# ansible.cfg
[inventory]
enable_plugins = host_list, script, auto, yaml, ini, toml
```

### 2.5 组与变量目录布局

```
inventory/
├── hosts.ini              # 或 hosts.yml
├── group_vars/
│   ├── all.yml
│   ├── all/
│   │   └── vault.yml
│   ├── web.yml
│   └── prod.yml
├── host_vars/
│   └── web1.yml
└── 10-dynamic.py
```

- `group_vars/all` 对全部主机生效，`group_vars/web` 对 web 组生效；`group_vars/web/` 目录下所有文件也会被加载。
- 支持 `group_vars/prod/web.yml` 做环境+组分层（需开启 `group_vars` 下的目录结构，自动生效）。
- INI 清单中 `[web:vars]` 也可定义，但 YAML/目录形式更易维护且支持嵌套结构。

### 2.6 patterns（主机匹配模式）

```bash
ansible 'web' -m ping              # web 组
ansible 'web:db' -m ping           # 并集（web 或 db）
ansible 'prod:&web' -m ping        # 交集（prod 且 web）
ansible 'web:!web1' -m ping        # 差集（web 中排除 web1）
ansible 'web:&prod:!web1' -m ping
ansible '*' -m ping                # 所有
ansible '192.168.10.*' -m ping     # 通配
ansible '~/web[0-9]+/' -m ping     # 正则
ansible 'all:!db' -m ping
```

与 `--limit` 配合可进一步缩小范围。

---

## 三、ad-hoc 命令

格式：`ansible <pattern> -m <module> -a "<args>" [options]`。

```bash
# 连通性
ansible all -m ping
ansible all -m ping -i inventory.ini -u ops --private-key ~/.ssh/id_rsa

# 命令执行
ansible web -m command -a 'uptime'
ansible web -m shell -a 'ps -ef | grep nginx | wc -l'
ansible web -m shell -a 'df -h' -b              # become root

# 包管理
ansible web -m dnf -a 'name=nginx state=present'
ansible web -m yum -a 'name=nginx state=latest'

# 服务
ansible web -m systemd -a 'name=nginx state=started enabled=yes'

# 文件
ansible web -m file -a 'path=/data/app state=directory owner=ops mode=0755'
ansible web -m copy -a 'src=/tmp/a.conf dest=/etc/app/a.conf backup=yes'
ansible web -m lineinfile -a 'path=/etc/hosts line="10.0.0.1 db1"'

# 用户
ansible all -m user -a 'name=deploy shell=/bin/bash groups=wheel append=yes'

# 收集 facts 并查看
ansible web -m setup
ansible web -m setup -a 'filter=ansible_*memory*'
ansible web -m setup -a 'filter=ansible_distribution*'

# 调试
ansible web -m debug -a 'var=inventory_hostname'
ansible web -m debug -a 'msg="hello {{ inventory_hostname }}"'

# 从控制节点拷贝脚本执行
ansible web -m script -a 'check.sh'

# 重启
ansible web -m reboot
```

常用 ad-hoc 参数：

| 参数 | 说明 |
| --- | --- |
| `-i` | inventory 文件或目录 |
| `-u` | 远程用户 |
| `-b` / `--become` | 提权 |
| `-K` | 询问 sudo 密码 |
| `-k` | 询问 SSH 密码 |
| `-l` / `--limit` | 限制主机（支持 pattern） |
| `-m` | 模块名，默认 command |
| `-a` | 模块参数 |
| `-f` | 并发 forks |
| `-C` / `--check` | 检查模式，不实际变更 |
| `-D` / `--diff` | 展示文件差异 |
| `-v/-vv/-vvv/-vvvv` | 调试详细度 |
| `-e` | 额外变量 |
| `--list-hosts` | 只列出匹配主机 |
| `-T` / `--timeout` | SSH 超时 |

---

## 四、常用模块与参数

> 模块默认属 `ansible.builtin` 集合，可省略前缀；建议写全名避免歧义。`ansible-doc <module>` 查完整文档。

### 4.1 命令执行类

| 模块 | 特点 |
| --- | --- |
| `command` | 不经过 shell，不支持管道/重定向/通配/变量展开；安全，推荐优先 |
| `shell` | 经 `/bin/sh -c` 执行，支持管道、重定向、`&&`、通配；注意注入与幂等 |
| `raw` | 不经过 Python，直接 SSH 执行，用于无 Python 节点/网络设备/装 Python 之前 |
| `script` | 把控制节点脚本拷到远端执行 |
| `expect` | 交互式命令自动应答 |

```yaml
- name: 查看内核
  ansible.builtin.command: uname -r
  register: kernel

- name: 建目录并授权
  ansible.builtin.shell: |
    mkdir -p /data/app
    chown app:app /data/app
  args:
    chdir: /data
    creates: /data/app/.done

- name: 用 command 的 argv 避免引号问题
  ansible.builtin.command:
    argv:
      - systemctl
      - status
      - nginx
```

参数：`chdir`、`creates`、`removes`、`executable`、`stdin`、`warn`（旧）。`changed_when`、`failed_when` 控制幂等与结果判定。

### 4.2 文件类

**copy**

```yaml
- ansible.builtin.copy:
    src: files/app.conf
    dest: /etc/app/app.conf
    owner: app
    group: app
    mode: "0644"
    backup: yes
    force: yes
    validate: "/usr/sbin/nginx -t -c %s"
```

也支持 `content: "..."` 直接写内容；`remote_src: yes` 从被管节点自身拷贝；`directory_mode` 递归复制目录时目录权限。

**template**（Jinja2 渲染后复制到远端）

```yaml
- ansible.builtin.template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: "0644"
    backup: yes
    validate: "/usr/sbin/nginx -t -c %s"
  notify: reload nginx
```

**file**：创建文件/目录/链接、删除、改权限。

```yaml
- ansible.builtin.file:
    path: /data/app
    state: directory        # file/touch/directory/link/hard/absent
    owner: app
    group: app
    mode: "0755"
    recurse: yes
- ansible.builtin.file:
    src: /data/app/current-1.0
    dest: /data/app/current
    state: link
    force: yes
- ansible.builtin.file:
    path: /tmp/old.log
    state: absent
```

**lineinfile / blockinfile**

```yaml
- ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'
    state: present
    backup: yes
    validate: "/usr/sbin/sshd -t -f %s"
  notify: restart sshd

- ansible.builtin.blockinfile:
    path: /etc/hosts
    marker: "# {mark} ANSIBLE MANAGED BLOCK"
    block: |
      10.0.0.10 db1
      10.0.0.11 db2
    create: yes
    backup: yes
```

`lineinfile` 的 `insertafter`/`insertbefore`/`firstmatch`、`backrefs`（配合正则捕获回填）都是常用参数；注意 `backrefs` 在不匹配时默认不改且可 `state=absent`。

**其它文件类**：`stat`（获取状态寄存器）、`find`、`fetch`（从远端拉到本地）、`synchronize`（rsync）、`unarchive`、`archive`、`replace`、`assemble`、`mount`、`mount_facts`、`tempfile`、`ini_file`、`xml`、`blockinfile`。

```yaml
- ansible.builtin.stat:
    path: /etc/app/app.conf
  register: st
- ansible.builtin.debug:
    msg: "存在且是文件"
  when: st.stat.exists and st.stat.isreg
```

**mount**

```yaml
- ansible.posix.mount:
    path: /data
    src: 192.168.10.100:/data
    fstype: nfs
    opts: rw,noatime,vers=4.1
    state: mounted       # mounted/present/unmounted/absent
```

### 4.3 包管理

| 模块 | 适用系统 | 示例参数 |
| --- | --- | --- |
| `yum` / `dnf` | RHEL/CentOS/Rocky/Fedora | `name`, `state`, `enablerepo`, `disablerepo`, `update_cache`, `autoremove` |
| `apt` | Debian/Ubuntu | `name`, `state`, `update_cache`, `cache_valid_time`, `autoremove`, `purge` |
| `package` | 自动选择底层包管理器 | `name`, `state`（通用） |
| `pip` | Python 包 | `name`, `state`, `executable`, `virtualenv` |
| `npm` / `yarn` | 前端包 | `name`, `global`, `path` |
| `snap` / `flatpak` | 对应生态 | |

```yaml
- ansible.builtin.dnf:
    name:
      - nginx
      - curl
      - "{{ packages }}"
    state: present
    enablerepo: epel
    update_cache: yes
  become: true
```

`state`：present（已安装）、latest（升级到最新）、absent（卸载）。注意不要随便用 latest 导致不可复现。

### 4.4 服务与用户

**service / systemd**

```yaml
- ansible.builtin.systemd_service:   # 旧名 systemd
    name: nginx
    state: started          # started/stopped/restarted/reloaded
    enabled: yes
    daemon_reload: yes
    masked: no
```

`service` 模块兼容各 init 系统，`systemd` 支持 `scope=user`、`user`（rootless）、`daemon_reload`、`masked`。注意 handler 里用 `state: reloaded` 时服务未运行不会启动（会跳过）；可用 `when: not ...` 判断。

**user / group / authorized_key**

```yaml
- ansible.builtin.group:
    name: app
    gid: 1500
    state: present

- ansible.builtin.user:
    name: deploy
    uid: 1500
    group: app
    groups: wheel
    append: yes
    shell: /bin/bash
    home: /home/deploy
    create_home: yes
    password: "{{ 'StrongPass' | password_hash('sha512') }}"
    update_password: on_create
    state: present
    expires: -1

- ansible.posix.authorized_key:
    user: deploy
    key: "{{ lookup('file', 'files/deploy_id_rsa.pub') }}"
    state: present
    exclusive: no
```

**cron**

```yaml
- ansible.builtin.cron:
    name: "backup app"
    minute: "30"
    hour: "2"
    weekday: "*"
    user: root
    job: "/opt/scripts/backup.sh >> /var/log/backup.log 2>&1"
    state: present
    cron_file: /etc/cron.d/app-backup
    backup: yes
```

### 4.5 网络与其它

**uri**（HTTP 请求/健康检查）

```yaml
- ansible.builtin.uri:
    url: "http://127.0.0.1:8080/health"
    method: GET
    return_content: yes
    status_code: 200
    timeout: 5
    validate_certs: no
  register: health
  retries: 10
  delay: 3
  until: health.status == 200

- ansible.builtin.uri:
    url: "https://api.example.com/deploy"
    method: POST
    headers:
      Content-Type: "application/json"
      Authorization: "Bearer {{ token }}"
    body_format: json
    body:
      version: "{{ app_version }}"
```

**git**

```yaml
- ansible.builtin.git:
    repo: "git@git.example.com:ops/app.git"
    dest: /opt/app
    version: "{{ app_version }}"
    accept_hostkey: yes
    key_file: /home/ops/.ssh/id_ed25519
    force: yes
    depth: 1
  become: true
  become_user: app
```

**setup / debug / assert / fail / pause / wait_for / wait_for_connection / get_url / unarchive / fetch / reboot / service_facts / package_facts / uri / command**

```yaml
- ansible.builtin.setup:
    filter: "ansible_*_mb"
    gather_subset: ["!all", "min"]

- ansible.builtin.get_url:
    url: https://nginx.org/download/nginx-1.25.4.tar.gz
    dest: /tmp/nginx.tar.gz
    checksum: "sha256:xxxx"
    mode: "0644"

- ansible.builtin.assert:
    that:
      - ansible_memtotal_mb >= 2048
      - ansible_distribution == "Rocky"
    fail_msg: "主机不满足部署要求"
    success_msg: "校验通过"

- ansible.builtin.fail:
    msg: "不支持的系统：{{ ansible_distribution }}"
  when: ansible_distribution not in ['CentOS', 'Rocky', 'Ubuntu']

- ansible.builtin.wait_for:
    port: 8080
    host: 127.0.0.1
    timeout: 30
    delay: 2

- ansible.builtin.pause:
    seconds: 5
    prompt: "按回车继续"

- ansible.builtin.reboot:
    reboot_timeout: 600
    connect_timeout: 10
    test_command: "whoami"
```

**命令结果常用字段**：`rc`、`stdout`、`stdout_lines`、`stderr`、`changed`、`failed`、`skipped`、`ansible_facts`。

---

## 五、Playbook 语法

### 5.1 基本结构

```yaml
---
- name: 部署 Web 集群
  hosts: web
  become: true
  gather_facts: true
  vars:
    app_version: "1.2.0"
    http_port: 8080
  vars_files:
    - vars/common.yml
  vars_prompt:
    - name: deploy_env
      prompt: "部署环境(dev/prod)"
      private: false
  pre_tasks:
    - name: 预检查
      ansible.builtin.assert:
        that: ansible_memtotal_mb >= 1024
  roles:
    - common
    - role: nginx
      vars:
        nginx_port: "{{ http_port }}"
  tasks:
    - name: 安装包
      ansible.builtin.dnf:
        name: nginx
        state: present
    - name: 部署配置
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: reload nginx
  post_tasks:
    - name: 健康检查
      ansible.builtin.uri:
        url: "http://127.0.0.1:{{ http_port }}/health"
  handlers:
    - name: reload nginx
      ansible.builtin.systemd:
        name: nginx
        state: reloaded
```

### 5.2 任务关键字

| 关键字 | 作用 |
| --- | --- |
| `name` | 任务描述（重要，输出可读性） |
| `hosts` | play 目标主机/组 |
| `become` / `become_user` / `become_method` | 提权 |
| `gather_facts` | 是否收集 facts |
| `vars` / `vars_files` / `vars_prompt` | 变量定义 |
| `roles` | 引用角色 |
| `pre_tasks` / `tasks` / `post_tasks` | 阶段划分，pre 在 roles 前，post 在后 |
| `handlers` | 触发的处理任务 |
| `notify` | 任务 changed 时通知 handler |
| `tags` | 打标签，`--tags`/`--skip-tags` 选择性执行 |
| `when` | 条件判断，Jinja2 表达式，不需要 `{{ }}` |
| `loop` / `with_items` / `with_dict` / `with_fileglob` | 循环；`loop` 是新写法，`with_*` 旧写法仍兼容 |
| `register` | 保存任务结果到变量 |
| `ignore_errors` | 忽略失败继续（仍记录 failed） |
| `failed_when` / `changed_when` | 自定义失败/变更判定 |
| `block` / `rescue` / `always` | 错误处理与分组 |
| `delegate_to` / `delegate_facts` | 把任务委托给其他主机执行 |
| `run_once` | 只在一台主机执行一次 |
| `serial` | 滚动批次（数量或百分比） |
| `strategy` | linear（默认，所有主机同步步骤）/ free（各主机独立前进） |
| `any_errors_fatal` | 任一主机失败即中止全部 |
| `max_fail_percentage` | 允许失败比例，超过则中止 |
| `throttle` | 限制单任务并发数 |
| `until` / `retries` / `delay` | 重试循环 |
| `check_mode` / `diff` | 检查模式/差异输出 |
| `environment` | 设置任务环境变量 |
| `no_log` | 敏感任务不记录输出 |
| `async` / `poll` | 异步执行（长时间任务） |

### 5.3 条件 when 与循环 loop

```yaml
- name: 仅 Rocky 安装 epel
  ansible.builtin.dnf:
    name: epel-release
  when:
    - ansible_facts['os_family'] == 'RedHat'
    - ansible_facts['distribution_major_version'] is version('8', '>=')

- name: 多个条件（列表为且）
  ansible.builtin.debug:
    msg: "生产环境"
  when: env == 'prod' and inventory_hostname in groups['web']

- name: 跳过检查
  ansible.builtin.debug:
    msg: "存在"
  when: st.stat.exists | default(false)

- name: 循环安装
  ansible.builtin.dnf:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - curl
    - jq

- name: 字典循环
  ansible.builtin.user:
    name: "{{ item.key }}"
    groups: "{{ item.value.groups }}"
    state: present
  loop: "{{ users | dict2items }}"
  loop_control:
    label: "{{ item.key }}"
```

`loop` 下可使用 `item`；复杂结构可用 `loop_control.loop_var` 改名；`index_var` 获取索引；`pause` 控制每条延迟。

### 5.4 register、failed_when、changed_when

```yaml
- name: 检查 nginx 配置
  ansible.builtin.command: nginx -t
  register: nginx_test
  changed_when: false
  failed_when: nginx_test.rc != 0

- name: 判断服务是否在跑
  ansible.builtin.command: systemctl is-active nginx
  register: nginx_active
  changed_when: false
  failed_when: false

- name: 启动服务
  ansible.builtin.systemd:
    name: nginx
    state: started
  when: nginx_active.rc != 0

- name: 检查配置项
  ansible.builtin.shell: grep -q '^worker_processes auto' /etc/nginx/nginx.conf
  register: grep_res
  changed_when: false
  failed_when: false
```

注意 `command` 默认“只要 rc!=0 就 failed”，若预期非零要 `failed_when: false` 并自行判断。

### 5.5 handlers 与 notify

```yaml
handlers:
  - name: reload nginx
    ansible.builtin.systemd:
      name: nginx
      state: reloaded
```

- 只有在通知任务返回 `changed=true` 时才触发；同一 handler 多次 notify 只执行一次，且在所有任务结束后统一执行（按定义顺序）。
- handler 可用 `listen` 被多个名字触发：
  ```yaml
  handlers:
    - name: 重启服务
      ansible.builtin.systemd: { name: nginx, state: restarted }
      listen: "restart web"
  tasks:
    - ansible.builtin.template: { src: a.j2, dest: /etc/a }
      notify: "restart web"
  ```
- 强制触发：`meta: flush_handlers`；忽略失败：handler 也可 `ignore_errors`；失败会中断后续（除非 `force_handlers` 场景说明：默认主机失败则未执行的 handler 不执行？实际 Ansible 2.x 中失败后该主机的 handler 不再执行，需 `force_handlers = True`）。
- 常见坑：notify 名字必须与 handler name 完全匹配；任务 `changed_when: false` 则不会触发 handler。

### 5.6 tags

```yaml
- name: 安装软件
  ansible.builtin.dnf: { name: "{{ item }}", state: present }
  loop: [nginx, curl]
  tags: [install, packages]

- name: 部署配置
  ansible.builtin.template: { src: nginx.conf.j2, dest: /etc/nginx/nginx.conf }
  tags: [config]

- name: 启动
  ansible.builtin.systemd: { name: nginx, state: started, enabled: yes }
  tags: [service]
```

```bash
ansible-playbook site.yml --tags "install,config"
ansible-playbook site.yml --skip-tags "service"
ansible-playbook site.yml --list-tags
ansible-playbook site.yml --list-tasks
```

`tags: always` 始终执行；`roles` 上打标签会作用于角色内全部任务（但 `include` 动态包含需要额外注意）。

### 5.7 block / rescue / always

```yaml
tasks:
  - name: 部署应用
    block:
      - name: 拉代码
        ansible.builtin.git: { repo: "{{ repo }}", dest: /opt/app, version: "{{ ver }}" }
      - name: 构建
        ansible.builtin.command: make build
        args: { chdir: /opt/app }
      - name: 启动
        ansible.builtin.systemd: { name: app, state: restarted }
    rescue:
      - name: 记录失败
        ansible.builtin.debug:
          msg: "部署失败，执行回滚"
      - name: 回滚版本
        ansible.builtin.git: { repo: "{{ repo }}", dest: /opt/app, version: "{{ prev_ver }}", force: yes }
      - name: 重启旧版
        ansible.builtin.systemd: { name: app, state: restarted }
    always:
      - name: 清理临时目录
        ansible.builtin.file: { path: /tmp/app-build, state: absent }
```

- `rescue` 捕获 block 内任意任务失败；`always` 无论成败都执行。
- `rescue` 中任务失败会导致整体失败；若希望 block 失败但整体成功，可在 rescue 处理后正常结束（Ansible 会把 block 视为已恢复，不再标记失败）。

### 5.8 delegate_to、run_once、serial、strategy

```yaml
- name: 在负载均衡器上注册节点
  ansible.builtin.uri:
    url: "http://lb.example.com/api/register"
    method: POST
    body_format: json
    body: { host: "{{ inventory_hostname }}", port: 8080 }
  delegate_to: lb1
  run_once: true

- name: 从备份机拉取
  ansible.builtin.fetch:
    src: /var/log/app.log
    dest: "{{ inventory_hostname }}/app.log"
  delegate_to: backup1

- name: 滚动更新
  hosts: web
  serial: 2               # 或 "25%"
  max_fail_percentage: 0
  strategy: linear
  tasks: [...]
```

- `delegate_to: 127.0.0.1` 在本机执行任务；`delegate_to: localhost` 同义；`delegate_facts: true` 把 facts 赋给被委托主机。
- `run_once` 与 `delegate_to` 组合实现“只做一次”的集群级操作（如在 DB 初始化、LB 注册）。
- `serial` 按批次执行整个 play；一个批次全部成功进入下一批，适合滚动升级/避免全量中断；配合 `max_fail_percentage` 做灰度失败保护。
- `strategy: free` 让各主机不等同步、独立跑完，提速但 handler/flush 行为需注意；`linear` 默认逐步对齐；`host_pinned` 固定主机到 worker。
- 顺序执行单机：`serial: 1` 或 `strategy: linear` + `throttle`。

### 5.9 异步任务

```yaml
- name: 长时间任务
  ansible.builtin.command: /opt/scripts/rebuild.sh
  async: 3600
  poll: 10
  register: result

# poll: 0 表示提交后不等待，后续用 async_status 查询
- name: 发起
  ansible.builtin.command: /opt/scripts/rebuild.sh
  async: 3600
  poll: 0
  register: job
- name: 等待
  ansible.builtin.async_status:
    jid: "{{ job.ansible_job_id }}"
  register: job_result
  until: job_result.finished
  retries: 60
  delay: 10
```

---

## 六、变量

### 6.1 变量优先级（从低到高，Ansible 官方顺序，现代版本）

1. role defaults（`roles/x/defaults/main.yml`）
2. inventory file / script group vars
3. inventory group_vars（all → parent → child）
4. inventory host_vars
5. host facts / cached facts
6. play vars
7. play vars_prompt
8. play vars_files
9. role vars（`roles/x/vars/main.yml`）
10. block vars
11. task vars
12. include_vars
13. set_facts / registered vars
14. role params（角色调用时参数）
15. include params
16. extra vars（`-e`，最高，永远胜出）

> 记忆要点：defaults 最低，role vars 比 inventory 高，registered/set_fact 较高，`-e` 最高。不同资料版本略有差异，面试答“大致层级 + extra vars 最高 + role defaults 最低”即可。

### 6.2 变量定义位置

```yaml
# group_vars/all.yml
timezone: Asia/Shanghai
ntp_servers: [ntp.aliyun.com, time.cloudflare.com]
```

```yaml
# host_vars/web1.yml
nginx_worker_processes: 4
```

```yaml
# playbook
vars:
  app_port: 8080
vars_files:
  - vars/prod.yml
```

```yaml
# task 内
- ansible.builtin.set_fact:
    deploy_time: "{{ ansible_date_time.iso8601 }}"
    is_prod: "{{ env == 'prod' }}"
- ansible.builtin.include_vars:
    file: vars/{{ env }}.yml
```

变量命名：小写字母、数字、下划线，不以数字开头；避免与 facts 重名（如不要定义 `ansible_*` 内置名）。

### 6.3 变量引用与模板

- `{{ var }}`：YAML 中做 Jinja2 替换。
- `when` 条件不需要 `{{ }}`，直接写表达式；`loop` 需要 `{{ }}`（当传入变量名时）。
- 引用嵌套：`{{ ansible_facts['default_ipv4']['address'] }}`、`{{ hostvars[groups['db'][0]]['ansible_host'] }}`。
- 默认值：`{{ http_port | default(80) }}`。
- 注册变量：`{{ result.stdout }}`、`{{ result.stdout_lines }}`、`{{ result.rc }}`。
- `vars` 中嵌套引用会递归展开（需注意循环引用）。

### 6.4 facts 与 setup

facts 是 Ansible 自动采集的远端主机信息，常见：

| 变量 | 含义 |
| --- | --- |
| `ansible_hostname` / `ansible_fqdn` | 主机名 |
| `ansible_default_ipv4.address` | 默认网卡 IPv4 |
| `ansible_all_ipv4_addresses` | 所有 IPv4 |
| `ansible_distribution` / `ansible_distribution_version` / `ansible_os_family` | 发行版 |
| `ansible_kernel` | 内核 |
| `ansible_memtotal_mb` / `ansible_memfree_mb` | 内存 |
| `ansible_processor_vcpus` | vCPU 数 |
| `ansible_devices` | 磁盘信息 |
| `ansible_mounts` | 挂载点与容量 |
| `ansible_date_time` | 时间 |
| `ansible_env` | 环境变量 |
| `ansible_python_interpreter` | Python 路径 |

```bash
ansible web -m setup -a 'filter=ansible_default_ipv4'
ansible web -m setup -a 'gather_subset=network'
```

自定义 facts：
- 远端 `/etc/ansible/facts.d/*.fact`（INI/JSON/可执行脚本），通过 `ansible_local` 访问。
- 模块 `set_fact`：当前 play 内生效，优先级高于普通 vars。
- `cacheable: yes` 可将 set_fact 缓存（配合 fact_caching）。

```ini
# /etc/ansible/facts.d/app.fact
[app]
version=1.2.0
```
```yaml
- ansible.builtin.debug:
    msg: "{{ ansible_local.app.version }}"
```

`gather_facts: false` + 按需 `setup` 可显著提升大规模执行速度；`gathering = smart` + fact 缓存可避免重复采集。

---

## 七、Jinja2 模板与过滤器

### 7.1 模板示例

```jinja2
# templates/nginx.conf.j2
user  nginx;
worker_processes  {{ nginx_worker_processes | default('auto') }};
error_log  /var/log/nginx/error.log warn;
pid        /run/nginx.pid;

events {
    worker_connections  {{ nginx_worker_connections | default(1024) }};
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    sendfile      on;
    keepalive_timeout  65;
    server_tokens off;

    upstream app_backend {
{% for host in groups['app'] %}
        server {{ hostvars[host]['ansible_host'] | default(host) }}:{{ app_port | default(8080) }};
{% endfor %}
    }

    server {
        listen {{ http_port }};
        server_name {{ server_name }};
        location / {
            proxy_pass http://app_backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
        location /healthz {
            return 200 'ok\n';
        }
    }
}
```

模板内可用：`for`、`if`、`set`、`macro`、Jinja2 过滤器、Ansible lookups；注意 YAML/配置语法转义。

### 7.2 常用过滤器

| 过滤器 | 示例 | 说明 |
| --- | --- | --- |
| `default` | `{{ port \| default(80) }}` | 未定义时默认值 |
| `mandatory` | `{{ secret \| mandatory }}` | 未定义时报错 |
| `upper` / `lower` / `capitalize` / `title` / `trim` | | 字符串处理 |
| `replace` | `{{ name \| replace('_','-') }}` | 替换 |
| `regex_replace` | `{{ ip \| regex_replace('\\..*$','') }}` | 正则替换 |
| `split` | `{{ csv \| split(',') }}` | 切分 |
| `join` | `{{ list \| join(',') }}` | 拼接 |
| `length` / `count` | `{{ list \| length }}` | 长度 |
| `sort` / `unique` / `union` / `intersect` / `difference` | | 列表运算 |
| `flatten` | `{{ nested \| flatten }}` | 展平 |
| `first` / `last` / `min` / `max` | | 取值 |
| `select` / `reject` / `selectattr` / `rejectattr` / `map` | `{{ users \| selectattr('state','eq','active') \| list }}` | 过滤与映射 |
| `to_json` / `to_nice_json` / `to_yaml` / `to_nice_yaml` | `{{ data \| to_nice_json(indent=2) }}` | 序列化 |
| `from_json` / `from_yaml` | | 解析 |
| `b64encode` / `b64decode` | | Base64 |
| `hash` / `password_hash` / `md5` / `sha1` / `checksum` | `{{ 'pass' \| password_hash('sha512') }}` | 哈希 |
| `bool` | `{{ var \| bool }}` | 转布尔 |
| `int` / `float` / `string` | | 类型转换 |
| `ternary` | `{{ flag \| ternary('yes','no') }}` | 三目 |
| `dict2items` / `items2dict` | | 字典列表互转 |
| `combine` | `{{ base \| combine(override, recursive=True) }}` | 合并字典 |
| `quote` | `{{ path \| quote }}` | shell 转义 |
| `basename` / `dirname` / `splitext` | | 路径处理 |
| `ipaddr` / `ipv4` / `ipv6` | `{{ '192.168.1.10/24' \| ipaddr('network') }}` | IP 处理（ansible.netcommon/ansible.utils） |
| `sublist` / `batch` | | 列表切片/分批 |
| `human_readable` / `filesizeformat` | | 可读大小 |
| `to_datetime` / `strftime` | | 时间 |
| `comment` | `{{ lines \| comment('# ', postfix='') }}` | 加注释 |
| `regex_search` / `regex_findall` | | 正则提取 |

Lookup 插件（`lookup('file', '...')`、`env`、`pipe`、`template`、`vars`、`first_found`、`password`、`fileglob`、`sequence`）也在模板中常用。

### 7.3 Jinja2 技巧

```yaml
- name: 条件渲染行
  ansible.builtin.template:
    src: hosts.j2
    dest: /etc/hosts
```

```jinja2
{% for h in groups['db'] %}
{{ hostvars[h].ansible_host }} {{ h }}
{% endfor %}
{% if env == 'prod' %}
# production only
{% endif %}
{% set ip = hostvars[inventory_hostname]['ansible_default_ipv4']['address'] %}
```

- `{{ ansible_managed }}` 在模板顶部加“由 Ansible 管理，勿手动修改”注释。
- YAML 里值以 `{{` 开头时加引号，防止被解析成字典；包含冒号/特殊字符也加引号。
- 模板中访问可能不存在的变量用 `| default()`；`strict` 模式下未定义变量报错。
- 模板渲染失败常因缩进/变量未定义；用 `--check --diff -vv` 或 `ansible -m template --check` 调试。

---

## 八、Roles 与 Galaxy

### 8.1 角色目录结构

```
roles/
└── nginx/
    ├── defaults/main.yml       # 默认变量（最低优先级，易被覆盖）
    ├── vars/main.yml           # 角色变量（高优先级，一般不放可覆盖项）
    ├── tasks/main.yml          # 主任务入口
    ├── handlers/main.yml       # handler 定义
    ├── templates/              # Jinja2 模板
    ├── files/                  # 静态文件（copy 模块默认查找）
    ├── meta/main.yml           # 角色元数据与依赖
    ├── library/                # 自定义模块
    ├── module_utils/
    ├── filter_plugins/
    ├── lookup_plugins/
    └── tests/
        ├── inventory
        └── test.yml
```

`tasks/main.yml` 可 `include_tasks`/`import_tasks` 拆分：

```yaml
---
- name: 安装
  ansible.builtin.import_tasks: install.yml
  tags: [install]
- name: 配置
  ansible.builtin.import_tasks: config.yml
  tags: [config]
- name: 服务
  ansible.builtin.import_tasks: service.yml
  tags: [service]
```

`include_tasks`（运行时动态包含，可配合 loop/变量）vs `import_tasks`（解析时静态展开，tags/when 继承更直接，性能好）。`import_role` vs `include_role` 同理。

### 8.2 meta 与依赖

```yaml
galaxy_info:
  role_name: nginx
  author: ops
  description: Install and configure nginx
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: EL
      versions: ["8", "9"]
    - name: Ubuntu
      versions: ["22.04", "24.04"]
dependencies:
  - role: common
    vars:
      common_timezone: Asia/Shanghai
```

- 依赖先在当前角色前执行；默认不重复执行（`allow_duplicates: true` 可允许）。
- `meta/main.yml` 的 `dependencies` 若引用同一角色但不同参数，需注意重复执行默认跳过。

### 8.3 使用 role

```yaml
- hosts: web
  become: true
  roles:
    - common
    - role: nginx
      vars:
        nginx_port: 8080
      tags: [nginx]
      when: ansible_os_family == 'RedHat'
```

或 task 方式：

```yaml
tasks:
  - ansible.builtin.import_role:
      name: nginx
      vars:
        nginx_port: 8080
```

### 8.4 ansible-galaxy

```bash
# 搜索/安装/查看
ansible-galaxy role search nginx
ansible-galaxy role install geerlingguy.nginx -p ./roles
ansible-galaxy collection install community.general -p ./collections
ansible-galaxy collection install -r requirements.yml
ansible-galaxy list
ansible-galaxy role init myrole       # 生成角色骨架
ansible-galaxy collection init myns.mycol

# 本地打包
ansible-galaxy role build myrole -o /tmp
```

`requirements.yml`：

```yaml
roles:
  - name: geerlingguy.nginx
    version: 3.1.4
  - src: https://git.example.com/roles/common.git
    scm: git
    version: v1.0.0
    name: common
collections:
  - name: community.general
    version: ">=8.0.0"
  - name: ansible.posix
    version: "1.5.4"
```

离线环境：`ansible-galaxy collection download -r requirements.yml -p ./collections` 打包后拷贝安装。

### 8.5 ansible-vault

加密敏感变量/文件。

```bash
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
ansible-vault view group_vars/all/vault.yml
ansible-vault encrypt secrets.yml
ansible-vault decrypt secrets.yml
ansible-vault rekey secrets.yml
ansible-vault encrypt_string 'MySecret' --name 'db_password'
```

```bash
# 使用
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass
# 或 ANSIBLE_VAULT_PASSWORD_FILE 环境变量
```

最佳实践：`group_vars/all/vault.yml` 加密，`group_vars/all/vars.yml` 明文引用 `{{ vault_db_password }}`；vault 密码文件权限 600 且不进仓库；CI 中用环境变量/凭据注入。Vault 密码丢失后无法解密（只能穷举）。

---

## 九、ansible-playbook 常用参数

```bash
ansible-playbook site.yml
ansible-playbook -i inventory/prod site.yml -l web1
ansible-playbook site.yml --check                 # 干跑，不改动（模块需支持 check 模式）
ansible-playbook site.yml --check --diff          # 显示配置差异
ansible-playbook site.yml --diff
ansible-playbook site.yml -t install,config       # 仅执行指定 tags
ansible-playbook site.yml --skip-tags service
ansible-playbook site.yml -e "version=1.2.3 env=prod"
ansible-playbook site.yml -e @vars/prod.yml
ansible-playbook site.yml -l 'web:!web1'
ansible-playbook site.yml --limit @retry.txt      # 重试失败主机
ansible-playbook site.yml -C                     # 同 --check
ansible-playbook site.yml -D
ansible-playbook site.yml -v / -vv / -vvv / -vvvv
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-tasks
ansible-playbook site.yml --list-hosts
ansible-playbook site.yml --start-at-task "部署配置"
ansible-playbook site.yml --step                 # 每步确认
ansible-playbook site.yml --ask-become-pass
ansible-playbook site.yml --forks 50
ansible-playbook site.yml --private-key ~/.ssh/id_rsa -u ops
ansible-playbook site.yml -b
ansible-playbook site.yml --flush-cache
ansible-playbook site.yml --force-handlers
```

注意：
- `--check` 对 `command/shell` 等非幂等模块无效（会跳过）；`--diff` 对 `copy/template/lineinfile` 等有效。
- `--syntax-check` 只检查 YAML/playbook 基本语法，不验证变量是否定义。
- `-e @file.yml` 加载 YAML 变量文件；`-e key=value` 一定是字符串，需布尔/数字时用 `| bool`/`| int` 转换或在 JSON 形式传入 `-e '{"n": 2}'`。
- 重试文件默认在控制节点生成（旧版 `retry_files_enabled`）。

---

## 十、幂等性详解

### 10.1 什么是幂等

同一操作执行一次与执行多次结果相同，且第二次执行 `changed=false`。Ansible 模块通过“查询现状 → 与期望比较 → 仅在差异时变更”实现幂等。

### 10.2 幂等模块 vs 非幂等

- 幂等：`copy`、`template`、`file`、`lineinfile`、`blockinfile`、`yum/dnf/apt`、`service/systemd`、`user/group`、`cron`、`mount`、`git`、`uri`（GET 通常无副作用，POST 不一定）、`get_url`、`unarchive`、`pip`。
- 默认非幂等：`command`、`shell`、`raw`、`script`（每次都执行且若产生变化则报 changed）。
- `shell/command` 仍会汇报 `changed=true` 即使没改任何东西，导致 handler 被误触发。解决：
  - `changed_when: false`（只读查询类）
  - `creates` / `removes`（执行前检查文件是否存在，存在则跳过；最常用）
  - 自定义 `changed_when: "'already' not in result.stdout"` 或比较前后状态
  - 彻底改为幂等模块（`lineinfile` 替代 `sed -i`，`package` 替代 `yum install`）

### 10.3 creates / removes 示例

```yaml
- name: 初始化数据库（只跑一次）
  ansible.builtin.command:
    cmd: /opt/app/bin/init-db.sh
    creates: /var/lib/app/.initialized
  become: true

- name: 清理旧构建目录
  ansible.builtin.command: rm -rf /opt/app/build
  args:
    removes: /opt/app/build
```

`creates`：路径存在则跳过；`removes`：路径不存在则跳过。二者判断发生在执行前，会返回 `skipped` 或 `ok`（不发生变更）。

### 10.4 changed_when / failed_when 组合

```yaml
- name: 检查是否需要重启
  ansible.builtin.command: /opt/app/bin/check-config
  register: cfg
  changed_when: false
  failed_when: cfg.rc not in [0, 10]

- name: 需要时重启
  ansible.builtin.systemd:
    name: app
    state: restarted
  when: cfg.rc == 10
```

### 10.5 确保整个 playbook 幂等

1. 优先用专用模块，不滥用 shell。
2. 必须用 shell 时加 `creates`/`removes`/`changed_when`。
3. 配置文件用 template/copy，而不是 shell 追加 `>>`（会重复追加）。
4. 服务重启用 handler + notify，而非每次都 restart。
5. 创建资源支持 `state: present`、`force: no` 等幂等参数。
6. 避免依赖“上次执行结果”的临时文件路径没有清理判断。
7. 用 `--check --diff` 验证重复执行应 `changed=0`。

---

## 十一、错误处理与调试

### 11.1 错误处理手段

- `ignore_errors: yes`：忽略单个任务失败（但结果仍标 failed）；后续任务需用 `when` 判断。
- `failed_when`：重定义失败条件（如 `rc not in [0, 2]`）。
- `any_errors_fatal: true`：任一主机失败中止所有主机。
- `max_fail_percentage`：失败比例阈值。
- `block/rescue/always`：局部回滚/清理。
- `meta: end_host` / `end_play`：提前结束某主机或整个 play。
- `force_handlers: yes`：主机失败后仍执行已通知 handler。
- `ignore_unreachable: yes`：忽略不可达主机。
- `--limit @site.retry`：只重跑失败主机。
- `ansible_play_hosts` / `ansible_failed_task` / `ansible_failed_result`：rescue 中可用变量。

```yaml
- name: 失败时跳过剩余
  ansible.builtin.meta: end_host
  when: ansible_os_family != 'RedHat'

- name: 条件失败
  ansible.builtin.fail:
    msg: "磁盘不足: {{ ansible_mounts | selectattr('mount','eq','/') | map(attribute='size_available') | first }}"
  when: false
```

### 11.2 常见报错与排查

| 报错/现象 | 原因与处理 |
| --- | --- |
| `UNREACHABLE! ... Permission denied (publickey)` | 密钥/用户/权限不对；`ssh -vvv` 测试；`authorized_keys` 权限；`-u`/`--private-key` |
| `Host key verification failed` | known_hosts 校验；首次连接用 `host_key_checking=False` 或 `ssh-keyscan` |
| `sudo: a password is required` | become 需要密码：`-K` 或配 NOPASSWD sudoers；`become_ask_pass` |
| `Missing sudo password` | 同上 |
| `MODULE FAILURE` / `/usr/bin/python: not found` | 远端无 Python 或路径不对：装 python3，设 `ansible_python_interpreter` |
| `Failure talking to yum: Cannot find a valid baseurl` | 源问题、无外网、repo 配置错误；检查网络/DNS/代理 |
| `No package matching 'xxx' found` | 仓库未启用（epel）、拼写、缓存旧；`update_cache`/`enablerepo` |
| `destination does not exist` / `Could not find or access` | `src` 路径相对角色 files/templates 或 playbook 目录；检查文件权限 |
| handler 没执行 | notify 名称不匹配、任务 changed=false、任务失败导致主机 handler 未跑（`--force-handlers`） |
| `ERROR! Vault format unhexlify error` / vault 解密失败 | vault 密码错误或文件损坏 |
| `to use the 'ssh' connection type with passwords, you must install sshpass` | 安装 sshpass 或用密钥 |
| YAML 语法错误 `mapping values are not allowed here` | 缩进/冒号/中文标点；`--syntax-check`；YAML 中 `{{ }}` 开头需引号 |
| `undefined variable` | 变量未定义/作用域不对/拼写；`| default()`；`-vvv` 查看 |
| 执行极慢/卡住 | 主机不可达超时、DNS 反解（`ANSIBLE_SSH_ARGS` 加 `-o ControlMaster=auto`，`UseDNS no`）、gather_facts 耗时长、forks 太小、pipelining 未开 |
| `Timeout (12s) waiting for privilege escalation prompt` | sudo 输出/提示符配置、become 用户 shell 问题 |
| `Cannot use 'become' with 'local' connection` | local 连接不能提权（一般无需） |
| `[WARNING]: sftp transfer mechanism failed` | 远端无 sftp，配置 `scp_if_ssh=True` 或装 openssh-sftp-server |
| 中文乱码/编码错误 | 远端 locale 非 UTF-8；任务设置 `LANG=C.UTF-8` 或在 Python 参数加编码 |
| `Insufficient permissions` 写文件失败 | 忘记 `become`、SELinux、目录属主；检查 `ls -lZ` |
| `Failed to connect to the host via ssh: Connection timed out` | 网络/安全组/端口/跳板机；`ansible -m ping` 逐台排查 |
| 任务每次都是 changed | 使用 shell 未设 changed_when；template 中有动态时间戳/随机内容；copy 源文件 mtime 变化（加 `force: no` 或 `checksum` 判断） |
| `No space left on device` on remote | 远端 /tmp 满，清理或设 `remote_tmp` |

调试技巧：

```bash
ansible-playbook site.yml -vvv
ansible-playbook site.yml --check --diff
ansible web -m setup -a 'filter=ansible_distribution*'
ansible-playbook site.yml --start-at-task "..."
ansible-playbook site.yml --step
ANSIBLE_DEBUG=1 ansible web -m ping   # 极端调试
# 检查语法/静态检查
ansible-lint site.yml
yamllint .
```

---

## 十二、性能优化

1. **关闭/缓存 facts**：`gather_facts: false` + 按需 `setup`；`fact_caching = jsonfile` 或 `redis`，`gathering = smart`；`fact_caching_timeout` 设置合理；`gather_subset` 只采集需要的（如 `!all,min`）。
2. **增大 forks**：`forks = 20~50`（受控制节点 CPU/内存/网络/远端并发限制；默认 5 太慢）。
3. **开启 pipelining**：`pipelining = True` 减少每次任务的 SSH 往返次数与临时文件；前提被管节点 `requiretty` 关闭且无 sudo 密码交互问题（需 `become` 配 NOPASSWD）。
4. **SSH 复用**：`ControlMaster=auto ControlPersist=60s`，避免每次重新握手；`-o PreferredAuthentications=publickey`；关闭 DNS 反解 `UseDNS no`；`ssh_args` 加 `-o Compression=yes` 视网络而定。
5. **策略选择**：`strategy: linear` 默认；大规模独立任务可 `free`；`serial` 批次别太小；`throttle` 控制并发保护目标。
6. **减少任务数与循环**：包安装用列表一次装多个而非 loop 单个；合并相关命令；避免每个文件一个 copy（用 synchronize 或 copy 目录）。
7. **异步执行**：长任务用 `async`/`poll: 0` + `async_status`。
8. **使用 roles + import_tasks** 而非过多 include（动态 include 有额外开销）。
9. **减少 delegate_to 到 localhost 的频繁操作**；批量数据在控制节点一次生成。
10. **控制输出**：`stdout_callback` 用 `yaml`/`minimal`；关闭 `log_path` 落盘或异步；`callbacks_enabled = profile_tasks` 找出慢任务。
11. **网络与代理**：跨机房分批、就近控制节点、跳板机复用。
12. **Ansible Runner / AWX 并发**：大规模用 AWX/Tower 分片，或 ansible-pull 反向拉取。
13. **升级 ansible-core**：新版本性能与模块质量更好（注意兼容性）。
14. **避免 `include_tasks` 在 loop 中反复解析**；静态 `import_tasks` 更高效。
15. **facts 缓存结合 `cacheable: yes`** 的 set_fact。

基准：100 台×简单任务，优化前可能 10 分钟，优化后 1 分钟内；瓶颈多在 SSH 握手与 facts 收集。

---

## 十三、SSH 密钥与 become（sudo）

### 13.1 密钥认证

```bash
# 控制节点生成密钥
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519 -C "ansible"
# 分发公钥
ssh-copy-id -i ~/.ssh/id_ed25519.pub ops@192.168.10.11
# 测试
ssh -i ~/.ssh/id_ed25519 ops@192.168.10.11
# 批量分发可用 ansible authorized_key 模块（需先用密码连接）
ansible all -m authorized_key -a "user=ops key='{{ lookup('file', '~/.ssh/id_ed25519.pub') }}'" -k -K
```

注意：`~/.ssh` 权限 700，`authorized_keys` 600，家目录不能被其他用户写；`sshd_config` 需 `PubkeyAuthentication yes` 且 `PermitRootLogin`/`AllowUsers` 符合策略。

### 13.2 become / sudo

- 默认 `become_method=sudo`；也可 `su`、`doas`、`pbrun` 等。
- 无密码 sudo：

```bash
# /etc/sudoers.d/ops
ops ALL=(ALL) NOPASSWD: ALL
# 或限制命令
ops ALL=(ALL) NOPASSWD: /usr/bin/systemctl, /usr/bin/dnf
```

- 有密码时：命令行 `-K`/`--ask-become-pass`，配置 `become_ask_pass = True`；或 ansible-vault 存密码变量 `ansible_become_password`。
- 不要使用 root 直接 SSH（安全基线要求普通用户 + sudo + 密钥）。
- 常见问题：sudoers 语法错误导致 sudo 全坏（用 `visudo` 校验）；`requiretty`（旧版 sudo 在无 TTY 时报错：注释 `Defaults requiretty`）；become 后环境变量丢失（用 `environment` 或 `become_flags`、`sudo -E`）。
- rootless / 非 root 用户执行：`become: true` 配合 `become_user: app` 切换。

---

## 十四、与其他配置管理工具对比

| 维度 | Ansible | SaltStack | Puppet | Chef |
| --- | --- | --- | --- | --- |
| 架构 | 无代理，SSH 推送 | Master-Minion（默认 pull，也可 SSH） | Master-Agent（pull，常驻） | Server + Client（pull，常驻） |
| 通信 | SSH | ZeroMQ（可选 RAET/SSH） | HTTPS（puppet agent 定时拉） | HTTPS |
| 依赖 | 远端 Python + SSH | 远端 salt-minion 服务 + Python | 远端 puppet agent + Ruby | 远端 chef-client + Ruby |
| 语言 | YAML + Jinja2 | YAML/SLS + Jinja | 自有 DSL（Puppet 语言） | Ruby DSL + 资源声明 |
| 执行模式 | push（主动） | 默认 pull（定期）+ salt-ssh | pull + 可 orchestration | pull + knife |
| 状态/数据库 | 无中央状态库 | Master 有事件总线/返回存储 | PuppetDB | Chef Server |
| 幂等 | 模块保证 | state 模块保证 | 资源声明保证 | 资源声明保证 |
| 大规模性能 | 中小规模优秀，超大规模需优化/AWX | 高并发消息队列，适合大规模 | 适合大规模、收敛稳定 | 适合大规模 |
| 学习成本 | 低（YAML，易上手） | 中 | 中高（DSL） | 高（Ruby） |
| 典型场景 | 配置管理、发布编排、临时批量操作 | 大规模自动化、远程执行 | 强合规/状态收敛 | 基础设施即代码 + 开发集成 |
| 编排能力 | Playbook 编排强（serial、delegate） | 有 orchestration | 较弱，需 Bolt | 中 |
| 商业化 | Red Hat AWX/Tower | VMware/Apache | Perforce/Puppet Enterprise | Progress Chef |

面试观点：Ansible 胜在**无代理、上手快、SSH 即可、适合混合云/设备/临时批量与发布编排**；短板是**推模式在超大规模下 SSH 连接与并发有瓶颈、实时状态收敛弱（不常驻，漂移不自愈）**；Salt/Puppet/Chef 的 agent pull 模式更适合持续收敛与超大规模。

---

## 十五、实战示例

### 15.1 批量安装并启动 nginx

```yaml
---
- name: 安装并启动 nginx
  hosts: web
  become: true
  gather_facts: true
  vars:
    nginx_port: 80

  tasks:
    - name: 安装 nginx
      ansible.builtin.dnf:
        name: nginx
        state: present
      when: ansible_os_family == 'RedHat'

    - name: 安装 nginx (Debian)
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: yes
      when: ansible_os_family == 'Debian'

    - name: 写测试页
      ansible.builtin.copy:
        content: "OK {{ inventory_hostname }} {{ ansible_default_ipv4.address }}\n"
        dest: /usr/share/nginx/html/index.html
        mode: "0644"

    - name: 启动并开机自启
      ansible.builtin.systemd:
        name: nginx
        state: started
        enabled: yes
        daemon_reload: yes

    - name: 开放防火墙
      ansible.posix.firewalld:
        port: "{{ nginx_port }}/tcp"
        permanent: yes
        immediate: yes
        state: enabled
      when: ansible_facts['os_family'] == 'RedHat'

    - name: 健康检查
      ansible.builtin.uri:
        url: "http://127.0.0.1:{{ nginx_port }}/"
        status_code: 200
      retries: 5
      delay: 2
      until: result is succeeded
```

### 15.2 批量建用户并分发密钥

```yaml
---
- name: 创建运维用户并分发密钥
  hosts: all
  become: true
  vars:
    users:
      - name: deploy
        uid: 2001
        groups: wheel
        key: "{{ lookup('file', 'files/deploy.pub') }}"
      - name: monitor
        uid: 2002
        groups: ""
        key: "{{ lookup('file', 'files/monitor.pub') }}"
  tasks:
    - name: 创建用户
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.uid }}"
        groups: "{{ item.groups }}"
        append: yes
        shell: /bin/bash
        create_home: yes
        state: present
      loop: "{{ users }}"
      loop_control:
        label: "{{ item.name }}"

    - name: 配置 sudo 免密（deploy）
      ansible.builtin.copy:
        dest: /etc/sudoers.d/deploy
        content: "deploy ALL=(ALL) NOPASSWD: ALL\n"
        mode: "0440"
        validate: "visudo -cf %s"
      when: item.name == 'deploy'
      loop: "{{ users }}"

    - name: 分发公钥
      ansible.posix.authorized_key:
        user: "{{ item.name }}"
        key: "{{ item.key }}"
        state: present
        exclusive: no
      loop: "{{ users }}"
      loop_control:
        label: "{{ item.name }}"
```

### 15.3 批量巡检并回收报告

```yaml
---
- name: 主机巡检
  hosts: all
  become: true
  gather_facts: true
  vars:
    report_dir: /tmp/ansible-reports

  tasks:
    - name: 采集磁盘
      ansible.builtin.command: df -hPT
      register: df_out
      changed_when: false

    - name: 采集内存
      ansible.builtin.command: free -m
      register: mem_out
      changed_when: false

    - name: 采集负载与运行时间
      ansible.builtin.command: uptime
      register: uptime_out
      changed_when: false

    - name: 列表监听端口
      ansible.builtin.shell: ss -lntup
      register: ss_out
      changed_when: false
      failed_when: false

    - name: 检查最近错误日志
      ansible.builtin.shell: journalctl -p err -n 20 --no-pager
      register: err_out
      changed_when: false
      failed_when: false

    - name: 汇总报告
      ansible.builtin.template:
        src: report.j2
        dest: "/tmp/report-{{ inventory_hostname }}.txt"
        mode: "0644"
      vars:
        report_time: "{{ ansible_date_time.iso8601 }}"

    - name: 回收报告到控制节点
      ansible.builtin.fetch:
        src: "/tmp/report-{{ inventory_hostname }}.txt"
        dest: "{{ report_dir }}/{{ inventory_hostname }}.txt"
        flat: no

    - name: 清理远端报告
      ansible.builtin.file:
        path: "/tmp/report-{{ inventory_hostname }}.txt"
        state: absent
```

`templates/report.j2`：

```jinja2
主机: {{ inventory_hostname }} ({{ ansible_default_ipv4.address }})
时间: {{ report_time }}
系统: {{ ansible_distribution }} {{ ansible_distribution_version }} 内核 {{ ansible_kernel }}
CPU: {{ ansible_processor_vcpus }} 核
内存: {{ ansible_memtotal_mb }} MB, 空闲 {{ ansible_memfree_mb }} MB

===== uptime =====
{{ uptime_out.stdout }}

===== free -m =====
{{ mem_out.stdout }}

===== df -hPT =====
{{ df_out.stdout }}

===== 监听端口 =====
{{ ss_out.stdout }}

===== 最近错误日志 =====
{{ err_out.stdout }}
```

执行：

```bash
ansible-playbook -i inventory/prod inspect.yml -f 20
ls /tmp/ansible-reports/
# 汇总成一张表
for f in /tmp/ansible-reports/*/*.txt; do echo "### $f"; head -5 "$f"; done
```

小技巧：只要内存/磁盘告警可用 `assert` 直接失败：

```yaml
- name: 根分区剩余不足 10% 告警
  ansible.builtin.assert:
    that:
      - (ansible_mounts | selectattr('mount','eq','/') | map(attribute='size_available') | first) / (ansible_mounts | selectattr('mount','eq','/') | map(attribute='size_total') | first) > 0.1
    fail_msg: "根分区空间不足"
```

### 15.4 用 template 生成配置

```yaml
- name: 生成应用配置
  hosts: app
  become: true
  vars:
    app_name: order
    app_port: 8080
    app_env: prod
    db_hosts: "{{ groups['db'] | map('extract', hostvars, 'ansible_host') | list }}"
  tasks:
    - name: 目录
      ansible.builtin.file:
        path: /etc/{{ app_name }}
        state: directory
        mode: "0755"
    - name: 渲染配置
      ansible.builtin.template:
        src: app.yml.j2
        dest: /etc/{{ app_name }}/app.yml
        mode: "0640"
        owner: app
        group: app
        validate: "/opt/{{ app_name }}/bin/config-check -c %s"
      notify: restart app
  handlers:
    - name: restart app
      ansible.builtin.systemd:
        name: "{{ app_name }}"
        state: restarted
```

```jinja2
# templates/app.yml.j2
# {{ ansible_managed }}
app:
  name: {{ app_name }}
  env: {{ app_env }}
  listen: 0.0.0.0:{{ app_port }}
  timezone: {{ timezone | default('Asia/Shanghai') }}
database:
  hosts:
{% for h in db_hosts %}
    - {{ h }}
{% endfor %}
  user: {{ vault_db_user | default('app') }}
  password: {{ vault_db_password }}
{% if app_env == 'prod' %}
logging:
  level: warn
  path: /var/log/{{ app_name }}/app.log
{% else %}
logging:
  level: debug
{% endif %}
```

### 15.5 Role 化重构

目录：

```
site.yml
roles/
└── nginx/
    ├── defaults/main.yml
    ├── handlers/main.yml
    ├── meta/main.yml
    ├── tasks/
    │   ├── main.yml
    │   ├── install.yml
    │   ├── config.yml
    │   └── service.yml
    ├── templates/nginx.conf.j2
    └── files/index.html
```

`site.yml`：

```yaml
---
- name: Web 节点
  hosts: web
  become: true
  roles:
    - role: nginx
      vars:
        nginx_port: 8080
        nginx_server_name: "web.example.com"
```

`roles/nginx/defaults/main.yml`：

```yaml
nginx_port: 80
nginx_server_name: localhost
nginx_worker_processes: auto
nginx_worker_connections: 1024
nginx_package: nginx
```

`roles/nginx/tasks/main.yml`：

```yaml
---
- ansible.builtin.import_tasks: install.yml
  tags: [nginx, install]
- ansible.builtin.import_tasks: config.yml
  tags: [nginx, config]
- ansible.builtin.import_tasks: service.yml
  tags: [nginx, service]
```

`install.yml`：

```yaml
---
- name: 安装 nginx
  ansible.builtin.package:
    name: "{{ nginx_package }}"
    state: present
```

`config.yml`：

```yaml
---
- name: 部署主配置
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    mode: "0644"
    backup: yes
    validate: "nginx -t -c %s"
  notify: restart nginx

- name: 部署首页
  ansible.builtin.copy:
    src: index.html
    dest: /usr/share/nginx/html/index.html
    mode: "0644"
```

`service.yml`：

```yaml
---
- name: 启动 nginx
  ansible.builtin.systemd:
    name: nginx
    state: started
    enabled: yes
    daemon_reload: yes
```

`handlers/main.yml`：

```yaml
---
- name: restart nginx
  ansible.builtin.systemd:
    name: nginx
    state: restarted
```

`meta/main.yml`：

```yaml
---
galaxy_info:
  role_name: nginx
  author: ops
  description: nginx role
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: EL
      versions: ["8", "9"]
dependencies: []
```

验证：

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
ansible-playbook site.yml   # 第二次应 changed=0
```

---

## 十六、高频面试题与答案

**Q1：Ansible 为什么不需要 agent？如何连接被管节点？**  
Ansible 默认使用 SSH 连接被管节点，把临时模块脚本通过 SSH 传到远端 Python 执行，执行完删除并返回 JSON。被管节点只需 SSH 服务与 Python，无需常驻 agent，因此接入简单、适合混合云、网络设备和临时批量。

**Q2：Ansible 一次任务执行流程？**  
解析 inventory 与 playbook → 建立 SSH 连接 → 收集 facts → 模板/条件求值 → 上传并执行模块（AnsiballZ）→ 返回 JSON → 判断 changed/failed → 触发 handler → 汇总输出。

**Q3：Ansible 的幂等性是什么？shell/command 如何幂等？**  
幂等是重复执行结果一致、第二次 changed=false。专用模块内部先检查现状再变更。shell/command 本身非幂等，可通过 `creates`/`removes` 跳过、`changed_when: false` 避免误报变更、`failed_when` 自定义失败条件，或把逻辑改成幂等模块。查询类任务应 `changed_when: false`。

**Q4：变量优先级？**  
从低到高大致：role defaults < inventory group_vars < inventory host_vars < facts < play vars/vars_files < role vars < block/task vars < include_vars < set_fact/register < role params < include params < extra vars(-e)。extra vars 最高，role defaults 最低。

**Q5：handlers 什么时候触发？为什么有时不执行？**  
只有任务 changed=true 且 notify 名称匹配时才触发；多个 notify 合并只执行一次；默认在所有任务结束后执行。不执行常见原因：任务 changed=false、notify 名称拼错、任务失败导致主机后续 handler 未执行（可 `--force-handlers`/`force_handlers: yes`）、被 notify 的是 handler 内的 name 不一致、`--tags` 跳过、handler 定义在错误位置。

**Q6：`include_tasks` 和 `import_tasks` 区别？**  
import 是静态解析时导入，tags/when 继承直接、性能好；include 是运行时动态导入，可配合 loop/变量动态决定加载什么，但 tags/when 需要显式传给 include 本身或内部任务。role 的 import_role/include_role 同理。

**Q7：`command` 和 `shell` 区别？**  
command 不经过 shell，不能使用管道、重定向、通配、`$VAR`，更安全且默认推荐；shell 通过 `/bin/sh -c` 执行，支持 shell 特性但需注意注入和幂等。无 shell 特性需求时用 command，需要管道等用 shell 并配 creates/changed_when。

**Q8：facts 是什么？如何加速？**  
facts 是 setup 模块采集的远端系统信息（OS、IP、内存、磁盘、环境等）。加速方式：`gather_facts: false` 按需采集；`gather_subset` 限定；`filter`；fact_caching（jsonfile/redis）+ `gathering=smart`；缓存超时合理。

**Q9：`--check` 和 `--diff` 的作用与限制？**  
`--check` 预测变更不改系统，支持 check 模式的模块才有效，command/shell 会被跳过；`--diff` 展示文件/配置差异，配合 `--check --diff` 做变更预演。不支持 check 的任务可能直接报错或跳过。

**Q10：如何做滚动发布和失败保护？**  
`serial: 2` 或 `serial: "25%"` 分批执行，配合 `max_fail_percentage` 限制失败比例，超过即停止；配合 `any_errors_fatal` 一批失败即中止；健康检查 validate/uri 在每批后验证；回滚用 block/rescue 或保留上一版本切换。

**Q11：delegate_to 和 run_once 的使用场景？**  
delegate_to 把任务交给另一台主机执行，如负载均衡器注册、在备份机拉日志、`delegate_to: localhost` 本地生成文件；run_once 让任务只在第一台主机执行一次，如数据库初始化、集群注册；二者常组合（`delegate_to: lb1` + `run_once: true`）。

**Q12：role 的 defaults 和 vars 区别？**  
defaults 是默认变量，优先级最低，允许 inventory/play/调用参数覆盖；vars 是角色内部固定变量，优先级高，通常用于不可覆盖的内部常量。对外可配置项放 defaults，内部实现细节放 vars。

**Q13：Ansible 如何管理敏感信息？**  
ansible-vault 加密变量文件/文件，执行时提供 vault 密码（--vault-password-file 或环境变量/CI 凭据）；敏感值放 `vault.yml`，明文引用 `vault_` 前缀变量；任务加 `no_log: true`；避免把密码写进 inventory/playbook/日志；使用 ansible-vault encrypt_string 内联加密。

**Q14：Ansible 性能如何优化？**  
forks 增大、pipelining 开启、SSH ControlPersist 复用、关闭/缓存 facts、gather_subset 精简、strategy/async 合理使用、减少任务与 loop、合并包安装、profile_tasks 定位慢任务、控制节点就近与升级版本、超大规模用 AWX 分片。

**Q15：动态 inventory 是什么？如何实现？**  
通过脚本/插件实时从云平台/CMDB 获取主机与分组。脚本需支持 `--list` 输出 JSON（`_meta.hostvars` + 组结构），可选 `--host`；也可用 yaml 插件（aws_ec2、openstack 等）。适合弹性伸缩、主机频繁变化环境，避免维护静态清单。

**Q16：playbook 中如何做错误处理与回滚？**  
`block/rescue/always`：rescue 做回滚、记录、清理；`ignore_errors` 忽略非关键错误；`failed_when` 自定义；`any_errors_fatal`/`max_fail_percentage` 控制熔断；`meta: end_host`；`--limit @retry` 重试失败主机。回滚最好依赖版本化制品和配置（git 版本、镜像 tag）并验证。

**Q17：`when` 和 `tags` 常见坑？**  
when 是 Jinja 表达式，不需要 `{{ }}`，列表表示 AND；引用未定义变量会报错，用 `default`；when 作用于 loop 每条还是整个任务需注意（默认整个任务，结合 loop 是对每个 item 判断）。tags 加在 include/role 上要注意继承；`always` 标签总执行；`--tags` 只跑匹配任务，前置变量准备任务可能被跳过导致变量未定义。

**Q18：become 原理与常见问题？**  
通过 sudo/su 等提权，默认 sudo。远端用户需有 sudo 权限，可配 NOPASSWD 或 `-K` 提供密码；失败常见于无 sudo 权限、需要密码未提供、sudoers 语法错误、requiretty、become_user 不存在、become_method 不匹配。

**Q19：Ansible 与 SaltStack/Puppet 的区别？**  
Ansible 无 agent、SSH push、YAML 易学；Salt 默认 master-minion 消息队列 pull，大规模并发强；Puppet 声明式 DSL、agent 常驻周期收敛、适合强合规；Chef Ruby DSL。Ansible 短板是超大规模 SSH 并发瓶颈和无常驻自愈；优势是接入轻、编排强、适合混合环境与发布。

**Q20：如何判断 playbook 执行结果？如何只重跑失败主机？**  
看 PLAY RECAP 的 ok/changed/unreachable/failed/skipped 统计；失败时可生成 retry 文件（旧版）或自行记录 `--limit @site.retry`；也可用 `--limit` 指定主机。`ansible-playbook --list-hosts` 确认目标。

**Q21：Ansible 如何做配置校验防止坏配置上线？**  
template/copy 的 `validate` 参数（如 `nginx -t -c %s`、`sshd -t -f %s`、`visudo -cf %s`），校验失败不覆盖目标文件；配合 handler 重启、健康检查和 block/rescue 回滚。

**Q22：`serial` 与 `forks` 的区别？**  
forks 是控制节点同时连接并执行任务的主机并发数；serial 是把 play 的主机分成批次，每批完成整个 play 再进入下一批（用于滚动发布/控制爆炸半径）。forks 影响单批内并行度，serial 影响批次大小。

**Q23：Ansible 怎么连 Windows 主机？**  
使用 winrm/psrp 连接插件（需在控制节点装 pywinrm），被管节点开启 WinRM；模块用 `ansible.windows.win_*`；认证可用用户名密码/NTLM/Kerberos/证书。注意 Linux 与 Windows 模块不通用。

**Q24：如何保证敏感任务不在日志泄露？**  
任务/play 加 `no_log: true`；vault 加密；密码变量通过 `-e @vault` 或 CI 注入；避免 debug 输出 `registered` 全量；检查 `log_path` 与回调输出；设置 `.gitignore` 排除明文密码文件。

**Q25：AD-HOC 与 playbook 如何选择？**  
临时一次性操作（查状态、批量重启、临时装包）用 ad-hoc；需要可复用、有顺序、有变量条件、有 handler、要版本管理、要团队协作的用 playbook/roles。生产变更应走 playbook + 代码评审 + CI。

---

## 十七、常见坑清单

- inventory 中主机名解析依赖 DNS/hosts，导致连接错主机；用 `ansible_host` 明确 IP，`--list-hosts` 核对。
- `ansible_user` 写成不存在用户或 root 密码登录被禁；确认密钥与 sudoers。
- `group_vars` 文件名必须与组名一致（含大小写/连字符）；放在 inventory 同级目录或 `ansible.cfg` 指定路径。
- `hosts: web` 与 inventory 组名大小写敏感；拼错时可能匹配为空而不报错（看 PLAY RECAP 是否为空）。
- YAML 缩进用 Tab 报错；`{{ }}` 值开头未加引号；冒号后缺空格；中文标点。
- `when` 中用了 `{{ }}` 导致 warning/错误（虽部分版本可容忍，规范不写）。
- `notify` 名称与 handler 不完全一致，或 handler 定义在 `tasks` 下而非 `handlers`。
- 任务每次都 changed：template 含时间戳、copy 未指定 mode 导致权限变化、shell 无 changed_when。
- `lineinfile` 正则写错导致每次追加一行；用 `regexp` 精准锚定并 `--check --diff` 验证。
- `copy` 的 `src` 相对路径按 playbook 所在目录还是 role 的 files 查找混淆；role 中放 `files/`，playbook 旁放 `files/`，或写绝对路径。
- handler 里 `state: reloaded` 在服务未启动时不会启动服务，应确保 service 任务已 started 或用 restarted。
- `become` 未加导致写文件/装包权限不足；`become` 全局开启后操作本地文件也提权，注意 `delegate_to: localhost` 的 become 设置。
- 用 `shell: sed -i` 改配置导致非幂等且难回滚；改用 `lineinfile`/`template`。
- 在 playbook 中写明文密码，提交到 git；应使用 vault。
- `-e` 传入的值都是字符串，`when: flag == true` 可能失败，用 `| bool` 或传 JSON。
- facts 中 `ansible_default_ipv4` 在某些只有 IPv6 或多网卡主机缺失；用 `default` 兜底或指定网卡。
- 大规模执行时本地 `/tmp` 写满（控制节点 remote_tmp 汇聚），设 `remote_tmp` 到合适路径并清理。
- 使用 `latest` 或未固定版本，导致环境不可复现。
- 控制节点 Python 版本与被管节点 Python 不兼容（旧系统 Python 2.7 已不受支持，需显式指向 python3）。
- `--check` 下 shell/command 被跳过或仍执行（取决于模块），不能完全等价于 dry-run。
- 在 loop 中使用 `register`，结果在 `results` 列表中，容易误用 `result.stdout`（应 `loop_var` + `results` 遍历）。
- `ignore_errors: yes` 后忘记检查结果，掩盖真正故障。
- 大量主机同时重启导致服务不可用，未用 `serial` 和健康检查。
- 使用 `firewalld` 模块但服务未运行，任务报错。
- `debconf` 交互阻塞 apt 安装（如 tzdata），需 `DEBIAN_FRONTEND=noninteractive` 环境变量或 `debconf` 模块预处理。
- SSH 首次连接 host key 提示导致 stuck/batch 失败；预置 known_hosts 或 `host_key_checking=False` 权衡安全。
- 控制节点时间不准，导致模板/证书/日志时间错误。
- 用 Ansible 直接改生产配置但无备份（`backup: yes` 可留历史）和无回滚方案。

---

## 十八、命令速查

```bash
# 基础
ansible --version
ansible all -m ping
ansible all --list-hosts
ansible-inventory --graph
ansible-inventory --list
ansible-config dump --only-changed
ansible-config view
ansible-doc -l | grep yum
ansible-doc dnf
ansible-doc -s copy

# 执行
ansible web -m shell -a 'uptime' -b
ansible web -m setup -a 'filter=ansible_mem*'
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff
ansible-playbook site.yml -l web1 -t config -e env=prod -vv
ansible-playbook site.yml --list-tasks --list-tags
ansible-lint site.yml

# 角色/集合
ansible-galaxy role init myrole
ansible-galaxy role install -r requirements.yml
ansible-galaxy collection install community.general
ansible-galaxy list

# Vault
ansible-vault create secrets.yml
ansible-vault edit secrets.yml
ansible-vault view secrets.yml
ansible-vault rekey secrets.yml
ansible-vault encrypt_string 'pass' --name 'db_pass'

# 排错
ansible web -m ping -vvv
ansible web -m command -a 'python3 --version'
ssh -vvv ops@host
ansible-playbook site.yml -vvv --start-at-task "配置"
```
