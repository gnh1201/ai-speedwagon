# Architecture / Components

[한국어](architecture.md) | **English**

## Overview

```
discord-relay/                  # project layout (relative paths)
├─ relay.py                     # Discord gateway client, signal detection, batching, webhook POST, queue loop
├─ gate.py                      # decide(): rules + FrogNano-4B-2609 + Gemma 4 12B IT decisions
├─ kb.py / kb_answer.py         # note retrieval (BM25) / note-based answer generation and review
├─ research_gate.py             # research wake decisions and POST
├─ research_queue.py            # research queue and follow-up answer tick
├─ name_call.py                 # name-call detection (FrogNano-4B-2609 YES/NO, rules on failure)
├─ interject.py                 # interjection decision (FrogNano-4B-2609, prompt in interject_prompt_d.txt)
├─ prefilter.py                 # regexes for technical signals
├─ reply.py                     # post replies (duplicate and cooldown protection)
├─ history.py, typing_indicator.py, usage_notice.py, repo_scope.py, coauthor.py
├─ start.sh, watchdog.sh, keepawake.sh
├─ gate_config.json             # hot-reloaded configuration
├─ knowledge/                   # knowledge notes (INDEX.md, research-log.md, per-topic .md, state.json)
└─ tmp/                         # test and evaluation scripts
local-llm/
├─ run-llama.sh                 # starts the FrogNano-4B-2609 server (called by the watchdog)
├─ run-gemma.sh                 # starts the Gemma 4 12B IT server
└─ models/                      # GGUF model files
```

## Components

### relay (`relay.py`)
A discord.py gateway client (intents: guilds, guild_messages, message_content).
- Detects the **signals** of every message and collects ordinary conversation into per-channel **batches** (whichever comes first: 90 s of quiet, 15 messages, or 5 minutes).
- Mentions and replies to bot messages skip batching and are processed **immediately**.
- Image attachments are downloaded just before a wake, and their local paths are added to the payload (at most 4 per message, 10 MB each, kept for 24 hours).
- Every wake goes through `gated_post` → gate. Gate errors and timeouts simply forward the wake (fail-open).
- Background loops: research signal loop, research queue loop (15 s polling), image cleanup, heartbeat writing.
- A REST poller fills in messages that the gateway missed.

### gate (`gate.py`)
`decide(kind, target, recent, now, extra, bot_id)` is the entry point. It is synchronous and never raises (errors become FORWARD).
It rereads `gate_config.json` when its mtime changes (no restart needed). For the decision stages, see [message-flow](message-flow.en.md).

### Local model servers (llama.cpp)
| Server | Port | Model | Purpose |
|---|---|---|---|
| FrogNano-4B-2609 | 127.0.0.1:8091 | FrogNano-4B-2609, Q4_K_M (`frognano-4b-2609-q4_k_m.gguf`) | Fast decisions. Output constrained by a grammar, thinking mode off |
| Gemma 4 12B IT | 127.0.0.1:8092 | Gemma 4 12B IT, QAT Q4_0 (`gemma-4-12b-it-qat-q4_0.gguf`) | Answer writing, intent check, judge. Lowered priority with `nice` |

- Both bind to localhost only. Context 4096, `--parallel 1`, and a small prompt cache limit to prevent memory blowups.
- Threads are FrogNano-4B-2609 `-t 4 -tb 4` and Gemma 4 12B IT `-t 4 -tb 4`, so the total stays within the 8 cores. Before (`-t 8` and `-t 4 -tb 6`), the two took CPU from each other when they ran at the same time, and FrogNano-4B-2609's generation speed dropped to about 3.4 tokens per second. Now it is about 12 tokens when both run. The price is lower speed when one runs alone (for a ~1000-token prompt: FrogNano-4B-2609 about 147 → 107 tokens/s, Gemma 4 12B IT about 42 → 29 tokens/s).
- FrogNano-4B-2609 calls use `_llm_lock`, and Gemma 4 12B IT calls use a separate `_answer_lock`. So name-call detection doesn't wait even when Gemma 4 12B IT is slow. The interjection decision waits only 2 seconds for its turn and otherwise skips quietly (default setting), and it never calls the model while a direct call is being processed, so it does not hold up name calls or direct calls.
- If Gemma 4 12B IT is down or busy (wait limit exceeded), the answer is not handed to FrogNano-4B-2609 instead; it goes to the agent.
- Disabling Gemma 4 12B IT: when a marker file exists, the start script doesn't launch the server.
- The watchdog keeps each server alive by calling its `run-*.sh` every 30 seconds.

### Knowledge base (`knowledge/`, `kb.py`, `kb_answer.py`)
Per-topic Markdown notes built up by the research routine, plus `INDEX.md`. For details, see [knowledge-and-research](knowledge-and-research.en.md).

### Research queue (`research_queue.py`)
Queues technical questions that the notes don't cover, wakes the research routine, and once research is done, a local model posts a follow-up answer.

### Routines (agent system)
Routines are automated tasks run by the agent system. This bot has three.

1. **Answer routine** — woken by the relay webhook. It reads the conversation context and the `brief` (note excerpts) and posts a reply with `reply.py`. Requests to modify a repo are handled with a PR (main community server only). On additional servers it only replies directly.
2. **Signal-based research routine** — woken by webhook only when there is a signal worth researching. It investigates queued questions and technical topics that came up in chat, organizes them into `knowledge/` notes, and stores per-channel read positions in `state.json`.
3. **15-minute research refresh routine** — runs every 15 minutes. It first handles questions still waiting in the queue, then picks only notes that were actually read in the last 5 hours (the answer routine's `참조` log entries and local note-answer lookups), checks whether they are outdated, and improves them. It skips notes modified in the last 15 minutes or refreshed less than 60 minutes ago, refreshes at most 2 per run, and exits right away when nothing qualifies.

The routines coordinate with relay **only through files** (the queue file belongs to relay; the routine appends to the completion file). Neither needs to know the other's internals.

### Watchdog (`watchdog.sh`)
Every 30 seconds it checks the relay process and its heartbeat. If the process is gone or the heartbeat hasn't been updated for more than 180 seconds, it restarts relay, and it also keeps the usage notice script, the local model servers and keepawake alive. `start.sh` starts the watchdog only if it isn't already running.

### Helper scripts
- `reply.py` — posts replies. It skips if the message was already answered (duplicate) or if, without `--direct`, it posted in the same channel within the last 120 seconds. Only user mentions are allowed; `@everyone`, `@here` and role mentions are blocked. The author of the replied-to message is not notified.
- `history.py` — fetches recent channel messages (including attachments).
- `typing_indicator.py` — shows the "typing" indicator while processing.
- `usage_notice.py` — for direct calls that the answer routine couldn't respond to for more than 15 minutes, it only says "지금은 응답할 수 없는 상태예요." ("I can't respond right now.") (no model involved). Messages that gate skipped on purpose are excluded.
- `repo_scope.py` — checks whether the requested repo is one the operator maintains (and is not archived).
- `coauthor.py` — builds the trailer that records the requester as a co-author on PR commits.

## Data files (runtime, not in the repository)

| File | Owner | Contents |
|---|---|---|
| `gate_config.json` | human | gate, queue and guard settings (hot-reloaded) |
| `gate-log.jsonl` | relay | decision records: decision, reason, label, work type, note-answer details, server name |
| `gate_skipped.json` | relay | messages handled locally by gate, which the notice script should skip |
| `research_buffer.json`, `research_state.json` | relay | research signal buffer, last wake time |
| `research-queue.jsonl` | relay (routines only read it) | queue items and their status |
| `research-done.jsonl` | research routine (append only) | item completion/failure records |
| `research-queue-log.jsonl`, `research-gate-log.jsonl` | relay | event logs |
| `name-call-log.jsonl`, `brief-log.jsonl` | relay | name-call decisions, wake brief records |
| `interject-log.jsonl` | relay | interjection decisions (probability, decision, rule comparison, fallback reason) |
| `quiet_prompted.json`, `last_seen.json`, `usage_notice_state.json` | relay | interjection cooldown, poller position, notice state |
| `heartbeat` | relay | liveness signal read by the watchdog |
| `knowledge/**` | research routine | notes, index, research log, read positions |

## Secrets
The bot token and webhook secrets are passed only through **environment variables** (plus one file with mode 600), and are never written to configuration or logs on disk. Logs record only status codes.
