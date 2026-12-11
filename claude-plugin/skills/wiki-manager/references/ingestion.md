# 資料入庫編譯流程（Ingestion）

1. **讀取原始檔**：檢視 `raw/` 中新增或尚未編譯的檔案（嚴禁修改 `raw/`）。
2. **重點確認（互動模式）**：若用戶偏好互動入庫，先簡要列出重點並確認要強調的面向。
3. **編譯寫入 `wiki/`**：
   - 建立或更新摘要頁、概念頁與實體頁。
   - 加上完整 YAML frontmatter（`title`、`summary`、`tags`、`created`、`updated`、`sources`）。
   - 使用雙重連結格式：`[[slug|名稱]] ([名稱](../category/slug.md))`。
   - 若新資料與既有頁面有衝突，必須明確標註（例如 `> [!WARNING] 與 [[...]] 的舊說法矛盾`）。
4. **更新導航**：更新相關 `_index.md`，並在 `log.md` 追加 `## [YYYY-MM-DD] ingest | <標題>`。
