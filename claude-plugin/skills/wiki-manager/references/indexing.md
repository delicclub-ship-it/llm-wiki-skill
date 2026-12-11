# 衍生索引與日誌協議

## `_index.md`（衍生快取目錄）
- `_index.md` 是從 `.md` 檔案與 YAML frontmatter 自動整理的**快取目錄**。
- **使用前先做過期檢查（Stale-check）**：比對 `_index.md` 中的條目行數與目錄內實際 `.md` 檔案數；若不一致，先依 frontmatter 重建 `_index.md` 再進行查詢。
- 每個條目應包含：雙重連結、一句話摘要、標籤與更新日期。

## `log.md`（時間軸日誌）
使用統一前綴，方便用 Unix 指令快速檢索（例如 `grep "^## \[" log.md | tail -10`）：

```markdown
## [YYYY-MM-DD] init | 初始化 <wiki-name>
## [YYYY-MM-DD] ingest | <來源標題>
## [YYYY-MM-DD] query | <查詢主題>（已收錄至 wiki/...）
## [YYYY-MM-DD] lint | 檢查 N 頁，修正 M 項問題
```
