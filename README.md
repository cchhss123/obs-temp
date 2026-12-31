# 🧠 obs-temp — 跨領域 Obsidian 專案知識庫樣版

![Version](https://img.shields.io/badge/version-v2.4.1-blue)
![Domains](https://img.shields.io/badge/domains-Software%20%7C%20Business%20%7C%20Research%20%7C%20Infra-brightgreen)
![Obsidian](https://img.shields.io/badge/Obsidian-Vault%20Template-7C3AED)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B%20%7C%207%2B-5391FE)

> **`obs-temp`** 是一套開箱即用的 **Obsidian + AI 協作專案知識管理樣版**。透過「**雙庫解耦 × Hub-and-Spoke 雙層架構 × 跨領域多態裁剪**」，讓每一個新專案只需一行指令，即可建立具備長期記憶、ADR 決策軌跡、領域專屬模板與 AI 助手規範的標準知識庫。

---

## 🏗️ 核心架構總覽

```mermaid
graph LR
    Template["📦 obs-temp 樣版倉庫"] -->|"init-new-project.ps1"| Vault["🧠 obs-專案知識庫 (Spoke)"]

    Vault --> Active["⚡ 日常動態看板<br/>待辦 / 日誌 / 索引"]
    Vault --> Context["🏛️ 長期記憶 Context<br/>規劃 / 研究 / 驗證 / 維運"]
    Vault --> AI["🤖 領域專屬 CLAUDE.md<br/>AI 協作記憶與指令庫"]
    Vault --> Tools["🛠️ _tools 與 _raw_documents<br/>Office 萃取 / 健康探測"]

    Vault -.->|"雙向彙整"| Hub["🛸 總管理駕駛艙 (Hub)<br/>workIdeax / obs-and"]
    Vault -.->|"雙庫解耦"| External["🔗 實體資源庫<br/>Git / 雲端平台 / 數據集"]
```

---

## ✨ 四大領域多態支援 (`-Mode`)

執行 [init-new-project.ps1](./init-new-project.ps1) 時，系統會依據 `-Mode` 自動套用專屬 AI 設定檔（`CLAUDE_*.md`）、生成對應資源關聯表，並**精準裁剪**非相關領域模板：

| 領域 | 支援 `-Mode` 值（含容錯別名） | 專屬 AI 大腦 | 核心模板庫 | 適用場景 |
| :--- | :--- | :--- | :--- | :--- |
| **🌱 軟體工程** | `SoftwareGreenField` (`GreenField`)<br/>`SoftwareLegacy` (`LegacyModule`) | [CLAUDE.md](./CLAUDE.md) | `_docs/_templates/` + `workflows/` + `patterns/` | 全新系統開發、既有系統擴充、多 Repo 協同重構 |
| **💼 商業管理** | `Business`<br/>`BusinessMarket` (`business-market`) | [CLAUDE_Business.md](./CLAUDE_Business.md) | `_docs/_templates/business/` (7 份) | 營運企劃、OKR 追蹤、競品分析、品牌出海 GTM |
| **🎓 學術研究** | `Research` (`research`) | [CLAUDE_Research.md](./CLAUDE_Research.md) | `_docs/_templates/research/` (5 份) | 論文計畫、文獻評析、實驗變因日誌、期刊投稿 |
| **🛠️ 基礎設施** | `Infrastructure` (`infra`, `devops`, `infradevops`) | [CLAUDE_Infrastructure.md](./CLAUDE_Infrastructure.md) | `_docs/_templates/infra/` (4 份) + `patterns/` | 雲端架構 (GCP/Cloudflare)、高併發拓撲、主機維運與資安弱掃 |

---

## 🚀 快速開始（一鍵開箱）

### 方式 A：PowerShell 一鍵開箱（Windows）

在 PowerShell 切換至本樣版目錄，執行 `init-new-project.ps1` 即可自動生成 `D:\_obs\obs-<ProjectKey>`（並自動將 [README.template.md](./README.template.md) 轉換為新專案首頁 `README.md`）：

```powershell
cd D:\_obs\obs-temp

# 1. 軟體工程（全新專案，預設 SoftwareGreenField）
.\init-new-project.ps1 -ProjectKey "crm-v2" -ProjectName "新世代 CRM 系統"

# 2. 軟體工程（多倉庫語意化綁定 -RepoMap）
.\init-new-project.ps1 `
    -ProjectKey "erp-portal" `
    -ProjectName "企業費用報支系統" `
    -Mode "SoftwareLegacy" `
    -RepoMap @{
        "後端 API" = "D:\_giti3\erp_backend";
        "前端 Web" = "D:\_giti3\erp_frontend"
    }

# 3. 商業管理 / 市場出海
.\init-new-project.ps1 -ProjectKey "apac-gtm" -ProjectName "亞太品牌出海專案" -Mode "business-market"

# 4. 學術研究
.\init-new-project.ps1 -ProjectKey "thesis-ai" -ProjectName "多模態深度學習研究" -Mode "Research"

# 5. 基礎設施與雲端維運
.\init-new-project.ps1 -ProjectKey "cloud-infra" -ProjectName "雲端高併發架構與維運" -Mode "infra"
```

### 方式 B：AI 輔助跨平台開箱（推薦給 Claude / Antigravity、Mac 或無 D 槽電腦）

1. 先建立一個統一的「知識庫根目錄」（例如 `D:\_obs`、`C:\_obs` 或 Mac 的 `~/obs`），用 **Claude / Antigravity** 開啟該目錄。
2. 請 AI 自動執行 `git clone https://github.com/cchhss123/obs-temp.git` 至根目錄下，再依 `obs-temp/init-new-project.ps1` 對應領域規則，於**同層根目錄**產生新知識庫（例如 `obs-thesis`），並保持母模板 `obs-temp` 原樣供日後重複使用。
3. 完整可直接複製貼上的 AI 對話範本，請見 [📖 專案使用指南](./專案使用指南.md) 第 2 節。

---

## 🗂️ 倉庫目錄結構

```text
obs-temp/
├── README.md                     # 本倉庫 GitHub 首頁說明
├── README.template.md            # 新專案首頁儀表板模板（開箱時自動轉為新專案 README.md）
├── init-new-project.ps1          # 一鍵開箱腳本（支援跨領域多態生成與自動裁剪）
├── CLAUDE.md                     # 軟體工程 AI 協作規範（預設）
├── CLAUDE_Business.md            # 商業管理領域 AI 規範變體
├── CLAUDE_Research.md            # 學術研究領域 AI 規範變體
├── CLAUDE_Infrastructure.md      # 基礎設施與維運領域 AI 規範變體
├── 專案使用指南.md                # 完整 SOP、Hub-and-Spoke 與多工作區協作手冊
├── 專案知識庫開發歷程.md           # 架構演進史與重大 ADR 決策紀錄
├── 版本異動說明.md                # Semantic Versioning 版本變更紀錄 (Changelog)
├── _tools/                       # 零依賴 Python 工具庫（Word/Excel 萃取、健康探測、部署範本）
└── _docs/
    ├── 待辦.md / 工作日誌.md / 專案索引.md
    ├── 選配體系使用指南.md         # 軟體工程進階選配模組說明
    ├── _raw_documents/           # 原始規格文檔進駐池
    ├── _templates/               # 核心與領域專屬模板（business / research / infra / optional）
    ├── workflows/                # 程式碼審查與 TDD 工作流
    └── context/                  # 長期記憶四大核心板塊
        ├── 00_長期記憶導覽索引.md
        ├── 01_規劃與計畫/
        ├── 02_技術研究與分析/
        ├── 03_工作紀錄與驗證/
        └── 04_維運與部署/
```

---

## 📚 核心文件導覽

- [📖 專案使用指南](./專案使用指南.md) — 設計哲學、開箱實戰、Antigravity 多工作區協作與 SOP
- [📝 版本異動說明 (v2.4.1)](./版本異動說明.md) — 歷代版本功能新增、架構重構與資安強化紀錄
- [📜 專案知識庫開發歷程](./專案知識庫開發歷程.md) — 系統演進脈絡、ADR 決策紀錄與反哺機制
- [🧩 進階選配體系使用指南](./_docs/選配體系使用指南.md) — 軟體工程 4 大選配模組與跨領域模板導引
- [🛠️ 輕量級工具庫說明](./_tools/README.md) — 純標準庫 Word/Excel 文字萃取與端點健康探測工具
- [📥 原始規格文檔池規範](./_docs/_raw_documents/README.md) — 非結構化檔案萃取至 Markdown 的標準流程
- [📄 新專案首頁模板](./README.template.md) — 開箱後生成的目標專案首頁儀表板結構
