# F3F 滑翔機 CG 與壓倉計算器 (PWA)

支援 iPhone (iOS) 與 Android 手機安裝到主畫面的單頁網頁應用程式（PWA），提供多機隊管理、飛場專屬目標 CG 與即時風況（Open-Meteo）、Joiner/Wing 多艙壓倉最佳化與重心移動求解。

## 專案檔案結構

```text
f3f-cg-pwa/
├── index.html          # 主應用程式（含版號顯示與 Service Worker 註冊）
├── manifest.json       # PWA 安裝設定（名稱、圖示、全螢幕模式）
├── sw.js               # Service Worker 離線快取（山坡無網路仍可算 CG）
├── icons/
│   ├── icon-192.png    # Android / iOS 主畫面圖示 (192x192)
│   ├── icon-512.png    # PWA 啟動圖示 (512x512)
│   └── icon.svg        # 向量原始檔
└── README.md           # 部署與版本控制說明
```

## 快速部署到 GitHub Pages（免費 HTTPS）

1. 在 GitHub 建立一個公開 Repository（例如 `f3f-cg-calculator`）。
2. 解壓縮本套件後，進入 `f3f-cg-pwa` 資料夾執行：
   ```bash
   git init
   git add .
   git commit -m "v1.0.0: initial F3F CG PWA release"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/f3f-cg-calculator.git
   git push -u origin main
   ```
3. 到 GitHub Repo 的 **Settings → Pages**：
   - **Source** 選擇 `Deploy from a branch`
   - **Branch** 選擇 `main` 與 `/ (root)`，點擊 **Save**。
4. 等待約 1 分鐘即可透過 `https://<你的帳號>.github.io/f3f-cg-calculator/` 開啟使用。

## 飛友手機安裝方式

- **iPhone (iOS)**：用 Safari 開啟網址 → 點底部「分享」圖示 → 選擇「加入主畫面」。
- **Android**：用 Chrome 開啟網址 → 點右上角選單 → 選擇「安裝應用程式」或「加到主畫面」。

> 首次連網開啟後，Service Worker 會自動快取程式介面；之後在山坡無訊號環境仍可離線計算 CG（僅即時風況需連網）。

## 日常改版與版本控制流程

1. 開發新功能時建議開分支：`git checkout -b feat/new-feature`。
2. 準備發佈新版本時，同步更新兩個版號：
   - `index.html` 中的 `const APP_VERSION = 'v1.1.0';`
   - `sw.js` 中的 `const CACHE_NAME = 'f3f-cg-v1.1.0';`（確保飛友手機自動清掉舊快取）
3. 合併回 `main` 並打上 Git Tag：
   ```bash
   git checkout main
   git merge feat/new-feature
   git tag v1.1.0
   git push origin main --tags
   ```
