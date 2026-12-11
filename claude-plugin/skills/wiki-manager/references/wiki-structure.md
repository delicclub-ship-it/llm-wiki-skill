# Wiki Directory Structure

## Hub (`HUB/`)
Resolved from `~/.config/llm-wiki/config.json` (`hub_path`), falling back to `~/wiki/`.

```text
HUB/
├── wikis.json          # Registry of topic sub-wikis
├── _index.md           # Lists topic wikis with stats
├── log.md              # Global activity log
└── topics/
    └── <topic-slug>/   # Each topic is a self-contained wiki
```

## Topic Sub-Wiki (`HUB/topics/<topic-slug>/`) or Local (`.wiki/`)

```text
<wiki-root>/
├── _index.md           # Master derived index (stats, quick nav, recent changes)
├── config.md           # Title, scope, conventions
├── schema.md           # Topic-local vocabulary & page rules
├── log.md              # Append-only chronological log
├── inbox/              # Optional drop zone for unfiled items
├── raw/                # Immutable source material
│   ├── _index.md
│   ├── articles/
│   ├── papers/
│   └── assets/         # Downloaded images/attachments
└── wiki/               # LLM-compiled knowledge pages
    ├── _index.md
    ├── concepts/
    ├── entities/
    └── comparisons/
```
