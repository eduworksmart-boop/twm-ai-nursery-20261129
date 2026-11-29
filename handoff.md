# handoff.md｜交接紀錄

## 最後更新
- **日期**：2026-11-29
- **狀態**：已完成專案初始化與 **2025–2026 師培教材／計畫知識基底盤點**，待確認本次優先開發的課程教材或教學工具。

## 本次完成項目
1. **專案三層級初始化**：
   - 建立公開 GitHub Repo：`eduworksmart-boop/twm-ai-nursery-20261129`（分支 `main`，初始提交 `cf2022a`）。
   - 建立標準檔案：`AGENTS.md`、`ANTIGRAVITY.md`、`README.md`、`.gitignore`、`handoff.md`。
   - 於 Drive 資料夾 `台灣大AI苗莆計畫20261129` 建立 `專案工作流程.md`（ID: `1j5J2H4m2boPtpJVg7DDd0k7UTUb9tMfP`）。
2. **完成官方計畫與兩屆師培教材盤點**：
   - 讀取台灣大哥大基金會官網專頁（`68dcdff6-fdfe-44d4-9ed1-b88a15ee8968/20191213.120846.724`），整理申請補助機制、營隊時程與 7 部官方 YouTube 影片清單。
   - 盤點 **2025 年師培教材包**（`1W7_pE9FDpOfVOOmHxtzJbdSg_NxonHDg`）：王瓏玉老師、三師爸、方方老師共 3 份簡報 + 4 份學習單。
   - 盤點 **2026 年師培教材包**（`1qpH29XjHRedcjRiLNPObTY8zws1exy0K`）：林穎俊老師基礎課／進階課共 2 份簡報 + 14 頁學習單 + 6 件學生 AI Studio 成果連結。
   - 產出結構化知識基底文件：[`docs/curriculum-inventory-2025-2026.md`](./docs/curriculum-inventory-2025-2026.md)（已同步推送至 `origin/main`，Commit `74ad643`）。
3. **整理官方 7 部 YouTube 影片連結供 NotebookLM 匯入**：
   - 已擷取官網內嵌 7 部影片完整網址，交由使用者建立 NotebookLM 筆記本整合影片影音知識。

## 技術備忘（踩坑紀錄）
- **YouTube 雲端轉錄受阻**：雲端 VM 環境嘗試直接擷取官方頁面 7 部 YouTube 影片字幕／音訊時，遭遇 YouTube 雲端 IP 阻擋（`RequestBlocked` / `HTTP 403`）且影片無內建公開字幕。
- **NotebookLM 跨平台權限限制**：NotebookLM 筆記本屬於個人 Google 帳號登入權限且無外部外掛介面，雲端代理無法直接讀取；後續若要將筆記整合進專案，可先在 NotebookLM「匯出到 Google 文件（Export to Docs）」或直接貼上摘要內容。

## 下一步建議
1. 若已於 NotebookLM 完成 7 部影片摘要整理，可將內容匯出至 Google 文件（放入 `台灣大AI苗莆計畫20261129` 資料夾）或貼入對話，合併補充至 `docs/` 知識庫。
2. 決定本次（2026/11/29）專案核心產出方向（如：新場次課程／工作坊教材、教學互動工具／Web App、或跑一次 **RDQ 需求訪談** 產出規格卡）。
