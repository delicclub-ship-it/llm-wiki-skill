# Derived Index & Logging Protocol

## `_index.md` (Derived Cache)
- `_index.md` is a **cached catalog** generated from `.md` files and their YAML frontmatter.
- **Stale-check before trusting**: Compare the row count in `_index.md` against the actual `.md` file count in the directory. If they differ, rebuild `_index.md` from frontmatter before answering queries.
- Format each entry with: dual-link, one-line summary, tags, and updated date.

## `log.md` (Chronological Append-Only Log)
Use consistent parseable prefixes so Unix tools (`grep "^## \[" log.md | tail -10`) work cleanly:

```markdown
## [YYYY-MM-DD] init | Initialized <wiki-name>
## [YYYY-MM-DD] ingest | <Source Title>
## [YYYY-MM-DD] query | <Topic> (filed to wiki/...)
## [YYYY-MM-DD] lint | Checked N pages, fixed M issues
```
