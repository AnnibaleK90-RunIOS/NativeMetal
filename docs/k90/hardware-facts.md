# K90（annibale）Adreno 830 硬件事实表

来源锁定见 `manifests/k90-sources.toml`。标注格式 `repo@commit:path:line`。未在 K90 板级证据中确认的条目明确写"待确认"，不当作事实使用。

## 1. 身份与基本参数

| 项 | 值 | 来源 |
| --- | --- | --- |
| GPU | Adreno 830（Gen8，SM8750） | `k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:1-2`；`device@425c689:board.toml:8` |
| 内核驱动勘误世代 | gen8_0_0 / gen8_0_1（KGSL 名） | `pagani@c888efd:drivers/Adreno830/A830HwInit.h:3` |
| chip id | Pagani 驱动用 `0x44050001`（gen8-0-1） | `pagani@c888efd:drivers/Adreno830/A830Regs.h:3`、`Adreno830Board.h:85` |
| K90 实际 DT compatible/chip id | 厂商配置写 `qcom,adreno-gpu-gen8-0-0`；K90 dts 尚未填 GPU 节点 → **待 K90 板级确认** | `k90-userland@25b6d6f:firmware-gen8/README.md:3`；`device@425c689:dts/annibale.dts:78` |
| GMU chip id | `0x08000100`（GMU rev 8.0.1） | `pagani@c888efd:drivers/Adreno830/A830Regs.h:521` |
| GMEM | 12 MiB，基址 `0x04000000`（对齐 64 MiB） | `k90-userland@25b6d6f:firmware-gen8/README.md:3`；`pagani@c888efd:drivers/Adreno830/A830Regs.h:384-385` |
| GPU SMMU 页表 | 4 KiB；K90 内核配置 4 KiB CPU 页（`[arch] page_size = 4096`） | `device@425c689:board.toml:13-19`；`k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:35`（步骤 9：4 KiB SMMU mapping stream 5/context 2） |

## 2. 固件

| 文件 | 大小 | SHA-256 | 来源 |
| --- | --- | --- | --- |
| gen80000_gmu.bin | 88896 | `1ad8175e6cd01ea76c64d20b83600038c52dd29844b48d57b11b769b038863a5` | `k90-userland@25b6d6f:firmware-gen8/gen80000-manifest.json` |
| gen80000_sqe.fw | 111476 | `30ee3301534f95799d4afaf73864f3c369baa5a5dea8481e7f0cb8cc941f396c` | 同上 |
| gen80000_aqe.fw | 25044 | `67562ad5baae3a133c92a6e48a9d1b1a9a867fe2f85b49324e244e963f3b89c5` | 同上 |
| gen80000_zap.mbn | 12088 | `297318258cb36e5cf6205332a424735c0f9c8f4ba3f9382a6b1d409431b136f7`（测试机） | `k90-userland@25b6d6f:firmware-gen8/README.md:7-9` |

- ZAP 必须用目标手机自身 `/odm/firmware/gen80000_zap.mbn`，不能用 linux-firmware 的 `qcom/sm8750/gen80000_zap.mbn`（`firmware-gen8/README.md:9-10`）。
- 内核从根盘 `/fw/` 读取四个文件；打包时保留 `LICENSE.qcom.txt` 与 `NOTICE.qcom.txt`（`firmware-gen8/README.md:12-20`）。

## 3. 初始化时序（K90 已验证，adreno8 探针步骤）

`k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:5-35` 给出 23 步序列，节选：
1. QFPROM `speed_bin`、CMD DB 电源轨等级与 BCM 描述（L6）。
2. GPUCC 配置读（L7）。
3. CX 电源使能，保留原 GDSCR 配置（L8）。
4. CX retention、fuses、GBIF、RSCC 读（L9）。
5. CX、GMU、总线时钟；GMU 默认时钟源 19.2 MHz 晶振（L10）。
6. GMU 复位、电源、HFI、中断与计数器读（L11）。
7. DTCM 两字写/读并恢复原值（需 CM3 复位）（L12）。
8. SMMU 能力、stream、context 读（L13）。
9. 固件保留区、HFI 队列与 stream 5 / context 2 的 4 KiB SMMU 映射（L14）。
10. `gen80000` GMU 固件加载与回读校验（L15）。
11. SCM CX 寄存器初始化与 GMU 启动（沿用宿主 DDR votes）（L16）。
12. HFI 队列启动与版本校验（L17）。
13. 性能与带宽表（L18）。
14. 准备 GPU 缓冲、使能 CB0、启动 HWSCHED 并服务 GMU 内存请求（L19）。
15. 160 MHz / BW2 DCVS 请求与 GMUCX 状态（需 keep + 宿主冷复位）（L20）。
16. 回读 GPU SMMU context 0、routing、页表与 fault 状态（L21）。
17. OOB、GPU 寄存器、SQE/AQE 与 CP 初始化（L22）。
18. PAS 13 zap 认证（L23）。
19. 退出安全模式（L24）。
20. GPU scratch 写/读验证（L25）。

## 4. 与 NativeMetal/A740 的参数对照

| 项 | A740 / A750（NativeMetal 主线） | A830（K90 / Pagani 参照） | 来源 |
| --- | --- | --- | --- |
| chip id | A740 `0x43050a01`、A750 `0x43051401` | `0x44050001`（待 K90 确认 gen8-0-0/0-1） | `NativeMetal@2ff51c48:schema/include/native_metal/resource_contract.h:14-15`；`pagani@c888efd:drivers/Adreno830/A830Regs.h:3` |
| GMEM 可用 | A740/A750 常量在 `cpp/pm4-a740/src/gmem_a740.cpp` | 12 MiB | `pagani@c888efd:drivers/Adreno830/A830Regs.h:385` |
| 支持门控 | `is_supported_adreno_chip()` 只放行 740/750 | A830 被拒 → 需新门控/新 profile | `NativeMetal@2ff51c48:schema/rust/src/resource.rs:4-9`；`rust/backend-xnu-adreno/src/lib.rs:664-666`；`cpp/air-to-nir/src/air_to_nir_cabi.cpp:269-281` |
| 板级 profile | 无 annibale | Pagani `A830ProfileAnnibale` 为默认，序列/数值来自 K90 XNU 实测，13T 测量优先（上电、PLL、host rail/DDR votes、SCM init） | `pagani@c888efd:drivers/Adreno830/A830Profile.h:6-12` |
| ABI | `NativeAdrenoAbiVersion = 2`，对外方法 Query/BoAlloc/BoMap/BoFree/Submit/WaitFence/CreateQueue/GetDeviceInfo 等 | Pagani 同 ABI v2（`chip_id` 字段在 DeviceInfo） | `Adreno740@9bf9160:NativeAdrenoABI.h:10-35,203`；`pagani@c888efd:drivers/Adreno830/NativeAdrenoABI.h:11-35,154` |
| 固件文件 | Adreno740 的固件默认值表（`NativeAdrenoFirmwareDefaults.cpp`） | `gen80000_{gmu.bin,sqe.fw,aqe.fw,zap.mbn}` | `k90-userland@25b6d6f:firmware-gen8/README.md:3-10` |

## 5. 待确认项（进入 M3/M5 前必须补）

- K90 DT 中 GPU/GMU/SMMU 节点的 `compatible`、`reg`、`qcom,gpu-freq`、regulator/GPUCC 描述（当前 `dts/annibale.dts:78` 明确 GPU SMMU 仍 disabled）。
- K90 实际 chip id 是 `0x44050000`（gen8-0-0）还是 `0x44050001`（gen8-0-1）——以 K90 启动日志/寄存器读回为准。
- K90 的 GMU/CP 固件在 UniXNU 打包位置的最终路径（与设备线 handoff 对接）。
- K90 HackiOS 在真机验证过的 UBWC/GMEM 192×32 分块参数在 A830 上的具体数值表（从 `k90-top` 的 12-27 合同文档与 adreno8 源码核对后填入）。
