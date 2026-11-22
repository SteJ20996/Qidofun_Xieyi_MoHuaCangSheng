# 墨畫蒼生（InkWild）· Steam 用的預告片

給 Steam 商店頁上傳的高碼率版。網站（SteJoy 介紹頁）那幾份為了網頁壓小了（第一支約 2,200 Kbps、第二支約 3,400 Kbps），Steam 的預告規格建議 5,000 Kbps 以上，所以另放這一份。這個分支只放這些檔，不合進 `main`。

| 檔案 | 哪一支 | 介面與字幕 | 長度 | 畫面碼率 |
|---|---|---|---|---|
| `trailer1-zh-Hant.mp4` | 第一支（起） | 繁中介面、繁中字幕 | 61.2 秒 | 約 5,980 Kbps |
| `trailer1-zh-Hans.mp4` | 第一支 | 簡體介面、簡中字幕 | 61.2 秒 | 約 5,790 Kbps |
| `trailer1-en.mp4` | 第一支 | 英文介面、英文字幕 | 61.2 秒 | 約 5,850 Kbps |
| `trailer1-ja.mp4` | 第一支 | 日文介面、日文字幕 | 61.2 秒 | 約 5,910 Kbps |
| `trailer2-zh-Hant.mp4` | 第二支（戰） | 繁中介面、繁中字幕 | 47.8 秒 | 約 9,120 Kbps |
| `trailer2-zh-Hans.mp4` | 第二支 | 簡體介面、簡中字幕 | 47.8 秒 | 約 9,110 Kbps |
| `trailer2-en.mp4` | 第二支 | 英文介面、英文字幕 | 47.8 秒 | 約 9,120 Kbps |
| `trailer2-ja.mp4` | 第二支 | 日文介面、日文字幕 | 47.8 秒 | 約 9,050 Kbps |

- 都是 1920×1080、30 fps、H.264（yuv420p）、AAC 立體聲約 160 Kbps，字幕燒在畫面上。
- 跟網站那一份是同一個剪接（整支逐格比對 SSIM 0.994–0.996），只差壓縮。來源：遊戲 v0.9.91（第一支）、v0.9.92 前後（第二支）錄的鏡頭，錄影與剪接的腳本在 SteJoy 庫的 `tools/capture/`、`tools/trailer/`、`tools/fight/`。
- 只放遊戲有的四種介面語言；越南文、韓文字幕版只在網站上。
- 第一支最後一條字幕是「即將登上 Steam／Coming to Steam」，第二支是「加入 Steam 願望清單／Wishlist now on Steam」。

## 上傳時

- 照 Steamworks 的〈Trailers〉頁：多種語言的預告，**基本那一支放英文的**（`trailer1-en.mp4`、`trailer2-en.mp4`），其餘每一支在那支預告的 Advanced Settings 設「這種語言的玩家看得到」（繁中、簡中、日文）。只放一種語言就不必動 Advanced Settings。
- 要不要兩支都放、哪一支先出，商店頁那邊再定；Steam 的頁面會照上傳的順序排。
- 第一支的最後一條字幕「即將登上 Steam」在 Steam 自己的頁面上有點多餘，要換成「加入願望清單」之類的話，SteJoy 庫的 `tools/trailer/build.mjs --burn --reuse` 換一份字幕表就能重燒（剪好的沒字幕版還在），網站那一份不必跟著換。

來源：[Trailers (Steamworks Documentation)](https://partner.steamgames.com/doc/store/trailer)、[Localization and Languages](https://partner.steamgames.com/doc/store/localization)。
