---
title: "LLM Wiki"
type: concept
created: 2026-04-14
updated: 2026-04-14
sources: [i-used-karpathy-s-llm-wiki-to-build-a-kn-5c3a4abf.md]
tags: [llm-wiki, knowledge-management, ai-agents, karpathy, meta]
---

# LLM Wiki

A pattern for using AI agents to build and maintain personal knowledge bases, originated by Andrej Karpathy.

---

## Core Idea

Instead of AI searching raw documents on every query (and forgetting between sessions), the AI reads sources once and builds a persistent, structured wiki that compounds over time.

## RAG vs LLM Wiki

| | RAG | LLM Wiki |
|---|---|---|
| Operation | Retrieval at query time | Compilation at ingest time |
| Knowledge state | Stateless | Persistent, compounds |
| Analogy | Search engine | Encyclopedia |

See [[karpathy-llm-wiki-vs-rag]] for full community analysis and enterprise scalability discussion.

## Architecture

- **raw/** — immutable source documents
- **wiki/** — AI-generated and maintained pages (sources, features, products, personas, concepts, style rules, analyses)
- **Schema file** (e.g., CLAUDE.md) — instruction manual that governs AI behavior

## Operations

| Operation | What Happens |
|---|---|
| **Ingest** | AI reads source, creates/updates wiki pages, updates glossary + index + overview, logs activity |
| **Query** | AI reads wiki to answer questions; good answers saved as analysis pages |
| **Lint** | AI health-checks for contradictions, stale content, orphan pages, missing cross-references |

## Historical Context

Related to Vannevar Bush's 1945 Memex concept — a personal knowledge store with associative trails between documents. LLM Wiki is arguably the closest realization of that vision, with AI solving the maintenance problem Bush couldn't address.

## This Wiki

This knowledge base is itself an implementation of the LLM Wiki pattern.

---

## Related Pages

- [[llm-wiki-karpathy-implementation]] — source article on building this pattern
- [[overview]] — big-picture synthesis
- [[glossary]] — Memex, ingest, query, lint
