# 華語智慧備課系統｜TCFL Smart Prep Hub

本專案是可部署到 GitHub Pages 的靜態網站，首頁不包含姓名或學號。共 8 個獨立 HTML 工具，每個工具都能在瀏覽器內輸入資料、產生文字結果並複製。

## 檔案結構（請完整保留）
- `index.html`：首頁
- `style.css`：共用樣式
- `tools/`：8 個獨立工具頁面（不可只上傳 index.html）

## 正確部署到 GitHub Pages
1. 解壓縮 ZIP。
2. 開啟 GitHub Repository，將**解壓縮後資料夾裡面的內容**上傳到 Repository 根目錄。根目錄必須直接看到 `index.html`、`style.css` 和 `tools` 資料夾；不要把整個 `tcfl_smart_prep` 資料夾再包一層上傳。
3. 打開 **Settings → Pages**。
4. 在 **Build and deployment** 選 **Deploy from a branch**，Branch 選 `main`，資料夾選 `/(root)`，按 Save。
5. 等待 GitHub Pages 部署完成，再開啟 Pages 顯示的網址。
6. 測試首頁每一張卡片。工具頁面的檔案路徑應是 `你的 Pages 網址/tools/vocab.html` 等。
