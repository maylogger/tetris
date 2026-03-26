## Context

目前遊戲（`index.html`）是一個自包含的單頁應用，使用 Canvas 2D 渲染，無任何外部依賴。所有邏輯皆在單一 `<script>` 標籤內。遊戲事件點有：旋轉（`tryRotate`）、Hard Drop（`hardDrop`）、消行（`clearLines`）、遊戲結束（`place` 內）。

## Goals / Non-Goals

**Goals:**

- 使用 Web Audio API 合成音效，無需外部音檔
- 為旋轉、Hard Drop、消行（含 Tetris 四消）、遊戲結束等事件加上音效
- 提供靜音切換按鈕，玩家可隨時關閉音效
- AudioContext 在第一次使用者手勢後初始化（符合瀏覽器安全限制）

**Non-Goals:**

- 背景音樂
- 音量控制滑桿
- 移動（左右）音效（避免連按時過於吵雜）
- 外部音檔或音效庫

## Decisions

### 以 Web Audio API 合成音效，不用外部檔案

使用 `OscillatorNode` 與 `GainNode` 即時合成音效。
**理由**：單一 HTML 檔案架構，不引入外部依賴；合成音效輕量且可精確控制音高與時長。

**替代方案**：使用 `<audio>` 標籤 + mp3/wav 檔案 → 需要額外資源，破壞自包含特性。

### 封裝為 SoundEngine 物件

建立 `const SoundEngine = { ... }` 物件，提供以下方法：

- `init()` — 初始化 AudioContext（需在使用者手勢後呼叫）
- `playRotate()` — 旋轉音（短促頻率掃描）
- `playDrop()` — Hard Drop 音（低頻撞擊）
- `playClear(n)` — 消行音（n=1~3：上升音階；n=4：四消慶祝序列）
- `playGameOver()` — 遊戲結束音（下行序列）
- `toggleMute()` — 切換靜音狀態，回傳新狀態

`init()` 由第一次 `startGame()` 呼叫觸發（startGame 本身由按鈕點擊觸發，符合使用者手勢條件）。

**理由**：集中管理，易於測試與擴充；靜音狀態只需在 SoundEngine 內部維護一個 `muted` 旗標。

### 靜音按鈕放在右側面板

在右側面板最下方（「開始 / 重置」按鈕之前）加入靜音切換按鈕，顯示「🔊 音效」或「🔇 靜音」。

**理由**：右側面板已有按鈕樣式，視覺一致；不佔用鍵盤快捷鍵。

## Risks / Trade-offs

- [風險] 瀏覽器可能在非使用者手勢情境下阻止 AudioContext → 緩解：AudioContext 僅在 `startGame()`（按鈕觸發）時初始化，之後的所有播放都在同一 context 中執行。
- [取捨] 合成音效風格較電子感，非真實錄音 → 但符合俄羅斯方塊復古風格。

## Migration Plan

所有變更集中在 `index.html` 的 `<script>` 區塊與 HTML 結構，無資料遷移需求，可直接替換。
