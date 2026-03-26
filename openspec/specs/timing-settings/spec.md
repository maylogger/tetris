# timing-settings Specification

## Purpose

TBD - created by syncing change 'add-arr-das-dcd-sdf-settings'. Update Purpose after archive.

## Requirements

### Requirement: 玩家可調整 ARR、DAS、DCD、SDF 參數

遊戲 SHALL 提供設定面板，讓玩家透過數字輸入框調整 ARR（ms）、DAS（ms）、DCD（ms）、SDF（倍率）四個參數。面板放置於右側面板底部，以可收折元素實作。

#### Scenario: 開啟設定面板

- **WHEN** 玩家點擊「⚙ 設定」展開按鈕
- **THEN** 面板展開並顯示 ARR、DAS、DCD、SDF 四個數字輸入欄位及其當前值

#### Scenario: 修改 ARR 值

- **WHEN** 玩家在 ARR 輸入框輸入新數值並離開欄位（blur）或按 Enter
- **THEN** 系統套用新的 ARR 值，之後的方向鍵連續移動使用新間隔

#### Scenario: 輸入超出允許範圍的值

- **WHEN** 玩家輸入超出欄位 min/max 範圍的值
- **THEN** 系統將值 clamp 至邊界值並套用，不顯示錯誤訊息

---

### Requirement: 設定值持久化至 localStorage

遊戲 SHALL 將 ARR、DAS、DCD、SDF 設定值儲存至 `localStorage`，鍵名為 `tetrisSettings`（JSON 物件）。

#### Scenario: 儲存設定

- **WHEN** 玩家修改任一設定欄位並觸發 change 事件
- **THEN** 系統將所有四個當前值以 JSON 寫入 `localStorage.tetrisSettings`

#### Scenario: 載入已儲存設定

- **WHEN** 頁面載入時 `localStorage.tetrisSettings` 存在
- **THEN** 遊戲使用儲存的值初始化 ARR、DAS、DCD、SDF，設定面板輸入框顯示對應值

#### Scenario: localStorage 不可用

- **WHEN** `localStorage` 讀寫丟出例外（如隱私模式）
- **THEN** 遊戲使用預設值啟動，不拋出未處理的錯誤

---

### Requirement: DCD 防止跨方塊 DAS 攜帶

新方塊生成後，遊戲 SHALL 在 DCD（ms）期間內暫停 DAS 充電計時器，防止前一方塊的 DAS 狀態攜帶至新方塊。

#### Scenario: DCD 期間壓住方向鍵

- **WHEN** 新方塊生成時玩家已按住方向鍵，且 DCD > 0
- **THEN** DAS 不立即開始充電；DCD 時間到後，若方向鍵仍按住則重新開始 DAS 充電

#### Scenario: DCD 為 0

- **WHEN** DCD 設定為 0
- **THEN** 行為與現在相同，新方塊生成時立即開始 DAS 充電

---

### Requirement: SDF 控制軟降速度

軟降速度 SHALL 由 SDF（Soft Drop Factor）倍率決定：`softDropInterval = Math.round(currentGravityInterval / SDF)`（不設下界，允許為 0）。當 `softDropInterval = 0` 時，遊戲 SHALL 改用 `requestAnimationFrame` loop 執行軟降，每幀落一格，實現 delay 0 即時軟降。SDF 輸入框 SHALL 接受任意正整數（無上限，clamp 上界為 999）。

#### Scenario: SDF 預設值

- **WHEN** 玩家未修改 SDF（預設 15）
- **THEN** 軟降速度為當前重力間隔的 1/15（`setInterval` 模式）

#### Scenario: SDF 調高至 999（即時）

- **WHEN** 玩家將 SDF 設為 999
- **THEN** `getSoftDropInterval()` 回傳 0，軟降改用 rAF loop，每幀落一格

#### Scenario: SDF 調低至 1

- **WHEN** 玩家將 SDF 設為 1
- **THEN** 軟降速度等同於正常重力速度（`setInterval` 模式）

#### Scenario: 停止即時軟降

- **WHEN** 玩家釋放 S 鍵，且當前為 rAF 即時軟降模式
- **THEN** rAF loop 被取消，方塊停止軟降

#### Scenario: SDF 輸入超過 40

- **WHEN** 玩家在設定面板輸入 SDF = 60
- **THEN** 系統接受該值，軟降間隔縮短至 `Math.round(dropInterval / 60)` ms
