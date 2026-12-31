# {{PROJECT_NAME}} — 專案知識管理庫

> 歡迎使用 **{{PROJECT_NAME}}** 專案知識庫！本 Vault 是專案的「長期記憶核心、架構儀表板與跨資源指揮中樞」。

---

## 🧭 架構導覽圖

```mermaid
graph TD
    Home["🏠 專案首頁"] --> Active["⚡ 日常動態看板"]
    Home --> LongTerm["🏛️ 長期記憶 Context"]
    Home --> Templates["📄 標準模板庫"]
    Home --> Tools["🛠️ 專案工具與原始檔"]
    Home --> Repos["🔗 關聯資源清單"]

    Active --> T1["📋 待辦清單"]
    Active --> T2["📝 每日工作日誌"]
    Active --> T3["🗺️ 專案功能索引"]

    LongTerm --> MOC["🏛️ 長期記憶 Master MOC"]
    LongTerm --> C1["💡 決策紀錄 ADR"]
    LongTerm --> C4["⚙️ 工作流與部署規範"]

    Templates --> TPL["📁 _docs/_templates"]
    Tools --> Raw["📥 _raw_documents 原始檔"]
    Tools --> PyTools["🐍 _tools 零依賴工具庫"]
```

### ⚡ 快速跳轉連結

| 分區 | 核心文件 |
| :--- | :--- |
| **日常動態 (Active)** | [📋 待辦清單](./_docs/待辦.md) ｜ [📝 每日工作日誌](./_docs/工作日誌.md) ｜ [🗺️ 專案功能索引](./_docs/專案索引.md) |
| **長期記憶 (Context)** | [🏛️ 長期記憶 Master MOC](./_docs/context/00_長期記憶導覽索引.md) ｜ [💡 決策紀錄 ADR](./_docs/context/01_規劃與計畫/決策紀錄.md) ｜ [⚙️ 工作流與部署規範](./_docs/context/04_維運與部署/工作流管理議題.md) |
| **模板與工具** | [📄 模板目錄](./_docs/_templates/) ｜ [🛠️ 輕量級工具庫](./_tools/README.md) ｜ [📥 原始規格文檔池](./_docs/_raw_documents/README.md) |

---

## 📌 專案基本資訊

- **專案代號**：`{{PROJECT_KEY}}`
- **專案模式**：{{PROJECT_MODE_LABEL}}
- **負責人**：`{{AUTHOR}}`
- **模板版本**：`v2.4.1`（[📝 版本異動說明](./版本異動說明.md)）
- **專案使用指南**：[📖 如何使用本專案樣版](./專案使用指南.md)
- **架構開發歷程**：[📜 專案知識庫開發歷程與架構演進](./專案知識庫開發歷程.md)
- **AI 助手設定檔**：[🤖 CLAUDE.md](./CLAUDE.md)

---

## 🔗 關聯資源清單 (Associated Resources)

{{REPO_TABLE_MARKDOWN}}

---

## 🗂️ 目錄結構說明

- `_docs/`：日常高頻維護檔案（[待辦.md](./_docs/待辦.md)、[工作日誌.md](./_docs/工作日誌.md)、[專案索引.md](./_docs/專案索引.md)）。
- `_docs/_raw_documents/`：原始規格文檔進駐池（Word / Excel / PDF 等非結構化輸入源）。
- `_docs/_templates/`：領域專屬標準空白模板（已依專案模式自動裁剪）。
- `_docs/context/`：專案生命週期四大核心板塊：
  1. `01_規劃與計畫/`：架構／專案計畫與決策紀錄（`決策紀錄.md`）。
  2. `02_技術研究與分析/`：技術選型、市場／文獻研究、相容性分析與模式庫。
  3. `03_工作紀錄與驗證/`：階段驗收、UAT 測試報告、實驗驗證與成果復盤。
  4. `04_維運與部署/`：部署 SOP、工作流規範、環境檢驗與安全清單。
- `_tools/`：零依賴 Python 工具庫（Word/Excel 萃取、健康探測、部署範本）。
