# 待辦清單 Web App

這是在 GitHub Copilot 實戰工作坊中完成的待辦清單 Web App。專案從基本的待辦管理開始，逐步加入主題切換、清單篩選與批次清理功能，並以瀏覽器原生技術維持簡單、可離線使用的體驗。

## 線上展示

GitHub Pages 展示頁：`https://godbow.github.io/20261205-bootcamp-agent-mode-mcp/`

> 此網址為佔位內容；部署至 GitHub Pages 後，請替換為實際網址。

## 功能

- 新增待辦事項，並略過空白內容。
- 勾選待辦為已完成，並以刪除線及淡化樣式呈現。
- 刪除單筆待辦事項。
- 顯示未完成項目數量。
- 清單或篩選結果為空時，顯示相應提示。
- 將待辦資料保存在 `localStorage`，重新整理後仍可讀取。
- 手動切換深色與淺色模式，並記住使用者偏好；首次使用時跟隨作業系統色彩設定。
- 依全部、未完成或已完成篩選待辦，且未完成數量維持統計整份清單。
- 一次清除所有已完成項目；操作前顯示確認對話框，沒有已完成項目時按鈕停用。
- 版面支援手機螢幕，並可直接以瀏覽器開啟，不需外部 CDN。

## 技術

- 使用純 HTML、CSS 與原生 JavaScript，沒有使用框架或套件。
- 以 CSS 自訂屬性集中管理顏色，並使用媒體查詢支援系統深色偏好。
- 使用瀏覽器 `localStorage` 保存待辦資料與手動主題偏好。
- 透過原生 DOM API 建立清單內容。

## 開發方式

- 在 GitHub Copilot 實戰工作坊中使用 Copilot Agent Mode，依需求逐步建立與擴充 App。
- 透過 MCP 設定 Microsoft Learn 文件服務，查閱官方文件；也設定 GitHub MCP Server，讀取 GitHub issue 等專案資訊。
- 在 `.github/prompts/` 建立 Issue 修復流程 prompt，規範先讀取 issue、提出計畫並等待確認，再修改、驗證、推送分支及建立 PR。

## 我學到什麼

- 將功能需求拆成小步驟，並在每次修改後確認預期行為。
- 使用 `localStorage` 保存前端資料，並在資料變更時同步更新畫面。
- 透過 CSS 變數與 `prefers-color-scheme` 支援深淺色主題。
- 善用篩選狀態、空清單提示與確認對話框，讓互動結果對使用者更清楚。
- 將 Copilot Agent Mode、MCP 與可重複使用的 prompt 流程結合到 issue 處理工作中。
