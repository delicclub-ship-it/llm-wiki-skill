# LLM Wiki Skill for Claude Code

A Claude Code plugin and skill for building and maintaining persistent, LLM-compiled Markdown knowledge bases—structured after [nvk/llm-wiki](https://github.com/nvk/llm-wiki) and the [LLM Wiki](https://llm-wiki.net/) pattern.

## Architecture

```text
llm-wiki-skill/
├── .claude-plugin/
│   └── marketplace.json            # Claude Code marketplace manifest
└── claude-plugin/
    ├── .claude-plugin/
    │   └── plugin.json             # Plugin metadata
    ├── commands/
    │   ├── init.md                 # /wiki:init (runs pre-setup interview)
    │   ├── ingest.md               # /wiki:ingest
    │   └── lint.md                 # /wiki:lint
    └── skills/
        └── wiki-manager/
            ├── SKILL.md            # Core skill + Phase 0 Pre-Setup Interview
            └── references/
                ├── wiki-structure.md
                ├── indexing.md
                ├── ingestion.md
                └── linting.md
```

## Key Features

- **Phase 0 Pre-Setup Interview**: Asks 5 focused questions before creating files so your Hub (`HUB/topics/<name>/`) or local `.wiki/` layout, `schema.md`, and Obsidian conventions match your workflow.
- **3-Layer Knowledge Base**: Keeps `raw/` immutable while the agent compiles `wiki/` and maintains derived `_index.md` + append-only `log.md`.
- **Dual-Linking**: Uses `[[slug|Name]] ([Name](path))` so links work seamlessly in both Obsidian Graph View and Claude Code.
- **Core Workflows**: `Ingest` (with contradiction flagging), `Query` (wiki-first with honest gaps), and `Lint` (index sync, broken links, orphans, stale claims).

## Installation

### Option 1: Claude Code Plugin Marketplace (Recommended)
```bash
claude plugin marketplace add delicclub-ship-it/llm-wiki-skill
claude plugin install wiki@llm-wiki-skill
```

### Option 2: Manual Skill Install
```bash
git clone https://github.com/delicclub-ship-it/llm-wiki-skill.git
mkdir -p ~/.claude/skills
cp -r llm-wiki-skill/claude-plugin/skills/wiki-manager ~/.claude/skills/
```

## Usage

In Claude Code:
- `/wiki:init` or `"Help me set up a new LLM Wiki"` (starts the 5-question setup interview)
- `/wiki:ingest <file-or-url>`
- `/wiki:lint`
- `"Query the wiki about <topic>"`

## Credits

Architecture and conventions inspired by [nvk/llm-wiki](https://github.com/nvk/llm-wiki) and Andrej Karpathy's LLM Wiki pattern.

## License

MIT
