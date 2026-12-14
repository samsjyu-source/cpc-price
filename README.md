# CPC合約試算（Ethylene）

本專案將 `cpc breakdown.jpg` 與 `cpc forecast.jpg` 兩張圖檔轉換為適合手機閱讀的靜態網頁 `index.html`，底頁會自動加註上傳日期，可部署至 GitHub Pages 並定期更新。

## 檔案說明

- `index.html`：響應式手機版靜態網頁（支援分頁切換、寬表原尺寸橫向滑動、點擊全螢幕放大檢視、自動偵測圖檔上傳日期與快取更新）
- `cpc breakdown.jpg`：中油乙烯合約／分項試算圖表
- `cpc forecast.jpg`：中油乙烯合約價格預測矩陣圖表

## 首次建立 GitHub Pages 步驟

1. 在 GitHub 建立一個新的 Repository（例如 `cpc-price`），權限設為 **Public**。
2. 點選 Repository 頁面上的 **Add file** → **Upload files**，將本資料夾中的所有檔案（`index.html`、`cpc breakdown.jpg`、`cpc forecast.jpg`、`README.md`）一併拖曳上傳，並點選 **Commit changes**。
3. 進入該 Repository 上方的 **Settings** → 左側選單 **Pages**。
4. 在 **Build and deployment** 區段：
   - **Source** 選擇 `Deploy from a branch`
   - **Branch** 選擇 `main`（資料夾選 `/ (root)`），點選 **Save**。
5. 等待約 1～2 分鐘，頁面會顯示專屬網址（例如 `https://<你的帳號>.github.io/cpc-price/`），即可用手機開啟閱讀或加入手機桌面捷徑。

## 日後定期更新步驟

日後只需將最新的 `cpc breakdown.jpg` 與 `cpc forecast.jpg`（**檔名需維持完全相同**）透過 GitHub 網頁的 **Add file** → **Upload files** 覆蓋上傳並 Commit，GitHub Pages 會自動重新部署網頁，網頁底部的上傳日期也會自動更新。
