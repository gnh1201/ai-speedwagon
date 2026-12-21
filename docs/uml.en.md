# UML diagrams

[한국어](uml.md) | **English**

Separate from the [architecture diagram](architecture.en.md), which shows the components and how they are laid out, this document uses UML to show how a message moves between modules (sequence), how the modules are connected (class / module dependency), and which states a message and a research-queue item go through (state machine). The diagrams are written in Mermaid, which GitHub renders, and all of them follow the current `discord-relay` code. For space, detailed branches (multi-server rules, DMs, document attachments, images, audio and video and so on) are left out; the detailed rules are in [message-flow](message-flow.en.md) and [knowledge-and-research](knowledge-and-research.en.md).

## 1. Sequence diagram — message processing flow

The relay receives the message, FrogNano-4B-2609 decides name calls and interjections, and the gate decides in the order rules → classification → work type. When the message enters the local answer path, FrogNano-4B-2609 summarizes the request intent in a separate call, Gemma 4 12B IT writes an answer from the notes, search evidence and the intent summary, and the answer is posted if it passes the judge. If there is no note, the question goes to the research queue and is answered through the same path after research; if it can't be answered locally, it is FORWARDed to the supplementary frontier model pool or the answer routine.

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant D as Discord
  participant R as relay.py
  participant NC as name_call.py · interject.py
  participant G as gate.py
  participant F as FrogNano-4B-2609
  participant RI as request_intent.py
  participant LF as local_first.py · kb_answer.py
  participant M as Gemma 4 12B IT
  participant J as Perplexity Decisions API
  participant Q as research_queue.py
  participant DB as dbos_runtime.py (DBOS queues)
  participant RJ as Research job (supplementary frontier model pool)
  participant FP as Supplementary frontier model pool · answer routine

  U->>D: message
  D->>R: gateway event (on_message)
  opt calls the bot by name without a mention, or does not address the bot
    R->>NC: name-call · interjection decision
    NC->>F: YES/NO or INTERJECT probability
    F-->>NC: decision
    NC-->>R: signal (direct · interject) or ignore
  end
  R->>G: gate.decide(kind, target, recent messages)
  G->>G: stage 1 rules · stage 2 reply-target resolution · stage 3 identity guard
  alt decided by rules
    G-->>R: SKIP or FORWARD
  else model stages
    G->>F: classify (SOCIAL / TECH / HARD)
    F-->>G: label
    opt direct · bot-followup · interject, and not SOCIAL
      G->>F: work_type (WORK / RESEARCH + 0–3 search queries)
      F-->>G: work type and queries
    end
    alt WORK, or code request
      G-->>R: FORWARD
    else RESEARCH · local answer path
      G->>RI: _intent_hint (separate call)
      RI->>F: request-intent summary (with recent conversation context)
      F-->>RI: intent summary
      RI-->>G: intent_hint (none on failure)
      G->>LF: local_first.answer or kb_answer.try_answer (with intent_hint)
      LF->>LF: gather evidence: kb.retrieve note · search_store · page_markdown (incl. storing and reusing public URLs from the message, empty store restored from D1)
      LF->>M: generate answer from note · search excerpts · [request intent analysis (reference)]
      M-->>LF: answer
      LF->>LF: rule checks · output guard
      LF->>J: judge intent fit and facts
      J-->>LF: PASS / FAIL
      LF-->>G: answer or failure reason
      alt answer passes
        G-->>R: LOCAL + answer
        R->>D: post reply via reply.py
      else no or weak note → research-queue candidate
        G->>RI: _intent_for_queue (intent summary for the queue)
        RI-->>G: intent_hint
        G-->>R: QUEUE + intent_hint
        R->>D: acknowledgement reply (not for interjections · duplicates)
        R->>Q: enqueue (intent_hint stored in the item)
        R->>DB: enqueue trigger workflow from the 15-second check
        DB->>Q: prepare trigger targets and wake content
        DB->>RJ: research wake (rate capped)
        RJ->>RJ: pull notes from object storage (fail-open)
        RJ->>RJ: research and write a knowledge/ note
        RJ->>RJ: push changed notes to object storage (fail-open)
        RJ-->>Q: research-done.jsonl
        R->>DB: enqueue follow-up workflow after detecting completion
        DB->>LF: kb_answer.answer_from_note (with the stored intent_hint, stored as a step)
        LF->>M: follow-up answer from that note · judge
        M-->>LF: answer
        LF-->>DB: answer or failure
        alt follow-up answer succeeds
          DB->>D: reply to the original question (duplicates blocked by dbos_delivered.sqlite)
        else failure · 2-hour timeout
          DB->>FP: FORWARD (up to 3 attempts, durable wait between retries)
        end
      else not a queue candidate · judge FAIL
        G-->>R: FORWARD
      end
    end
  end
  opt FORWARD
    R->>FP: do_forward: supplementary frontier model pool, answer routine if none can take it
    FP->>D: post reply
  end
  D-->>U: bot's answer
```

- The request-intent summary is not merged into the gate classification or work-type calls; it is requested separately only when the message enters the local answer path (or is put on the research queue). See "Why it stays a separate call" in [message-flow](message-flow.en.md).
- Since 2026-12-20, the research queue trigger, follow-up answer and timeout forward run as DBOS workflows. If relay restarts, finished steps (for example the Gemma 4 12B IT follow-up answer generation) reuse their stored results (see "Durable background pipelines" in [architecture](architecture.en.md)).
- On startup, relay pulls research notes from object storage in the background. A failed pull or push in the research job does not stop the investigation (see "Object storage sync" in [knowledge-and-research](knowledge-and-research.en.md)).
- The judge is the Perplexity Decisions API; only when the API is unavailable does Gemma 4 12B IT judge instead.
- A deep research request is FORWARDed straight to the routine at the rules stage, before the model stages (to the supplementary frontier model pool if the routine POST fails).
- Errors, timeouts and unclear decisions end in FORWARD (fail-open).

## 2. Class / module dependency diagram

The core Python modules with their main functions, and the calls between modules. Dashed arrows are calls made only when needed.

```mermaid
classDiagram
  direction LR
  class relay_py {
    <<relay.py>>
    +on_message() receive gateway messages
    +handle_message() signal decision and batching
    +_gate_then_post() call gate.decide and act on the decision
    +do_forward() forward to the supplementary frontier model pool or routine
    +research_queue_loop() find items every 15 seconds and enqueue them on DBOS
    +local_fallback_loop() move JSONL fallback rows into DBOS
    +page_markdown_poll_loop() enqueue the page conversion workflow
    +_startup_r2_pull() pull notes in the background on startup, restore an empty search store from D1
    +_cloud_sync_loop() D1 sync every 300 s, note sync every 900 s
  }
  class gate_py {
    <<gate.py>>
    +decide() decision entry point, reply-language check
    +deterministic() stage 1 rules
    +model_stage() hard rules and classify
    +classify() FrogNano-4B-2609 SOCIAL / TECH / HARD
    +work_type() FrogNano-4B-2609 WORK / RESEARCH + queries
    +_intent_hint() intent summary for the local answer
    +_intent_for_queue() intent summary for the queue
    +research_queue_check() whether QUEUE is allowed
    +strip_reasoning() remove reasoning blocks and leftover tags from Discord replies
    +reasoning_leak() detect remaining reasoning markers, block posting
  }
  class request_intent_py {
    <<request_intent.py>>
    +enabled() check frognano_intent_to_gemma
    +extract() FrogNano-4B-2609 intent summary with recent conversation
    +clean() clean the output, discard if unusable
  }
  class local_first_py {
    <<local_first.py>>
    +answer() answer from note + search results + page passages
  }
  class kb_answer_py {
    <<kb_answer.py>>
    +try_answer() note answer generation, intent check, rule checks, judge
    +_gen_note_answer() generate note answer with hidden <think> reasoning (3–5 lines), strip reasoning
    +answer_from_note() follow-up answer from that note after research
    +_decisions_judge() Perplexity Decisions API judge
    +try_list_answer() knowledge-list answer
  }
  class kb_py {
    <<kb.py>>
    +retrieve() BM25 note retrieval
    +retrieve_file() restrict to one note
    +build_brief() wake brief
    +_load() fingerprint cache, restore empty knowledge/ from R2
  }
  class search_store_py {
    <<search_store.py>>
    +search() Perplexity Search API, cache and request caps
    +_serpapi_api() multi-search-engine failover, result normalization and cooldown
    +serpapi_api_key() auxiliary search secret-store key, 0600 file and memory cache
    +relevant() related items among stored results, LRU cache 64 entries / 60 s
    +context_block() search evidence block
    +extract_user_urls() extract public URLs from the message and safety-check them
    +record_user_urls() store URLs typed by users
  }
  class page_markdown_py {
    <<page_markdown.py>>
    +prefetch() convert top result pages ahead of the answer
    +context_block() page-text passages
    +set_wake_callback() send conversion requests to the DBOS queue
    +_spawn_batch() convert in a separate nice -n 10 process
    +set_busy() pause conversion while answering
    +read_page() full page text, on demand from R2 if missing
  }
  class research_queue_py {
    <<research_queue.py>>
    +enqueue() add item and link duplicates
    +untriggered(), due() find items to trigger, finish or time out
    +mark_triggered(), update() record status
    +build_wake() research wake content
    +pick_ack() choose acknowledgement text
  }
  class dbos_runtime_py {
    <<dbos_runtime.py>>
    +launch_dbos() start DBOS on the same asyncio loop, register concurrency=1 queues
    +research_trigger_workflow() research wake
    +research_followup_workflow() follow-up answer from the note, or forward
    +research_timeout_workflow() timeout forward
    +local_fallback_workflow() local fallback for code requests
    +page_markdown_batch_workflow() page conversion batch
    +DeliveredStore dbos_delivered.sqlite duplicate-send guard
  }
  class schemas_py {
    <<schemas.py>>
    +load_gate_config() validate gate_config.json, keep last-known-good on error
    +GateConfig 266 valid configuration keys, unknown keys rejected
    +check_payload() validate DBOS workflow payloads
    +decode_jsonl_line() validate JSONL queue rows
  }
  class research_gate_py {
    <<research_gate.py>>
    +collect() collect research signals
    +evaluate() decide whether to wake
    +post_wake() start the research job
  }
  class selfmod_py {
    <<selfmod.py>>
    +detect() recognize the owner's bot-change request
    +run() record base commit and run the change
    +git_commit_and_push() commit and push verified changes
    +git_restore() roll back with git on failure
  }
  class api_server_py {
    <<api_server.py>>
    +handle_health() unauthenticated health check
    +handle_models() list models, speedwagon only (/v1/models, alias /models)
    +handle_model_retrieve() retrieve one model, 404 unless speedwagon (/v1/models/:id, /models/:id)
    +handle_options() CORS preflight, 204 without auth
    +cors_middleware() add CORS headers for Origin requests
    +handle_chat_completions() chat completions & SSE streaming, 400 for any model other than speedwagon
    +KeyLoader() 0600 key file check & hot-reload
    +gather_web_search() FrogNano search decision and intent (answer/title) classification, search_store lookup, result block
    +is_title_generation_request() rule detection of client auto-title requests, forward to FrogNano
    +_append_cot_turn_reminder() add CoT reminder to latest user message on multi-turn chats
    +_append_cot_prefill() append assistant <think> prefill
    +PrefillStreamRestorer restore prefill on first streamed delta, no duplicates
    +ThinkTagTracker() log <think> state of responses (think=yes/unclosed/no/skip)
  }
  class r2_notes_py {
    <<r2_notes.py>>
    +pull() download notes from object storage
    +push() upload changed notes to object storage
    +sync() pull, then push
    +status() non-secret status summary
    +bootstrap_if_empty() restore empty knowledge/ from R2
    +schedule_push() background upload after note writes
  }
  class d1_search_store_py {
    <<d1_search_store.py>>
    +mark_dirty() schedule background D1 push after local writes
    +sync() incremental push and pull
    +bootstrap_if_empty() restore empty local search store from D1
    +status() non-secret status summary
  }
  class r2_pages_py {
    <<r2_pages.py>>
    +schedule_upload_page() upload converted page to R2 in the background
    +ensure_local_page() fetch a page missing locally from R2
    +enforce_local_cache_cap() local pages/ cap 200 MB and 2,000 files
  }
  class d1_db {
    <<Cloudflare D1 speedwagon-search>>
    +queries, results, qr, pages, chunks
  }
  class r2_bucket {
    <<Cloudflare R2 speedwagon>>
    +knowledge/ research notes
    +search-pages/ converted Markdown
  }

  relay_py --> gate_py : gate.decide
  relay_py ..> r2_notes_py : pull on startup
  relay_py ..> d1_search_store_py : restore on startup, periodic sync
  relay_py --> research_queue_py : enqueue, look up items
  relay_py --> dbos_runtime_py : launch, enqueue workflows
  dbos_runtime_py --> research_queue_py : read and record queue status
  dbos_runtime_py --> schemas_py : validate workflow payloads
  research_queue_py --> schemas_py : validate JSONL rows
  api_server_py --> schemas_py : gate_config.json
  api_server_py --> kb_py : build_brief
  api_server_py ..> search_store_py : search (speedwagon, when notes are insufficient), relevant, user URLs
  api_server_py ..> d1_search_store_py : restore on startup
  gate_py --> schemas_py : validate gate_config.json
  search_store_py --> schemas_py : validate gate_config.json
  selfmod_py ..> schemas_py : validate gate_config.json
  dbos_runtime_py --> research_gate_py : post_wake
  dbos_runtime_py --> kb_answer_py : answer_from_note
  dbos_runtime_py ..> page_markdown_py : run conversion in a separate process
  page_markdown_py ..> dbos_runtime_py : wake() conversion request
  relay_py --> selfmod_py : _selfmod_launch detached
  gate_py --> selfmod_py : _selfmod_check
  gate_py --> request_intent_py : _intent_hint, _intent_for_queue
  gate_py --> local_first_py : RESEARCH local-first answer
  gate_py --> kb_answer_py : note answer
  gate_py --> research_queue_py : acknowledgement text
  request_intent_py --> gate_py : _chat, _llm_lock
  local_first_py --> kb_py : retrieve
  local_first_py --> search_store_py : search, relevant, user URLs
  local_first_py --> page_markdown_py : prefetch, context_block
  local_first_py --> kb_answer_py : try_answer
  kb_answer_py --> kb_py : retrieve, retrieve_file
  kb_answer_py ..> request_intent_py : extract when intent_hint is missing
  search_store_py ..> page_markdown_py : new result URLs to the conversion queue
  research_queue_py --> kb_answer_py : answer_from_note callback passed by relay
  research_queue_py --> research_gate_py : post_wake
  r2_notes_py --> schemas_py : validate gate_config.json
  search_store_py ..> d1_search_store_py : mark_dirty, restore if empty
  page_markdown_py ..> r2_pages_py : upload after conversion, on-demand fetch
  kb_py ..> r2_notes_py : restore empty knowledge/
  d1_search_store_py --> d1_db : HTTP API upsert and query
  r2_pages_py --> r2_bucket : search-pages/
  r2_notes_py --> r2_bucket : knowledge/
```

- `relay.py` also calls name-call detection (`name_call.py`), interjection (`interject.py`), reply language (`lang.py`) and reply posting (`reply.py`). Only the core modules of the answer path are drawn here.
- `selfmod.py` handles only the owner's bot-change requests: it records the base commit, commits and pushes verified changes with git, and rolls back with git on failure ([operations](operations.en.md)).
- `d1_search_store.py` and `r2_pages.py` keep the local search store and converted pages durably in Cloudflare D1 (`speedwagon-search`) and R2 (`search-pages/`), and restore them when the local copy is empty. The answer paths read only the local cache ("Cloudflare D1 + R2 durable storage" in [knowledge-and-research](knowledge-and-research.en.md)).
- `r2_notes.py` keeps local `knowledge/` in sync with S3-compatible object storage (Cloudflare R2). Relay calls `pull()` on startup; the research job (`research/run.py`) calls `pull()` before a run and `push()` after it.
- `search_store.py` uses multi-search-engine failover in addition to the Perplexity Search API. An auxiliary search failure is silently ignored, and after a 429, quota or authentication error it is not called for 15 minutes ("SerpApi search provider" in [knowledge-and-research](knowledge-and-research.en.md)).

## 3. State machine diagram — message and research-queue item

The states one message goes through from arrival to the end. Names in parentheses are research-queue item statuses.

```mermaid
stateDiagram-v2
  [*] --> Received: Discord message received
  Received --> Filtered: not a relay signal, rule SKIP
  Received --> Classified: signal present, gate.decide
  Classified --> Filtered: nothing to answer for an interjection not addressed to the bot
  Classified --> LocalAnswering: RESEARCH, local answer path
  Classified --> Escalated: WORK, code request, error or unclear decision
  state LocalAnswering {
    [*] --> IntentSummary
    IntentSummary --> GroundedAnswer: intent summary, or notes only on failure
    GroundedAnswer --> Judged: rule checks and judge
    Judged --> [*]
  }
  LocalAnswering --> LocalAnswered: LOCAL, answer passes
  LocalAnswering --> QueuedForResearch: no or weak note, QUEUE
  LocalAnswering --> Escalated: not a queue candidate, FORWARD
  QueuedForResearch --> Researching: included in a research wake (triggered)
  QueuedForResearch --> Dropped: stale interjection item
  Researching --> Researched: research-done, note written
  Researching --> Escalated: research failed, 2-hour timeout
  Researched --> PostResearchLocalAnswer: follow-up answer from that note
  PostResearchLocalAnswer --> Replied: answered
  PostResearchLocalAnswer --> Escalated: follow-up answer failed
  PostResearchLocalAnswer --> AlreadyAnswered: bot already answered meanwhile
  LocalAnswered --> Replied: posted via reply.py
  Escalated --> Replied: answered by the supplementary frontier model pool or routine
  Escalated --> ForwardFailed: retries exhausted
  Replied --> [*]
  Filtered --> [*]
  Dropped --> [*]
  AlreadyAnswered --> [*]
  ForwardFailed --> [*]
```

- For the state transitions of research-queue items alone (duplicates `dup_of`, `forward_failed` and so on), see the queue lifecycle diagram in [knowledge-and-research](knowledge-and-research.en.md).
- An acknowledgement reply may be posted first when an item is queued, but an acknowledgement does not count as an answer.
