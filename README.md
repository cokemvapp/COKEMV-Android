![COKEMV Android — MPV、EXO、字幕、彈幕與離線播放](images/cover.png)

# COKEMV Android

COKEMV 係一款 Android 影音播放器。登入你嘅 COKEMV 媒體庫，就可以由上次停低嘅位置繼續睇。追長劇可以用分集索引直接跳集，出門前亦可以下載有權限播放嘅影片，留返離線睇。

**Android 7.0 或以上 · ARM64 · 繁體中文 / 简体中文 / English**

[下載最新版本](https://github.com/cokemvapp/COKEMV-Android/releases/latest) · [更新紀錄](CHANGELOG.md)

## App 畫面

以下五張都係 Android 實機截圖，撳圖可以放大。

| 首頁輪播 | 電視劇片庫 | 劇集詳情 |
|:---:|:---:|:---:|
| ![首頁推薦電影同簡介](images/home.jpg) | ![按劇名、年份搜尋同排序](images/library.jpg) | ![劇集評分、播放、預告同下載](images/detail.jpg) |

| 最新入庫及推薦 | 追更日曆同續播進度 |
|:---:|:---:|
| ![最新入庫同今日更新嘅劇集](images/updates.jpg) | ![追更、收藏同播出日程](images/calendar.jpg) |

<details>
<summary>更多畫面 · 設定、播放控制同會員管理</summary>

| 設定 | 播放控制 | 會員管理 |
|:---:|:---:|:---:|
| ![設定示意圖](images/settings.png) | ![播放控制示意圖](images/playback.png) | ![會員管理實機截圖](images/accounts.png) |

撳圖可以放大。設定同播放控制係按 1.06 介面繪製嘅示意圖。會員管理用 1.05 實機截圖，帳號同人數已換成示範資料。

</details>

## 安裝同更新

1. 喺 GitHub Releases 嘅 **Assets** 下載 `COKEMV-1.06-arm64.apk`。已經裝咗同一簽章嘅舊版，可以直接覆蓋安裝。
2. 打開 App，用「播放器連線」專用帳號同密碼登入。網站登入密碼同播放器密碼分開設定。
3. 喺片庫揀一套戲，或者喺播放紀錄繼續上次未睇完嘅一集。

## 播放功能

- **雙播放核心**　預設使用 MPV 0.42.0，亦可以切換至 Media3 ExoPlayer 1.11.1。
- **手勢定位**　左右掃預覽播放時間，放手先跳轉。播放器會顯示季數、集數同分集標題。
- **字幕同彈幕**　支援 ASS、SRT 字幕同全劇彈幕下載。先下載當集，下載失敗嘅集數可以獨立重試。
- **離線播放**　喺「設定 → 下載影片」查看進度同已下載內容。

## 1.06 新功能 · 會員管理

![會員管理功能示意圖，使用虛構帳戶](images/members.png)

管理員可以喺「設定 → 管理員功能 → 會員管理」調整會員等級、停用或重啟帳戶、重設密碼，亦可以一次核對同刪除最多 80 個會員。需要後端 244 或以上版本。

[查看各版本更新紀錄](CHANGELOG.md) · [1.06 安裝及注意事項](RELEASE-v1.06.md)
