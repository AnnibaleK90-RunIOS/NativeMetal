# M4 NativeMetal A830 移植计划（按子系统，参考上游 PR 拆分）

基线：`NativeMetal@2ff51c48`（fork `main`）。上游 A830 社区移植均未合并：#93（拆出 #98/#99）、#97、#104/#106/#107；逐块审阅后摘取，不整支合并。每项完成后跑 host 测试（`tools/verify_schemas.py`、`tools/run_cpp_tests.py`、`cargo test --workspace`）。

| 子系统 | 改动 | 参考 PR | 验收 |
| --- | --- | --- | --- |
| schema/chip | `ADRENO830_CHIP_ID`（K90 运行中 Android DT 确认 `0x44050001`）、`adreno_chip_gen`、A830 GMEM/UBWC/tile 常量已落（提交 e5417fd）；`is_supported_adreno_chip` 暂不放行 830 | #99（#93 2/9） | ✅ schema 校验 + cargo test |
| air-to-nir | Gen8/IR3 编译器门控（当前 `fd_dev_gen(&dev_id) != 7` 硬拒，`air_to_nir_cabi.cpp:268-281`）；Mesa pin 升级到含 gen8 的版本（#106 用 Mesa 6faf5977）；32-lane SIMD 语义按 K90 现状评估（#108） | #106、#99、#108 | air unit tests（需 Mesa 源，本机当前未构建） |
| pm4-a740 发射器 | A8XX PM4 发射、VSC/FBF、GMEM/UBWC 规划（A830 GMEM 12 MiB、tile 192×32）、事件/缓存失效路径 | #97、#99、#104 | `tools/run_cpp_tests.py` + `nm-emit-replay` A830 回放 |
| backend-xnu-adreno | A830 device info（va_start/va_size/abi flags）、4K GPU 页/IOVA 校验、能力位探测 | #104、#99 | `cargo test --workspace` + 真机 ABI 查询 |
| objc/NativeAdrenoMetalV2 | iOS 27 设备特性表、GPU family 上报、A830 能力裁剪 | #97、#104 | `tools/run_objc_tests.py`（macOS 环境） |
| metal-plan / cache | 缓存键含 chip id；可选 MTLBinaryArchive（#119） | #107/#119 | 单元测试 |

## 本轮已完成的沿用项（M2）

- G49 顶点格式转换（PR #105 backport，提交 ca391a4）
- G50 waitUntil* 语义（PR #118 backport，提交 99f8b25）

## 风险

- 当前主机没有 Mesa 源码/pin，`cpp/air-to-nir` 单测不能在本机编译；M4 首个动作应是按 `manifests/mesa_pin.json` 拉取 Mesa 源或复用 UniXNU 的 Mesa 构建产物。
- A830 chip id 已由 K90 内核 DT 读回确认 `0x44050001`（`k90-kernel@e46ed47:adreno8_gmu.c:628`）；`is_supported_adreno_chip` 仍不放行 830，等 PM4/AIR/backend 就绪后由 `k90/backend-a830` 分支统一切换。
- 设备线当前停在 SpringBoard 0x54 崩溃（`docs/2026-12-30-springboard-handoff.md`），GPU 真机验收需等设备线让出 GPU 槽位与可用镜像。
