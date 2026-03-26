## 1. 新增 activeARRDir 追蹤目前 ARR 方向

- [x] 1.1 在 `index.html` 狀態變數區新增 `let activeARRDir = 0;`
- [x] 1.2 在 `startARR(dir)` 中設定 `activeARRDir = dir`（實作「以 activeARRDir 追蹤目前 ARR 方向」設計決策）
- [x] 1.3 在 `stopARR()` 中重設 `activeARRDir = 0`
- [x] 1.4 在 `startGame()` 中重設 `activeARRDir = 0`

## 2. 修正 keyup handler 防止 Single-cell move on direction switch 被觸發兩次

- [x] 2.1 修改 `keyup A` 邏輯：確保 Single-cell move on direction switch 不重複觸發 — 只有當 `activeARRDir === -1`（A 是目前 ARR 方向）時才切換；若 `activeARRDir` 已是 1（D 的 ARR 正在運行），則跳過，實現 ARR continues on key release of the opposite direction
- [x] 2.2 同樣修改 `keyup D` 邏輯：只有 `activeARRDir === 1` 時才切換，否則跳過
