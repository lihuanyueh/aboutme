# aboutme 網站維護說明

Leo 的個人網站與 AI 協作案例集。網址：https://lihuanyueh.github.io/aboutme/
repo：lihuanyueh/aboutme（GitHub Pages，main 分支）

## 網站結構

- `index.html`：個人首頁
- `cases/index.html`：案例集索引頁（列表頁，每個案例一張 entry-card）
- `cases/case-XX.html`：單篇案例頁，編號接續現有最大號
- `assets/images/`：圖片放真實檔案，用相對路徑引用，不用 base64
- 頁面之間一律用相對路徑互連

## 設計系統（不要自行改動，除非 Leo 明確要求）

- 配色：固定淺色系，不跟隨深色模式
  - 背景 `#faf3e3`、卡片 `#fffcf3`、浮起卡片 `#ffffff`
  - 文字 `#2b2117`、次要 `#71624c`、淡字 `#a3937a`
  - 線條 `#e8d9b8`、淡線 `#f1e6cc`
  - 強調色 `#b8791f`、強調深字 `#7a4e13`、強調淡底 `#f4e2b3`
- 字體：標題 Fraunces、內文 Work Sans、標籤與 meta 用 JetBrains Mono
- 元件：條列式內容、編號的關鍵決策點卡片、tooltip 技術標籤、`.compare-box` 前後對照、`.screenshot-grid` 截圖卡片、沒有網址的成果用浮動視窗
- 新頁面一律從現有案例頁複製當起點，只換文字和連結
- 設計改版（例如調整首頁版面）：先做一頁預覽給 Leo 看，確認後再套用到全站，並在下方「改版紀錄」記一筆

## 工作分工

- 案例內容：在 claude.ai 一般對話用 project-case-study 寫（那裡才能翻舊對話和讀 Notion 案例庫）
- 發布與網站修改：在這個資料夾用 Claude Code 做，流程照 github-pages-deploy 技能
- 案例索引：Notion「案例庫」。發布後把狀態改為「已發布」，填上網址和日期

## 每次修改的安全規則

- 動手前先 `git pull`，確認是最新版
- 改列表型頁面（`cases/index.html`、首頁連結區）前後都要檢查：`entry-card` 數量要等於案例篇數
- 不要把單篇案例存成 `index.html`（曾經發生過把列表頁蓋掉的事故）
- commit 訊息用中文寫清楚改了什麼
- 不要把 token 或任何金鑰寫進檔案或 `.git/config`

## 備份

- 自動：`.github/workflows/monthly-backup.yml` 每月 29 日凌晨把網站檔案和完整 git 歷史打包成 GitHub Release，保留最近 12 份
- 手動：到 GitHub 的 Actions 頁面，選 Monthly backup，按 Run workflow，可以立即備份（大改版前建議先做一次）
- 還原：下載 Release 裡的 `history-日期.bundle`，執行 `git clone history-日期.bundle aboutme-restore`
- 注意：repo 超過 60 天沒有任何 commit，GitHub 會自動停用排程。收到停用通知時，到 Actions 頁面重新啟用即可

## 每季維護清單（季末人生遊戲改版時一起做）

- [ ] 首頁「最後更新」日期、數字是否還正確
- [ ] 案例集索引頁的篇數和卡片是否一致
- [ ] 所有連結能正常開啟
- [ ] 最近一次自動備份是否成功（Releases 頁面有本月的 backup）
- [ ] 「即將推出」的項目是否該上線或拿掉

## 改版紀錄

| 日期 | 內容 |
| --- | --- |
| 2026-12-18 | 加入 CLAUDE.md 與每月自動備份 |
| 2026-12-18 | 4 篇案例依新版 project-case-study 改寫（導言、3 個重點、觀點句小標、1,200 字內），case-03、04 改用統一版型 |
| 2026-12-18 | 新增案例 05、06、07（總覽＋07-1～07-4）、08；圖表以 SVG 放在 assets/images |
