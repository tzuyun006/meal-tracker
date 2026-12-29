# CareLife｜銀齡生活紀錄平台

可部署到 GitHub Pages 的手機優先靜態網站。功能包含今日總覽、飲食紀錄、飲水紀錄、活動紀錄、生活狀態與歷史紀錄。

## 部署方式
1. 將 `index.html`、`style.css`、`script.js`、`README.md` 上傳至 GitHub repository 根目錄。
2. 進入 **Settings → Pages**。
3. Build and deployment 選 **Deploy from a branch**。
4. Branch 選 `main`，資料夾選 `/ (root)`，按 **Save**。
5. 等待 GitHub Pages 部署完成，再開啟頁面提供的網址。

## 本機保存與備份
- 文字紀錄與照片資料保存在目前瀏覽器的 LocalStorage（照片以 Data URL 儲存）。
- 不會自動同步到其他裝置，也不會上傳至 GitHub。
- 請定期使用右上角「匯出備份」下載 JSON 檔。此初版提供匯出，尚未提供匯入功能。
- 清除瀏覽器網站資料或更換瀏覽器可能造成資料遺失。照片較多時請注意瀏覽器儲存空間限制。

## 隱私與限制
請使用虛構資料展示，不要輸入可識別真實長者身分的個資、病歷或敏感照護資訊。本網站僅供學習及日常紀錄示範，不提供醫療診斷、治療、風險預測或緊急通報。本機保存不等於加密或多人權限控管。
