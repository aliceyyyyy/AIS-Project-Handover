# RTL-SDR 與 Zed9361 離線 PSD 比較

## 1. 程式基本資訊

| 項目 | 說明 |
| --- | --- |
| 舊檔名 | `RTLSDR_and_Zedboard_for_poster.m` |
| 新檔名 | `RTLSDR_Zed9361_PSD_Compare_v2_Poster.m` |
| 資料來源 | RTL-SDR 與 Zed9361 錄製的基頻 IQ 資料 |
| 開發環境 | MATLAB |
| 分析方法 | Welch 平均功率頻譜密度（Power Spectral Density, PSD） |
| 原始檔案位置 | \EXP_0821\5_IQrecord_RTLSDR_Zed9361_newver |

## 2. 程式功能

此程式用來製作 TASTI 海報 **Figure 4** 的雙接收器頻譜圖。它分別讀取 RTL-SDR 與 Zed9361 的 IQ 檔案，計算各自的平均 PSD，並用相同的頻率範圍呈現兩個 AIS 頻道附近的頻譜。

- 上圖顯示 Zed9361 的 X 秒錄製資料；下圖顯示 RTL-SDR 的 X+30 秒錄製資料。
- 兩張圖都標出 CH1（161.975 MHz）與 CH2（162.025 MHz），方便對照峰值與頻道位置。
- 依兩台接收器的取樣率分別設定 `NFFT`，讓兩幅頻譜的頻率格點間距接近。
- 本程式只分析已錄製的 IQ 資料，不進行收訊、AIS 封包解碼或 CRC 驗證。

## 3. 執行方式與參數設定

### 執行環境與輸入檔案

- MATLAB 與 Signal Processing Toolbox（使用 `pwelch`）。
- 執行時無須連接接收器。兩份 BIN 檔皆採 **Interleaved I/Q** 格式（I₁、Q₁、I₂、Q₂…），但取樣率與資料型態不同。

| 接收器 | 程式預設輸入檔 | 取樣率 | 資料型態 | 中心頻率 |
| --- | --- | --- | --- | --- |
| RTL-SDR | `ais_baseband_2MHz_Gain32_8dB_20260821_90s.bin` | 2 MHz | `float32` | 162 MHz |
| Zed9361 | `4NEW_BBIQ_20260821_60s.bin` | 480 kHz | `int16` | 162 MHz |

### 主要參數

| 變數 | 目前程式設定 | 用途 |
| --- | --- | --- |
| `rtl_filename` & `zed_filename` | 如上表 | 指定兩台接收器的 BIN 檔名或路徑 |
| `rtl_fs` & `zed_fs` | 2 MHz & 480 kHz | 依各自取樣率設定讀取區塊長度並建立頻率軸 |
| `rtl_fc` & `zed_fc` | 162 MHz & 162 MHz | 將基頻頻率偏移轉成圖上的射頻頻率 |
| `rtl_datatype` & `zed_datatype` | `float32` & `int16` | 指定 `fread` 讀取每個 I 或 Q 分量的資料型態 |
| `chunk_time` | 0.5 s | 每次從 BIN 讀取的資料時間 |
| `nfft_rtl` | 8192 | RTL-SDR 的 Welch 視窗長度與 FFT 點數；格點間距約 244.14 Hz |
| `nfft_zed` | 2048 | Zed9361 的 Welch 視窗長度與 FFT 點數；格點間距約 234.38 Hz |
| `fmin_mhz` & `fmax_mhz` | 161.92 & 162.08 MHz | 兩張圖共用的 X 軸顯示範圍 |

### 操作步驟

1. 將兩份 BIN 放在 MATLAB Current Folder，或在 `rtl_filename`、`zed_filename` 填入實際路徑。
2. 核對兩份檔案的取樣率、資料型態及錄製中心頻率，不要把兩台接收器的設定互換。
3. 執行程式，查看 `Coastal AIS Signal Analysis` 圖窗。上圖是 Zed9361，下圖是 RTL-SDR。
4. 在 Command Window 確認兩份資料實際納入計算的區塊數、`NFFT` 與頻率格點間距 `df`。
5. 如需將圖放入海報，請從 MATLAB 手動匯出；程式沒有自動存圖。

## 4. 輸出結果

| 輸出 | 內容 |
| --- | --- |
| MATLAB Figure | 一個圖窗、上下兩張平均 PSD 子圖；共用 X 軸範圍，各自依顯示頻段設定 Y 軸 |
| Command Window | 每台接收器納入計算的區塊數、估算時長、`NFFT` 及 `df = fs / NFFT` |

**本程式不會自動產生 PNG、CSV 或其他輸出檔案。**

## 5. 訊號處理流程

兩份 IQ 資料各自執行相同的 PSD 計算流程，但使用各自的取樣率、資料型態及 `NFFT`。



### 檔案讀取區塊與 Welch 視窗

- **檔案讀取區塊：** 每次讀取約 0.5 秒的 IQ，區塊之間不重疊。
- **Welch 視窗：** 在每個讀取區塊內，再由 `pwelch` 以 `NFFT` 個取樣點為一個視窗，相鄰視窗重疊 `NFFT/2` 點，也就是 50%。這不是指相鄰的 0.5 秒讀取區塊互相重疊。
- **平均方式：** 先對各區塊的 PSD 做等權線性平均，再用 `10 * log10(...)` 轉成 dB/Hz；不是直接平均 dB 值。

## 6. 交接注意事項

- **比較頻譜特徵，不比較絕對功率。** 兩份 IQ 的資料型態、數值尺度及接收增益未做跨設備校正，兩張圖的 Y 軸範圍也各自設定。可比較 CH1、CH2 的峰值位置及頻譜形狀，但不能用峰值高低直接判斷哪台接收器接收到的絕對功率較強。

- **本程式沒有對齊兩段錄製的時間。** 它分別讀取兩份檔案並計算平均 PSD，不會擷取兩台接收器共同的錄製時段。若要比較同一時段，須先依錄製時間切出對應的 IQ 資料。

- **換檔後要更新標題。** 子圖標題中的 `60 s`、`90 s` 是寫死的，不會跟著輸入檔案更新。

- **終端顯示的是估算時長。** 程式以 `chunk_count * chunk_time` 計算。若最後一個區塊不足 0.5 秒但仍有至少 `NFFT` 組 IQ，程式會納入它，並以與完整區塊相同的權重平均；若不足 `NFFT` 組則略過。因此顯示時長不一定等於檔案的精確時長。

## 7. 歷史版本與功能差異

| 版本 | 原檔名 | 新檔名 | 主要差異 |
| --- | --- | --- | --- |
| v1 | `RTLSDR_and_Zedboard.m` | `RTLSDR_Zed9361_PSD_Compare_v1.m` | 頻譜檢查版。顯示 RTL-SDR 全頻寬、RTL-SDR ±240 kHz 放大圖，以及 Zed9361 全頻寬圖。兩台都用 `NFFT = 2048`，三幅圖共用 Y 軸範圍。 |
| v2 | `RTLSDR_and_Zedboard_for_poster.m` | `RTLSDR_Zed9361_PSD_Compare_v2_Poster.m` | 本文件的主版本。改成兩張子圖，聚焦同一 AIS 頻段；分別設定 `NFFT` 以取得接近的頻率格點間距，並讓兩張圖各自設定 Y 軸。用於海報 Figure 4。 |
