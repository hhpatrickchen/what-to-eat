# 附近吃什麼

用 GPS 找附近店家，轉盤決定午餐／晚餐吃什麼。

- `index.html`：預設「抽附近店家」（OpenStreetMap / Overpass API，免 API key）。沒有位置、附近沒店家或伺服器沒回應時，自動暫時改成「抽料理類型」，抽完嵌入 Google 地圖顯示附近的店
- 抽到結果可以按「分享給朋友」，手機會跳出分享選單（可選 LINE）
- 抽到店家後按「推薦點什麼？」，一鍵開這家的 Google 評論、網路食記（必點）、Instagram hashtag、Threads、Dcard/PTT 搜尋結果（免 API key）
- 可以加到手機主畫面（PWA）：Android 會出現「加到主畫面」按鈕；iPhone 用 Safari「分享」›「加入主畫面」
- `list.html`：自訂清單版

改了網站檔案後，把 `sw.js` 裡的 `CACHE` 版本號加 1，已安裝的使用者才會拿到新版。

網址：https://hhpatrickchen.github.io/what-to-eat/
