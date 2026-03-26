## 1. 建立音效引擎基礎（以 Web Audio API 合成音效，不用外部檔案）

- [x] 1.1 在 `index.html` `<script>` 中建立 `SoundEngine` 物件（封裝為 SoundEngine 物件），包含 `muted` 旗標與 `audioCtx` 屬性
- [x] 1.2 實作 `SoundEngine.init()` 方法：實現 Sound Engine Initialization 需求，在 `startGame()` 中首次呼叫時建立 `AudioContext`，後續呼叫不重複建立

## 2. 實作各事件音效

- [x] 2.1 實作 `SoundEngine.playRotate()`：實現 Rotation Sound 需求，使用短促頻率掃描（OscillatorNode）
- [x] 2.2 實作 `SoundEngine.playDrop()`：實現 Hard Drop Sound 需求，使用低頻衝擊波形
- [x] 2.3 實作 `SoundEngine.playClear(n)`：實現 Line Clear Sound 需求，n=1 播放單音、n=2~3 播放雙音上行、n=4 播放多音慶祝序列
- [x] 2.4 實作 `SoundEngine.playGameOver()`：實現 Game Over Sound 需求，播放下行音調序列

## 3. 整合音效至遊戲事件

- [x] 3.1 在 `tryRotate()` 旋轉成功後呼叫 `SoundEngine.playRotate()`
- [x] 3.2 在 `hardDrop()` 呼叫 `place()` 前呼叫 `SoundEngine.playDrop()`
- [x] 3.3 在 `clearLines()` 偵測到消行後，依消行數呼叫 `SoundEngine.playClear(n)`
- [x] 3.4 在 `place()` 偵測到遊戲結束時呼叫 `SoundEngine.playGameOver()`
- [x] 3.5 在 `startGame()` 開頭呼叫 `SoundEngine.init()`

## 4. 靜音按鈕 UI（靜音按鈕放在右側面板）

- [x] 4.1 在右側面板加入靜音切換按鈕，初始標籤為「🔊 音效」
- [x] 4.2 實作 `SoundEngine.toggleMute()`：實現 Mute Toggle 需求，切換 `muted` 旗標並更新按鈕標籤（靜音時顯示「🔇 靜音」）
