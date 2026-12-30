# K90 HackiOS 图形栈解构（六层）

来源锁定：`k90-kernel@e46ed47`、`k90-userland@25b6d6f`、`k90-top@ef24107`（见 `manifests/k90-sources.toml`）。每条结论后标注 `repo@commit:path:line`。本文只描述 K90 现有栈（HackiOS iOS 26.6.2），不是 NativeMetal 现状。

## 1. 分层总览

| 层 | 位置 | 职责 | 关键证据 |
| --- | --- | --- | --- |
| L1 固件 | `k90-userland/firmware-gen8/` | GMU/SQE/AQE 固件与 ZAP 认证镜像；根盘 `/fw/` 读取 | `k90-userland@25b6d6f:firmware-gen8/README.md:1-12` |
| L2 内核 GPU 驱动 | `k90-kernel/xnu/files/bsd/dev/adreno8/`（31 文件，约 1.27 万行） | SM8750/A830 上电、时钟、GMU/HFI、SMMU、BO/地址空间、HWSCHED、自检探针 | `k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:1-35` |
| L3 内核用户客户端 | `k90-kernel/xnu/files/iokit/Kernel/AnnibaleGPU.cpp` + `.inc` | IOKit 服务 `AnnibaleGPU`，对外提供 Linux msm DRM 形状的请求接口 | `k90-kernel@e46ed47:xnu/files/iokit/Kernel/AnnibaleGPU.cpp:1-26` |
| L4 Metal 前端 | `k90-kernel/tools/userland-driver/annibalemetal*.inc`、`annibalemetal.m`（42 文件） | 实现 MTLDevice/MTLCommandQueue 等协议、管线反射、编码与提交 | `k90-kernel@e46ed47:tools/userland-driver/annibalemetal.m:1-50` |
| L5 AIR 编译器 | `k90-userland/tools/mesa/air/`（约 115 文件，AIR→NIR→ir3）与 `libannibaleair.dylib` | Metal AIR 位码解析、NIR 生成、ir3 编译与缓存 | `k90-kernel@e46ed47:tools/userland-driver/annibalemetal.m:46-50`；`k90-userland@25b6d6f:tools/mesa/air/air_to_nir.c` 等 |
| L6 Mesa Gallium | `k90-userland/tools/mesa/`（freedreno 26.2.5 + `annibale-drm` 垫片） | 状态管理、PM4 命令生成、BO 分配/提交；垫片把 msm DRM ioctl 转成 AnnibaleGPU 请求 | `k90-kernel@e46ed47:xnu/files/iokit/Kernel/AnnibaleGPU.cpp:4-10`；`k90-userland@25b6d6f:tools/mesa/annibale-drm/annibale_drm.c` |

## 2. 各层要点

### L2 内核 GPU 驱动（adreno8）
- 初始化是编号步骤的探针序列：QFPROM/CMD DB 电源轨等级、GPUCC 读、CX 电源与保留、CX/GMU/总线时钟（GMU 默认 19.2 MHz 晶振）、GMU 复位/电源/HFI、DTCM 读写、SMMU 能力与流/上下文、固件保留与 HFI 队列、`gen80000` GMU 固件加载回读、SCM CX 寄存器与 GMU 启动、HFI 队列启动与版本校验、性能/带宽表、CB0 与 HWSCHED 启动、DCVS 请求、SMMU context 0 回读、OOB/寄存器/SQE/AQE/CP 初始化、PAS 13 zap 认证、退出安全模式、scratch 读写验证（`k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:1-35`）。
- 不打开 `adreno8=N` 时不做任何 GPU 访问；寄存器访问先记日志，供常驻 loader 保留最后一次访问（同上文件 1-4 行）。

### L3 AnnibaleGPU 用户客户端
- 头注写明对外接口就是 Linux msm DRM 驱动那套：每个请求是 user client 的一个 selector，结构体进出一致；`mmap` 由对应类型的 client memory 承担（`k90-kernel@e46ed47:xnu/files/iokit/Kernel/AnnibaleGPU.cpp:4-10`）。
- 覆盖范围：参数查询、BO 创建/告知 GPU 地址/映射/释放、命令缓冲提交、等待完成（同上 11-13 行）。
- BO 是 wired 内存，映射前不进 SMMU；进入 3D 核 SMMU context 时按物理页登记，创建时清零、写合并（boot-arg `gpu_cached=1` 改为普通内存并在提交时刷出）（同上 14-20 行）。
- 两个非 Linux 请求：IOSurface 内存缓冲（`surfaceBuffer()`，用于显示与跨进程画面）与调用者自身内存缓冲（`memoryBuffer()`，给 Metal 零拷贝）（同上 21-23 行）。
- 当前限制：无中断（每 0.2 ms 轮询等待）、所有客户端共用一个地址空间、无 fence、无 fd 形式缓冲；GPU 卡死会上报，`gpu_recover=1` 时复位重启（同上 24-29 行）。

### L4 AnnibaleMetal 前端
- Metal 插件设备对象是真实 ObjC 类；`MTLAddDevice` 要求对象实现 `initWithAcceleratorPort:` 并同时符合 MTLDevice 与私有 MTLDeviceSPI（两者断言，失败致命）；`featureProfile`、`maxBufferLength`、`supportsVertexAmplificationCount:` 四个方法后其余由 `_MTLDevice` 填表（`k90-kernel@e46ed47:tools/userland-driver/annibalemetal.m:1-12`）。
- 资源路径：`initWithAcceleratorPort:` 自己打开 `AnnibaleGPU` 服务（`IOServiceOpen` type 0，再以 msm 形状请求走 `IOConnectCallStructMethod`）；Metal buffer 就是内核 GEM 分配：`kMsmGemNew (0x42)`、`kMsmGemInfo (0x43)` 取 IOVA、`IOConnectMapMemory64` 取 CPU 映射、`kDrmGemClose (0x09)` 释放（同上 20-24、31-34 行）。
- 计算路径：Metal 把函数 LLVM 模块经 `-[_MTLFunction bitcodeData]` 交给驱动，前端在 `libannibaleair.dylib`（经 `tools/mesa/air/air_metal.h` 契约调用）（同上 46-50 行）。

### L5 AIR 编译器
- 源码 `k90-userland/tools/mesa/air/`：`air2nir.c`、`air_metal*.inc`（约 4.87 万行总量含生成片）、AIR 2.x 位码→NIR→ir3，配合 Mesa 26.2.5 freedreno（`k90-userland@25b6d6f:tools/mesa/air/`、`k90-top@ef24107:docs/analysis/2026-12-27-wave5-metal-air-gles-contracts.md`）。
- 契约细节与已知取舍见 `k90-userland@25b6d6f:docs/air.md`、`docs/air-report.md`。

### L6 Mesa Gallium + 垫片
- `tools/mesa/annibale-drm/annibale_drm.c` 在 Mesa 内替代 libdrm；`tools/mesa/` 下系列补丁（`fd-submit-merge.patch`、`ir3-compile-queue-probe.patch`、`freedreno-ssbo-offset-4.patch` 等）是 K90 已落地的 Mesa 调整（`k90-userland@25b6d6f:tools/mesa/`）。

## 3. 与 NativeMetal 对照的接口差

| 维度 | K90 现有栈 | NativeMetal 主线 | 证据 |
| --- | --- | --- | --- |
| 内核接口 | AnnibaleGPU，msm DRM 形状请求（GemNew/Info/Close 等） | `NativeAdrenoABI v2`，固定记录 + 外部方法（Query/BoAlloc/BoMap/Submit/WaitFence/CreateQueue/GetDeviceInfo…） | `k90-kernel@e46ed47:xnu/files/iokit/Kernel/AnnibaleGPU.cpp:4-13`；`Adreno740@9bf9160:NativeAdrenoABI.h:10-35` |
| 命令流 | Mesa freedreno Gallium 生成 PM4 | 自写 `cpp/pm4-a740` 发射器 | `NativeMetal@2ff51c48:README.md:1-5` |
| 着色器 | `libannibaleair`（AIR→NIR→ir3）+ Mesa | `cpp/air-to-nir`（AIR 2.9→NIR→IR3 + 磁盘缓存） | `NativeMetal@2ff51c48:README.md:5` |
| 支持的 GPU | A830 | A740 / A750（A830 在 backend 打开时直接拒绝） | `NativeMetal@2ff51c48:rust/backend-xnu-adreno/src/lib.rs:664-666`；`cpp/air-to-nir/src/air_to_nir_cabi.cpp:269-281` |
| 内存/IOVA | GPU 4K SMMU context，DMA 页表；CPU 侧 16K/4K 依内核 | 混合 16K/4K CPU + 4K GPU IOVA（2 MiB/64 KiB 对齐） | `NativeMetal@2ff51c48:README.md:5` |
| 同步 | 无中断、轮询等待 | Method 21 SubmitManifestFlex、fence/shared event | `k90-kernel@e46ed47:xnu/files/iokit/Kernel/AnnibaleGPU.cpp:24-25`；`NativeMetal@2ff51c48:README.md:5` |

## 4. 对 NativeMetal 移植的直接含义

1. A830 进入 NativeMetal 需要三件事同时成立：内核侧 `NativeAdreno` 服务在 K90 上提供 ABI v2 且上报 A830 chip id；NativeMetal 的 chip/Gen8 门控放行 A830；PM4/UBWC/GMEM 发射器按 A830 参数工作。
2. K90 现有 AnnibaleGPU 的 msm 接口不能直接被 NativeMetal 使用；但它记录的硬件事实（电源轨、时钟、SMMU、固件、初始化顺序）是内核侧 A830 实现的依据。
3. 社区已存在同 SoC 的 `NativeAdrenoABI v2` A830 内核驱动（`IssacL04/UniXNU-Pagani-Drivers@c888efd:drivers/Adreno830/`，92 文件），其 `A830Profile.h` 默认 profile 就叫 `A830ProfileAnnibale`，按 K90 的序列与数值走（`pagani@c888efd:drivers/Adreno830/A830Profile.h:6-12`）。这决定 M3 的候选路线是"扩展 Adreno740"或"vendor Pagani Adreno830"，而不是从零写 A830 内核驱动。
