# K90 支持与修改同步账本

K90 来源锁定见 `manifests/k90-sources.toml`。本表记录每项 K90 已验证修改/硬件事实的去向；`patch` = 已摘为 fork 内提交/补丁并过主机测试；`pending` = 已确认来源、待排期；`n/a` = 与 NativeMetal 无关，仅存档引用。

## 已同步（k90/integration）

| 项 | K90 来源 | NativeMetal 落点 | 状态 |
| --- | --- | --- | --- |
| G49：8/16 位整数顶点格式绑定 float/half 输入时做数值转换（VFD `_USCALED`/`_SSCALED` + `VFD_DECODE_INSTR._float`） | `k90-top@ef24107:docs/analysis/2026-12-25-unixnu-nativemetal.md` §6.1；`k90-kernel@e46ed47:tools/userland-driver/annibalemetal.m`（顶点反射） | 摘取 UniXNU/NativeMetal#105（`cdccbd7`）到 `k90/integration`；缓存 tag 升到 `v124`；测试合并当前 main 的 v129/v130 与新 v122 用例 | patch（提交 ca391a4） |
| G50：未提交命令缓冲的 `waitUntilCompleted` / `waitUntilScheduled` 阻塞到状态且不丢工作；封存后 `addCompletedHandler:` 受保护 | `k90-top@ef24107:docs/analysis/2026-12-25-unixnu-nativemetal.md` §6.2；`k90-kernel@e46ed47:tools/userland-driver/annibalemetal_commandbuffer*.inc` | 摘取 UniXNU/NativeMetal#118（`b6e3dbb`）到 `k90/integration`；测试注册合并 | patch（提交 99f8b25） |
| A830 硬件事实（chip id、GMEM、GMU chip id、固件哈希、初始化 23 步、annibale profile） | `k90-kernel@e46ed47:xnu/files/bsd/dev/adreno8/adreno8.c:1-35`；`k90-userland@25b6d6f:firmware-gen8/`；`pagani@c888efd:drivers/Adreno830/` | `docs/k90/hardware-facts.md`、`architecture.md`、`gap-matrix.md` | doc |

## 待排期（pending）

| 项 | K90 来源 | 说明 |
| --- | --- | --- |
| 浮点原子运算（`atomic_float` 加法走 `nir_lower_atomics` 的 CAS 循环；其余浮点原子拒绝） | `2026-12-25-unixnu-nativemetal.md` §6.3；上游候选 #103 | 需评估在锁定 Mesa pin 下与 K90 实现的差异后摘取 |
| 计算着色器 SIMD 宽度（MPS 期望 32-lane；K90 现返回 ir3 实际 64） | 同上 §6.3；上游候选 #108 | 改为虚拟 32 宽会影响 A830 计算兼容性，先与设备线确认是否走 MPSGraph/Espresso 路径 |
| A830 私有内存 wave 翻倍勘误、workgroup barrier 不可满足不退出进程、未绑定颜色附件写掩码 | `2026-12-25-unixnu-nativemetal.md` §7.2；上游 #122/#92 | 核对 NativeMetal 当前行为（可能已被 main 修复）后决定是否摘取 |
| 超大着色器 spill 内存占用（上游 #102） | 同上 §7.1 | 仅在大型游戏编译出现内存问题时采用 |
| UBWC 压缩画面直接送显（上游 #104） | 同上 §7.1 | 与设备线 DPU/显示路径一起评估 |
| `device const` 加载重排（`4e85bc3`） | 同上 §7.1 | 离线无法确认缓存一致性，等 `nm-gpubench` 基线数据 |
| A830 chip/profile/Gen8 门控与 PM4 发射器 | 上游 #98/#99/#97/#104/#106/#107 + `pagani@c888efd:drivers/Adreno830/` | M4 主体工作，见 `gap-matrix.md` K3/K5 |

## 不搬入（n/a）

- AnnibaleMetal 的私有 ObjC 类布局、`annibalemetal*.inc` 的对象/命令封装、msm DRM 形状的 AnnibaleGPU 请求布局（`k90-kernel@e46ed47:xnu/files/iokit/Kernel/AnnibaleGPU.cpp:4-26`）——NativeMetal 走 `NativeAdrenoABI v2` 与自写 PM4 发射器，只采用其硬件事实与已验证修复。
- Mesa freedreno Gallium 的 K90 补丁（`k90-userland@25b6d6f:tools/mesa/*.patch`）——保留作参考，不移植到 NativeMetal。
