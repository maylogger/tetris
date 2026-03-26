## Why

遊戲目前僅有深色主題，對於在明亮環境下遊玩或偏好淺色介面的玩家體驗不佳；加入 light / dark 切換並記憶偏好，可提升個人化程度。

## What Changes

- 新增主題切換按鈕（☀ / 🌙）於右側面板
- 以 CSS 自訂屬性（`--bg`、`--panel`、`--border`、`--text` 等）重構所有色彩宣告
- `<html>` 元素加上 `data-theme="dark"` / `"light"` 屬性切換主題
- 主題偏好儲存於 `localStorage.tetrisTheme`，頁面載入時自動套用

## Capabilities

### New Capabilities

- `theme-toggle`：提供 dark / light 主題切換按鈕與 CSS 變數主題系統，並持久化偏好

### Modified Capabilities

（無）

## Impact

- `index.html`：CSS 色彩改用自訂屬性、新增 `:root[data-theme]` 主題變數區塊、新增切換按鈕 HTML、新增 JS 主題邏輯與 localStorage 讀寫
- 無外部依賴
