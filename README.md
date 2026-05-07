# 台股帳本 · Stockbook

離線、無廣告、不需登入的台股投資記帳網頁 App。所有資料儲存在你的裝置本地（瀏覽器 localStorage），不會上傳任何伺服器。

## 功能

- 買進 / 賣出交易記錄，自動計算手續費（含折扣與最低費）與證交稅（含 ETF 0.1% 稅率）
- 持股均價、市值、未實現損益、報酬率
- 現金股利 / 股票股利記錄
- **已實現損益**（價差 + 現金股利合計）
- **持股配置圓餅圖**
- **JSON 匯出 / 匯入備份**
- **深色模式**
- iPad / iPhone / 桌機 響應式設計
- 加入主畫面後可全螢幕運作（PWA）

## 開啟方式

部署到 GitHub Pages 後，用 Safari 開啟你的網址，點分享 → 加入主畫面，就會像 App 一樣。

## 資料安全

- **資料只存在你的裝置上**，瀏覽器 localStorage 中
- 程式碼更新（push 新版到 GitHub）**不會影響你的交易資料**
- 強烈建議定期到「設定 → 匯出資料」備份 JSON 檔到 iCloud

---

## 檔案結構

```
.
├── index.html          # 主程式（單檔 HTML + React + 內嵌 CSS）
├── manifest.json       # PWA manifest
├── icons/
│   ├── icon.svg
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   └── apple-touch-icon.png
└── README.md
```

## 客製化

調整 `index.html` 裡 `:root` 的 CSS 變數可改顏色，例如台股慣例的紅漲綠跌：

```css
--accent: #B8463A;   /* 漲（紅）*/
--down: #3F6B30;     /* 跌（綠）*/
```

## 授權

個人使用，自由修改。
