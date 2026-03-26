## Why

目前設定面板將 SDF 上限硬設為 40，但部分玩家習慣將軟降設為「即時（delay = 0）」——按住 S 時方塊應立即落底，與競技 Tetris（如 Jstris）的最高 SDF 行為一致。此限制使高速玩家無法達到理想操作感。

## What Changes

- 移除 SDF 輸入框的 `max="40"` 限制，改為無上限（或實務上限如 999）
- `getSoftDropInterval()` 移除 `Math.max(1, ...)` 的下界保護，允許回傳 0
- `startSoftDrop()` 當 interval = 0 時，改為每個 `requestAnimationFrame` 呼叫一次 `softStep`，實現真正的 delay 0 即時軟降
- 停止軟降時正確取消 rAF loop（若啟動）

## Capabilities

### New Capabilities

（無）

### Modified Capabilities

- `timing-settings`：SDF 的允許範圍擴充，新增 delay 0（即時）語義；`getSoftDropInterval()` 可回傳 0，`startSoftDrop()` 需處理 interval = 0 的分支

## Impact

- `index.html`：`getSoftDropInterval()`、`startSoftDrop()`、`stopSoftDrop()`、設定面板 `<input id="set-sdf">` 的 max 屬性
- 無外部依賴變動
