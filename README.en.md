# ai-speedwagon

[한국어](README.md) | **English**

This repository documents how the Discord bot **Technical Speedwagon** (nicknames: 냥미네이터 / 스피드웨건) is put together today. It describes the **structure and how it works**, not the code.

## What it is

A bot that runs on the Discord servers of a technical community. It answers when someone calls it by mention or reply, and it joins technical conversations only when needed.
The core idea is **separation of roles**.

| Role | Handled by | What it does |
|---|---|---|
| Fast decisions | Small local model **FrogNano-4B-2609 (Q4_K_M)** | Message classification (SOCIAL/TECH/HARD), work type (WORK/RESEARCH) together with 0–3 search queries, request intent detection (one-sentence summary), name calls, interjection decisions, whether research is needed, automatic API conversation title generation |
| Answer writing | Local model **Gemma 4 12B IT** (QAT Q4_0) | Short answers from notes + search results (with an intent check), greeting / small-talk / knowledge-list replies and their reviews, and the fallback for the answer judge |
| Answer judge · search | **Perplexity Decisions API** (`pplx-decider-v1.3`), **Perplexity Search API** | Judges note and search answers PASS/FAIL (about 0.3 s) and supplies search results for local answers (backed up by multi-search-engine failover). Only search queries and the excerpt, question and answer for the judge leave the box |
| Work | Whichever of the three **supplementary frontier models** on this server has headroom; fallback: the **agent system** built on a frontier model (answer routine) | Tasks that need tools, PRs that modify repos, questions the local models couldn't answer |
| Research | **Supplementary frontier model** jobs that run directly on this server (whichever of the models has headroom) | Web research, writing and refreshing knowledge notes |

## Design goals

1. **Cheap and fast.** For common questions, a local model answers right away from the knowledge notes. The agent is woken only when truly needed.
2. **Agents do the work, local models do the talking.** Tasks involving tools, files or repos go to the agent. Questions that can be answered in words, such as explanations, comparisons and recommendations, are answered by a local model after research.
3. **It doesn't reveal its identity.** The bot never says which model or provider it runs on. Two layers prevent this: question routing and an output filter.
4. **It fails safely.** If a local model is down or slow, or its decision is unclear, the bot doesn't make up an answer; it hands the message to the agent (fail-open / forward).
5. **It's quiet.** Several layers of rate limiting and duplicate prevention keep it from talking too much in a channel.
6. **It's reversible.** Most features can be turned off with a single flag in the config file, and every change is kept as a git commit.

## Architecture at a glance

```mermaid
flowchart LR
  D[Discord gateway] --> R[relay<br/>collect messages · detect signals]
  R --> G[gate.decide<br/>rules + FrogNano-4B-2609 + Gemma 4 12B IT]
  G -->|LOCAL| P[reply.py<br/>post reply to Discord]
  G -->|QUEUE| Q[(research queue)]
  G -->|FORWARD| FP[supplementary frontier model pool<br/>picks the one with headroom]
  FP --> P
  FP -.->|no headroom or failed before posting| W[webhook<br/>to the answer routine]
  W -.->|code request and routine unusable| L[local answer path<br/>notes + search + Gemma 4 12B IT]
  L --> P
  W --> A[Answer routine<br/>agent system]
  A --> P
  Q --> RR[Research job<br/>supplementary frontier model pool]
  S[Signal-based research wake] --> RR
  H[45-minute research refresh job] --> RR
  RR --> K[(knowledge/ notes)]
  K --> G
  G <--> SS[(search-store/<br/>local SQLite + pages cache)]
  SS <--> D1[(Cloudflare D1<br/>speedwagon-search)]
  SS <--> O
  K <--> O[(Cloudflare R2<br/>knowledge/ · search-pages/)]
  RR -->|research-done| R
  R -->|follow-up answer from notes| P
  F[FrogNano-4B-2609 :8091] <--> G
  M[Gemma 4 12B IT :8092] <--> G
  G <--> PS[Perplexity Search API]
  G <-.-> SA[Multi-search-engine<br/>failover]
  G -->|judge| PD[Perplexity Decisions API]
```

## Message flow in brief

1. relay receives a Discord message and detects its **signals** (mention/reply, name call, technical question, …).
2. Before any agent is woken, **gate** looks at the message first. The order is: rules → identity guard → FrogNano-4B-2609 classification → FrogNano-4B-2609 work type (+ search queries) & request intent detection → local-first answer by Gemma 4 12B IT (best note + Perplexity Search API results, applying the detected intent) → judge (Perplexity Decisions API).
3. The result is one of **LOCAL** (a local model answers right away), **QUEUE** (research first, then a local model answers), **FORWARD** (pass to the agent) or **SKIP** (do nothing).
4. Research jobs of the supplementary frontier model on this server (signal runs and 45-minute refresh runs) do the research and build it into knowledge notes. When it finishes, relay posts a follow-up answer to the original question from those notes.

- **Where the time goes (measured):** writing the answer with Gemma 4 12B IT takes about 35–60 s and is the main cost. FrogNano-4B-2609 calls take about 1–3 s, and the judge about 0.2–0.3 s (the old Gemma judge took about 15 s).

- **Interjections use the same path:** an interjection goes note answer → local first → research queue like the other paths and is skipped quietly when nothing is answerable. A short follow-up such as "answer again" uses the preceding question and the bot's earlier answer as context.
- **Research by the supplementary frontier model:** the two hosted research routines (signal-based, 15-minute refresh) were deleted, and the same instructions now run headless with the supplementary frontier model on this server. Signal and queue wakes start the runner in the background instead of calling a webhook, and a loop script kept alive by the watchdog handles the 45-minute refresh. Every run searches the web afresh with the supplementary frontier model's own search tool. The relay's Search API is not called by research, and the accumulated Markdown-converted pages are a read-only reference that makes no API call.
- **Scheduled research every 45 minutes, queue acknowledgement:** the scheduled research refresh runs every 45 minutes (`research_scheduled_interval_s`, default 2700 s). When a question is put in the research queue, a short acknowledgement is posted as a reply to the original question, picked at random from 14 variants. Examples: "잠깐만요, 찾아보고 이어서 답할게요." ("One moment, I'll look it up and answer after that."), "냐옹, 제가 찾아보고 이어서 답할게요 😺" ("Meow, I'll look it up and answer after that."), "한번 살펴보고 올게요. 확인되는 대로 답할게요." ("I'll go take a look and answer once I've checked."). Duplicates and interjections get none (setting `research_queue_ack_interject` false). The follow-up answer does not edit the acknowledgement; it is posted as a new reply to the original question.
- **Nudges with no content of their own:** messages such as "answer me", "still waiting?", "more detail" or "why?" use the same person's earlier request as the effective question for search queries, note selection, search and the research queue (`nudge_ctx_resolve`).
- **1:1 DMs:** a DM from a member of the Catswords OSS server is treated like a direct mention and goes through the same pipeline (note answer -> local first -> research -> routine). Non-members are ignored silently (off with `dm_enabled`).
- **Supplementary frontier model pool:** research and FORWARD work (tasks that need tools, repo-change PRs, questions the local models could not answer) go to whichever has usage headroom. If none has headroom or a run fails before posting, the wake goes to the answer routine as before (from 2026-12-12 21:11 KST the answer routine rejected requests for a while because its usage ran out). See the "Supplementary frontier model pool" section in [docs/architecture.en.md](docs/architecture.en.md).
- **Third supplementary frontier model:** the pool has three supplementary frontier models. The third is picked from the same pool by usage headroom (the remaining share of its weekly limit); on a limit, auth or unavailable error it goes into cooldown, is skipped, and the job is retried on another model. If its usage can't be read, its headroom counts as unknown and it ranks after models with known headroom. All three run without human approval. Removing its entry from the model list in the config takes it out at once (no restart needed). Test: `tmp/pool_test65.py` (8 samples).
- **Code requests go to the frontier side first:** when a message that addresses the bot directly (mention, name call, follow-up to a bot answer) asks for code (for example "show me a backtracking algorithm example", "write Fibonacci in Python", a request to write or implement code, an example or a snippet), it skips the local answer path (notes + search + Gemma 4 12B IT) and is forwarded straight away, so the supplementary frontier model pool answers it. If the pool cannot take it, the answer routine does. The old local path answers only when the frontier side cannot be used at all (no model with headroom and the routine hand-off blocked, or the run failed before posting and the routine hand-off failed too). Concept questions such as "what is recursion?", small talk, a message that merely contains the word "code", questions about the bot itself and interjections are not affected. Setting `code_request_frontier` (off = old behavior). Details: the "Code requests go to the frontier side first" section of [docs/message-flow.en.md](docs/message-flow.en.md). Test: `tmp/code_req_test66.py`. Research still happens for code requests: collecting research signals from watched-channel messages is independent of the answer path, so forwarding straight away does not skip it.
- **Code request routing, extended:** a short message that starts with a language and ends with code / example ("python insane 코드") is recognized as a code request, and a follow-up to a bot answer inherits the code request when its parent was one or the bot answer came from the frontier side, so it goes to the frontier. Setting `code_request_inherit` (off = no inheritance). Test: `tmp/code_req_test69.py`. Details: [docs/message-flow.md](docs/message-flow.md).
- **Images, audio and video go to the local Gemma 4 12B IT first:** `media_local.py` unifies local understanding of Discord image, audio (including voice messages) and video attachments. When a live message addressed to the bot (`direct` / `bot-followup`), or the referenced message of a reply or mention-only reply, carries such an attachment, the local Gemma 4 12B IT (:8092, started with `--mmproj`, vision and audio enabled) looks at, listens to or watches it and answers first in a single multimodal call. The same call covers a single attachment or mixed image, audio and video attachments together. The ref-counted typing indicator stays active during local processing. `image_local.py` and `audio_local.py` remain thin compatibility shims that re-export from `media_local.py`. Supported formats: images `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`; audio and voice messages `.wav`, `.mp3`, `.ogg`, `.oga`, `.opus`, `.m4a`, `.flac`, `.aac` (transcoded to 16 kHz mono WAV via `ffmpeg`); video `.mp4`, `.mov`, `.mkv`, `.webm`, `.avi`, `.m4v` (`ffprobe` probes video and audio streams; representative frames are sampled via `ffmpeg` at ≤ 768 px, 1–4 frames, and the audio track is extracted via `ffmpeg` as 16 kHz mono WAV when present and `local_video_extract_audio` is true). Any failure (disabled, too many / too large / too long / unsupported files, download or `ffmpeg`/decode error, local model busy/down/timeout/HTTP error, modality unsupported, empty/`SKIP`/rejected reply) returns `(None, info)` and `gate.py` falls back to the frontier side (supplementary frontier model pool, then the routine). Requests needing tool work still route to the frontier side as before. Settings `local_media_enabled`, `local_image_enabled`, `local_audio_enabled`, `local_video_enabled` (off = that handling is not done locally and goes to the frontier side), `pool_image_forward` (off = old behavior) and `pool_image_engines`. Details: [docs/message-flow.en.md](docs/message-flow.en.md).
- **Research runs turn on every search option:** in research runs the supplementary frontier models get all their search options (live web search, search context size high, page fetching). What was already on stays as it was, and answer runs are unchanged. Setting `pool_research_search_all` (off = old behavior). Test: `tmp/research_search_test71.py`. Details: [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md).
- **Deep research requests go to the routine, which researches itself:** an explicit ask for a thorough investigation or up-to-date information ("심층 조사해 줘", "최신 정보로 알려줘", "최대한 찾아봐", "do not answer from notes, research it") skips the note answer, the research queue and the supplementary frontier models and goes straight to the routine. The routine researches on the web itself and answers once. For a follow-up to an earlier conversation, a topic hint goes along. Only when the routine delivery fails does a supplementary frontier model take it. Setting `deep_research_to_routine` (off = old behavior). Test: `tmp/deep_research_test72.py`. Details in [docs/message-flow.en.md](docs/message-flow.en.md).
- **Wider deep research recognition:** if a request to the bot contains "심층 조사", "심층조사", "심층 리서치", "딥 리서치" or "deep research", it counts as a deep research request whatever follows (for example "심층 조사로 확인해 줘") and goes straight to the routine. Requests like "깊게/깊이 파 줘·파달라·찾아달라" ("dig deeper", "look deeper") are included too. It is excluded when a negation such as "하지 마" is in the same clause. Since 12:56 KST on 2026-12-13, the saved answer routine instructions include a section for deep research, so the routine researches on the web itself and answers, and optionally records durable technical findings in the notes. Details: [docs/message-flow.en.md](docs/message-flow.en.md) and [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md).
- **The judge is the Perplexity Decisions API:** `pplx-decider-v1.3` judges note and search answers, cutting about 15 s to about 0.3 s. The Gemma 4 12B IT judge runs only when the API is unusable. The note excerpt, question and answer are sent to the external API.
- **Gateway stall watchdog:** `loop_watch.py` tells a blocked event loop from a frozen box in `relay.log`.
- **Answer quality and speed:** top 3 search result pages converted before answering, notes lacking the question's distinctive name are not picked, faster answers (server settings and prompt cache).
- **Page text:** pages behind the stored search results are fetched in the background, converted to Markdown with MarkItDown and accumulated; local answers and the research jobs use those passages.
- **Local first:** the routine answers only work requests; Gemma 4 12B IT answers the rest from notes + Perplexity Search API results (accumulated store).
- **Durable background pipelines on DBOS:** since 2026-12-20, the research queue trigger, follow-up answer and timeout forward, the local fallback for code requests, and page text conversion run on durable queues of DBOS 3.9.0 (SQLite mode) on the same event loop as relay. If relay restarts, finished steps (for example the Gemma 4 12B IT follow-up answer generation) reuse their stored results, and a separate ledger (`dbos_delivered.sqlite`) blocks duplicate sends. Real-time receiving and the gate, direct llama.cpp calls, detached processes and the watchdog are left as they were. Details: "Durable background pipelines" in [docs/architecture.en.md](docs/architecture.en.md).
- **Config schema on msgspec:** since 2026-12-20, `gate_config.json` is validated when it is read by a msgspec 0.23.0 struct (`schemas.py`). If it has a key typo, a wrong type or malformed JSON, the error is logged and the last-known-good config is kept. The same module also validates DBOS workflow payloads and JSONL queue records. Details: "Config and payload schema validation" in [docs/architecture.en.md](docs/architecture.en.md).
- **Research notes sync with object storage:** local `knowledge/` stays the fast on-disk cache for BM25 retrieval, and `r2_notes.py` keeps those notes in sync with the `knowledge/` prefix of an S3-compatible object store (Cloudflare R2). On startup, relay pulls in the background without waiting for gateway readiness; a research job pulls before it runs and pushes after it finishes. If the store is unreachable, relay, retrieval and research keep going. Details: "Object storage sync" in [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md).
- **The watchdog also checks tunnel health:** since 2026-12-21, on every 30 s cycle, and only when `cloudflared` is running and local `127.0.0.1:8093/health` returns 200, `watchdog.sh` probes the public `/health`. Only after 2 consecutive public failures and at least 120 s since the last tunnel restart does it stop the stuck `cloudflared` with SIGTERM (SIGKILL if it has not exited within 10 s), relaunch it with the same command, and log this to `watchdog.log` without the token. Details: "Cloudflare Tunnel health check" in [docs/operations.en.md](docs/operations.en.md).
- **URLs typed by users are stored and reused too:** since 2026-12-21, public `http(s)` URLs typed into a message body are stored, converted and reused like search results. `search_store.extract_user_urls()` picks up to 3 per message and filters out Discord attachment CDNs, `localhost` and internal names, private, loopback, link-local and reserved IPs, URLs with credentials and similar cases without DNS lookups; when a page is actually fetched, `page_markdown` re-checks on every redirect, via DNS, that the address is public. Discord local answers (`local_first.py`) try to convert these URLs first within the existing prefetch budget, while since 2026-12-21 the API (`api_server.py`) also converts the top pages first within a time limit before answering. If a page is already converted, both paths use its text right away in the current answer. Details: [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md).
- **Search results, pages and notes live in Cloudflare D1 + R2 behind a 3-tier cache:** since 2026-12-21, accumulated search results, page metadata and text chunks are kept durably in Cloudflare D1 (`speedwagon-search`), converted Markdown originals in `search-pages/` of the R2 `speedwagon` bucket, and research notes in `knowledge/` of the same bucket. The answer paths read only the L1 in-memory cache (token index and a `relevant()` LRU of 64 entries / 60 s) and the L2 local disk (`search-store/store.sqlite3`, on-demand `pages/*.md` fetched from R2, capped at 200 MB / 2,000 files), and local writes are pushed to D1 and R2 in the background. When local data is empty at `start.sh`, relay or API startup, or on the first lookup, it is restored automatically from D1 and R2, so old search data is usable right away even on an empty local disk. The runtime D1 connection has been verified with `cloudflare-d1-api-token` from the cloud secret store (the 5 tables have matching row counts locally and in D1). relay syncs D1 every 300 s and notes every 900 s. Details: "Cloudflare D1 + R2 durable storage" in [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md).
- **Search is backed up by multi-search-engine failover:** since 2026-12-20, `search_store.py` uses an auxiliary search provider in addition to the Perplexity Search API. With the default (`serpapi_mode` `"fallback"`) it is called only when there is no Perplexity key, the call fails, or it returns no results; with `"merge"` the two result lists are combined. Auxiliary search results are converted to the same format as the existing search results and kept in the same cache and store. Because it is a usage-limited API, failures such as HTTP 429, authentication errors, quota errors, timeouts or a missing key are silently ignored, and after a 429, quota or authentication error it is not called for 15 minutes. The key is read from a cloud secret store (Key Vault) and kept in a mode-0600 file outside the repository. Details: "SerpApi search provider" in [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md).

## Docs

- [docs/architecture.en.md](docs/architecture.en.md) — components, ports, data files
- [docs/uml.en.md](docs/uml.en.md) — UML diagrams: sequence (message processing flow), class / module dependency, state machine (message and research-queue item)
- [docs/message-flow.en.md](docs/message-flow.en.md) — signals, gate stages, decisions, reply-target handling, multi-server rules
- [docs/knowledge-and-research.en.md](docs/knowledge-and-research.en.md) — knowledge notes, retrieval, research queue, follow-up answers
- [docs/safety.en.md](docs/safety.en.md) — identity guard, output guard, secrets, rate limits, approval rules
- [docs/operations.en.md](docs/operations.en.md) — start/stop, watchdog, logs, tests, rollback, version history

## Naming

The local models (FrogNano-4B-2609, Gemma 4 12B IT) and the llama.cpp servers are referred to by their real names. The three models that do research and work on this server are called only "supplementary frontier model". The hosted answer side is described only with generic terms such as "frontier model", "agent system" and "routine" (a scheduled or triggered automated task).

- **Chat Completions-compatible HTTP API & Cloudflare Tunnel:** `api_server.py` listens strictly on `127.0.0.1:8093` and exposes `GET /health` (unauthenticated), `GET /v1/models` (alias `GET /models`, plus single-model lookup `GET /v1/models/{id}` and `GET /models/{id}`), and `POST /v1/chat/completions` (non-streaming and SSE streaming, Bearer auth), and answers browser CORS preflight requests (`OPTIONS`). It exposes and accepts only one model, `speedwagon` (local BM25 knowledge brief plus web search results when needed + Gemma 4 12B IT). The model list and single-model lookup return only `speedwagon`, and directly selecting any other model ID, including the internal runtime models Gemma 4 12B IT and FrogNano-4B-2609, is rejected with HTTP 400 (`Unknown model ... Available models: speedwagon.`). If `model` is omitted, the request is handled as `speedwagon`. It is exposed over HTTPS via a `cloudflared` tunnel (`--protocol http2`, `--token-file`). For restoration, place two mode-`0600` files outside the repository: `~/.config/discord-relay/api.key` (Bearer API key) and `~/.config/discord-relay/cloudflared-<name>.token` (tunnel run token). Since 2026-12-21, regular `speedwagon` answer requests that are not auto-title requests also get a one-sentence request intent summary from FrogNano-4B-2609 (`request_intent.py`), passed to Gemma 4 12B IT as a reference like on Discord (auto-title requests, simple greetings and calculations are skipped); the system message also carries an identity guard instruction and today's date, and the top result pages are converted before answering. See [docs/architecture.en.md](docs/architecture.en.md) and [docs/operations.en.md](docs/operations.en.md).

## Scope

This repository contains no source code, tokens, webhook URLs, server or user identifiers, raw chat logs, or actual knowledge note contents.

## License

The documents in this repository are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/). The full text is in [LICENSE](LICENSE).

© 2026 Namhyeon Go
