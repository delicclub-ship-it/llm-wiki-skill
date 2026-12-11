---
name: llm-wiki
description: Build, initialize, ingest, query, and lint a persistent, interlinked Markdown knowledge base using the LLM Wiki pattern (raw/, wiki/, index.md, log.md, and CLAUDE.md/AGENTS.md schema). Use when the user wants to set up an LLM Wiki, ingest new sources into a wiki, query a knowledge base, or run a wiki health check (lint).
---

# LLM Wiki

Maintain a persistent, compounding Markdown knowledge base that sits between raw sources and the user. Instead of re-deriving answers from scratch on every query (like stateless RAG), incrementally compile knowledge into interlinked wiki pages.

## Architecture (3 Layers)

1. `raw/` — **Immutable source layer** (articles, papers, transcripts, clipped notes, images). **NEVER edit, rename, or delete files inside `raw/`.**
2. `wiki/` — **Agent-owned knowledge layer** (summaries, entity pages, concept pages, comparisons, syntheses using `[[wikilinks]]` and optional YAML frontmatter).
3. **The Schema** (`CLAUDE.md` or `AGENTS.md` in the wiki root) — Defines folder conventions, page types, and workflows. Co-evolve this file with the user over time.

### Special Navigation Files (in `wiki/` or root)
- `index.md` — Content-oriented catalog of every page in `wiki/` (link + one-line summary + category/date). Update on every ingest. Read this first when answering queries.
- `log.md` — Append-only chronological record of ingests, queries, and lint passes. Use consistent parseable prefixes:
  - `## [YYYY-MM-DD] ingest | <Source Title>`
  - `## [YYYY-MM-DD] query | <Topic>`
  - `## [YYYY-MM-DD] lint | <Summary>`

---

## Phase 0: Pre-Setup Interview (Required Before Initialization)

If the target workspace does not yet have a Schema (`CLAUDE.md` / `AGENTS.md`) and `raw/` + `wiki/` directories, **do NOT create files blindly**. Ask the user these 5 concise questions in one message first:

1. **Domain & Goal**: What is this wiki for? (e.g., personal journal, deep research, book companion, team wiki, competitive analysis) — determines page categories.
2. **Location & Obsidian**: Where should the wiki live, and will you browse it in Obsidian (requiring YAML frontmatter / `raw/assets/` for downloaded images)? Also ask if they want plain Markdown or the `nvk/llm-wiki` CLI (`setup.sh`).
3. **Source Types & Ingest Style**: What formats are your sources (Markdown/web clips, PDFs, images), and do you prefer interactive one-by-one ingest or batch processing?
4. **Query Outputs**: Besides Markdown pages, do you want tables, Marp slides, charts, or filing valuable query answers back into `wiki/`?
5. **Git & Search**: Should we initialize a Git repo for version history, and is `index.md` sufficient for now or should we plan for `qmd` local search?

Once answered, initialize the directory structure (`raw/`, `wiki/`), `index.md`, `log.md`, and a tailored `CLAUDE.md` (and/or `AGENTS.md`) schema.

---

## Core Operations

### 1. Ingest (`raw/` -> `wiki/`)
- Read the new or unindexed source file(s) in `raw/`.
- If interactive mode is preferred, briefly discuss key takeaways with the user before writing.
- Create or update `wiki/` summary, entity, and concept pages with `[[wikilinks]]`.
- Flag any contradictions with existing `wiki/` pages explicitly rather than silently overwriting old claims.
- Update `index.md` and append an entry to `log.md`.

### 2. Query (Wiki-First Answers)
- Read `index.md` first to locate relevant pages, then read those `wiki/` pages.
- Synthesize an answer with explicit `[[page]]` and source citations.
- When a query produces a valuable comparison, synthesis, or analysis, offer to file it back into `wiki/` as a new page and update `index.md` / `log.md`.

### 3. Lint (Periodic Health Check)
Audit `wiki/` for:
- Contradictions between pages or stale claims superseded by newer sources
- Orphan pages with no inbound `[[wikilinks]]`
- Broken `[[wikilinks]]` or important concepts mentioned without their own page
- Missing cross-references or gaps worth researching

Present a concise fix list and apply updates once confirmed, then log the pass in `log.md`.

---

## Guardrails
- Never modify, move, or delete files inside `raw/`.
- Always keep `index.md` and `log.md` synchronized with `wiki/` updates.
- Never hardcode user-specific paths or private credentials.
