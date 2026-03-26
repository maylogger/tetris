## Context

遊戲的水平移動系統由 `startARR(dir)` / `stopARR()` 管理。上一個修復引入了 `heldDir` 物件來追蹤哪些方向鍵被按住，並在 `keyup` 時若對側鍵仍按住則重新啟動 ARR。問題在於 `startARR` 每次被呼叫都會立刻執行一次 `moveH`（即時移動），而 `keyup` 邏輯沒有判斷對側方向的 ARR 是否已在運行。

## Goals / Non-Goals

**Goals:**

- 確保按下反方向鍵後方塊移動恰好 1 格（不多不少）
- 保留原有修復：放開先按的鍵後，後按的鍵 ARR 繼續不中斷

**Non-Goals:**

- 重構整個輸入系統
- 更改 DAS / ARR 時間常數

## Decisions

### 以 activeARRDir 追蹤目前 ARR 方向

新增 `let activeARRDir = 0` 變數：
- `startARR(dir)` 執行時設 `activeARRDir = dir`
- `stopARR()` 執行時重設 `activeARRDir = 0`
- `keyup` handler：只有當「被釋放的鍵方向 === activeARRDir」時才切換；若 activeARRDir 已是對側方向（表示 keydown 先設好了），則不重複觸發 `startARR`

**為何不用「禁止 keyup 中呼叫 moveH」方案**：若改成 `startARRNoMove(dir)`，邏輯更複雜且難以維護；`activeARRDir` 的檢查更直覺且自文件化。

**替代方案考量**：`Set<key>` 追蹤所有按住的鍵 — 過度設計，本遊戲只需左右兩鍵，物件即可。

## Risks / Trade-offs

- [風險] `activeARRDir` 與實際計時器狀態不同步（例如外部程式碼直接呼叫 `stopARR()` 而不更新變數）→ 所有 `stopARR()` 呼叫都集中在一個函式中，變數在函式內統一重設，風險極低。
