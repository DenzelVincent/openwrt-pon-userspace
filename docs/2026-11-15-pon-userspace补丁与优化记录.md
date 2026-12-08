# pon-userspace 补丁与优化记录（new-main）

起始：2026-11-15
上游：`pbs05/openwrt-pon-userspace`，对比基准 `upstream/main a903fcc80f`（2026-11-16）。
范围：本表只记录 `new-main` 相对上游实际保留的改动。固件侧见 PonWrt 台账，驱动侧见 `openwrt-pon-drivers` 同名文档。

记录规范：

- 本分支只记录相对上游的优化；chore、文档整理合并成一行。
- 表列：优化项、优化方案简介、关联提交、验收状态、验收说明。
- 验收状态列只记录实机验证结果（`已验收`/`待验收`，括号内可注场景或阻塞原因）；其余记 `—`。
- 关联提交均指向 `new-main` 的实际提交。

## 一、相对上游

| 优化项 | 优化方案简介 | 关联提交 | 验收状态 | 验收说明 |
|---|---|---|---|---|
| luci-app-pon 概览页光模块状态卡片 | 概览页在存储与端口之间新增光模块卡片；按 `uci` 的 `xpon` 线路逐条调用 `ponctl status --json`，同一次快照显示线路模式、线路状态、ONU 状态、收/发光功率与光模块温度。无可用线路快照时整卡隐藏，单字段读取失败显示“读取失败” | `e157ebfcd8` | 待验收（未进固件） | 卡片直接消费现有 `ponctl status --json`，没有新增后端或 ACL；已核对 `schema_version=1`、字段名与 ACL 放行项，JS 语法检查通过。尚未进固件，也未在 LuCI 页面实测 |
| 忽略 .idea 工程目录 | 仓库根 `.gitignore` 增加 `.idea/` | `aa827ee018` | — | 仅仓库整理，不进固件 |

`luci-app-pon` 包版本随卡片提交从 3 升至 5。

## 二、未迁入

- `airoha-pond` 启动时写入 `oom_score_adj=-1000` 的保护未迁入。旧 `main` 的实现为 `d774e947f2`；该保护只覆盖 `--line` 守护进程，当前没有 pond 被 OOM kill 的证据，且 `procd` 已配置 respawn。设为 `-1000` 可能在内存压力下把 OOM 目标转移给 mosdns/Clash，因此暂缓。
- 旧 `main` 的 `.vscode/`、`.vs/`、`tmp/` 忽略规则未迁入；`new-main` 当前只忽略 `.idea/`。

## 三、待办

- 光模块卡片进固件后在 XG-040G-MD 上验收读数、多线路显示与不可用时的隐藏行为。
- OOM 保护仅在出现 `airoha-pond` 被 OOM kill 或内存压力后 PON 反复异常的实际证据时重新评估。
- 新增优化按规范追加一行。
