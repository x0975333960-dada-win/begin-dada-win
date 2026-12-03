# begin.dada-win.com｜給 AI 編輯工具（Google Antigravity 等）的規則

這個 repo 是「2027 小一新生招生頁」的**已建置靜態網站**，由 GitHub Pages 從 `main` 分支根目錄發布到 https://begin.dada-win.com/ 。
推上 `main` 後約 1 分鐘生效。

## 最常見的工作：修改分校、課程、聯絡時段、來源選項

**只改 `form-config.json`，不要改其他檔案。**

- 網站每次開啟都會讀這個檔案，產生報名表的分校下拉與課程選項。
- Google 表單「MARU 與獅子丸｜兒童科學體驗課免費報名」掛著 Apps Script，每小時讀同一個檔案，把表單選項改成一樣（表單擁有者也可在表單編輯畫面按「網站同步 → 立即同步」）。

### 欄位說明

| 欄位 | 意義 |
| --- | --- |
| `branches[].label` | 網站上顯示的分校名稱，例如「麻豆分校」 |
| `branches[].formValue` | Google 表單上的選項文字，例如「麻豆」；網站送出的就是這個值 |
| `courses[].label` / `formValue` | 同上，課程 |
| `contactTimes` | 表單「方便接電話的時段」選項（網站不顯示） |
| `sources` | 表單「從哪裡知道」選項；**必須包含 `websiteSource` 的值** |
| `websiteSource` | 網站送出時自動填的來源，目前是「招生網頁」 |
| `consent` | 個資同意選項文字 |
| `fields` | 每題在 Google 表單的題目編號（entry.xxx）|
| `formId` | Google 表單的發布 ID |
| `updatedAt` | 修改日期，每次改動請更新 |

### 必須遵守

1. `form-config.json` 必須是**合法 JSON**（雙引號、最後一項後面不能有逗號）。格式錯誤時網站會改用內建舊選項，表單同步會停止並寄信通知。
2. **不要修改 `fields` 和 `formId`**，除非 Google 表單的題目被刪除重建（題目編號會變）。
3. 每個清單至少 1 項、不可重複、最多 30 項。
4. `sources` 必須包含 `websiteSource` 的值。
5. 分校的 `formValue` 改了之後，**分校櫃台的 QR Code 要重新產生**（QR 會預先帶入分校選項）。
6. 新增選項的時間差：網站會立刻顯示新選項，但表單要等同步後才有。**改完請到表單按「立即同步」**，否則這段時間選新選項的報名會被 Google 拒收。

## 不要做的事

- 不要直接修改 `assets/` 裡的 JS／CSS（那是建置產物，原始碼在本機 `03_網站原始碼`）。
- 不要修改 `CNAME`（網域設定）、`.nojekyll`。
- 不要提交任何家長或學生的個人資料、密碼、API 金鑰。
- 頁面文字、版面的修改請在原始碼 `03_網站原始碼/client/src/pages/EnrollHome.tsx` 進行，再執行 `npx vite build -c vite.begin.config.ts`，把 `dist/begin` 的內容放到本 repo。

## 修改後的檢查

1. 打開 https://begin.dada-win.com/ ，報名區的分校下拉與課程選項是新的。
2. 表單編輯畫面「網站同步 → 只檢查不修改」，確認顯示「已一致」或預期的變更。
3. 用手機實際送出一筆測試，確認表單「回覆」有收到，再刪掉測試資料。
