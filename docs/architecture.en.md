# Architecture / Components

[한국어](architecture.md) | **English**

Separate from the diagram in this document, the UML diagrams of the message processing flow, module dependencies and state transitions are in [uml.en.md](uml.en.md).

## Overview

```
discord-relay/                  # project layout (relative paths)
├─ relay.py                     # Discord gateway client, signal detection, batching, webhook POST, queue loop
├─ gate.py                      # decide(): rules + FrogNano-4B-2609 + Gemma 4 12B IT decisions
├─ kb.py / kb_answer.py         # note retrieval (BM25 + distinctive-name rule) / note-based answer generation, rule checks and judge
├─ local_first.py               # local-first answers: note + Perplexity Search API results + page passages -> kb_answer
├─ request_intent.py            # one-sentence request-intent summary (FrogNano-4B-2609) -> reference in the note-answer prompt (2026-12-19)
├─ search_store.py              # Perplexity Search API client, accumulated search store, query cache and request caps
├─ page_markdown.py             # result pages -> Markdown (MarkItDown), background worker, top-3 prefetch
├─ loop_watch.py                # event-loop / process stall logging (bak57)
├─ research_gate.py             # research wake decisions and starting the research job (bak62)
├─ research/                  # run.py (signal/scheduled/precheck), scheduler.sh, saved instructions, runs.jsonl, logs/ (bak62)
├─ research_queue.py            # research queue and follow-up answer tick
├─ name_call.py                 # name-call detection (FrogNano-4B-2609 YES/NO, rules on failure)
├─ interject.py                 # interjection decision (FrogNano-4B-2609, prompt in interject_prompt_d.txt)
├─ lang.py                      # reply-language check (English message -> English reply), no model call (bak74)
├─ doc_attach.py                # converts document attachments with MarkItDown for the local answer path (bak81)
├─ deep_research.py             # deep research request detection, no model call (bak72, bak73)
├─ selfmod.py                   # runs the owner's bot-change requests: records the git base commit, commits and pushes after verification, git rollback on failure (bak76, 2026-12-19)
├─ prefilter.py                 # regexes for technical signals
├─ reply.py                     # post replies (duplicate and cooldown protection)
├─ code_request.py              # code-request detector (regexes, no model call) (bak66)
├─ reply_origin.py              # origin record (frontier / local, code request or not): store and lookup, at most 300 entries (bak69)
├─ routine_webhook.py           # answer routine webhook POST and last-result record (secret only from the environment)
├─ frontier/                    # supplementary frontier model pool (bak63): pool.py, local_fallback.py, usage.json, dispatch-log.jsonl, local-fallback-queue.jsonl, logs/
├─ history.py, typing_indicator.py, usage_notice.py, repo_scope.py, coauthor.py
├─ watchdog-routine-check.py    # check script of the watchdog routine; skips a duplicate run within 180 s of the previous one
├─ start.sh, watchdog.sh, keepawake.sh
├─ gate_config.json             # hot-reloaded configuration
├─ knowledge/                   # knowledge notes (INDEX.md, research-log.md, per-topic .md, state.json)
├─ search-store/                # search store (store.sqlite3, searches.jsonl, pages/)
├─ test_intent_hint.py          # offline unit tests for the request-intent summary (2026-12-19)
└─ tmp/                         # test and evaluation scripts
local-llm/
├─ run-llama.sh                 # starts the FrogNano-4B-2609 server (called by the watchdog)
├─ run-gemma.sh                 # starts the Gemma 4 12B IT server
└─ models/                      # GGUF model files
```

## Components

### relay (`relay.py`)
A discord.py gateway client (intents: guilds, guild_messages, message_content, dm_messages).
- Detects the **signals** of every message and collects ordinary conversation into per-channel **batches** (whichever comes first: 45 s of quiet, or 20 s when the batch has technical signals; 15 messages; 4 minutes).
- Mentions and replies to bot messages skip batching and are processed **immediately**.
- Image attachments are downloaded just before a wake, and their local paths are added to the payload (at most 4 per message, 10 MB each, kept for 24 hours). Since bak70 the supplementary frontier models open the images at these paths themselves.
- Every wake goes through `gated_post` → gate. Gate errors and timeouts simply forward the wake (fail-open).
- Background loops: research signal loop, research queue loop (15 s polling), image cleanup, heartbeat writing, code-request local fallback loop (`local_fallback_loop`, checks the fallback queue every 5 s, bak66).
- A REST poller fills in messages that the gateway missed.

### gate (`gate.py`)
`decide(kind, target, recent, now, extra, bot_id)` is the entry point. It is synchronous and never raises (errors become FORWARD).
It rereads `gate_config.json` when its mtime changes (no restart needed). For the decision stages, see [message-flow](message-flow.en.md).

### Local model servers (llama.cpp)
| Server | Port | Model | Purpose |
|---|---|---|---|
| FrogNano-4B-2609 | 127.0.0.1:8091 | FrogNano-4B-2609, Q4_K_M (`frognano-4b-2609-q4_k_m.gguf`) | Fast decisions. Output constrained by a grammar, thinking mode off |
| Gemma 4 12B IT | 127.0.0.1:8092 | Gemma 4 12B IT, QAT Q4_0 (`gemma-4-12b-it-qat-q4_0.gguf`) | Answer writing, intent check, greeting / small-talk / knowledge-list replies and their reviews, fallback judge for note and search answers. Lowered priority with `nice` |

- Both bind to localhost only. Context 4096, `--parallel 1`, `--ctx-checkpoints 2` and a bounded prompt cache (`--cache-ram`: FrogNano-4B-2609 640 MB, Gemma 4 12B IT 256 MB). With the default (an 8 GB cache) FrogNano-4B-2609 once grew to 12 GB and was killed for lack of memory.
- Threads: FrogNano-4B-2609 `-t 4 -tb 4`, Gemma 4 12B IT `-t 4 -tb 8`. The generation threads (`-t`) are 4 + 4 so their total stays within the 8 cores. Before (`-t 8` and `-t 4 -tb 6`), the two took CPU from each other when they ran at the same time, and FrogNano-4B-2609's generation speed dropped to about 3.4 tokens per second (now about 12). Since bak56 prompt processing (`-tb`) of Gemma 4 12B IT uses all 8 cores: a about 1100-token prompt went from 25 to 47 tokens/s, while FrogNano-4B-2609 running at the same time went from about 90 to 77 tokens/s. Generating the answer itself runs at about 4 tokens/s on the CPU and is the largest time cost.
- **Prompt cache.** Every request sets `cache_prompt`, so the part of a prompt that is identical from the start to the previous request is not evaluated again (one slot per server). `--cache-ram` also keeps the evaluated state of older prompts, so FrogNano-4B-2609's different jobs (work type, classification, interjection) each reuse their fixed instruction part even when they alternate. That is why prompts put fixed instructions first and changing content last. The about 700-token system prompt of Gemma 4 12B IT's answer prompt is reused too. (The judge continuing the answer conversation, `judge_reuse_prefix`, is used only when the Gemma fallback judge runs because the Decisions API is unusable.)
- FrogNano-4B-2609 calls use `_llm_lock`, and Gemma 4 12B IT calls use a separate `_answer_lock`. So name-call detection doesn't wait even when Gemma 4 12B IT is slow. The interjection decision waits only 2 seconds for its turn and otherwise skips quietly (default setting), and it never calls the model while a direct call is being processed, so it does not hold up name calls or direct calls.
- If Gemma 4 12B IT is down or busy (wait limit exceeded), the answer is not handed to FrogNano-4B-2609 instead; it goes to the agent. The judge for note and search answers is the Perplexity Decisions API and does not need Gemma 4 12B IT (Gemma is the fallback only when the API is unusable).
- Disabling Gemma 4 12B IT: when a marker file exists, the start script doesn't launch the server.
- The watchdog keeps each server alive by calling its `run-*.sh` every 30 seconds.

### Knowledge base (`knowledge/`, `kb.py`, `kb_answer.py`)
Per-topic Markdown notes built up by the research jobs (supplementary frontier model), plus `INDEX.md`. For details, see [knowledge-and-research](knowledge-and-research.en.md).

### Local-first answers, search and page text (`local_first.py`, `search_store.py`, `page_markdown.py`)
`local_first.py` gathers the evidence for a local answer: the best note excerpt (900 characters), Perplexity Search API results (up to 3 queries written by FrogNano-4B-2609, stored and cached in `search-store/`) and passages from the top result pages converted with MarkItDown (the top 3 pages are prefetched before answering, for at most 9 s). It then calls `kb_answer.try_answer`, where Gemma 4 12B IT writes the answer and the rule checks and the judge run. `page_markdown.py` also runs a background worker that converts pending pages; it pauses while an answer is being built (`search-store/answer.busy`). Details: [knowledge-and-research](knowledge-and-research.en.md).

### External APIs (Perplexity)
- **Search API** (`search_store.py`): search results for local-first answers, with hourly and daily request caps and a cache.
- **Decisions API** (`kb_answer.py`): the judge for note and search answers, model `pplx-decider-v1.3`. The Gemma 4 12B IT judge takes over only when it is unusable.
- Both use the same API key from a mode-600 file outside the repository. The text that leaves the box is limited ([safety](safety.en.md)).

### Event-loop watch (`loop_watch.py`, bak57)
Inside relay, a coroutine stamps the loop every 0.5 s and a separate thread watches it. It logs nothing normally; if the loop is blocked for more than 2 s it logs `loop-lag`, and if the whole process was frozen it logs `process-pause` in `relay.log` ([operations](operations.en.md#gateway-stall-diagnosis-bak57)).

### Research queue (`research_queue.py`)
Queues technical questions that the notes don't cover, starts the research job, and once research is done, a local model posts a follow-up answer.

### Routines and research jobs
FORWARD answers are handled first by the supplementary frontier model pool (bak63) with the agent-system routine as the fallback; since bak62, research is handled by **supplementary frontier model** jobs that run directly on this server. All three follow the same file contract.

1. **Answer routine** — FORWARD goes to the supplementary frontier model pool first; only when the pool cannot take it does relay wake the routine through the webhook (`routine_webhook.py`). **For a while since 2026-12-12 21:11 KST the routine's usage was exhausted and the webhook rejected with HTTP 400.** It reads the conversation context and the `brief` (note excerpts) and posts a reply with `reply.py`. Requests to modify a repo are handled with a PR (main community server only). On additional servers it only replies directly.
2. **Signal-based research job** (supplementary frontier model since bak62, `run.py signal`) — relay starts it in the background as soon as there is a signal worth researching or a question enters the queue (no webhook). It investigates queued questions and technical topics that came up in chat, organizes them into `knowledge/` notes, and stores per-channel read positions in `state.json`.
3. **45-minute research refresh job** (supplementary frontier model since bak62, `run.py scheduled`) — `scheduler.sh`, kept alive by the watchdog, runs it every 45 minutes (bak67, `research_scheduled_interval_s` 2700). A script first does a cheap check of the queue and of notes due for a refresh; when there is nothing to do it exits without calling the model. Otherwise It first handles questions still waiting in the queue, then picks only notes that were actually read in the last 5 hours (the answer routine's `참조` log entries and local note-answer lookups), checks whether they are outdated, and improves them. It skips notes modified in the last 15 minutes or refreshed less than 60 minutes ago, refreshes at most 2 per run, and exits right away when nothing qualifies.

Only one research job runs at a time (file lock); a signal that arrives during a run is not dropped but kept and run once more afterwards. Time limits are 15 minutes for signal runs and 10 for scheduled runs; each run is recorded in `runs.jsonl` with its full output in `logs/`. The routine and the research jobs coordinate with relay **only through files** (the queue file belongs to relay; the research job appends to the completion file). Neither needs to know the other's internals.

### Watchdog (`watchdog.sh`)
Every 30 seconds it checks the relay process and its heartbeat. If the process is gone or the heartbeat hasn't been updated for more than 180 seconds, it restarts relay, and it also keeps the usage notice script, the local model servers, the 45-minute research refresh script (bak62) and keepawake alive. `start.sh` starts the watchdog only if it isn't already running.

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
| `research-queue.jsonl` | relay (research jobs only read it) | queue items and their status |
| `research-done.jsonl` | research job (append only) | item completion/failure records |
| `research-queue-log.jsonl`, `research-gate-log.jsonl` | relay | event logs |
| `name-call-log.jsonl`, `brief-log.jsonl` | relay | name-call decisions, wake brief records |
| `interject-log.jsonl` | relay | interjection decisions (probability, decision, rule comparison, fallback reason) |
| `frontier/usage.json`, `dispatch-log.jsonl`, `local-fallback-queue.jsonl`, `routine-state.json`, `logs/` | pool, relay | usage and cooldown per model, selection records, local fallback queue for code requests, last routine hand-off result (status code and time only), full output per run (bak63, bak66) |
| `search-store/**` | relay, page worker | Perplexity Search API results (`store.sqlite3`, `searches.jsonl`), converted pages (`pages/`), `answer.busy` marker |
| `quiet_prompted.json`, `last_seen.json`, `usage_notice_state.json` | relay | interjection cooldown, poller position, notice state |
| `heartbeat` | relay | liveness signal read by the watchdog |
| `knowledge/**` | research jobs, answer routine (`참조` entries) | notes, index, research log, read positions |
| `research/runs.jsonl`, `logs/`, `payloads/` | research jobs | run records (start, end, exit code, duration), full output, received wake payloads (bak62) |

## Secrets
The bot token and webhook secrets are passed only through **environment variables** (plus one file with mode 600), and are never written to configuration or logs on disk. Logs record only status codes.

## Supplementary frontier model pool (bak63, bak65)
- **Three supplementary frontier models:** there are now three supplementary frontier models running headless on this server (two in bak63, the third added in bak65). `frontier/pool.py` gives each job to whichever has headroom at that moment.
- **What they do:** research (signal and queue wakes, the 45-minute refresh) and FORWARD work (tasks that need tools, repo-change PRs, questions the local models could not answer, and research-queue follow-up forwards).
- **Usage measurement:** all three models expose their plan usage (percent used) and reset times. For the first, the pool reads the usage events in its run output (5-hour and 7-day windows); for the second, the usage info in its session records (primary and secondary windows); for the third, the remaining share of its weekly limit from a usage query command (stored as percent used). The result is stored in `frontier/usage.json`. It is refreshed from the newest records right before each choice (the third once a minute, a query that makes no model call), and a window past its reset time counts as 0%. If the third model's usage has never been read, its headroom counts as unknown.
- **Selection:** skip a model that is in cooldown or at 85% or more in any window; among the rest pick the one with more headroom; within 10 points, pick the less recently used one, then the configured preference. A model with unknown headroom ranks after any model with known headroom and is used only when no model with known headroom is eligible.
- **Limit, auth or unavailable errors (quota exceeded, logged out, executable missing):** that model goes into cooldown until its reset time (30 minutes if unknown), and if nothing was posted yet the job is retried on the other model at once.
- **Concurrency:** one job per model at a time. Research and FORWARD can run at the same time on different models. If all are busy, a direct call waits up to 60 s, other FORWARDs 180 s, research 120 s.
- **Fallback (routine):** if no model has headroom, none frees up in time, or a run fails before posting anything, the wake goes to the answer routine webhook as before. Before falling back, the pool checks whether the bot already posted in that channel, so there is no double reply. Research with no headroom stays queued, and the existing "forward to the routine after 2 hours" rule still applies.
- **Answer instructions:** the answer routine's instructions are used verbatim with three changes: the payload is given inline in the run, a final "FATAL:" line replaces the call that reported problems upward (the run then counts as failed), and web search replaces the X search tools. reply.py usage, restraint, PRs against the dev branch with the co-author trailer, safety rules and never naming the model stay exactly the same.
- **Timeouts:** 15 minutes for repo requests, 8 minutes for other FORWARDs. Research keeps 15 minutes (signal) and 10 minutes (scheduled).
- **Permissions:** nothing waits for a human to approve a step. The first model runs with a tool allowlist in a no-prompt mode; the second with no approvals, full access without a sandbox (bak64) and live web search; the third in a mode that auto-approves every tool request without asking (it also skips the workspace trust prompt). So all three can use the shell, the network and write settings and caches in the home folder (checked for real: login status, writing the settings folder, creating a cache folder, querying a repository remote). Webhook secrets and Perplexity keys are removed from the run environment.
- **Logs:** `frontier/dispatch-log.jsonl` (model chosen, why, models skipped and why, fallback reason), `forward_via` in the gate log (`pool` or `routine`), full output in `frontier/logs/` (mode 600).
- **Config (gate_config.json, re-read on every run):** `forward_backend` (`pool` by default, `routine` = POST the webhook as before), `pool_engines` (the model list, three for now), `pool_preference`, `pool_max_used_percent` 85, `pool_tie_margin` 10, `pool_cooldown_default_s` 1800, `pool_forward_wait_direct_s` 60, `pool_forward_wait_s` 180, `pool_forward_timeout_s` 480, `pool_forward_timeout_repo_s` 900, `pool_research_wait_s` 120.
- **Checks and tests:** `python3 frontier/pool.py status` (usage, headroom, cooldown and next choice per model), `python3 tmp/pool_test63.py` (8 samples, no model calls), `python3 tmp/pool_test65.py` (8 samples: three-model selection and parsing of the third model's output and usage, fake executables, no model calls).
- **Rollback (third model only):** remove its entry from `pool_engines` (no restart needed). If its executable is missing or it is logged out, it goes into cooldown by itself and is skipped.
- **Code requests (bak66):** a direct call that asks for code skips the local answer and is forwarded straight to the pool (pool -> answer routine -> the local path only when neither works). Detection is rule-based (`code_request.py`); whether the frontier side is usable is decided up front from the pool's cooldowns and usage and the routine hand-off state. See the bak66 section of [message-flow](message-flow.md). Since bak69 a short "language + code" request is caught too, and a follow-up to a bot answer inherits the routing when its parent was a code request or the answer came from the frontier side (origin record reply_origin.py, setting code_request_inherit).
- **Rollback:** `"forward_backend": "routine"` (no restart needed), or restore the `.bak63` files and restart the relay.
