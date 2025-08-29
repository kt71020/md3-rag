# RAG 知識庫寫作規範（for Cursor/Claude）

> 本文件規範 `kb/**/*.md` 的**檔名命名、目錄分層、frontmatter schema、正文結構、語言與風格、lint 檢查項、範例模板**，以支援「讀 kb/\*.md → 切塊 → 嵌入 → 寫入 pgvector」的 ingest 流程。

## 1) 目錄與命名

- 根目錄：`kb/`
- 建議分層（可擇一或混合）
  - 依產品/模組：`kb/MD3/...`、`kb/IoT-Gateway/...`
  - 依類型：`howto/ | faq/ | process/ | script/`
  - 依受眾：`end-user/ | dev/ | ops/ | admin/`
- 檔名：全部小寫、以**類型前綴**開頭（便於肉眼辨識）
  - `howto-*.md`, `faq-*.md`, `process-*.md`, `script-*.md`
  - 允許中文檔名，但**必須**在 frontmatter 提供 `id` 與 `title`。
- 範例：

```
kb/
 ├─ MD3/
 │  ├─ howto/howto-create-group.md
 │  ├─ faq/faq-refund-deadline.md
 │  └─ process/process-refund.md
 └─ IoT-Gateway/
    └─ script/script-firewall-block.md
```

## 2) Frontmatter（必填）Schema

所有 `*.md` 檔案頂部**必須**含有 YAML frontmatter：

```yaml
---
id: <必填，唯一 slug 或短 UUID>
type: <必填，howto | faq | process | script>
product: <必填，例：MD3 或 IoT-Gateway>
locale: <必填，例：zh-TW 或 en-US>
audience: <必填，例：end-user | dev | ops | admin>
tags: [至少1個，短詞] # 例：[refund, policy, flow]
updated_at: YYYY-MM-DD # ISO日期，修改內容即更新
title: <必填，清楚的人類可讀標題>
---
```

### JSON Schema（供工具驗證）

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": [
    "id",
    "type",
    "product",
    "locale",
    "audience",
    "tags",
    "updated_at",
    "title"
  ],
  "properties": {
    "id": { "type": "string", "minLength": 3, "maxLength": 64 },
    "type": { "type": "string", "enum": ["howto", "faq", "process", "script"] },
    "product": { "type": "string", "minLength": 1 },
    "locale": { "type": "string", "pattern": "^[a-z]{2}-[A-Z]{2}$" },
    "audience": { "type": "string", "enum": ["end-user", "dev", "ops", "admin"] },
    "tags": {
      "type": "array",
      "minItems": 1,
      "items": { "type": "string", "minLength": 1 }
    },
    "updated_at": { "type": "string", "pattern": "^d{4}-d{2}-d{2}$" },
    "title": { "type": "string", "minLength": 2, "maxLength": 120 }
  },
  "additionalProperties": true
}
```

## 3) 正文結構（依 type）

### (A) howto

- 目的：一步步操作教學；以「使用者任務」為導向
- 推薦章節：
  - `# 步驟說明`
  - `# 注意事項`
  - `# 常見錯誤與排解（可選）`

**範例**

```markdown
---
id: howto-create-group
type: howto
product: MD3
locale: zh-TW
audience: end-user
tags: [group, order, tutorial]
updated_at: 2025-08-27
title: 如何建立群組訂單
---

# 步驟說明

1. 登入系統
2. 前往「群組訂單」
3. 點選「建立新訂單」
4. 填寫群組名稱、截止時間、送達地點
5. 分享群組代碼給朋友

# 注意事項

- 截止時間前皆可修改訂單內容
- 截止後僅能查詢
```

### (B) faq

- 目的：快速問答；單檔只解一題（避免過長）
- 推薦章節：
  - `# 問題`
  - `# 答案`
  - `# 延伸閱讀（可選）`

**範例**

```markdown
---
id: faq-refund-deadline
type: faq
product: MD3
locale: zh-TW
audience: end-user
tags: [refund, policy, deadline]
updated_at: 2025-08-27
title: 超過退款期限怎麼辦？
---

# 問題

我已經超過退款時限，還能申請退款嗎？

# 答案

超過系統自動退款期限的訂單將轉由人工審查。  
請提供訂單編號與相關證明文件，由客服在 3 個工作日內回覆。
```

### (C) process

- 目的：流程規格；面向前台/後台/工程協作
- 推薦章節：
  - `# 流程階段`（1→N，含 SLA）
  - `# 角色/權限`
  - `# 例外處理`
  - `# 輸入/輸出`（可映射 API 欄位）
  - `# 風險與控管（可選）`

**範例**

```markdown
---
id: process-refund
type: process
product: MD3
locale: zh-TW
audience: end-user
tags: [refund, policy, flow]
updated_at: 2025-08-26
title: 退款流程（使用者端）
---

# 流程階段

1. 提出退款申請（App：訂單詳情 → 申請退款）
2. 後台審核（SLA：48 小時內）
3. 金流處理（3–7 個工作日）
4. 完成通知（App 推播 + Email）

# 角色/權限

- 申請者：訂單建立者或付款者
- 審核者：客服/營運（內部）

# 例外處理

- 超過可退款時限 → 轉人工審查
- 部分退款 → 需附理由與證明

# 輸入/輸出

- 輸入：訂單編號、退款原因、證明文件
- 輸出：審核結果、金流交易編號
```

### (D) script

- 目的：可執行腳本/程式片段；要安全、最小權限、可複製
- 推薦章節：
  - `# 描述`
  - `# 腳本`（對應語言 fenced code）
  - `# 變數與參數`（列出必填與預設值）
  - `# 注意事項/安全警示`

**範例**

```markdown
---
id: script-firewall-block
type: script
product: IoT-Gateway
locale: zh-TW
audience: dev
tags: [firewall, security, shell]
updated_at: 2025-08-27
title: 阻擋高風險 IP 的防火牆規則
---

# 描述

此腳本會將高風險 IP 名單套用至 OpenWrt 防火牆。

# 腳本

\`\`\`bash
#!/bin/sh
set -euo pipefail
BLOCKLIST="/etc/config/high_risk_ip.txt"

while read ip; do
[ -z "$ip" ] && continue
iptables -A INPUT -s "$ip" -j DROP
done < "$BLOCKLIST"
\`\`\`

# 變數與參數

- `BLOCKLIST`：IP 名單檔案路徑（每行一個 IP）

# 注意事項

- 需 root 權限
- 先行備份規則，並於 staging 測試
```

## 4) 語言與風格規範

- `locale: zh-TW` → 使用**繁體中文**、半形標點、阿拉伯數字。
- 標題層級：`#` 到 `###`，深度不宜超過 3。
- 列表使用 `-` 或數字清單，不混用。
- 句子短、指令明確；避免長段落與口語冗字。
- 介面文案請與 App/後台實際字彙一致（大小寫、全形/半形）。
- 程式碼區塊務必標註語言並可直接複製執行。

## 5) RAG 友善寫法

- **一檔一主題**；避免把多個不相干主題塞在同檔。
- 章節標題明確，便於切塊時保留 `section_path`。
- 表格與步驟前置**關鍵詞**（如「退款」、「審核」、「金流」），利於檢索。
- 避免過長：**正文 ≤ 3000 tokens**；過長請切檔。
- 更新內容請同步更新 `updated_at`，或交由 CI 自動覆蓋。

## 6) Lint/審查清單（提交前自檢）

- [ ] frontmatter 欄位齊全：`id/type/product/locale/audience/tags/updated_at/title`
- [ ] `type` 與**所在目錄**一致（或有意識偏離且已註記）
- [ ] 只有**一個主題**，標題與內容一致
- [ ] 段落層級清楚，章節命名標準化
- [ ] 程式碼可執行、參數清楚、無敏感憑證
- [ ] 字詞符合產品實際介面；無中英文混雜誤植
- [ ] tokens 預估不超標（建議 < 3000）；可視需要拆檔

## 7) Claude/Cursor 提示語（可貼到 Chat/Command）

**產生新 KB 檔（通用）**

```
你是技術寫作與RAG文件專家。請依下列 schema 與規範產生 md：

- 目錄：kb/<產品>/<類型>/<檔名>.md
- frontmatter：包含 id/type/product/locale/audience/tags/updated_at/title
- 正文：依類型使用對應章節
- 語言：zh-TW；簡潔、可檢索、易切塊

主題：<填入主題>
產品：<MD3 or IoT-Gateway>
類型：<howto | faq | process | script>
受眾：<end-user | dev | ops | admin>
關鍵詞(tags)：<逗號分隔>
```

**將長文拆為多檔**

```
請將以下長文切分為多個單一主題的 KB 檔案，每檔皆含 frontmatter，類型分別判定為 howto/faq/process/script，並依主題命名檔名：
<貼上長文>
```

**校對/補完 frontmatter**

```
請檢查並補齊以下 md 的 frontmatter 欄位與值（id/type/product/locale/audience/tags/updated_at/title），保持正文不變，僅修正 metadata：
<貼上內容>
```

## 8) 常見錯誤與修正建議

- **缺 frontmatter** → 加上完整 YAML，至少 8 欄位。
- **type/路徑不一致** → 二擇一修正；建議以 frontmatter 為準並調整目錄。
- **主題過多** → 依主題拆檔；維持檔案聚焦。
- **scripts 無安全性宣告** → 補 `set -euo pipefail`、參數檢查、風險說明。
- **更新未改 updated_at** → 立即更新為當日 ISO 日期。

## 9) 與 ingest 的對應（供作者知悉）

- Ingest 會遞迴讀取 `kb/**/*.md`，解析 frontmatter 與正文。
- 若缺 `type/product`，將嘗試從**路徑**推斷；仍缺則記錄為警告。
- 將存入 PostgreSQL（metadata + chunked content + embedding），`source_path/filename/slug/checksum` 會一併保存。
- 建議每 300–500 tokens 切塊，overlap 50–100。

---

**版本**：v1.0（2025-08-27）  
**維護者**：Docs Team @ MD3  
**變更紀錄**：新增四類型模板、前置 JSON Schema、寫作/審查清單、Claude 提示語

> 若你在 Cursor 內產檔，請以本規範為準；任何例外請在 PR 說明原因與後續維護策略。
