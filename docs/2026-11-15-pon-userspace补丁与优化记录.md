# pon-userspace 补丁与优化记录（main）

起始：2026-11-15
上游：`pbs05/openwrt-pon-userspace`，对比基准 `upstream/main c5c145a5dd`（2026-12-23 拉取）。
范围：本表只记录 `main` 相对上游实际保留的改动。固件侧见 PonWrt 台账，驱动侧见 `openwrt-pon-drivers` 同名文档。

记录规范：

- 本分支只记录相对上游的优化；chore、文档整理合并成一行。
- 表列：优化项、优化方案简介、关联提交、验收状态、验收说明。
- 验收状态列只记录实机验证结果（`已验收`/`待验收`，括号内可注场景或阻塞原因）；其余记 `—`。
- 关联提交均指向 `main` 的实际提交。

## 一、相对上游

| 优化项 | 优化方案简介 | 关联提交 | 验收状态 | 验收说明 |
|---|---|---|---|---|
| Rust 包适配核心 `rust-package.mk` | `airoha-pon-daemons`、`airoha-ponctl` 改用核心 `$(INCLUDE_DIR)/rust-package.mk` 与 `RUST_PKG_DEPENDS`，移除已删除的 `rust/host` 依赖，并设 `PKG_SKIP_DOWNLOAD` 允许 cargo 获取 crates | `db69c067ba` | 待验收 | 上游 packages 已移除 `lang/rust/rust-package.mk`；待云编译验证 |
| 忽略 IDE 与临时目录 | 仓库根 `.gitignore` 忽略 `.idea/`、`.vscode/`、`.vs/`、`tmp/` | `aa827ee018`、`dfb08a5a33` | — | 仅仓库整理，不进固件 |

合并上游后 `luci-app-pon` 包版本为 6。

## 二、未迁入

- `airoha-pond` 启动时写入 `oom_score_adj=-1000` 的保护未迁入。旧 `main` 的实现为 `d774e947f2`；该保护只覆盖 `--line` 守护进程，当前没有 pond 被 OOM kill 的证据，且 `procd` 已配置 respawn。设为 `-1000` 可能在内存压力下把 OOM 目标转移给 mosdns/Clash，因此暂缓。

## 三、待办

- 光模块卡片进固件后在 XG-040G-MD 上验收读数、多线路显示与不可用时的隐藏行为。
- OOM 保护仅在出现 `airoha-pond` 被 OOM kill 或内存压力后 PON 反复异常的实际证据时重新评估。
- 新增优化按规范追加一行。
