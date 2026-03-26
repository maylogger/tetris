# 計時設定規格

## 宗旨

待補——同步「add-arr-das-dcd-sdf-settings」之變更時所建。歸檔後宜補其宗旨。

## 諸需求

### 需求：玩家可調整 ARR、DAS、DCD、SDF 諸參數

遊戲 SHALL 提供設定面板，令玩家得透過數字輸入框調整 ARR（毫秒）、DAS（毫秒）、DCD（毫秒）、SDF（倍率）四參數。面板置於右側面板之底，以可收折元素實之。

#### 情境：展開設定面板

- **當** 玩家點擊「⚙ 設定」展開按鈕
- **則** 面板展開，顯示 ARR、DAS、DCD、SDF 四數字輸入欄及其當前值

#### 情境：修改 ARR 值

- **當** 玩家於 ARR 輸入框鍵入新值並離開欄位（blur）或按 Enter
- **則** 系統套用新 ARR 值，其後方向鍵連移使用新間隔

#### 情境：輸入超出允許範圍之值

- **當** 玩家輸入超出欄位 min/max 範圍之值
- **則** 系統將值夾至邊界並套用，不顯錯誤訊息

---

### 需求：設定值持久化至 localStorage

遊戲 SHALL 將 ARR、DAS、DCD、SDF 設定值儲至 `localStorage`，鍵名為 `tetrisSettings`（JSON 物件）。

#### 情境：儲存設定

- **當** 玩家修改任一設定欄位並觸發 change 事件
- **則** 系統將四參數當前值以 JSON 寫入 `localStorage.tetrisSettings`

#### 情境：載入已儲設定

- **當** 頁面載入時 `localStorage.tetrisSettings` 存在
- **則** 遊戲以儲存之值初始化 ARR、DAS、DCD、SDF，設定面板輸入框顯示對應值

#### 情境：localStorage 不可用

- **當** `localStorage` 讀寫拋出例外（如隱私模式）
- **則** 遊戲以預設值啟動，不拋出未處理之錯誤

---

### 需求：DCD 防止跨方塊 DAS 攜帶

新方塊生成後，遊戲 SHALL 於 DCD（毫秒）之內暫停 DAS 充電計時，防前一方塊之 DAS 狀態攜入新方塊。

#### 情境：DCD 期間按住方向鍵

- **當** 新方塊生成時玩家已按住方向鍵，且 DCD > 0
- **則** DAS 不即時開始充電；DCD 期滿後，若方向鍵仍按住則重啟 DAS 充電

#### 情境：DCD 為零

- **當** DCD 設為 0
- **則** 行為如舊，新方塊生成時即時開始 DAS 充電

---

### 需求：SDF 控制軟降速度

軟降速度 SHALL 由 SDF（軟降因子）倍率決定：`softDropInterval = Math.round(currentGravityInterval / SDF)`（不設下界，允為 0）。當 `softDropInterval = 0` 時，遊戲 SHALL 改以 `requestAnimationFrame` loop 執行軟降，每幀落一格，實現延遲為零之即時軟降。SDF 輸入框 SHALL 接受任意正整數（無上限，夾上界為 999）。

#### 情境：SDF 預設值

- **當** 玩家未修改 SDF（預設 15）
- **則** 軟降速度為當前重力間隔之 1/15（`setInterval` 模式）

#### 情境：SDF 調高至 999（即時）

- **當** 玩家將 SDF 設為 999
- **則** `getSoftDropInterval()` 回傳 0，軟降改以 rAF loop，每幀落一格

#### 情境：SDF 調低至 1

- **當** 玩家將 SDF 設為 1
- **則** 軟降速度等同正常重力速度（`setInterval` 模式）

#### 情境：停止即時軟降

- **當** 玩家釋 S 鍵，且當前為 rAF 即時軟降模式
- **則** rAF loop 取消，方塊止降

#### 情境：SDF 輸入超過 40

- **當** 玩家於設定面板輸入 SDF = 60
- **則** 系統接受之，軟降間隔縮至 `Math.round(dropInterval / 60)` 毫秒
