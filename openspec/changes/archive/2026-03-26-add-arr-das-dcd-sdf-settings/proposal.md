## Why

目前 ARR、DAS、DCD、SDF 等計時參數只能透過修改原始碼調整，無法讓玩家依個人習慣客製化操作感；不同玩家對速度偏好差異顯著，提供設定介面是提升遊戲體驗的必要功能。

## What Changes

- 新增設定面板 UI，讓玩家可即時調整 ARR、DAS、DCD、SDF 四個數值
- 設定值儲存於 `localStorage`，下次開啟遊戲時自動套用
- 設定面板可展開 / 收起，不影響現有遊戲佈局
- 遊戲啟動時從 localStorage 讀取設定，若無則使用預設值

## Capabilities

### New Capabilities

- `timing-settings`: 玩家可自訂 ARR、DAS、DCD、SDF 計時參數的設定介面與持久化儲存

### Modified Capabilities

- `horizontal-movement`: 水平移動的 DAS / ARR 計時須改為讀取可變設定值，而非硬編碼常數

## Impact

- `index.html`：新增設定面板 HTML 結構與樣式，修改 `DAS_MS`、`ARR_MS`、`SOFT_DROP_MS`（SDF）、`LOCK_DELAY`（DCD）由常數改為可在執行時期更新的變數，並在遊戲迴圈中引用這些變數
- 無外部依賴變動，無破壞性 API 改動
