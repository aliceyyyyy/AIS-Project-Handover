# Flag-Based 與 Corr-Based：單封包除錯

[Packet_Mismatch_Diagnostics.md](./Packet_Mismatch_Diagnostics.md) 從解碼後的 CSV 找時間接近或內容相似的紀錄。本文件則回到**同一份原始 IQ**，追查一筆已通過 Corr-Based CRC 的封包：**Flag-Based 在該時段有沒有找到起訖旗標？若沒有得到相同封包，差異在哪個階段出現？**

建議順序：**定位 Corr 封包並匯出參考 → 檢查 Flag 的旗標與 CRC → 視需要比較位元或回看波形。**

## 1. 除錯案例與所需資料

| 項目 | 本案例設定 |
| --- | --- |
| IQ 檔案 | `ais_baseband_2MHz_Gain32_8dB_20260821_90s.bin` |
| 資料格式 | RTL-SDR 錄製，2 MHz、`float32`、交錯 I/Q |
| 目標頻道 | CH1 |
| 目標 MMSI | `416009318` |
| Corr 相關峰值 | 約 `1.5418 s`，相對於 IQ 檔案起點 |
| Flag 幀長 | 0.125 s（250000 組 IQ）；本案例的位元與波形腳本預設讀第 13 幀，即 1.500–1.625 s |
| 濾波器係數 | `CLPF.mat`，內含 `CLPF`、`LPF_mix`；Corr 參考匯出與波形比較需要 |

使用 MATLAB 執行，確認 IQ、濾波器檔與各程式所需的參考 MAT 可由 Current Folder 或指定路徑讀取。若改查另一筆封包，先重新定位，再同步更新目標時間、MMSI、參考檔名、幀號與繪圖時窗。不要只換 IQ 檔名，就沿用本案例的第 13 幀或固定旗標索引。

## 2. 定位 Corr 封包並匯出參考位元

**使用程式：** `RTLSDR_Corr_Reference_v2_ExportBits.m`  
**原檔名：** `RTL_crossZedBoard_decoder_export_bits.m`

1. 用 Corr-Based 解碼原始 IQ，取得 CRC PASS 的封包。
2. 對 CH1 中相關峰值落在 `1.5418 s ± 2 ms` 的合格候選，程式會從符元取樣索引換算兩個旗標的時間範圍，並印出起訖幀號。程式標示的 `Start Flag` 時間對應起始旗標的**第一個位元**；`End Flag` 時間對應結束旗標的**最後一個位元**。
3. 確認起訖幀號是否相同。若封包跨幀，原 Flag 版的逐幀旗標配對無法跨幀找到這一對起訖旗標；若沒有跨幀，就繼續檢查該幀內的旗標與 CRC。

### 參考 MAT 包含什麼？

匯出條件比列印時間範圍更嚴格：須為 **MMSI `416009318`**、相關峰值與 `1.5418 s` 相差**小於 0.05 ms**，且能取出完整的起訖旗標範圍，才會寫入 `Corr_reference_416009318.mat`。

| 變數 | 內容 |
| --- | --- |
| `refBits` | **NRZI 解碼後、Bit De-stuffing 前**的位元，從 Start Flag 第一個位元到 End Flag 最後一個位元，包含兩個旗標及中間的填充位元。長度依封包而定，不是最終的 168-bit Payload，也不是整段 236-bit 擷取結果。 |
| `refStart_s` / `refEnd_s` | 起始旗標第一個位元／結束旗標最後一個位元的估算時間。 |
| `refPeak_s` | Corr 相關峰值時間。 |
| `refMMSI` / `refPacketID` / `refPayloadHex` | 用來確認參考對應哪筆 Corr 封包。 |

此程式仍會輸出原有的 CRC PASS CSV。若目前資料夾已有同名 CSV 或參考 MAT，請先備份需要保留的結果。

## 3. 檢查 Flag 在哪一步沒有通過

**使用程式：** `Flag_Corr_Debug_FrameStages.m`  
**原檔名：** `debug_Flag_at_Corr_time.m`

此程式直接讀 IQ，**不需要參考 MAT**。預設以 `targetCorrTime_s = 1.5418` 為中心，找出落在前後各 0.30 秒搜尋區間的幀，再逐一處理這些完整幀；每幀依序檢查五種取樣相位。請優先查看第 2 節定位出的目標幀，而不是把附近所有候選都當成同一筆封包。

輸出於 `AIS_Flag_Debug/`，建議依下列順序查看：

| 輸出 | 怎麼看 |
| --- | --- |
| `frame_summary.csv` | 先找目標幀，查看 `FlagsFound`、`LengthValidCandidates` 與 `CRCPass`。旗標數是各相位累計，不是封包數。 |
| `detected_flags.csv` | 核對旗標出現的幀號、取樣相位與 `FlagTime_s`。這裡記的是旗標起點，不是旗標後的資料起點。 |
| `candidate_stages.csv` | 看同一相位下相鄰旗標配成的候選，再依 `Status` 區分長度不符、去填充無效、不足 16 bits、CRC FAIL 或 CRC PASS。`CandidateTime_s` 是起始旗標後的資料起點估計。 |

**判讀重點：** 只找到一個旗標，不代表找到完整封包；去填充後剛好 **184 bits**，也不代表已通過 CRC。對 Flag-Based 而言，184 bits 在這裡是診斷用的檢查項目，不是進行 CRC 驗證的必要條件。

## 4. 進一步比較位元與取樣波形

下列兩支程式都直接讀同一份 IQ 和第 2 節的參考 MAT，**不必彼此串接，也不讀取第 3 節的 CSV**。

### 4.1 位元對齊與偏移掃描

**使用程式：** `Flag_Corr_Compare_BitOffset.m`  
**原檔名：** `compare_Flag_Corr_bit_recovery_offset_scan.m`

從第 13 幀重做 Flag-Based 解調、硬判決與 NRZI 解碼。對五種取樣相位，在 Corr Start Flag 時間前後 **±2 ms** 搜尋可能起點，擷取與 `refBits` 等長的序列，比較差異位元數。**取樣相位**決定每五個取樣點選哪一點；**起點偏移**則決定從判出的位元序列哪裡開始對齊。兩者不是同一個設定。

| 主要輸出 | 用途 |
| --- | --- |
| `Flag_Corr_alignment_summary.csv` | 各相位在時間窗內的最低差異位元數、起點偏移、起訖旗標差異數。 |
| `Flag_Corr_alignment_offset_scan.csv` | 所有受測起點的分數，可看差異是否隨偏移明顯改變，而不只看最佳點。 |
| `Flag_Corr_best_alignment_bits.csv`、`Flag_Corr_all_phases_bits.csv` | 最佳對齊的逐位元明細，以及各相位最佳對齊的位元比較。 |
| `Flag_Corr_bit_recovery_stem_overlay.png`、`Flag_Corr_min_bit_errors_by_phase.png` | 比較位元疊圖與各相位的最低差異。 |

程式末段另以**相位 2、3、固定起點索引 432**做個案比較。此索引是本案例的設定，不是每次執行都會自動偵測出來的起點。

**判讀限制：** 掃描起點不必先被 Flag-Based 辨識為有效旗標。最低差異只代表這個搜尋範圍內「最接近 Corr 參考」的序列，**不等於 Flag 成功解碼，也不是用已知發射位元驗證的 BER**。

### 4.2 解調波形、取樣點與硬判決

**使用程式：** `Flag_Corr_Compare_DemodSampling.m`  
**原檔名：** `compare_Flag_Corr_demod_sampling.m`

在同一段錄製時間上，對照 Corr 的 Gaussian 濾波後波形與 Flag 的 FM 解調、5 點移動平均後波形。預設顯示 Flag 相位 2、3，並標出取樣點及各自的判決門檻：Corr 使用候選前 12 個樣值的平均（不足 12 個時用 0），Flag 使用 0。

主要輸出為 `Flag_Corr_demod_sampling_full.png`、`Flag_Corr_demod_sampling_zoom.png`，以及 `Corr_demod_samples.csv`、`Flag_demod_samples_phase*.csv`。看圖時，先看**取樣點落在門檻哪一側**，再回到 4.1 看 NRZI 解碼後的位元差異。兩邊波形尺度不同，不要直接比較振幅，也不要把時間接近的兩個點直接視為同一個符元。

**重現前須核對 IQ 共軛：** 此腳本重建 Corr 波形時使用 `.'`（不共軛轉置），但匯出 `refBits` 的 Corr 腳本使用 `'`（共軛轉置）。共軛會翻轉基頻正負頻率。確認兩邊的 IQ 處理方式與實際頻道對應一致前，這張圖只能當診斷圖，不能視為當初產生 `refBits` 的 Corr 波形重現。

## 5. 歷史版本與功能差異

| 版本 | 舊檔名 | 新檔名 | 差異 |
| --- | --- | --- | --- |
| v1 | `RTL_crossZedBoard_decoder_findtime.m` | `RTLSDR_Corr_Reference_v1_FindTime.m` | 印出目標時段內 Corr 封包的旗標時間和起訖幀號，保留 CRC PASS CSV；不匯出參考 MAT。 |
| v2 | `RTL_crossZedBoard_decoder_export_bits.m` | `RTLSDR_Corr_Reference_v2_ExportBits.m` | 保留 v1 的時間與幀號診斷，新增指定封包的參考位元與時間資訊匯出。接續位元或波形比較時使用此版。 |

> 第 4 節的幀號、相位、索引及時窗皆為本案例設定，不是通用預設值。
