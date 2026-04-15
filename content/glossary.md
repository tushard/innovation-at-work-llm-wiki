---
title: Glossary
type: glossary
created: 2026-04-07
updated: 2026-04-14
sources: [how-i-improved-speech-to-text-accuracy-w-3d6bb6c9.md, anthropic-is-quietly-dismantling-everyth-c78b62df.md, anthropic-launches-claude-managed-agents-90110979.md, i-used-karpathy-s-llm-wiki-to-build-a-kn-5c3a4abf.md, community-notes-is-broken-social-media-g-b0ae7636.md]
tags: [terminology, style, glossary]
---

# Glossary

Living reference of terms, definitions, and style conventions. The LLM checks this before using any technical term. Updated on every ingest that introduces new or refined terminology.

---

## How to Read This Glossary

Each entry follows this format:

**Term** *(canonical form)*
: Definition. Usage notes. Related terms.
- Preferred: `term` / Avoid: `deprecated term`
- See also: [[related-page]]

---

## Terminology

**Agent Protocol**
: LangChain's open specification for serving LLM agents, built around threads and runs. Used as the communication standard for Deep Agents async subagents. Any Agent Protocol-compliant server can be a target for async subagents.
- See also: [[langchain-deep-agents]], [[deep-agents-v05-async-subagents]]

**Async Subagent**
: An agent that executes independently on a remote server, returning a task ID immediately rather than blocking the supervisor. Introduced in LangChain Deep Agents v0.5.
- See also: [[langchain-deep-agents]]

**ASR** *(Automatic Speech Recognition)*
: Conversion of spoken audio into written text (transcript). Also called speech-to-text conversion.
- See also: [[asr-post-processing]]

**Bridging Algorithm**
: The consensus mechanism used by X's Community Notes. Annotations surface only when approved by raters who typically disagree with each other on other topics.
- See also: [[community-notes]]

**Claude**
: Anthropic's LLM family (Sonnet, Opus, Haiku variants). Current model referenced: claude-sonnet-4-6.
- See also: [[claude]], [[anthropic]]

**Claude Managed Agents**
: Anthropic's fully hosted agent runtime. Handles agent loop, tools, context, sessions. Launched April 2026 (beta).
- See also: [[claude-managed-agents]]

**Community Notes**
: X's crowdsourced fact-checking feature using a bridging algorithm for cross-ideological consensus.
- See also: [[community-notes]]

**Constitutional AI**
: Anthropic's framework for training AI systems with explicit principles/rules governing behavior. Used as an enterprise procurement asset.
- See also: [[anthropic]]

**Context Window**
: The maximum amount of text (in tokens) an LLM can process in a single session. Claude's 200K context window is a noted differentiator.

**GAIK Toolkit**
: Python toolkit for knowledge-centric GenAI solutions. Includes TranscriptEnhancer for ASR post-processing.
- Preferred: `GAIK toolkit` / Avoid: `gaik`, `Gaik`
- See also: [[gaik-toolkit]]

**Ingest** *(LLM Wiki operation)*
: The process of reading a raw source document and creating/updating wiki pages from it.
- See also: [[llm-wiki]]

**LARRDIS**
: Library and Reference, Research, Documentation and Information Service — India's Parliament's research arm. 231 sanctioned posts, only 176 filled; shared across 788 members. Produces background notes but not bill-by-bill analytical briefs.
- See also: [[india-mps-legislative-research-gap]], [[india-policy]]

**Levenshtein Distance**
: Minimum number of single-character edits (insertions, deletions, substitutions) to transform one string into another. Used for spelling error detection in ASR evaluation.
- See also: [[asr-post-processing]]

**Lint** *(LLM Wiki operation)*
: Health-check of the wiki for contradictions, stale content, orphan pages, and missing cross-references.
- See also: [[llm-wiki]]

**LLM Wiki**
: A pattern for using AI agents to build and maintain personal knowledge bases, originated by Andrej Karpathy. This wiki is an implementation.
- See also: [[llm-wiki]]

**MCP** *(Model Context Protocol)*
: Open protocol standardizing how applications provide context to LLMs. Used in Claude Managed Agents for external tool integration.
- See also: [[claude-managed-agents]]

**Memex**
: Vannevar Bush's 1945 concept of a personal knowledge store with associative trails between documents. LLM Wiki is considered a modern realization.
- See also: [[llm-wiki]]

**Query** *(LLM Wiki operation)*
: Asking the wiki a question. The AI reads wiki pages (not raw files) and synthesizes an answer.
- See also: [[llm-wiki]]

**NFS** *(Network File System)*
: A protocol for accessing files over a network as if they were local. Amazon S3 Files supports NFS v4.1+ operations.
- See also: [[amazon-s3-files-launch]]

**Orchestrator** *(agent orchestrator)*
: A system that coordinates multiple AI agents, routing tasks, managing context, and collecting results. Examples: Gas Town (Yegge), LangChain Deep Agents, Claude Managed Agents.
- See also: [[langchain-deep-agents]], [[claude-managed-agents]], [[steve-yegge-ides-to-ai-agents]]

**PRS Legislative Research**
: A 23-person nonprofit (founded 2005) that provides independent analytical capacity to ~300 Indian MPs. The most effective parliamentary research resource in India — but privately funded, not state-built.
- See also: [[india-mps-legislative-research-gap]], [[india-policy]]

**RAG** *(Retrieval-Augmented Generation)*
: A pattern where an LLM retrieves relevant document chunks at query time to augment its response. Stateless — no memory between queries. Contrast with [[llm-wiki]] which compiles knowledge at ingest time.

**Responsible Scaling Policy**
: Anthropic's published commitment governing how it scales AI capabilities. Enterprise compliance teams reference it in procurement.
- See also: [[anthropic]]

**TDD** *(Test-Driven Development)*
: A software development practice where tests are written before code. Advocated by Kent Beck. Increasingly relevant in the AI era — good tests help agents verify their own output.
- See also: [[fowler-beck-ai-software-engineering]]

**TensorRT**
: NVIDIA's inference optimization library for deep learning models. Offers peak performance on NVIDIA hardware but requires ONNX export. One of the backends auto-selected by AITune.
- See also: [[nvidia-aitune]], [[nvidia-aitune-inference-backend]]

**TranscriptEnhancer**
: Python class in the GAIK toolkit implementing the 2-pass LLM transcript enhancement pipeline.
- See also: [[gaik-toolkit]], [[speech-to-text-2pass-llm-pipeline]]

**DESIGN.md**
: A plain-text markdown file defining a project's visual design system (colors, typography, components, layout). Introduced by Google Stitch. AI coding agents read it to generate brand-consistent UI without Figma exports or special tooling.
- See also: [[awesome-design-md]]

**Gas Town**
: An open-source AI agent orchestrator built by Steve Yegge. Architecture: one "mayor" agent the user talks to, which fires off worker agents (polecats for min-context tasks, crew for max-context). Named to move the Overton window on agent orchestration.
- See also: [[steve-yegge-ides-to-ai-agents]]

**Hormuz Strait**
: Strategic waterway connecting the Persian Gulf to the Gulf of Oman. A significant portion of global oil trade passes through it. Closure or blockade has major implications for global oil prices and supply chains.
- See also: [[us-iran-ceasefire-negotiations]]

**Vibe Coding**
: A style of software development where the developer directs AI agents at a high level, reviewing outputs rather than writing code line-by-line. Term popularized by Steve Yegge and others in 2025-26.
- See also: [[steve-yegge-ides-to-ai-agents]]

**WER** *(Word Error Rate)*
: `(Substitutions + Deletions + Insertions) / Total reference words × 100%`. Primary metric for ASR quality. Lower is better.
- See also: [[asr-post-processing]]

---

## Style Conventions

| Convention | Rule | Example |
|---|---|---|
| *(none yet)* | | |

---

## Deprecated / Avoid List

| Avoid | Use Instead | Reason |
|---|---|---|
| Claude Code SDK | Claude Agent SDK | Renamed per Anthropic |

---

## Regional / Variant Terms

| Term | Region/Context | Notes |
|---|---|---|
| *(none yet)* | | |

---

## Related Pages

- [[overview]] — big-picture synthesis
- [[index]] — master catalog
