# Zed9361 AIS 離線解碼（Correlation-Based）

## 1. 程式基本資訊

| 項目 | 說明 |
| --- | --- |
| 舊檔名 | `ZZ_change_peak.m` |
| 新檔名 | `Zed9361_Corr_Decoder_v4_PeakSearch.m` |
| 資料來源 | Zed9361（ZedBoard + AD9361）錄製的基頻 IQ 資料 |
| 開發環境 | MATLAB |
| 解碼方法 | Correlation-Based（舊稱 MINE） |
| 原始檔案位置 | \EXP_0821\5_IQrecord_RTLSDR_Zed9361_newver |

## 2. 程式功能

讀取 Zed9361 錄製的 480 kHz 基頻 IQ 檔案，離線解碼指定的 AIS 頻道。以 **Training Sequence Correlation（訓練序列相關）**找出候選封包的同步位置，再用 HDLC Flag 界定封包範圍。

- 每次解碼一個頻道：CH1 或 CH2。
- 逐一檢查候選封包的 HDLC 起訖旗標、去填充後的長度及 CRC，將通過檢查的封包輸出至 CSV。
- 匯出封包的相對時間、Message ID、MMSI、PayloadHex，以及可解析的位置與航行資訊。
- 在 MATLAB Command Window 列出各階段的候選數量和通過率。本版本不繪製波形或頻譜圖。

## 3. 執行方式與參數設定

### 執行環境

- MATLAB 與 Signal Processing Toolbox（`gaussdesign`、`findpeaks`）。
- Zed9361 錄製的 BIN 檔：**int16、Interleaved I/Q**（I₁、Q₁、I₂、Q₂…），取樣率 480 kHz。
- `CLPF.mat`：須包含 `CLPF`（混頻前濾波係數）及 `LPF_mix`（混頻後低通濾波係數）。
- 只處理已錄製的資料，執行時無須連接接收器。

### 主要參數

| 變數 | 目前程式設定 | 用途 |
| --- | --- | --- |
| `iq_filename` | `4NEW_BBIQ_20260821_120s.bin` | 指定輸入的 IQ 檔名或路徑 |
| `target_channel` | `1` | `1` = CH1；`2` = CH2 |
| `fs_raw` / `fs_target` | 480 kHz / 96 kHz | 原始取樣率 / 解調前降取樣後的取樣率 |
| `TX_Rb` / `RX_sps` | 9600 bit/s / 10 samples/symbol | AIS 位元率（程式內標示）與每符元取樣點數；實際取樣使用 `RX_sps` |
| `TX_BT` / `TX_span` | 0.5 / 4 symbols | Gaussian Matched Filter 的 BT 與長度（span） |
| `peak_threshold` / `min_distance` | 0 / 0 samples | 相關峰值的高度門檻與最小間距 |
| `max_bits_to_capture` | 236 | 每個候選最多擷取的硬判決位元數，不等於 Payload 長度 |

### 操作步驟

1. 讓 MATLAB 找得到程式與 `CLPF.mat`，並將 Current Folder 設為預計存放輸出 CSV 的位置。
2. 將 `iq_filename` 改為要解碼的 Zed9361 錄製檔。若 BIN 不在 Current Folder，請填入路徑。
3. 設定 `target_channel` 並執行。若需分析雙頻道，分別以 `1` 和 `2` 執行。
4. 檢查 Command Window 的同步候選數、完整旗標數、長度正確數及 CRC PASS 數，確認對應 CSV 已輸出。

## 4. 輸出檔案

| 檔案名稱 | 檔案功能 |
| --- | --- |
| `ZZ_<IQ檔名不含副檔名>_peakthreshold0_minD0_CH<頻道>_MINE_crc_pass.csv` | 符合長度且通過 CRC 的封包紀錄 |

目前設定的輸出範例：`ZZ_4NEW_BBIQ_20260821_120s_peakthreshold0_minD0_CH1_MINE_crc_pass.csv`。

### CSV — CRC PASS Packet Log

| 欄位 | 說明 |
| --- | --- |
| `PacketID` | 同步候選編號；未通過檢查的候選不輸出，因此編號可能跳號 |
| `Channel` | 解碼頻道（1 或 2） |
| `Time_s` | 同步峰值在 96 kHz 資料中的位置換算成相對時間：`(match_index - 1) / fs_target` |
| `MessageID` | AIS 訊息類型 |
| `MMSI` | 以九位數格式產生的識別碼 |
| `Latitude` / `Longitude` | 緯度 / 經度（度） |
| `Speed` | 對地航速（SOG，knots） |
| `Course` | 對地航向（COG，度） |
| `Heading` | 船首方向（True Heading，度） |
| `PayloadHex` | 168-bit Payload 的十六進位表示，共 42 個字元，不含 FCS |

Command Window 的 `CRC Pass Rate` 以**長度正確的候選數**為分母，`Overall Valid Rate` 則以**所有同步候選數**為分母。Dashboard 的 `CRC FAIL` 不包含未找到完整旗標或長度不符的候選。

## 5. 訊號處理流程

CH1 與 CH2 共用相同流程，只改變混頻所對應的頻道偏移。相關結果用來**決定取樣位置**；真正做硬判決的是 **Gaussian Matched Filter 的輸出波形**，不是相關波形。

以輸入中心頻率 162 MHz 的錄製資料為例，CH1（161.975 MHz）和 CH2（162.025 MHz）相對中心頻率的偏移分別為 −25 kHz 與 +25 kHz。程式依所選頻道將該頻道搬移至基頻，再套用 `LPF_mix`。

同步峰值決定候選取樣起點：程式從 `match_index - RX_sps/2` 開始，每 10 點取一個符元。若取得至少 12 個符元樣值，就以頭 12 個樣值的平均作為該候選的硬判決門檻；不足 12 個時用 0。這個門檻和前一步的**同步峰值高度門檻**用途不同。

## 6. 交接注意事項

- **長度限制：** 去除填充位元後必須剛好有 184 bits（168-bit Payload + 16-bit FCS），並且起訖旗標都必須落在候選擷取範圍內。此程式不是通用的可變長度 AIS Decoder。
- **欄位解析範圍：** 目前只解析 Type 1、2、3、18 的位置與航行欄位。其他符合長度且通過 CRC 的類型仍會匯出 MessageID、MMSI 與 PayloadHex，但位置與航行欄位為 `NaN`。
- **時間定義：** `Time_s` 是相關峰值的相對時間，不是絕對時間，也不是 HDLC Start Flag 的時間。做跨演算法比對前，先確認兩份 CSV 採用的時間基準。
- **候選不等於封包：** 同步設定 `MinPeakHeight = 0`、`MinPeakDistance = 0` 可保留更多候選；仍是找相關曲線的峰值，不是逐點掃描。候選變多可能增加運算量與重複結果。本程式不去重。
- **重跑與命名：** 同一輸入檔名和頻道會寫入相同的 CSV 檔名。若調整同步參數，也請同步修改 `csv_filename` 中寫死的 `peakthreshold0_minD0` 標記，以免誤標或覆蓋結果。
- **記憶體用量：** 程式一次讀入整份 BIN，並保留多個中間陣列；處理長錄製檔前，建議先用短檔確認設定及輸出。
