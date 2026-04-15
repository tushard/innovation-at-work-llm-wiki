# Wiki Log

Append-only chronological record of all activity: ingests, queries, and lint passes.

To view recent activity: `grep "^## \[" log.md | tail -10`

---

## [2026-04-07] init | Wiki created

Wiki initialized for a technical writer's personal knowledge base.

Structure created:
- `raw/` — source documents folder
- `wiki/` — LLM-maintained knowledge base
- `wiki/sources/` — per-source summary pages
- `CLAUDE.md` — schema and operating instructions

Core pages created:
- `wiki/index.md`
- `wiki/log.md`
- `wiki/overview.md`
- `wiki/glossary.md`

Next step: Drop your first source into `raw/` and say **"ingest [filename]"**.


## [2026-04-14] ingest | Batch scribe ingest (7 sources)

Sources ingested:
1. `how-i-improved-speech-to-text-accuracy-w-3d6bb6c9.md` — 2-pass LLM ASR enhancement
2. `how-python-automation-helped-me-scale-fr-f8c6d4a3.md` — Python automation scaling
3. `anthropic-is-quietly-dismantling-everyth-c78b62df.md` — Anthropic vs OpenAI enterprise
4. `anthropic-launches-claude-managed-agents-90110979.md` — Claude Managed Agents launch
5. `-083c5428.md` — US-Iran ceasefire negotiations (Marathi)
6. `i-used-karpathy-s-llm-wiki-to-build-a-kn-5c3a4abf.md` — LLM Wiki implementation
7. `community-notes-is-broken-social-media-g-b0ae7636.md` — Community Notes critique India

Pages created (14):
- `wiki/sources/speech-to-text-2pass-llm-pipeline.md`
- `wiki/sources/python-automation-client-scaling.md`
- `wiki/sources/anthropic-vs-openai-enterprise.md`
- `wiki/sources/claude-managed-agents-launch.md`
- `wiki/sources/us-iran-ceasefire-negotiations.md`
- `wiki/sources/llm-wiki-karpathy-implementation.md`
- `wiki/sources/community-notes-critique-india.md`
- `wiki/concepts/asr-post-processing.md`
- `wiki/concepts/llm-wiki.md`
- `wiki/concepts/community-notes.md`
- `wiki/products/anthropic.md`
- `wiki/products/claude.md`
- `wiki/products/gaik-toolkit.md`
- `wiki/features/claude-managed-agents.md`

Pages updated (3):
- `wiki/glossary.md` — 16 new terms added
- `wiki/overview.md` — themes, coverage, gaps populated
- `wiki/index.md` — all 14 new pages cataloged

Key additions:
- ASR post-processing pipeline with evaluation methodology
- Anthropic enterprise strategy and Claude Managed Agents architecture
- LLM Wiki meta-documentation (this wiki's own pattern)
- Community Notes structural analysis for India
- US-Iran geopolitical context (Marathi source)
- Python automation scaling case study

## [2026-04-14] lint | First lint pass

Pages read: all 18 wiki pages

Issues found (5):
1. Broken link `[[word-error-rate]]` in `speech-to-text-2pass-llm-pipeline.md`
2. Missing product page `[[openai]]` (referenced by 3 pages)
3. Missing concept page `[[python-automation]]` (referenced by source page)
4. Glossary missing Hormuz Strait entry (referenced in `us-iran-ceasefire-negotiations.md`)
5. `us-iran-ceasefire-negotiations.md` orphaned — no inbound links

Fixes applied (all):
- Fixed `[[word-error-rate]]` → `[[glossary]]` in `speech-to-text-2pass-llm-pipeline.md`
- Created `wiki/products/openai.md`
- Created `wiki/concepts/python-automation.md`
- Added Hormuz Strait to `wiki/glossary.md`
- Added `[[us-iran-ceasefire-negotiations]]` link to `wiki/overview.md`
- Updated `wiki/index.md` with 2 new pages

No contradictions found.

## [2026-04-15] ingest | Batch scribe ingest (6 new sources)

Sources ingested:
1. `deep-agents-v0-5-7d0d1e45.md` — LangChain Deep Agents v0.5, async subagents
2. `generate-3d-models-and-interactive-chart-0478e26c.md` — Gemini 3D/interactive charts
3. `while-debating-850-vs-543-india-should-a-d581b9dc.md` — India MPs legislative research gap
4. `west-bengal-how-india-s-third-richest-st-f75f51da.md` — West Bengal economic decline
5. `launching-s3-files-making-s3-buckets-acc-451812d8.md` — Amazon S3 Files launch
6. `github-voltagent-awesome-design-md-a-col-6c791ce7.md` — awesome-design-md / DESIGN.md pattern

Skipped (already ingested): 7 files from 2026-04-14

Pages created (7):
- `wiki/sources/deep-agents-v05-async-subagents.md`
- `wiki/sources/gemini-3d-interactive-charts.md`
- `wiki/sources/india-mps-legislative-research-gap.md`
- `wiki/sources/west-bengal-economic-decline.md`
- `wiki/sources/amazon-s3-files-launch.md`
- `wiki/sources/awesome-design-md.md`
- `wiki/products/langchain-deep-agents.md`

Pages updated (5):
- `wiki/features/claude-managed-agents.md` — added LangChain Deep Agents comparison link
- `wiki/glossary.md` — added Agent Protocol, Async Subagent, DESIGN.md, NFS terms
- `wiki/overview.md` — updated counts, themes, knowledge gaps
- `wiki/index.md` — all new pages cataloged

Key additions:
- Agent runtime comparison: Claude Managed Agents vs LangChain Deep Agents
- India policy cluster: MPs research gap + West Bengal economic history
- AWS S3 Files: object storage as file system
- DESIGN.md pattern for AI-driven UI generation
- Gemini interactive visualization capability

## [2026-04-15] ingest | Batch scribe ingest (4 new sources)

Sources ingested:
1. `martin-fowler-kent-beck-frameworks-for-r-4e0d42d2.md` — Fowler & Beck on AI, craft, agile parallels
2. `from-ides-to-ai-agents-with-steve-yegge-d2ba9314.md` — Yegge's 8 AI adoption levels, Gas Town, big tech decline
3. `nvidia-releases-aitune-the-toolkit-that-72e373b5.md` — NVIDIA AITune inference backend auto-selection
4. `andrej-karpathy-killed-rag-or-did-he-the-362fe9a0.md` — LLM Wiki vs RAG analysis, community reactions

Skipped (already ingested): 13 files from prior sessions

Pages created (4):
- `wiki/sources/fowler-beck-ai-software-engineering.md`
- `wiki/sources/steve-yegge-ides-to-ai-agents.md`
- `wiki/sources/nvidia-aitune-inference-backend.md`
- `wiki/sources/karpathy-llm-wiki-vs-rag.md`

Pages updated (4):
- `wiki/concepts/llm-wiki.md` — added RAG comparison table, link to new source
- `wiki/glossary.md` — added RAG, Vibe Coding terms
- `wiki/overview.md` — updated counts, themes, key themes expanded
- `wiki/index.md` — all new pages cataloged

Key additions:
- Software engineering craft cluster: Fowler/Beck/Yegge perspectives on AI's impact
- NVIDIA AITune: inference optimization tooling
- LLM Wiki vs RAG: meta-analysis of this wiki's own pattern
- Vibe coding and "vampiric effect" concepts

## [2026-04-15] lint | Second lint pass

Pages read: all 31 wiki pages

Issues found (7):
1. Broken link `[[gemini]]` in `gemini-3d-interactive-charts.md`
2. Broken link `[[nvidia-aitune]]` in `nvidia-aitune-inference-backend.md`
3. Broken link `[[aws-s3-files]]` in `amazon-s3-files-launch.md`
4. Glossary missing: TDD, TensorRT, Gas Town, Orchestrator, LARRDIS, PRS Legislative Research
5. Missing concept page for India policy cluster (3 orphaned sources)
6. Missing concept page for software engineering craft cluster (3 sources)
7. 6 orphaned source pages with no inbound links

Fixes applied (all):
- Created `wiki/products/gemini.md`
- Created `wiki/products/nvidia-aitune.md`
- Removed broken `[[aws-s3-files]]` link from `amazon-s3-files-launch.md`
- Added Gas Town, LARRDIS, Orchestrator, PRS Legislative Research, TDD, TensorRT to `wiki/glossary.md`
- Created `wiki/concepts/india-policy.md`
- Created `wiki/concepts/ai-software-engineering.md`
- Added inbound links to all orphaned sources from `wiki/overview.md`
- Updated `wiki/index.md` with 4 new pages

No contradictions found.

## [2026-04-15] query | AI's impact on software engineering

Pages consulted: ai-software-engineering, fowler-beck-ai-software-engineering, steve-yegge-ides-to-ai-agents
Output filed: yes — `wiki/analyses/ai-impact-software-engineering.md`

## [2026-04-15] query | Token burn proxy + misaligned incentives deep dive

Pages consulted: ai-impact-software-engineering, fowler-beck-ai-software-engineering, steve-yegge-ides-to-ai-agents
Output filed: yes — appended to `wiki/analyses/ai-impact-software-engineering.md`