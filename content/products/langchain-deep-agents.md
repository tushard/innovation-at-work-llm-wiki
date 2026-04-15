---
title: "LangChain Deep Agents"
type: product
created: 2026-04-15
updated: 2026-04-15
sources: [deep-agents-v0-5-7d0d1e45.md]
tags: [langchain, agents, deep-agents, async, orchestration]
---

# LangChain Deep Agents

LangChain's agent framework supporting inline and async subagents, built on the Agent Protocol. Competes in the same space as Claude Managed Agents.

---

## Key Capabilities

- **Inline subagents** — blocking, short-lived tasks
- **Async subagents** (v0.5+) — non-blocking, stateful, run on remote servers; supervisor continues working while they execute
- **Multimodal** (v0.5+) — images, PDFs, audio, video via `read_file` tool
- **Agent Protocol** — open standard for agent-to-agent communication (threads + runs model)

## vs Claude Managed Agents

| | Deep Agents | Claude Managed Agents |
|---|---|---|
| Hosting | Self-hosted or LangSmith | Anthropic cloud (fully managed) |
| Async tasks | Yes (v0.5) | Mid-session steering only |
| Protocol | Agent Protocol | Proprietary events API |
| Model | Any (incl. Claude) | Claude only |

---

## Related Pages

- [[deep-agents-v05-async-subagents]] — source
- [[claude-managed-agents]] — competing feature
- [[glossary]] — Agent Protocol, async subagents
