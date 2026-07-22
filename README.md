# 100BB 翻前訓練器

依照 `100BB 翻前策略.xlsx` 內嵌的策略矩陣製作，支援 UTG、HJ、CO、BTN、SB、BB 六個位置，以及所有原始表格中的翻前情境。

## 使用方式

直接以瀏覽器開啟 `index.html` 即可使用。選擇位置與情境後，按「開始新題」進行測驗；右側圖表可放大查看。

## GitHub Pages 部署

1. 在 GitHub 建立一個 repository。
2. 將此資料夾內的檔案上傳到 `main` 分支。
3. 在 repository 的 **Settings → Pages**，選擇 **Deploy from a branch**、`main` 與 `/ (root)`。
4. 儲存後等待 GitHub Pages 建置完成，即可取得網頁網址。

本專案不需要 Node.js、後端或資料庫；所有資料都在靜態檔案中。
