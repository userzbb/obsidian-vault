# GPU 服务器与 AI 基础设施

## 一、GPU 基础

### 1.1 GPU 与 CPU 的区别

| 维度 | CPU | GPU |
| --- | --- | --- |
| 设计目标 | 低延迟、通用串行控制 | 高吞吐、大规模并行计算 |
| 核心数量 | 少（几核~几十核），核心复杂 | 多（数千 CUDA Core/Tensor Core），核心简单 |
| 擅长 | 分支复杂、逻辑控制、数据库/Web 服务 | 矩阵运算、向量运算、图形渲染、深度学习 |
| 内存 | 大容量 DDR，低延迟 | 专用 HBM/GDDR，高带宽（A100 80G HBM2e 约 2TB/s；H100 HBM3 约 3.35TB/s） |
| 互联 | PCIe、QPI/UPI、NUMA | PCIe、NVLink/NVSwitch |
| 延迟 vs 吞吐 | 延迟优先 | 吞吐优先 |

- AI 训练/推理中，GPU 承担大量矩阵乘加（GEMM）和卷积运算，CPU 负责数据预处理、调度、I/O 和框架控制。
- AI 服务器通常是“CPU + 多 GPU + 高速网络 + 共享存储”的整体，不是只有 GPU。

### 1.2 CUDA 与驱动关系

- NVIDIA 驱动（Driver）：内核态模块 + 用户态库（libcuda.so），直接管理 GPU 硬件，向下兼容各版本显卡，版本如 535.xx、550.xx。
- CUDA Toolkit：编译器（nvcc）、运行时库（libcudart）、cuBLAS/cuDNN（cuDNN 单独包）等开发工具。
- 版本兼容：
  - Driver 有“最高支持的 CUDA 版本”：`nvidia-smi` 右上角显示 `CUDA Version: 12.4` 表示该驱动最高支持 CUDA 12.4 Runtime。
  - 实际运行 CUDA 11.x/12.x 程序时，只要驱动支持该版本即可（CUDA 小版本向后兼容，驱动不能低于程序所需的 CUDA 版本）。
  - 常见原则：**驱动 >= CUDA Toolkit 要求的最低驱动**；NVIDIA 官方文档有 “CUDA Toolkit and Corresponding Driver Versions” 对照表。
  - PyTorch/TensorFlow 预编译包自带 CUDA runtime，但仍依赖宿主机驱动；安装 PyTorch 时要选对应 CUDA 版本（如 cu118/cu121/cu124）的 wheel。
  - 用 `nvidia-smi` 看驱动支持的最高 CUDA 版本；用 `nvcc --version` 或 `cat /usr/local/cuda/version.json` 看 Toolkit 版本；用 `python -c "import torch; print(torch.version.cuda, torch.cuda.is_available())"` 验证。
  - ⚠️ 注意：`nvidia-smi` 显示的 “CUDA Version” 不是已安装的 CUDA Toolkit 版本，新手容易混淆。

### 1.3 显存与算力概念

- 显存（VRAM）：GPU 板上内存，决定模型和 batch 能否放得下（参数、梯度、优化器状态、激活值、KV Cache）。训练显存需求约为参数量的 16 倍（FP32 Adam 混合精度约 16-20 倍：权重 2B + 梯度 2B + FP32 优化器状态 12B），推理约为参数量的 2 倍（FP16）加 KV Cache。可用显存不足时需用梯度累积、ZeRO/FSDP、量化、offload、模型并行。
- 显存带宽：决定数据搬运速度，对 Transformer 推理影响大。
- 算力：FLOPS（浮点运算次数/秒）。常见精度：FP64（科学计算）、FP32（单精度）、TF32（TensorFloat-32，A100+ Tensor Core 加速矩阵运算）、FP16/BF16（混合精度训练/推理）、FP8/INT8/INT4（推理量化）。
- Tensor Core：自 Volta 起，专门矩阵乘加单元，大幅提升混合精度算力；RTX 显卡也有 Tensor Core（消费级）。
- 常用概念：SM（Streaming Multiprocessor）、CUDA Core、warp（32 线程执行单元）、occupancy（占用率）、PCIe 带宽（PCIe 4.0 x16 约 32GB/s 双向）、NVLink 带宽（A100 12 链路 600GB/s，H100 900GB/s）、NVSwitch 全互联。
- GPU 型号常识：
  - 数据中心训练：A100（40/80GB）、H100（80GB）、H200、B200/GB200、A800/H800（中国市场特供，NVLink 带宽限制）。
  - 推理：T4、L4、A10、A30、A40、L40S、H20（中国特供）。
  - 消费级：RTX 4090/3090（无 ECC、无数据中心驱动、不适合企业多卡服务器）。
  - 硬件代际：Ampere（A100/A10）、Hopper（H100/H200）、Blackwell（B200/GB200）。
  - 注意显卡是否支持 vGPU、MIG（A100/H100 支持多实例 GPU 切分）、ECC。

## 二、nvidia-smi 常用、字段与解读

### 2.1 常用命令

```bash
nvidia-smi                                   # 概览：驱动、CUDA、GPU 使用率、显存、温度、功耗、进程
nvidia-smi -q                                # 详细信息
nvidia-smi -q -d MEMORY,UTILIZATION,TEMPERATURE,POWER,ECC,PERFORMANCE
watch -n 1 nvidia-smi                        # 每秒刷新
nvidia-smi -L                                # 列出 GPU（UUID、型号）
nvidia-smi --query-gpu=index,name,uuid,memory.used,memory.total,utilization.gpu,temperature.gpu,power.draw --format=csv
nvidia-smi --query-gpu=timestamp,name,utilization.gpu,utilization.memory,memory.used,memory.total,temperature.gpu,power.draw,fan.speed --format=csv -l 5
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
nvidia-smi -i 0                              # 指定第 0 块卡
nvidia-smi -i 0 -q -d ECC
nvidia-smi topo -m                           # GPU 拓扑矩阵（NVLink/PCIe/NUMA 关系）
nvidia-smi mig -lgi                          # 查看 MIG 实例（支持时）
nvidia-smi -pm 1                             # 设置持久模式（老卡管理开销，减少初始化延迟）
nvidia-smi -pl 300                           # 设置功耗上限（需支持，谨慎）
nvidia-smi --gpu-reset -i 0                  # 重置 GPU（需无进程占用）
nvidia-smi -r
nvidia-smi dmon -s pucvmet -d 1             # 实时监控工具
nvidia-smi pmon -c 1                        # 进程级监控
```

### 2.2 字段解读

- 顶部：`NVIDIA-SMI 550.54.15` 驱动版本；`CUDA Version: 12.4` 驱动最高支持 CUDA 版本。
- `GPU` 编号；`Name` 型号；`Persistence-M` 持久模式；`Pwr:Usage/Cap` 当前功耗/上限；`Bus-Id` PCIe 总线地址（对应 lspci）。
- `Disp.A` 显示输出；`Memory-Usage` 已用/总显存；`Volatile Uncorr. ECC` ECC 不可纠正错误计数。
- `GPU-Util` GPU 计算利用率（不是显存利用率，也不等于 Tensor Core 利用率）；`Compute M.` 计算模式（Default/Exclusive_Process/Prohibited）；`MIG M.` MIG 模式。
- `Temp` 温度；`Perf` 性能状态（P0-P12，P0 最高性能，P12 最低功耗）；`Pwr` 功耗。
- 底部 `Processes`：`GPU Memory Usage` 每进程显存，`Type` C=Compute、G=Graphics；只有 PID 没有进程名常见于容器内进程（宿主机 NFS/命名空间差异）。
- 注意：GPU-Util 100% 不一定代表 Tensor Core 满载；小 kernel/数据加载瓶颈时利用率低；显存占满但利用率低可能是推理服务常驻模型。

## 三、驱动 / CUDA / 工具链安装与兼容

### 3.1 安装前检查

```bash
uname -r                                   # 内核版本
cat /etc/os-release
lspci | grep -i nvidia                     # 确认卡被识别
lspci -nn | grep -i nvidia
lsmod | grep nvidia
nvidia-smi 2>&1                            # 是否已有驱动
gcc --version
dkms status
```

- 确认服务器 BIOS 开启 Above 4G Decoding、SR-IOV（如需）、Resizable BAR（部分卡）、IOMMU（直通需要）、并确认 PCIe 插槽为 x16 且带宽代际。
- 禁用 Nouveau（开源驱动冲突）：

```bash
cat <<'EOF' > /etc/modprobe.d/blacklist-nouveau.conf
blacklist nouveau
options nouveau modeset=0
EOF
dracut --force
```

- 安装内核头文件和编译工具：`apt install linux-headers-$(uname -r) build-essential` 或 `yum install kernel-devel-$(uname -r) kernel-headers gcc make`。
- 禁用自动更新内核或确保驱动随内核更新通过 DKMS 重建，否则内核升级后驱动失效。

### 3.2 驱动安装方式

1. 官方 `.run` 安装包或 CUDA Toolkit 自带驱动：

```bash
chmod +x NVIDIA-Linux-x86_64-550.54.15.run
./NVIDIA-Linux-x86_64-550.54.15.run --silent --dkms
```

2. 包管理器 + NVIDIA CUDA 仓库（推荐，便于升级卸载）：

```bash
# Ubuntu
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
dpkg -i cuda-keyring_1.1-1_all.deb
apt-get update
apt-get install -y nvidia-driver-550
# 安装 CUDA Toolkit（可选，不装驱动）
apt-get install -y cuda-toolkit-12-4
```

```bash
# RHEL/CentOS/Rocky
dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel8/x86_64/cuda-rhel8.repo
dnf module install -y nvidia-driver:latest-dkms
dnf install -y cuda-toolkit-12-4
```

3. Toolkit 安装（runfile 方式，注意不勾选安装驱动）：

```bash
wget https://developer.download.nvidia.com/compute/cuda/12.4.0/local_installers/cuda_12.4.0_550.54.14_linux.run
sh cuda_12.4.0_550.54.14_linux.run --toolkit --silent --override
```

环境变量：

```bash
export PATH=/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
```

写入 `/etc/profile.d/cuda.sh`；用 alternatives 管理多 CUDA 版本：`update-alternatives --install /usr/local/cuda cuda /usr/local/cuda-12.4 100`。

### 3.3 验证与版本兼容

```bash
nvidia-smi
nvcc --version
cat /usr/local/cuda/version.json
python3 -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available(), torch.cuda.device_count())"
```

- 兼容矩阵核心：驱动版本 >= CUDA Toolkit 最低要求；cuDNN 版本匹配 CUDA 主版本；PyTorch/TensorFlow wheel 的 CUDA 版本匹配（或使用自带 runtime，确保驱动满足）；内核版本/GCC 版本满足驱动编译要求（新内核需新驱动）。
- ⚠️ 注意：升级驱动前先停掉所有 GPU 进程；驱动与内核模块不匹配会导致 `nvidia-smi` 报 “Failed to initialize NVML: Driver/library version mismatch”，通常需要重启或卸载旧模块重新加载（确保无进程占用）。

## 四、GPU 服务器硬件常识

### 4.1 总线、拓扑与互联

- PCIe：GPU 插在 PCIe x16 插槽，Gen4 x16 双向约 64GB/s（理论 32GB/s 每方向），Gen5 翻倍；注意 PCIe 通道拆分（x16/x8）和 CPU 直连 vs PCH、NUMA 节点，避免跨 CPU 访问增加延迟。
- GPU 服务器主板通常有多个 PCIe Switch/PLX 或直连 CPU 的 x16 槽，8 卡服务器需要足够 PCIe 通道（双路 CPU 各 64-80 条）。
- NVLink：GPU 间高速直连，比 PCIe 高数倍；A100 支持 NVLink 2.0/3.0，H100 支持 NVLink 4.0；8 卡常配 NVSwitch 实现全互联。`nvidia-smi topo -m` 查看拓扑（NV1-NV12、PIX、PHB、SYS、NODE）。
- 多卡通信：NCCL 是集合通信库（AllReduce/AllGather），自动选择 NVLink/PCIe/RDMA 路径；拓扑不合理会成为训练瓶颈。
- 服务器形态：机架式（4U 8 卡 HGX/DGX，2U 4 卡）、塔式工作站；整机功耗高（8×H100 可达 10kW），需要高压供电、PDU、精密空调/液冷（冷板式/浸没式）和机柜承重。
- 散热：风冷需要高风量风扇、导风罩，GPU 进风温度监控；高密训练集群普遍采用液冷。温度过高触发降频甚至关机。
- 电源：冗余电源（1+1/2+2），单卡功耗 TDP（A100 400W、H100 700W、B200 1000W+），整机功率规划；GPU 瞬时功耗尖峰需电源余量。
- 内存/CPU：多通道 DDR、大容量内存（host memory 供数据加载和 offload）、NUMA 绑定（numactl）优化 GPU 亲和性。
- 存储：本地 NVMe 高速盘做缓存/数据集，共享存储（NFS/Lustre/GPFS/并行文件系统）存放训练数据与 checkpoint。
- MIG（Multi-Instance GPU）：A100/H100 等支持将单卡切分为多个隔离实例（如 7 个 1g.5gb），用于多租户/推理；需 `nvidia-smi mig` 配置，或 K8s device plugin 分配。
- vGPU：将物理 GPU 虚拟化给多个 VM（需要 NVIDIA vGPU 许可和 vGPU 驱动、hypervisor 支持，如 vSphere/Horizon/Proxmox/KVM），用于 VDI、图形工作站、轻量推理；与直通（passthrough）不同，直通是一台 VM 独占整卡。

## 五、GPU 监控

### 5.1 DCGM 与 dcgm-exporter

- DCGM（Data Center GPU Manager）：NVIDIA 官方 GPU 监控/诊断/管理工具，采集温度、功耗、显存、利用率、ECC、NVLink、XID、时钟、PCIE 重放等，支持健康检查。
- dcgm-exporter：将 DCGM 指标以 Prometheus 格式暴露（默认端口 9400），配合 Prometheus + Grafana 使用；部署方式：二进制/systemd、Docker 容器或 K8s DaemonSet。
- 安装示例：

```bash
# 如使用 apt 源（dcgm 包）
apt-get install -y datacenter-gpu-manager
systemctl enable --now nvidia-dcgm
dcgmi discovery -l
dcgmi diag -r 1          # 快速健康检查（r1-r4 级别递增，会占用 GPU，生产慎用）
dcgmi stats -g 0 -a
```

```bash
# 容器方式启动 dcgm-exporter
docker run -d --gpus all --rm --cap-add SYS_ADMIN \
  -p 9400:9400 \
  -v /run/nvidia/driver:/run/nvidia/driver \
  nvcr.io/nvidia/k8s/dcgm-exporter:3.3.7-3.4.1-ubuntu22.04
curl -s http://localhost:9400/metrics | head
```

- K8s 中通常以 DaemonSet 部署 dcgm-exporter，配合 ServiceMonitor 由 Prometheus Operator 抓取，Grafana 导入 GPU 仪表盘（如 NVIDIA DCGM Exporter Dashboard，ID 12239）。

### 5.2 常见指标

| 指标 | 含义 |
| --- | --- |
| `DCGM_FI_DEV_GPU_UTIL` | GPU 利用率 % |
| `DCGM_FI_DEV_MEM_COPY_UTIL` | 内存拷贝/带宽利用率 % |
| `DCGM_FI_DEV_FB_USED` / `DCGM_FI_DEV_FB_FREE` | 显存已用/可用 MB |
| `DCGM_FI_DEV_GPU_TEMP` | GPU 温度 ℃ |
| `DCGM_FI_DEV_POWER_USAGE` | 功耗 W |
| `DCGM_FI_DEV_ECC_SBE_VOL_TOTAL` | 易纠正 ECC 错误计数 |
| `DCGM_FI_DEV_ECC_DBE_VOL_TOTAL` | 不可纠正 ECC 错误（危险，可能需更换/隔离） |
| `DCGM_FI_DEV_XID_ERRORS` | XID 错误号（按 GPU） |
| `DCGM_FI_DEV_PCIE_REPLAY_COUNTER` | PCIe 重放计数（链路问题信号） |
| `DCGM_FI_DEV_NVLINK_BANDWIDTH_TOTAL` | NVLink 带宽 |
| `DCGM_FI_DEV_SM_CLOCK` / `MEM_CLOCK` | SM/显存时钟 |
| `DCGM_FI_DEV_FAN_SPEED` | 风扇转速 |
| `DCGM_FI_DEV_COMPUTE_PIDS` | 计算进程（部分版本） |
| `DCGM_FI_DEV_GPU_NVLINK_CRC_FLIT_ERROR_COUNT_TOTAL` | NVLink CRC 错误 |
| `DCGM_FI_DEV_RETIRED_DBE` / PENDING | 退役页/待退役页 |

常用 PromQL 示例：

```promql
# GPU 利用率
avg by (gpu, instance) (DCGM_FI_DEV_GPU_UTIL)
# 显存使用率
DCGM_FI_DEV_FB_USED / (DCGM_FI_DEV_FB_USED + DCGM_FI_DEV_FB_FREE) * 100
# GPU 温度过高告警
DCGM_FI_DEV_GPU_TEMP > 85
# DBE 错误告警
increase(DCGM_FI_DEV_ECC_DBE_VOL_TOTAL[5m]) > 0
# XID 错误
DCGM_FI_DEV_XID_ERRORS != 0
```

- 其他监控方式：`nvidia-smi --query-gpu --format=csv -l` 脚本采集到文本/自行暴露；Node Exporter textfile + 自定义采集脚本；Prometheus NVIDIA GPU Operator（K8s 场景自动部署 driver/toolkit/dcgm-exporter）。
- 关注项：温度（>80-85℃ 告警）、显存泄漏/占满、长时间 0% 利用率（资源浪费或进程卡死）、ECC DBE、XID 错误、NVLink/PCIe 错误、GPU 掉卡（指标消失、up 变化）。

## 六、容器中使用 GPU

### 6.1 NVIDIA Container Toolkit

- 作用：让 Docker/containerd 容器访问宿主机 GPU 驱动和设备（/dev/nvidia*），自动注入驱动库。
- 安装：

```bash
# 添加仓库后安装
distribution=$(. /etc/os-release; echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

（containerd/K8s 对应 `--runtime=containerd`，并配置 RuntimeClass。）

- 使用：

```bash
docker run --rm --gpus all nvidia/cuda:12.4.0-base-ubuntu22.04 nvidia-smi
docker run --rm --gpus '"device=0,1"' nvidia/cuda:12.4.0-base-ubuntu22.04 nvidia-smi
docker run --rm --gpus 1 --runtime=nvidia ...          # 旧方式显式指定 runtime
```

- Docker Compose：

```yaml
services:
  train:
    image: pytorch/pytorch:2.3.0-cuda12.1-cudnn8-runtime
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

- 配置文件 `/etc/docker/daemon.json`：

```json
{
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "runtimeArgs": []
    }
  }
}
```

- 注意：容器内不需要安装 NVIDIA 驱动（驱动在宿主机），但 CUDA 版本需与宿主机驱动兼容；报错 “could not select device driver nvidia with capabilities: [[gpu]]” 说明 Toolkit 未安装/未配置或未重启 docker。K8s 中需要 NVIDIA device plugin（或 GPU Operator）暴露 `nvidia.com/gpu` 资源。
- 环境变量：`NVIDIA_VISIBLE_DEVICES=all|0,1|none`、`NVIDIA_DRIVER_CAPABILITIES=compute,utility`（默认只含 compute/utility，需要视频编解码等需加 video）。

## 七、GPU 直通与虚拟化

- PCIe Passthrough（直通）：将整块 GPU 物理分配给一台 VM（ESXi 需开启 VT-d/IOMMU，在主机 PCI Devices 中切换直通、重启；VM 添加 PCI 设备）。性能接近物理机，但该卡不能再被宿主机或其他 VM 使用；GPU 需支持 UEFI/Above 4G，部分消费卡不支持直通。
- vGPU（NVIDIA vGPU）：在 Hypervisor 上安装 vGPU Manager，在 VM 内装 vGPU Guest Driver，按 vGPU 规格（如 1Q/2B/4C，显存切分）分配给多个 VM；需要 NVIDIA vGPU 许可（GRID）、支持的 GPU 型号（数据中心卡/T4/A10/A40/L40 等，消费卡通常不支持），用于 VDI/图形/轻量 AI。
- SR-IOV（如 NVIDIA 部分卡/网卡）：将设备虚拟化成多个 VF，分别给 VM/容器，高性能；GPU 场景可用 vGPU 或 MIG 替代。
- KVM 直通：VFIO + IOMMU，将 GPU 的 PCI 设备和音频/USB 功能绑定 vfio-pci，qemu 启动 VM 指定设备。
- 容器 GPU 共享 vs VM：容器场景多进程共享一张卡（靠调度/MPS/MIG/time-slicing 隔离），VM 场景用直通或 vGPU 隔离。

## 八、常见故障排查

### 8.1 驱动安装失败

- 症状：`nvidia-smi` 报 “NVIDIA-SMI has failed because it couldn’t communicate with the NVIDIA driver”、安装 `.run` 提示 “Unable to find the kernel source tree” 或 “An error occurred while performing the step: Building kernel modules”。
- 排查：确认内核头文件/编译器已安装且版本匹配 `uname -r`；检查 Secure Boot（需签名或禁用）；检查 Nouveau 是否黑名单并重建 initramfs；查看 `/var/log/nvidia-installer.log`、`dmesg | grep -i nvidia`；旧驱动残留用 `nvidia-uninstall` 或 `apt purge *nvidia*`；内核升级后重装/DKMS 重建；HWE 内核需对应 headers。
- 验证：`lsmod | grep nvidia`、`nvidia-smi`、`dkms status`。

### 8.2 显卡掉卡

- 症状：`nvidia-smi` 缺失某卡、`lspci` 看不到 GPU、dmesg 出现 “NVRM: GPU at PCI:... has fallen off the bus”、Xid 79。
- 原因：供电不足/电源故障、PCIe 接触不良/转接卡问题、散热过热、驱动/固件问题、GPU 硬件故障。
- 处理：查 `dmesg -T | grep -iE "nvidia|nvrm|xid|pcie"`、`nvidia-smi -q -d ECC`、`nvidia-smi --query-gpu=xid`；关机重新插拔/换槽/换电源；更新驱动/固件；必要时联系厂商 RMA；Xid 79 通常不可恢复，需重启或换卡；单卡故障时在集群调度中摘除该卡/节点。

### 8.3 Xid 错误

- Xid 是 NVIDIA 驱动记录的 GPU 错误码，可在 `dmesg` 或 `nvidia-smi -q`（部分字段）看到。
- 常见：
  - Xid 13/31：图形/非法指令类（用户代码问题或显存访问越界）。
  - Xid 48：Double Bit ECC Error（不可纠正显存错误，需换卡/隔离）。
  - Xid 63/64：ECC page retirement 相关。
  - Xid 79：GPU 掉卡（fallen off the bus），严重。
  - Xid 94/95：Contained/Uncontained ECC 错误。
  - Xid 119/120：GSP/RM 超时或异常。
  - Xid 74：NVLink 错误。
- 处理：记录 Xid 和 GPU Bus ID、时间，结合 dmesg、DCGM 健康检查；区分应用问题（Xid 13 等可复现于特定代码）和硬件问题（Xid 48/79/94 等，需换卡/维修）；对关键训练任务先保存 checkpoint，摘除异常卡后重跑。

### 8.4 显存被占（无进程显示）

- 症状：`nvidia-smi` 显示显存被占用但进程列表为空/找不到进程。
- 原因：进程在容器/其他 PID namespace 中（宿主机可见 PID 但 `ps` 看不到名称）；进程僵尸/D 状态；CUDA context 未释放；另一容器/VM 占用；驱动泄露。
- 处理：`fuser -v /dev/nvidia*`、`lsof /dev/nvidia*`、`nvidia-smi --query-compute-apps=pid,used_memory` 找到 PID；`ps -fp <pid>` 或查 `/proc/<pid>/cgroup` 定位容器；无法 kill 时 `kill -9` 或重启容器/节点；确认不是多租户/调度未隔离；必要时 `nvidia-smi --gpu-reset -i N`（无进程时）。

### 8.5 进程卡死

- 症状：训练/推理进程无输出、GPU 利用率 100% 但任务不前进，或 D 状态、kill 不掉。
- 排查：`nvidia-smi dmon`、`py-spy dump --pid`、`gdb`/`pstack`、`dmesg`、查看是否 NCCL 通信卡住（某卡 hang 会导致 allreduce 卡死）、检查 CPU/内存/磁盘 IO、网络 RDMA。
- 处理：先收集栈和日志，再 SIGTERM/SIGKILL；D 状态需等 IO 或重启节点；NCCL 卡死可设 `NCCL_DEBUG=INFO`、`NCCL_ASYNC_ERROR_HANDLING=1`、`TORCH_NCCL_BLOCKING_WAIT=1`；避免直接 `nvidia-smi --gpu-reset` 在有进程时执行。

### 8.6 Docker 内找不到 GPU

- 现象：`nvidia-smi` 不存在或 `No NVIDIA devices found`、`could not select device driver`。
- 排查：宿主机 `nvidia-smi` 正常否；安装 `nvidia-container-toolkit` 并 `nvidia-ctk runtime configure --runtime=docker` 后重启 docker；`docker info | grep -i runtime` 确认 nvidia runtime；运行加 `--gpus all`；`NVIDIA_VISIBLE_DEVICES` 未被覆盖为 none；旧版需 `--runtime=nvidia`；容器内驱动库版本与宿主不一致（不应在容器内安装驱动）；SELinux/AppArmor/cgroup 设备权限；K8s 中检查 device plugin Pod 是否 Running、节点是否标注 GPU 资源、Pod requests `nvidia.com/gpu: 1`。

### 8.7 温度过高降频

- 现象：`nvidia-smi` 显示温度 > 85-90℃，`Clocks Throttle Reasons` 中出现 SW Thermal Slowdown / HW Thermal Slowdown，算力下降。
- 处理：检查机房进风温度、服务器风扇转速/故障、导风罩、散热片灰尘、GPU 功耗上限设置；提高风扇策略（iDRAC/iLO/IPMI）；降低负载或调整任务调度；若为液冷检查冷却液流量/温度；长期高温会缩短寿命并触发 Xid/掉卡。
- 监控：dcgm-exporter 温度指标设告警阈值（如 80℃ warning、85℃ critical）。

### 8.8 CUDA 版本不匹配

- 现象：`CUDA driver version is insufficient for CUDA runtime version`、`libcudart.so.12: cannot open shared object file`、PyTorch 报 `Found no NVIDIA driver` / `torch.cuda.is_available()=False`、cuDNN 版本不匹配。
- 排查：`nvidia-smi` 看驱动支持的最高 CUDA；`nvcc --version` 看 Toolkit；`ldconfig -p | grep cuda` 看运行时库；`echo $LD_LIBRARY_PATH`；`python -c "import torch; print(torch.version.cuda)"`；检查是否装了 CPU 版 PyTorch。
- 处理：升级驱动到满足要求的版本，或安装匹配当前驱动的 CUDA Toolkit/PyTorch wheel；多版本共存用容器镜像隔离（推荐）或 alternatives/环境变量；cuDNN 与 CUDA 主版本匹配；容器内 CUDA 版本不要高于宿主驱动支持版本。

## 九、训练 / 推理部署概念与运维关注点

### 9.1 训练 vs 推理

| 维度 | 训练 | 推理 |
| --- | --- | --- |
| 负载特点 | 长时、高算力、高显存、多卡多机通信密集 | 在线/离线请求，延迟敏感，显存常驻模型 |
| 框架 | PyTorch DDP/FSDP、DeepSpeed、Megatron、TensorFlow | vLLM、TensorRT-LLM、Triton、ONNX Runtime、SGLang |
| 关键指标 | 吞吐（samples/s、tokens/s）、GPU 利用率、step time、通信占比、loss 收敛 | 延迟（TTFT、TPOT、P99）、QPS、显存占用、并发、吞吐 |
| 运维关注 | 断点续训（checkpoint）、任务调度、故障恢复、数据加载瓶颈、通信网络、长稳 | 模型加载、显存管理、弹性扩缩容、灰度/版本、健康检查、限流 |
| 部署方式 | 训练集群（Slurm/K8s）、作业队列 | API 服务（K8s Deployment/推理服务）、负载均衡 |

- 常见运维动作：训练前检查 GPU 占用与健康（dcgmi diag、nvidia-smi）、驱动/镜像/数据/代码版本、任务启动脚本与日志、checkpoint 落盘到共享存储、监控 GPU 利用率和温度、失败自动重调度；推理服务关注 P99 延迟和 OOM、模型热更新、多副本和 GPU 显存碎片。

### 9.2 多机多卡与 RDMA/IB 网络

- 单机多卡：NCCL 走 NVLink/PCIe；跨机：需要高速网络（InfiniBand 或 RoCEv2 以太网），RDMA 绕过内核/零拷贝，低延迟高吞吐（200G/400G/800G）。
- IB 概念：HCA 网卡、Subnet Manager、LID/GID、P_Key、端口状态 Active、速率；RoCEv2 基于 UDP/IP，需无损网络（PFC/ECN/DCQCN），否则性能差、易丢包重传。
- 运维：`ibstat`、`ibstatus`、`iblinkinfo`、`ibdiagnet`、`perftest`（ib_write_bw、ib_read_bw）测带宽；`rdma link`；检查网卡固件/驱动、链路错误计数（`ibstat`、`ethtool -S`、`nvidia-smi topo -m`、`nvidia-smi nvlink -s`）；确认 NCCL 使用 IB（`NCCL_IB_HCA`、`NCCL_SOCKET_IFNAME`、NCCL_DEBUG=INFO）。
- 存储：训练数据集和 checkpoint 常用并行文件系统（Lustre/GPFS/WEKA）或对象存储，关注吞吐和元数据性能；本地 NVMe 做缓存；checkpoint 频率与存储带宽、失败重训练损失权衡。
- 作业调度：
  - Slurm：HPC 常用，`sinfo`、`squeue`、`scontrol`、`sacct`、`sbatch`，通过 GRES（`--gres=gpu:8`）分配 GPU，支持多节点作业、拓扑感知、抢占/分区。
  - Kubernetes：NVIDIA GPU Operator（自动部署驱动/container toolkit/device plugin/DCGM exporter/MIG manager）、device plugin 暴露 `nvidia.com/gpu`，资源请求/limits 指定 GPU 数；训练任务用 Kubeflow Training Operator / Volcano / Kueue 排队与 gang scheduling；推理用 Deployment/HPA/自建调度。
  - 其他：Ray、Volcano、Slurm on K8s、LXC 隔离。
- 运维关注：节点标签/污点与 GPU 型号调度、独占 vs 共享（MPS/MIG/time-slicing）、队列公平与配额、失败重试、任务日志与监控、节点维护（cordon/drain）、驱动升级需排空 GPU 节点。

### 9.3 性能观察与压测概念

- 方法：先看 GPU 利用率/Tensor Core 利用率、显存占用、功耗/温度/时钟是否降频；再看 CPU/内存/数据加载（DataLoader worker、pin_memory）、磁盘/网络 IO、PCIe/NVLink 带宽、NCCL 通信耗时；使用 profiling 工具（Nsight Systems `nsys`、Nsight Compute `ncu`、PyTorch Profiler、TensorBoard、`torch.profiler`）。
- 训练瓶颈典型信号：GPU 利用率周期性跌到 0（数据加载/CPU 瓶颈）、多卡通信占比高（网络/拓扑）、显存接近上限（OOM/碎片）、温度高降频、checkpoint 写入阻塞训练。
- 推理压测：使用 vLLM benchmark_serving、locust、wrk、Triton perf_analyzer、`nvidia-smi dmon` 观察；关注 TTFT（首 token 时间）、TPOT（每 token 时间）、吞吐、P99 延迟、并发数和显存余量；压测要区分 prefill 与 decode 负载。
- 健康检查：`dcgmi diag -r 2`（会跑 GPU 计算，需停机/排空后执行）、`nvidia-smi -q` 查 ECC/Throttle/PCIe、`nvidia-smi topo -m` 查拓扑、burn-in 压力测试（gpu-burn）验证稳定性与散热。

## 十、校招面试应答范围与加分话术

- 校招对 GPU 岗通常不会要求深度算法，重点考察：基础概念清楚、会读 nvidia-smi、能定位常见故障、有动手搭建/排错经历、了解监控和容器化、知道训练/推理运维关注点。
- 应答结构：先给结论/原理 -> 再给命令/步骤 -> 最后说注意事项和排错经验，体现“能落地”。
- 加分点：
  - 熟悉 nvidia-smi 字段和常见 Xid 含义，能分清驱动故障、硬件故障和应用问题。
  - 会用 dcgm-exporter + Prometheus + Grafana 做 GPU 监控。
  - 了解 NVIDIA Container Toolkit 和 K8s GPU Operator / device plugin。
  - 理解显存估算、混合精度、梯度累积、ZeRO、量化等与运维资源规划的关系（知道概念即可）。
  - 了解 NVLink/PCIe/RDMA/IB 在训练集群的作用，知道 NCCL 通信瓶颈排查思路。
  - 有排错方法论：看日志（dmesg/nvidia-smi/dcgm）-> 分层定位（硬件/驱动/运行时/框架/网络/存储）-> 复现验证 -> 记录和优化。
  - 说清“GPU 利用率低不一定是代码慢，可能是数据、CPU、存储、网络或调度问题”。
- 不要过度承诺：不熟悉的算法细节诚实说明“了解原理，实际以文档/实验验证”。

## 十一、高频面试题与答案

**Q1：GPU 和 CPU 的区别？为什么 AI 用 GPU？**
A：CPU 核心少而复杂，擅长低延迟逻辑控制和串行任务；GPU 有数千个简单并行核心和大带宽显存，擅长矩阵/向量并行运算。深度学习主要是大规模矩阵乘加，天然并行，GPU 吞吐远高于 CPU；配套 Tensor Core 进一步加速 FP16/BF16/TF32 矩阵运算。

**Q2：CUDA 驱动和 CUDA Toolkit 是什么关系？nvidia-smi 上的 CUDA Version 是什么？**
A：驱动管理 GPU 硬件，有最高支持的 CUDA 版本；CUDA Toolkit 是开发工具链（nvcc、runtime、库），程序运行要求驱动版本不低于其所需 CUDA 版本。`nvidia-smi` 显示的 CUDA Version 是驱动支持的最高 CUDA 版本，不是已安装的 Toolkit 版本；用 `nvcc --version` 查看 Toolkit。

**Q3：nvidia-smi 常用参数和关键字段？**
A：`nvidia-smi` 看驱动/CUDA/GPU 利用率/显存/温度/功耗/进程；`-q` 详细信息；`-L` 列 GPU；`--query-gpu=... --format=csv` 脚本采集；`--query-compute-apps` 查进程；`topo -m` 看拓扑；`mig -lgi` 看 MIG。关键字段：GPU-Util 是计算利用率而非显存利用率；Memory-Usage 显存；Temp 温度；Perf P0 最高性能；ECC 不可纠正错误；Clocks Throttle Reasons 降频原因；顶部 CUDA Version 是驱动支持上限。

**Q4：GPU 监控怎么做？常用指标？**
A：宿主机用 nvidia-smi 脚本或更推荐的 DCGM；dcgm-exporter 暴露 Prometheus 指标（9400 端口），Prometheus 采集，Grafana 展示；K8s 用 GPU Operator 或 DaemonSet 部署 dcgm-exporter。关注：GPU 利用率、显存使用/剩余、温度、功耗、ECC SBE/DBE、Xid、PCIe replay、NVLink 错误、降频；告警：高温 >80-85℃、DBE >0、Xid !=0、显存泄漏、GPU 掉卡、长时间零利用。

**Q5：如何在 Docker 容器里使用 GPU？**
A：宿主机装 NVIDIA 驱动和 NVIDIA Container Toolkit，`nvidia-ctk runtime configure --runtime=docker` 配置 runtime 并重启 docker；`docker run --gpus all` 或 `--gpus '"device=0,1"'`，Compose 用 `deploy.resources.reservations.devices`；容器内不装驱动，只装匹配的 CUDA 用户态库/框架。K8s 用 NVIDIA device plugin/GPU Operator 暴露 `nvidia.com/gpu`。

**Q6：驱动安装失败怎么排查？**
A：检查内核头文件/编译工具与 `uname -r` 匹配；Secure Boot 是否阻止未签名模块；Nouveau 是否禁用并重建 initramfs；看 `/var/log/nvidia-installer.log` 和 `dmesg`；清理旧驱动残留；内核升级后需重装驱动或 DKMS 重建；验证 `lsmod | grep nvidia`、`nvidia-smi`。

**Q7：常见 Xid 错误有哪些？Xid 79 是什么？**
A：Xid 是 NVIDIA 驱动记录的 GPU 错误码。Xid 13/31 多为应用非法内存/指令访问；Xid 48 是双比特 ECC 错误；Xid 63/64 是 ECC 页退役；Xid 79 是 GPU 从 PCIe 总线掉卡（fallen off the bus），属于严重硬件/供电/接触/驱动问题；Xid 94/95 是不可纠正 ECC；Xid 119/120 与 GSP/RM 相关。处理时结合 dmesg、时间、GPU 编号、DCGM 健康检查，区分应用问题和硬件问题，硬件问题需隔离/换卡。

**Q8：显存被占但 nvidia-smi 看不到进程怎么办？**
A：进程可能在容器/其他 PID namespace，用 `fuser -v /dev/nvidia*`、`lsof /dev/nvidia*` 或 `/proc` 找 PID 并查 cgroup 定位容器；可能是进程僵尸、CUDA context 未释放或驱动残留；无进程时可用 `nvidia-smi --gpu-reset` 或在维护窗口重启；同时检查是否多租户/调度未隔离。

**Q9：训练任务卡住/进程 kill 不掉怎么排查？**
A：先用 `nvidia-smi dmon`、`py-spy`/gdb 看栈和 GPU 状态，检查是否 NCCL 集合通信卡死（单卡 hang 拖住全部卡）、CPU/内存/IO 瓶颈、Xid/dmesg；检查是否 D 状态（不可中断 IO）；尝试 SIGTERM/SIGKILL，必要时重启节点；NCCL 可开 `NCCL_DEBUG=INFO`、设置超时/异步错误处理辅助定位；不要在有进程占用时强行 GPU reset。

**Q10：GPU 温度过高降频怎么处理？**
A：`nvidia-smi -q` 看 Clocks Throttle Reasons 是否 Thermal Slowdown；检查机房温度、风扇、导风罩、散热片积灰、液冷流量；查看 BMC 风扇策略并调高；临时降功耗/减载；长期监控温度告警并优化散热/机柜布局。

**Q11：CUDA 版本不匹配报错怎么解决？**
A：确认报错层（驱动/运行时/框架）：`nvidia-smi` 看驱动最高 CUDA，`nvcc --version` 看 Toolkit，`ldconfig -p | grep cuda`、`LD_LIBRARY_PATH` 和框架打印的 CUDA 版本；升级驱动或安装匹配的 Toolkit/PyTorch wheel，cuDNN 主版本匹配；多版本用容器镜像隔离，容器内 CUDA 不高于宿主驱动支持版本。

**Q12：GPU 服务器和普通服务器有什么不同？**
A：GPU 服务器有 PCIe x16 多槽、大功率供电、高风量/液冷散热、NVLink/NVSwitch 多卡互联、大容量内存、高速本地盘和 RDMA/IB 网卡；整机功耗和散热远高于普通服务器，需要关注供电、承重、进风温度、PCIe 拓扑/NUMA 亲和和硬件健康（ECC、Xid）。

**Q13：NVLink、PCIe、RDMA/IB 分别是什么？**
A：PCIe 是 CPU/GPU 通用总线，带宽相对有限；NVLink 是 NVIDIA GPU 间高速互联，多卡训练通信走 NVLink 比 PCIe 快数倍，NVSwitch 可全互联；RDMA（IB 或 RoCEv2）用于多机低延迟高吞吐通信，绕过内核零拷贝；NCCL 会选择拓扑最优路径做集合通信。多机训练性能依赖 IB/RoCE 网络无损配置（PFC/ECN）和拓扑正确。

**Q14：GPU 直通和 vGPU 区别？**
A：直通是把整块物理 GPU 分配给一台 VM 独占，性能接近物理机，配置简单但利用率低；vGPU 通过 vGPU Manager 和 Guest 驱动把一张 GPU 按显存/算力切分给多台 VM，需要 NVIDIA vGPU 许可和受支持的 GPU，适合 VDI/图形/轻量推理。容器场景则通过共享（MPS/MIG/time-slicing）实现多任务共享。

**Q15：训练和推理运维关注点有什么不同？**
A：训练长时、多卡多机通信密集，关注 GPU 利用率、吞吐、step time、通信/数据加载瓶颈、checkpoint 与断点续训、故障重调度、散热长稳；推理性延迟敏感，关注 TTFT/TPOT/P99、QPS、并发、显存占用与 OOM、模型加载与热更新、限流扩缩容。两者都要监控硬件健康和驱动版本一致性。

**Q16：K8s 中怎么调度 GPU？**
A：NVIDIA GPU Operator 自动部署驱动、container toolkit、device plugin、dcgm-exporter、MIG manager；device plugin 把 GPU 作为扩展资源 `nvidia.com/gpu` 上报，Pod 在 requests/limits 中申请数量（通常 limits 必填且整数），调度器按资源分配；多卡训练可配合拓扑感知调度、Volcano/Kueue gang scheduling；MIG 场景申请 `nvidia.com/mig-*` 资源；监控用 DCGM Exporter 指标。

**Q17：GPU 服务器常见故障有哪些？**
A：驱动安装失败/内核升级后失效、显卡掉卡（Xid 79）、Xid 错误/ECC 错误、显存泄漏或被占、进程卡死/NCCL 卡死、容器找不到 GPU、温度过高降频、CUDA 版本不匹配、PCIe/NVLink 错误、电源/散热故障、GPU 利用率低（数据/CPU/存储/网络瓶颈）。排错按硬件 -> 驱动 -> 运行时/容器 -> 框架/网络/存储 -> 应用逐层定位，结合 nvidia-smi、dmesg、DCGM 和监控平台。

**Q18：你怎么理解 AI 基础设施运维？**
A：AI 基础设施是“GPU 服务器 + 高速网络 + 共享存储 + 调度平台 + 监控运维”的组合。运维要保障硬件健康、驱动/容器环境一致、GPU 资源高效利用、训练任务稳定可恢复、推理服务低延迟高可用；同时做好容量规划、故障隔离、监控告警和自动化，不能只盯单卡，要关注整机、集群和任务层。
