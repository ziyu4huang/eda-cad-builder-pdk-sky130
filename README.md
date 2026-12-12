# eda-cad-builder-pdk-sky130

[eda-cad-builder](https://github.com/ziyu4huang/eda-cad-builder) 的 **external data repo**:
SkyWater sky130 PDK(HD 家族)的離線快照。core repo 不內含 PDK 實體,只以 commit pin
引用本 repo(契約見 core 的 `docs/external-repos.md`)。

## 為什麼獨立成 repo

- 體積:HD 家族解壓後 ~1.5 GB,全是資料、不參與編譯;進 core 會讓 core 樹快照翻倍。
- 授權主體不同:PDK 是 SkyWater 的 Apache-2.0,獨立 repo 履歷乾淨。
- 更新節奏不同:PDK 數月一版、EDA 工具數週一版;分開 pin 才不會互相綁架。

## 內容

| library | 內容 | 分片 |
|---|---|---|
| `common` | tech 檔、magicrc、layer properties、SPICE models、LVS 設定(`libs.tech`)| 1 |
| `sky130_fd_sc_hd` | 高密度標準單元:LEF / Liberty(全 corner)/ GDS / SPICE / Verilog | 2 |
| `sky130_fd_sc_hvl` | 高壓標準單元 | 1 |
| `sky130_fd_pr` | 基礎原件(MOS、電容、電阻、二極體)| 1 |
| `sky130_fd_pr_reram` | ReRAM 巨集模型 | 1 |
| `sky130_fd_io` | PAD / IO 單元 | 2 |
| `sky130_sram_macros` | SRAM 巨集 | 1 |
| `sky130_ml_xx_hd` | 巨集布局骨架 | 1 |

每個 tarball 解開是 volare 的原目錄結構:`sky130A/` 與 `sky130B/` 兩個變體,底下分
`libs.ref/<library>/…` 與 `libs.tech/…`。上游版本見 [VERSION](VERSION),逐檔溯源與
上游 sha256 見 [SOURCE.md](SOURCE.md)。

## 用法(離線端)

```bash
git clone --depth 1 https://github.com/ziyu4huang/eda-cad-builder-pdk-sky130
cd eda-cad-builder-pdk-sky130
shasum -a 256 -c MANIFEST.sha256                      # 完整性
mkdir -p /opt/pdk/sky130
for t in tarballs/*.part-00; do                       # 只解需要的 library 也可以
    n=${t%.part-00}
    cat "$n".part-* | tar -xz -C /opt/pdk/sky130
done
# → /opt/pdk/sky130/sky130A/libs.ref/sky130_fd_sc_hd/{lef,lib,gds,spice,verilog}
```

只需要某幾個 library 時,以 partial clone + sparse-checkout 取對應分片即可
(各 library 獨立成檔,互不依賴;`common` 幾乎一定需要)。

## 格式:分片 tar.gz,而非解開的樹

- GitHub 單檔上限 100 MB → 分片切在 90 MB(`sky130_fd_io`、`sky130_fd_sc_hd` 各 2 片)。
- gzip 而非上游的 `.tar.zst`:離線機不必裝 zstd,`tar -xz` 兩平台都有。
- repo 穩定在 ~390 MB、**只有單一快照歷史**(每次上游更新 = 一個 commit 取代整棵樹),
  clone 大小不隨時間膨脹。

## 更新

1. 取新的 volare release;下載 HD 家族資產,以 release 的 asset sha256 驗證。
2. 轉檔(`unzstd | gzip -6 | split -b 90m`),重產 `VERSION` / `SOURCE.md` / `MANIFEST.sha256`。
3. 單一 commit 取代整棵樹,更新 core 的 pin。

## 授權

sky130 PDK © SkyWater PDK Authors,Apache-2.0(條文隨 PDK 封裝於 `common` 的
`libs.tech`)。本 repo 未修改任何 PDK 內容,僅重新封裝。

## ORFS sky130hd platform(`tarballs/orfs-platform-sky130hd.tar.gz`)

OpenROAD-flow-scripts tag `26Q4` 的 `flow/platforms/sky130hd/`(tech LEF、liberty、
cell GDS、CDL、klayout DRC/LVS decks、OpenRCX rules;自含,不依賴上面的 volare
libraries)。解法:

```bash
tar -xzf tarballs/orfs-platform-sky130hd.tar.gz -C <orfs-flow>/platforms/
# → <orfs-flow>/platforms/sky130hd/
```

溯源見 [SOURCE.md](SOURCE.md) 的「ORFS platform」節。
