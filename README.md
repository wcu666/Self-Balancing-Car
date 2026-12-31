# 雙輪自平衡車：從電路雕刻到網頁遙控

> 基礎物理實驗學 3B 期中專題  
> 組員：吳昌育、蔡政達、張中睿 ｜ 指導教授：段必輝

線上網頁：[https://wcu666.github.io/Self-Balancing-Car/](https://wcu666.github.io/Self-Balancing-Car/)

<p align="center">
  <img src="image/car_stand.jpg" alt="雙輪自平衡車成品照" width="320">
</p>

---

## 專題簡介

本專題從底層硬體出發，打造一台能自主維持直立並接受 Wi-Fi 無線遙控的雙輪自平衡車（Two-Wheel Self-Balancing Car）。內容涵蓋：

1. **PID 閉迴路控制**：從課堂前期實作（平衡臂、銅塊恆溫系統）延伸至平衡車串級 PID 控制。
2. **電路板設計與加工**：使用 KiCad 繪製走線，透過 2.5D CNC 雕刻單面銅箔基板（CCL）並完成焊接。
3. **姿態偵測與步進驅動**：以 Arduino Leonardo 搭配 MPU6050 讀取傾角，透過硬體 Timer1 / Timer3 中斷驅動兩組 A4988 與步進馬達。
4. **無線遙控網頁介面**：結合 ESP-01 (ESP8266) 建立熱點，實現手機與電腦瀏覽器遠端操控與即時傾角監控。

---

## 硬體架構與分層配置

整體採用分層式設計，將重量較重的電池盒置於底層以降低重心，主控板與感測器置於上層：

<p align="center">
  <img src="image/car_layers.png" alt="平衡車分層配置示意圖" width="600">
</p>

| 零件名稱 | 數量 | 主要功能 |
| :--- | :---: | :--- |
| Arduino Leonardo | 1 | 主控板（內建獨立硬體序列埠，穩定低延遲通訊） |
| GY-521 (MPU6050) | 1 | 六軸陀螺儀與加速度計（偵測車身傾角） |
| A4988 步進馬達驅動模組 | 2 | 驅動左右兩顆步進馬達 |
| 步進馬達（含線材） | 2 | 提供車輪動力 |
| ESP-01 (ESP8266) | 1 | Wi-Fi 無線通訊模組與網頁伺服器 |
| 18650 電池 / 含開關電池盒 | 2 / 1 | 系統外部電源供應 |
| 470µF 電容與自製 PCB | 各 1 | 電源穩壓與模組焊接載體 |

<p align="center">
  <img src="image/car_structure.jpg" alt="平衡車結構視角" width="42%">
  &nbsp;&nbsp;
  <img src="image/car_top.jpg" alt="平衡車上視圖" width="42%">
</p>

---

## 自製電路板與接線圖

<p align="center">
  <img src="image/pcb_front.jpg" alt="焊接成品正面" width="42%">
  &nbsp;&nbsp;
  <img src="image/pcb_back.jpg" alt="焊接成品背面" width="42%">
</p>

<p align="center">
  <img src="image/pinout.png" alt="平衡車完整腳位與接線圖" width="750">
</p>

---

## 網頁遙控介面

連線至平衡車建立的 Wi-Fi 熱點 `BROBOT-Control` 後，即可透過瀏覽器監控即時傾角波形、執行零點校正、調整 5 段速度檔位與平地／坡道模式：

<p align="center">
  <img src="image/web_main.png" alt="主操控畫面" width="260">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="image/web_settings.png" alt="操控與跑道設定畫面" width="260">
</p>

---

## 專案檔案與文件下載

點擊下方連結可直接下載各類原始碼、設計檔與除錯簡報（`.zip` 檔請先解壓縮後使用）：

| 檔案名稱 | 內容說明 |
| :--- | :--- |
| [`Robot67_SpeedTouch150.zip`](Robot67_SpeedTouch150.zip) | 本專題修改版平衡車主程式與遙控介面檔案 |
| [`B-ROBOT-master.zip`](B-ROBOT-master.zip) | B-Robot 原始開源參考專案 |
| [`kicad.zip`](kicad.zip) | KiCad 電路板設計專案檔 |
| [`雕刻dxf檔.zip`](雕刻dxf檔.zip) | 匯入 Easel 進行 CNC 雕刻用的 DXF 檔案 |
| [`USB 轉序列埠的電腦驅動程式安裝檔.zip`](USB%20轉序列埠的電腦驅動程式安裝檔.zip) | USB 轉 TTL / 序列埠驅動程式安裝檔 |
| [`ESP01匯入程式之問題解決方法.pdf`](ESP01匯入程式之問題解決方法.pdf) | ESP-01 程式匯入排錯說明文件（PDF） |
| [`ESP01匯入程式的問題解決方法.pptx`](ESP01匯入程式的問題解決方法.pptx) | ESP-01 程式匯入排錯說明簡報（PPTX） |
