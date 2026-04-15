---
title: "Claude Managed Agents"
type: feature
created: 2026-04-14
updated: 2026-04-14
sources: [anthropic-launches-claude-managed-agents-90110979.md]
tags: [claude, anthropic, agents, managed-agents, agentic-ai]
---

# Claude Managed Agents

Fully hosted agent runtime on Anthropic's cloud. Handles agent loop, tool execution, context management, and session continuity. Launched April 2026 (beta).

---

## Building Blocks

| Concept | Description |
|---|---|
| Agent | Config: model, system prompt, tools, MCP servers, skills |
| Environment | Cloud container with packages, network rules, mounted files |
| Session | Running agent+environment instance; persistent context |
| Events | Messages between app and agent |

## Agent Loop

Continuous: receive → evaluate → call tools → process results → repeat until done or limit hit.

## Key Features

- Automatic context compaction (summarizes old history near limit)
- Mid-session steering via additional events
- Session persistence and resumption by ID
- Three permission modes: default, acceptEdits, bypassPermissions
- Built-in tools: file ops, search (glob/grep), bash, web search/fetch, orchestration (subagents, skills, user questions, todos)
- MCP server integration + custom tool handlers

## Controls

- `max_turns` and `max_budget_usd` to cap execution
- Effort level for reasoning depth per turn

## Access

- Beta header: `managed-agents-2026-04-01`
- Enabled by default for all API accounts
- Research preview features (separate access): outcomes, multi-agent coordination, persistent memory

---

## Related Pages

- [[claude]] — parent product
- [[anthropic]] — company
- [[claude-managed-agents-launch]] — source
- [[langchain-deep-agents]] — competing product
