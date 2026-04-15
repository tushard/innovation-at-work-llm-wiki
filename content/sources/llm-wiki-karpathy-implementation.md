---
title: "Building an LLM Wiki with Karpathy's Pattern"
type: source
created: 2026-04-14
updated: 2026-04-14
sources: [i-used-karpathy-s-llm-wiki-to-build-a-kn-5c3a4abf.md]
tags: [llm-wiki, karpathy, knowledge-management, cursor, obsidian, ai-agents, meta]
---

# Building an LLM Wiki with Karpathy's Pattern

A technical writer's walkthrough of implementing Andrej Karpathy's LLM Wiki concept using Cursor (AI code editor) and Obsidian, creating a self-maintaining personal knowledge base in ~30 minutes.

---

## The LLM Wiki Pattern

- Traditional AI tools: upload docs → ask question → AI searches → answer → forgets everything
- LLM Wiki: AI reads docs once → builds structured wiki → wiki persists and compounds over time
- New sources update existing pages rather than starting from scratch

### Three Layers

1. **raw/** — immutable source documents (AI reads, never writes)
2. **wiki/** — AI-generated and maintained knowledge base
3. **CLAUDE.md** — schema/rulebook that turns a general-purpose AI into a disciplined wiki maintainer

### Three Operations

1. **Ingest** — drop a doc in raw/, AI creates source summary + entity pages, updates glossary/index/overview, logs activity
2. **Query** — AI reads wiki (not raw files) to answer questions; good answers saved as analysis pages
3. **Lint** — health-check for contradictions, stale claims, orphan pages, missing cross-references

## Implementation

- Built in 3 Cursor prompts: understand → plan & create → set up Obsidian
- Cursor + Obsidian side by side: Cursor for AI interaction, Obsidian for real-time wiki browsing
- Pre-configured Obsidian vault: graph view color-coded by page type, hotkeys, sidebar layout

## Who It's For

- Technical writers, researchers, product managers, students — anyone building knowledge over time from multiple sources

## Key Insights

- The hard part of a knowledge base was never reading or thinking — it was always the bookkeeping
- AI handles the boring maintenance (cross-references, glossary updates, consistency checks) that kills traditional wikis
- References Vannevar Bush's 1945 Memex concept — LLM Wiki is closer to that vision than anything built in 80 years
- "Don't write wiki pages yourself" — your job is finding good sources and asking good questions

## Tips

- Ingest one source at a time to stay involved and guide emphasis
- Save good query answers as analysis pages to compound knowledge
- Use Obsidian graph view (Cmd+G) to visualize connections
- Edit CLAUDE.md to add domain-specific page types
- Check glossary before writing for consistent terminology

---

## Source

- **Author:** Balu Kosuri
- **Publication:** Medium
- **URL:** https://medium.com/@k.balu124/i-used-karpathys-llm-wiki-to-build-a-knowledge-base-that-maintains-itself-with-ai-df968e4f5ea0
- **Fetched:** 2026-04-14

---

## Related Pages

- [[llm-wiki]] — concept page
- [[glossary]] — LLM Wiki, Memex, ingest/query/lint terms
- [[overview]] — this source is meta-relevant to the wiki itself
