# Architecture / Components

[한국어](architecture.md) | **English**

Separate from the diagram in this document, the UML diagrams of the message processing flow, module dependencies and state transitions are in [uml.en.md](uml.en.md).

## Overview

```
discord-relay/                  # project layout (relative paths)
├─ relay.py                     # Discord gateway client, signal detection, batching, webhook POST, queue loop
├─ gate.py                      # decide(): rules + FrogNano-4B-2609 + Gemma 4 12B IT decisions
├─ kb.py / kb_answer.py         # note retrieval (BM25 + distinctive-name rule) / note-based answer generation, rule checks and judge
├─ local_first.py               # local-first answers: note + Perplexity Search API and SerpApi results + page passages -> kb_answer
├─ request_intent.py            # one-sentence request-intent summary (FrogNano-4B-2609) -> reference in the note-answer prompt (2026-12-19)
├─ search_store.py              # Perplexity Search API and SerpApi (fail-open) client, accumulated search store, query cache and request caps
├─ page_markdown.py             # result pages -> Markdown (MarkItDown), background conversion (requested by the DBOS queue), top-3 prefetch
├─ loop_watch.py                # event-loop / process stall logging
├─ research_gate.py             # research wake decisions and starting the research job
├─ research/                  # run.py (signal/scheduled/precheck), scheduler.sh, saved instructions, runs.jsonl, logs/
├─ research_queue.py            # research queue file (research-queue.jsonl) and status handling
├─ dbos_runtime.py              # DBOS 3.9.0 (SQLite) durable queues and workflows: research queue, local fallback, page conversion (2026-12-20)
├─ schemas.py                   # msgspec 0.23.0 schema validation: gate_config.json, DBOS payloads, JSONL queue records (2026-12-20)
├─ r2_notes.py                  # syncs knowledge/ notes with S3-compatible object storage (Cloudflare R2) (2026-12-20)
├─ name_call.py                 # name-call detection (FrogNano-4B-2609 YES/NO, rules on failure)
├─ interject.py                 # interjection decision (FrogNano-4B-2609, prompt in interject_prompt_d.txt)
├─ lang.py                      # reply-language check (English message -> English reply), no model call
├─ doc_attach.py                # converts document attachments with MarkItDown for the local answer path
├─ media_local.py               # answers image, audio and video attachments with one multimodal call to the local Gemma 4 12B IT first, frontier side on failure (2026-12-20)
├─ image_local.py               # thin compatibility shim that re-exports from media_local.py
├─ audio_local.py               # thin compatibility shim that re-exports from media_local.py
├─ deep_research.py             # deep research request detection, no model call
├─ selfmod.py                   # runs the owner's bot-change requests: records the git base commit, commits and pushes after verification, git rollback on failure (2026-12-19)
├─ prefilter.py                 # regexes for technical signals
├─ reply.py                     # post replies (duplicate and cooldown protection)
├─ code_request.py              # code-request detector (regexes, no model call)
├─ reply_origin.py              # origin record (frontier / local, code request or not): store and lookup, at most 300 entries
├─ routine_webhook.py           # answer routine webhook POST and last-result record (secret only from the environment)
├─ frontier/                    # supplementary frontier model pool: pool.py, local_fallback.py, usage.json, dispatch-log.jsonl, local-fallback-queue.jsonl, logs/
├─ history.py, typing_indicator.py, typing_loop.py, usage_notice.py, repo_scope.py, coauthor.py
├─ watchdog-routine-check.py    # check script of the watchdog routine; skips a duplicate run within 180 s of the previous one
├─ start.sh, watchdog.sh, keepawake.sh
├─ gate_config.json             # hot-reloaded configuration (validated by GateConfig in schemas.py)
├─ knowledge/                   # knowledge notes (INDEX.md, research-log.md, per-topic .md, state.json)
├─ search-store/                # search store (store.sqlite3, searches.jsonl, pages/)
├─ test_intent_hint.py          # offline unit tests for the request-intent summary (2026-12-19)
├─ test_dbos_runtime.py         # offline tests for the DBOS durable pipelines (2026-12-20)
├─ test_schemas.py              # offline tests for the msgspec schema validation (2026-12-20)
├─ test_r2_notes.py             # offline unit tests for object-storage note sync (2026-12-20)
├─ test_serpapi_search.py       # offline unit tests for fail-open SerpApi search (2026-12-20)
├─ dbos_system.sqlite, dbos_delivered.sqlite  # DBOS state, duplicate-send ledger (runtime, not in the repository)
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
- Image attachments are downloaded just before a wake, and their local paths are added to the payload (at most 4 per message, 10 MB each, kept for 24 hours). Image, audio (including voice messages) and video attachments on a live message addressed to the bot (`direct` / `bot-followup`), or on the referenced message of a reply or mention-only reply, are first sent by `media_local.py` in one multimodal call to the local Gemma 4 12B IT; on failure it returns `(None, info)` and `gate.py` falls back to the frontier side, where the supplementary frontier models open the downloaded image paths themselves. Audio is transcoded to 16 kHz mono WAV with `ffmpeg`; video is probed with `ffprobe`, then `ffmpeg` samples representative frames (≤ 768 px, 1–4 frames) and, when needed, extracts the audio track.
- Every wake goes through `gated_post` → gate. Gate errors and timeouts simply forward the wake (fail-open).
- DBOS start: `main()` calls `DBOS.launch()` on the same asyncio loop to start the durable background queues (see "Durable background pipelines" below).
- Note pull on startup: `asyncio.create_task` plus `asyncio.to_thread(r2_notes.pull)` restores research notes from object storage in the background. It does not delay Discord gateway readiness, and a failure does not stop startup (fail-open). See "Object storage note sync" below.
- Background loops: research signal loop, research queue loop (every 15 s it looks for pending, completed and timed-out items and enqueues DBOS workflows), image cleanup, heartbeat writing, code-request local fallback loop (`local_fallback_loop`, every 5 s it moves rows from `frontier/local-fallback-queue.jsonl` into the DBOS queue), page conversion poll loop (`page_markdown_poll_loop`, enqueues the DBOS page conversion workflow).
- A REST poller fills in messages that the gateway missed.

### gate (`gate.py`)
`decide(kind, target, recent, now, extra, bot_id)` is the entry point. It is synchronous and never raises (errors become FORWARD).
It rereads `gate_config.json` when its mtime changes (no restart needed). For the decision stages, see [message-flow](message-flow.en.md).

### Local model servers (llama.cpp)
| Server | Port | Model | Purpose |
|---|---|---|---|
| FrogNano-4B-2609 | 127.0.0.1:8091 | FrogNano-4B-2609, Q4_K_M (`frognano-4b-2609-q4_k_m.gguf`) | Fast decisions. Output constrained by a grammar, thinking mode off |
| Gemma 4 12B IT | 127.0.0.1:8092 | Gemma 4 12B IT, QAT Q4_0 (`gemma-4-12b-it-qat-q4_0.gguf`) | Answer writing, intent check, greeting / small-talk / knowledge-list replies and their reviews, fallback judge for note and search answers, local understanding of image, audio and video attachments. Started with `--mmproj`, vision and audio enabled. Lowered priority with `nice` |

- Both bind to localhost only. Context 4096, `--parallel 1`, `--ctx-checkpoints 2` and a bounded prompt cache (`--cache-ram`: FrogNano-4B-2609 640 MB, Gemma 4 12B IT 768 MB). With the default (an 8 GB cache) FrogNano-4B-2609 once grew to 12 GB and was killed for lack of memory. Gemma 4 12B IT quantizes its KV cache to q8_0 (`-fa on -ctk q8_0 -ctv q8_0`), and its prompt cache limit grew from 256 MB to 768 MB. Before, saved prompt states (about 257-1311 MiB) exceeded the 256 MB limit and were dropped almost every time, and even with q8_0 the state of a prompt of about 1900 tokens is about 697 MiB, so 512 MB was not enough. With 768 MB, the beginning of a prompt of about 1900 tokens is restored even when another request runs in between, and the tokens evaluated again dropped from 1903 to 39 (about 40 s -> 2.2 s).
- Threads: FrogNano-4B-2609 `-t 4 -tb 4`, Gemma 4 12B IT `-t 8 -tb 8` (since 2026-12-21, previously `-t 4`). Until 2026-12-21, the generation threads (`-t`) were 4 + 4 so their total stayed within the 8 cores. Before (`-t 8` and `-t 4 -tb 6`), the two took CPU from each other when they ran at the same time, and FrogNano-4B-2609's generation speed dropped to about 3.4 tokens per second (now about 12). Prompt processing (`-tb`) of Gemma 4 12B IT uses all 8 cores: a about 1100-token prompt went from 25 to 47 tokens/s, while FrogNano-4B-2609 running at the same time went from about 90 to 77 tokens/s. Generating the answer itself ran at about 4 tokens/s on the CPU (about 9 after the 2026-12-21 tuning) and is the largest time cost. On 2026-12-21 the generation threads of Gemma 4 12B IT went from 4 to 8. Under the same conditions, generation ran at about 5.4 tokens/s with `-t 4` (f16 KV), about 7.4-7.5 tokens/s with `-t 6`, and about 8.6-9.3 tokens/s with `-t 8`. When both generated at the same time, FrogNano-4B-2609 generated at about 8.5-8.6 tokens/s with Gemma at either `-t 6` or `-t 8` (about 9.2 tokens/s alone).
- **Prompt cache.** Every request sets `cache_prompt`, so the part of a prompt that is identical from the start to the previous request is not evaluated again (one slot per server). `--cache-ram` also keeps the evaluated state of older prompts, so FrogNano-4B-2609's different jobs (work type, classification, interjection) each reuse their fixed instruction part even when they alternate. That is why prompts put fixed instructions first and changing content last. The about 700-token system prompt of Gemma 4 12B IT's answer prompt is reused too. (The judge continuing the answer conversation, `judge_reuse_prefix`, is used only when the Gemma fallback judge runs because the Decisions API is unusable.)
- FrogNano-4B-2609 calls use `_llm_lock`, and Gemma 4 12B IT calls use a separate `_answer_lock`. So name-call detection doesn't wait even when Gemma 4 12B IT is slow. The interjection decision waits only 2 seconds for its turn and otherwise skips quietly (default setting), and it never calls the model while a direct call is being processed, so it does not hold up name calls or direct calls.
- If Gemma 4 12B IT is down or busy (wait limit exceeded), the answer is not handed to FrogNano-4B-2609 instead; it goes to the agent. The judge for note and search answers is the Perplexity Decisions API and does not need Gemma 4 12B IT (Gemma is the fallback only when the API is unusable).
- Disabling Gemma 4 12B IT: when a marker file exists, the start script doesn't launch the server.
- The watchdog keeps each server alive by calling its `run-*.sh` every 30 seconds.

### Knowledge base (`knowledge/`, `kb.py`, `kb_answer.py`)
Per-topic Markdown notes built up by the research jobs (supplementary frontier model), plus `INDEX.md`. Local `knowledge/` is the fast on-disk cache for BM25 retrieval, and the same notes are kept in sync with S3-compatible object storage (Cloudflare R2). For details, see [knowledge-and-research](knowledge-and-research.en.md).

### Local-first answers, search and page text (`local_first.py`, `search_store.py`, `page_markdown.py`)
`local_first.py` gathers the evidence for a local answer: the best note excerpt (900 characters), Perplexity Search API and SerpApi (fail-open) search results (up to 3 queries written by FrogNano-4B-2609, stored and cached in `search-store/`) and passages from the top result pages converted with MarkItDown (the top 3 pages are prefetched before answering, for at most 9 s). It then calls `kb_answer.try_answer`, where Gemma 4 12B IT writes the answer and the rule checks and the judge run. The conversion of pending pages by `page_markdown.py` is run in a separate process by the DBOS queue; it pauses while an answer is being built (`search-store/answer.busy`). Details: [knowledge-and-research](knowledge-and-research.en.md).

### External APIs (Perplexity, SerpApi)
- **Search API** (`search_store.py`): search results for local-first answers, with hourly and daily request caps and a cache.
- **SerpApi** (`search_store.py`, 2026-12-20): a fail-open search provider (`https://serpapi.com/search.json`, configured search engine `serpapi_engine`) that backs up the Perplexity Search API. With the default `serpapi_mode` `"fallback"` it is called only when there is no Perplexity key, the call fails or it returns no results; with `"merge"` the two result lists are merged by URL. `organic_results` are converted to the existing search result format and kept in the same cache and store. HTTP 429, 401, 403 or 5xx, a JSON `"error"`, timeouts, network errors, malformed JSON or a missing key are silently ignored, and after a 401, 403 or 429 or a quota or authentication error an in-memory cooldown of `serpapi_cooldown_s` (900 s) applies. The key is read from a cloud secret store (Key Vault), kept in the mode-0600 file `~/.config/discord-relay/serpapi.key` outside the repository and in memory, re-read every 24 hours, and preloaded by `gate.py` on startup. There are 9 `serpapi_*` settings. Details: "SerpApi search provider" in [knowledge-and-research](knowledge-and-research.en.md).
- **Decisions API** (`kb_answer.py`): the judge for note and search answers, model `pplx-decider-v1.3`. The Gemma 4 12B IT judge takes over only when it is unusable.
- Both use the same API key from a mode-600 file outside the repository. The text that leaves the box is limited ([safety](safety.en.md)).

### Event-loop watch (`loop_watch.py`)
Inside relay, a coroutine stamps the loop every 0.5 s and a separate thread watches it. It logs nothing normally; if the loop is blocked for more than 2 s it logs `loop-lag`, and if the whole process was frozen it logs `process-pause` in `relay.log` ([operations](operations.en.md#gateway-stall-diagnosis)).

### Research queue (`research_queue.py`)
Queues technical questions that the notes don't cover, starts the research job, and once research is done, a local model posts a follow-up answer. Since 2026-12-20, the trigger, the follow-up answer and the timeout forward run as DBOS workflows (see "Durable background pipelines" below).

### Durable background pipelines (DBOS 3.9.0, SQLite) — `dbos_runtime.py`
Since 2026-12-20, only three background pipelines that take long or would be costly to lose on a restart run on **DBOS 3.9.0** (SQLite mode) (`dbos==3.9.0`). DBOS runs on the **same asyncio event loop** as relay.py: `main()` calls `DBOS.launch()` before the Discord client starts, and shuts DBOS down when it ends. The real-time front of the conversation is left as it was.

- **Separate storage.** Workflow, queue and step state lives in `dbos_system.sqlite`, and the ledger that prevents duplicate sends lives in `dbos_delivered.sqlite` (WAL mode). Both are separate files from the search store `search-store/store.sqlite3`.
- **Common rules.** Every workflow uses `WorkflowSerializationFormat.PORTABLE` (JSON only). Instead of Discord objects (`discord.Message`, `discord.TextChannel`), only channel and message identifiers and dicts are passed, and the posting step finds the target by identifier. Every queue has `concurrency=1`, so heavy work runs one job at a time, and recovery is limited to `max_recovery_attempts=3`. Workflow bodies are deterministic; all time, config, file, model, subprocess and Discord I/O happens inside `@DBOS.step()`. So if relay restarts in the middle, finished steps reuse their stored results and the workflow continues from the step where it stopped. Workflow IDs follow fixed rules (for example the item id, or a 30 s bucket), so enqueuing the same job twice collapses into one.
- **Research queue** (`research_trigger_queue`, `research_followup_queue`). `research_queue_loop` only looks for pending, completed and timed-out items every 15 s and enqueues workflows. The workflows are split into the trigger (`research_trigger_workflow`), the follow-up answer (`research_followup_workflow`) and the timeout forward (`research_timeout_workflow`). The expensive Gemma 4 12B IT follow-up answer generation is stored as a step, so it is not redone after a restart. Follow-up posts and forwards are recorded in `dbos_delivered.sqlite` so they are not sent twice. The wait between forward retries is a durable sleep (`DBOS.sleep`). The contract with the external research job, `research-queue.jsonl` / `research-done.jsonl`, is unchanged.
- **Local fallback** (`local_fallback_queue`). The local answer for a code request that failed on the frontier side runs as a durable workflow (`local_fallback_workflow`). Unlike the earlier fire-and-forget handling, the workflow waits until the local answer path (`_gate_then_post`) finishes and records its status. Items older than 30 minutes, or whose payload file is missing, are dropped. Rows that the detached supplementary frontier model pool (`frontier/pool.py`) leaves in `frontier/local-fallback-queue.jsonl` are picked up by `local_fallback_loop` every 5 s and moved into the DBOS queue (a bridge). If moving a row fails, it is put back into the JSONL file. If DBOS has not launched yet, relay also writes to the JSONL file. Whether a row was executed is recorded in `dbos_delivered.sqlite`, so the same row is not handled twice.
- **Page conversion** (`page_markdown_queue`). Instead of the earlier daemon thread, requests made when new search results are saved (`page_markdown.wake()`) and periodic checks (`page_markdown_poll_loop`, every 120 s by default) are grouped into 30 s buckets and put on a `concurrency=1` queue. The workflow runs the conversion only when URLs are pending and the hourly cap is not reached, and the conversion step retries once on failure (`retries_allowed=True`, `max_attempts=2`). The separate `nice -n 10 page_markdown.py worker` process is kept so MarkItDown memory stays isolated from relay.
- **Tests.** `venv/bin/python test_dbos_runtime.py` (7 tests): end-to-end runs of the three pipelines, recovery after a restart without re-running a finished model step, duplicate-send blocking, timeout retry, and `concurrency=1` serialization.

**Deliberately left outside DBOS**
- Real-time `on_message`, batching (`coalesce_s`), typing indicators, fast gate calls (`classify`, `name_call`, `work_type`, `prefilter`, `request_intent`), `ticker()`, `poller()`: writing to SQLite for every message would add latency, and replaying after a restart could send stale answers to conversations that have moved on.
- Direct llama.cpp HTTP calls (`gate._chat`, grammar (GBNF), `cache_prompt`) and the in-memory locks.
- `research_loop()` / `research_gate.check_and_post`: a single hand-off backed by `research_buffer.json`, so there is no intermediate step to preserve, and a failure is retried on the next cycle.
- Detached processes (`frontier/pool.py`, `research/run.py`, `selfmod.py`, `research/scheduler.sh`) and OS supervision (`watchdog.sh`, `keepawake.sh`, etc.): they must keep running independently of relay restarts, and `selfmod.py` changes the code itself, which does not fit workflow replay.

### Config and payload schema validation (msgspec 0.23.0) — `schemas.py`
Since 2026-12-20, `gate_config.json` and the JSON exchanged between modules are validated with **msgspec 0.23.0** (`msgspec==0.23.0`) structs (`schemas.py`). The goal is to catch key typos and type mistakes in an edited config at the moment it is read.

- **`gate_config.json`.** `GateConfig` declares the 251 valid configuration keys and rejects unknown keys (`forbid_unknown_fields=True`). `load_gate_config(path, fallback=None)` validates the file and returns a plain dict with **only the keys present in the file**, so each caller's own `.get(...)` defaults keep working. If the file has a key typo, a wrong value type (for example a string where a number is expected) or malformed JSON, the error is logged once per file modification time and the **last-known-good config** is kept. If no good config has been read yet (cold start), the caller's `fallback` (module defaults) is used. Wired into `gate.config()`, `search_store.cfg()` (`page_markdown` reads its settings through it too), `frontier/pool.py`, `selfmod.py`, `research/run.py`, `reply.py`, `routine_webhook.py`, `watchdog-routine-check.py` and `r2_notes.py`.
- **DBOS workflow payloads.** The arguments of the five workflows are checked on enqueue against strict structs (`ResearchTriggerPayload`, `ResearchFollowupPayload`, `ResearchTimeoutPayload`, `LocalFallbackPayload`, `PageMarkdownBatchPayload`, all rejecting unknown fields). On a mismatch it only logs a warning and passes the payload on, so a pending reply is never dropped because of validation.
- **JSONL queue records.** `ResearchQueueItem` (`research-queue.jsonl`), `ResearchDoneRow` (`research-done.jsonl`) and `LocalFallbackItem` (`frontier/local-fallback-queue.jsonl`) allow extra fields for backward compatibility with older rows. Malformed or schema-invalid rows are skipped (`research_queue.py`, `frontier/local_fallback.py`).
- **System `python3` compatibility.** Detached processes such as `frontier/pool.py`, `research/run.py` and `selfmod.py` run under the system `python3`, which has no msgspec. `schemas.py` therefore imports msgspec optionally and, without it, falls back to the plain standard-library `json` behaviour with no `ImportError` (no validation).
- **Tests.** `venv/bin/python test_schemas.py` (5 tests): the live config validates and returns the same dict as the file; a typo key keeps the last-known-good config and logs once per modification time; wrong-type rejection, cold-start fallback to defaults, malformed JSON and integers accepted for float fields; DBOS payload validation and rejection; JSONL row validation and legacy-row compatibility.

### Routines and research jobs
FORWARD answers are handled first by the supplementary frontier model pool, with the agent-system routine as the fallback; research is handled by **supplementary frontier model** jobs that run directly on this server. All three follow the same file contract.

1. **Answer routine** — FORWARD goes to the supplementary frontier model pool first; only when the pool cannot take it does relay wake the routine through the webhook (`routine_webhook.py`). **For a while since 2026-12-12 21:11 KST the routine's usage was exhausted and the webhook rejected with HTTP 400.** It reads the conversation context and the `brief` (note excerpts) and posts a reply with `reply.py`. Requests to modify a repo are handled with a PR (main community server only). On additional servers it only replies directly.
2. **Signal-based research job** (supplementary frontier model, `run.py signal`) — relay starts it in the background as soon as there is a signal worth researching or a question enters the queue (no webhook). It investigates queued questions and technical topics that came up in chat, organizes them into `knowledge/` notes, and stores per-channel read positions in `state.json`.
3. **45-minute research refresh job** (supplementary frontier model, `run.py scheduled`) — `scheduler.sh`, kept alive by the watchdog, runs it every 45 minutes (`research_scheduled_interval_s` 2700). A script first does a cheap check of the queue and of notes due for a refresh; when there is nothing to do it exits without calling the model. Otherwise It first handles questions still waiting in the queue, then picks only notes that were actually read in the last 5 hours (the answer routine's `참조` log entries and local note-answer lookups), checks whether they are outdated, and improves them. It skips notes modified in the last 15 minutes or refreshed less than 60 minutes ago, refreshes at most 2 per run, and exits right away when nothing qualifies.

Only one research job runs at a time (file lock); a signal that arrives during a run is not dropped but kept and run once more afterwards. Time limits are 15 minutes for signal runs and 10 for scheduled runs; each run is recorded in `runs.jsonl` with its full output in `logs/`. Before the worker starts, `r2_notes.pull()` restores notes from object storage; after a worker actually ran, `r2_notes.push()` uploads changed notes. The end row in `runs.jsonl` records `r2_pulled` / `r2_pushed` counts, and variables whose names start with `R2_` are removed from the worker environment. A failed pull or push does not stop research (fail-open). The routine and the research jobs coordinate with relay **only through files** (the queue file belongs to relay; the research job appends to the completion file). Neither needs to know the other's internals.

### Chat Completions-compatible HTTP API (`api_server.py`) & Cloudflare Tunnel
`api_server.py` is an `aiohttp.web` HTTP server bound strictly to `127.0.0.1:8093` by default so no port is exposed directly to the network.
- **Endpoints:** `GET /health` (unauthenticated, `{"status": "ok"}`), `GET /v1/models` (Bearer auth), and `POST /v1/chat/completions` (Bearer auth, supporting both `stream: false` and `stream: true` SSE).
- **Model routing:** `speedwagon` extracts the latest user message, fetches relevant local knowledge notes via `kb.build_brief()` (fail-open), injects them into the system context while preserving caller system prompts, and forwards to `:8092` (Gemma 4 12B IT). `gemma-4-12b-it` (`:8092`) and `frognano-4b-2609` (`:8091`) proxy directly to the local model servers.
- **Web search for `speedwagon`:** When `api_server_web_search` is on (default), `speedwagon` requests first build the local knowledge brief, then ask FrogNano-4B-2609 (`:8091`, non-thinking, 8 s timeout) whether a web search is needed and for 1-2 search queries. FrogNano gets the latest user message, a short slice of earlier conversation, and the local notes (or `none`); it answers strict JSON `{"need_search": ..., "queries": [...]}` and is told to search for current or recent information, specific products, libraries, versions, people, events, prices or obscure facts that the notes do not answer, and not to search for greetings, self-contained math/logic, or questions the notes already answer. Pure greetings and arithmetic skip this call entirely. If FrogNano fails, times out or returns invalid JSON, a deterministic heuristic decides instead: it searches the cleaned user message when the notes are empty (or the question asks for current information) and the message looks like a factual question. Up to `api_server_web_search_max_queries` (2) queries run through `search_store.search()` (cache plus the configured search providers, `api_server_web_search_timeout_s` 12 s limit). The top results (title, date, URL, snippet; at most about 1,800 characters and 5 results to fit Gemma's 4,096-token context) are added to the system prompt with an instruction to ground the answer in them and cite URLs when helpful. Every step is fail-open: a failure never blocks the answer. Each request logs `kb_chars`, `search_decision`, `search_queries`, `search_hits` and `search_chars` to `api_server.log`. Direct `gemma-4-12b-it` and `frognano-4b-2609` calls never trigger search.
- **Gemma CoT mode & default generation cap:** Requests for `speedwagon` and `gemma-4-12b-it` turn off Gemma 4 12B IT's official thinking per request (`chat_template_kwargs: {"enable_thinking": false}`) and append a system instruction to first write brief reasoning inside a single `<think>...</think>` block (1–4 short lines, no `<reason>` tags or Markdown blockquotes), then the final answer directly after `</think>`. If the caller sends `chat_template_kwargs`, that value is forwarded unchanged. If the caller omits both `max_tokens` and `max_completion_tokens`, the default `api_server_default_max_tokens` (2048) is applied; explicit caller values are always honored. Discord replies are unaffected and keep thinking off as before (`reply_think`).
- **Auth & config:** Validates `Authorization: Bearer <key>` with constant-time comparison (`hmac.compare_digest`) against a single-line mode-`0600` file outside the repository (`~/.config/discord-relay/api.key`). Files looser than `0600` are rejected, and changes are hot-reloaded on mtime change. Twelve config keys (`api_server_enabled`, `api_server_host`, `api_server_port`, `api_server_key_file`, `api_server_timeout_s`, `api_server_kb_brief`, `api_server_default_max_tokens`, `api_server_gemma_disable_thinking`, `api_server_gemma_cot_mode`, `api_server_web_search`, `api_server_web_search_max_queries`, `api_server_web_search_timeout_s`) are validated by `schemas.GateConfig`.
- **Public exposure:** `cloudflared tunnel --protocol http2 run --token-file ~/.config/discord-relay/cloudflared-<name>.token` runs a remotely-managed Cloudflare Tunnel forwarding HTTPS requests to `http://127.0.0.1:8093`.

### Watchdog (`watchdog.sh`)
Checks the relay process and heartbeat every 30 seconds. If the process is gone or the heartbeat is older than 180 seconds, it restarts relay, and also keeps the usage-notice script, the local model servers, the Chat Completions-compatible HTTP API server (`api_server.py`), the `cloudflared` tunnel (when the token file exists), the 45-minute research refresh script, and keepawake running. `start.sh` launches `api_server.py`, `cloudflared`, and the watchdog if not already running.

### Helper scripts
- `reply.py` — posts replies. It skips if the message was already answered (duplicate) or if, without `--direct`, it posted in the same channel within the last 120 seconds. Only user mentions are allowed; `@everyone`, `@here` and role mentions are blocked. The author of the replied-to message is not notified.
- `history.py` — fetches recent channel messages (including attachments).
- `typing_indicator.py` — shows the "typing" indicator while processing.
- `typing_loop.py` — while local models process a direct call or a bot-followup message, and while `media_local.py` handles image, audio or video attachments locally, the relay itself refreshes the "typing" indicator about every 8 seconds. It is reference counted per channel, so it stops only when every message being processed in that channel is done, and when the message is forwarded the existing `typing_indicator.py` takes over.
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
| `frontier/usage.json`, `dispatch-log.jsonl`, `local-fallback-queue.jsonl`, `routine-state.json`, `logs/` | pool, relay | usage and cooldown per model, selection records, local fallback queue for code requests (rows left by the detached pool are moved into the DBOS queue by relay), last routine hand-off result (status code and time only), full output per run |
| `dbos_system.sqlite` | relay (`dbos_runtime.py`) | DBOS workflow, queue and step state |
| `dbos_delivered.sqlite` | relay (`dbos_runtime.py`) | duplicate-send ledger (WAL mode): follow-up posts, forwards, local fallback runs |
| `search-store/**` | relay, page worker | Perplexity Search API and SerpApi results (`store.sqlite3`, `searches.jsonl`), converted pages (`pages/`), `answer.busy` marker |
| `quiet_prompted.json`, `last_seen.json`, `usage_notice_state.json` | relay | interjection cooldown, poller position, notice state |
| `heartbeat` | relay | liveness signal read by the watchdog |
| `knowledge/**` | research jobs, answer routine (`참조` entries), `r2_notes.py` | notes, index, research log, read positions. Local BM25 cache, kept in sync with object storage |
| `.r2-sync.lock` | `r2_notes.py` | advisory lock for sync of the default `knowledge/` folder |
| `research/runs.jsonl`, `logs/`, `payloads/` | research jobs | run records (start, end, exit code, duration, `r2_pulled` / `r2_pushed`), full output, received wake payloads |

## Secrets
The bot token and webhook secrets are passed only through **environment variables** (plus one file with mode 600), and are never written to configuration or logs on disk. Logs record only status codes. Object-storage access keys are read from a cloud secret store (Key Vault) and kept in memory only for 1 hour; if the store cannot be reached, environment variables or a mode-0600 local file are used. The values are never logged. The SerpApi key is read from the same secret store and kept in the mode-0600 file `~/.config/discord-relay/serpapi.key` outside the repository and in memory; HTTP exception strings, which can contain the request URL with the key, are not recorded.

## Object storage note sync (`r2_notes.py`)
Since 2026-12-20, research notes are kept in sync with S3-compatible object storage (Cloudflare R2). Signing uses AWS SigV4 (`region="auto"`, `service="s3"`, path-style) with the standard library and `requests`, and no extra package. Account, bucket and vault names live only in configuration; this document uses placeholders such as `<account-id>`, `<bucket>` and `<vault-name>`.

- **Local folder is the cache.** Retrieval (`kb.py`) still reads only local `knowledge/`. Object storage restores notes when a host is new or the disk is empty, and keeps notes that research writes.
- **Commands.** `pull()`, `push()`, `sync()`, `status()`; CLI: `python3 r2_notes.py status|pull|push|sync`.
- **Sync rules.** An MD5 ETag (including a weak `W/"..."` form) decides whether content is the same. When content differs, a remote note is downloaded only if its `LastModified` is more than 1 second newer than the local mtime. A downloaded file is written to a temp file, swapped in with `os.replace`, and given the remote time with `os.utime`. Sync of the default folder uses the advisory lock `.r2-sync.lock`. Dotfiles, temp files, path traversal, non-`.md` files, and files whose name contains `.bak` or ends in `.tmp` are skipped. A file deleted on one side is not deleted on the other.
- **Credentials.** The cloud secret store (Key Vault) is tried first and cached in memory only for 1 hour. After a failure, it is not retried for 5 minutes. Next come environment variables, then `.r2_credentials.json` only when its mode is 0600. A file with more open permissions is ignored.
- **Fail-open.** If sync is off, credentials are missing, or the store is unreachable, relay, BM25 retrieval and research keep going.
- **Config.** `r2_notes_enabled` (default true; false turns it off), `r2_account_id`, `r2_bucket`, `r2_prefix` (default `knowledge/`), `r2_kv_vault`, `r2_kv_access_key_secret`, `r2_kv_secret_key_secret`, `r2_timeout_s` (default 20 s). Validated by `schemas.py`.
- **Tests.** `venv/bin/python test_r2_notes.py` (8 tests): path checks, SigV4 signing, pull/push/sync convergence, fail-open behaviour, 0600 enforcement, and stripping `R2_` environment variables from the research worker.

## Supplementary frontier model pool
- **Three supplementary frontier models:** there are now three supplementary frontier models running headless on this server. `frontier/pool.py` gives each job to whichever has headroom at that moment.
- **What they do:** research (signal and queue wakes, the 45-minute refresh) and FORWARD work (tasks that need tools, repo-change PRs, questions the local models could not answer, and research-queue follow-up forwards).
- **Usage measurement:** all three models expose their plan usage (percent used) and reset times. For the first, the pool reads the usage events in its run output (5-hour and 7-day windows); for the second, the usage info in its session records (primary and secondary windows); for the third, the remaining share of its weekly limit from a usage query command (stored as percent used). The result is stored in `frontier/usage.json`. It is refreshed from the newest records right before each choice (the third once a minute, a query that makes no model call), and a window past its reset time counts as 0%. If the third model's usage has never been read, its headroom counts as unknown.
- **Selection:** skip a model that is in cooldown or at 98% or more in any window; among the rest pick the one with more headroom; within 10 points, pick the less recently used one, then the configured preference. A model with unknown headroom ranks after any model with known headroom and is used only when no model with known headroom is eligible.
- **Limit, auth or unavailable errors (quota exceeded, logged out, executable missing):** that model goes into cooldown until its reset time (30 minutes if unknown), and if nothing was posted yet the job is retried on the other model at once.
- **Concurrency:** one job per model at a time. Research and FORWARD can run at the same time on different models. If all are busy, a direct call waits up to 60 s, other FORWARDs 180 s, research 120 s.
- **Fallback (routine):** if no model has headroom, none frees up in time, or a run fails before posting anything, the wake goes to the answer routine webhook as before. Before falling back, the pool checks whether the bot already posted in that channel, so there is no double reply. Research with no headroom stays queued, and the existing "forward to the routine after 2 hours" rule still applies.
- **Answer instructions:** the answer routine's instructions are used verbatim with three changes: the payload is given inline in the run, a final "FATAL:" line replaces the call that reported problems upward (the run then counts as failed), and web search replaces the X search tools. reply.py usage, restraint, PRs against the dev branch with the co-author trailer, safety rules and never naming the model stay exactly the same.
- **Timeouts:** 15 minutes for repo requests, 8 minutes for other FORWARDs. Research keeps 15 minutes (signal) and 10 minutes (scheduled).
- **Permissions:** nothing waits for a human to approve a step. The first model runs with a tool allowlist in a no-prompt mode; the second with no approvals, full access without a sandbox and live web search; the third in a mode that auto-approves every tool request without asking (it also skips the workspace trust prompt). So all three can use the shell, the network and write settings and caches in the home folder (checked for real: login status, writing the settings folder, creating a cache folder, querying a repository remote). Webhook secrets and Perplexity keys are removed from the run environment.
- **Logs:** `frontier/dispatch-log.jsonl` (model chosen, why, models skipped and why, fallback reason), `forward_via` in the gate log (`pool` or `routine`), full output in `frontier/logs/` (mode 600).
- **Config (gate_config.json, re-read on every run):** `forward_backend` (`pool` by default, `routine` = POST the webhook as before), `pool_engines` (the model list, three for now), `pool_preference`, `pool_max_used_percent` 98, `pool_tie_margin` 10, `pool_cooldown_default_s` 1800, `pool_forward_wait_direct_s` 60, `pool_forward_wait_s` 180, `pool_forward_timeout_s` 480, `pool_forward_timeout_repo_s` 900, `pool_research_wait_s` 120.
- **Checks and tests:** `python3 frontier/pool.py status` (usage, headroom, cooldown and next choice per model), `python3 tmp/pool_test63.py` (8 samples, no model calls), `python3 tmp/pool_test65.py` (8 samples: three-model selection and parsing of the third model's output and usage, fake executables, no model calls).
- **Rollback (third model only):** remove its entry from `pool_engines` (no restart needed). If its executable is missing or it is logged out, it goes into cooldown by itself and is skipped.
- **Code requests:** a direct call that asks for code skips the local answer and is forwarded straight to the pool (pool -> answer routine -> the local path only when neither works). Detection is rule-based (`code_request.py`); whether the frontier side is usable is decided up front from the pool's cooldowns and usage and the routine hand-off state. See the "Code requests go to the frontier side first" section of [message-flow](message-flow.en.md). A short "language + code" request is caught too, and a follow-up to a bot answer inherits the routing when its parent was a code request or the answer came from the frontier side (origin record reply_origin.py, setting code_request_inherit).
- **Rollback:** `"forward_backend": "routine"` (no restart needed), or restore the earlier files from git history and restart the relay.
