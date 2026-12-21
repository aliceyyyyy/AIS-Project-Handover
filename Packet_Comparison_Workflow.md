# AIS 封包比較：流程與資料前處理

從解碼器輸出的 **CRC PASS 封包 CSV** 開始，先統一比較範圍、按頻道整理，再依目的選擇比較工具。這一步不讀取原始 IQ，也不重新解碼或驗證 CRC。

| 想做什麼 | 使用的資料與工具 |
| --- | --- |
| 重現 TASTI Poster Table 1，比較四種接收器與解碼器組合 | 先用 `Packet_Prepare.m` 產生各組的 `*_unique.csv`，再照 [Exact_Payload_Comparison.md](./Exact_Payload_Comparison.md) 執行。 |
| 詳細檢查任意兩份解碼結果 | 用 `Compare_PacketsAndVessels.m` 比對封包與船舶；若要沿用 Table 1 的資料篩選條件，請使用前處理後的資料。 |
| 調查 RTL + Corr 與 RTL + Flag 為什麼沒配到相同 Payload | `Compare_TimeProximity.m` 預設讀 `*_filtered.csv`，以時間找候選；`Compare_Bitfields_v2.m` 預設讀 `*_unique.csv`，用相似封包做欄位比較。 |

## 四種接收器與解碼器組合

第一個字母代表錄製來源，第二個字母代表沿用哪套解碼流程：`R` 為 RTL-SDR 版（Flag-Based），`Z` 為 Zed9361 版（Corr-Based）。

| 縮寫 | IQ 錄製來源 | 解碼方法 |
| --- | --- | --- |
| `RR` | RTL-SDR | Flag-Based（舊稱 AI） |
| `RZ` | RTL-SDR | Corr-Based（舊稱 MINE） |
| `ZZ` | Zed9361 | Corr-Based |
| `ZR` | Zed9361 | Flag-Based |

## 前處理：`Packet_Prepare.m`

原檔名：`prepare_AIS_packets.m`。

### 輸入與設定

輸入必須是含 `MessageID`、`Channel`、`Time_s`、`PayloadHex` 的 **CRC PASS 封包 CSV**。不要用到 `ais_playback_log_*.csv`。

執行前填寫 `ai_csv`（Flag-Based 輸入）、`mine_csv`（Corr-Based 輸入清單），以及各來源分支內的 `prefix`。原始程式的這些值是占位設定；未填完整時，找不到的檔案會被略過。為了避免混用資料，建議先一次整理一組「錄製來源 × 解碼器」，並在 MATLAB Current Folder 確認輸出檔名。

例如 Set 1 的 RTL-SDR 90 秒資料，RR 可用 `RR90s` 作為 `prefix`；若 RZ 使用峰值門檻與最小峰距皆為 0 的設定，可用 `RZ90s_00`。這樣才會產生 Table 1 程式預期讀取的檔名，如 `RR90s_CH1_unique.csv`、`RZ90s_00_CH1_unique.csv`。兩份單頻道 Corr CSV 可共用一個前綴；若輸入檔含有相同頻道，請避免寫到同名輸出。

### 篩選與去重規則

1. 清理 `PayloadHex` 前後空白並轉為大寫，保留 Message Type **1、2、3、4、18、24**，且 `PayloadHex` 長度為 **42 字元**的紀錄。42 個十六進位字元對應 168 bits；程式在此檢查長度，沒有另外驗證字元格式或 Type 24 的 Part 欄位。
2. 按 `Channel` 分開，並依 `Time_s` 排序。
3. 在**同一頻道、相同 Payload** 的紀錄中，以每組最早一筆為基準，把距該筆 **不超過 26 ms** 的紀錄併為一組，保留首筆。不是用相鄰兩筆的時間差一路往後合併，也不是把整份檔案中相同的 Payload 全部合成一筆。

| 輸出檔名 | 內容 |
| --- | --- |
| `<prefix>_CH<頻道>_filtered.csv` | 篩選並排序後的紀錄，尚未去重。適合保留候選做時間排查。 |
| `<prefix>_CH<頻道>_unique.csv` | 再依 26 ms 規則去重後的紀錄。`DuplicateCount` 是該組原有紀錄數，**包含保留的首筆**；`1` 表示沒有併入其他紀錄。 |

> 原始程式只對篩選後有資料的頻道輸出檔案。若某頻道沒有輸出，先確認它是沒有合格資料，還是輸入檔漏填；Table 1 程式會按設定讀取 CH1 和 CH2 的檔案。

## 比較前確認

- **核對頻道與錄製檔。** 確認兩邊的 `Channel` 標籤與實際頻道相符，尤其是 RTL + Corr 的頻道對應。檔名相同或錄製時長相同，都不能代替這項確認。
- **保留 `Time_s` 的來源。** Corr-Based 用相關峰值估算時間；Flag-Based 用 Start Flag 後的資料起點估算。做時間比較時，還要確認兩邊的錄製起點及時間定義；前處理程式不會對齊時間。
- **確認用的是 filtered 還是 unique。** 兩者的筆數不同。報告封包數時，請一併標明篩選與去重條件。
