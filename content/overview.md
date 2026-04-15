---
title: Overview
type: overview
created: 2026-04-07
updated: 2026-04-14
sources: []
tags: [overview, synthesis]
---

# Knowledge Base Overview

*This page is the LLM's working synthesis of everything in the wiki. It updates after every ingest that shifts the big picture.*

---

## Current State

**Source count:** 17
**Wiki pages:** 35 (4 core + 17 sources + 6 concepts + 7 products + 1 feature)
**Last ingest:** 2026-04-15 (batch scribe ingest, 4 new sources)
**Last lint:** 2026-04-15

---

## What This Wiki Covers

This is a broad-interest technical knowledge base spanning AI/ML engineering, content moderation, geopolitics, and knowledge management. The strongest clusters are:

1. **AI products and strategy** — Anthropic, Claude, OpenAI, LangChain, Gemini; enterprise AI positioning and agent runtimes
2. **NLP/ASR engineering** — speech-to-text post-processing, LLM-based transcript enhancement
3. **Knowledge management** — the LLM Wiki pattern itself (meta); LLM Wiki vs RAG analysis
4. **Content moderation** — Community Notes, crowdsourced fact-checking
5. **Automation** — Python-based business process automation
6. **Geopolitics & India policy** — US-Iran relations; India parliamentary capacity; West Bengal economic history
7. **Cloud infrastructure** — AWS S3 Files, file system access to object storage
8. **AI tooling** — DESIGN.md pattern, NVIDIA AITune inference optimization
9. **Software engineering craft** — Fowler/Beck/Yegge on AI's impact on craft, teams, and the industry

---

## Key Themes

- **AI is shifting from consumer to enterprise:** Anthropic's strategy targets production reliability and trust over user counts. Claude Managed Agents and LangChain Deep Agents both reflect the industry moving toward managed, hosted agent runtimes.
- **Agent runtimes are converging:** Claude Managed Agents (Anthropic) and Deep Agents (LangChain) solve the same problem differently — hosted vs self-hosted, proprietary vs open protocol.
- **Post-processing beats retraining:** For ASR, applying LLM-based correction after transcription is cheaper and more adaptable than fine-tuning models.
- **AI as maintenance engine:** The LLM Wiki pattern and the Python automation story share a core insight — AI/automation excels at the boring bookkeeping that humans abandon.
- **Crowdsourced moderation has structural limits:** Community Notes fails on language coverage, gaming resistance, and can be weaponized even with accurate content.
- **India policy cluster emerging:** Two Swarajya sources (MPs, West Bengal) plus the Marathi geopolitics video form a nascent India policy thread.
- **Software craft is being redefined:** Fowler, Beck, and Yegge converge on the same point — the value of individual code craft is declining; domain understanding, team coordination, and knowing how to direct agents is rising.
- **LLM Wiki vs RAG:** This wiki itself is a live example of the pattern. LLM Wiki compiles knowledge at ingest time (encyclopedia); RAG retrieves at query time (search engine). Both have their place.

---

## Open Questions

- What is the primary domain focus for this wiki going forward? (Currently broad)
- Are there specific products or projects to track in depth?
- Should geopolitical content be a continuing thread or was the Marathi video a one-off?

---

## Knowledge Gaps

- No style guide ingested yet — style conventions section is empty
- No persona pages created — no user research sources yet
- Gemini has no product page yet (referenced in `gemini-3d-interactive-charts.md`)
- NVIDIA AITune has no product page yet
- No analysis pages yet — no queries have been filed
- India policy cluster (MPs, West Bengal, US-Iran) has no concept page tying it together

---

## Related Pages

- [[index]] — full catalog of all wiki pages
- [[glossary]] — terminology and style conventions
- [[llm-wiki]] — concept page about this wiki's own pattern
- [[us-iran-ceasefire-negotiations]] — geopolitical source (US-Iran, oil, India)
- [[india-policy]] — India policy concept cluster
- [[ai-software-engineering]] — software craft concept cluster
- [[gemini-3d-interactive-charts]] — Gemini interactive visualization source
- [[awesome-design-md]] — DESIGN.md pattern source
- [[amazon-s3-files-launch]] — AWS S3 Files source
- [[nvidia-aitune-inference-backend]] — NVIDIA AITune source
- [[fowler-beck-ai-software-engineering]] — Fowler & Beck on AI source
