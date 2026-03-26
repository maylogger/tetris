## 1. 改變數宣告方式

- [x] 1.1 將 `const DAS_MS`、`const ARR_MS`、`const SOFT_DROP_MS`、`const LOCK_DELAY` 改為 `let`
- [x] 1.2 新增 `let SDF = 15` 變數（Soft Drop Factor 倍率）
- [x] 1.3 新增 `let dcdTimer = null` 計時器變數
- [x] 1.4 確認遊戲邏輯中所有引用上述常數的地方仍正確運作（ARR、DAS 使用變數名稱不變，SOFT_DROP_MS 另需處理 SDF 換算）

## 2. 實作 DCD 邏輯

- [x] 2.1 在 `spawnNewPiece`（或等效的方塊生成函式）中，生成新方塊時若 `DCD > 0` 則清除 `dasTimer` 並啟動 `dcdTimer`，期間禁止 DAS 充電
- [x] 2.2 `dcdTimer` 到期後，若方向鍵仍按住則重新啟動 DAS 充電流程
- [x] 2.3 確認 DCD = 0 時行為與原先相同

## 3. 實作 SDF 換算

- [x] 3.1 新增輔助函式 `getSoftDropInterval()`：回傳 `Math.max(1, Math.round(dropInterval / SDF))`（`dropInterval` 為當前重力下落間隔）
- [x] 3.2 將軟降計時器（`softTimer`）的間隔改為使用 `getSoftDropInterval()` 的回傳值

## 4. 新增設定面板 HTML 與樣式

- [x] 4.1 在右側面板底部新增 `<details>` 元素作為設定面板，標題顯示「⚙ 設定」
- [x] 4.2 面板內新增四個 `<input type="number">` 欄位，分別對應 ARR（min=0, max=500）、DAS（min=0, max=500）、DCD（min=0, max=500）、SDF（min=1, max=40）
- [x] 4.3 每個欄位加上 `<label>` 標籤顯示參數名稱及單位（ARR/DAS/DCD: ms；SDF: ×）
- [x] 4.4 套用與現有面板一致的樣式（`.panel-box`）

## 5. 實作設定面板 JS 邏輯

- [x] 5.1 新增 `loadSettings()` 函式：從 `localStorage.tetrisSettings` 讀取 JSON，更新 `DAS_MS`、`ARR_MS`、`SDF`、`LOCK_DELAY` 及面板輸入框值；失敗時靜默使用預設值
- [x] 5.2 新增 `saveSettings()` 函式：讀取四個輸入框值（clamp 至 min/max），更新對應變數，並寫入 `localStorage.tetrisSettings`；失敗時靜默略過
- [x] 5.3 為四個輸入框綁定 `change` 事件，呼叫 `saveSettings()`
- [x] 5.4 頁面載入時呼叫 `loadSettings()`
