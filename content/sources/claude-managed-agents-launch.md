---
title: "Claude Managed Agents Launch"
type: source
created: 2026-04-14
updated: 2026-04-14
sources: [anthropic-launches-claude-managed-agents-90110979.md]
tags: [anthropic, claude, agents, managed-agents, agentic-ai, sdk]
---

# Claude Managed Agents Launch

Anthropic launched Claude Managed Agents — a fully hosted agent runtime that handles the agent loop, tool execution, context management, and session continuity so developers can focus on product logic.

---

## What It Is

Two releases:
1. **Claude Managed Agents** — fully hosted on Anthropic's cloud. You define the agent, fire a task, Anthropic handles container, tools, execution, session.
2. **Claude Agent SDK** (formerly Claude Code SDK) — Python/TypeScript library embedding the same agent loop for self-hosted use.

## Four Building Blocks

| Concept | Description |
|---|---|
| **Agent** | Configuration: model, system prompt, tools, MCP servers, skills. Define once, reuse by ID. |
| **Environment** | Cloud container with pre-installed packages, network rules, mounted files. |
| **Session** | Running instance of agent + environment. Files, history, context persist across lifetime. |
| **Events** | Messages between app and agent: user turns, tool results, status updates, streamed responses. |

## Agent Loop

Continuous cycle: receive prompt → evaluate → call tools → process results → repeat until done. Each round trip = one turn.

## Context Management

- Automatic compaction when context window approaches limit
- Summarizes older history, keeps recent exchanges and key decisions intact
- Session continues without interruption

## Controls

- **Effort level** — reasoning depth per turn (affects token usage/cost)
- **Max turns + budget** — cap loop execution (`max_turns=20`, `max_budget_usd=0.50`)
- **Permission mode:** `default` (gates unapproved actions), `acceptEdits` (auto-approves file edits), `bypassPermissions` (CI/isolated containers only)

## Built-in Tools

- **File ops:** read, write, edit
- **Search:** glob (pattern), grep (regex)
- **Execution:** bash (shell commands, scripts, git, tests)
- **Web:** web search, web fetch
- **Orchestration:** task (subagents), skill (reusable workflows), ask user, todo tracking

Plus MCP server integration and custom tool handlers.

## Mid-Session Steering

- Send additional events to redirect, add context, or stop a running session
- Sessions are persistent — resume by session ID

## Access

- Beta (managed-agents-2026-04-01 header)
- Enabled by default for all API accounts
- Three features in research preview (requires separate access): outcomes, multi-agent coordination, persistent memory

---

## Source

- **Author:** Joe Njenga
- **Publication:** AI Software Engineer (Medium)
- **URL:** https://medium.com/ai-software-engineer/anthropic-launches-claude-managed-agents-that-make-agentic-ai-workflows-real-91134b6f2b56
- **Fetched:** 2026-04-14

---

## Related Pages

- [[anthropic]] — product page
- [[claude]] — product page
- [[claude-managed-agents]] — feature page
- [[anthropic-vs-openai-enterprise]] — source on Anthropic's strategy
- [[glossary]] — MCP, agent loop, context window
