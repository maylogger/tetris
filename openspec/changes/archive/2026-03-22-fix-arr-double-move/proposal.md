## Problem

當 ARR 正在向左（或右）移動方塊，此時按下反方向鍵，方塊應移動恰好 1 格，但實際上常常移動 2 格，導致操作不準確。

## Root Cause

`startARR(dir)` 在設置 DAS 計時器前，會立即呼叫一次 `moveH(dir)`（即時移動 1 格）。

當按下反方向鍵 D 時：
1. `keydown D` → `startARR(1)` → `moveH(1)`（第 1 格，正確）
2. 接著放開 A → `keyup A` 判斷 `heldDir.d === true` → **再次呼叫 `startARR(1)`** → `moveH(1)`（第 2 格，錯誤）

上一個卡鍵修復（在 `keyup` 重新啟動對側方向的 ARR）雖然解決了 ARR 中斷問題，但沒有區分「D 的 ARR 是否已在運行中」，導致即時移動被觸發兩次。

## Proposed Solution

新增 `activeARRDir` 變數追蹤「目前正在運行 ARR 的方向」：
- `startARR(dir)` 設定 `activeARRDir = dir`
- `stopARR()` 重設 `activeARRDir = 0`
- `keyup` handler 改為：只有當「被放開的鍵」是目前的 `activeARRDir` 時，才切換到對側方向的 ARR；若對側 ARR 已在運行（`activeARRDir` 已是對側方向），則不做任何事

## Success Criteria

- 按住 A（ARR 向左）→ 按 D → 放開 A：方塊向右移動恰好 **1 格**
- 按住 D（ARR 向右）→ 按 A → 放開 D：方塊向左移動恰好 **1 格**
- 原有的卡鍵修復繼續有效：放開先按的鍵後，後按的鍵 ARR 不中斷

## Impact

- Affected code: `index.html`（`startARR()`、`stopARR()`、`startGame()`、`keyup` event handler）
