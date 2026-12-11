# Ingestion Protocol

1. **Read source**: Inspect new files in `raw/` (never modify `raw/`).
2. **Discuss (Interactive Mode)**: Summarize key takeaways with the user and confirm emphasis if interactive ingest is enabled.
3. **Compile into `wiki/`**:
   - Write or update summary, concept, and entity pages.
   - Include YAML frontmatter (`title`, `summary`, `tags`, `created`, `updated`, `sources`).
   - Add dual-links: `[[slug|Name]] ([Name](../category/slug.md))`.
   - Flag contradictions with existing pages explicitly (`> [!WARNING] Contradicts ...`).
4. **Update navigation**: Refresh affected `_index.md` files and append `## [YYYY-MM-DD] ingest | <Title>` to `log.md`.
