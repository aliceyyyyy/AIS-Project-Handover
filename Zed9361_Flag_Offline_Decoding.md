# Zed9361 AIS 離線重播與解碼（Flag-Based）

## 1. 程式基本資訊

| 項目 | 說明 |
| --- | --- |
| 舊檔名 | `zedboard_crossRTL_decoder_withCSV_completed.m` |
| 新檔名 | `Zed9361_Flag_Decoder_v2_PacketCSV.m` |
| 資料來源 | Zed9361 錄製的基頻 IQ 資料 |
| 開發環境 | MATLAB |
| 解碼方法 | Flag-Based（舊稱 AI 或 crossRTL） |
| 原始檔案位置 | \EXP_0821\5_IQrecord_RTLSDR_Zed9361_newver |

## 2. 程式功能

讀取 Zed9361 錄製的 480 kHz IQ 資料，逐幀重播並解碼 AIS CH1 與 CH2。程式沿用 Flag-Based 封包解碼邏輯，但針對 Zed9361 的輸入格式和取樣率調整讀檔與重取樣設定。

- 以 HDLC Flag 配對界定候選封包，再進行 Bit De-stuffing 和 CRC 驗證。
- 在 Command Window 顯示船舶資訊，並以地圖呈現船舶軌跡、最後位置與歷史位置分布。
- 輸出基本 RSSI／SNR 紀錄，以及包含 `Time_s` 與 `PayloadHex` 的 CRC PASS 封包 CSV。
- 重播結束後列出 CH1、CH2 各自的封包處理統計。
- 本版保留船舶地圖，但不計算或繪製離線平均 PSD。

## 3. 執行方式與參數設定

### 執行環境

- MATLAB 與 Signal Processing Toolbox（使用 `fir1`、`resample`）。
- Zed9361 錄製的 BIN 檔：**480 kHz、`int16`、Interleaved I/Q**（I₁、Q₁、I₂、Q₂…）。
- 執行時無須連接接收器。

### 主要參數

| 變數 | 目前程式設定 | 用途 |
| --- | --- | --- |
| `input_filename` | `4NEW_BBIQ_20260821_120s.bin` | 指定要重播的 IQ 檔名或路徑 |
| `fs` & `fc` | 480 kHz & 162 MHz | 原始 IQ 取樣率與錄製中心頻率設定 |
| `samples_per_frame` | 60000 | 每幀讀取 60000 組複數 IQ 取樣點，對應 0.125 s |
| `fs_bb` | 48 kHz | 程式標示的基頻取樣率；實際由 `resample(..., 1, 10)` 達成，不是只改這個變數就能更換取樣率 |
| `my_lat` & `my_lon` | 24.9889159 & 121.0107183 | 地圖上的接收站位置，也是雷達圈中心 |
| `max_radius_nm` | 20 NM | 雷達圈最大半徑 |

### 操作步驟

1. 將 MATLAB Current Folder 設為預計存放輸出 CSV 的位置，並確認 MATLAB 找得到程式。
2. 將 `input_filename` 改成要重播的 Zed9361 BIN 檔；若不在 Current Folder，請填入路徑。
3. 如需顯示不同實驗的接收站位置，修改 `my_lat`、`my_lon` 及 `max_radius_nm`。
4. 執行程式，在 Command Window 和地圖視窗查看重播結果。程式每幀加入 `pause(0.125)` 模擬即時重播，實際執行時間還包含解碼及繪圖時間。
5. 重播結束後，確認兩份 CSV 與 Command Window 的分頻道統計。

> 若換用不同取樣率或中心頻率的錄製資料，須一起核對讀檔格式、每幀取樣點數、混頻偏移、濾波、重取樣比例及 `Time_s` 的計算，不能只改 `fs` 或 `fc`。

## 4. 輸出檔案

| 檔案名稱 | 檔案功能 |
| --- | --- |
| `ais_playback_log_<timestamp>.csv` | 重播期間寫入的基本封包與訊號品質紀錄 |
| `Zed_<IQ檔名不含副檔名>_CH1and2_Flag_crc_pass.csv` | 重播迴圈結束後匯出的詳細 CRC PASS 封包資料，供後續封包比對使用 |

目前設定的詳細 CSV 檔名為 `Zed_4NEW_BBIQ_20260821_120s_CH1and2_Flag_crc_pass.csv`。

### CSV 1 — RSSI／SNR 紀錄

| 欄位 | 說明 |
| --- | --- |
| `Time` | 程式重播處理當下的電腦時間（`HH:MM:SS`），不是錄製時的接收時間 |
| `MMSI` & `MessageID` | 船舶識別碼 & AIS 訊息類型 |
| `Channel` | 解碼頻道（1 或 2） |
| `RSSI_dBFS` | 依封包區段的平均訊號功率估算的相對接收強度；雖以此名稱匯出，不應視為已校正的 dBFS |
| `SNR_dB` | 以封包前方區段作為噪聲參考計算的估計值 |

### CSV 2 — CRC PASS 封包資料

| 欄位 | 說明 |
| --- | --- |
| `PacketID` | 匯出封包的流水號 |
| `Channel` | 解碼頻道（1 或 2） |
| `Time_s` | 依所在幀與幀內索引估算的檔案相對時間（秒） |
| `MessageID` & `MMSI` | AIS 訊息類型 & 以九位數格式產生的船舶識別碼 |
| `Latitude` & `Longitude` | 緯度 & 經度（度） |
| `Speed` | 對地航速（SOG，knots） |
| `Course` & `Heading` | 對地航向（COG） & 船首方向（度） |
| `PayloadHex` | 移除 FCS、補齊至整個 byte 並還原位元順序後的 Payload 十六進位表示 |

`Time_s` 的計算式為：

`(frame_idx - 1) * samples_per_frame / fs + (pkt.start_sample - 1) / 48e3`

第一項是該幀相對於檔案起點的時間；第二項是幀內偏移。`pkt.start_sample` 由 **Start Flag 後的第一個資料位元索引**換算，因此不是 Start Flag 本身的時間，也不是經校正的絕對接收時間。

詳細 CSV 的位置與航行欄位僅解析 Type 1、2、3、18。其他訊息類型仍可能匯出，但這些欄位為 `NaN`。

### Command Window — 分頻道解碼統計

| 統計欄位 | 說明 |
| --- | --- |
| `Flag candidates` | 通過旗標間距篩選的候選配對數 |
| `De-stuff valid` | 通過去填充有效性檢查的候選數 |
| `Length=184` | 去填充後剛好有 184 bits 的候選數；這項在 CRC 驗證前統計，不代表 CRC 通過 |
| `CRC PASS` & `CRC FAIL` | 實際進行 CRC 驗證後通過 & 未通過的數量 |

`CRC PASS` 在 `length(msg_bits) >= 38` 的匯出篩選之前累計，所以 **CRC PASS 數不一定等於詳細 CSV 列數**。

## 5. 訊號處理流程

本程式沿用 [RTL_SDR_Flag_Offline_Decoding.md](./RTL_SDR_Flag_Offline_Decoding.md#5-訊號處理流程) 中的 **Flag-Based** 封包解碼流程。差別在於輸入為 Zed9361 錄製的 480 kHz、`int16` 交錯 IQ 資料；CH1 與 CH2 各自混頻、低通濾波並重取樣至 48 kHz 後，再進入相同的解碼流程。

## 6. 交接注意事項

同 [RTL_SDR_Flag_Offline_Decoding.md](./RTL_SDR_Flag_Offline_Decoding.md#6-交接注意事項)

## 7. 歷史版本與功能差異

| 版本 | 舊檔名 | 新檔名 | 主要差異 |
| --- | --- | --- | --- |
| v1 | `zedboard_crossRTL_decoder.m` | `Zed9361_Flag_Decoder_v1_Base.m` | 基礎重播版，保留船舶地圖與 RSSI／SNR 紀錄，沒有詳細封包 CSV 或分頻道統計。另有 Welch PSD 區段，但該區段以 `float32` 讀取預設的 `int16` 錄製檔，修正讀取格式前不應採用該頻譜結果。 |
| v2 | `zedboard_crossRTL_decoder_withCSV_completed.m` | `Zed9361_Flag_Decoder_v2_PacketCSV.m` | 本文件的主版本。新增含 `Time_s` 與 `PayloadHex` 的 CRC PASS 封包 CSV 及分頻道統計，保留地圖與基本紀錄，移除 PSD 計算與繪圖。 |
