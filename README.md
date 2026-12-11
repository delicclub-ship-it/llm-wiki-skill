# LLM Wiki Skill（Claude Code 中文版）

專為 **Claude Code** 設計的 **LLM Wiki** 外掛與技能包，參照 [nvk/llm-wiki](https://github.com/nvk/llm-wiki) 架構與 [LLM Wiki](https://llm-wiki.net/) 理念，讓 AI 代理幫你建立並持續維護結構化、可互連的 Markdown 知識庫（而非每次重新檢索的無狀態 RAG）。

- **官方網站**：[delicclub.ai](https://delicclub.ai)
- **OpenBot LLM Wiki 助手**：[OpenBot Marketplace（一鍵安裝）](https://openbot.run/agents/Hyl8fA_6asmCB5RofNzB6A)

## 專案架構

```text
llm-wiki-skill/
├── .claude-plugin/
│   └── marketplace.json            # Claude Code Marketplace 清單
└── claude-plugin/
    ├── .claude-plugin/
    │   └── plugin.json             # Plugin 中繼資料
    ├── commands/
    │   ├── init.md                 # /wiki:init（先進行建庫前訪談）
    │   ├── ingest.md               # /wiki:ingest（整理 raw/ 入庫）
    │   └── lint.md                 # /wiki:lint（知識庫健康體檢）
    └── skills/
        └── wiki-manager/
            ├── SKILL.md            # 核心技能規範與建庫前訪談流程
            └── references/
                ├── wiki-structure.md
                ├── indexing.md
                ├── ingestion.md
                └── linting.md
```

## 核心特色

- **Phase 0 建庫前訪談**：建立目錄前先問 5 條關鍵問題，根據你的領域、Obsidian 習慣與工作流度身訂造 `schema.md` 與目錄結構。
- **三層架構設計**：保持 `raw/` 原始資料不可變，由 AI 維護 `wiki/` 知識頁面，並同步更新衍生索引 `_index.md` 與時間日誌 `log.md`。
- **Obsidian + Claude 雙重連結**：採用 `[[slug|名稱]] ([名稱](路徑))` 格式，同時支援 Obsidian 圖譜檢視與 Claude Code 直接導航。
- **三大核心操作**：`Ingest`（入庫編譯並標註矛盾）、`Query`（優先查閱索引並誠實指出缺口）、`Lint`（檢查斷鏈、孤島頁面與過時內容）。

## 安裝方式

### 方式一：透過 Claude Code Plugin Marketplace（推薦）
```bash
claude plugin marketplace add delicclub-ship-it/llm-wiki-skill
claude plugin install wiki@llm-wiki-skill
```

### 方式二：手動安裝技能
```bash
git clone https://github.com/delicclub-ship-it/llm-wiki-skill.git
mkdir -p ~/.claude/skills
cp -r llm-wiki-skill/claude-plugin/skills/wiki-manager ~/.claude/skills/
```

如果只想在單一專案內使用，將 `claude-plugin/skills/wiki-manager` 複製到該專案的 `.claude/skills/wiki-manager` 即可。

### 方式三：直接於 OpenBot 安裝（免設定）
如果你使用 **OpenBot** 桌面端或自託管工作區，可直接點擊下方卡片前往 Marketplace 安裝我們做好的 **LLM Wiki 助手**：

<a href="https://openbot.run/agents/Hyl8fA_6asmCB5RofNzB6A">
  <img src="assets/openbot-llm-wiki-manager.jpg" alt="OpenBot LLM Wiki Manager" width="360" />
</a>

- 直接連結：https://openbot.run/agents/Hyl8fA_6asmCB5RofNzB6A

## 使用方式（起始指令說明）

### 透過 Plugin Marketplace 安裝（有完整斜線指令）
安裝完成後建議重開一個 Claude Code session，輸入 `/wiki:` 即可看到以下指令：

- **`/wiki:init`（起始指令）**：啟動 **Phase 0 建庫前 5 題訪談**，確認你的用途、Obsidian 習慣與目錄位置後再初始化 `raw/`、`wiki/`、`_index.md`、`log.md` 與 `schema.md`。
- **`/wiki:ingest <檔案或網址>`**：將 `raw/` 內的新資料編譯整理並寫入 `wiki/`。
- **`/wiki:lint`**：檢查斷裂連結、孤島頁面、過時內容與索引同步。
- **直接提問**：輸入 `「幫我查一下 Wiki 裡面關於 <主題> 的資料」` 即可優先查閱 `_index.md` 並附帶引用回答。

### 僅手動複製 `wiki-manager` 資料夾（無 `/wiki:*` 前綴指令）
若你只複製了 `claude-plugin/skills/wiki-manager` 到 `~/.claude/skills/`（未安裝整個 Plugin），請直接輸入 `/wiki-manager` 或用自然語言說：
- `「幫我建立一個新的 LLM Wiki」`（同樣會觸發 5 題建庫前訪談）

### 每週自動體檢排程（Weekly Lint）
建議為你的知識庫設定**每週一次**的自動體檢排程：

- **Claude Code**：在工作區內使用 `/schedule` 建立每週一次的排程任務（例如每周一早上），指令內容填寫：
  ```text
  執行 /wiki:lint，檢查 wiki/ 的斷裂連結、孤島頁面、過時內容與 _index.md 同步狀態，輸出精簡體檢報告待我確認，並於 log.md 記錄本次巡檢。
  ```
- **OpenBot（Routine 排程）**：在 OpenBot Agent 設定的 **Routines** 新增一個 **Weekly** 任務，填入相同提示詞即可每週自動巡檢。

## 作者與致謝

- 維護團隊：[delicclub.ai](https://delicclub.ai)
- 架構與核心設計參考自 [nvk/llm-wiki](https://github.com/nvk/llm-wiki) 與 Andrej Karpathy 的 LLM Wiki 概念。

## 授權條款

MIT
