# Final Project 影像處理小程式

在瀏覽器中執行的影像處理小工具：上傳圖片，調整參數，即時對照處理前後與直方圖，並可下載結果。

## ▶ 執行 URL
**https://〔你的帳號〕.github.io/〔repo 名稱〕/**　（點開即可操作，免安裝）

![主畫面](docs/screenshot.png)

## 功能清單
- **色彩調整**：亮度、對比、飽和度、色相、Gamma（即時預覽）
- **點運算**：灰階、負片、懷舊、直方圖等化、固定門檻 / Otsu / 自適應二值化、色調分離
- **空間濾波**：高斯模糊、平均模糊、中值濾波、USM 銳化、浮雕
- **邊緣偵測**：Sobel、Prewitt、Laplacian
- **幾何與特效**：翻轉、旋轉 90°、馬賽克、暈影
- 處理前後對照、R/G/B/亮度直方圖、像素值檢視、處理紀錄、復原 (Ctrl+Z)、下載 PNG
- 內建 2 張範例圖；上傳非圖片檔會顯示提示

## 操作方式
1. 開啟網址（自動載入範例圖 1），或按「範例圖 2」、「開啟圖片…」、拖曳檔案載入圖片
2. 拖動左側滑桿（色彩調整會即時預覽，按「套用調整」寫入）
3. 設定功能旁的參數，再按功能按鈕；可連續疊加
4. 左圖為原圖、右圖為結果（按住結果圖可暫看原圖）
5. 「復原」或 Ctrl+Z，點右側紀錄可回到任一步；按「下載 PNG」輸出

## 使用技術
HTML5 Canvas + 原生 JavaScript（單一檔案 `index.html`，無外部套件、無後端）。
所有影像演算法直接對 `ImageData` 像素陣列自行實作：LUT 與矩陣色彩調整、直方圖等化、Otsu / 自適應二值化、2D 卷積、可分離高斯模糊、USM、中值濾波、Sobel / Prewitt / Laplacian。部署於 GitHub Pages。

## 執行結果（範例圖 2：低對比＋陰影文件）
![結果](docs/result2.png)

## 參考資料
- Gonzalez & Woods, *Digital Image Processing*
- N. Otsu, "A Threshold Selection Method from Gray-Level Histograms", IEEE Trans. SMC, 1979
- MDN: ImageData、Canvas API；GitHub Pages 官方文件
- 範例圖皆由程式繪製，無外部圖片
