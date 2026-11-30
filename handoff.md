# handoff.md｜交接紀錄

## 最後更新
- **日期**：2026-11-30 15:50（UTC+8）
- **狀態**：已完成 V4 課程教材與互動工具開發，並通過 **Codex CLI 依 2025–2026 六場師培精華筆記標準之獨立審核與修訂**；本機／私人資料夾同步完成 **v4.1 定稿版** 申請書與協議書暨開課計畫 `.docx`（不含任何個人資訊的公開課程包將同步推送至 `origin/main`）。

## 本次完成項目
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
1. **申請送件與請款作業**：請校方於私人資料夾開啟兩份 `v4.1_20261130定稿版.docx` 確認用印後依官方時程送件；核可後於 **115 年 12 月 20 日前**檢具 50,000 元收據與電子檔請款。
2. **開課前教師備課準備**：
   - 115 年 12 月採購啟用軟體授權並完成 3 個工作站帳密設定；課前發放家長分項同意書。
   - 第 3 堂前備妥校園動物與生活美感圖片卡；第 3 堂課後先將學生 Logo 手繪稿向量化供第 4 堂雷雕；第 5 堂前於 Tinkercad 建立公版浮雕徽章模板。
3. **GitHub Pages 展示（選用）**：若後續希望將 [`tools/chongxi-ai-nursery-toolkit.html`](./tools/chongxi-ai-nursery-toolkit.html) 與 [`materials/worksheets/all-worksheets-a4.html`](./materials/worksheets/all-worksheets-a4.html) 公開網址化供教室平板開啟，可設定 GitHub Pages 部署。
