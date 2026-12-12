# 來源溯源(每個封包對應的上游資產;sha256 取自 volare release 的 asset digest)
# volare: https://github.com/chipfoundry/volare
# 授權:SkyWater sky130 PDK = Apache-2.0;本 repo 只是重新封裝,內容未經修改
# 轉檔:<name>.tar.zst → unzstd | gzip -6 → split -b 90m(解開後的檔案完全相同,僅壓縮格式不同)

| library | 上游 .tar.zst (bytes) | 分片數 | 上游 sha256 |
|---|---|---|---|
| `common` | 6592179 | 1 | `8a7f06212c6d9fa5a1da6145f559f48a903434a5c5b6cd5352363700b6cadb94` |
| `sky130_fd_io` | 112712293 | 2 | `8ecaef39a27b7e35d2f730f6352271b348d86ceea9f559c56e8576b376c96761` |
| `sky130_fd_pr` | 14234616 | 1 | `dcb49c7450dfb55c91ce315d258563895df1ed75d4a9090064aade8290030a87` |
| `sky130_fd_pr_reram` | 21579 | 1 | `a39613c02da540959ef480ebfdac23326ce0202b20b267e952f526417f8aeafc` |
| `sky130_fd_sc_hd` | 127259831 | 2 | `d99597664379c9b73176858b19c47cb5dc217d478124ae0d64c9bf1145cb3e4a` |
| `sky130_fd_sc_hvl` | 47994354 | 1 | `f32ef88df30e0de61d67a2e5f76eaa80160f09fb5528aba4d8e7291384cde993` |
| `sky130_ml_xx_hd` | 10565 | 1 | `e5c79bcaca6c7c7ff07121a474641fa3fbb4d473380199b435207490cf7f9c1f` |
| `sky130_sram_macros` | 29445983 | 1 | `7c061957a53c04bb2ab9c4706545ec8268332992f761bf7d261200c8ec59ec40` |

## ORFS platform:sky130hd(2026-12-13 加)

| 項目 | 內容 |
|---|---|
| 上游 | https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts tag `26Q4` |
| 取用檔案 | `flow/platforms/sky130hd/`(21 檔;OpenROAD-flow-scripts 的 build/run scripts 為 BSD-3-Clause,platform 資料衍生自 Apache-2.0 的 sky130 PDK)|
| 封裝 | `tarballs/orfs-platform-sky130hd.tar.gz`(3.2 MB;內容 = 該目錄原樣,`tar -xzf` 後得 `sky130hd/`)|
| 本檔 sha256 | `0e7ac15db5dc244554d6f932e88a5e892a815181b08635778c052d841340d7c0` |
| 消費者 | core 的 `builder/pdk-sky130.sh` 解到 `share/orfs/flow/platforms/sky130hd`(ORFS 以 `$(FLOW_HOME)/platforms/<name>` 尋址;tech LEF / liberty / cell GDS / CDL / klayout DRC+LVS decks / OpenRCX rules 全自含,不依賴 volare 樹)|

> 註:上游 config.mk 亦引用 `template_pga.cfg`,但 26Q4 的 sky130hd 平台目錄並無此檔
> (僅 IR-drop 分析選配步驟消費;預設 flow 不踩)— 原樣保留,不代改上游。

> symlink 處理:上游 `sky130hd/rcx_patterns.rules` 是跨平台 symlink
> (`→ ../sky130hs/rcx_patterns.rules`;hd/hs 共用同一份 OpenRCX rules)。本封裝以
> `sky130hs` 的實體檔原樣取代該 symlink — 本 repo 不封裝 sky130hs,symlink 解開即懸空;
> 內容與上游解鏈後等價(同一檔案),其餘 20 檔未動。
