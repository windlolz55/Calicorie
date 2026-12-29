---
name: calicorie-dev
description: Calicorie 靜態 PWA 的本地預覽、語法檢查、版本號更新與 Google Cloud Run 部署流程指南。修改程式碼、驗證 UI 或發布更新時請先參考此技能。
---
# Calicorie 開發、驗證與部署流程

`Calicorie` 為純前端靜態 Progressive Web App（HTML / CSS / Vanilla JS + Firebase Compat CDN），搭配零依賴的 `server.js` 託管於 Google Cloud Run。

## 1. 本地開發預覽伺服器

背景終端機會透過 `.agents/environment.json` 自動啟動 `node server.js`（預設連接埠 `8080`），若需手動啟動或測試：

```bash
node server.js
```

健康檢查指令：

```bash
for path in "" "index.html" "manifest.json" "sw.js" "app.js" "style.css"; do
  curl -fsS -o /dev/null "http://127.0.0.1:8080/$path"
done
```

若涉及 UI 介面修改與視覺驗證，可搭配 `web-app-development` 技能及瀏覽器預覽檢查。

## 2. 語法與設定驗證

每次修改完 JS、`manifest.json` 或 `package.json` 後，請執行以下驗證確保無語法錯誤（避免 Safari PWA 加入主畫面發生腳本解析失敗）：

```bash
for f in *.js; do node --check "$f"; done
jq empty manifest.json package.json
```

## 3. PWA 版本號與重要架構規範

每次修改應用程式程式碼（`index.html`、`style.css`、`*.js`、圖示資源等）後，**必須**遵循根目錄 `GEMINI.md` 規範：

1. 同步更新 `index.html` 內的顯示版本號（例如 `v3.xxx`）與所有靜態資源的 `?v=3.xxx` query parameter（必要時同步檢查 `manifest.json` 圖示版本參數）。
2. 同步更新 `sw.js` 頂部的 `CACHE_NAME`（例如 `'calicorie-v3.xxx'`）。
3. 可使用 `rg -n '\?v=|calicorie-v|v3\.' index.html sw.js manifest.json` 快速確認所有版本字串一致。
4. 嚴格保留 `GEMINI.md` 所列之架構設計（如 `getTodayDateStr()`、`isWorkoutCompleted(ex)`、`calcBMR()` / `calcTDEE()`、`renderWorkout()` HTML helper、`visibilitychange` 訂閱方式，且不可加回 `window.onerror` alert）。

## 4. GitHub 存檔與 Google Cloud Run 更新發布

- **Google Cloud 專案**：記錄於 `.firebaserc`（Starter Tier 專案 `quirky-bliss-c61wv`，區域 `asia-south1`，服務名稱 `calicorie`，公開自訂網址 `https://calicorie.cloud.run`）。
- **發布提醒**：在遠端對話環境完成修改後，除了依 Google Cloud `cloud-run-deploy` 技能重新部署至 `calicorie` 服務外，請務必提醒或協助使用者將變更提交並推送回 GitHub `main`，確保未來開啟新對話時能取得最新程式碼。
