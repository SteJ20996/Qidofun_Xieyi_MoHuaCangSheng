# 墨畫蒼生（InkWild）· Steam 用的預告片

給 Steam 商店頁上傳的高碼率版。網站（SteJoy 介紹頁）那幾份為了網頁壓小了（第一支約 2,000 Kbps、第二支約 3,500 Kbps），Steam 的預告規格建議 5,000 Kbps 以上，所以另放這一份。截圖也放在這裡。這個分支只放這些檔，不合進 `main`。

| 檔案 | 哪一支 | 介面與字幕 | 長度 | 畫面碼率 |
|---|---|---|---|---|
| `trailer1-zh-Hant.mp4` | 第一支（起） | 繁中介面、繁中字幕 | 61.2 秒 | 約 6,240 Kbps |
| `trailer1-zh-Hans.mp4` | 第一支 | 簡體介面、簡中字幕 | 61.2 秒 | 約 6,220 Kbps |
| `trailer1-en.mp4` | 第一支 | 英文介面、英文字幕 | 61.2 秒 | 約 6,370 Kbps |
| `trailer1-ja.mp4` | 第一支 | 日文介面、日文字幕 | 61.2 秒 | 約 6,220 Kbps |
| `trailer2-zh-Hant.mp4` | 第二支（戰） | 繁中介面、繁中字幕 | 48.2 秒 | 約 6,750 Kbps |
| `trailer2-zh-Hans.mp4` | 第二支 | 簡體介面、簡中字幕 | 48.2 秒 | 約 6,720 Kbps |
| `trailer2-en.mp4` | 第二支 | 英文介面、英文字幕 | 48.2 秒 | 約 6,750 Kbps |
| `trailer2-ja.mp4` | 第二支 | 日文介面、日文字幕 | 48.2 秒 | 約 6,760 Kbps |

- 都是 1920×1080、30 fps、H.264（yuv420p）、AAC 立體聲約 160–170 Kbps，字幕燒在畫面上。
- **2027-01-02 照遊戲的新介面整支重錄**（使用者：「沒有要改的，接著錄其他語言」）：墨圈按鈕、左上的五個圈、大魔王的環形血條與火、一組一組長的莊稼。遊戲正式庫 ch1 v0.9.236；英文有共工、大風的五段用 v0.9.238（名字不再壓到環的墨邊）。第一支種五穀那一句字幕改成「種五穀，字一天一天長全。」，字幕後面多墊一塊柔邊的暗底。跟網站那一份是同一個剪接。**Steam 兩份審查都過了才上傳。**
- **2026-12-14 照遊戲的新畫風整支重錄**（使用者：網站的兩組視頻需要重新渲染繪畫）：遊戲正式庫 ch1 v0.9.211 打的桌面頁，四種語言各錄一份，介面是遊戲自己那種語言的（日文這次改用遊戲的日文介面；之前是英文介面換命條）。跟網站那一份是同一個剪接，只差壓縮與字幕燒不燒在畫面上。錄影、配樂、剪接的腳本在 SteJoy 庫的 `tools/capture/`、`tools/trailer/`、`tools/fight/`，做法寫在那裡的 `README.md`。
- 第二支的配樂 2026-12-14 也改了（使用者：「戰」的背景樂盡量不放或者小聲的背景風聲，激昂音樂就行）：聽起來像風聲的墊底長音（低鳴、往上爬的音、弦樂與人聲的長音）都拿掉，只留太鼓、弦樂斷奏、銅管、重擊；整體響度照舊。配樂仍是暫用的合成樂。
- 只放遊戲有的四種介面語言；越南文字幕版只在網站上。
- 片尾那一條字幕：第一支是「加入願望清單」（簡中「加入愿望单」、英文 Wishlist now、日文「ウィッシュリストに追加」；網站那一份照舊是「即將登上 Steam」），字幕表是 SteJoy 庫的 `tools/trailer/captions-steam.json`；第二支是「加入 Steam 願望清單／Wishlist now on Steam」（`tools/fight/captions.json`）。字型：繁中、日文霞鶩文楷，簡中思源宋體 SC，英文 Gelasio（Georgia 的開源同款）。
- 星官資料照 CC BY-SA 4.0（第一支的觀星那一幕），署名寫在遊戲的生存之道「字型與授權」。

## 截圖（`screenshots/`）

九張 × 四種語言，1920×1080 的 JPG，2027-01-02 照新介面重拍；資料夾與檔名尾巴是 Steam 的語言名（`_tchinese`、`_schinese`、`_english`、`_japanese`），檔名前面的編號就是建議的排列順序。英文當預設。做法在遊戲庫的 `assets/steam/capture-shots.mjs`。

## 上傳時

- 照 Steamworks 的〈Trailers〉頁：多種語言的預告，**基本那一支放英文的**（`trailer1-en.mp4`、`trailer2-en.mp4`），其餘每一支在那支預告的 Advanced Settings 設「這種語言的玩家看得到」（繁中、簡中、日文）。只放一種語言就不必動 Advanced Settings。
- 要不要兩支都放、哪一支先出，商店頁那邊再定。
- 往後要再換字幕：SteJoy 庫的 `tools/trailer/build.mjs --burn --reuse` 換一份字幕表（`CAPTIONS=`）燒在沒字幕的剪接版上（2027-01-02 第一支用 `BURN_CRF=18`、第二支用 21）。沒字幕版沒有收進任何一個庫（只在做這一版的雲端工作環境的暫存裡，環境收掉就沒了）；沒有的話要照 SteJoy 庫 `README.md` 預告那一節從錄好的鏡頭重剪，鏡頭也要重錄的話畫面會跟現在這份不完全一樣（第一支的亂數沒有定下來）。

來源：[Trailers (Steamworks Documentation)](https://partner.steamgames.com/doc/store/trailer)、[Localization and Languages](https://partner.steamgames.com/doc/store/localization)。
