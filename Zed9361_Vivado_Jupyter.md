# Zed9361 接收機開發現況 & Vivado 檔案與 Jupyter 上的檔案對應整理

我用的 Zed9361 接收機的 Vivado 檔案都放在 /home/pieapple/Vivado_proj/alice，Jupyter 上的檔案放在 ProJ_Alice (操作接收機的檔案放在子資料夾 GMSK_TX_RX。)

## 1. 我接手時

我接手的檔案 Vivado 是 **/home/pieapple/broan_vivado/GMSK_TX_RX**，裡面有把 AIS 收發機做出來，就如同東潤學長論文所說。Jupyter 上則沒有找到完整的對應操作檔案，但我後續拿來參考的檔案是 ProJ_Lin/GMSK_TX_RX/GMSK_AD9361。

根據論文，我猜測他是有分別用 USRP 當發射機和 Zed9361 接收機做訊號對傳，以及用 USRP 當接收機和 Zed9361 發射機做訊號對傳，但沒有用 ZedBoard 做自傳自收。另外再根據 Vivado 內容以及東潤學長寫的 tutorial，這個接收機是下指令後會進入 capture 模式，擷取固定一小段訊號 (與 buffer 大小有關)，需要再下指令，擷取下來的訊號才會進入後續 GMSK 解碼流程。

對了，我推測學長設計的 Vivado 檔案是參考他的 MATLAB 設計，所以務必了解在 MATLAB 上如何做訊號收發，有必要時應該參考學長的原檔案。唯獨有一些差異在於，學長在 Vivado 檔案中加入了 Freq_Sync (頻偏補償) 模組，以及因為在硬體不能做太多複雜運算，所以和 training sequence 做 correlation 的方法也不同，是先把數值都正規化成 1 或 0，再做 correlation。總之務必要仔細抓出和 MATLAB 當中做法不同的模組。

然後在 Vivado 檔案裡面有很多 BD，但總之通常其他都是測試或用來跑模擬的檔案，主檔案 AIS 收發機應該都會叫 GMSK_TX_RX。然後 module 的相關 library 放在 /home/pieapple/zedboard_doc/NCU_SDR_Verilog_LIB_2022，/home/pieapple/zedboard_doc 還有很多其他資料可以看看。

## 2. 我的第一次改版

我複製原檔案後，先不管發射機功能，我開始要試著能重現用 USRP 當發射機和 Zed9361 接收機做訊號對傳。因為 AD9361 初始化是沿用學長的收發器設定 (PYNQ_AD9361_Configuration.txt)，好像會同時開收發，但反正我這邊沒有改 BD。

我發現照學長的方法，最多只能接收兩包 AIS 封包 (各 12800 點)，因為一次最多擷取約 32000 點。然後我又透過 Simulation 檢查出有些模組要修改才能讓兩包都解碼正確，詳細可以參考 估咪_Zed9361接收機(和USRP對傳實驗)_20260722.pptx 有寫。

最後這個實驗用的 Vivado 檔案應該是 **/home/pieapple/Vivado_proj/alice/backup_0729/gmsk_tx_rx_alice/ 裡面的 GMSK_TX_RX_wrapper** ，目前 Jupyter 上它的 bit 和 hwh 檔是 GMSK_TX_RX_new0722.bit 和 GMSK_TX_RX_new0722.hwh，操作 ipynb 檔案是 GMSK_RX_decode_0722.ipynb。(或者是 Jupyter 上它的 bit 和 hwh 檔是 GMSK_TX_RX_new0722002.bit 和 GMSK_TX_RX_new0722002.hwh，操作 ipynb 檔案是 GMSK_RX_decode_0722002.ipynb。，我不確定這兩個檔案哪裡不同，你試試看。) ipynb 檔案最後會下載解碼結果，需要再用交接資料夾內的 \Zed9361_RX\ZedBoard\MATLAB_PYNQ_decode 裡面的程式碼解碼，並和正確答案比對。

**我認為重要的 module 是 Freq_Sync，務必了解他是怎麼運作的，以及 Phase_Hold 模組中的 Match Value 參數 (我認為相當於 MATLAB 當中的 peak_threshold) 可能會影響解碼結果**

## 3. 我的第二次改版

如 估咪_Zed9361接收機(和USRP對傳實驗)_20260722.pptx 所說的，我後來想把接收機改成可以連續接收然後就直接進解碼的。

所以首先我先處理了原始整個專案的 clock 設定，因為我認為原始學長設定 480 kHz 太慢，因此改為 100 MHz。連帶 AD9361 橋接到 ZedBoard 的部分，我接著改了 AD9361_SPI 模組，讓資料率可以掉到 480 kHz。也因此在 EXP_0821 去做實驗時，我的 newer 就是指這個版本，目前還只能錄製 IQ，還沒有解碼部分，因為我嘗試將原本學長的解碼模組接上去，但是因為 clock 改變後原始邏輯會有問題，最後暫時打住。 (可以參考 /Zed9361_RX/Zed9361接收機測試歷程2 (包含一些其他內容).html 可以看到我試著大改，但一團混亂。)

對了，另外在 BD 中也會看到，我還把 TX 部分模組刪掉，只留下 RX 需要用的。在操作 ipynb 檔案的程式邏輯也有改，總之是希望能達到連續擷取效果。

EXP_0821 去做實驗時，Zed9361 newer 的 Vivado 檔案應該是 **/home/pieapple/Vivado_proj/alice/gmsk_tx_rx_alice/ 裡面的 GMSK_TX_RX_cont BD**，(若打開檔案沒看到 BD，要去 source 找並手動加入，我也不知道為什麼會這樣)，目前 Jupyter 上它的 bit 和 hwh 檔是 GMSK_RX_cont_0805_test.bit.bit 和 GMSK_RX_cont_0805_test.bit.hwh，操作 ipynb 檔案是 EXP_0821/EXP4_new_capture_BBIQ_sametime_RTL_SDR.ipynb。

我認為若要接續做，要一個一個把解碼模組慢慢接上去，並注意 pipeline。**要注意的是目前這個 Vivado 檔案中的模組 .v 檔案有可能有些是我 7/31 大改後的**，因為我覺得當時改得很糟，我認為要注意檢查 .v 檔案修改日期，可以和第一次改版裡面的 .v 檔案比對，若有比第一次改版更新的修改日期，應該就是那些被我亂改的，建議以第一次改版裡面的 .v 檔案為準接續修正。

## 4. 其他建議

對了，ZedBoard 上面的 SD 卡因為也是學長燒錄的所以有放哪些東西我也不太清楚。因為我們沒有用 iio，所以控制 AD9361 只能直接改暫存器數值，務必小心，然後建議可以把常用功能寫成函式。AD9361 初始化目前是沿用學長的收發器設定 (PYNQ_AD9361_Configuration.txt)，我雖然認為這樣不太好但沒有改，你再研究一下，也許可以用交接資料夾當中的 Zed9361_RX/AD9361/ad9361cs.zip 工具弄。

做的過程中一定會發現好像哪裡怪怪的，相信自己勇敢地改，學長學姊不一定是對的 (但 AI 也可能錯)，建議前人的東西就當成一個參考架構就好，做出自己的成果！然後多備份跟紀錄修改了哪裡，版本控制很重要。有問題多問，放心問，加油！
