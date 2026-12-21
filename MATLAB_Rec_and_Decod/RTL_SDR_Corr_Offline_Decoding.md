# RTL-SDR AIS 離線解碼（Correlation-Based）

## 1. 程式基本資訊

| 項目 | 說明 |
| --- | --- |
| 舊檔名 | `RTL_crossZedBoard_decoder_withCSV.m` |
| 新檔名 | `RTLSDR_Corr_Decoder_v2_PacketCSV.m` |
| 資料來源 | RTL-SDR 錄製的基頻 IQ 資料 |
| 開發環境 | MATLAB |
| 解碼方法 | Correlation-Based（簡稱 Corr-Based，舊稱 MINE 或 crossZed） |
| 原始檔案位置 | \EXP_0821\5_IQrecord_RTLSDR_Zed9361_newver |

## 2. 程式功能

用 Corr-Based 演算法離線解碼 RTL-SDR 錄製的 AIS 訊號。

- 每次解碼一個頻道：CH1 或 CH2。
- 以訓練序列相關峰值定位候選，再檢查 HDLC 開始與結束旗標、去填充後的長度與 CRC。
- 將 CRC 通過的封包匯出為 CSV，包含 `Time_s`、`PayloadHex`、MMSI，以及可解析的位置與航行資訊。
- 在 MATLAB Command Window 顯示候選、完整旗標、長度正確及 CRC 通過的數量。本版不繪製解調波形或同步過程圖。

## 3. 執行方式與參數設定

### 執行環境

- MATLAB 與 Signal Processing Toolbox（使用 `resample`、`gaussdesign`、`findpeaks`）。
- RTL-SDR 錄製的 BIN 檔：**2 MHz、`float32`、Interleaved I/Q**（I₁、Q₁、I₂、Q₂…）。
- `CLPF.mat`：須包含混頻前濾波係數 `CLPF` 與混頻後低通濾波係數 `LPF_mix`。
- 執行時無須連接接收器。

### 主要參數

| 變數或設定 | 目前程式設定 | 用途 |
| --- | --- | --- |
| `iq_filename` | `ais_baseband_2MHz_Gain32_8dB_20260821_150s.bin` | 指定輸入的 RTL-SDR IQ 檔 |
| `target_channel` | `2` | `1` = CH1；`2` = CH2。此為程式設定與輸出標籤，實際頻道對應見第 6 節 |
| `resample(RX_raw, 6, 25)` | 2 MHz → 480 kHz | 將 RTL-SDR IQ 轉至原 Corr-Based 前端所使用的取樣率 |
| `fs_raw` & `fs_target` | 480 kHz & 96 kHz | 第一次重取樣後的取樣率 & 解調前的取樣率；`fs_raw` 在此不是原始 BIN 的取樣率 |
| `peak_threshold` & `min_distance` | 0 & 0 samples | 相關峰值高度門檻 & 最小峰距 |
| `max_bits_to_capture` | 236 | 每個候選最多擷取的硬判決位元數，不等於 Payload 長度 |

### 操作步驟

1. 讓 MATLAB 找得到程式與 `CLPF.mat`，並將 Current Folder 設為預計存放輸出 CSV 的位置。
2. 修改 `iq_filename`；若 BIN 不在 Current Folder，請填入實際路徑。
3. 設定 `target_channel` 並執行。若要處理雙頻道，分別以 `1` 和 `2` 執行，並先確認頻道對應。
4. 檢查 Command Window 的解碼統計，確認指定頻道的 CSV 已輸出。

## 4. 輸出檔案

| 檔案名稱 | 檔案功能 |
| --- | --- |
| `RTL_<IQ檔名不含副檔名>_CH<頻道>_Corr00_crc_pass.csv` | 去填充後長度符合要求，且通過 CRC 的封包紀錄 |

以目前設定為例，輸出為 `RTL_ais_baseband_2MHz_Gain32_8dB_20260821_150s_CH2_Corr00_crc_pass.csv`。

| CSV 欄位 | 說明 |
| --- | --- |
| `PacketID` | 同步候選編號；未通過檢查的候選不會匯出，因此可能跳號 |
| `Channel` | 程式設定的 `target_channel` |
| `Time_s` | 相關峰值相對於檔案起點的時間（秒）：`(match_index - 1) / fs_target` |
| `MessageID` & `MMSI` | AIS 訊息類型 & 以九位數格式產生的識別碼 |
| `Latitude` & `Longitude` | 緯度 & 經度（度） |
| `Speed` | 對地航速（SOG，knots） |
| `Course` & `Heading` | 對地航向（COG）& 船首方向，單位為度 |
| `PayloadHex` | 168-bit Payload 的十六進位表示，共 42 個字元，不含 FCS |

## 5. 訊號處理流程

本程式使用 **Corr-Based** 解碼，核心流程同 [Zed9361 離線解碼文件](./Zed9361_Offline_Decoding.md#5-訊號處理流程)。差別在於本版先將 RTL-SDR 的 **2 MHz、`float32` 交錯 IQ** 重取樣至 **480 kHz**，再接上原有的 Corr-Based 流程。

## 6. 交接注意事項

- **核對頻道標籤：** `RX_raw = RX_raw'` 在 MATLAB 中會做複數共軛轉置，而不只是把欄向量轉成列向量。共軛會翻轉基頻頻譜的正負頻率；與 Flag-Based 結果比對前，應用頻譜或已知頻道的資料核對 CH1／CH2 是否對應正確。若目的只是改變向量方向，應評估是否改用不共軛的 `RX_raw.'`。
- **注意取樣索引下界：** 程式從 `match_index - RX_sps/2` 開始取樣，目前只檢查索引是否超過資料末端。若檔案開頭的候選使取樣索引小於 1，可能在匯出 CSV 前就出現索引錯誤。
其他同 [Zed9361_Corr_Offline_Decoding.md](./Zed9361_Corr_Offline_Decoding.md#6-交接注意事項)

## 7. 歷史版本與功能差異

| 版本 | 原檔名 | 建議新檔名 | 主要差異 |
| --- | --- | --- | --- |
| v1 | `RTL_crossZedBoard_decoder.m` | `RTLSDR_Corr_Decoder_v1_Base.m` | 預設讀取 390 秒錄製檔。峰值門檻為全段最大相關值的 60%，最小峰距為 1500 個取樣點。顯示解碼統計，並繪製指定候選的解調波形、相關峰值與取樣點；不匯出封包 CSV。 |
| v2 | `RTL_crossZedBoard_decoder_withCSV.m` | `RTLSDR_Corr_Decoder_v2_PacketCSV.m` | 本文件的主版本，預設讀取 150 秒錄製檔。峰值門檻與最小峰距皆改為 0，保留解碼統計，移除候選繪圖，新增 CRC PASS 封包 CSV。 |
