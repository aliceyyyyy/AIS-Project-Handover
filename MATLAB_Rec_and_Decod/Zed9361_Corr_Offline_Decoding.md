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

讀取 Zed9361 錄製的 480 kHz 基頻 IQ 檔案，離線解碼指定的 AIS 頻道。以 **Training Sequence Correlation（訓練序列相關）** 找出候選封包的同步位置，再用 HDLC Flag 界定封包範圍。這裡的封包不是指完整 AIS packet 而是指一筆完整 Data (Payload) 的資料。

- 每次解碼一個頻道：CH1 或 CH2。
- 逐一檢查候選封包的 HDLC 開始與結束旗標、去填充後的長度及 CRC，將通過檢查的封包輸出至 CSV。
- 匯出封包的相對時間、Message ID、MMSI、PayloadHex，以及可解析的位置與航行資訊。
- 在 MATLAB Command Window 列出各階段的候選數量和通過率。
- 本版本不繪製波形或頻譜圖。

## 3. 執行方式與參數設定

### 執行環境

- MATLAB 與 Signal Processing Toolbox（`gaussdesign`、`findpeaks`）。
- Zed9361 錄製的 BIN 檔：**int16、Interleaved I/Q**（I₁、Q₁、I₂、Q₂…），取樣率 480 kHz。
- `CLPF.mat`：須包含 `CLPF`（混頻前濾波係數）及 `LPF_mix`（混頻後低通濾波係數）。
> `CLPF.mat` 是東潤學長設計的，設計細節我不清楚，只有從結果去看這兩個濾波器的特性和推測可能的功能。
- 只處理已錄製的資料，執行時無須連接接收器。

### 主要參數

| 變數 | 目前程式設定 | 用途 |
| --- | --- | --- |
| `iq_filename` | `4NEW_BBIQ_20260821_120s.bin` | 指定輸入的 IQ 檔名或路徑 |
| `target_channel` | `1` | `1` = CH1；`2` = CH2 |
| `fs_raw` & `fs_target` | 480 kHz & 96 kHz | 原始取樣率 & 解調前降取樣後的取樣率 |
| `TX_Rb` & `RX_sps` | 9600 bit/s & 10 samples/symbol | AIS 位元率 & 每符元取樣點數；實際取樣使用 `RX_sps` |
| `TX_BT` & `TX_span` | 0.5 & 4 symbols | Gaussian Matched Filter 的 BT & 長度（span） |
| `peak_threshold` & `min_distance` | 0 & 0 samples | 相關峰值的高度門檻（P.TH） & 相鄰最小間距門檻（PDmin） |
| `max_bits_to_capture` | 236 | 每個候選最多擷取的硬判決位元數，不等於 Payload 長度 |

- `fs_raw` & `fs_target` & `RX_sps` & `TX_BT` & `TX_span` 沿用東潤學長的設計（應參考論文）

- 因為是接收別人的訊號，這裡我們並不知道他們 TX 的設定。只是沿用之前在 MATLAB 內模擬自傳自收時，RX 的 Gaussian Matched Filter 和 TX 的數值設定相同，因此 `TX_BT` & `TX_span` 名稱上用 TX，但其實就是 RX 的設定。

- `TX_BT` 改變（0.4 or 0.5）會稍微影響解碼成效，但之前實驗差異不大，最後決定先設為 0.5，我記得是 AIS 建議書規定的最大值。0.5 相較於 0.4，Gaussian 濾波器不會把符元間的轉換抹得那麼平滑，但代價是頻寬較寬，對高頻雜訊的抑制也較少。

- 我認為**主要會影響解碼成效的參數**是 `peak_threshold` & `min_distance`。
  - 目前 `peak_threshold` 設計是套用在整段訊號上，若設得太高（如設為整段訊號的最高值），則其他訊號強度較弱的封包就會不通過門檻，導致這些封包沒被找出來；但若設得太低，又會讓太多峰值並非真正同步點的候選封包進入後續解碼流程，需依賴後續流程篩選掉錯誤或重複解出的封包，增加計算量。
  - `min_distance` 同樣是篩選掉峰值並非真正同步點的候選封包的一個手段，因為若峰值都是完美地落在每個 Packet 的一半訓練序列的位置，那照理來說兩相鄰峰值間的距離一定不會小於一個 Packet。

- **`peak_threshold` & `min_distance` 的數值是重點，或者應該說挑出候選封包的方法是一個重要的設計。**

- `max_bits_to_capture` 設定為 236 bits，是因為原本預期接收到的 AIS Packet 都是 256 bits，和訓練序列做相關以後峰值應該在每個 Packet 的一半訓練序列的位置，即整個封包的第 20 bit，然後從特定候選取樣起點開始取樣 236 bits。

### 操作步驟

1. 讓 MATLAB 找得到程式與 `CLPF.mat`，並將 Current Folder 設為預計存放輸出 CSV 的位置。
2. 將 `iq_filename` 改為要解碼的 Zed9361 錄製檔。若 BIN 不在 Current Folder，請填入路徑。
3. 設定 `target_channel` 並執行。若需分析雙頻道，分別以 `1` 和 `2` 執行。
4. 檢查 Command Window 的同步候選數、完整旗標數、長度正確數及 CRC PASS 數，確認對應 CSV 已輸出。

## 4. 輸出檔案

| 檔案名稱 | 檔案功能 |
| --- | --- |
| `Zed_<IQ檔名不含副檔名>_CH<頻道>_Corr00_crc_pass.csv` | 符合長度且通過 CRC 的封包紀錄 |

目前設定的輸出範例：`Zed_4NEW_BBIQ_20260821_120s_CH1_Corr00_crc_pass.csv`。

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

- Command Window 的 `CRC Pass Rate` 以**長度正確的候選數**為分母，`Overall Valid Rate` 則以**所有同步候選數**為分母。
- Dashboard 的 `CRC FAIL` 不包含未找到完整旗標或長度不符的候選。

## 5. 訊號處理流程

CH1 與 CH2 分別進行混頻及後續解碼處理，圖中以單一流程表示兩頻道共用的演算法。

- 相關結果用來**決定取樣位置**；真正做硬判決的是 **Gaussian Matched Filter 的輸出波形**，不是相關波形。

- 同步峰值決定**候選取樣起點：程式從 `match_index - RX_sps/2` 開始，每 10 點取一個符元**，與 Flag-Based 不同，這裡不會對這 10 點做平均。若取得至少 12 個符元樣值，就以頭 12 個樣值的平均，作為該候選的硬判決門檻；不足 12 個時用 0。（理想這 12 個是剩下來一半的訓練序列，剛好 0 和 1 的數量相同。這是為了解決訊號受 DC 影響而整體振幅以 0 為中心向上或向下移動，使得用 0 當硬判決門檻不再準確的問題。）

- 上一個敘述也是影響解碼成效的重點，應再做更多實驗來改善做法。

<p align="center">
<img src="./mm_Zed9361_Offline_Decoding.png" alt="訊號處理流程圖" width="360" />
</p>

> 於檔案 ?? 另外詳細說明，這個稱為 Corr-Based 的演算法。

## 6. 交接注意事項

- **長度限制：** 去除填充位元後必須剛好有 184 bits（168-bit Payload + 16-bit FCS），並且開始與結束旗標都必須落在候選擷取範圍內。此程式不是通用的可變長度 AIS Decoder。

- **欄位解析範圍：** 目前只解析 Type 1、2、3、18 的位置與航行欄位。其他符合長度且通過 CRC 的類型仍會匯出 MessageID、MMSI 與 PayloadHex，但位置與航行欄位為 `NaN`。

- **時間定義：** `Time_s` 是相關峰值的相對時間，不是絕對時間，也不是 HDLC Start Flag 的時間。做跨演算法比對前，先確認兩份 CSV 採用的時間基準。

- **候選不等於封包：** 同步設定 `MinPeakHeight = 0`、`MinPeakDistance = 0` 可保留更多候選；仍是找相關曲線的峰值，不是逐點掃描。候選變多可能增加運算量與重複結果。本程式不去除重複封包。

- **重跑與命名：** 同一輸入檔名和頻道會寫入相同的 CSV 檔名。若調整同步參數，也請同步修改 `csv_filename` 中寫死的 `peak_threshold` & `min_distance` 標記（目前以 00 表示），以免誤標或覆蓋結果。

- **記憶體用量：** 程式一次讀入整份 BIN，並保留多個中間陣列；處理長錄製檔前，建議先用短檔確認設定及輸出。

## 7. 歷史版本與功能差異

Zed9361 的 Correlation-Based 解碼程式由最初的 Payload 擷取，逐步加入 CRC 驗證、CSV 匯出及同步峰值搜尋調整。

| 版本 | 舊檔名 | 新檔名 | 主要差異 |
| --- | --- | --- | --- |
| v1 | `decode_Zedboard.m` | `Zed9361_Corr_Decoder_v1.m` | 建立訓練序列同步及 Payload 擷取流程。去除填充位元後會移除 16-bit FCS，但**不驗證 CRC**；顯示「解碼成功」不等於 CRC 通過。 |
| v2 | `decode_Zedboard_ver2.m` | `Zed9361_Corr_Decoder_v2_CRC.m` | 新增 **184-bit 長度檢查**（168-bit Payload + 16-bit FCS）、CRC 驗證與解碼統計。另可繪製解調波形、相關峰值及取樣點，適合除錯。 |
| v3 | `decode_Zedboard_ver2_withCSV.m` | `Zed9361_Corr_Decoder_v3_CSV.m` | 保留 v2 的解碼核心，新增 CRC PASS 封包的欄位解析與 CSV 匯出，包含 `Time_s`、`MMSI` 和 `PayloadHex`。移除解調及同步繪圖。 |
| v4 | `ZZ_change_peak.m` | `Zed9361_Corr_Decoder_v4_PeakSearch.m` | 保留 v3 的長度檢查、CRC 驗證和 CSV 匯出。將同步峰值門檻由全段最大相關值的 60% 改成 `0`，最小峰距由 1500 samples 改成 `0`，並新增取樣起點的索引邊界檢查。 |

**版本選用：** 日常離線解碼與 CSV 匯出使用 **v4**；需要查看同步波形或取樣點時，可參考 **v2**。若要比較 **v3 與 v4 的同步設定**，請使用同一份 IQ 檔和同一頻道，並比較 CRC 通過且去重後的封包數，而不只看同步候選數。

## 8. 補充：CLPF & LPF_mix 濾波器
推測 CLPF 應該是通道濾波器，負責擋掉頻帶外的干擾，確保混頻器收到乾淨的 IF 訊號。考慮降頻前 IF frequency = 25 kHz 且 channel bandwidth = 25 kHz，CLPF 截止頻率要大於 37.5 kHz。

LPF 應該是抗混疊濾波器，負責消除混頻倍頻成分（50 kHz），並作為抗混疊濾波器保護降採樣的過程。降頻後現在中心頻率應該是 0 Hz，訊號接著要取樣率降到 96 kHz，因此根據奈奎斯特理論，訊號的最高頻率就絕對不能超過 48 kHz，否則會產生混疊。因此 LPF 截止頻率要小於 48 kHz，且不用太大因為 GMSK 訊號主要能量會集中在 4.8 kHz 以內，且 channel bandwidth = 25 kHz，LPF 截止頻率要大於 12.5 kHz（或約小於應該都安全）。

利用 MATLAB 中的 fvtool 可以檢視濾波器的截止頻率。
```matlab
% 呼叫 fvtool 看濾波器
load('CLPF.mat');
fvtool(CLPF, 1);   % 參數 1 代表這是一個 FIR 濾波器 (分母為 1)，檢視 CLPF (通道濾波器)
title('CLPF (Channel Filter) Frequency Response');
fvtool(LPF_mix, 1);   % 檢視 LPF_mix (抗混疊 / 倍頻濾波器)
title('LPF_mix (Anti-aliasing Filter) Frequency Response');
```
上圖 CLPF 截止頻率約為 0.23 * 480k/2 = 55.2 kHz，下圖 LPF_mix 截止頻率約為 0.05 * 480k/2 = 12 kHz。
<p align="center">
<img src="./CLPF_and_LPFmix.png" alt="濾波器響應" width="540" />
</p>
