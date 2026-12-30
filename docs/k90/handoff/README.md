# 给设备线（UniXNU-annibale）的 GPU handoff 草案

设备线锁定提交：`425c6893`（`manifests/k90-sources.toml`）；本目录文件由 GPU 线维护，设备线按需应用。GPU 线不直接改设备仓库。

## 待设备线接入的项（当前均为草案，待 M4/M5 产出后填实）

1. **组件选择**：`board.toml` 的 `[components] include` 增加 `Adreno740`（A830 支持版）与 `NativeMetal`（A830 支持版）对应组件条目；`configs/annibale_defconfig` 打开 `CONFIG_XNU_NATIVE_ADRENO`（当前 `# CONFIG_XNU_NATIVE_ADRENO is not set`，见 `configs/annibale_defconfig:15`）。
2. **设备树**：`dts/annibale.dts` 目前 GPU/GMU/GPU SMMU 节点缺失/disabled（`dts/annibale.dts:78`）；需要 K90 板级证据（`compatible`、`reg`、时钟、电源轨、stream ID）后补节点。数据来源：K90 HackiOS `adreno8` 常量与 `/sys/firmware/devicetree` 类板级证据，不从其他机型抄。
3. **固件**：根盘 `/fw/` 放 `gen80000_gmu.bin`、`gen80000_sqe.fw`、`gen80000_aqe.fw`（linux-firmware，哈希见 `docs/k90/hardware-facts.md`）与目标机 `/odm/firmware/gen80000_zap.mbn`。
4. **porting.toml gpu 区**：仅当组件与真机验证完成后更新状态；当前保持 `planned`。

## 依赖顺序

- 设备线先解决 SpringBoard 0x54 崩溃与 launchd/用户态服务链（与 GPU 线并行）。
- GPU 线在 M4 主机验证通过后提交具体补丁到本目录；M5 真机验证使用设备线的 `tools/k90-auto-cycle.sh`，单机串行窗口，不并发刷机。
