# theme-toggle Specification

## Purpose

TBD - created by syncing change 'add-theme-toggle'. Update Purpose after archive.

## Requirements

### Requirement: 玩家可切換 dark / light 主題

遊戲 SHALL 提供切換按鈕，讓玩家在 dark（深色）與 light（淺色）主題間切換。按鈕 SHALL 顯示與當前主題對應的圖示（dark 顯示 🌙，light 顯示 ☀）。切換後 SHALL 即時更新全頁色彩。

#### Scenario: 從 dark 切換至 light

- **WHEN** 玩家在 dark 模式下點擊主題切換按鈕（🌙）
- **THEN** 頁面切換為 light 主題，按鈕圖示變為 ☀

#### Scenario: 從 light 切換至 dark

- **WHEN** 玩家在 light 模式下點擊主題切換按鈕（☀）
- **THEN** 頁面切換為 dark 主題，按鈕圖示變為 🌙

---

### Requirement: 主題偏好持久化

遊戲 SHALL 將玩家選擇的主題儲存至 `localStorage.tetrisTheme`（值為 `"dark"` 或 `"light"`）。頁面重新載入時 SHALL 自動套用上次選擇的主題。

#### Scenario: 重新載入後主題保留

- **WHEN** 玩家切換至 light 主題後重新整理頁面
- **THEN** 頁面以 light 主題顯示，按鈕圖示為 ☀

#### Scenario: 無儲存記錄時使用 dark 預設

- **WHEN** localStorage 中無 `tetrisTheme` 記錄（首次開啟）
- **THEN** 頁面以 dark 主題顯示

#### Scenario: localStorage 不可用

- **WHEN** localStorage 讀寫丟出例外（如隱私模式）
- **THEN** 遊戲以 dark 預設主題啟動，不拋出未處理的錯誤
