# AIS 無雜訊收發模擬與測試樣本整理

這組 MATLAB 腳本用於把已知的 AIS payload 轉成模擬訊號，再以原始發送資料核對接收結果。單封包版適合逐步查看編碼、波形和接收位元，多封包版適合觀察同一段訊號中的多筆封包。

本文記錄舊版模擬工具的用途與操作方式。正式解碼流程以目前使用的版本為準。

## 1. 選擇要執行的腳本

| 想做的事 | 腳本 | 主要結果 |
| --- | --- | --- |
| 逐步檢查一筆封包的收發過程 | `AIS_TXRX_No_Noise_oneP.m` | 封包編碼、GMSK 調變、I/Q 波形與頻譜、接收位元比對圖，以及單筆 BER |
| 比較連續多筆封包的接收結果 | `AIS_TXRX_No_Noise_vermoredata.m` | 整段訊號的同步與取樣圖、逐包位元比對與 BER，以及重組的 NMEA 句子 |
| 從 NMEA 文字檔整理可用的測試樣本 | `extract.m` | 依訊息類型分類的四個 `.mat` 檔 |

**重要的是，`AIS_TXRX_No_Noise_vermoredata.m` 會對已知的 TX 資料產生出對應的理想無誤碼的解碼結果，因此能用來在 USRP 當 TX 做對傳實驗時，和接收方的解碼結果做比對，從而得出誤碼率。**

## 2. 準備模擬輸入

兩份模擬腳本都內建測試 payload，可直接使用。若要更換樣本，請填入 **28 字元的 AIS payload（168 bits）**，也就是 NMEA 句子的 payload 欄位。

- **單封包版**修改檔案開頭的 `RAW_DATA`。若手上有 `data_type1.mat`，可使用同一區段已註解的範例，從第一筆 NMEA 句子擷取 payload。
- **多封包版**修改檔案開頭的 `RAW_DATA_list`。預設有 10 筆，腳本按清單順序將各封包串成一段連續模擬訊號。

兩版在接收端都會載入 `CLPF.mat`，其中需包含 `CLPF` 與 `LPF_mix`。將該檔放到 MATLAB 目前工作目錄，或確認 MATLAB 能從搜尋路徑找到它。準備好後執行所選的腳本即可。

## 3. 查看模擬結果

### 單封包版

從 TX 的封包編碼和 GMSK 調變圖開始，可依序查看 I/Q 波形、頻譜，以及 RX 的同步點、取樣點與位元比對圖。Command Window 顯示擷取範圍內的 NRZI 位元 BER，以及接收端從兩個 HDLC 旗標之間擷取的資料是否和 TX 對應資料一致。這段資料仍含填充位元與 FCS。

### 多封包版

先看整段訊號的同步圖確認候選封包位置，再打開各候選封包的圖窗查看取樣值、NRZI 位元和還原 payload。Command Window 顯示偵測到的同步點數、逐包 BER、找不到完整旗標時的警告，以及重組的單句 `!AIVDM`。還原後的 payload 也可在 MATLAB 工作區的 `all_payload_bits` 查看。

- **逐包比對方式**依 RX 偵測順序對應 TX 清單。若中途漏偵測或多偵測，後續 BER 與 payload 比對可能對到不同封包。
- **接收結果的判讀**以 TX 參考資料的位元比對為準。舊版多封包腳本在還原 payload 時移除 FCS，未執行 RX 端 CRC 驗證。Command Window 的「解碼成功」是擷取階段的提示。

## 4. 從 NMEA 文字檔整理樣本

只有需要從自己的 NMEA 文字資料挑選樣本時，才需執行 `extract.m`。

1. 將逐行儲存 NMEA 句子的 `nmea-sample.txt` 放到 MATLAB 目前工作目錄，或修改腳本開頭的 `filename`。
2. 執行腳本。它會依 payload 開頭的字元分類，將完整 NMEA 句子存到 `data_type1.mat`、`data_type2.mat`、`data_type3.mat` 和 `data_typeothers.mat`。Type 1 的分類另外要求句子的片段編號為 1。
3. 若要在模擬中使用自選樣本，可用單封包版的載入範例，或將選定句子的 payload 填到多封包版的 `RAW_DATA_list`。多封包版預設使用內建清單。

> `nmea-sample.txt` 來自 https://www.aishub.net/ais-dispatcher

## 5. 補充：加入 AWGN
我更早的研究有嘗試加入 AWGN 來模擬真實可能遇到的情況，並觀察誤碼率變化，但程式碼遺失了。若要再分析這部分，可以參考學長的作法或自行增加。（我當初做是覺得學長的作法有一點點怪。）
