## 1. 修改 getSoftDropInterval

- [x] 1.1 移除 `getSoftDropInterval()` 中的 `Math.max(1, ...)` 下界，允許回傳 0

## 2. 實作 rAF 即時軟降分支

- [x] 2.1 新增 `let softRafId = null` 計時器變數（宣告於其他計時器旁）
- [x] 2.2 修改 `stopSoftDrop()`：同時 `cancelAnimationFrame(softRafId)` 並將 `softRafId = null`
- [x] 2.3 修改 `startSoftDrop()`：若 `getSoftDropInterval() === 0`，改以 rAF loop 執行 softStep（每幀一次），否則維持原 `setInterval` 行為

## 3. 更新設定面板 SDF 上限

- [x] 3.1 移除 `<input id="set-sdf">` 的 `max="40"` 屬性
- [x] 3.2 在 `saveSettings()` 中將 SDF 的 clamp 上界從 40 改為 999
