## Context

`getSoftDropInterval()` 目前回傳 `Math.max(1, Math.round(dropInterval / SDF))`，下界保護確保最小間隔 1ms。設定面板 `<input id="set-sdf">` 的 `max="40"` 阻止玩家輸入更高值。瀏覽器的 `setInterval(fn, 0)` 實際最快約 4ms，無法達成真正的 delay 0。

## Goals / Non-Goals

**Goals:**
- SDF 可設為任意正整數（無上限）
- SDF 極大時（`getSoftDropInterval()` 計算結果 ≤ 0），軟降改用 `requestAnimationFrame` loop，每幀落一格，實現真正的 delay 0
- `stopSoftDrop()` 正確取消 rAF loop

**Non-Goals:**
- 不修改計分邏輯
- 不改變硬降行為
- 不新增「一鍵落底」的軟降模式（仍逐格落下，只是每幀一格）

## Decisions

### 決策 1：rAF loop 取代 setInterval 於 interval = 0

`setInterval(fn, 0)` 受瀏覽器最小 4ms 限制，無法達到每幀執行。改用 `requestAnimationFrame` 在 delay = 0 時每幀呼叫 `softStep`，與遊戲主迴圈同頻（約 60fps / 16ms）。

**替代方案**：一次性落底（hard drop 行為）→ 語義不同，SDF 仍應逐格落下，只是速度最快。

### 決策 2：以 `softRafId` 記錄 rAF handle，`softTimer` 維持原語意

新增 `let softRafId = null` 作為 rAF handle。`stopSoftDrop()` 同時清除 `softTimer` 與 `softRafId`。`startSoftDrop()` 依 `getSoftDropInterval()` 分支：= 0 用 rAF，否則用 `setInterval`。

### 決策 3：移除 getSoftDropInterval 的 Math.max(1, ...) 下界

允許函式回傳 0，讓呼叫端決定行為，語義更清晰。

### 決策 4：SDF 輸入框移除 max 屬性（或設為 999）

移除 HTML `max` 限制，`saveSettings()` 的 clamp 上界改為 999（防止無意義的超大值佔用記憶體）。

## Risks / Trade-offs

- **rAF 與遊戲主迴圈競爭**：兩個 rAF loop 同時運行（遊戲 loop + 軟降 loop），理論上各自獨立，但若 `softStep` 每幀執行，分數計算（+1/格）速度極快。→ 這是預期行為，玩家選擇 instant SDF 即代表接受此速度。
- **高 SDF 值的 localStorage**：舊設定若存有 SDF > 999，clamp 後自動修正。→ 不需 migration。
