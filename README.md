# LLM Wiki Skill for Claude Code

A Claude Code skill that turns your agent into a disciplined **LLM Wiki** maintainer—building a persistent, interlinked Markdown knowledge base (`raw/`, `wiki/`, `index.md`, `log.md`) instead of stateless RAG.

Inspired by the [LLM Wiki](https://llm-wiki.net/) pattern.

## Features

- **Pre-Setup Interview**: Asks 5 focused questions before initializing so your directory layout, `CLAUDE.md` / `AGENTS.md` schema, and Obsidian conventions fit your exact workflow.
- **3-Layer Architecture**: Keeps `raw/` immutable while the agent owns `wiki/` and maintains `index.md` + `log.md`.
- **Core Operations**: Supports `Ingest` (with contradiction flagging), `Query` (wiki-first synthesis), and `Lint` (broken links, orphans, stale claims).

## Installation

### Option 1: Using `skills` CLI
```bash
npx skills add delicclub-ship-it/llm-wiki-skill
```

### Option 2: Manual Install (Claude Code)
```bash
git clone https://github.com/delicclub-ship-it/llm-wiki-skill.git
mkdir -p ~/.claude/skills
cp -r llm-wiki-skill/skills/llm-wiki ~/.claude/skills/
```

For project-only usage, copy `skills/llm-wiki` into `.claude/skills/llm-wiki` inside your repository.

## Usage

In Claude Code, start a session and ask:
- `"Help me set up a new LLM Wiki"` (triggers the 5-question onboarding interview)
- `"Ingest the new file in raw/ into the wiki"`
- `"Query the wiki about <topic>"`
- `"Lint the wiki for broken links and contradictions"`

## License

MIT
