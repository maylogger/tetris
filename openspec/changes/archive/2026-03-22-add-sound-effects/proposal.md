## Why

俄羅斯方塊目前僅有視覺回饋，缺乏音效讓遊戲體驗顯得平淡。加入音效可以強化操作回饋感，讓玩家在方塊落下、消行、遊戲結束時獲得刺激感與沉浸感。

## What Changes

- 加入音效系統，使用 Web Audio API 產生合成音效（無需外部音檔）
- 方塊硬降（Hard Drop）時播放撞擊音
- 消除一行或多行時播放清除音（多行消除音效更激烈）
- 遊戲結束時播放結束音
- 方塊旋轉時播放輕微旋轉音
- 提供靜音切換按鈕

## Capabilities

### New Capabilities

- `sound-effects`: 遊戲音效系統，涵蓋方塊落下、消行、旋轉與遊戲結束等事件的合成音效，以及靜音控制。

### Modified Capabilities

（無）

## Impact

- Affected specs: `sound-effects`（新增）
- Affected code: `index.html`（加入 Web Audio API 音效邏輯與靜音按鈕 UI）
