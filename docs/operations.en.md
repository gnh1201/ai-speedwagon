# Operations

[한국어](operations.md) | **English**

## Starting and stopping

Required environment variables: the Discord bot token, the answer routine webhook secret (values are not kept in the documentation). Research wakes no longer use a webhook since bak62.

```bash
cd discord-relay
./start.sh                  # starts only if the watchdog isn't running (needs both environment variables)
tail -f relay.log
```

- **Restarting relay only:** kill just the relay.py process, and the watchdog brings it back with the same environment within about 30–50 seconds.
- **Full restart:** stop both the watchdog and relay, then run `./start.sh`.
- If the box was replaced or rebooted and the watchdog is gone, run `./start.sh` again from a shell that has the environment variables.
- The config (`gate_config.json`) is **hot-reloaded**, so most changes don't need a restart.
- The Python virtual environment can be recreated with `python3 -m venv venv && venv/bin/pip install discord.py requests`. Page conversion (`page_markdown.py`) also needs MarkItDown with PDF support. The required packages are pinned in `requirements.txt`, and if the virtual environment is missing or broken, `ensure-env.sh` rebuilds it automatically when the bot starts (bak79). The Perplexity API key is read from a mode-600 file.

## Watchdog (`watchdog.sh`)
Every 30 seconds: check the relay process + if the `heartbeat` file is older than 180 seconds, kill and restart it (right before starting it, `ensure-env.sh` restores the environment, bak79–bak80) → check the usage notice script → call the local model server start scripts (FrogNano-4B-2609 :8091, Gemma 4 12B IT :8092) → check the 45-minute research refresh script (bak62, started if missing) → check keepawake. `keepawake.sh` logs time gaps when the device was suspended.

### Watchdog routine (2026-12-13)
`watchdog.sh` keeps processes alive every 30 seconds; the watchdog routine takes a wider look every 15 minutes, except 03–07 KST when the channels had no messages. It was added at the owner's request.
- **Checks:** abnormal exits (processes, local model servers, heartbeat, errors in logs, research runs that never ended or failed), stuck waits (locks with a dead owner, queue and local fallback queue items unanswered for more than 20 minutes, engine processes past their timeout), and slow replies (decisions over 120 seconds, frontier forwards over 300 seconds).
- **Fixes:** only safe ones, at most once per problem per hour: run `watchdog.sh`, restart only the relay when the heartbeat is stale, remove a lock whose owner process is gone, and kill an engine process past its timeout + 2 minutes.
- **Never:** edits code, config, prompts or docs, calls webhooks, or posts to Discord. If a code change is needed it only records a suggestion.
- **Records:** one line per run in `watchdog-routine.jsonl`, state in `watchdog-routine.state.json`. It does not report in chat.

## Logs and state

| File | Contents |
|---|---|
| `relay.log` (rotated), `relay.stdout`, `watchdog.log` | Process logs. Server identifiers and names are printed on the lines. `loop-lag` / `process-pause` warnings (bak57) are logged here too |
| `gate-log.jsonl` | One line per decision: kind, decision, reason, label, `work_type` (label, source, time, search queries), `notes` (file, score, intent, judge), `local_first` (search, number of results, page prefetch, `gen_s`, `judge_s`, `judge_mode`), `reply_ref`, `effective_text`, server. `judge_mode` is `decisions` or `gemma-fallback:<reason>` |
| `research-queue-log.jsonl` | enqueue, trigger, answered, forwarded, skipped_already_answered, etc. |
| `research-gate-log.jsonl`, `name-call-log.jsonl`, `brief-log.jsonl` | Research wake decisions, name-call decisions (RULE_YES/RULE_NO when the model fails), brief records |
| `interject-log.jsonl` | One line per interjection decision: P(INTERJECT), decision, what the rules would have done, fallback reason, latency |
| `search-store/` | Perplexity Search API results (`store.sqlite3`, `searches.jsonl`), converted pages (`pages/`), the `answer.busy` marker that pauses the background worker during an answer |
| `research/runs.jsonl`, `logs/`, `scheduler.log` | research job (supplementary frontier model) records: start/end/skip, exit code, duration, timed out or not, number of completion lines added / full output per run / output of the scheduled-run script (bak62) |
| `frontier/` | pool records: `usage.json` (usage and cooldown per model), `dispatch-log.jsonl` (choices, skips, fallback reasons), `local-fallback-queue.jsonl` (local fallback queue for code requests), `routine-state.json` (last routine hand-off result), `logs/` (full output per run) (bak63, bak66) |
| `reply-origin.json` | record of whether a user message was answered by the frontier side or locally, and whether it was a code request (at most 300 entries, for follow-up inheritance, bak69). No message text is stored |
| `usage_notice.log`, `keepawake.log` | Notice script, device suspension detection |
| Local model logs | Per-model-server logs and keepalive logs |

To investigate a problem, it is usually enough to follow one message's `reason` and stages in `gate-log.jsonl`.

## Tests
All are run from the project root with `PYTHONPATH=. venv/bin/python tmp/<file>`. They send nothing to Discord or webhooks, and state and log files are redirected to a temporary folder. Some use the real local models and take a long time (the intent test takes well over ten minutes).

| Test | What it checks |
|---|---|
| `work_req_test.py`, `work_type_test44.py` | Work request rules; FrogNano-4B-2609 work type + strong rules |
| `info_req_test34.py`, `list_detect_test35.py` | Routing of information and list requests |
| `queue_test.py` | Full research queue flow (webhooks blocked, fake sending) |
| `social_banter_test39.py` | Small-talk and identity question answers |
| `intent_test41.py` | Intent check stage |
| `reply_target_test42.py`, `identity_guard_test42.py` | Reply-target resolution, identity guard |
| `guild_test43.py` | Multi-server rules |
| `mention_reply_test45.py` | Mention-only replies, double-answer prevention |
| `name_call_fallback_test46.py` | Rule decision when the name-call model fails (model mocked) |
| `bak56_test.py` | Note name guard, boosts, previous version kept during a rewrite, judge prompt reuse (Gemma fallback path), top-page prefetch, background worker pause (8 samples) |
| `local_first_test54.py` | Search store cache, deduplication and request caps, FrogNano-4B-2609 query parsing, local-first routing (network mocked, 8 samples) |
| `fact_rule_test53.py` | Questions caught by the numbers / fresh-information hard rules go to the research queue when no usable note exists, a strong note keeps the local answer, exclusions and the off switch |
| `link_research_test52.py` | A link + question goes straight to the research queue with no note lookup, the cases that stay on the old path, the off switch |
| `loop_watch_test57.py` | loop_watch tells a blocked loop (stack dump) from a frozen process and stays silent otherwise (5 samples) |
| `dm_test60.py` | DMs: member allowed / non-member ignored, per-user limit, LOCAL reply goes to the DM channel, DM marker in the FORWARD payload, guild messages unaffected, member-check cache and fail-closed lookup (8 samples) |
| `judge_decisions_test59.py` | Decisions API judge: PASS/FAIL mapping, FAIL is final, Gemma fallback on timeout / HTTP 500 / no key / malformed response / cooldown, one real API call (8 samples) |
| `page_markdown_test55.py` | Page fetch, MarkItDown conversion (HTML, PDF) and cleaning, storage, retries and internal-address refusal, rate limits, passage search and answer block, local-answer wiring (network mocked, 8 samples) |
| `model_mention_test51.py` | Note answer and research queue for messages that only mention AI product or model names, questions about the bot itself stay FORWARD, dropping answers that state the bot's identity |
| `interject_followup_test58.py` | Question restored for a short follow-up (interjection and direct call), SKIP when nothing is answerable, the switches, work requests still FORWARD (8 samples) |
| `replay_followup58.py` | Replays the "answer again" case with the real FrogNano-4B-2609 and Gemma 4 12B IT (temp store, nothing posted or queued) |
| `interject_note_test50.py` | Interjection note answer (LOCAL), research queue (QUEUE), identity and the switch; answering and dropping stale queue items; relay posting path |
| `interject_test48.py` | Quiet skip of interjection, counting direct calls in progress and skipping, the off switch |
| `interject_test47.py` | Interjection decision (mocked model), fallback, identity guard, rate limits, relay-side name-call timeout |
| `interject_replay47.py` | The 176 held-out messages replayed through the live code path with FrogNano-4B-2609 |
| `mention_prev_test47.py` | A separate mention after a question (real incident messages, read-only), coalescing wakes |
| `test_direct.py` | Direct-call path (offline) |
| `nudge_test61.py` | Recognising nudges and follow-ups with no content of their own, and resolving them to an earlier request (bak61) |
| `code_req_test66.py` | Code-request detection (8 samples), 3 frontier availability cases, routing, fallback queue (all stubbed: no model, Discord or webhook calls) |
| `code_req_test69.py` | short language + code request rule and its false positives, follow-up inheritance (a) and (b) and the no-inherit case, gate routing and the rollback flag, record size bound (8 samples, all stubbed: no model, Discord or webhook calls) |
| `image_pool_test70.py` | image FORWARD: extracting downloaded image paths, the path list in the prompt, selecting only image-capable models, the attachment argument, routine fallback when no capable model is usable, the rollback flag, old behavior when the download failed (8 samples, stubbed runs: no model, Discord or webhook calls) |
| `research_search_test71.py` | research search options: the search arguments and their position in the second model's command, no arguments for answer runs, off = identical to answer runs, first and third models unchanged, passed through the run function end to end (8 samples, stubbed, no model, Discord or webhook calls) |
| `pool_test63.py`, `pool_test65.py` | supplementary frontier model pool selection, cooldown and fallback (8 each); parsing of the third model's output and usage (fake executables, no model calls) |
| `ack_sched_test67.py` | queue acknowledgement text choice and recognition, no acknowledgement for duplicates, reading the scheduled research interval (all stubbed, no model or Discord calls) |

The work type evaluation uses a dataset of real messages labeled by a human (rule-based: 78% → work type model + strong rules: 96%, 127 cases in total. Real work requests wrongly sent to research: 9 → 1 out of 44).

## Rollback

There are two ways.
1. **Config flags** (no restart needed): see the table below.
2. **Restoring backups:** every change leaves backups such as `gate.py.bakNN`, `relay.py.bakNN`, `kb_answer.py.bakNN`, `gate_config.json.bakNN` and `README.md.bakNN`. Restart relay after restoring.

| Flag (`gate_config.json`) | When turned off |
|---|---|
| `enabled` | Bypass gate entirely — all wakes forwarded as before |
| `model_gate` | Rules only, everything else FORWARD |
| `local_reply`, `local_reply_notes`, `local_social_banter` | Local answers / note answers / small talk and identity jokes |
| `work_type_model` | Work type decided by rules only |
| `research_queue` | No new queue items (open items are processed to the end) |
| `research_backend` | `local` (default, bak62): research wakes start the supplementary frontier model job on this server. `webhook` restores the old webhook path (unused: the hosted research routines were deleted) |
| `note_answer_intent`, `note_answer_context_msgs` | Intent check / conversation context |
| `reply_target_context`, `identity_guard` | Reply-target resolution / identity routing (the output guard stays) |
| `model_mention_note_answer` | Sends messages that only mention AI product or model names down the note answer → research path (off: the old hard rule, always FORWARD) |
| `mention_only_reply_target`, `research_followup_skip_answered` | Mention-only reply resolution / follow-up duplicate prevention |
| `name_call`, `wake_brief`, `research_wake` | Name calls / brief / research wake |
| `name_call_rule_fallback` | Rules decide when the name-call model fails (off: treated as "not a call") |
| `page_markdown_prefetch_top_n`, `judge_reuse_prefix` | Pages converted before answering (0 = off) / the Gemma fallback judge continues the answer conversation (false = a separate judge prompt) |
| `local_first`, `frognano_search_queries`, `search_enabled` | Local-first answers (off: the old note-only path, everything else FORWARD) / search queries from the work-type call / Perplexity Search API calls (`search_*` limits in [knowledge-and-research](knowledge-and-research.en.md)) |
| `link_research_first`, `fact_rule_research_first` | Link + question goes straight to research / numbers and fresh-information questions go research-first (false = old behavior) |
| `dm_enabled`, `dm_allowed_guild`, `dm_rate_per_user_per_hour`, `dm_rate_per_user_per_10min`, `dm_rate_global_per_hour`, `dm_member_cache_s` | Accept 1:1 DMs (false = ignore DMs as before) / allowed server (`watch` or a server id) / per-user hourly and 10-minute limits / overall hourly limit / member-check cache seconds |
| `judge_backend`, `judge_decisions_model`, `judge_decisions_timeout_s`, `judge_decisions_cooldown_s`, `judge_decisions_fail_threshold` | Judge backend (`decisions` = Perplexity Decisions API, `gemma` = Gemma 4 12B IT only), model (`pplx-decider-v1.3`), timeout 3.5 s, direct-to-Gemma window after a failure 60 s, FAIL probability threshold 0.5. Gemma is used only when the API is unusable |
| `page_markdown_enabled`, `page_markdown_context` | Background conversion and accumulation of result pages / local answers use converted page passages (false to turn each off; other limits in [knowledge-and-research](knowledge-and-research.en.md#page-text-via-microsoft-markitdown-bak55)) |
| `interject_model` | FrogNano-4B-2609 decides interjections (off: the old regex fast paths). `interject_threshold` (0.7) sets the threshold |
| `interject_rule_fallback` | If the interjection model fails: true = the old regex rules decide, false (current setting) = skip quietly |
| `interject_note_answer` | Interjections go through a note answer, then the research queue (false = always hand over as before). `interject_answer_lock_wait_s` (5) is how long to wait for Gemma 4 12B IT, `interject_queue_max_age_s` (1800) is how long a queued interjection stays valid |
| `interject_unanswerable_skip` | If an interjection is still unanswerable after notes, local-first and the research check: SKIP (false = hand over to the agent system as before) |
| `followup_implicit_ref` | A short follow-up instruction right after the bot's answer is handled like a reply to that question (`followup_window_s` 300, `followup_question_window_s` 900) |
| `nudge_ctx_resolve` | A nudge / follow-up with no content of its own ("answer me", "still waiting?", "more detail", "why?") is replaced by the same person's earlier request (or the question behind the bot's last answer) for search queries, note selection, search and the queue (`nudge_ctx_window_s` 1800, DM `nudge_ctx_window_dm_s` 14 days, `nudge_ctx_max_between` 6, `nudge_ctx_fetch` 100) |
| `interject_skip_during_live` | Do not call the interjection model while a direct call or bot-followup is being processed (false to turn off) |
| `mention_only_prev_message` | A mention-only message that is not a reply takes over the question just before it + coalescing wakes |
| `allowed_guilds` | Change to a list allowing only the main server for single-server behavior |
| `code_request_frontier`, `code_request_local_fallback`, `code_request_fallback_max_age_s`, `routine_down_s` | Send code requests straight to the frontier side (false = old local-first) / local fallback run after a failure past the hand-off / lifetime of a fallback queue entry (1800 s) / how long the routine counts as unusable after a failed hand-off (300 s) |
| `code_request_inherit`, `code_request_inherit_window_s` | Treat a follow-up to a bot answer as a code request when the parent was one or was answered by the frontier side (false = off) / allowed time between the bot answer and the follow-up (900 s) |
| `pool_image_forward`, `pool_image_engines` | Send image messages to supplementary frontier models that can see images (false = old behavior) / the list of image-capable models (empty = images go to the routine) |
| `pool_research_search_all` | Turn on every search option of the supplementary frontier models in research runs (false = old behavior, bak71) |
| `deep_research_to_routine`, `deep_research_context_window_s` | Send deep research / up-to-date information requests straight to the routine (false = old behavior, bak72) / how far back an earlier message may be used for the topic hint (900 s) |
| `forward_backend`, `pool_engines`, `pool_*` | FORWARD straight to the routine webhook instead of the pool (`routine`) / drop one model from the pool / selection, wait and timeout values (pool section below) |
| `research_queue_post_ack`, `research_queue_ack_interject`, `research_queue_ack_texts`, `research_scheduled_interval_s` | queue acknowledgement on/off / acknowledgement for interjections too (default false) / the list of 14 acknowledgement texts / scheduled research interval in seconds (2700, re-read every loop) |

Disabling the Gemma 4 12B IT server: create the marker file and stop the server on 8092. Meanwhile, note answers and small-talk answers go to FORWARD.

## History (2026-12)
Features were added in `bakNN` units at the owner's request.

| Version | Contents |
|---|---|
| bak26 | Local-model wake gate (FrogNano-4B-2609), signal-based research wake |
| bak27 | Name-call detection (calling by name without a mention) |
| bak28 | Wake brief (note excerpts passed to the answer routine) |
| bak30 | FrogNano-4B-2609 + Gemma 4 12B IT split: fast decisions by FrogNano-4B-2609, answers and review by Gemma 4 12B IT |
| bak33–35 | Work requests excluded from local answers; local answers for list and information requests; broader list detection |
| bak36 | Improved note retrieval (request phrase removal, aliases, abbreviation weights) |
| bak37–38 | Research queue: local models answer, routines only research. Acknowledgement reply off by default |
| bak39 | Local answers for small talk and identity questions |
| bak40 | "정리/추천해줘" ("summarize/recommend") excluded from work requests |
| bak41 | Conversation context + intent check stage |
| bak42 | Use the reply target as the question; identity guard and output guard |
| bak43 | Multiple servers allowed (direct calls and replies only), server identification in logs |
| bak44 | FrogNano-4B-2609 decides the work type (WORK/RESEARCH) + strong rules |
| bak45 | Mention-only replies use the reply target as the question / research follow-up and hand-off skipped if already answered |
| bak46 | Rules decide when the name-call model fails |
| bak47 | FrogNano-4B-2609 decides interjections / rules also decide when relay's own name-call limit runs out / a separate mention after a question answers that question once |
| bak48 | a failed interjection model means a quiet skip / no interjection model call while a direct call is processed / thread counts of the two models set within the core count |
| bak50 | interjections also go note answer → research queue → answer / queued interjections older than 30 minutes are dropped |
| bak51 | messages that only mention AI product or model names also go note answer → research queue → answer / questions aimed at the bot itself stay FORWARD / answers that state the bot's own identity are dropped |
| bak52 | a question or request with a link goes straight to the research queue with no note lookup → link read and note updated → local answer / questions about the bot itself, work requests and repository modification requests stay FORWARD |
| bak53 | a question or request caught by the numbers / fresh-information / versions hard rule with no usable note goes to the research queue → answered locally after research / forms like "알고 싶어·궁금" now count as requests / a strong note still gives the local note answer |
| bak54 | local-first answers: the routine answers only work requests; Gemma 4 12B IT answers the rest from notes + Perplexity Search API results (accumulated search store); FrogNano-4B-2609 also writes the search queries in its work-type call |
| bak55 | pages behind Search API results are fetched and converted to Markdown with MarkItDown and accumulated (background); local answers and the research-job commands (search_store.py pages / page) use the page passages |
| bak56 | top 3 result pages converted before answering / notes that lack the question's distinctive name are not picked / judge reuses the prompt cache, Gemma 4 12B IT -tb 8, FrogNano-4B-2609 cache 640 MB for faster answers |
| bak57 | gateway stall watchdog (loop_watch): tells a blocked loop from a frozen box in the log |
| bak58 | interjections use the same order as the other paths (note answer → local first → research queue), a quiet SKIP when nothing is answerable / a follow-up like "answer again" uses the preceding question and the bot's earlier answer as context |
| bak61 | nudges and follow-ups with no content of their own ("answer me", "more detail", "why?") use the same person's earlier request as the effective question for query generation, note selection, search and the queue |
| bak59 | the judge for note and search answers moved to the Perplexity Decisions API (`pplx-decider-v1.3`; about 15 s -> 0.2–0.3 s). The Gemma 4 12B IT judge runs only when the API is unusable, and for 60 s after a failure Gemma is used directly. Rollback: set `judge_backend` to `gemma` |
| bak60 | 1:1 DMs: handled like a direct mention for members of the main server only (`dm_messages` intent, REST member check, limits). Rollback: set `dm_enabled` to false |
| bak62 | research moved to the supplementary frontier model: signal and queue wakes start `run.py signal` in the background; the 45-minute refresh is `scheduler.sh` (kept alive by the watchdog) → `run.py scheduled` (no model call when there is nothing to do). One at a time, wakes during a run are merged and rerun, time limits 15/10 minutes. Rollback: set `research_backend` to `webhook` (only if hosted routines exist again) |
| bak63 | supplementary frontier model pool (`frontier/pool.py`): research and FORWARD work go to whichever supplementary frontier model has usage headroom; with no headroom, or when a run fails before posting, the answer routine webhook is used (a posted-check prevents double replies) / `forward_via` in the gate log. Rollback: set `forward_backend` to `routine`, or restore the `.bak63` files |
| bak64 | the second supplementary frontier model runs without approvals, with full access without a sandbox and live web search |
| bak65 | third supplementary frontier model added (last in the preference order; headroom from the remaining share of its weekly limit via a usage query command; unreadable usage = unknown headroom, ranked behind; same cooldown rules) / `tmp/pool_test65.py`. Rollback: remove only its entry from `pool_engines` |
| bak66 | code requests (example, implementation, snippet, writing code) skip the local answer and are forwarded straight to the frontier side (supplementary frontier model pool -> answer routine) / the local path only when the frontier side cannot be used (no model with headroom and no routine hand-off, or everything failed after forwarding) / `code_request` recorded in the gate log. Rollback: set `code_request_frontier` to false, or restore the `.bak66` files |
| bak67 | scheduled research interval changed from 15 to 45 minutes (`scheduler.sh` reads `research_scheduled_interval_s` each loop, default 2700 s) / acknowledgement reply when a question is put in the research queue turned back on (`research_queue_post_ack` true), text picked at random from 14 variants in `research_queue_ack_texts` (duplicates get none), all variants and the old text recognized as acknowledgements. Rollback: set `research_queue_post_ack` to false and `research_scheduled_interval_s` to 900 (from the next wait), or restore the `.bak67` files and restart relay and the scheduler |
| bak68 | interjections get no acknowledgement reply when they are put in the research queue (`research_queue_ack_interject` false) / the scheduled research instructions now say 45 minutes. Rollback: set `research_queue_ack_interject` to true |
| bak69 | code request routing: a short "language + ... + code / example" request is recognized too (false-positive guard: only when it ends with the noun and is at most 40 characters) / a follow-up to a bot answer inherits the code request when its parent was one or the bot answer came from the frontier side, and goes to the frontier (origin record `reply-origin.json`, at most 300 entries, reason "inherited from parent ..." in gate-log) / `tmp/code_req_test69.py`. Rollback: set `code_request_inherit` to false (restore `code_request.py.bak69` for the short-request rule) |
| bak70 | image messages: a supplementary frontier model looks at the images itself and decides (path list and an instruction to open them in the prompt, per-model passing, only models in `pool_image_engines` are selected, the routine only when none is usable, `images` in dispatch-log) / all three models passed the test-picture reading / `tmp/image_pool_test70.py`. Rollback: set `pool_image_forward` to false (or restore `frontier/pool.py.bak70`) |
| bak71 | research runs (`research-*`) turn on every search option of the supplementary frontier models: live search stated explicitly and search context size high for the second model (per-run arguments); the first and third models already had all search tools on, so no change / answer runs unchanged / `tmp/research_search_test71.py`. Rollback: set `pool_research_search_all` to false (or restore `frontier/pool.py.bak71`, no relay restart needed) |
| bak72 | deep research / up-to-date information requests go straight to the routine: new rule file `deep_research.py` (regex, no model call); the gate skips the note answer, classification, queue and the supplementary frontier models and FORWARDs; relay adds `deep_research`, a topic hint and the signal "deep-research" to the payload; only a failed routine delivery falls back to a supplementary frontier model / the gate log row carries `deep_research` / `tmp/deep_research_test72.py` / rollback: set `deep_research_to_routine` to false (no restart) or restore `gate.py.bak72`, `relay.py.bak72` and restart relay |
| bak73 | wider deep research recognition: "심층 조사/심층 리서치/딥 리서치/deep research" is recognized whatever follows, unless negated. Requests like "깊게/깊이 파 줘·파달라·파서 알려줘" and "깊게 찾아 달라" added / only `deep_research.py` changed / detector lists of `tmp/deep_research_test72.py` extended (still 8 cases) / rollback: restore `deep_research.py.bak73` and restart relay, or set `deep_research_to_routine` to false. 12:56 KST on 2026-12-13: a section for deep research wakes (payload "deep_research": true) added to the saved answer routine instructions: notes only as a starting point, the routine researches on the web itself, several fresh searches in Korean and English with primary sources, dates and cross-checking across at least two sources, exactly one reply to the member's message (about 5–6 sentences or a short list, unconfirmed points marked), durable technical findings optionally recorded in a note and research-log |
| bak76 | the owner's requests to change the bot are handled by a supplementary frontier model: the gate sends the owner's bot-change requests ("봇/냥미네이터/게이트/릴레이 … 고쳐줘·바꿔줘") to the `selfmod.py` runner, which takes a snapshot, lets the engine edit, checks and tests, restarts the relay, waits for READY, and rolls back automatically on any failure. On/off: `gate_config.json` `selfmod_enabled` |
| bak77 | once a bot change passes its checks and the relay restart, the runner sends the change (request, summary, files, tests, diff path) to the routine (`selfmod_report_routine`). The routine posts nothing to Discord, records the context in `knowledge/bot-changes.md`, and updates and pushes these docs. The editing engine no longer edits the docs itself. |
| bak78 | the routine webhook secret is read from a cloud secret store (Key Vault): `routine_webhook.secret()` caches it in memory only for 1 hour and rereads it once on a 401 or 403. If the store can't be reached, the old environment variable is used. |
| selfmod 20261214-110523 | Note answers follow the question's topic first (owner's bot-change request): the `kb_answer.py` answer instructions now say "don't use a [memo] about a different product or topic than the question asks about, and SKIP when there is no reliable evidence for the core of the question". Rollback: restore `kb_answer.py.bak60` and restart relay |
| bak79 | automatic environment restore after a box restart: a restart removed the relay virtual environment and the supplementary frontier model executable links in `/usr/local/bin`, so relay could not start and a bot-change request ended with "no engine". `watchdog.sh` now runs `ensure-env.sh` right before starting relay |
| bak80 | the cloud CLI (used to read Key Vault) is restored too: installed in a virtual environment in the home folder, which survives restarts, and its `/usr/local/bin` link is checked every time |
| bak81 | document attachments go through the local answer path (owner's bot-change request, selfmod 20261214-125910): only images used to be counted, so a PDF or other document was invisible to the gate; the local answer failed without the document, went through the research queue, and the routine finally read the file itself (the 2026-12-14 12:43 KST request took about 2.5 minutes). Now documents on a direct call or bot-followup (or on the message it replies to) are converted by the new `doc_attach.py` with MarkItDown, and Gemma 4 12B IT answers from a document excerpt + a web search on the document title + notes. If conversion or the local answer fails, it is handed to the routine as before. On/off: `gate_config.json` `doc_local_answer`. Known: the rebuilt virtual environment lacks the PDF, DOCX and PPTX converter modules, so PDFs still go to the routine until `venv/bin/pip install 'markitdown[pdf,docx,pptx]==0.1.10'` is run once (`requirements.txt` is updated) |
| bak82 | document questions also use the research queue (owner's bot-change request, selfmod 20261214-130806): in bak81 a document question the local path could not answer skipped the research queue and went straight to the routine. Now `doc_queue_plan()` in `gate.py` queues the attachment URLs like link research; once a note exists Gemma 4 12B IT answers locally, otherwise it is handed to the routine as before. Work requests, questions about the bot, English messages, queue off or full, and the local reply rate cap still go to the routine. On/off: `gate_config.json` `doc_research_queue`. Rollback: restore `*.bak82` |
| bak83 | the routine installs dependencies a bot change found missing: the supplementary frontier model does not install packages itself; it lists them in the result's `needs_install` and adds them to `requirements.txt` (pip, pinned) or `system-packages.txt` (apt). The runner passes them in the routine report, and the routine installs only PyPI packages into the venv and only apt packages from the default repositories, then restarts relay. `ensure-env.sh` reinstalls when `requirements.txt` changes and reinstalls packages missing from `system-packages.txt`. The document converter modules (PDF, DOCX, PPTX) were installed the same day |

### Recent changes (bak45–bak53)
When a question had entered the research queue and the asker then replied with only a mention, the reply used to be passed to the agent as "needs context", which produced an answer, and shortly afterwards the research follow-up answer was posted too, so **the same question was answered twice**. Now (1) a mention-only reply is treated like "다시 답변해줘" ("answer again"), so the reply target becomes the question and the reply is merged into the same path and the same queue item, and (2) before a follow-up answer or a hand-off to the agent, the bot checks whether it already answered and skips if so.

- **bak46:** if the name-call model times out, errors or is busy, the message is no longer dropped; rules decide. A message that starts with the name or briefly calls it ("냥미네이터 손") is a call; one that only mentions the name ("냥미네이터가 어제 그랬잖아", "Nyaminator said that yesterday") is not.
- **bak47 A:** the same rules decide when relay's own limit for the whole name-call check (20 seconds) runs out first or the check errors. The model-side time (4-second turn wait + 10-second request) now fits inside relay's limit.
- **bak47 B:** FrogNano-4B-2609 decides interjections ([message-flow](message-flow.en.md#interjection-decision-frognano-4b-2609)). If the model fails, the old rules decide.
- **bak47 C:** when someone posts a question and then a separate mention-only message, the earlier message becomes the question and is coalesced with the question's own wake, so the bot answers once.
- **bak48:** while a direct call was being processed, an interjection check held FrogNano-4B-2609 and the two models shared the CPU, so everything slowed down, and when a timed-out check was replaced by the regex rules an unwanted post went out. So (1) when the interjection model fails the bot skips quietly (`interject_rule_fallback` false), (2) the interjection model is not called at all while a direct call or bot-followup is processed (`interject_skip_during_live`), and (3) both model servers now use 4 threads ([architecture](architecture.en.md); bak56 later raised the prompt-processing threads of Gemma 4 12B IT to 8). Known: after the thread reduction, processing the about 1000-token interjection prompt from scratch (no cache) takes about 10 seconds and could exceed the 8-second limit then in force (now 12 s, `interject_timeout_s`; it then skips quietly). With the cache it takes about 1 second.
- **bak50:** an interjection used to be handed to the agent system unconditionally. Now, like the other paths, (1) it is tried against the knowledge notes (Gemma 4 12B IT + intent check + judge), and (2) if there is no note or it is weak, it goes to the research queue and the answer is posted after research. Identity, bot internals, links and work requests are handed over as before, and no note answer is attempted while a direct call is processed. A queued interjection older than 30 minutes is dropped instead of answered ([message-flow](message-flow.en.md)). Setting `interject_note_answer` to false reverts it.
- **bak51:** it used to be that any message containing an AI product or model name hit the hard rule ("bot internals / model identity") and was handed to the agent system unconditionally, even when it had nothing to do with the bot, such as a question comparing subscription plans. Now (1) gate first decides whether the message is aimed at the bot itself (a second-person word or a bot name together with a model, provider or internals word, or a mention of the frontier model, the agent system, the routine or the prompt). Those are FORWARD as before. (2) Any other message is treated like a normal question: a note answer (Gemma 4 12B IT + intent check + judge) is tried, and if there is no note or it is weak, the message goes to the research queue and is answered after research. (3) If an answer on this path contains a sentence in which the bot states its own identity, the answer is dropped and not posted. Set `model_mention_note_answer` to false to roll back ([message-flow](message-flow.en.md), [safety](safety.en.md)).
- **bak52:** it used to be that a message with a link hit the long-text or "link/media/file" hard rule and was handed to the agent system unconditionally, long questions with a link included. Now, when a direct call, name call, bot-followup or interjection contains a link together with a question or request, it goes **straight to the research queue** whether or not a note exists. The research routine reads the linked page and creates or improves the related note, and Gemma 4 12B IT then answers from that note and posts it after the judge. Questions about the bot itself, work requests (PR, code, running things), repository modification requests, the money, leak, career, correction and code rules, attached images, messages that only refer to a link without containing one, and bare link shares with no question stay on the old path. The queue timeout is unchanged (2 hours), and because of the limit of 4 research wakes per hour with a 120-second minimum gap, answers can be late when many link items arrive at once. Set `link_research_first` to false to roll back ([message-flow](message-flow.en.md#link-research-first-bak52), [knowledge-and-research](knowledge-and-research.en.md)).
- **bak53:** a question containing numbers, such as "이스라엘 8200 부대와 삐삐 폭탄 작전에 대해 알고 싶어" ("I want to know about Israel's Unit 8200 and the pager bomb operation"), used to hit the "numbers" hard rule, and when no note matched well the queue's question/request check did not treat "…알고 싶어" ("I want to know") as a request, so the message was handed to the agent system. Now the queue check counts `알려줘·설명해줘·알고 싶어·궁금·뭐야`, polite forms, question marks and English asks as questions or requests, and a question or request caught by the "numbers" or "current events / numbers / versions" rule that has no usable note goes to the research queue, after which Gemma 4 12B IT answers from the resulting note. If a strongly matching note exists, the local note answer is used as before. Number statements that are not questions, questions about the bot itself, work and repository modification requests, and the money, leak, career, correction and code rules stay on the old path. Set `fact_rule_research_first` to false to roll back ([message-flow](message-flow.en.md#numbers-and-fresh-information-questions-go-research-first-too-bak53)).

- **bak58:** an interjection "answer again" was handed to the agent system. The message arrived without a Discord reply reference, so the question was just those few words; note search, search queries and the research-queue check all ran on them, failed, and the path ended in "interjections are always handed over". Now (1) a short instruction right after the bot answered the same person's question is treated as a reply to that question (the bot's earlier answer and the request line are the context), and (2) an interjection runs the same order as the other paths and is skipped quietly when nothing is answerable. Expectations changed on purpose in `interject_note_test50.py`: three places (non-technical remark, judge failure, direct call in progress: FORWARD → SKIP). To roll back, set `interject_unanswerable_skip` and `followup_implicit_ref` to false.
- **bak61:** a bare "대답해줘" ("answer me") arrived in a DM; FrogNano-4B-2609 built its search query from those words ("Discord bot response mechanism 2026") and note selection picked an unrelated note. Gemma 4 12B IT read the intent correctly from context but SKIPped because the note was wrong, the queue follow-up SKIPped as well, and the message finally reached the routine. The real request (a Jakarta EE backend exam sheet) was two days earlier in the same DM. Such messages are now recognised by shape (short, no digits, links or technical words, every word a nudge / instruction / continuation word) and the same person's most recent unanswered request (or, for "more detail / why", the question behind the bot's last answer) becomes the effective question. The log keeps the original text and adds `effective_q` and the reason tag "nudge->ctx". With no earlier request the old behavior applies. To roll back, set `nudge_ctx_resolve` to false (no restart needed).
- **bak62:** the two research routines (signal-based, 15-minute refresh) were deleted, and the same instructions now run headless on this server with the supplementary frontier model. The instructions are in `routine-discord-2.prompt.md` (signal) and `routine-discord-90.prompt.md` (scheduled), with the rules unchanged (queue first; notes, INDEX.md, research-log.md, research-done.jsonl; never posts to Discord itself). Allowed tools are narrowed to shell, file read/write, search and web search/fetch, and the webhook secret is removed from the job's environment. Run records: `runs.jsonl` (start, end, exit code, duration); full output: `logs/`. Scheduled-run preview: `python3 run.py precheck`.

## Gateway stall diagnosis (bak57)
"Shard ID None has stopped responding to the gateway" (no Discord heartbeat acknowledgement for about 60 s) happened about 50 times since 9 December, and almost all of them (49 of 53) fall in the same second as a "machine likely paused" line in `keepawake.log`. So the box as a whole froze for a moment; our code did not block the event loop, and it predates bak54-56. Messages missed meanwhile are picked up right after by the 6-second REST check ("poll caught message gateway missed").
- `loop_watch.py` (new): a coroutine stamps the loop every 0.5 s and a separate thread watches it. It logs nothing in normal operation. If the loop is blocked for more than 2 s it logs a `loop-lag` warning with the main thread's call location (repeated at 10, 30 and 90 s, then "running again"); if the watchdog thread itself did not run, it logs `process-pause` (box or process frozen) instead.
- The next time the connection stalls, these two lines in `relay.log` show whether our code or a frozen box is to blame. Test: `loop_watch_test57.py` (5 samples).

## Known limitations
- **For a while since 2026-12-12 21:11 KST the answer routine webhook rejected requests with HTTP 400 because its usage ran out.** FORWARD goes to the supplementary frontier model pool first (bak63), so nothing changes while the pool takes the work. If the pool cannot take it (for example no model has headroom) and the FORWARD that falls through to the routine webhook is rejected, that message (work requests, images, questions the local models couldn't answer, items forwarded from the queue) gets no answer. A code request then continues on the local fallback path (bak66). If a direct call has no answer for more than 15 minutes, `usage_notice.py` says "지금은 응답할 수 없는 상태예요." ("I can't respond right now."). Local answers, research queue follow-up answers and research jobs are unaffected.
- Research jobs (bak62) use the supplementary frontier model's plan usage limits. When a limit is hit the run fails, and queue items go to the answer routine after 2 hours.
- A local-first answer takes about a minute on the CPU-only box (answer writing, 35–60 s, is the largest part). It takes longer when the box is under high load or briefly frozen.
- The judge needs network access and a valid API key. When it is unusable the Gemma judge, about 15 s, runs again (and for 60 s after a failure Gemma is used directly).
- DMs (bak60) arrive only through gateway events (there is no REST catch-up polling). A DM that arrives while the relay is down is not answered. The usage-limit notice scans server channels only, so it is not added to DMs.
- Names written only in Hangul (for example a Hangul spelling of a product or project) are not seen by the distinctive-name rule of note selection.
- Page fetching does not read robots.txt (public addresses only; request gaps and hourly caps limit the load).
- Short follow-up recognition (bak58) covers only short instruction-like messages such as "answer again"; open questions such as "왜?" ("why?") are handled by the bak61 nudge / follow-up recognition (only when an earlier request exists).
- Some small-talk tests give different results on each run (even on failure they fall to FORWARD, which is safe).
- Channels on additional servers are polled only after the REST fallback has seen them once.
- The usage notice script and co-author lookup work only for the main server.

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
- **Config (gate_config.json, re-read on every run):** `forward_backend` (`pool` by default, `routine` = POST the webhook as before), `pool_engines` (the model list, three for now), `pool_preference`, `pool_max_used_percent` 85, `pool_tie_margin` 10, `pool_cooldown_default_s` 1800, `pool_forward_wait_direct_s` 60, `pool_forward_wait_s` 180, `pool_forward_timeout_s` 480, `pool_forward_timeout_repo_s` 900, `pool_research_wait_s` 120, `pool_image_forward` true, `pool_image_engines` (image-capable models, all three for now, bak70). `pool_research_search_all` true (all search options on for research, bak71).
- **Images (bak70):** a FORWARD with images picks only from the models in `pool_image_engines` and lists the downloaded image paths in the prompt so the model looks at them itself. If no capable model can be used, it goes to the routine. See "Image messages (bak70)" in [message-flow](message-flow.en.md).
- **Checks and tests:** `python3 frontier/pool.py status` (usage, headroom, cooldown and next choice per model), `python3 tmp/pool_test63.py` (8 samples, no model calls), `python3 tmp/pool_test65.py` (8 samples: three-model selection and parsing of the third model's output and usage, fake executables, no model calls).
- **Code requests (bak66):** a direct call that asks for code is forwarded to the pool without a local answer. If the pool cannot take it the routine does; if both fail, `frontier/local-fallback-queue.jsonl` -> the relay's `local_fallback_loop` runs the local path once. The routine hand-off result is kept in `frontier/routine-state.json` (status code and time only); fallback events appear in `dispatch-log.jsonl` (`local-fallback-enqueued`) and `relay.log` (`local fallback`). See [message-flow](message-flow.md).
- **Rollback (third model only):** remove its entry from `pool_engines` (no restart needed). If its executable is missing or it is logged out, it goes into cooldown by itself and is skipped.
- **Rollback:** `"forward_backend": "routine"` (no restart needed), or restore the `.bak63` files and restart the relay.

## Bot change requests (bak76)

- **Who:** only the server owner. The same request from anyone else takes the normal path.
- **Flow:** gate (`_selfmod_check`) → relay `_selfmod_launch` (detached) → `selfmod.py run`: snapshot of code, config and instructions (`frontier/selfmod/<time>/snapshot.tar.gz`) → start notice → a supplementary frontier model edits following `frontier/selfmod.prompt.md` → the runner checks syntax and JSON of the changed files and runs the tests the engine listed (at most 4) → restarts the relay and waits for READY (150 s) → reports.
- **Rollback:** a failed check or test, a deleted file, an attempt to change the runner or its instructions, no READY, or a runner error restores the snapshot and restarts the relay.
- **Limits:** one at a time (`frontier/locks/selfmod.lock`). The engine does not restart processes, post to Discord, call webhooks, print secrets or delete files.
- **Records:** `frontier/selfmod-log.jsonl`. Test: `tmp/selfmod_test76.py` (stubbed engine, posting and restart; 6 cases).

### Change reports and the secret (bak77–bak78)

- **Reports:** after a change, the runner sends a `selfmod_report: true` payload to the routine. The routine reads the diff (`changes.diff`, mode 0600), records it in `knowledge/bot-changes.md`, then updates and pushes these docs (Korean and English). The result goes to `selfmod.log_file` as `docs-updated` or `docs-skipped`.
- **Secret:** the webhook secret lives in a cloud secret store (Key Vault). The relay reads it with the signed-in CLI and keeps it in memory only; it is never written to logs or files.

### Restoring the environment after a restart (bak79–bak80, bak83)

When the box restarts, system paths outside the work folder are reset and the relay virtual environment can disappear. So `watchdog.sh` runs `ensure-env.sh` right before starting relay. If everything is already fine, it does nothing.

- **Virtual environment:** if the required packages can't be imported, it deletes `venv` and rebuilds it from `requirements.txt`.
- **Supplementary frontier model executables:** the pool (`frontier/pool.py`) looks for them in `/usr/local/bin`. If a link is missing and the real file is in the home folder (`~/.local/bin`), it links it again.
- **Clearing cooldowns:** if it relinked anything, it clears only the cooldowns in `frontier/usage.json` that came from a missing executable, so requests right after the restore aren't blocked.
- **Cloud CLI:** installed in a home-folder virtual environment (`~/.local/az-venv`); its `/usr/local/bin` link is restored, and the environment is reinstalled if it is gone. The sign-in stays in the home folder, so no new sign-in was needed. While the CLI is unavailable, the secret is read from the environment variable.
- **Package lists (bak83):** if `requirements.txt` changed since the last install (compared with `venv/.req-sha`), it installs it again. Any apt package listed in `system-packages.txt` that is missing is reinstalled too.
- **Records:** each restore leaves an `ensure-env:` line in `watchdog.log`.
