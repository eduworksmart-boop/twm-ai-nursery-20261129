# handoff.md｜交接紀錄

## 最後更新
- **日期**：2026-12-01 11:38（UTC+8）
- **狀態**：已完成軟體採購核銷方案評估，以及《教育部 115 年第 1、2 次校園數位內容與教學軟體選購名單》比對；公開倉庫教材／工具維持 V4.1 定稿狀態。
- **Push 狀態**：尚未推送（`handoff.md` 待確認後 commit／push）
- **Obsidian 駕駛艙註記**：本機 iCloud Obsidian 目錄尚未指定單一對應資料夾（現存相近資料夾 `台灣大哥大基金會 AI 計畫` 與 `台灣大_youtube_AI苗圃陪跑計畫20261130`），暫以工作區外層 `專案工作流程.md` 留存完整紀錄，待確認後同步。

## 本次完成項目（2026-12-01）
1. **盤點三項雲端軟體之學校採購與統編發票核銷方案**：
   - 釐清 OpenAI 原廠個人 Plus 版（僅月繳、無國內三聯式發票）不符公立小學核銷痛點，整理兩大實務替代路徑：
     - **方案 A（建議）**：改採 **ChatGPT Business（原 Team）Standard 年繳 3 席**（剛好符合預算編列之 USD 20/席/月 × 12月 × 3席 ＝ USD 720），並與 Typeless Pro、Padlet 統包由台灣合法資訊／AI 代購經銷商開立載明學校抬頭與統一編號之國內三聯式統一發票或電子發票證明聯。
     - **方案 B（備案）**：經校內會計室同意後，於官網購買 ChatGPT Business 年繳前先填妥 Tax ID（不可追溯），以官方商業 Invoice PDF ＋ 信用卡帳單 ＋ 經手人中文譯註辦理國外憑證核銷。
   - 彙整台灣可協助 AI 軟體代購開立統編發票之資訊廠商，以及 Padlet 授權教育經銷商名單供學校詢價。
2. **比對《教育部 115 年第 1 次（v2）／第 2 次校園數位內容與教學軟體選購名單》**：
   - **Padlet**：✅ 已收錄於第 2 次選購名單，產品序號 **`1152-0289`**（廠商：晶盛科技股份有限公司）。
   - **ChatGPT Plus / Business**：❌ 兩份名單皆無原廠方案，但盤點出可供校方評估之替代「學校共用版 GPT 平台」（如第 1 次名單 `1152-0126`、`1152-0159`、`1152-0160` 與第 2 次名單 `1152-0324` 等；若改用替代平台須先向贊助基金會報備同意）。
   - **Typeless Pro**：❌ 兩份名單皆未收錄。

## 前次完成項目（2026-11-30）
1. **依 V3/V4 定案規格調整開課計畫與經費架構（以組別計算、總計 50,000 元含稅）**：
   - 更新去識別化計畫書：[`plans/115學年度_重溪國小_AI苗圃陪跑計畫_開課計畫與經費表.md`](./plans/115學年度_重溪國小_AI苗圃陪跑計畫_開課計畫與經費表.md)（明確選定 **ChatGPT Plus 教師管理授權帳號 3 組 23,400 元 ＋ Typeless Pro 3 組 14,040 元 ＋ Padlet 1 組 3,900 元 ＋ 3D 列印耗材 3 組 4,860 元 ＋ 雷雕耗材 3 組 3,800 元 ＝ 50,000 元**，移除 `micro:bit`）。
   - 課程主軸定案為：**3D 列印與學校生態動物 Logo 模型設計 ＋ 雷雕底座 ＋ Typeless 語音輸入 ＋ AI 對話設計網頁 ＋ 來賓導覽簡報檔案**。
2. **建置並經 Codex CLI 審修第 1–10 堂教案、學習單與互動工具箱**：
   - 課程總覽與治理手冊：[`materials/00-curriculum-overview.md`](./materials/00-curriculum-overview.md)（補齊未滿 13 歲不自建帳號治理、3 個教師管理工作站＋兩人一輪角色輪替、家長分項同意書、12 個月訂閱延續說明與單一主題開新對話規則）。
   - 第 1–10 堂 60 分鐘教案：[`materials/lessons/lesson-01.md`](./materials/lessons/lesson-01.md) ～ [`lesson-10.md`](./materials/lessons/lesson-10.md)（全數補齊四維評量檢核表、任務紅綠燈、雙層鷹架、生活美感觀察、同理訪談＋HMW、60 分鐘務實切割及五要素 Prompt）。
   - 學生學習單 01–06（A4 一鍵列印版與文字版）：[`materials/worksheets/all-worksheets-a4.html`](./materials/worksheets/all-worksheets-a4.html)、[`materials/worksheets/worksheets-text.md`](./materials/worksheets/worksheets-text.md)。
   - 純前端免登入離線互動工具箱：[`tools/chongxi-ai-nursery-toolkit.html`](./tools/chongxi-ai-nursery-toolkit.html)（含課堂節奏計時器、牆頭草離線卡與使用宣言／完整五大創作公約、Logo／3D 結構顧問、美感網頁 PRD 與除錯句型庫、3 分鐘簡報架構器）。
3. **本機私人送審 Word 定稿產出（不納入公開 Repo）**：
   - 已於上層私人專案資料夾產出與本次定稿完全同步的 `v4.1_20261130定稿版.docx` 申請書暨申請表及贊助合作協議書暨開課計畫（含第 1–10 堂教案延伸表）。

## 下一步建議
1. **軟體採購詢價與會計確認**：向校內會計室確認憑證要求，並將 **Padlet（`1152-0289`）**、**ChatGPT Business（3 席年繳）** 與 **Typeless Pro（3 組年繳）** 向國內教育／AI 代購廠商索取含稅統包報價單；若細項金額因國內稅費微調或改用共用版平台，先以 Email 向基金會窗口確認。
2. **申請送件與請款作業**：請校方於私人資料夾開啟兩份 `v4.1_20261130定稿版.docx` 確認用印後依官方時程送件；核可後於 **115 年 12 月 20 日前**檢具 50,000 元收據與電子檔請款。
3. **開課前教師備課準備**：
   - 115 年 12 月採購啟用軟體授權並完成 3 個工作站帳密設定；課前發放家長分項同意書。
   - 第 3 堂前備妥校園動物與生活美感圖片卡；第 3 堂課後先將學生 Logo 手繪稿向量化供第 4 堂雷雕；第 5 堂前於 Tinkercad 建立公版浮雕徽章模板。
4. **GitHub Pages 展示（選用）**：若後續希望將 [`tools/chongxi-ai-nursery-toolkit.html`](./tools/chongxi-ai-nursery-toolkit.html) 與 [`materials/worksheets/all-worksheets-a4.html`](./materials/worksheets/all-worksheets-a4.html) 公開網址化供教室平板開啟，可設定 GitHub Pages 部署。
