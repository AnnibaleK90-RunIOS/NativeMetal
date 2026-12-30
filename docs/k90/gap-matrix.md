# K90 HackiOS 栈 vs NativeMetal 差距矩阵与移植 backlog

来源锁定见 `manifests/k90-sources.toml`。状态列：`done`=已有可直接用；`port`=需移植；`gap`=缺失需新做；`n/a`=不适用。

| 编号 | 能力 | K90 现有栈 | NativeMetal 主线 | 状态 | backlog |
| --- | --- | --- | --- | --- | --- |
| K1 | GPU 上电/时钟/电源/固件/GMU 初始化 | adreno8 23 步探针序列（`k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:5-35`） | Adreno740 支持 A740/A750 | port | M3 内核路线：扩展 Adreno740 或 vendor Pagani Adreno830（其默认 profile 即 annibale，`pagani@c888efd:drivers/Adreno830/A830Profile.h:6-12`） |
| K2 | 用户态内核接口 | AnnibaleGPU，msm DRM 形状（`AnnibaleGPU.cpp:4-26`），无 fence/中断/多地址空间 | NativeAdrenoABI v2（Query/BoAlloc/BoMap/Submit/WaitFence/CreateQueue/GetDeviceInfo…，`Adreno740@9bf9160:NativeAdrenoABI.h:10-35`） | port | NativeMetal 走 ABI v2；内核侧提供 A830 的 ABI v2 服务；不移植 msm 垫片 |
| K3 | chip/Gen8 门控 | A830 原生 | 只放行 740/750，A830 被 backend 拒绝（`NativeMetal@2ff51c48:rust/backend-xnu-adreno/src/lib.rs:664-666`、`schema/rust/src/resource.rs:4-9`） | gap | A830 chip id/profile 与 Gen8 门控（参考上游 #98/#99/#106 拆分） |
| K4 | AIR→NIR→IR3 编译器 | `libannibaleair`（`k90-userland@25b6d6f:tools/mesa/air/`）；G49 顶点格式转换、浮点原子 CAS、SIMD 宽度取舍（`k90-top@ef24107:docs/analysis/2026-12-25-unixnu-nativemetal.md:6.1-6.3`） | `cpp/air-to-nir`（AIR 2.9→NIR→IR3） | port | 复用 K90 已验证修正（G49、G50/#118、浮点原子 CAS、32-lane SIMD 取值评估）为 `patches/k90/` |
| K5 | PM4 命令流 | Mesa freedreno Gallium（`k90-userland@25b6d6f:tools/mesa/`） | 自写 `cpp/pm4-a740`，只认 A740/A750 | gap | A8XX PM4 发射器、VSC/FBF、UBWC/GMEM 规划（参考 #97/#99/#104） |
| K6 | 内存/IOVA | 4 KiB GPU SMMU context（adreno8 步骤 9/16）；BO 物理页登记（`AnnibaleGPU.cpp:14-20`） | 混合 16K/4K CPU + 4K GPU IOVA（README:5） | port | backend-xnu-adreno 对 A830 device info/va_start/va_size 的处理与 4K 页对齐校验 |
| K7 | 同步/等待语义 | 轮询等待，无 fence（`AnnibaleGPU.cpp:24-25`） | Method 21 SubmitManifestFlex、fence/shared event（README:5） | done（NativeMetal 侧） | 验证 K90 内核侧 fence 语义；带 G50/#118 回归场景 |
| K8 | 显示合成/扫描输出 | IOSurface 缓冲直通（`AnnibaleGPU.cpp:21-23`）；HackiOS 有 120 fps 数据 | UBWC 4.0 direct/companion DPU scanout（README:5） | port | 与设备线 handoff 对接 display/IOGPU 呈现路径 |
| K9 | OpenGL ES / yInvert / PVRTC | 已实现并在应用验证（`2026-12-25-unixnu-nativemetal.md` §3） | 主线无 yInvert 等 | gap | 仅当设备线需要 GLES 时排期，默认不进入主线验收 |
| K10 | 固件 | gen80000 四件套 + 哈希（`hardware-facts.md` §2） | Adreno740 固件默认值表 | port | 在 Adreno740 fork 加 gen80000 固件条目与校验 |
| K11 | 测试/基准 | 100+ 真机脚本与 nm-gpubench 可对照的读数（`k90-top` tools/k90auto、`2026-12-25-unixnu-nativemetal.md` §7.1） | `tools/nm-gpubench`、`tools/nm-emit-replay` | done/port | 真机 A/B 用 nm-gpubench 场景；回放用 nm-emit-replay |

## 移植顺序（与里程碑对应）

1. M2：K4 的已验证修正与 K1 的硬件事实先落文档/补丁，不依赖 A830 内核驱动。
2. M3：K1/K2/K10 内核侧定案（Adreno740 扩展或 vendor Pagani Adreno830），产出可编译的 A830 组件。
3. M4：K3 → K5 → K6 用户态/发射器/后端，最后 K8 与设备线 handoff。
4. K9 不阻塞主线，单独排期。
