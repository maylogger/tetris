## Context

`index.html` 是單檔 Tetris 遊戲，所有計時常數（`DAS_MS`、`ARR_MS`、`SOFT_DROP_MS`、`LOCK_DELAY`）目前以 `const` 宣告於 script 頂部，無法在執行時期更改。玩家無法依個人習慣調整操作感。

本次新增設定面板，讓玩家可透過數字輸入框調整以下四個參數：
- **ARR**（Auto Repeat Rate）：方向鍵按住後的重複移動間隔 ms
- **DAS**（Delayed Auto Shift）：方向鍵觸發連續移動前的初始延遲 ms
- **DCD**（DAS Cut Delay）：新方塊生成後，DAS 充電暫停的時間 ms（防止跨方塊 DAS 攜帶）
- **SDF**（Soft Drop Factor）：軟降速度倍率（正常落下間隔 ÷ SDF）

## Goals / Non-Goals

**Goals:**
- 提供設定面板 UI，可調整 ARR、DAS、DCD、SDF
- 設定值持久化至 `localStorage`，重新整理後保留
- 新方塊生成時套用 DCD 邏輯（在 DCD 期間內暫停 DAS 充電）
- SDF 由目前固定 ms 改為倍率，SDF 愈大軟降愈快

**Non-Goals:**
- 不增加新鍵盤按鍵或操作方式
- 不提供預設設定檔（Preset）切換
- 不修改計分、等級、消行等遊戲核心邏輯

## Decisions

### 決策 1：使用 `let` 可變變數取代 `const` 計時常數

將 `DAS_MS`、`ARR_MS`、`SOFT_DROP_MS`、`LOCK_DELAY` 改為 `let`，設定面板儲存時直接更新這些變數，遊戲邏輯無需其他改動。

**替代方案**：使用 `gameConfig` 物件統一管理 → 需全域搜尋替換引用，風險較高。直接改 `let` 最小侵入。

### 決策 2：SDF 以倍率儲存，換算為 ms 使用

儲存 SDF 倍率（預設 15），實際 `SOFT_DROP_MS = Math.round(gravityInterval / SDF)`。Jstris 等標準遊戲均用倍率，方便玩家理解。

### 決策 3：設定面板放置於右側面板底部，可收折

以 `<details>` HTML 元素實現收折，不影響現有佈局，無需 JS 狀態管理。

### 決策 4：DCD 在 `spawnNewPiece` 時啟動計時器

新方塊生成後啟動 `dcdTimer`，期間 `dasTimer` 不啟動。DCD = 0 時行為與現在相同。

## Risks / Trade-offs

- **SDF 換算精度**：`gravityInterval / SDF` 若 SDF 過大（如 40）可能得出 0ms，需 clamp 為最小 1ms。→ 在 setter 函式中加入 `Math.max(1, ...)` 保護
- **設定值驗證**：玩家輸入非數字或極端值（如 ARR=0）可能導致無限迴圈。→ 每個欄位加 `min`/`max` HTML 屬性限制輸入範圍
- **localStorage 失效**：隱私模式下 `localStorage` 可能無法使用。→ `try/catch` 包覆讀寫，失敗時靜默使用預設值

## Open Questions

- 無
