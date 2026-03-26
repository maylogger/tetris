## 1. 建立 CSS 自訂屬性主題系統

- [x] 1.1 在 `<style>` 最頂部新增 `:root` 區塊，宣告 7 個 dark 主題預設變數（`--bg`、`--panel-bg`、`--border`、`--canvas-bg`、`--text-muted`、`--text`、`--btn-bg`）
- [x] 1.2 新增 `:root[data-theme="light"]` 區塊，覆寫對應的 light 主題色彩值
- [x] 1.3 將 `body` 的 `background` 與 `color` 改為引用 `var(--bg)` 與 `var(--text)`
- [x] 1.4 將 `canvas` 的 `border` 與 `background` 改為引用 `var(--border)` 與 `var(--canvas-bg)`
- [x] 1.5 將 `.panel-box` 的 `background` 與 `border` 改為引用 `var(--panel-bg)` 與 `var(--border)`
- [x] 1.6 將 `.panel-box h3`、`#controls`、`#settings-panel summary`、`.settings-grid label` 的 `color` 改為引用 `var(--text-muted)`
- [x] 1.7 將 `.value`、`#controls span`、`#message`、`button` 的色彩改為引用對應變數（`--text` 或 `--btn-bg`）
- [x] 1.8 將 `.settings-grid input[type="number"]` 的 `background`、`border`、`color` 改為引用變數

## 2. 新增主題切換按鈕 HTML

- [x] 2.1 在右側面板「音效」按鈕之前，新增一個 `panel-box` 包含 `<button id="theme-btn">` 顯示圖示

## 3. 新增主題切換 JS 邏輯

- [x] 3.1 新增 `applyTheme(theme)` 函式：設定 `document.documentElement.dataset.theme`，並更新 `#theme-btn` 按鈕文字（dark → `🌙 深色`，light → `☀ 淺色`）
- [x] 3.2 新增 `toggleTheme()` 函式：讀取當前主題、切換、呼叫 `applyTheme()`、寫入 `localStorage.tetrisTheme`（`try/catch` 保護）
- [x] 3.3 在 `loadSettings()` 或頁面載入段落中，從 `localStorage.tetrisTheme` 讀取主題並呼叫 `applyTheme()`（失敗時預設 dark）
- [x] 3.4 為 `#theme-btn` 綁定 `onclick` 呼叫 `toggleTheme()`
