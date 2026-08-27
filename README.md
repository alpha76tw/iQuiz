# 資安知識鏈快篩｜安裝成手機 App 說明

這個資料夾是一個 **PWA（Progressive Web App）**：一組網頁檔案，
放到任何一個支援 HTTPS 的網頁空間上之後，手機瀏覽器就能把它「加到主畫面」，
變成一個有獨立圖示、可離線開啟、看起來像原生 App 的測驗小工具。

它**不是** .apk 或 .ipa 檔，不需要（也無法）直接安裝在手機系統裡；
必須先「上架」到一個網址，再從手機瀏覽器安裝到主畫面。

## 檔案說明

| 檔案 | 用途 |
|---|---|
| `index.html` | 測驗主頁面 |
| `manifest.json` | App 名稱、圖示、啟動模式設定 |
| `sw.js` | Service Worker，提供離線快取 |
| `icon-192.png` / `icon-512.png` | App 圖示 |
| `apple-touch-icon.png` | iOS 主畫面圖示 |
| `favicon.png` | 瀏覽器分頁圖示 |

## 最簡單的上架方式（約 2 分鐘，完全免費）

### 方法一：Netlify Drop（不需帳號、最快）
1. 打開 https://app.netlify.com/drop
2. 把這個資料夾**整個拖進網頁**（拖曳資料夾本身，不是只拖 index.html）
3. 幾秒後會拿到一個 `https://xxxx.netlify.app` 的網址
4. 用手機瀏覽器打開這個網址

### 方法二：GitHub Pages（適合想長期維護的人）
1. 在 GitHub 建立一個新 repository，把這些檔案全部上傳
2. 到 repository 的 Settings → Pages，Source 選擇你上傳的分支（通常是 `main`）、資料夾選 `/ (root)`
3. 存檔後幾分鐘會產生 `https://<你的帳號>.github.io/<repo名稱>/` 網址

### 方法三：Vercel
1. 到 https://vercel.com/new，選擇「上傳資料夾」或串接 GitHub repository
2. 部署完成後會拿到一個網址

## 安裝到手機主畫面

**Android（Chrome）**
1. 用 Chrome 打開部署好的網址
2. 畫面上方會自動跳出「安裝」提示橫幅，點「安裝」即可
3. 若沒跳出，可點右上角「⋮」選單 →「安裝應用程式」

**iPhone（Safari）**
iOS 不支援自動安裝提示，需手動加入：
1. 用 **Safari**（一定要用 Safari，其他瀏覽器不支援）打開網址
2. 點下方分享圖示（方框加箭頭）
3. 選「加入主畫面」

安裝後，主畫面會出現獨立的測驗圖示，點開後沒有網址列，且離線也能開啟（題庫已內建於程式中，不需要每次連網）。

## 之後想更新題庫怎麼辦？

直接編輯 `index.html` 裡的 `QUESTION_POOL` 陣列（搜尋 `const QUESTION_POOL`），
新增或修改題目物件後，重新部署（Netlify Drop 只要重新拖曳一次資料夾即可覆蓋更新）。
