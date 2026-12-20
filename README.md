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

### 為什麼會看到 404？
最常見原因是只上傳首頁、沒有上傳 `tools/` 資料夾，或把檔案多包了一層資料夾。請確認 GitHub Repository 根目錄直接有 `index.html`、`style.css`、`tools/`。如果 Pages 網址本身包含專案名稱（例如 `/final/`），相對連結會自動接在該路徑下，不需要把連結寫死成個人網址。

## 工具功能與限制
- 生詞簡報提示詞、語法簡報提示詞、圖像／影片生成提示詞、Information Gap 雙人工作單、漢字部件／形聲字族譜、聲調變調提示、近義詞辨析：在本機頁面生成可複製的教學草稿或練習內容。
- 教材比對與超綱詞檢視：提供文本初步統計與詞彙整理，並連結官方 TBCL 資料供核對；尚未串接官方資料庫 API，因此不會冒稱每個詞的分級都已由官方資料確認。
- 聲調工具以規則式方式提示常見變調，不是聲學分析或自動語音辨識。
- 所有工具都是獨立 HTML，適用靜態 GitHub Pages，不需要 Python 或伺服器。
