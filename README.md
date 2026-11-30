# 台灣大 AI 苗圃計畫（20261129）

本專案用於規劃與開發 **台灣大 AI 苗圃計畫** 的課程教材與教學工具。

## 專案架構

```text
twm-ai-nursery-20261129/
├── AGENTS.md         # 專案核心規範、開工/收工工作流與安全邊界
├── ANTIGRAVITY.md    # 精簡入口（指向 AGENTS.md）
├── README.md         # 專案說明文件
├── handoff.md        # 跨工作階段交接紀錄
├── .gitignore        # Git 忽略清單（排除機密與暫存檔）
├── docs/
│   └── curriculum-inventory-2025-2026.md  # 2025–2026 師培教材與計畫盤點基底
├── plans/
│   ├── 115學年度_重溪國小_AI苗圃陪跑計畫_開課計畫與經費表.md  # V3 定案去識別化版
│   └── 115學年度_重溪國小_AI苗圃陪跑計畫_贊助合作協議書暨開課計畫.docx
├── rdq/
│   └── RDQ-spec-twm-ai-nursery-plan-20261130.md  # RDQ 需求規格卡
├── materials/
│   ├── 00-curriculum-overview.md          # 全 10 堂課程設計總覽與教室實施手冊
│   ├── lessons/
│   │   └── lesson-01.md ~ lesson-10.md    # 第 1–10 堂 60 分鐘詳細教案與 Prompt
│   └── worksheets/
│       ├── all-worksheets-a4.html         # 6 頁 A4 一鍵列印學生學習單全集
│       └── worksheets-text.md             # 學習單 Markdown 文字原稿
└── tools/
    └── chongxi-ai-nursery-toolkit.html    # 純前端免登入課堂互動教學工具箱
```

## 關聯資源

- **GitHub Repository**（Public）：https://github.com/eduworksmart-boop/twm-ai-nursery-20261129
- **Google Drive 專案資料夾**：[台灣大AI苗莆計畫20261129](https://drive.google.com/drive/folders/1Ea4p1vZ6cVKoTtJvGFsOV91zTqYDVqcq)（內含 `專案工作流程.md` 與套表計畫書）
- **盤點參考筆記**：[`docs/curriculum-inventory-2025-2026.md`](./docs/curriculum-inventory-2025-2026.md)
- **115 學年度開課計畫書（V3 去識別化版）**：[`plans/115學年度_重溪國小_AI苗圃陪跑計畫_開課計畫與經費表.md`](./plans/115學年度_重溪國小_AI苗圃陪跑計畫_開課計畫與經費表.md)
- **第 1–10 堂教材總覽**：[`materials/00-curriculum-overview.md`](./materials/00-curriculum-overview.md)
- **課堂互動工具箱（純前端離線可用）**：[`tools/chongxi-ai-nursery-toolkit.html`](./tools/chongxi-ai-nursery-toolkit.html)

## 注意事項

- 本倉庫為 **公開（Public）Repository**，提交任何教材、範例或程式前，請務必確認不含 API Key、密碼或真實師生個資。
