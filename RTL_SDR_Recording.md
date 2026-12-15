
# RTL-SDR AIS 訊號錄製與即時解碼（固定增益）

## 1. 程式基本資訊

| 項目 | 說明 |
| --- | --- |
| 程式名稱 | `standalone_ais_gainfix_record.m` |
| 使用平台 | RTL-SDR |
| 開發環境 | MATLAB |
| 解碼方法 | Flag-Based |

## 2. 程式功能

使用 RTL-SDR 以固定增益接收並錄製 AIS 基頻 IQ 訊號，並即時解碼 CH1 與 CH2。

- 停用 AGC，使用手動設定的接收增益。
- 即時顯示船舶資訊、RSSI、SNR 及偵測船舶總數。
- 達到設定錄製時間後自動停止並釋放硬體。
- 儲存原始 IQ Data、錄製參數及封包紀錄。
- 使用 Welch's Method 進行離線平均 PSD 分析。
- 本版本僅提供文字介面，不繪製船舶地圖。（原本的地圖繪製功能仍保留在程式碼中，只是被註解掉。）

## 3. 執行方式與參數設定

### 執行環境

- RTL-SDR 接收器及天線
- MATLAB
- Communications Toolbox
- Communications Toolbox Support Package for RTL-SDR Radio
- Signal Processing Toolbox
- MATLAB 版本：我是用 R2024b

### 主要參數

| 變數 | 目前設定值 | 用途 |
| --- | --- | --- |
| `fs` | 2 MHz | 取樣率 |
| `fc` | 162 MHz | 接收中心頻率 |
| `samples_per_frame` | 250000 | 每幀取樣點數（0.125 s） |
| `max_record_time` | 390 s | 設定錄製時間 |
| `target_gain` | 32.8 dB | 手動接收增益 |

### 操作步驟

1. 將天線及 RTL-SDR 接收器連接至電腦。
2. 開啟 MATLAB，確認 Current Folder 為預計儲存資料的位置。
3. 根據實驗需求修改 `max_record_time` 及 `target_gain`。
4. 執行程式，於 Command Window 查看即時解碼資訊及錄製進度。
5. 等待錄製自動結束及 PSD 分析完成。
6. 確認輸出檔案是否成功產生。

> 若修改取樣率或中心頻率，須同步檢查混頻、濾波、降取樣及檔名設定。

## 4. 輸出檔案

正常執行完成後，會於 MATLAB Current Folder 產生以下四種檔案。

以下以 Gain = 32.8 dB 為例，`<timestamp>` 為程式啟動時間，格式為 `yyyymmdd_HHMMSS`。

| 檔案名稱 | 檔案功能 |
| --- | --- |
| `ais_baseband_2MHz_Gain32_8dB_<timestamp>.bin` | 原始基頻 IQ 訊號 |
| `ais_metadata_Gain32_8dB_<timestamp>.json` | 錄製參數紀錄 |
| `ais_packet_log_Gain32_8dB_<timestamp>.csv` | 通過 CRC 檢查且符合基本長度條件的封包紀錄 |
| `PSD_ais_baseband_2MHz_Gain32_8dB_<timestamp>.png` | 離線平均 PSD 頻譜圖 |

### BIN — 原始 IQ Data

- Data Type：float32
- Data Format：Interleaved I/Q
- Sampling Rate：2 MHz
- Center Frequency：162 MHz
- 用途：後續離線解碼、頻譜分析及訊號處理
- 資料量：約 16 MB/s = Sampling Rate × (4+4 bytes/s)

### JSON — Metadata

包含以下錄製參數：

- SampleRate
- CenterFrequency
- DataType
- DataFormat
- RecordTime_sec
- SamplesPerFrame
- GainMode
- TunerGain_dB
- DataFileName

### CSV — Packet Log

| 欄位 | 說明 |
| --- | --- |
| Time | 封包處理當下的系統時間（HH:MM:SS） |
| MMSI | 船舶識別碼 |
| MessageID | AIS 訊息類型 |
| Channel | AIS 頻道（CH1 或 CH2） |
| RSSI_dBFS | 估算的相對接收訊號強度 |
| SNR_dB | 估算的訊號與噪聲功率比 |

### PNG — Average PSD

- 使用 Welch's Method 計算平均 PSD。
- 每次讀取 0.5 秒 IQ Data。
- NFFT：2048
- Overlap：50%（100% × 相鄰區段重疊的取樣點數 / Hamming Window 長度）
- 標示 AIS CH1（161.975 MHz）及 CH2（162.025 MHz）。

## 5. 訊號處理流程

CH1 與 CH2 分別進行混頻及後續解碼處理，圖中以單一流程表示兩頻道共用的演算法。

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#ffffff',
    'primaryBorderColor': '#000000',
    'primaryTextColor': '#000000',
    'lineColor': '#000000'
  }
}}%%
flowchart TD
    A[/RTL-SDR IQ Data/]
    A --> B["Complex Mixing 
    (±25 kHz)"]
    B --> C["Low-Pass Filter 
    (12 kHz)"]
    C --> D["Resampling 
    (48 kHz)"]
    D --> E["FM Discriminator"]
    E --> F["Moving Average 
    (5 samples)"]
    F --> G["Symbol Sampling 
    (5 phases)"]
    G --> H["Hard Decision 
    (threshold = 0)"]
    H --> I["NRZI Decoding"]
    I --> J["HDLC Flag Detection"]
    J --> K["Bit De-stuffing"]
    K --> L["CRC Check"]
    L --> M["AIS Message Parsing"]
    M --> N[/Packet Logging & Display/]

    classDef io fill:#e1f5fe,stroke:#0288d1
    class C,D,E,F,G,H,I,J io;
```

> 於檔案 ?? 另外詳細說明，這個稱為 Flag-Based 的演算法。

## 6. 交接注意事項

- CSV 未儲存完整 PayloadHex。
- CSV 未排除重複封包。
- CSV 的 Time 為程式處理時間，並非精確的訊號接收時間。
- JSON 中的 RecordTime_sec 為設定錄製時間，並非實際 IQ 資料長度。
- 錄製計時於硬體初始化前開始，實際錄製時間可能較短。
- 解碼採逐幀處理，未保留跨幀封包；達到停止條件的最後一幀會儲存 IQ 資料，但不進行即時解碼。
- RSSI 及 SNR 為程式估計值，未進行絕對功率校正。
