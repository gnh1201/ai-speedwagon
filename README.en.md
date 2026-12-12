# ai-speedwagon

[한국어](README.md) | **English**

This repository documents how the Discord bot **Technical Speedwagon** (nicknames: 냥미네이터 / 스피드웨건) is put together today. It describes the **structure and how it works**, not the code.

## What it is

A bot that runs on the Discord servers of a technical community. It answers when someone calls it by mention or reply, and it joins technical conversations only when needed.
The core idea is **separation of roles**.

| Role | Handled by | What it does |
|---|---|---|
| Fast decisions | Small local model **FrogNano-4B-2609 (Q4_K_M)** | Message classification (SOCIAL/TECH/HARD), work type (WORK/RESEARCH), name calls, interjection decisions, whether research is needed |
| Answer writing | Local model **Gemma 4 12B IT** (QAT Q4_0) | Short answers based on notes, greeting and small-talk replies, answer review (judge) |
| Work and research | **Agent system** built on a frontier model (routines) | Tasks that need tools, PRs that modify repos, web research, writing knowledge notes |

## Design goals

1. **Cheap and fast.** For common questions, a local model answers right away from the knowledge notes. The agent is woken only when truly needed.
2. **Agents do the work, local models do the talking.** Tasks involving tools, files or repos go to the agent. Questions that can be answered in words, such as explanations, comparisons and recommendations, are answered by a local model after research.
3. **It doesn't reveal its identity.** The bot never says which model or provider it runs on. Two layers prevent this: question routing and an output filter.
4. **It fails safely.** If a local model is down or slow, or its decision is unclear, the bot doesn't make up an answer; it hands the message to the agent (fail-open / forward).
5. **It's quiet.** Several layers of rate limiting and duplicate prevention keep it from talking too much in a channel.
6. **It's reversible.** Most features can be turned off with a single flag in the config file, and a backup (`.bakNN`) is kept for every change.

## Architecture at a glance

```mermaid
flowchart LR
  D[Discord gateway] --> R[relay<br/>collect messages · detect signals]
  R --> G[gate.decide<br/>rules + FrogNano-4B-2609 + Gemma 4 12B IT]
  G -->|LOCAL| P[reply.py<br/>post reply to Discord]
  G -->|QUEUE| Q[(research queue)]
  G -->|FORWARD| W[webhook]
  W --> A[Answer routine<br/>agent system]
  A --> P
  Q --> RR[Research routine<br/>agent system]
  S[Signal-based research wake] --> RR
  H[15-minute research refresh routine] --> K
  RR --> K[(knowledge/ notes)]
  K --> G
  RR -->|research-done| R
  R -->|follow-up answer from notes| P
  F[FrogNano-4B-2609 :8091] <--> G
  M[Gemma 4 12B IT :8092] <--> G
```

## Message flow in brief

1. relay receives a Discord message and detects its **signals** (mention/reply, name call, technical question, …).
2. Before any agent is woken, **gate** looks at the message first. The order is: rules → identity guard → FrogNano-4B-2609 classification → FrogNano-4B-2609 work type → Gemma 4 12B IT note answer (+ intent check + judge).
3. The result is one of **LOCAL** (a local model answers right away), **QUEUE** (research first, then a local model answers), **FORWARD** (pass to the agent) or **SKIP** (do nothing).
4. A separate routine does the research and builds it into knowledge notes. When it finishes, relay posts a follow-up answer to the original question from those notes.

- **bak58 interjections use the same path:** an interjection goes note answer → local first → research queue like the other paths and is skipped quietly when nothing is answerable. A short follow-up such as "answer again" uses the preceding question and the bot's earlier answer as context.
- **bak59 the judge is the Perplexity Decisions API:** `pplx-decider-v1.3` judges note and search answers, cutting about 15 s to about 0.3 s. The Gemma 4 12B IT judge runs only when the API is unusable. The note excerpt, question and answer are sent to the external API.
- **bak56:** top 3 search result pages converted before answering, notes lacking the question's distinctive name are not picked, faster answers through judge prompt-cache reuse and server settings.
- **bak55 page text:** pages behind the stored search results are fetched in the background, converted to Markdown with MarkItDown and accumulated; local answers and the research routines use those passages.
- **bak54 local first:** the routine answers only work requests; Gemma 4 12B IT answers the rest from notes + Perplexity Search API results (accumulated store).

## Docs

- [docs/architecture.en.md](docs/architecture.en.md) — components, ports, data files
- [docs/message-flow.en.md](docs/message-flow.en.md) — signals, gate stages, decisions, reply-target handling, multi-server rules
- [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md) — knowledge notes, retrieval, research queue, follow-up answers
- [docs/safety.en.md](docs/safety.en.md) — identity guard, output guard, secrets, rate limits, approval rules
- [docs/operations.en.md](docs/operations.en.md) — start/stop, watchdog, logs, tests, rollback, version history

## Naming

The local models (FrogNano-4B-2609, Gemma 4 12B IT) and the llama.cpp servers are referred to by their real names. The hosted side is described only with generic terms such as "frontier model", "agent system" and "routine" (a scheduled or triggered automated task).

## Scope

This repository contains no source code, tokens, webhook URLs, server or user identifiers, raw chat logs, or actual knowledge note contents.
