# AIS 精確 Payload 比對

精確比對的條件是 **同一頻道、完整 `PayloadHex` 相同**。每筆紀錄在一次比對中最多配對一次，不使用 `Time_s` 作為配對條件。組合縮寫與資料前處理請見 [Packet_Comparison_Workflow.md](./Packet_Comparison_Workflow.md)。

| 使用目的 | 程式 |
| --- | --- |
| 以 RTL + Flag 為參考，重現 Table 1 | `Compare_ExactPayload_Table1.m` |
| 詳查任意兩份結果的匹配、各自獨有封包及共同船舶 | `Compare_PacketsAndVessels.m` |

## 重現 Table 1：`Compare_ExactPayload_Table1.m`

原檔名：`compare_AIS_payload.m`。

### 輸入與操作

輸入為 RR、RZ、ZZ、ZR **各自的 CH1 和 CH2 `*_unique.csv`**，共八份。先在程式開頭設定 `dataset`，再核對該組設定的檔名是否與實際輸出一致。

| `dataset` | Zed9361 錄製時間 | RTL-SDR 錄製時間 |
| --- | --- | --- |
| `1` | 60 s | 90 s |
| `2`（目前預設） | 90 s | 120 s |
| `3` | 120 s | 150 s |

載入時會再次篩選與前處理相同的訊息類型與 PayloadHex 長度，並依頻道與 `Time_s` 排序。這裡用時間**排序**，但不以時間差決定是否配對。

### 配對與結果

程式固定以 **RR（RTL + Flag）** 為參考，分別比較 **ZZ、ZR、RZ**。每次從尚未使用的 RR 紀錄中，選第一筆同頻道、同 Payload 的紀錄；換下一組比較時，RR 的使用狀態會重設。

| 輸出 | 內容 |
| --- | --- |
| `Table1_OneToOne_Set<dataset>.csv` | 各比較組的封包數 `Packets`、一對一匹配數 `MatchedPackets`、匹配率 `MatchRate_pct`。 |
| `Table1_Matching_Details_Set<dataset>_<k>.csv` | 各組逐筆配對結果，`k=1` 為 ZZ、`k=2` 為 ZR、`k=3` 為 RZ。`Matched` 表示是否配到；`ReferenceRow` 是整理後 RR 表格的列索引，`0` 表示未配到，並非原始 CSV 的行號。 |
| Command Window | 顯示各比較組在 CH1、CH2 的匹配數與封包數。 |

**Table 1 匹配率 = 匹配筆數 ÷ 該被比較組的封包數 × 100%。** 例如 ZZ 的分母是 ZZ 的封包數，不是 RR 的封包數。

## 詳查兩份結果：`Compare_PacketsAndVessels.m`

原檔名：`compare_AIS_packets.m`。

### 輸入與操作

將 `refans_csv` 與 `target_csv` 設為要比較的兩份封包 CSV。這支程式不限定接收器或解碼器組合，但需要完整的封包匯出欄位：`PacketID`、`Channel`、`Time_s`、`MessageID`、`MMSI`、`Latitude`、`Longitude`、`Speed`、`Course`、`Heading`、`PayloadHex`。

- `compare_channel = []`：比較所有可用頻道；也可指定 `1` 或 `2`。
- `payload_bits = 168`：預設只保留 42 個十六進位字元的 Payload。這支程式**不會自行去重，也不會套用 Table 1 的訊息類型清單**；需要相同比較範圍時，先整理輸入再執行。
- `output_prefix`：預設為 `AIS_comparison`，可改成實驗名稱，避免重跑時覆蓋。

### 兩種結果不要混用

| 輸出 | 判定方式 | 結果用途 |
| --- | --- | --- |
| `AIS_comparison_packets.csv` | 同頻道、完整 Payload 相同，一對一配對 | 查看 `MATCH`、`refans ONLY`、`target ONLY`，並追查雙方的封包 ID、時間與位置欄位。 |
| `AIS_comparison_vessels.csv` | 以「頻道 + MMSI」分組，不要求 Payload 相同 | 查看哪些船舶識別碼在同一頻道被兩邊都解出，以及兩邊各有幾筆紀錄。同一 MMSI 若出現在不同頻道，會分開計算。 |

Command Window 會分別列出以 `refans` 與 `target` 封包數為分母的比例。引用結果時請標明分母，不要和 Table 1 的匹配率直接混用。

## 結果能說明什麼？

- **Payload 相同：** 代表兩邊有內容完全一致的紀錄，但未做時間對齊，不能證明是同一次發射。
- **MMSI 相同：** 代表在同一頻道看到相同船舶識別碼，不代表兩邊解出同一個封包。
- **未匹配：** 只代表在目前資料範圍與規則下沒找到對應紀錄。錄製區間、頻道標籤、去重或訊息類型篩選不同，都會影響結果。這些比例是描述性統計，不是解碼準確率或偵測率。
