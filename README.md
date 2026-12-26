# 廣東話翻譯器（Web / PWA v2.0 — 支援 Cloudflare Worker 代理）

專為 **GitHub Pages** 同 **iPhone / Android「加入主畫面」** 設計嘅安全離線版網頁 App：

- **零洩漏 API Key**：預設已填好 Cloudflare Worker 代理網址（`https://cantonese-translator-proxy.sakurasiu.workers.dev`），開啟後只需喺「⚙️ 設定」填入你設嘅 `APP_PIN` 即可使用。
- **真正支援離線 PWA**：附帶 `manifest.webmanifest`、`sw.js` 同專用圖示；透過 GitHub Pages（HTTPS）打開一次後，無網絡一樣開到 App、查晒 150 句離線句庫同 300 條本機快取。
- **iPhone Safari 完整相容**：自動適配 iOS `audio/mp4` 錄音格式、安全區域（Safe Area）與全屏獨立 App 模式。

## 放上 GitHub Pages（約 2 分鐘）

1. 在 GitHub 建立一個新 Repository（例如 `cantonese-translator-web`，設為 **Public** 即可免費使用 GitHub Pages；由於 API Key 鎖喺 Cloudflare 雲端，網頁原始碼完全不含任何機密）。
2. 將本 ZIP 解壓後嘅全部 6 個檔案上傳到 Repo 根目錄：
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. 進入 Repo **Settings → Pages** → **Build and deployment / Source** 揀 **Deploy from a branch** → Branch 揀 **`main`**、資料夾揀 **`/ (root)`** → 撳 **Save**。
4. 等 1–2 分鐘，頁面會顯示網址（例如 `https://<你嘅GitHub用戶名>.github.io/cantonese-translator-web/`）。

## iPhone 加入主畫面（當原生 App 用）

1. 用 **Safari** 打開上面條 GitHub Pages 網址。
2. 撳底部中間嘅 **分享掣（方格加向上箭嘴）** → 向下捲揀 **「加入主畫面」** → 撳右上角 **「加入」**。
3. 喺桌面打開新圖示，第一次會彈出「⚙️ 設定」：代理網址已預填好，只需輸入你喺 Cloudflare 設嘅 **存取密碼 PIN**，撳 **「儲存設定」** 即完成！
