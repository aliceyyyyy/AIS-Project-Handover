# AIS 封包未匹配：時間與欄位診斷

當 [Exact_Payload_Comparison.md](./Exact_Payload_Comparison.md) 找不到對應封包時，可以用這兩支工具排查：**兩邊有沒有在接近的時間解出資料？如果找到內容相似的紀錄，究竟是哪些欄位不同？**

| 想查什麼 | 使用程式 | 預設輸入 |
| --- | --- | --- |
| 同一份錄製中，Corr 和 Flag 有沒有在接近時間解出封包？ | `Compare_TimeProximity.m` | `*_filtered.csv`，已篩選、未去重 |
| 同一艘船的相似封包，哪些位元或欄位不同？ | `Compare_Bitfields_v2.m` | `*_unique.csv`，已篩選、已去重 |

兩支程式預設都比較同一份 **RTL-SDR 90 秒錄製的 CH1**，只分析 **Type 1／2／3、168-bit Payload**。它們各自從輸入 CSV 配對，**第二支不會讀取第一支的配對結果**。縮寫、篩選與去重規則請見 [/Packet_Comparison_Workflow.md](./Packet_Comparison_Workflow.md)。

## 1. 按接收時間找候選：`Compare_TimeProximity.m`

原檔名：`compare_AIS_time_based.m`。

### 輸入與配對規則

預設輸入為 `RZ90s_00_CH1_filtered.csv`（RTL + Corr）與 `RR90s_CH1_filtered.csv`（RTL + Flag）。若要換資料，請修改 `corrFile`、`flagFile`，並確認兩份 `Time_s` 都是以同一份錄製資料起點為基準的秒數。程式不會自動估算或修正時間偏移。

1. 對每筆 Corr 紀錄，找出**同頻道、時間最接近**的一筆 Flag 紀錄。這一步沒有時間上限，同一筆 Flag 也可能被多筆 Corr 選中。
2. 另列出同頻道且絕對時間差不超過 `timeWindow_s` 的所有候選，預設為 **0.10 s（100 ms）**。這一步**不要求 MMSI、MessageID 或 Payload 相同**。
3. 將門檻內的候選按絕對時間差由小到大挑選，做一對一配對。每筆 Corr 或 Flag 紀錄最多使用一次。這是「最近者優先」的貪婪配對，不是全域最佳配對。

### 輸出與判讀

預設輸出資料夾：`AIS_Time_Based_Comparison/`。

| 輸出檔案 | 用途 |
| --- | --- |
| `nearest_flag_per_corr.csv` | 每筆 Corr 在同頻道找到的最近 Flag；可用來查看時間差分布，但不是一對一配對結果。 |
| `time_near_candidates.csv` | 時間門檻內的所有同頻道候選。 |
| `time_near_one_to_one.csv` | 從候選中依時間差挑出的一對一配對。 |

表中 `SignedTimeDiff_s` 為 **Flag − Corr**，`AbsTimeDiff_s` 為其絕對值。`SameMessageID`、`SameMMSI` 與 `HammingDistance` 是配對後的檢查結果；`HammingDistance = 0` 表示兩筆 Payload 的 168 個位元完全相同。

**時間接近不代表同一次發射。** Corr 的 `Time_s` 取自相關峰值，Flag 的 `Time_s` 則由 Start Flag 後的資料起點估算。即使兩者讀的是同一份 IQ，也不能把時間差直接當成硬體延遲或解碼時間誤差。若時間接近但 MMSI 或 Payload 不同，只能說兩筆解碼紀錄在時間上接近。

## 2. 按 Payload 相似度查欄位：`Compare_Bitfields_v2.m`

原檔名：`compare_AIS_bitfields_v2.m`。

### 輸入與配對規則

預設輸入為 `RZ90s_00_CH1_unique.csv`（RTL + Corr）與 `RR90s_CH1_unique.csv`（RTL + Flag）。程式從 Payload 重新解析經緯度，不使用 CSV 已匯出的經緯度欄位做距離篩選。

對每筆 Corr 紀錄，程式先找 **同頻道、同 MessageID、同 MMSI** 的 Flag 紀錄，再保留位置距離不超過 `maxPositionDistance_m` 的候選（預設 **500 m**）。其中選 **Hamming Distance 最小**的一筆；若位元差異數相同，選位置較近者。無有效座標而無法計算距離的紀錄，不會通過這項距離篩選。

**這不是一對一配對，也沒有時間門檻。** 同一筆 Flag 可能被多筆 Corr 選中。它適合調查「兩筆相似訊息差在哪裡」，不適合用來確認同一次發射。

### 輸出與判讀

預設輸出資料夾：`AIS_Bitfield_Comparison/`。

| 輸出檔案 | 用途 |
| --- | --- |
| `similar_payload_pairs.csv` | 配對結果，包括兩側 CSV 列號、位置距離、Hamming Distance、不同位元位置及不同欄位。 |
| `bit_differences.csv` | 每個不同位元各一列，記錄位元位置、所屬欄位與兩側的值。 |
| `field_difference_summary.csv` | 統計每個欄位有多少組配對出現差異；同一組內某欄位即使有多個位元不同，也只計一次。 |
| `pair_field_values_all.csv` | 每組配對的 16 個欄位，列出兩側的解碼值與原始位元。 |
| `pair_field_values_changed.csv` | 只保留原始位元不同的欄位。 |
| `reception_time_comparison.csv` | 比較已選配對的相對接收時間及絕對時間差。 |
| `timestamp_consistency.csv` | 將兩側的 Payload Timestamp 差值與接收時間差相比，並以 60 秒為週期計算差值殘差。 |
| `corr_without_similar_flag_candidate.csv` | 找不到符合條件的 Flag 候選的 Corr 列號；不是「Flag 沒有解出該船」的清單。 |

沒有相似配對時，不會輸出配對相關表格；有配對但沒有不同位元時，不會輸出 `bit_differences.csv` 和 `field_difference_summary.csv`。若重跑時使用同一輸出資料夾，請先移走舊結果，避免誤用本次沒有重新產生的表格。

### 時間欄位的注意事項

- **`Time_s` 是從 IQ 檔案起點估算的相對接收時間；Payload Timestamp 是 AIS 訊息內的秒數欄位。** 兩者不能直接視為同一種時間。
- v2 優先讀取 `Time_s`；沒有該欄才讀 `Time`。若 `Time` 是 `HH:MM:SS` 格式的電腦重播時間，不能拿來當相對秒數使用，轉數值時也可能得到 `NaN`。
- 程式的 Timestamp 一致性計算沒有先排除 `60–63` 的特殊狀態值。解讀殘差前，應先確認兩邊的 Timestamp 都是 **0–59 的有效秒數**。
- 欄位不同不代表某支解碼器解錯。例如同一艘船在不同時間發送的訊息，Timestamp、位置或航行資訊本來就可能不同。

## 3. 歷史版本與功能差異

| 版本 | 舊檔名 | 新檔名 | 差異 |
| --- | --- | --- | --- |
| v1 | `compare_AIS_bitfields.m` | `Compare_Bitfields_v1.m` | 建立相似封包配對，輸出差異位元、欄位差異統計與未配對紀錄。讀取時間時只找 `Time` 欄。 |
| v2 | `compare_AIS_bitfields_v2.m` | `Compare_Bitfields_v2.m` | 沿用 v1 的配對規則，新增逐欄位的值與原始位元、相對接收時間差和 Timestamp 一致性分析，並優先讀取 `Time_s`。建議以此版本進行欄位診斷。 |
