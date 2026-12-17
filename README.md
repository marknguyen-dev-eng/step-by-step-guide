# Step-by-Step Guide (`step-by-step-guide`)

一個專為 **Google Antigravity**（同時相容標準 `SKILL.md` 格式的 AI 代理工具）打造的通用「一步步實戰帶做」Plugin。  
A general-purpose step-by-step coaching plugin for **Google Antigravity** (and any `SKILL.md`-compatible AI agent).

---

## 核心特色 / Key Features

- **先出大綱，逐節推進（Roadmap → Chunked Sections）**：開頭先列出 3–7 個清晰階段的全貌，每次只展開當前章節的 2–4 個相連細動作，不會一次文字洗版。
- **純導師＋唯讀輔助（Hands-On Learning, Read-Only Assist）**：所有改檔與寫入操作都由你親手完成，AI 不搶做；必要時僅做唯讀檢查協助核對進度或定位報錯（除非你明確要求代勞）。
- **實戰精簡＋明確驗收點（Actionable + Clear Checkpoints）**：每節只講一句原因、具體操作步驟與「見到什麼結果才算成功」的檢查點。
- **卡關即時排障（Direct Troubleshooting）**：貼出報錯後直接定位根因並提供最小修復步驟，修好即接回原進度。
- **完成後重溫清單（Wrap-Up Cheatsheet）**：全部完成後附 5–10 行精簡速查卡，方便日後翻查。
- **精準觸發不誤傷（Intent-Scoped Trigger）**：只在你明確說「教我做」「一步步帶我完成」「walk me through」或點名此 Skill 時啟用；平時直接委派任務不受影響。

---

## 安裝方式 / Installation

### 1. Antigravity CLI 一鍵安裝（推薦）

```bash
agy plugin install https://github.com/marknguyen-dev-eng/step-by-step-guide
```

### 2. 手動安裝（Standalone Skill）

複製 `skills/step-by-step-guide` 資料夾至你的全域 Skills 目錄即可生效：

```bash
mkdir -p ~/.gemini/config/skills
cp -R skills/step-by-step-guide ~/.gemini/config/skills/
```

> **專案／團隊共用**：亦可將 `skills/step-by-step-guide` 放進專案根目錄的 `.agents/skills/` 並提交至 Git。

---

## 使用範例 / Usage Examples

安裝後，直接用自然語言開啟帶做模式即可：

- 「教我一步步設定 Git 並推送第一個專案到 GitHub」
- 「我想自己學用 Docker，帶我一步步跑起第一個 container」
- 「用 `step-by-step-guide` 帶我設定這台機器的開發環境」
- `"Walk me through building a small Python CLI tool step by step"`

---

## 目錄結構 / Repository Layout

```text
step-by-step-guide/
├── plugin.json
├── README.md
├── LICENSE
├── assets/
│   └── logo.svg
└── skills/
    └── step-by-step-guide/
        └── SKILL.md
```

## License

MIT
