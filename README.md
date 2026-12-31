# St.Lin｜GitHub Pages 上架指南

本版本採用倉庫入庫五步驟及雙向設備橘框。保留第 4 步「總倉換標」，已移除效期與出貨試算。首頁標題暫用「現場作業，設備與系統一次整合」。

## 上傳位置與格式

解壓縮後，把以下項目直接放在 Repository 的第一層。若使用 GitHub 網頁上傳，請整個拖入 manus-storage 資料夾，保留子目錄及英文大小寫。

```text
Repository 根目錄
├── index.html
├── README.md
└── manus-storage/
    └── public/
        └── async-images/
            ├── h5rLFRXOTusXsB9MV5gxvy/
            ├── Bq9KepJL9PM5soo0YkbF4z/
            └── UZMYZuZWEXpyAzfS26kRty/
```

| 項目 | 格式與用途 | 上架需求 |
| --- | --- | --- |
| index.html | UTF-8 HTML，內含 CSS、JavaScript、產品資料與設備圖示 | 必要，檔名全小寫 |
| manus-storage/ | 三個圖片子目錄各有 image-1.webp 至 image-5.webp，共 15 張 WebP | 必要，請保留完整路徑 |
| README.md | UTF-8 Markdown，本份說明 | 可選，若已有專案說明可保留原檔 |

這是已建置的靜態網站，不需要安裝 Node.js 或上傳本機啟動檔。自訂網域才需另行設定 DNS 與 Pages 的 Custom domain。

## 發布步驟

1. 登入 GitHub，建立或開啟 Repository，例如 stlin。使用 GitHub Free 個人帳號時，選 Public。公開儲存庫的檔案與網頁內容均可供他人讀取。
2. 在 Code 頁選 Add file → Upload files。空白儲存庫可點 uploading an existing file。上傳解壓後的內容，勿上傳 ZIP 或多包一層外部資料夾。
3. 選 Commit changes，確認提交至 main。在 Code 首頁應直接看到 index.html 與 manus-storage/ 並列。更新既有網站前先保留原版本，勿誤刪其他專案檔案。
4. 開啟 Settings → Pages → Build and deployment。Source 選 Deploy from a branch，Branch 選 main，資料夾選 / (root)，按 Save。若實際分支名稱不同，選擇存放網站檔案的分支。
5. 在 Actions 查看 pages build and deployment。成功後回 Settings → Pages 按 Visit site，以該處顯示的網址為準。一般專案網址為 https://帳號.github.io/stlin/ 。
6. 開啟首頁核對倉庫背景。滑過「標籤機」應標出第 4、5 步，在流程中點選設備可固定框線，再點一次解除。從設備頁重新整理，確認網址含 #/equipment 且能開啟。

## 排查與上線提醒

- 首頁 404 時，先查分支、根目錄與 index.html 大小寫。若只有圖片缺失，對照下方清單檢查各層名稱，不要將同名圖片合併。
- Google Fonts 需連網，載入失敗會使用系統字型。詢價會開啟訪客的郵件程式，須由訪客按傳送。發布前確認收件信箱、展示價格及產品規格。
- 本包供靜態展示使用。GitHub Pages 限制以經營線上業務、電子商務或促成交易為主的用途。商業接單前請參閱 [GitHub Pages 使用限制](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)。
- [GitHub Pages 發布來源設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 圖片檔案核對清單

- `manus-storage/public/async-images/Bq9KepJL9PM5soo0YkbF4z/image-1.webp`
- `manus-storage/public/async-images/Bq9KepJL9PM5soo0YkbF4z/image-2.webp`
- `manus-storage/public/async-images/Bq9KepJL9PM5soo0YkbF4z/image-3.webp`
- `manus-storage/public/async-images/Bq9KepJL9PM5soo0YkbF4z/image-4.webp`
- `manus-storage/public/async-images/Bq9KepJL9PM5soo0YkbF4z/image-5.webp`
- `manus-storage/public/async-images/UZMYZuZWEXpyAzfS26kRty/image-1.webp`
- `manus-storage/public/async-images/UZMYZuZWEXpyAzfS26kRty/image-2.webp`
- `manus-storage/public/async-images/UZMYZuZWEXpyAzfS26kRty/image-3.webp`
- `manus-storage/public/async-images/UZMYZuZWEXpyAzfS26kRty/image-4.webp`
- `manus-storage/public/async-images/UZMYZuZWEXpyAzfS26kRty/image-5.webp`
- `manus-storage/public/async-images/h5rLFRXOTusXsB9MV5gxvy/image-1.webp`
- `manus-storage/public/async-images/h5rLFRXOTusXsB9MV5gxvy/image-2.webp`
- `manus-storage/public/async-images/h5rLFRXOTusXsB9MV5gxvy/image-3.webp`
- `manus-storage/public/async-images/h5rLFRXOTusXsB9MV5gxvy/image-4.webp`
- `manus-storage/public/async-images/h5rLFRXOTusXsB9MV5gxvy/image-5.webp`
