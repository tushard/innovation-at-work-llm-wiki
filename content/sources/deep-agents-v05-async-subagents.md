---
title: "Deep Agents v0.5 — Async Subagents"
type: source
created: 2026-04-15
updated: 2026-04-15
sources: [deep-agents-v0-5-7d0d1e45.md]
tags: [langchain, agents, async, subagents, agent-protocol, multimodal]
---

# Deep Agents v0.5 — Async Subagents

LangChain's Deep Agents v0.5 release introduces async subagents, expanded multimodal support, and the Agent Protocol as a standard for agent-to-agent communication.

---

## Key Addition: Async Subagents

**Problem with inline subagents:** they block the supervisor's execution loop for the duration of the task — a bottleneck for long-running work (deep research, large-scale code analysis, multi-step pipelines).

**Async subagents:** return a task ID immediately and execute independently on a remote server. The supervisor can:
- Launch multiple subagents in parallel
- Continue conversing with the user
- Collect results as they become available
- Send mid-task follow-up instructions (stateful threads)

### Five Management Tools

| Tool | Purpose |
|---|---|
| `start_async_task` | Launch task on remote agent, returns task ID immediately |
| `check_async_task` | Poll status and retrieve result when complete |
| `update_async_task` | Send follow-up instructions to a running task |
| `cancel_async_task` | Cancel a running task |
| `list_async_tasks` | List all tracked tasks with current statuses |

### Usage

```python
from deepagents import AsyncSubAgent, create_deep_agent

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    subagents=[
        AsyncSubAgent(
            name="researcher",
            description="Performs deep research on a topic.",
            url="https://my-agent-server.dev",
            graph_id="research_agent",
        ),
    ],
)
```

`AsyncSubAgent` specs can be mixed with existing `SubAgent` and `CompiledSubAgent` specs.

## Agent Protocol

Chosen as the standard for async subagent communication. Built around **threads** and **runs** — maps cleanly to async task model.

**Why not ACP:** synchronous session model, stdio-only transport (no HTTP yet)
**Why not A2A:** technically compatible but prioritized faster iteration; A2A support may come later

Any Agent Protocol-compliant server is a valid target, including LangSmith-deployed agents and custom FastAPI services.

## Expanded Multimodal Support

- Previously: images only
- Now: PDFs, audio, video, and other file types
- Same `read_file` tool — file type detected automatically from extension
- Content passed as native content block with appropriate MIME type
- Supported modalities depend on the underlying model (check via model profiles)

---

## Source

- **Author:** Chester Curme
- **Publication:** LangChain Blog
- **URL:** https://blog.langchain.com/deep-agents-v0-5/
- **Fetched:** 2026-04-15

---

## Related Pages

- [[claude-managed-agents]] — Anthropic's competing hosted agent runtime
- [[claude-managed-agents-launch]] — source for comparison
- [[glossary]] — agent loop, async subagents, Agent Protocol
