# K90 GPU 异步线状态（2026-12-30）

## 组织 fork（AnnibaleK90-RunIOS，parent=UniXNU/*）

- NativeMetal：`main`（快进上游 2ff51c48）、`k90/integration`、`k90/sync-fixes`
- Adreno740：`main`（9bf9160）、`k90/integration`、`k90/a830-kernel`（A830 笔记）
- AdrenoPM4 @282606b、AirNir @69ae6f3、AdrenoFirmware @20ad3d7：`k90/integration`

## 已完成

- M0：fork 5 仓、配 upstream remote、锁文件 `manifests/k90-sources.toml`。
- M1：`docs/k90/architecture.md`、`hardware-facts.md`、`gap-matrix.md`、`gpt-review.md`（GPT-6.3-Astra 评审已并入）。
- M2：`k90/integration` 摘取 PR #105（G49，ca391a4）与 PR #118（G50，99f8b25）；`docs/k90/sync-ledger.md`；主机 `verify_schemas.py`、`cargo test --workspace`、`run_cpp_tests.py` 全过（air-to-nir 单测因本机无 Mesa pin 未编译）。
- M3：`docs/k90/abi-decision.md` 决定扩展 Adreno740、不 vendor Pagani；Adreno740 `k90/a830-kernel` 笔记。
- M6 草案：`docs/k90/handoff/README.md`。

## 真机核验（2026-12-30）

- 记录见 `docs/k90/device-verify-2026-12-30.md`：chip id `0x44050001`、gpu_model `Adreno830v2`、UBWC 5、DT reg/irq/clock、14 档频率、真机固件哈希。重要发现：真机 `gen80000_sqe.fw`/`gen80000_aqe.fw` 与 HackiOS 仓库的 linux-firmware 版不同，GMU 相同；ZAP 用目标机 `/odm/firmware` 的 `3ebc2e96…`。

## 未完成 / 下一步

- M4：schema/chip 层已完成（提交 e5417fd：A830 chip id `0x44050001`、gen 判定、GMEM 12 MiB/usable 0x9CC000、UBWC 5、tile 192×32；`is_supported_adreno_chip` 仍只放行 740/750）。下一步：air-to-nir Gen8、pm4-a740 A8XX、backend-xnu-adreno A830；需先拉 Mesa pin 源（`manifests/mesa_pin.json`）。
- M5：真机阶梯依赖设备线让出 GPU 槽位；设备线当前停在 SpringBoard 0x54 崩溃（`docs/2026-12-30-springboard-handoff.md`）。
