# CircuitNet1_benchmarks-part9（CircuitNet 1.0 壅塞／DRC 子集，第 9／26 個）

這個 repo 放：RUDY（`part50`–`part53`）、RUDY_pin（`part00`–`part05`）。

CircuitNet 1.0 的壅塞和 DRC 預測資料分成 26 個 repo，每個約 0.5 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。總索引在 [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)。

## 來源

CircuitNet 官方下載頁連結的 [Google Drive 資料夾](https://drive.google.com/drive/folders/1GjW-1LBx1563bg3pHQGvhcEyK2A9sYUB)，其中的 `CircuitNet-N28/` 和上層的 `LICENSE`。程式碼和說明在 [circuitnet/CircuitNet](https://github.com/circuitnet/CircuitNet) 和[官網](https://circuitnet.github.io/)。2026-12-07 下載 18 個檔案，2026-12-10 補收 global routing 的 utilization-based 壅塞圖和 DRC_seperated 兩個，2026-12-11 再補收 early global routing 的 utilization-based 壅塞圖，從 101 個檔案（270,832,481,496 bytes）共收錄 21 個、12,484,236,902 bytes，內容沒有修改。Google Drive 不提供雜湊值，所以每個檔案都核對了位元組數，`.gz` 檔另外用 `gzip -t` 檢查完整性；`SHA256SUMS` 是下載時算的。

授權：BSD-3-Clause（Google Drive 上的 `LICENSE`，原文照收）。

CircuitNet 1.0 是 IEEE TCAD 2023 論文 [CircuitNet: An Open-Source Dataset for Machine Learning in VLSI CAD Applications with Improved Domain-Specific Evaluation Metric and Learning Strategies](https://ieeexplore.ieee.org/document/10158384) 的資料集，官方名稱是 CircuitNet-N28：用商用 EDA 工具和 28nm 製程跑出 10,242 個佈局樣本，來自 6 個 RISC-V 設計變體（RISCY-a／b、RISCY-FPU-a／b、zero-riscy-a／b）。官網的功能表列出它支援壅塞、DRC、IR drop、net delay 四種預測，在 N28、N14、ISPD15 三個版本裡只有它支援 DRC 預測。原始說明提到 LEF／DEF 裡部分名稱和數值因保密協議（NDA）處理過。

## 收錄範圍

收官方前處理腳本 `generate_training_set.py` 做壅塞和 DRC 兩個任務需要的檔案，另外加兩個額外標籤和一個額外特徵：

- 壅塞任務：特徵 macro_region、RUDY、RUDY_pin；標籤是 global routing 的水平／垂直 overflow 壅塞圖。
- DRC 任務：特徵 macro_region、cell_density、RUDY_long、RUDY_short、RUDY_pin_long，以及 early global routing 和 global routing 的 overflow 壅塞圖；標籤 DRC_all。
- 額外標籤（2026-12-10 補收，官方腳本沒有用到，要自己讀）：global routing 的 utilization-based 水平／垂直壅塞圖，以及依違規類型分開的 DRC_seperated。
- 額外特徵（2026-12-11 補收，官方腳本沒有用到，要自己讀）：early global routing 的 utilization-based 水平／垂直壅塞圖。

路徑都和 Google Drive 相同：

| 檔案（`CircuitNet-N28/` 底下） | 內容 | 大小（bytes） | 放在 |
|---|---|---|---|
| `LICENSE` | BSD-3-Clause 原文（Google Drive 上層資料夾） | 1,505 | 每個 repo |
| `preprocess_scripts/*.py` | 官方解壓與產生訓練集的腳本（3 個） | 8,497 | part1 |
| `raw_data/netlist.tar.gz` | 合成 netlist | 47,339,780 | part1 |
| `raw_data/LEF&DEF/circuitnet.lef`、`README.md` | 28nm 製程 LEF 和原始說明 | 7,835,225 | part1 |
| `graph_features/graph_information.tar.gz` | netlist 的 graph 屬性 | 66,418,737 | part1 |
| `routability_features/macro_region.tar.gz` | 特徵：macro 區域 | 6,100,816 | part1 |
| `routability_features/cell_density.tar.gz` | 特徵：cell 密度（DRC 任務） | 156,561,554 | part1 |
| `routability_features/RUDY/RUDY.tar.gz` | 特徵：RUDY（壅塞任務） | 2,734,117,212 | part4～part9 |
| `routability_features/RUDY/RUDY_pin.tar.gz` | 特徵：pin RUDY（壅塞任務） | 1,763,441,109 | part9～part12 |
| `routability_features/RUDY/RUDY_long.tar.gz` | 特徵：長線 RUDY（DRC 任務） | 2,734,068,851 | part12～part18 |
| `routability_features/RUDY/RUDY_short.tar.gz` | 特徵：短線 RUDY（DRC 任務） | 696,569,359 | part2～part3 |
| `routability_features/RUDY/RUDY_pin_long.tar.gz` | 特徵：長線 pin RUDY（DRC 任務） | 1,764,038,554 | part18～part21 |
| `routability_features/congestion/congestion_early_global_routing/overflow_based.tar.gz` | early global routing 的壅塞圖（水平／垂直 overflow）：DRC 任務的特徵 | 54,500,727 | part1 |
| `routability_features/congestion/congestion_global_routing/overflow_based.tar.gz` | global routing 的壅塞圖（水平／垂直 overflow）：壅塞任務的標籤、DRC 任務的特徵 | 345,673,617 | part1～part2 |
| `routability_features/DRC/DRC_all.tar.gz` | DRC 違規圖：DRC 任務的標籤 | 85,392,648 | part1 |
| `routability_features/congestion/congestion_global_routing/utilization_based.tar.gz` | global routing 的壅塞圖（水平／垂直 utilization，`congestion_GR_horizontal_util`、`congestion_GR_vertical_util` 各 10,242 張）：額外標籤 | 781,019,752 | part22～part23 |
| `routability_features/DRC/DRC_seperated.tar.gz` | DRC 違規圖，依 24 種違規類型分開（例如 `MetalShort`、`EndOfLineSpacing`），每種只有出現該類違規的樣本：額外標籤 | 272,240,480 | part24 |
| `routability_features/congestion/congestion_early_global_routing/utilization_based.tar.gz` | early global routing 的壅塞圖（水平／垂直 utilization，`congestion_eGR_horizontal_util`、`congestion_eGR_vertical_util` 各 10,242 張）：額外特徵 | 968,908,479 | part25～part26 |

特徵和標籤壓縮檔裡，每個樣本一個檔，檔名是樣本編號、設計和流程參數，例如 `493-RISCY-a-1-c20-u0.7-m1-p1-f0`。有些壓縮檔解開一層 gzip 後還是 gzip（例如 macro_region、utilization_based、DRC_seperated），官方的 `decompress_routability.py` 用 GNU tar 解，會自動處理；手動解的話用 `gzip -dc 檔名 | gzip -dc | tar x`。

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）。每個 repo 另外都有：

- `LICENSE`：BSD-3-Clause 原文。
- `MANIFEST.tsv`：Google Drive 上全部 101 個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Drive 檔案 ID。沒收錄的標 `not-downloaded`；要補抓時可用 `https://drive.usercontent.google.com/download?id=<drive_id>&export=download&confirm=t`。`stored_as` 的 `part4:00-09` 表示 part4 放 `part00`–`part09`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 沒有收錄

共約 258.3 GB：IR drop 特徵（約 31.2 GB，其中 power_t 約 22.9 GB）、graph 的 instance 擺放（約 14.2 GB）、時序特徵（約 42.8 GB）、place／route 後的 DEF（約 170.1 GB）。都列在 `MANIFEST.tsv`。

其中 place 後的 DEF（21 包，約 53.1 GB）另外放在 [CircuitNet1_placeDEF-part1](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part1)～[part105](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part105)，還原方式見那邊的 README；route 後的 DEF（約 117.1 GB）仍沒有收錄。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part1) | LICENSE、官方前處理腳本、LEF、netlist、graph_information、macro_region、cell_density、DRC_all、eGR 壅塞（overflow）、GR 壅塞（overflow）（`part00`） | 約 476 MB |
| [part2](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part2) | GR 壅塞（overflow）（`part01`–`part06`）、RUDY_short（`part00`–`part03`） | 約 500 MB |
| [part3](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part3) | RUDY_short（`part04`–`part13`） | 約 491 MB |
| [part4](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part4) | RUDY（`part00`–`part09`） | 約 514 MB |
| [part5](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part5) | RUDY（`part10`–`part19`） | 約 514 MB |
| [part6](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part6) | RUDY（`part20`–`part29`） | 約 514 MB |
| [part7](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part7) | RUDY（`part30`–`part39`） | 約 514 MB |
| [part8](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part8) | RUDY（`part40`–`part49`） | 約 514 MB |
| [part9](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part9) | RUDY（`part50`–`part53`）、RUDY_pin（`part00`–`part05`） | 約 473 MB |
| [part10](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part10) | RUDY_pin（`part06`–`part15`） | 約 514 MB |
| [part11](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part11) | RUDY_pin（`part16`–`part25`） | 約 514 MB |
| [part12](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part12) | RUDY_pin（`part26`–`part34`）、RUDY_long（`part00`） | 約 479 MB |
| [part13](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part13) | RUDY_long（`part01`–`part10`） | 約 514 MB |
| [part14](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part14) | RUDY_long（`part11`–`part20`） | 約 514 MB |
| [part15](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part15) | RUDY_long（`part21`–`part30`） | 約 514 MB |
| [part16](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part16) | RUDY_long（`part31`–`part40`） | 約 514 MB |
| [part17](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part17) | RUDY_long（`part41`–`part50`） | 約 514 MB |
| [part18](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part18) | RUDY_long（`part51`–`part53`）、RUDY_pin_long（`part00`–`part06`） | 約 473 MB |
| [part19](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part19) | RUDY_pin_long（`part07`–`part16`） | 約 514 MB |
| [part20](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part20) | RUDY_pin_long（`part17`–`part26`） | 約 514 MB |
| [part21](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part21) | RUDY_pin_long（`part27`–`part34`） | 約 377 MB |
| [part22](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part22) | GR 壅塞（utilization）（`part00`–`part07`） | 約 411 MB |
| [part23](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part23) | GR 壅塞（utilization）（`part08`–`part15`） | 約 370 MB |
| [part24](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part24) | DRC_seperated | 約 272 MB |
| [part25](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part25) | eGR 壅塞（utilization）（`part00`–`part09`） | 約 514 MB |
| [part26](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part26) | eGR 壅塞（utilization）（`part10`–`part18`） | 約 455 MB |

## 還原

全部 26 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 26); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part$i.git; done
mkdir -p CircuitNet1
for i in $(seq 1 26); do cp -r CircuitNet1_benchmarks-part$i/CircuitNet-N28 CircuitNet1/; done
cp CircuitNet1_benchmarks-part1/{LICENSE,MANIFEST.tsv,SHA256SUMS} CircuitNet1/
cd CircuitNet1
for p in $(find CircuitNet-N28 -name '*.part00'); do f=${p%.part00}; cat "$f".part?? > "$f" && rm "$f".part??; done
sha256sum -c SHA256SUMS
```

接著用官方腳本解壓並產生訓練集。解壓後會比壓縮檔大很多（官網說完整資料集解壓要 200 GB 以上），先確認空間：

```bash
cd CircuitNet-N28/preprocess_scripts
python decompress_routability.py
python generate_training_set.py --task congestion --data_path ../ --save_path ../training_set
python generate_training_set.py --task DRC --data_path ../ --save_path ../training_set
```
