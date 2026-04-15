---
title: "Karpathy LLM Wiki vs RAG"
type: source
created: 2026-04-15
updated: 2026-04-15
sources: [andrej-karpathy-killed-rag-or-did-he-the-362fe9a0.md]
tags: [llm-wiki, rag, karpathy, knowledge-management, ai-agents, meta]
---

# Karpathy LLM Wiki vs RAG

Analysis of Karpathy's LLM Wiki pattern as a "compiled knowledge" alternative to RAG, community reactions, and honest assessment of enterprise scalability limits.

---

## The RAG Problem

- Every RAG query is a fresh start — no accumulation, no synthesis, no memory of previous insights
- Chunking destroys document structure — conclusions separated from findings, notation from explanation
- The RAG ecosystem has become a "Rube Goldberg machine of workarounds" for a fundamental architectural problem

## LLM Wiki vs RAG: The Core Distinction

| | RAG | LLM Wiki |
|---|---|---|
| Operation | Retrieval at query time | Compilation at ingest time |
| Knowledge state | Stateless — day one every query | Persistent — compounds over time |
| Analogy | Search engine | Encyclopedia |
| Structure | Chunks (destroys context) | Structured wiki pages (preserves context) |

## The Vannevar Bush Connection

- Karpathy explicitly references Bush's 1945 Memex — personal knowledge store with associative trails
- Bush's unsolved problem: who maintains all the cross-references?
- LLMs solve the maintenance problem — they don't get bored, don't forget to update the index
- "Karpathy didn't just build a better RAG. He solved Bush's 80-year-old maintenance problem."

## Community Reactions

- **Enthusiasts:** solves the wall they've been hitting with RAG — inconsistent answers, no compounding
- **Skeptics:** "just renamed the cache layer" — will rediscover deduplication and stale invalidation
- **Pragmatists:** RAG and LLM Wiki aren't enemies — different tools for different scales

## Enterprise Scalability Gaps

- No RBAC — agents can't be restricted from sensitive data
- No ACID transactions — concurrent agents writing to same pages = race conditions
- No tamper-proof audit trail for regulated industries
- Flat-file systems can't handle petabyte-scale performance demands
- Karpathy's own scale: ~100 articles, ~400K words — explicitly a personal knowledge weapon, not enterprise platform

## The Fine-Tuning Endgame

- Future direction: generate synthetic training data from the wiki → fine-tune a model on it
- Knowledge moves from context window → model weights
- "Your personal wiki becomes a personal model"

## Best Use Cases

- Personal knowledge management (killer app)
- Research synthesis — compounding thesis over months of paper reading
- Small team wikis (hundreds to low thousands of documents)

## This Wiki

This knowledge base is itself an implementation of the LLM Wiki pattern described here.

---

## Source

- **Author:** Mandar Karhade, MD. PhD.
- **Publication:** Towards AI (Medium)
- **URL:** https://medium.com/towards-artificial-intelligence/andrej-karpathy-killed-rag-or-did-he-the-llm-wiki-pattern-7824d876e790
- **Fetched:** 2026-04-15

---

## Related Pages

- [[llm-wiki]] — concept page
- [[llm-wiki-karpathy-implementation]] — implementation walkthrough source
- [[glossary]] — RAG, LLM Wiki, Memex
