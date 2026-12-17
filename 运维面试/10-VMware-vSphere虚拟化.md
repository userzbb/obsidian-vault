# VMware vSphere 虚拟化

## 一、虚拟化基础概念

### 1.1 什么是虚拟化

虚拟化是通过 Hypervisor（虚拟机监控器）把物理硬件（CPU、内存、存储、网络）抽象成多个相互隔离的虚拟资源，每个虚拟机（VM）拥有虚拟 CPU、虚拟内存、虚拟磁盘、虚拟网卡，运行独立操作系统。核心价值：提高资源利用率、隔离、快速部署、高可用、容灾迁移、降低成本。

### 1.2 虚拟化分类

| 分类 | 说明 | 代表 |
| --- | --- | --- |
| 全虚拟化（Full） | Guest OS 无需修改，Hypervisor 通过二进制翻译/硬件辅助模拟特权指令 | VMware ESXi、KVM、Hyper-V |
| 半虚拟化（Para） | Guest OS 需修改，使用 hypercall 与 Hypervisor 协作，性能更高 | Xen PV、virtio 驱动（半虚拟化 I/O） |
| 硬件辅助虚拟化 | CPU 提供 VT-x/AMD-V、内存 EPT/NPT、I/O 使用 VT-d/IOMMU，全虚拟化性能接近物理机 | Intel VT-x、AMD-V、Intel VT-d |
| 操作系统级虚拟化 | 共享内核的容器 | Docker、LXC、Podman |
| 裸金属/Type 1 | Hypervisor 直接装在物理硬件上，性能好、安全，企业虚拟化主流 | ESXi、Xen、Hyper-V |
| 宿主型/Type 2 | Hypervisor 装在宿主 OS 上，适合开发测试 | VMware Workstation、VirtualBox、QEMU |

- Type 1（bare-metal）：ESXi 本身就是“OS”，直接管理硬件，管理界面在主机上，性能损耗低。
- Type 2（hosted）：依赖 Windows/Linux 宿主系统，通过应用运行，性能和稳定性不如 Type 1。
- 虚拟化层次：物理机 -> Hypervisor -> VM（Guest OS + 应用）。

### 1.3 关键术语

- Guest OS：虚拟机内操作系统。
- Host：运行 ESXi 的物理服务器。
- VMX/VMM：VMware 的虚拟机执行环境。
- VMkernel：ESXi 内核，负责硬件调度、网络、存储、vMotion 等。
- 虚拟硬件版本（VM hardware version / vmware-tools 版本）：决定 VM 可用的虚拟硬件能力，升级需关机，且无法降级。

## 二、vSphere 组件体系

### 2.1 核心组件

| 组件 | 作用 |
| --- | --- |
| ESXi | Type 1 Hypervisor，安装在每台物理主机上，提供计算、存储、网络虚拟化，管理 VM |
| vCenter Server | 集中管理平台，管理多个 ESXi 主机/集群，提供 HA、DRS、vMotion、权限、模板、监控、告警、Content Library、Update Manager 等 |
| vSphere Client | Web 管理界面（HTML5），通过 vCenter 或单机 ESXi 管理 |
| vSphere HA | 集群级高可用，主机故障时在其它主机自动重启 VM |
| vSphere DRS | 分布式资源调度，负载均衡与 VM 自动迁移 |
| vMotion | 运行中 VM 在不同主机间在线迁移（计算 + 内存状态），不中断业务 |
| Storage vMotion | 运行中 VM 的虚拟磁盘在不同 datastore 间在线迁移 |
| vSwitch（标准交换机） | 主机级虚拟交换机，每台主机独立配置 |
| vDS（分布式交换机） | vCenter 级虚拟交换机，跨主机统一配置与端口组 |
| Port Group 端口组 | 虚拟交换机上的逻辑端口集合，绑定 VLAN、策略、上行链路 |
| Datastore 数据存储 | VM 文件存储位置，可为 VMFS、NFS、vSAN、iSCSI、FC |
| Resource Pool 资源池 | 对集群 CPU/内存资源分层分配的容器，支持份额/预留/限制 |
| Cluster 集群 | 多台 ESXi 主机聚合，启用 HA/DRS/EVC/vSAN |
| Snapshot 快照 | 记录某一时刻 VM 磁盘与内存状态，用于回滚，非备份 |
| Template 模板 | 只读的 VM 模板，用于克隆部署 |
| Clone 克隆 | 完整复制或链接克隆（Linked Clone）VM |
| Content Library | 内容库，集中管理模板、ISO、OVA/OVF，可发布/订阅 |
| vSphere Update Manager（Lifecycle Manager） | 批量升级 ESXi 补丁/版本、VMware Tools、VM 硬件版本 |
| vSAN | 软件定义分布式存储，用主机本地磁盘组成共享存储 |
| NSX | 软件定义网络/安全（网络虚拟化） |
| vRealize / Aria | 云管理、运维监控、自动化平台（vROps/Aria Operations） |

### 2.2 vCenter 部署方式

- vCenter Server Appliance（VCSA）：基于 Photon OS 的 Linux 虚拟设备，推荐方式，通过部署向导安装（OVA），分 Stage 1 部署设备、Stage 2 配置 SSO 和网络。
- vCenter 可管理多个数据中心（Datacenter）、集群、ESXi 主机、VM、存储、网络；支持链接模式（Linked Mode）和 vCenter HA（主动/被动/见证）。
- vCenter 只是管理平面：vCenter 宕机不会导致 VM 停止、HA 仍可在主机层面工作，但无法管理、vMotion/DRS 新任务受限，因此 vCenter 也要做备份（文件级/镜像级）和高可用。
- 许可：vSphere 许可按 CPU（物理 CPU 插槽/核）分配，不同版本功能不同（Standard/Enterprise Plus 等），vCenter 单独许可；评估期 60 天，vSphere+ 订阅制。具体版本和许可概念面试说明“按 CPU 插槽计费、不同版本功能差异、vCenter 需单独授权”即可。

> ⚠️ 注意：ESXi 7.0/8.0 已移除部分旧硬件和旧 VM 硬件支持，升级前务必查 VMware Compatibility Guide；ESXi 7.0 起不再支持基于 Windows 的 vCenter Server，全面使用 VCSA。

## 三、ESXi 安装与基础配置

### 3.1 安装准备

- 确认硬件在 VMware Compatibility Guide（HCL）内，BIOS 开启 VT-x/AMD-V、VT-d、Hyper-Threading。
- 需要至少 4GB 内存（生产推荐 64GB+），引导盘 U 盘/SD 卡（注意 SD 卡写入寿命与 ESXi 7+ 分区要求）、RAID 配置。
- 安装介质：VMware ESXi ISO 制作 U 盘启动，或通过 vCenter/Update Manager 无人值守安装（Kickstart）。
- 安装流程：选择磁盘 -> 输入 root 密码 -> 配置管理网络（IP/掩码/网关/DNS/主机名）-> 确认 -> 重启。

### 3.2 基础配置（DCUI 与 Host Client）

- DCUI（直接控制台）：Configure Management Network 设置 IP、VLAN、DNS、主机名；Troubleshooting Options 可开启 SSH/ESXi Shell。
- 开启 SSH：

```bash
# Web Host Client: 主机 -> 操作 -> 服务 -> 启用 SSH
# 或 ESXi Shell 中（临时）：
vim-cmd hostsvc/enable_ssh
vim-cmd hostsvc/start_ssh
# 持久化：/etc/rc.local.d/local.sh 或 host profile
```

- 配置 NTP（时间同步对 vMotion、HA、证书、日志极其重要）：

```bash
esxcli system time get
esxcli system ntp set --enabled true --server 10.0.0.10 --server 10.0.0.11
esxcli system ntp get
# 或图形界面：主机 -> 配置 -> 系统 -> 时间配置 -> 添加 NTP 服务器并启动策略
```

- 配置 DNS/主机名：

```bash
esxcli network ip dns search add --domain=example.local
esxcli network ip dns server add --server=10.0.0.10
esxcli system hostname set --host=esxi01 --domain=example.local
```

- 加入 vCenter：vCenter -> 数据中心/集群 -> 添加主机，输入 ESXi IP、root 账号密码、确认许可、选择虚拟机存放位置。
- 配置标准 vSwitch 与 VMkernel：

```bash
# 查看现有交换机和网卡
esxcli network vswitch standard list
esxcli network nic list
esxcli network ip interface list

# 创建 vSwitch、绑定上行链路、创建 VMkernel 端口组
esxcli network vswitch standard add --vswitch-name=vSwitch1
esxcli network vswitch standard uplink add --uplink-name=vmnic1 --vswitch-name=vSwitch1
esxcli network vswitch standard portgroup add --portgroup-name=vmotion --vswitch-name=vSwitch1
esxcli network ip interface add --interface-name=vmk1 --portgroup-name=vmotion
esxcli network ip interface ipv4 set --interface-name=vmk1 --ipv4=10.0.0.31 --netmask=255.255.255.0 --type=static
esxcli network ip interface tag add --interface-name=vmk1 --tags=VMotion
```

- 添加共享存储（以 NFS 为例）：

```bash
esxcli storage nfs list
esxcli storage nfs add --host=10.0.0.50 --share=/data/nfs01 --volume-name=nfs01
```

- 挂载 iSCSI：

```bash
esxcli storage core adapter list
esxcli iscsi software get
esxcli iscsi adapter discovery sendtarget add --address=10.0.0.60:3260 --adapter=vmhba64
esxcli iscsi adapter discovery rediscover --adapter=vmhba64
esxcli storage core adapter rescan --adapter=vmhba64
esxcli storage filesystem list
```

### 3.3 ESXi 常用排障命令

```bash
vmware -v                         # ESXi 版本
esxcli system version get         # 详细版本/build
esxcli system hostname get
esxcli network ip interface list
esxcli network ip route ipv4 list
esxcli network vswitch standard list
esxcli network vswitch dvs vmware list
esxcli network firewall ruleset list
esxcli network firewall ruleset set --ruleset-id=sshServer --allowed-all=true

esxcli storage core device list    # 磁盘设备
esxcli storage vmfs extent list   # VMFS 卷
esxcli storage filesystem list    # 文件系统与 datastore
esxcli storage core path list     # 存储路径/状态
esxcli storage vmfs snapshot list # 快照底层 extent（也可查快照占用）
esxcli storage core adapter list

esxcli vm process list            # 运行中 VM
vim-cmd vmsvc/getallvms           # 所有 VM 及其 VMID
vim-cmd vmsvc/power.getstate <vmid>
vim-cmd vmsvc/power.off <vmid>
vim-cmd vmsvc/power.on <vmid>
vim-cmd vmsvc/get.snapshot <vmid>
vim-cmd vmsvc/snapshot.removeall <vmid>
vim-cmd hostsvc/vmotion/vnic_set vmk1   # 设置 vMotion vmk
vim-cmd hostsvc/hostsummary | head

esxcli hardware clock get
esxcli system time get
esxcli system ntp get
esxcli system syslog config get
esxcli system syslog config set --loghost='udp://10.0.0.100:514'
esxcli system syslog reload
esxcli system maintenanceMode set --enable true
esxcli system maintenanceMode get
esxcli system shutdown reboot --reason "maintenance"
```

> ⚠️ 注意：ESXi Shell 中 `esxcli` 和 `vim-cmd` 各有分工：esxcli 管理主机/网络/存储/硬件，vim-cmd 管理 VM 和主机服务；`/var/log/vmkernel.log`、`/var/log/hostd.log`、`/var/log/vpxa.log`、`/var/log/vobd.log`、`/var/log/syslog.log` 是主要日志。日志目录 `/scratch/log`（旧版 `/var/log`）。ESXi 根分区空间小（RAM disk），日志过大可能写满，应配置远程 syslog。

## 四、虚拟机生命周期操作

### 4.1 创建虚拟机

- vSphere Client -> 创建/新建虚拟机 -> 选择创建类型（新建、注册现有、部署 OVF/OVA、克隆模板）-> 名称和位置 -> 计算资源（集群/主机/资源池）-> 存储（datastore 和策略）-> 兼容性（ESXi 版本）-> Guest OS 家族和版本 -> 自定义硬件（CPU 核数/插槽、内存、磁盘大小与置备类型、网卡类型与端口组、SCSI 控制器类型、光驱 ISO、VMware Tools）。
- 关键选项：
  - CPU：vCPU 数量；虚拟插槽数影响部分 OS 许可（如 Windows/SQL 按插槽计费），一般多核少插槽。
  - 内存：可热添加（需 Guest OS 支持、VM 硬件版本支持）。
  - 磁盘置备：Thin（精简，按需增长）、Thick Lazy Zeroed（厚置备延迟置零）、Thick Eager Zeroed（厚置备立即置零，用于 FT/集群盘性能更佳）。
  - 磁盘模式：持久（默认）、非持久（Independent Non-persistent，重启丢弃）、独立持久。
  - 网卡类型：E1000e（兼容好、Windows 常见）、VMXNET3（性能最好，需 Tools）、SR-IOV passthrough。
  - SCSI 控制器：LSI Logic SAS、PVSCSI（高性能，适合高 IO）。
  - 兼容性：ESXi 版本与 VM hardware version 对应，如 ESXi 7.0 -> VM hardware 17/18/19/20 视补丁；ESXi 8.0 -> VM hardware 20/21。

### 4.2 克隆与模板

- 模板：将已配置好的 VM 转为模板（不能直接开机运行），基于模板部署新 VM，快速标准化。
- 克隆：从 VM/模板克隆；完整克隆（Full Clone，独立磁盘，占用完整空间）与链接克隆（Linked Clone，基于父 VM 快照磁盘，共享基础块，节省空间、部署快，但依赖父 VM 快照，父 VM 不能删除或合并快照）。
- 自定义规范（Customization Specification）：部署时自动改主机名、IP、SID、加入域，Linux/Windows 均支持。
- 自定义 OVF/OVA：导出为 OVF（多个文件）或 OVA（单包），用于跨环境迁移/交付，可包含虚拟硬件配置与模板。

### 4.3 快照

- 快照保存 VM 磁盘（delta 文件）和可选内存、设置（.vmx）状态；创建后写入落到 delta 磁盘，读从父磁盘链读取。
- 快照链：`vm-flat.vmdk` -> `vm-000001.vmdk` -> `vm-000002.vmdk`，链越长性能越差、单点风险越高。
- 操作：拍摄快照（含/不含内存）、恢复到快照、删除快照（合并 delta 磁盘到父盘）、快照管理器。
- 注意：
  - ⚠️ 快照不是备份。快照依赖原始磁盘和 chain 文件，datastore 损坏/VM 被删/文件损坏时快照同样丢失；备份应是独立存储上的 VM 备份（Veeam、NBU、vSphere Data Protection/Aria Backup 等）。
  - 快照合并期间 I/O 压力大，耗时可能很长；不要长期保留快照，建议仅用于变更窗口（几小时到几天）。
  - 创建/删除快照时 VM 的 stun（短暂暂停）可能造成业务抖动；数据库/域控等敏感 VM 需按厂商建议操作。
  - datastore 空间不足时快照无法写入会挂起 VM，需提前监控。
  - 删除快照不等于回滚，删除只是合并；回滚必须先恢复快照，再选择是否删除。

### 4.4 迁移

- vMotion：热迁移运行中的 VM，跨主机迁移 CPU/内存状态；要求源/目标主机共享存储（或使用 Storage vMotion/无共享存储 vMotion）、同一 vMotion 网络（vmk 端口组）、CPU 兼容性（EVC 保障）、目标主机有资源、vCenter 管理。
- Storage vMotion：在线迁移 VM 磁盘到另一个 datastore，支持 Thin/Thick 转换，不中断业务。
- 冷迁移（Cold Migration）：关机状态下迁移主机和存储。
- Cross-vCenter vMotion / Long-Distance vMotion：跨 vCenter/数据中心迁移（需高级版本许可和网络延迟要求）。
- 导出 OVF：VM 关机（或支持热导出部分版本）-> 操作 -> 导出 OVF/OVA，用于离线迁移。

### 4.5 其它生命周期操作

- 挂起（Suspend）/恢复、重启 Guest、关闭电源、强制关机（慎用，可能磁盘损坏）。
- 编辑设置（热添加 CPU/内存/磁盘/网卡）、升级 VMware Tools、升级 VM 兼容性（需关机，不可降级）。
- 移除磁盘与从磁盘删除区分；移除 VM 与删除文件区分。
- 注册/从清单移除、模板管理、Content Library 发布。

## 五、网络

### 5.1 标准交换机 vs 分布式交换机

| 维度 | vSwitch（标准交换机） | vDS（分布式交换机） |
| --- | --- | --- |
| 管理范围 | 每台 ESXi 独立配置 | vCenter 统一管理，跨主机一致 |
| 配置的一致性 | 需逐台配置，易漂移 | 集中配置端口组/策略/VLAN |
| 迁移 | 跨主机迁移需手工保证网络一致 | 主机加入 vDS 即获得配置，vMotion 迁移更顺滑 |
| 端口组 | 主机级 | 分布式端口组，跨主机 |
| 高级功能 | 基本 | Network I/O Control、Private VLAN、NetFlow、端口镜像、健康检查、LACP 等 |
| 适用场景 | 小规模/单机/无 vCenter | 中大规模、集群、统一网络策略 |

- vSwitch 由物理上行链路（vmnic）和虚拟端口组成；VMkernel 端口（vmk）用于管理、vMotion、iSCSI、NFS、vSAN、FT 等；VM 连接分布式/标准端口组。
- 端口组绑定 VLAN（VLAN ID 0-4094，0 表示无 VLAN 透传/trunk 需贴标签或主机管理网络用），物理交换机端口相应配 trunk/access。
- 网卡绑定（NIC Teaming）策略：负载均衡（基于源虚拟端口、IP hash、显式故障切换）、故障检测、通知交换机。IP hash 需交换机配置静态链路聚合（LACP/EtherChannel），否则可能丢包/乱序。
- 安全策略：混杂模式（Promiscuous Mode）、MAC 地址更改、伪传输（Forged Transmits）、流量整形（Traffic Shaping）。
- 管理网络规划：管理 vmk0（管理）、vMotion vmk、存储 vmk（iSCSI/NFS）、vSAN vmk、FT vmk；最好独立物理网卡/VLAN，并做好 MTU（如 vSAN/jumbo frame 9000 需端到端一致）。

### 5.2 常用配置与排错

```bash
# 查看端口组与 VLAN
esxcli network vswitch standard portgroup list
esxcli network vswitch standard list
# 创建端口组并设置 VLAN ID
esxcli network vswitch standard portgroup add --portgroup-name="VM-Net-100" --vswitch-name=vSwitch0
esxcli network vswitch standard portgroup set --portgroup-name="VM-Net-100" --vlan-id=100
# 物理网卡链路状态
esxcli network nic list
esxcli network nic get -n vmnic0
# 测试连通性
vmkping -I vmk0 10.0.0.1
esxcli network ip connection list
```

常见网络问题：VLAN 不匹配（VM 网络不通）、MTU 不一致（大包不通/vMotion 失败）、上行链路 down、网卡绑定策略与交换机不一致、管理网络误配导致失联（需 DCUI 现场修复）、分布式交换机主机代理（vpxa/hostd）通信异常导致主机在 vCenter 显示断开（`/etc/init.d/hostd restart`、`vpxa` 重启）。

## 六、存储

### 6.1 存储类型

| 类型 | 说明 | 特点 |
| --- | --- | --- |
| VMFS | VMware 集群文件系统（VMFS5/VMFS6），格式化共享 LUN，多主机可同时挂载 | 支持锁机制、精简置备、VAAI 硬件加速；LUN 建议不超过 2TB/64TB 视版本 |
| NFS | 文件级共享存储（NFSv3/v4.1），直接挂载到 ESXi | 部署简单、支持 Thin；性能依赖 NAS，需多路径/网络冗余；NFSv4.1 支持多路径 |
| iSCSI | IP SAN，ESXi 软件 iSCSI 或硬件 HBA | 成本低、需独立存储网段与 CHAP；注意多路径（MPIO）与网络冗余 |
| FC | 光纤通道 SAN | 高性能、高可靠，需要 HBA 和 FC 交换机，成本高 |
| RDM | Raw Device Mapping，将裸设备 LUN 直接映射给 VM | 用于物理机转 VM 访问 SAN、集群软件（MSCS/WSFC）、高 IO 数据库；分物理兼容/虚拟兼容模式 |
| vSAN | 软件定义分布式存储，聚合主机本地 SSD/HDD | 超融合、需 SSD 缓存层/容量层、RAID 策略、可故障域 |
| vVols | 基于存储策略的虚拟化卷 | 存储阵列与 vSphere 深度集成，按 VM 粒度管理 |

### 6.2 磁盘置备类型

- Thin Provisioning（精简）：创建时只分配元数据，按写入增长；节省空间但需监控 datastore 剩余空间，可能超分；支持 UNMAP/TRIM 回收空间（Guest 支持时）。
- Thick Provision Lazy Zeroed（厚置备延迟置零）：创建时分配全部空间但延迟置零，首次写入需置零，kicker I/O 影响性能。
- Thick Provision Eager Zeroed（厚置备立即置零）：创建时分配并全部置零，性能最佳，FT、集群盘、高性能数据库推荐。
- 存储策略（Storage Policy Based Management, SPBM）：按策略（如 RAID、置备类型、加密）分配存储，vSAN/vVols 常用。

### 6.3 存储路径与常见问题

```bash
esxcli storage core device list
esxcli storage core device list -d naa.xxxx
esxcli storage core path list | grep -Ei "state|naa"
esxcli storage vmfs extent list
esxcli storage filesystem list
esxcli storage core adapter rescan --all
esxcli storage core claimrule list
esxcli storage nmp device list
esxcli storage nmp path list
```

- 多路径（NMP/MPIO）：FC/iSCSI 多链路，策略 Fixed/MRU/Round Robin，避免单路径故障、提高吞吐。
- 常见问题：
  - **datastore 空间不足**：快照膨胀、Thin 超分、日志/ISO 堆积、VM 磁盘未回收；通过 datastore browser 找大文件、查快照、清理或扩容。
  - **APD/PDL**：All Paths Down（所有路径丢失，可能超时/隔离）、Permanent Device Loss（设备永久丢失）；表现为 VM 卡死/IO 错误。处理：检查存储链路、交换机、存储阵列；确认路径恢复后 rescan；PDL 需按策略重建/隔离受影响 VM。
  - **存储延迟高**：后端阵列瓶颈、路径饱和、队列深度、大快照合并、备份/克隆争抢；用 esxtop（`u` 看磁盘设备、`d` 看 datastore）和 vCenter 性能图表定位。
  - **VMFS 只读/损坏**：需查 vmkernel.log，必要时用 `esxcli storage vmfs` 或 VMFS 检查工具。

## 七、资源管理

### 7.1 CPU 与内存虚拟化

- CPU 调度：ESXi 为每个 vCPU 分配物理核调度，支持超分（vCPU 总数 > 物理线程数）；CPU Ready（%RDY）高说明 vCPU 等待物理 CPU 调度，性能问题信号。
- 内存：支持超分（VM 分配内存总和 > 物理内存），通过透明页共享、内存压缩、Ballooning（气球驱动，Guest Tools 提供）、 swapping to host cache/disk。
- Memory Ballooning：ESXi 通知 Guest 内 balloon 驱动“占用”内存，Guest 释放页面；比例高说明主机内存紧张。
- Swap：主机将 VM 内存换出到 datastore 上的 .vswp 文件（默认与 VM 内存等大），性能极差，需监控 `swap in/out`。
- 内存超分需谨慎：数据库/内存密集型 VM 不建议超分；关注 balloon、swap、active memory。

### 7.2 预留、限制、份额

| 概念 | 含义 |
| --- | --- |
| Reservation 预留 | 保证该 VM/资源池至少可用的 CPU MHz/内存 MB；有预留才可使用对应资源，高负载时优先保障 |
| Limit 限制 | 该 VM/资源池最多可使用的 CPU/内存上限 |
| Shares 份额 | 资源争用时的相对权重（Low/Normal/High 或自定义值），仅在资源争用时生效，不保证绝对值 |

- 资源池（Resource Pool）：在集群/主机层划分资源，子资源池继承并可按份额分配；VM 所属资源池影响调度和 DRS。
- 实践：关键业务设合理预留，避免全部设高预留导致资源浪费；普通业务用份额调整优先级；Limit 应对异常 VM 防止拖垮主机；超分比例按业务 SLA 评估（如 VDI 可较激进，数据库保守）。

### 7.3 性能监控

- vCenter 性能图表：CPU（Usage、Ready、Co-stop、Costop）、内存（Consumed、Active、Balloon、Swap、Compressed）、磁盘（Read/Write Latency、IOPS、Throughput）、网络（Throughput、Dropped）、VM 层指标。
- esxtop / resxtop：

```bash
esxtop
# 按键：c CPU, m 内存, d 磁盘适配器, u 磁盘设备, n 网络, v 虚拟机
# 批处理模式采集用于分析
esxtop -b -d 5 -n 12 > esxtop.csv
```

- 常见瓶颈判断：`%RDY` > 10%（CPU 争用/超分严重）、`%CSTOP` 高（vSMP 多 vCPU 同步等待）、`MCTL` 内存控制高、`KAVG`/`DAVG`/`GAVG` 高（存储延迟）、`SWAP` 高（内存压力）。

## 八、HA 与 DRS

### 8.1 vSphere HA

原理：集群内主机通过 FDM（Fault Domain Manager）代理互相心跳监控。主机故障或隔离时，HA 在其他健康主机上重启受影响的 VM；也监控 VM 内部 OS 心跳（VM Monitoring）在 Guest 无响应时重启 VM。

前提与配置：
- 至少 2 台 ESXi 主机组成集群，共享存储（VM 文件在共享 datastore 上，故障主机上的 VM 才能被其它主机访问）。
- 配置管理网络冗余/隔离响应（主机隔离响应：关闭/保持/重启 VM），配置 datastore heartbeating（共享存储心跳，用于区分主机故障与网络隔离）。
- 配置 HA 准入控制（Admission Control）：保证故障切换预留资源（集群资源百分比/指定主机数），避免故障后资源不足无法重启 VM。
- 启用 HA 的主机需在 vCenter 正常通信；网络隔离时可能触发隔离响应，需谨慎设置电源关闭策略。
- HA 重启 VM 需要 VMware Tools（可选但推荐）和正确配置的 VM 文件。
- vSphere Fault Tolerance（FT）：主备 VM 实时同步（锁步），零中断，最多允许单主机故障；要求厚置备 eager zeroed、共享存储、FT 网络、有限 vCPU 数，性能开销大，适用极关键业务。

### 8.2 DRS（Distributed Resource Scheduler）

原理：持续监控集群内主机资源使用，根据规则/负载自动执行 vMotion 将 VM 均衡到资源更充裕的主机；支持电源管理（DPM，低负载关闭主机，需硬件支持）。
- 自动化级别：手动/部分自动/全自动；迁移阈值（保守/适中/激进）。
- 规则：VM-VM 亲和/反亲和（如主备数据库分散到不同主机）、VM-Host 组亲和/反亲和（许可/硬件要求）。
- 前提：共享存储（或 Storage DRS 配合）、vMotion 网络与 VMkernel vMotion 端口组、CPU 兼容性/EVC、目标主机资源充足、vCenter 正常运行。
- DRS 是负载均衡，不是高可用；HA 是故障转移，两者常配合。
- EVC（Enhanced vMotion Compatibility）：屏蔽 CPU 指令集差异，保证集群内主机 CPU 特性一致，使 vMotion 可跨不同代 CPU 主机；在集群上配置基准。

> ⚠️ 注意：HA 与 DRS 都依赖 vCenter 进行配置下发，但 HA 故障切换本身由 ESXi 主机本地 FDM 执行（vCenter 宕机不影响已有 HA 反应）；DRS 依赖 vCenter，vCenter 宕机期间不自动迁移。

## 九、备份与快照

### 9.1 差异

| 维度 | 快照 Snapshot | 备份 Backup |
| --- | --- | --- |
| 目的 | 回滚到变更前状态（短期） | 灾难恢复、长期保留 |
| 存储位置 | 同一 datastore（与 VM 磁盘一起） | 独立备份存储/NAS/对象存储/磁带 |
| 依赖 | 依赖原 VM 与磁盘链 | 独立副本，可恢复到新 VM/新主机 |
| 恢复粒度 | 整机回滚 | 整机、磁盘、文件级（需工具） |
| 保留 | 数小时~数天 | 按 RPO/RTO 策略，数周~数年 |
| 空间影响 | delta 持续膨胀，影响性能 | 备份数据按策略存储 |

结论：快照不能替代备份。快照用于计划变更（打补丁、升级、配置修改）的临时回滚点；备份用于数据保护和灾难恢复。

### 9.2 备份方案概念

- 镜像级备份（VM image backup）：通过 VADP（vSphere Storage APIs - Data Protection）、CBT（Changed Block Tracking）做增量备份，无需在 VM 内装 agent；代表：Veeam Backup & Replication、Commvault、NBU、Aria Backup（vSphere Data Protection 后续）。
- Guest 内 agent 备份：数据库一致性备份（VSS、mysqldump、RMAN），可按应用一致性处理。
- 3-2-1 原则、RPO/RTO、定期恢复演练、备份存储隔离（防止勒索）。
- 快照与备份流程：备份软件可能触发临时快照并尽快删除，避免长快照链。

## 十、安全加固与日志

### 10.1 安全加固

- 账号与权限：最小权限原则，基于角色（vCenter 角色、ESXi 本地用户），不要共享 root；ESXi 本地用户定期清理；启用 vCenter SSO/AD 集成；限制 root 直接登录。
- 服务与端口：关闭不用的服务（SSH、ESXi Shell、CIM、SNMP），必须使用时设置超时；防火墙仅放行必要网段（管理、vMotion、存储、监控）。
- 密码策略：ESXi 密码复杂度、锁定策略；vCenter 密码策略和证书管理。
- 补丁与版本：通过 Lifecycle Manager 定期打补丁，关注 VMSA（VMware Security Advisory）高危漏洞（如 OpenSLP、vCenter 反序列化漏洞），及时升级。
- 加密：VM 加密（vSphere Encrypted VM）、vSAN 加密、硬件 TPM、KMS 管理。
- 网络隔离：管理网络与业务网络分离，管理 VLAN 仅跳板机可达，禁止 ESXi 直接暴露公网。
- 日志与审计：配置远程 syslog 到集中日志平台，保留审计日志，监控登录失败/权限变更；vCenter 启用事件和任务记录。
- 备份与快照：备份配置、定期恢复演练；限制快照。
- 监控告警：vCenter 告警、硬件 health（IPMI/iLO/iDRAC）、datastore 空间、主机连接状态、HA/DRS 状态。

### 10.2 日志位置

- ESXi：`/var/log/vmkernel.log`（内核/存储/驱动）、`/var/log/hostd.log`（主机服务/VM 生命周期）、`/var/log/vpxa.log`（与 vCenter 通信）、`/var/log/vobd.log`（硬件事件）、`/var/log/vmware-vmkusb.log`、`/var/log/syslog.log`；用 `esxcli system syslog config` 配置远程 syslog。
- vCenter：VCSA 通过 VAMI（5480）或 SSH 登录，日志位于 `/var/log/vmware/` 下各服务（vpxd、sso、vapi、statsmonitor 等）；Support Bundle 导出。
- 日志排障常用：

```bash
tail -f /var/log/vmkernel.log
grep -iE "error|scsi|reset|path" /var/log/vmkernel.log | tail -50
grep -iE "apd|pdl|timeout" /var/log/vmkernel.log
grep -i "vmotion" /var/log/vmware/vpxd/vpxd.log
```

## 十一、性能监控与常见问题

### 11.1 性能监控方法

- 分层定位：物理主机（CPU/内存/存储/网络）-> Hypervisor 层（Ready/Co-stop/Balloon/Swap/Datastore Latency）-> VM 层（Guest 内 top/iostat/任务管理器）-> 存储/网络设备层。
- 先确定瓶颈资源，再看时间线和关联 VM；关注峰值与持续值，不只看平均值。
- 性能告警：主机 CPU 使用率、内存 balloon/swap、datastore 延迟、空间、VM CPU Ready、快照数量和大小（>72h 提醒）。

### 11.2 常见问题与处理

**主机时间不同步**
- 现象：日志时间错乱、证书/域认证失败、vMotion/HA 异常、监控告警时间偏差。
- 处理：检查 NTP 配置与可达性、`esxcli system ntp get`、`esxcli system time get`；确保 ESXi、vCenter、存储、Guest 都指向可靠 NTP；Guest 内 VMware Tools 时间同步与 Guest NTP 二选一，避免打架；防火墙放行 UDP 123。

**存储延迟高**
- 现象：VM 卡顿、业务慢、esxtop `DAVG/KAVG` 高、vCenter 存储延迟告警。
- 排查：看是单 datastore/单 LUN/单主机还是全局；检查快照合并/备份/克隆/Storage vMotion 大 IO；检查存储阵列负载、链路拥塞、多路径状态；检查 VM 内磁盘队列和 Guest 资源；必要时迁移 VM 到低负载 datastore（Storage vMotion）。

**单主机资源争用**
- 现象：该主机上多台 VM 慢，CPU Ready、Balloon、Swap、磁盘队列高。
- 处理：esxtop 确认瓶颈；DRS 均衡或手动 vMotion 迁移 VM；检查是否有资源大户/异常进程；调整预留/限制/份额；扩容主机或减少超分；检查是否有 VM 异常 IO（如快照、日志刷盘、备份任务）。

**快照过大/快照链过长**
- 风险：性能下降、datastore 满、备份失败、删除合并窗口长且可能失败。
- 处理：查看 VM 快照管理器与 datastore 文件（`*-000001.vmdk`、`*-delta.vmdk`）；选择业务低峰删除/合并；确保 datastore 有足够空间执行合并；必要时先扩容 datastore；无法合并时按 VMware KB 手工处理（停 VM、复制/映射磁盘），不要直接删文件；后续用备份替代快照。

**磁盘空间不足**
- 排查：datastore 剩余空间告警；查找大文件（ISO、日志、快照 delta、VM 磁盘）、Thin 磁盘增长、未清理的克隆/模板；检查是否是 VMFS 快照或 swap 文件；扩容 LUN/datastore 或迁移 VM；清理无用快照、ISO、模板。
- 预防：Thin 超分比例控制、datastore 使用率告警（80%/90%）、快照时长告警、定期清理。

**vCenter 连接主机断开**
- 排查：主机是否在线（ping、DCUI）、管理网络、DNS、时间同步、vpxa/hostd 服务、vCenter 证书/磁盘空间；重连主机时注意不要随意“移除主机”（移除会丢失主机配置）。必要时 SSH 重启 `hostd`/`vpxa`，查 `/var/log/vpxa.log` 和 vCenter 日志。

**VM 无法开机/迁移失败**
- 查事件和任务详情：资源不足（CPU/内存预留）、锁文件（.lck）残留、datastore 不可访问、网络端口组不存在、兼容性/CPU 特性不匹配（EVC）、虚拟硬件版本高于主机版本、快照链损坏、HA 隔离状态。

**HA/DRS 不工作**
- 检查集群 HA/DRS 是否启用、主机状态是否 Connected、HA 主机数/准入控制配置、datastore 是否共享、vMotion vmk 是否正确、EVC、VM 是否包含不支持设备（如 USB 直通可能阻止 vMotion）、DRS 自动化级别和规则冲突。

## 十二、桌面虚拟化 VDI（Horizon）

### 12.1 概念

- VDI（Virtual Desktop Infrastructure）：把桌面操作系统运行在数据中心服务器上，用户通过瘦客户端/PC/手机远程访问虚拟桌面，集中管理、数据不落地、安全可控。
- VMware Horizon（原 View）核心组件：
  - Horizon Connection Server：连接代理，用户认证、桌面分配、网关、策略入口。
  - Unified Access Gateway（UAG）：安全网关，外部用户通过 HTTPS/Blast 访问，隔离内网。
  - Horizon Agent：装在桌面/应用虚拟机的代理，负责显示协议、USB 重定向、打印等。
  - Horizon Client：用户端。
  - 桌面池（Desktop Pool）：自动池（按需创建/电源策略）、手动池、即时克隆（Instant Clone）/完整克隆/链接克隆；RDS 应用池（发布应用/共享桌面）。
  - 显示协议：Blast Extreme（基于 HTML5，默认，支持 H.264/HEVC 硬件编码）、PCoIP（传统）。
  - 基础镜像（Golden Image/父 VM）+ 快照，用于自动池克隆；通过 App Volumes、User Environment Manager/DEM 做应用与用户配置管理。
- 常见存储/资源规划：非持久桌面用即时克隆降低存储和部署时间；GPU 虚拟桌面可用 vGPU（需要 NVIDIA GRID/vGPU 许可 + ESXi 宿主机 Horizon 支持）。

### 12.2 办公虚拟桌面创建与日常调整

- 创建流程：准备黄金模板（装 OS、Horizon Agent、Office、防病毒、优化）-> 拍快照 -> 在 Horizon Administrator 创建桌面池（选类型、命名规则、桌面数量、vCenter 资源、host/集群、datastore、网络、池设置如自动登录、断开/注销策略、电源策略）-> 授权用户/组 -> 用户通过 Horizon Client 连接。
- 日常调整：
  - 扩容桌面池：编辑池设置增加最大桌面数，系统按需创建；注意集群资源和 datastore 空间。
  - 更新镜像：更新黄金模板 -> 拍新快照 -> 在池中推送/重新发布（Push Image/Recompose），滚动更新避免全员同时重建。
  - 调整电源策略：工作时间保持运行、非工作时间挂起/关闭，节省资源；设置空闲超时、断开连接超时。
  - 调整池设置/用户分配：添加/移除授权、调整命名、修改协议/显示设置。
  - 刷新/重置桌面：用户桌面异常时 Refresh（恢复父镜像状态但保留用户数据，取决于持久/非持久设置）或 Reset（重置为初始状态，清空用户数据，慎用）。
- 常见用户问题：
  - 无法连接：检查 Connection Server/UAG 状态、用户权限、桌面池是否可用、网络/证书、客户端版本。
  - 黑屏/卡顿：资源不足（CPU Ready、内存、存储延迟）、协议带宽/显卡驱动、防火墙 UDP/Blast 端口、显示设置过高。
  - 登录慢/漫游配置问题：AD、DNS、用户配置文件、App Volumes、防病毒扫描。
  - 桌面未按预期创建：池配置、vCenter 权限、模板快照问题、内容库、存储空间、克隆失败；看 Horizon 事件和 vCenter 任务。
  - USB/打印机/外设不识别：Horizon Agent 策略和设备重定向配置。
  - 用户数据丢失：非持久桌面未做 UEM/文件重定向/漫游配置，需架构设计保障。

## 十三、国产化替代与 Proxmox

### 13.1 Proxmox VE（PVE）

- 开源虚拟化管理平台，基于 Debian + KVM + LXC，提供 Web 管理界面、集群、HA、快照、备份、Ceph 集成。
- 特点：免费开源、支持 KVM 虚拟机和 LXC 容器、集群（Corosync + pve-cluster）、HA Manager、内置备份工具（vzdump）、Web VNC/SPICE 控制台、兼容大多数 x86 服务器。
- 与 vSphere 对比：PVE 成本低、生态和商业支持弱于 VMware，界面和运维体验较简单，适合中小企业/开发测试/成本敏感场景；VMware 功能成熟（DRS、vDS、FT、Horizon、vSAN 企业特性、完善生态和支持）。
- 国产化替代思路：VMware 被博通收购后授权/订阅模式变化和成本上升，企业关注替代方案：
  - 超融合/国产云平台：华为 FusionCompute（鲲鹏/海光）、新华三 CAS/UIS、深信服 aCloud、浪潮云海、青云、EasyStack、ZStack、SmartX 等。
  - 开源方案：Proxmox VE、oVirt、OpenStack+KVM、KubeVirt（容器化虚拟化）。
  - 迁移注意：虚拟机迁移（V2V 工具、OVF 导出/导入）、CPU 架构兼容（x86 国产海光/兆芯 vs ARM 鲲鹏/飞腾，跨架构不能直接迁移，需重建/应用适配）、存储/网络/备份/监控/高可用能力评估、外设与虚拟化兼容性、许可合规、运维技能转型。
  - 选型评估维度：功能满足度（HA/DRS/快照/备份/监控/VDI）、性能与稳定性、硬件兼容性（国产芯片/服务器）、生态与支持、迁移成本、安全合规（信创名录）、总拥有成本。

### 13.2 面试角度

- 不要求精通国产平台，但要能说出 VMware 替代的原因、候选方案类型（国产超融合/开源 PVE/OpenStack/KubeVirt）、迁移难点与评估维度。

## 十四、高频面试题与答案

**Q1：什么是虚拟化？Type 1 和 Type 2 区别？**
A：虚拟化通过 Hypervisor 将物理资源抽象为多个隔离虚拟机，提高利用率、隔离性、可迁移和快速部署。Type 1 裸金属型 Hypervisor 直接运行在硬件上（ESXi、Xen、Hyper-V），性能好、安全、企业主流；Type 2 宿主型运行在宿主 OS 之上（Workstation、VirtualBox），部署简单但性能与稳定性较弱。

**Q2：ESXi 和 vCenter 的关系？vCenter 挂了会怎样？**
A：ESXi 是运行在每台物理主机上的 Hypervisor，负责 VM 运行；vCenter 是集中管理平台，管理多台 ESXi 及集群功能（HA/DRS/模板/监控/权限）。vCenter 故障不会导致已有 VM 停止，ESXi 上的 HA 本地 FDM 仍能执行故障重启；但无法进行新的管理操作、vMotion/DRS 调度和监控告警，需要高可用和备份。

**Q3：vMotion 的原理和前提？**
A：vMotion 将运行中 VM 的 CPU/内存状态通过 vMotion 网络传输到目标主机，同时共享存储上的磁盘继续被源/目标访问，内存迭代复制直到停机切换（几十到几百毫秒），切换后源主机释放资源。前提：共享存储（或配合 Storage vMotion/无共享存储 vMotion）、vMotion VMkernel 网络互通且配置正确、目标主机 CPU 兼容（EVC）、目标主机资源充足、vCenter 管理正常、VM 无阻止迁移的设备（USB 直通等）。

**Q4：vSphere HA 原理和前提？与 FT 区别？**
A：HA 通过集群内主机 FDM 代理和心跳（管理网络 + datastore heartbeating）监测主机/VM 状态，主机故障时在健康主机重启 VM；前提是至少 2 台主机、共享存储、HA 准入控制资源、正确网络隔离响应。HA 重启 VM 有中断（秒~分钟级）。FT 是主备 VM 锁步运行，故障时零中断切换，对 CPU/存储/网络要求高、开销大，只适合极关键业务。

**Q5：DRS 作用与前提？**
A：DRS 持续监控集群资源，按负载和亲和规则自动 vMotion 均衡 VM，支持 DPM 电源管理、VM-VM/VM-Host 亲和规则。前提：共享存储、vMotion 网络、CPU 兼容/EVC、主机资源、vCenter 正常。DRS 是性能优化/负载均衡，不是高可用。

**Q6：标准交换机和分布式交换机区别？**
A：标准交换机每台主机独立配置和维护，适合小规模；分布式交换机由 vCenter 统一管理，配置跨主机一致，支持更多高级特性（NIOC、私有 VLAN、NetFlow、端口镜像、LACP 等），适合集群和大规模，减少配置漂移和迁移风险。

**Q7：快照和备份的区别？快照的坑？**
A：快照是同一 datastore 上的 delta 磁盘和状态记录，用于短期回滚；备份是独立存储上的副本，用于灾难恢复，可恢复到新环境。快照不能替代备份，因为原 VM/存储损坏时快照一起丢失。坑：快照链过长导致性能下降、datastore 被 delta 撑满、合并耗时长且可能失败、长时间保留影响备份、删除快照只是合并不变更数据；建议仅作变更前临时保护，用备份产品做数据保护。

**Q8：Thin 和 Thick 磁盘区别？**
A：Thin 按写入增长分配空间，节省存储但需监控 datastore 剩余容量、可能超分；Thick Lazy Zeroed 创建时分配全部空间但延迟置零，首次写入有置零开销；Thick Eager Zeroed 立即分配并置零，性能最好，适合 FT、集群盘、关键数据库。支持 UNMAP 的 Thin 盘可在 Guest 删除数据后回收空间。

**Q9：VMware 存储类型有哪些？RDM 是什么？**
A：VMFS（集群文件系统，块存储）、NFS（文件级 NAS）、iSCSI（IP SAN）、FC（光纤 SAN）、vSAN（软件定义分布式存储）、vVols；RDM 将裸 LUN 直接映射给 VM，分为物理兼容和虚拟兼容模式，用于物理机转虚拟化访问 SAN、Windows 集群、高 IO 数据库等场景。

**Q10：预留、限制、份额的区别？**
A：预留保证资源下限（CPU MHz/内存 MB 必须可用），限制是资源上限，份额是资源争用时的相对优先级权重（只在争用时起作用，不是绝对值）。合理设置可保障关键业务，避免全部预留造成资源浪费。

**Q11：常见性能问题怎么排查？**
A：按主机 -> Hypervisor -> VM -> 后端存储/网络逐层排查；看 vCenter 性能图表（CPU Ready、Balloon、Swap、磁盘延迟、网络丢包）和 esxtop（%RDY、%CSTOP、KAVG/DAVG/GAVG、MCTL）；CPU 问题看超分和 Ready，内存看 balloon/swap/active，存储看延迟/队列/快照/备份，网络看丢包/带宽/VLAN/MTU；再结合 Guest 内 top/iostat/应用日志定位，必要时 vMotion 均衡或扩容。

**Q12：主机时间不同步会有什么影响？如何排查？**
A：会导致日志时间错乱、Kerberos/AD 认证失败、证书校验失败、vMotion/HA 及监控异常。排查 NTP 配置与可达性（`esxcli system ntp get`、`esxcli system time get`、vmkping），放行 UDP 123，确保 ESXi/vCenter/存储/Guest 都同步；避免 Guest 内 NTP 与 VMware Tools 时间同步冲突。

**Q13：datastore 空间不足怎么处理？**
A：先看哪些 VM/文件占用：快照 delta、Thin 盘增长、ISO/模板、日志、swap；清理无用快照（确保空间足够合并）、删除无用 ISO/模板/虚拟机、迁移 VM 到别处（Storage vMotion）、扩容 LUN/datastore；预防上配置容量告警、控制 Thin 超分、限制快照时长、定期审计。

**Q14：ESXi 常用排障命令有哪些？**
A：`vmware -v`/`esxcli system version get` 看版本；`esxcli network vswitch standard list`、`esxcli network ip interface list` 看网络；`esxcli storage filesystem list`、`esxcli storage core device list` 看存储；`esxcli vm process list`、`vim-cmd vmsvc/getallvms`、`vim-cmd vmsvc/power.getstate` 看 VM；`esxcli system ntp get` 看时间；`esxtop` 看性能；`tail -f /var/log/vmkernel.log`、`hostd.log`、`vpxa.log` 看日志；`esxcli system maintenanceMode set --enable true` 进维护模式。

**Q15：vSphere 安全加固要点？**
A：最小权限和角色管理、禁用/限制 SSH 和 ESXi Shell、关闭不必要服务、防火墙白名单、管理网络隔离、强密码与锁定策略、及时打补丁关注 VMSA、启用 VM/存储加密、远程 syslog 集中审计、定期备份与恢复演练、监控硬件和告警、限制快照。

**Q16：什么是 EVC？有什么作用？**
A：Enhanced vMotion Compatibility，在集群上设置 CPU 基准，屏蔽主机间 CPU 指令集差异，使集群内不同代 CPU 的主机可以互相 vMotion，同时避免 VM 迁移后遇到不支持的指令而崩溃。

**Q17：Horizon VDI 的核心组件和日常运维？**
A：Connection Server（连接代理/认证/授权）、UAG（安全网关）、Horizon Agent（桌面内代理）、Horizon Client、桌面池（自动/手动、即时克隆/完整克隆、RDS 应用池）、黄金模板和快照、Blast/PCoIP 协议、App Volumes/DEM。运维：模板更新与推送、池扩容、电源策略、用户分配、刷新/重置桌面、处理连接/卡顿/登录/外设问题，监控桌面池和主机资源。

**Q18：如果公司要从 VMware 迁移到国产化/开源平台，你怎么评估和规划？**
A：先盘点 VM 数量、资源、依赖、OS/CPU 架构、存储网络、HA/DRS/备份/VDI 需求；候选方案分国产超融合（华为/新华三/深信服等）、开源 Proxmox/oVirt/OpenStack、KubeVirt；评估功能、性能、硬件兼容（国产 CPU 跨架构需应用适配或重建）、生态支持、安全合规和 TCO；制定分批迁移（测试->非核心->核心）、V2V/OVF 迁移、双轨并行、回退方案、备份验证和运维培训；不要只替换 Hypervisor，要同步评估备份、监控、VDI、网络存储和人员技能。
