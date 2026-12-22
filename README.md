# hubert307.github.io

stock888168 個人網站（GitHub Pages）：https://hubert307.github.io/

根目錄是 App 入口頁，每個 App 各自一個子目錄、自帶 assets，之後有新 App 再往入口頁加卡片。

## 網站結構

```text
index.html                  ：入口頁，App 卡片清單，點進各 App 主頁。
etf-toolbox/index.html      ：「ETF 工具箱：配息日曆」App 主頁。
etf-toolbox/assets/         ：App 主頁圖檔（icon.png 為 S5 圖示，另有四張商店截圖）。
app-ads.txt                 ：AdMob 專用，廣告授權清單。必須留在根目錄。
googlefe17c0fdfe783bde.html ：Google 網站擁有權驗證檔。必須長期留在根目錄，不可改名、搬移或刪除，移除會使驗證失效。
如何連結到 hubert307.github.io：架 Repositories 新站設定方式。
README.md                   ：本說明。
```

## ETF 工具箱：配息日曆

- App 主頁：https://hubert307.github.io/etf-toolbox/
- Google Play：https://play.google.com/store/apps/details?id=com.hubertlee.etfcalendar
- 隱私權政策：https://hubert307.github.io/etf-dividend-calendar/privacy.html （在 etf-dividend-calendar repo，不在本 repo）
- Play 商店「網站」欄位指向 https://hubert307.github.io/etf-toolbox/
- AdMob 的 app-ads.txt 檢索只看主機名稱（hubert307.github.io）、忽略路徑，所以網站欄位指向子目錄沒關係，app-ads.txt 繼續留在根目錄即可，不用在子目錄再放一份。

## 新增 App 時

1. 建一個 App 子目錄（例：`new-app/index.html`），圖檔放該目錄下的 `assets/`。
2. 根目錄 `index.html` 入口頁加一張卡片連結過去。
3. Play 商店「網站」欄位指向該 App 子目錄網址。
4. `app-ads.txt` 與 Google 驗證檔不要動，永遠留在根目錄。

最後更新：2026-12-22
