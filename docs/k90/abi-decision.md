# ABI 与内核路线定案（M3）

日期：2026-12-30。比较对象：`Adreno740@9bf9160`（上游主线内核驱动，支持 A740/A750，NativeMetal 主线的配套驱动）与 `pagani@c888efd:drivers/Adreno830/`（社区 SM8750 原生驱动，自带 annibale profile）。

## 对照

| 维度 | Adreno740（fork 目标） | Pagani Adreno830 | 依据 |
| --- | --- | --- | --- |
| 代码规模 | 80 文件 / 17,113 行 | 92 文件 / 26,266 行 | `wc -l` 统计（9bf9160 / c888efd） |
| ABI 版本 | `NativeAdrenoAbiVersion = 2` + 扩展方法 19/20/21、params flags（MemoryPressure/SubmitManifest/StatusPage/SubmitManifestFlex/ImportRwCoherent/ImportUncachedProbe/ScanoutCancelReturn/UbwcCompanionState） | `NativeAdrenoAbiVersion = 2` 子集（方法 1–18，params 仅 HostImport/OwnedCoherent/MemoryPressure） | 两个 `NativeAdrenoABI.h` 的 diff |
| NativeMetal 适配度 | 主线 `rust/backend-xnu-adreno` 直接按此 ABI 写：`manifest_flex_active()` 依赖 `params_flags::SUBMIT_MANIFEST_FLEX`（`NativeMetal@2ff51c48:rust/backend-xnu-adreno/src/lib.rs:908-951`），status page 依赖 `STATUS_PAGE`（同文件 676 行） | 无 Method 21/status page/UBWC companion；backend 会退回老路径 | 同上 |
| A830 支持 | 无（A740/A750） | 有；`A830Profile.h` 默认 `A830ProfileAnnibale`，序列/数值来自 K90 XNU 实测 | `pagani@c888efd:drivers/Adreno830/A830Profile.h:6-12` |
| 维护活跃度 | 上游 fork，持续修复（12-27 PR #48 scanout-abort/UBWC lifecycle） | 第三方，单仓，最近提交 12-07 | `gh api` 时间戳 |

## 决定

**在 fork 的 Adreno740 上增加 A830 支持，不 vendor Pagani 整驱动。** 理由：
1. NativeMetal 主线依赖 ABI v2 的超集能力（Method 21、status page、scanout cancel、UBWC companion state）；换成 Pagani 子集会让这些路径退化，且丢掉 Adreno740 12 月的 scanout abort / UBWC lifecycle 修复。
2. Pagani 的 A830 价值在硬件数据与 annibale 实测 profile（`A830HwInit.h` 生成自 KGSL/Linux/Mesa 寄存器表，`A830Profile.h`、`A830Regs.h`、GMU/CP/SMMU/DCVS/ZAP 模块）。这些作为数据/序列参照并入 Adreno740 的 A830 板级实现，保留 MIT 署名与来源哈希。
3. 保持对外服务名 `NativeAdreno`、ABI v2 不变，只扩设备信息里的 chip id 与能力位。

## 实施要点（M4/M5 入口）

- 在 Adreno740 新增 A830 板级文件（命名跟随现有 `NativeAdreno*` 风格），首版以 `A830ProfileAnnibale` 数值为准；`A830HwInit.h` 的生成来源哈希记录进文件头（已有）。
- `NativeAdrenoPublish.cpp`、`NativeAdrenoGmuConfig.cpp`、`NativeAdrenoPwrup.*`、`NativeAdrenoGpuContext.*` 中写死 `0x43050a01`/A740 表的位置按 chip id 分流（`tests/test_gmuconfig.cpp:21`、`tests/test_userclient.cpp:507` 也需跟着覆盖 A830 用例）。
- A830 chip id 以 K90 真机读回为准；Pagani 用 `0x44050001`（`A830Regs.h:3`），而 K90 厂商固件配置兼容串是 `qcom,adreno-gpu-gen8-0-0`（`k90-userland@25b6d6f:firmware-gen8/README.md:3`），两者是否对应同一 chip id 需在 M5-1 确认。

## 未选路线

- **vendor Pagani 整驱动**：如后续证明 Adreno740 的 A830 改造在 GMU/CP 初始化上收敛过慢，可回退到该方案，但需要先把 Method 21/status page/UBWC companion 补进 Pagani 代码，代价不低于前者，故不作为首选。
