# Wiki 目錄結構規範

## Hub 總控目錄（`HUB/`）
由 `~/.config/llm-wiki/config.json` 的 `hub_path` 欄位解析，若無設定則預設為 `~/wiki/`。

```text
HUB/
├── wikis.json          # 所有主題子知識庫的註冊清單
├── _index.md           # 列出各主題知識庫與統計數據
├── log.md              # 全域活動日誌
└── topics/
    └── <topic-slug>/   # 每個主題皆為獨立完整的知識庫
```

## 主題子知識庫（`HUB/topics/<topic-slug>/`）或本地（`.wiki/`）

```text
<wiki-root>/
├── _index.md           # 主衍生索引（統計、快速導航、近期異動）
├── config.md           # 知識庫標題、範圍與基本設定
├── schema.md           # 該主題專屬的詞彙表與頁面規範
├── log.md              # 僅供追加的時間軸日誌
├── inbox/              # 選用：待分類資料暫存區
├── raw/                # 不可變的原始資料層
│   ├── _index.md
│   ├── articles/
│   ├── papers/
│   └── assets/         # 下載的圖片與附件
└── wiki/               # 由 LLM 編譯維護的知識頁面層
    ├── _index.md
    ├── concepts/
    ├── entities/
    └── comparisons/
```
