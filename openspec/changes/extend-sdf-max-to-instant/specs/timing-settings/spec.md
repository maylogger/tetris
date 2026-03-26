## MODIFIED Requirements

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
