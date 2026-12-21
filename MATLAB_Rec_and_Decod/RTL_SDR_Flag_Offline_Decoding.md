# RTL-SDR AIS 離線重播與解碼（Flag-Based）

## 1. 程式基本資訊

| 項目 | 說明 |
| --- | --- |
| 舊檔名 | `standalone_ais_playback_ver4_center_dashboardCH_withCSV.m` |
| 新檔名 | `RTLSDR_Flag_Decoder_v4_PacketCSV.m` |
| 資料來源 | RTL-SDR 錄製的基頻 IQ 資料 |
| 開發環境 | MATLAB |
| 解碼方法 | Flag-Based（舊稱 AI） |
| 原始檔案位置 | \EXP_0821\5_IQrecord_RTLSDR_Zed9361_newver |

## 2. 程式功能

讀取已錄製的 RTL-SDR IQ 檔案，逐幀重播並解碼 AIS CH1 與 CH2。以 **HDLC Flag** 界定候選封包，再進行 Bit De-stuffing 和 CRC 驗證。

- 在 MATLAB Command Window 更新船舶資訊，並以雙地圖顯示船舶軌跡、最後位置及歷史位置分布。
- 輸出兩份 CSV：一份記錄 RSSI／SNR，另一份記錄 CRC 通過的封包資訊，包含 `Time_s` 與 `PayloadHex`，供後續封包比對使用。
- 重播結束後列出 CH1、CH2 的候選數、去填充有效數、長度為 184 bits 的數量，以及 CRC PASS／FAIL 數量。
- 本版本有船舶地圖，但不繪製離線平均 PSD（程式碼已移除）。

## 3. 執行方式與參數設定

### 執行環境

- MATLAB 與 Signal Processing Toolbox（使用 `fir1`、`resample`）。
- RTL-SDR 錄製的 BIN 檔：**float32、Interleaved I/Q**（I₁、Q₁、I₂、Q₂…），取樣率 2 MHz。
- 執行時不必連接 RTL-SDR。程式會嘗試使用 `geoaxes` 和 `streets` 底圖；若初始化失敗，則改用一般經緯度座標軸。

### 主要參數

| 變數 | 目前程式設定 | 用途 |
| --- | --- | --- |
| `input_filename` | `ais_baseband_2MHz_Gain32_8dB_20260821_60s.bin` | 指定要重播的 IQ 檔名或路徑 |
| `fs` & `fc` | 2 MHz & 162 MHz | 錄製資料的取樣率與中心頻率設定 |
| `samples_per_frame` | 250000 | 每幀讀取 250000 組複數 IQ 取樣點，對應 0.125 s 的資料 |
| `my_lat` & `my_lon` | 24.9889159 & 121.0107183 | 地圖上的 AIS 接收站位置，也是雷達圈中心 |
| `max_radius_nm` | 20 NM | 雷達圈最大半徑，每 10 NM 畫一圈 |

### 操作步驟

1. 將 MATLAB Current Folder 設為預計存放輸出 CSV 的位置，並確認 MATLAB 找得到程式。
2. 將 `input_filename` 改成要重播的 BIN 檔。若檔案不在 Current Folder，請填入路徑。
3. 如需繪製不同實驗的接收站位置，修改 `my_lat`、`my_lon` 及 `max_radius_nm`。
4. 執行程式，在 Command Window 查看船舶資訊，並在 `AIS Offline Radar` 視窗查看地圖。程式每幀加入 `pause(0.125)` 模擬重播節奏，實際執行時間還包含解碼與繪圖時間。
5. 等重播結束，確認 Command Window 的分頻道統計與兩份 CSV。

> 若換用不同取樣率或中心頻率的資料，不要只改 `fs` 或 `fc`。也要一起核對頻道混頻偏移、濾波、重取樣比例及 `Time_s` 中固定使用的 48 kHz。

## 4. 輸出檔案

| 檔案名稱 | 檔案功能 |
| --- | --- |
| `ais_playback_log_<timestamp>.csv` | 重播期間寫入的封包訊號品質紀錄，包含 RSSI 與 SNR |
| `RTL_<IQ檔名不含副檔名>_CH1and2_Flag_crc_pass.csv` | 重播迴圈結束後匯出的 CRC PASS 封包資料，包含相對時間與 PayloadHex |

以目前的輸入檔為例，第二份 CSV 為 `RTL_ais_baseband_2MHz_Gain32_8dB_20260821_60s_CH1and2_Flag_crc_pass.csv`。

### CSV 1 — RSSI／SNR 紀錄

| 欄位 | 說明 |
| --- | --- |
| `Time` | 重播處理當下的電腦時間（`HH:MM:SS`），不是錄製當下的接收時間 |
| `MMSI` | 船舶識別碼 |
| `MessageID` | AIS 訊息類型 |
| `Channel` | 解碼頻道（1 或 2） |
| `RSSI_dBFS` | 依候選封包區段的平均訊號功率估算的相對接收強度 |
| `SNR_dB` | 以封包前方一小段訊號作為噪聲參考計算的估計值 |

### CSV 2 — CRC PASS 封包資料

| 欄位 | 說明 |
| --- | --- |
| `PacketID` | 匯出封包的流水號 |
| `Channel` | 解碼頻道（1 或 2） |
| `Time_s` | 依幀位置與幀內封包索引估算的相對時間，單位為秒 |
| `MessageID` & `MMSI` | AIS 訊息類型 & 以九位數格式產生的船舶識別碼 |
| `Latitude` & `Longitude` | 緯度 & 經度（度） |
| `Speed` | 對地航速（SOG，knots） |
| `Course` & `Heading` | 對地航向（COG）& 船首方向，單位為度 |
| `PayloadHex` | 移除 FCS 並還原位元順序後的 Payload 十六進位表示；非整 byte 的 Payload 會先補齊 |

`Time_s` 的計算式為：

`(frame_idx - 1) * samples_per_frame / fs + (pkt.start_sample - 1) / 48e3`

其中第一項是該幀相對於檔案起點的時間，第二項是幀內的時間偏移。`pkt.start_sample` 由 **Start Flag 後的第一個資料位元索引**換算，因此這個時間不是 Start Flag 本身的時間，也不是經校正的絕對接收時間。

位置與航行欄位目前只解析 Type 1、2、3、18；其他類型仍可能匯出，但這些欄位為 `NaN`。`CRC PASS` 統計在 CSV 的 `length(msg_bits) >= 38` 篩選之前累計，因此 **CRC PASS 數不一定等於 CSV 列數**。

## 5. 訊號處理流程

CH1 與 CH2 各自混頻至基頻，再執行同一套解碼流程。這裡的同步依據是 **HDLC Flag 配對**，不是 Correlation-Based 使用的訓練序列相關峰值。

- **低通濾波：** 抑制搬移至基頻後的頻帶外成分，再將資料重取樣至 48 kHz。

- **符元取樣與硬判決：** 48 kHz 對應每符元 5 個取樣點。程式依序嘗試 5 種起始相位，每隔 5 點取一點，並以 0 作為硬判決門檻。

- **兩種長度判斷：** 去填充前，程式以 `end_idx - start_idx` 是否介於 30 至 300 篩選候選。去填充後，至少須有 16 bits 才會執行 CRC 驗證。`Length=184` **只供統計，不是 CRC 驗證或 CSV 匯出的必要條件**。

<p align="center">
<img src="./mm_RTL_SDR_Recording_and_Decoding.png" alt="訊號處理流程圖" width="180" />
</p>

> 於檔案 ?? 另外詳細說明，這個稱為 Flag-Based 的演算法。

## 6. 交接注意事項

- **時間欄位不要混用：** RSSI／SNR 紀錄中的 `Time` 是電腦重播時間；詳細封包 CSV 的 `Time_s` 才是依錄製檔的取樣位置估算的相對時間。與 Corr 版比對時，也要注意 Corr 版記的是相關峰值位置。

- **封包數比較：** Flag-Based 不限定 168-bit Payload，Corr 版則要求去填充後恰好 184 bits（168-bit Payload + 16-bit FCS）。若要比較，先讓兩邊使用相同的頻道、Payload 長度與訊息類型條件，再做去重。
 
- **未去重：** 同一個封包可能在不同取樣相位被重複找到；程式不會自動排除。

- **逐幀處理：** HDLC Flag 配對不跨幀；檔案末尾若不足一整幀，該段 IQ 不會解碼。

- **訊號品質為估計值：** RSSI 未校正為絕對功率（dBm），SNR 也取決於封包前方區段能否代表噪聲。

- **重複執行：** 詳細封包 CSV 以輸入檔名命名。重播同一檔案前，若要保留先前結果，請先改名或備份。

- **地圖著色：** 本版以船舶最新封包的 RSSI 著色，不一定與地圖上那筆歷史位置來自同一封包。若需要按位置紀錄著色或重現海報地圖，請使用第 7 節的 Map 分支。

## 7. 歷史版本與功能差異

三支程式共用 `standalone_ais_playback_ver4` 的 Flag-Based 解碼核心，也都保留基本的 `ais_playback_log_*.csv`。**PacketCSV 和 Map 是不同用途的分支，不是後者完整取代前者。**

| 舊檔名 | 新檔名 | 主要差異與用途 |
| --- | --- | --- |
| `_center_dashboardCH.m` | `RTLSDR_Flag_Decoder_v4_Base.m` | 基礎重播版。顯示船舶資訊與地圖，並在重播後繪製 Welch 平均 PSD；沒有詳細 CRC PASS 封包 CSV。 |
| `_center_dashboardCH_withCSV.m` | `RTLSDR_Flag_Decoder_v4_PacketCSV.m` | **本文件的主版本。** 新增詳細 CRC PASS 封包 CSV 和雙頻道統計，保留地圖，但移除 PSD 繪圖。適合做封包比對與實驗統計。 |
| `_center_dashboardCH_color_limits.m` | `RTLSDR_Flag_Decoder_v4_Map.m` | 地圖展示版。將位置與該位置封包的 RSSI 一起保存，左右圖共用 `[-25, -5] dB` 色階，並於重播結束時強制重繪。保留基本 RSSI／SNR 紀錄，但不輸出詳細封包 CSV 或分頻道統計，也不繪製 PSD。 |
