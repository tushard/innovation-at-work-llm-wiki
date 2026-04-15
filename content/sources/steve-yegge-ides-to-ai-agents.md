---
title: "Steve Yegge — From IDEs to AI Agents"
type: source
created: 2026-04-15
updated: 2026-04-15
sources: [from-ides-to-ai-agents-with-steve-yegge-d2ba9314.md]
tags: [software-engineering, ai, agents, orchestration, gas-town, yegge, ide]
---

# Steve Yegge — From IDEs to AI Agents

Steve Yegge (40 years in software, Amazon/Google veteran, builder of Gas Town orchestrator) on AI adoption levels, burnout, big tech decline, and the future of software engineering.

---

## 8 Levels of AI Adoption

1. No AI
2. Yes/no questions in IDE
3. Yolo — trust going up, letting more through
4. Squeezing code out — focused on conversation, not diffs
5. Agent-only, review code in IDE later
6. Bored — agent is busy, spin up another one
7. Chaos — multiple agents conflicting, need coordination
8. Orchestration — agents running agents (Gas Town territory)

~70% of engineers still at levels 1-2.

## The Vampiric Effect

- AI gets you excited, you work really hard, capture a lot of value — but drain fast
- Developers finding themselves napping during the day; only ~3 productive hours at max vibe coding speed
- Companies will extract value until engineers break — new work-life balance question: who captures the 100x productivity gain?
- If you work 8 hours and produce 100x, the company captured all of it

## Big Tech Is Dying

- Innovation at large companies is dead — all acquisitions since ~2008 (Google example)
- Root cause: when more people than work exist, politics/territoriality/empire-building emerge
- AI makes engineers hyperproductive but companies can't absorb the work downstream — engineers hit bottlenecks and quit
- Prediction: small teams of 2-20 will rival output of large companies
- Amazon laid off 16,000 blaming AI without an AI strategy — first of many

## Gas Town

- Open-source AI agent orchestrator built by Yegge
- Architecture: one "mayor" agent you talk to, fires off "workers" (polecat = min-context, crew = max-context)
- Two worker types: short self-contained tasks (min context) vs complex design problems (max context)
- Key insight: async subagents that are stateful and visible — you can steer them mid-task
- Problem: "heresy" — incorrect architectural ideas that take root in the codebase and keep returning
- Currently migrating to Dolt (git-backed database)

## On IDEs and the Future

- Claude Code is a return to the IDE form factor — but for power users
- Claude Cowork is the direction for most developers — visual, easier to track parallel agents
- Prediction: by end of 2026, most people will program by talking to a face (AI avatar)
- Token burn is the most important proxy metric for organizational AI adoption

## On Code Quality and "Vibe Coding Debt"

- Ceiling for what agents can productively build before dissolving into mess: ~500K-5M lines currently
- Monoliths are "hosed" — will never fit in context window; need to break up or rewrite
- "Heresy" problem: wrong architectural ideas spread through agent-written code and are hard to eradicate

## Key Predictions (2027)

- His wife will be the top contributor to their video game (non-developer)
- Programming will be for everybody
- Small teams will produce output rivaling large companies
- Innovation will come from fringes, not big companies

---

## Source

- **Speaker:** Steve Yegge
- **Host:** The Pragmatic Engineer
- **Platform:** YouTube
- **URL:** https://youtu.be/aFsAOu2bgFk?si=3wU6F367TxOWbqIE
- **Fetched:** 2026-04-15

---

## Related Pages

- [[fowler-beck-ai-software-engineering]] — complementary perspective
- [[glossary]] — vibe coding, orchestrator, Gas Town
