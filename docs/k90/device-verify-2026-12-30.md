# K90 真机核验记录（2026-12-30，Android 16 / 序列号 35a6698b）

设备当时在 Android ADB（`adb devices` 可见 `35a6698b device`），`adb shell su -c` 可用（KernelSU）。只做了只读查询，没有改设备状态、没有刷机。

## 1. 身份（DT `soc/qcom,kgsl-3d0@3d00000`）

| 属性 | 真机值 | 结论 |
| --- | --- | --- |
| `qcom,chipid` | **`0x44050001`** | 确认 gen8-0-1，不是 `0x44050000`；与 Pagani `A830Regs.h:3` 一致 |
| `qcom,gpu-model` | `Adreno830v2` | 对应 `/sys/class/kgsl/kgsl-3d0/gpu_model` 同值 |
| `qcom,ubwc-mode` | `5` | 与 `NM_ADRENO830_UBWC_VERSION = 5` 一致 |
| `qcom,min-access-length` | `32` | |
| `reg`（7 段） | `0x3d00000+0x40000`, `0x3d50000+0x10000`, `0x3d61000+0x3000`, `0x3d9e000+0x2000`, `0x10900000+0x80000`, `0x10048000+0x8000`, `0x10b05000+0x1000` | GPU 寄存器窗口。注意 0x3d61000 段是 0x3000（Pagani `A830Regs.h` 的基址表需按此核对） |
| `interrupts` | GIC SPI 300（`0x12c`）与 80（`0x50`），各 4 | 需与 Adreno740 的 IRQ 表核对 |
| `clock-names` | `gcc_gpu_memnoc_gfx`, `gpu_cc_ahb`, `apb_pclk` | 只有 3 个时钟，不是 740 那套列表 |
| `zap-shader` | 目录（memory-region + name），无 `firmware-name` 属性 | ZAP 由 kgsl 按内存区加载 |
| `reserved-memory` | 有 `gpu_microcode_region@9b09a000` | 代码区基址 0x9b09a000（大小待读 `size`） |
| `qcom,kgsl-iommu@3da0000` | 有 `gfx3d_user`/`gfx3d_lpac`/`gfx3d_secure`，`power-domains`、`reg` 齐 | 设备线 dts 可照此补 GPU SMMU 节点 |

`/sys/class/kgsl/kgsl-3d0/gpu_available_frequencies`：`1100000000 1050000000 967000000 900000000 832000000 734000000 660000000 607000000 525000000 443000000 389000000 342000000 222000000 160000000`（14 档，最高 1100 MHz）。

## 2. 固件（`/vendor/firmware`、`/odm/firmware`）

| 文件 | 真机大小 | 真机 SHA-256 | HackiOS 仓库版本（`firmware-gen8/`） | 结论 |
| --- | --- | --- | --- | --- |
| gen80000_gmu.bin | 88896 | `1ad8175e...3863a5` | 同 | 一致 |
| gen80000_sqe.fw | 111892 | `9c8f009bea112d7c06dd2ccb67e889999459e53b92f0f4859f5ea0db067ad6b5` | 111476 / `30ee3301...` | **不一致** |
| gen80000_aqe.fw | 25340 | `f04cb97e1e629b9003a26c5670b8f7e5b7bfeca95d35b2abd581fd8672efed20` | 25044 / `67562ad5...` | **不一致** |
| /odm/firmware/gen80000_zap.mbn | 12088 | `3ebc2e965833030d277e0e7f2da3877dc4c0e465d1190a9b5f3c6f47f97c4563` | README 记测试机 12088 / `29731825...` | 随系统版本变化，必须用目标机自身的 |

结论：UniXNU 里 K90 的 GMU/SQE/AQE/ZAP 应打包**真机 `/vendor/firmware` + `/odm/firmware`** 的版本（按上表哈希锁定），不能直接拿 HackiOS 仓库的 linux-firmware 版 gen80000 SQE/AQE。GMU 两者相同。

## 3. 本次**没有**验证的

- NativeMetal A830 用户态/内核驱动在 UniXNU 上运行（M4 未完成，设备线也还没有 GPU 组件）。
- 真机 A830 的 GMEM 12 MiB、GMU chip id `0x08000100`（本次未进 debugfs / KGSL 内部读）。
- 任何 HackiOS 启动或 UniXNU 镜像（设备本次保持 Android 不动，避免和设备线抢机）。
