## Context

`index.html` 所有色彩以字面值硬碼於 CSS（如 `background: #1a1a2e`）。目前無任何主題機制，切換主題需逐一替換色彩值，維護困難。單一 HTML 檔案，無構建工具。

現有 dark 配色：
- 頁面背景 `#1a1a2e`、面板 `#16213e`、邊框 `#4a4a8a`
- 標題文字 `#8888cc`、值文字 `#fff`、Canvas 背景 `#0d0d1a`
- 按鈕 `#4a4a8a`、輸入框背景 `#0d0d1a`

## Goals / Non-Goals

**Goals:**
- 以 CSS 自訂屬性重構色彩，兩套主題僅需切換 `data-theme` 屬性
- 切換按鈕顯示當前主題圖示（dark：`🌙`；light：`☀`）
- 偏好持久化至 `localStorage.tetrisTheme`
- 預設主題為 dark（與現狀一致）

**Non-Goals:**
- 不跟隨 `prefers-color-scheme` 媒體查詢（避免與玩家明確偏好衝突）
- 不提供超過兩套主題
- 不修改方塊本體色彩（方塊顏色屬遊戲元素，不隨主題改變）

## Decisions

### 決策 1：使用 CSS 自訂屬性 + `[data-theme]` 選擇器

在 `:root` 定義變數預設值（dark），再以 `:root[data-theme="light"]` 覆寫 light 值。JS 只需切換 `document.documentElement.dataset.theme`。

**替代方案**：切換 `<link>` 樣式表 → 需額外檔案，不適合單 HTML 架構。

### 決策 2：定義最小變數集

僅定義目前有需要主題化的 7 個變數：
| 變數 | Dark | Light |
|---|---|---|
| `--bg` | `#1a1a2e` | `#f0f0f8` |
| `--panel-bg` | `#16213e` | `#e4e4f0` |
| `--border` | `#4a4a8a` | `#9999cc` |
| `--canvas-bg` | `#0d0d1a` | `#ffffff` |
| `--text-muted` | `#8888cc` | `#5555aa` |
| `--text` | `#eee` | `#222` |
| `--btn-bg` | `#4a4a8a` | `#7777bb` |

### 決策 3：切換按鈕放於右側面板，獨立 `panel-box`

位置一致、不影響現有佈局。按鈕文字即為圖示，無需額外 CSS 圖示庫。

## Risks / Trade-offs

- **CSS 變數替換漏網**：若某處色彩未替換為變數，切換主題時該色彩不會改變。→ 逐一比對 CSS 色彩值並替換。
- **Canvas 背景**：Canvas 以 CSS background 設定，替換後 light 模式應呈白底，與方塊對比仍清晰。→ 已納入變數。
- **localStorage 失效**：隱私模式下靜默使用預設 dark。
