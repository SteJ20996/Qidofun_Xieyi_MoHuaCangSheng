# 墨畫蒼生（InkWild）· Steam 用的預告片

給 Steam 商店頁上傳的高碼率版。網站（SteJoy 介紹頁）那幾份為了網頁壓小了（第一支約 2,200 Kbps、第二支約 3,400 Kbps），Steam 的預告規格建議 5,000 Kbps 以上，所以另放這一份。這個分支只放這些檔，不合進 `main`。

| 檔案 | 哪一支 | 介面與字幕 | 長度 | 畫面碼率 |
|---|---|---|---|---|
| `trailer1-zh-Hant.mp4` | 第一支（起） | 繁中介面、繁中字幕 | 61.2 秒 | 約 6,040 Kbps |
| `trailer1-zh-Hans.mp4` | 第一支 | 簡體介面、簡中字幕 | 61.2 秒 | 約 5,850 Kbps |
| `trailer1-en.mp4` | 第一支 | 英文介面、英文字幕 | 61.2 秒 | 約 5,960 Kbps |
| `trailer1-ja.mp4` | 第一支 | 日文介面、日文字幕 | 61.2 秒 | 約 5,980 Kbps |
| `trailer2-zh-Hant.mp4` | 第二支（戰） | 繁中介面、繁中字幕 | 47.8 秒 | 約 9,120 Kbps |
| `trailer2-zh-Hans.mp4` | 第二支 | 簡體介面、簡中字幕 | 47.8 秒 | 約 9,110 Kbps |
| `trailer2-en.mp4` | 第二支 | 英文介面、英文字幕 | 47.8 秒 | 約 9,120 Kbps |
| `trailer2-ja.mp4` | 第二支 | 日文介面、日文字幕 | 47.8 秒 | 約 9,050 Kbps |

- 都是 1920×1080、30 fps、H.264（yuv420p）、AAC 立體聲約 160 Kbps，字幕燒在畫面上。
- 跟網站那一份是同一個剪接（整支逐格比對 SSIM 0.994–0.996），只差壓縮；第一支另外換了片尾那一條字幕（見下）。來源：遊戲 v0.9.91（第一支）、v0.9.92 前後（第二支）錄的鏡頭，錄影與剪接的腳本在 SteJoy 庫的 `tools/capture/`、`tools/trailer/`、`tools/fight/`。
- 只放遊戲有的四種介面語言；越南文、韓文字幕版只在網站上。
- 第一支的觀星那一幕（約 39–52 秒）在 2026-11-23 照遊戲 v0.9.125 重錄：星官換成 Stellarium「中國」星空（照伊世同《中西對照恆星圖表》、《儀象考成》）的通行畫法，晝夜與星空照台北 101 的緯度（北緯 25°）；其餘鏡頭跟前一版逐格相同。星官資料照 CC BY-SA 4.0，署名寫在遊戲的生存之道「字型與授權」。
- 片尾那一條字幕：第一支是「加入願望清單」（簡中「加入愿望单」、英文 Wishlist now、日文「ウィッシュリストに追加」；2026-11-22 換的，原本是「即將登上 Steam」，網站那一份照舊），第二支是「加入 Steam 願望清單／Wishlist now on Steam」。第一支是照剪好的沒字幕版、用原本的字型重燒的，前十條字幕跟原本逐點相同。

## 上傳時

- 照 Steamworks 的〈Trailers〉頁：多種語言的預告，**基本那一支放英文的**（`trailer1-en.mp4`、`trailer2-en.mp4`），其餘每一支在那支預告的 Advanced Settings 設「這種語言的玩家看得到」（繁中、簡中、日文）。只放一種語言就不必動 Advanced Settings。
- 要不要兩支都放、哪一支先出，商店頁那邊再定。
- 往後要再換字幕：SteJoy 庫的 `tools/trailer/build.mjs --burn --reuse` 換一份字幕表（`CAPTIONS=`）燒在沒字幕的剪接版上。沒字幕版沒有收進任何一個庫（只在做這一版的雲端工作環境的暫存裡，環境收掉就沒了）；沒有的話要照 SteJoy 庫 `README.md` 預告那一節從錄好的鏡頭重剪，鏡頭也要重錄的話畫面會跟現在這份不完全一樣。

來源：[Trailers (Steamworks Documentation)](https://partner.steamgames.com/doc/store/trailer)、[Localization and Languages](https://partner.steamgames.com/doc/store/localization)。
