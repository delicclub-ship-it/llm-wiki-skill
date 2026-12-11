# Linting & Health Check Protocol

Run a structured audit across `wiki/` and `raw/`:

1. **Index Sync**: Verify `_index.md` row counts match actual `.md` files.
2. **Broken Dual-Links**: Check that every `[[slug]]` and `[Name](path)` resolves to an existing file.
3. **Orphan Pages**: Identify `wiki/` pages with zero inbound links.
4. **Missing Frontmatter**: Flag pages missing `title`, `summary`, `tags`, or `updated`.
5. **Contradictions & Stale Claims**: Surface conflicting facts across pages or claims superseded by newer `raw/` sources.

Report findings concisely, apply fixes upon user confirmation, and append `## [YYYY-MM-DD] lint | ...` to `log.md`.
