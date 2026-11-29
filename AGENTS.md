# AGENTS.md｜台灣大 AI 苗圃計畫（20261129）

本文件為專案核心規範與環境約定（L1）。快速入口見 `ANTIGRAVITY.md`，跨工作階段進度交接見 `handoff.md`。

---

## 1. 專案基本資訊

- **專案名稱**：台灣大 AI 苗圃計畫（20261129）
- **用途定位**：課程教材設計與教學工具開發
- **GitHub Repository**：`eduworksmart-boop/twm-ai-nursery-20261129`（Public）
  - URL：https://github.com/eduworksmart-boop/twm-ai-nursery-20261129
- **預設分支**：`main`
- **Google Drive 專案資料夾**：`台灣大AI苗莆計畫20261129`
  - URL：https://drive.google.com/drive/folders/1Ea4p1vZ6cVKoTtJvGFsOV91zTqYDVqcq
  - Folder ID：`1Ea4p1vZ6cVKoTtJvGFsOV91zTqYDVqcq`
- **相關雲端參考資料夾**（唯讀參考）：`AI苗圃陪跑計畫_2026年教材包`
  - Folder ID：`1qpH29XjHRedcjRiLNPObTY8zws1exy0K`

> [!NOTE]
> Google Drive 資料夾名稱為 `台灣大AI苗莆計畫20261129`（「苗莆」為同音字），對外課程教材、文件標題與介面統一使用「**台灣大 AI 苗圃計畫**」。

---

## 2. 標準工作流（開工 / 收工）

### 開工標準步驟
1. 讀取 `AGENTS.md`、`ANTIGRAVITY.md`、`handoff.md`。
2. 讀取 Google Drive 專案資料夾內的 `專案工作流程.md`（專案駕駛艙筆記）。
3. 執行 `git status` 與 `git log -n 3 --oneline` 檢查代碼庫狀態。
4. 向使用者條列回報：目前進度、前次未竟事宜、本次建議下一步。
5. **安全禁令**：未經使用者確認前，嚴禁自動執行 `git pull`、`git commit` 或 `git push`。

### 收工標準步驟
1. **敏感資訊掃毒**：檢查本次所有異動檔案，確認無任何 API Key、Token、密碼或真實師生姓名／個資（**本專案為公開 Repo，務必嚴格把關**）。
2. **更新筆記與交接**：
   - 更新 Google Drive 專案資料夾中的 `專案工作流程.md`（完成事項、下一步、關鍵決策／踩坑）。
   - 日常進度交接寫入 `handoff.md`；僅在專案整體規範異動時才修改 `AGENTS.md`。
3. **精準檢查與暫存**：執行 `git status` 與 `git diff`，只使用 `git add <file>` 暫存本次任務實際修改的檔案（**嚴禁 `git add .`**）。
4. **確認後同步**：撰寫清楚的 Conventional Commit 訊息，經使用者確認後再執行 `commit` 與 `push`，並回報 Commit Hash。

---

## 3. 安全與開發約定

- **公開倉庫保護**：禁止提交 `.env`、憑證檔、私密金鑰或任何含學生／教師真實個資的檔案；範例資料一律去識別化。
- **目錄結構約定**：教材與教學工具後續依需求分資料夾管理（如 `docs/`、`materials/`、`tools/` 或 `src/`），保持 `README.md` 同步更新。
