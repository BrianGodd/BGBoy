# BGBoy

BGBoy 是用 ESP32-S3 做的掌上遊戲機：2.8 吋 320×240 螢幕、10 顆按鍵、蜂鳴器喇叭，兩台之間可以用 ESP-NOW 無線連線。

這裡提供 **BGBoy Kit**，讓你做自己的遊戲放到掌機上。可以自己寫程式，也可以請 AI 幫你寫。

| 你的遊戲會出現在選單最右邊 | 附的範例遊戲 Star Catcher |
|---|---|
| ![BGBoy 選單，選到 Star Catcher](images/menu.png) | ![Star Catcher 遊戲畫面](images/star-catcher.png) |

<sub>兩張都是電腦模擬器的畫面。</sub>

## 下載

到 [Releases](https://github.com/BrianGodd/BGBoy/releases/latest) 下載 **[BGBoy-Kit.zip](https://github.com/BrianGodd/BGBoy/releases/latest/download/BGBoy-Kit.zip)**，解壓縮後在 `BGBoy-Kit` 資料夾裡開終端機。

裡面有電腦模擬器、上傳工具、遊戲函式庫、範本、範例遊戲、給 AI 用的 agent skill，以及完整的中文說明。

## 準備電腦（Windows，只要一次）

1. 安裝 [Python 3](https://www.python.org/downloads/)，勾選「Add python.exe to PATH」
2. 安裝 [Arduino IDE 2](https://www.arduino.cc/en/software)
3. 想在電腦上試玩：安裝 [Visual Studio Build Tools](https://visualstudio.microsoft.com/zh-hant/downloads/)，勾選「使用 C++ 的桌面開發」
4. 執行下面這行，它會安裝其餘的套件（約 1 GB），並告訴你還缺什麼：

```
python kit.py doctor --install
```

沒有掌機也可以先在模擬器上做遊戲。

## 做遊戲

### 請 AI 做

用 [Claude Code](https://claude.com/claude-code) 打開 `BGBoy-Kit` 資料夾，直接說你想要什麼：

> 做一個 BGBoy 遊戲：貓咪在屋頂上跑，按 A 跳過煙囪，越跑越快

附的 agent skill 會教 AI 怎麼寫、怎麼在模擬器自動試玩和看截圖，以及怎麼上傳。其他 AI 工具請它先讀 `AGENTS.md`。

### 自己寫

```
python kit.py new My_Game            建立新遊戲
python kit.py new My_Game --example  從完整的範例開始
python kit.py sim My_Game            在電腦上玩
```

遊戲用 Arduino（C++）寫，最小的樣子像這樣：

```cpp
// @title My Game
// @desc Move the square
#include "bgboy.h"

float x = 150;

void setup() { gameBegin("mygame"); }

void loop() {
  float dt = gameFrame();                      // 讀按鍵，回傳離上一幀幾秒
  if (btnDown(BTN_LEFT))  x -= 140 * dt;
  if (btnDown(BTN_RIGHT)) x += 140 * dt;
  if (btnPressed(BTN_A))  beep(1319, 60);

  fb.fillSprite(TFT_NAVY);
  fb.fillRect((int)x, 110, 20, 20, TFT_CYAN);
  drawText("Hello BGBoy", 160, 20, TFT_WHITE, 4, 1);
  gameShow();                                  // 送到螢幕
}
```

圖片放進 `images/`、聲音放進 `sounds/`，工具會自動轉換（聲音需要 ffmpeg）。

## 放到掌機

用可以傳資料的 USB 線接上掌機：

```
python kit.py upload
```

- 掌機要先有**支援 Kit 的選單韌體**，請掌機的主人更新一次。
- 最多 8 款，程式、圖片、聲音合計約 3 MB。
- 每次上傳會**換掉**原本的使用者遊戲。不寫名稱就是放 `mygames/` 裡的全部。
- 使用者遊戲放在獨立空間，不會動到選單、內建遊戲和存檔。
- 玩的時候按住 SELECT + START 1 秒回選單。
- 寫入時不要動線。中途斷線的話，重新上傳一次就好。

## 目前狀態

模擬器、編譯和選單顯示都測過了；**上傳到實體掌機還在測試中**。遇到問題歡迎開 [Issue](https://github.com/BrianGodd/BGBoy/issues)，附上執行的指令和錯誤訊息。
