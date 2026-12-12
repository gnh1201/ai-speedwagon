# Knowledge and research

[한국어](knowledge-and-research.md) | **English**

## Knowledge notes

The `knowledge/` folder holds per-topic Markdown notes built up by the research jobs (supplementary frontier model; currently around 100).
- **`INDEX.md`** — one topic per line: `- [topic](file.md) — one-line summary (last updated)`. It is the basis for retrieval and for knowledge list answers.
- **`research-log.md`** — a log of what the research jobs researched or corrected, and which notes the answer routine read.
- **`state.json`** — read positions that remember how far the signal research job has read in each channel.
- Notes record their sources and verification status, and also whether the bot's earlier answers were right or wrong (corrected when an error is found).
- This repository does not include note contents.

## Retrieval (`kb.py`)
Retrieval works without a model (about 40 ms for a cold query).
- Korean bigrams + English word tokens, **BM25** (k1 1.4, b 0.6) with field weights (file name and title 4, INDEX line and headings 2, body 1). The index is reloaded when notes change.
- Confidence is the idf-weighted **query coverage** together with the score. A note answer on the direct path needs coverage ≥ 0.5 and score ≥ 8. Research follow-up answers and the note part of a local-first answer accept coverage ≥ 0.3 and score ≥ 4 (0.5 / 8 counts as a "strong" match, which lets local first skip the search API unless the question is about fresh information). If the runner-up scores above 85% of the best note with at least its coverage, the match is "ambiguous top-2"; below the thresholds it is a "weak match".
- Request phrases such as "그간 조사한 거 말해봐" ("tell me what you've researched so far") and generic words such as "최신 소식", "확인해 봐", "근황", "뉴스" carry no topic and are removed from the query. There are abbreviation aliases (e.g. ECC ↔ elliptic curve) and a boost (×1.35) for short acronyms named in a title, file name or INDEX line.
- `retrieve_file` limits retrieval to one specific note (used for follow-up answers).
- **Distinctive-name rule (bak56).** A name in the question (capitalized, CamelCase, ALLCAPS, letters + digits such as CVE-…, or a Latin word of 4+ letters that is not a common English word and appears in at most 15% of the notes, e.g. WelsonJS) must appear in the chosen note, otherwise the note is dropped. A note that names it in its title, file name or INDEX line scores ×1.5, in its file name another ×1.3, and the note that talks about the name most wins ties. Names written only in Hangul are not seen by this rule.
- **Rewrite protection.** If a note disappears or shrinks below 30% of its previous size while a research job rewrites it, its previous version is used for up to 15 minutes.
- **Excerpt.** The title, "마지막 갱신" and "관련:" lines and the "open questions" / "bot answer accuracy" sections are left out. The other lines are scored by word overlap with the question (fact sections ×1.15, long lines slightly lower) and at most 8 lines / 1000 characters (`note_answer_excerpt_chars`) are kept in their original order. Local-first answers take 900 characters (`local_first_note_chars`) from the best note.

## Wake brief
For direct-call, name-call and follow-up wakes that gate FORWARDs, relay attaches a `brief`: excerpts from up to 3 matching notes (about 1500 characters in total). The answer routine uses these excerpts as a starting point but rechecks time-sensitive content. It only runs retrieval, with no model call (about 2 ms), and on error the wake is forwarded without a brief.

## Note-based local answers (`kb_answer.py`)
This is stage 6 in [message-flow](message-flow.en.md). Key points:
- The conversation context (up to 6 messages before, `note_answer_context_msgs`, and up to 5 later messages from the same asker, 140 characters per line) is anonymized (asker/bot/participant A…) with links and mentions masked, and is put into the prompt as "untrusted data".
- One-sentence intent → 1–2 sentence answer. The first sentence must answer the intent directly (yes/no first).
- Numbers, dates, versions and names not found in the notes are rejected, as are verification claims such as "확인했어요" ("I've checked") and past dates described in the future tense. Adding widely known, stable background knowledge is allowed.
- Answers don't use phrases like "according to the notes/memo".
- **Evidence size.** The note excerpt is at most 8 lines / 1000 characters. A local-first answer uses 900 characters of note plus a search block of up to 1200 characters (about 2100 characters of evidence in all), and the answer is limited to 220 tokens (`note_answer_max_tokens`).
- **Judge (bak59).** After the rule checks, the PASS/FAIL judge is the Perplexity Decisions API (`pplx-decider-v1.3`): if any of ten yes/no questions about the same evidence has a problem probability of 0.5 or higher, the result is FAIL, and a FAIL from the API is final. The Gemma 4 12B IT judge runs only when the API is unusable ([message-flow](message-flow.en.md)).

## Research queue lifecycle

```mermaid
stateDiagram-v2
  [*] --> pending: QUEUE decision
  pending --> triggered: included in a research wake
  triggered --> answered: completion recorded + follow-up answer posted from notes
  triggered --> forwarded: failure · timeout · review failed
  pending --> forwarded: timeout
  triggered --> skipped_already_answered: bot already answered in the meantime
  forwarded --> forward_failed: retries exhausted
```

1. **Enqueue.** On a QUEUE decision, relay appends an item to `research-queue.jsonl` (question text, channel and message identifiers, status, etc.). The question stores the **effective text** after reply-target resolution.
2. **Deduplication.** The same message is the same item. If an open item with the same normalized text, or with a token Jaccard similarity ≥ 0.85, exists recently (6 hours by default), the new item is linked as `dup_of`; it is not researched separately and finishes together with the representative item.
3. **Trigger.** `research_queue_loop` runs a tick every 15 seconds and sends items that haven't been triggered yet to the research job in **a single wake**. There is a per-hour limit (4 by default) and a minimum gap (120 seconds by default), and failed attempts count toward the limit. Ordinary signal-based wakes also carry queue information and process items. Since bak62 a wake no longer goes to a webhook; it starts the supplementary frontier model job on this server (`run.py signal`) in the background right away (`research_backend`: `local`).
4. **Research.** The research job investigates, writes notes, and appends one line `{id, status: done|failed, note_path, done_at}` to `research-done.jsonl` (for the same id, the last line is valid). The research job only reads the queue file.
5. **Follow-up answer.** When relay detects completion, it limits retrieval to that **one note**, writes an answer with Gemma 4 12B IT (same rules, intent and judge), and posts it **as a reply to the original question**. The context is fetched again from the latest conversation at that moment.
6. **Failure handling.** On research failure, missing note, judge FAIL, posting failure, or a 2-hour timeout, the item is forwarded to the answer routine (up to 3 retries). **The answer routine is currently paused because its usage ran out (since 2026-12-12 21:11 KST; the webhook rejects with HTTP 400).** This forwarding therefore fails for now, and the item ends as `forward_failed` once the retries run out.
7. **Preventing double answers.** Right before the follow-up answer, right before posting (a local answer takes about a minute), and right before every FORWARD fallback, relay reads the later channel messages to check **whether the bot already answered the question** (a reply to the question, a reply to a reply to the question, or a sufficiently long non-reply message mentioning the asker; acknowledgement replies excluded). If it did, the item ends as `skipped_already_answered`. If the check itself fails, it proceeds as before. When a mention-only message that is not a reply took over the question just before it and was queued (bak47), a bot answer to that earlier question also counts as "already answered".
8. **Interjection items (bak50).** Questions and technical remarks chosen for an interjection on a message that did not call the bot enter the same queue (`kind` is `interject`). The answer after research is posted as a reply to the original message. An interjection item older than `interject_queue_max_age_s` (default 1800 seconds) is treated as "the conversation has moved on" and ends as `dropped` with no research request, answer or hand-over. When it is handed to the agent system it is marked as an interjection, not a direct call.
9. **Link items (bak52).** A question or request with a link enters the queue directly, with no note lookup ([link research first](message-flow.en.md#link-research-first-bak52)). The item carries `link_research: true` and `urls`, and the wake carries the list of links with an instruction to read the linked pages first and create or improve the related note. The same text with different links is not merged as a duplicate. The follow-up answer is the same as for other items (Gemma 4 12B IT answers from that note with the link removed from the question; on failure the item is forwarded). The queue timeout (`research_queue_timeout_h`, 2 hours) is unchanged.
10. **Numbers and fresh-information questions (bak53).** A question or request caught by the hard rule "numbers" or "current events / numbers / versions" that has no usable note enters the queue ([numbers and fresh-information questions go research-first too](message-flow.en.md#numbers-and-fresh-information-questions-go-research-first-too-bak53)). Wish forms such as "~알고 싶어" ("I want to know") and "궁금" ("curious") also count as questions or requests. After that it is handled like any other item.

## Configuration (not secret)
`research_queue` (on/off), `research_queue_on` (list of reasons that send a message to the queue), `research_queue_max_triggers_per_hour`, `research_queue_min_trigger_gap_s`, `research_queue_max_pending`, `research_queue_dedup_h`, `research_queue_timeout_h`, `research_queue_poll_s`, `research_queue_forward_retries`, `research_followup_min_coverage`, `research_followup_min_score`, `research_queue_post_ack`, `research_followup_skip_answered`, `interject_queue_max_age_s`, `link_research_first`, `fact_rule_research_first`.

## Signal-based research wake (`research_gate.py`)
Separately from the queue, new messages in the watched channels are collected in a buffer and checked about every 5 minutes. Greetings, thanks, laughter and very short posts are discarded; links, code, technical terms, versions, incidents, careers and product names are treated as worth researching. Ambiguous cases are decided YES/NO by FrogNano-4B-2609, and on a model error, a post with 20 or more meaningful characters passes. A research job runs only when there is something to research (at least 5 minutes between wakes). Since bak62 it starts the supplementary frontier model job in the background instead of calling a webhook; only one job runs at a time, and wakes that arrive during a run are merged and run once more afterwards. This buffer is independent of the answer gate.

## Accumulated search store (`search_store.py`, bak54)
- Every Perplexity Search API result is kept in `/workspace/discord-relay/search-store/`: `store.sqlite3` (queries, results deduplicated by URL, query-result links) and `searches.jsonl` (one line per API query: time, query, message hash, URLs, titles). Message identifiers are not stored, only a one-way hash.
- Local answers use this search and earlier related stored results.
- The research jobs do not use the raw snippets of the stored search results (`search_store.py query`, `recent`, `searches.jsonl`); they research with their own searches (owner's request, 2026-12-12 14:50). The Markdown-converted page text described below may be used read-only alongside their own searches (2026-12-12 15:40).
- The API key is read from a mode-600 file outside git and refreshed from the cloud secret store when stale. It never appears in logs, docs or chat.
- Config: `search_enabled`, `search_store_context`, `search_max_queries_per_msg` (3), `search_max_results` (5), `search_max_requests_per_hour` (30), `search_max_requests_per_day` (300), `search_cache_h` (72), `search_cache_h_realtime` (6), `search_context_results` (4), `search_context_chars` (1200), `search_skip_on_strong_note`, `local_first_note_chars` (900), `local_first_rate_per_hour` (30).

## Page text via Microsoft MarkItDown (bak55)
The Search API mostly returns URLs and short excerpts, so the pages behind the stored results are fetched, converted to Markdown and accumulated (`page_markdown.py`, MarkItDown 0.1.10 with PDF support).
- **Never on the answer path.** When a search saves new results, a background thread in relay wakes up and, only if URLs are pending, starts a short-lived separate process (`nice 10`, a lock file keeps it to one) that handles up to 25 of them. MarkItDown and its PDF tools (about 100 MB) use memory only while that process runs. Local answers do not wait for this worker. The only wait is the top-3 prefetch (bak56): before Gemma 4 12B IT answers, the top 3 pages of the current search are converted in a separate process for at most `page_markdown_prefetch_deadline_s` (9 s), and a page not ready by then falls back to its API excerpt. The worker pauses while an answer is being built (`page_markdown_pause_while_answering`, marker file `search-store/answer.busy`).
- **Fetch rules:** 12 s request timeout, 3 MB per page, http/https only, public addresses only (internal, loopback and metadata addresses are refused and every redirect hop is checked again), at most 1 request per second overall and 4 s between requests to the same host, 120 per hour, a User-Agent that identifies the bot. Only HTML, plain text, Markdown and PDF are converted; other types are skipped. Failures are retried after 1 h, 6 h and 24 h, at most 3 attempts; 404/410, unconvertible types, pages with less than 200 characters of text (JavaScript-only, paywalls) and error pages are final and not tried again.
- **Cleaning:** navigation, header, footer, sidebar, forms, scripts and cookie/consent/menu/share blocks are removed from the HTML before conversion; after MarkItDown, images and link targets are dropped and blank lines collapsed. Up to 40,000 characters are stored.
- **Storage:** `search-store/pages/<sha1(URL)>.md` (front matter: url, title, fetched_at KST, source_query, status, content_type, chars, truncated, then the text). In `store.sqlite3`, `pages` (one row per URL: status, title, file path, attempts, next try, a 600-character excerpt) and `chunks` (passages of about 520 characters with their word sets). One entry per URL. A converted page is fetched again only when it is older than 14 days and a newer search found the URL again.
- **Local answers:** the search block in the Gemma 4 12B IT prompt uses the passages that best match the question instead of the API excerpts (scored separately with the question and with the FrogNano-4B-2609 search queries, so a Korean question can match an English page). Stored pages that are not in the current search but match the question well replace results that have no page text, at most 2. The block keeps the old size of 1200 characters, so the prompt does not grow (same question measured: excerpts 31.9–32.4 s, page text 30.4–30.5 s). Page text is marked as untrusted external text.
- **Commands for the research jobs (no API call):**
  `cd /workspace/discord-relay && venv/bin/python search_store.py pages "keywords" -n 5` (title, URL, fetch time, matching passages; `--chars 600 --days 30 --per-page 2`),
  `venv/bin/python search_store.py page <URL or hash prefix>` (one full page, `--max-chars`),
  `venv/bin/python search_store.py fetch -n 10` (convert pending pages now), `venv/bin/python page_markdown.py stats`.
- **Config (hot reloaded, on by default):** `page_markdown_enabled`, `page_markdown_context`, `page_markdown_context_chars` (1200), `page_markdown_context_extra_pages` (2), `page_markdown_max_chars` (40000), `page_markdown_max_bytes` (3000000), `page_markdown_fetch_timeout_s` (12), `page_markdown_min_gap_s` (1.0), `page_markdown_host_gap_s` (4.0), `page_markdown_max_per_hour` (120), `page_markdown_refetch_days` (14), `page_markdown_max_attempts` (3), `page_markdown_batch` (25), `page_markdown_prefetch_top_n` (3), `page_markdown_prefetch_deadline_s` (9), `page_markdown_pause_while_answering` (true).
