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

## 三題庫切換（iPAS 資安 ／ ISC2 CC ／ iPAS AI規劃師）

畫面上方的題庫切換頁籤現在有三個：

- **iPAS 資安中級** — `questions.json`，資訊安全工程師中級歷屆公告試題，知識節點沿用 CIA → Risk → IAM → Control → Defense → Monitoring → Response
- **ISC2 CC 入門** — `questions-isc2-cc.json`，依 ISC2 官方公開的 CC Exam Outline 自行撰寫的**原創練習題**（非真實考題，詳見上方說明）
- **AI應用規劃師初級** — `questions-aiap.json`，題目與正解取自 **iPAS AI應用規劃師（初級）114年第四梯次官方公告試題全題庫**（第一科：人工智慧基礎概論50題＋第二科：生成式AI應用與規劃50題，共100題，題數與官方公告一致），每次測驗隨機抽出18題並打亂順序。知識節點為 AI治理／資料處理／機器學習／深度學習／生成式AI／Agent與工具／導入風險

**注意 iPAS AI應用規劃師題庫的性質：** 這組題目是真實的官方歷屆試題（跟 iPAS 資安題庫一樣，是政府公開發布的考試內容），不是像 ISC2 CC 那樣的自製練習題。只有「知識點」與「陷阱說明」是額外撰寫的解析，官方原始公告只有題目與答案代號。

## 雙題庫切換（iPAS ／ ISC2 CC）

畫面上方新增了題庫切換頁籤：

- **iPAS 資安中級** — `questions.json`，官方歷屆公告試題，知識節點沿用 CIA → Risk → IAM → Control → Defense → Monitoring → Response
- **ISC2 CC 入門** — `questions-isc2-cc.json`，依 ISC2 官方公開的 *Certified in Cybersecurity (CC) Exam Outline*（isc2.org）五大領域自行撰寫的**原創練習題**（D1安全原則／D2 BC-DR-IR／D3存取控制／D4網路安全／D5資安維運）

**重要：ISC2 CC 這組題目不是真實考題。** ISC2 官方基於保密協議，不會公開任何真實試題或題庫，網路上聲稱「ISC2官方題庫」的網站多為第三方付費練習題或違規外流內容，本專案不採用那些來源。這 12 題是我依 ISC2 公開的考試大綱主題自行編寫，用途是讓你熟悉大綱涵蓋的概念與出題邏輯，正式應考仍請以 ISC2 官方讀物（Official Study Guide／Official Practice Tests）與 isc2.org 公告的考試大綱為準。

## 題庫更新機制（questions.json）

題庫已經從 `index.html` 抽出成獨立的 **`questions.json`**。App 每次開啟、以及每次按「重新測驗」時，
都會用 `fetch('./questions.json')` 重新讀取一次這個檔案——所以只要換掉 `questions.json`，
不需要碰 `index.html`，也不需要重新部署整個網站。

### 為什麼不能直接連 iPAS 或 ISC2 官網即時抓題？
- **iPAS**（ipas.org.tw）的 robots.txt 禁止自動化存取，且歷屆試題是不定期公告的 PDF，沒有開放 API，
  瀏覽器端 JS 也無法跨網域讀取（該站未開放 CORS）。
- **ISC2** 是完全不同的國際證照機構（CISSP／SSCP 等），跟台灣 iPAS 資安工程師證照無關；
  且 ISC2 正式考題受保密協議約束，官方不會公開真實題庫。
- 這是純前端靜態網站（GitHub Pages），沒有後端伺服器可以代為繞過跨網域限制。

所以實務上可行的做法，是把「連到官方網站抓題」簡化成「連到你自己 GitHub Pages 上的 `questions.json`」。
以後有新公告的官方歷屆試題，把新題目整理好的 `questions.json` 拿去替換舊檔即可。

### 在 GitHub 上更新 questions.json（不用重新部署）
1. 到 repo 頁面，點開 `questions.json`
2. 點右上角鉛筆圖示（Edit this file）
3. 貼上新的內容 → 下方 **Commit changes**
4. 存檔後幾秒到 1 分鐘內，GitHub Pages 網站就會是最新內容（App 內建的 Service Worker 會在背景自動抓新版本並快取，下次開啟或重新整理即可看到更新）

### questions.json 格式
```json
{
  "version": 1,
  "updated": "2026-08-27",
  "questions": [
    {
      "stage": "Risk",
      "source": "111年 資訊安全防護實務・單選",
      "type": "single",
      "q": "題目文字...",
      "options": ["選項1","選項2","選項3","選項4"],
      "correct": [2],
      "knowledge": "知識點說明...",
      "trap": "陷阱與易錯原因說明..."
    }
  ]
}
```
- `stage` 需為 `CIA / Risk / IAM / Control / Defense / Monitoring / Response` 其中之一（對應知識鏈節點）
- `type` 為 `single`（單選）或 `multi`（複選）
- `correct` 是選項的索引陣列（從 0 開始），單選只放一個數字

之後若要新增題目，把新的官方試題整理成這個格式貼給我，我可以直接幫你產出更新後的 `questions.json`。

## 之後想更新題庫怎麼辦？（舊版說明，已由上方 questions.json 機制取代）

直接編輯 `index.html` 裡的 `QUESTION_POOL` 陣列（搜尋 `const QUESTION_POOL`），
新增或修改題目物件後，重新部署（Netlify Drop 只要重新拖曳一次資料夾即可覆蓋更新）。
