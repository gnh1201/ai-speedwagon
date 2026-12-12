# Message flow

[한국어](message-flow.md) | **English**

## 1. Signals (relay)

When relay receives a message, it detects signals in the order below. The signal type (`kind`) determines which gate rules apply afterwards.

| Signal | When | Handling |
|---|---|---|
| **direct** | The bot is mentioned, or someone replies to a bot message | Immediately, without batching. Works in every allowed server. Explicit mentions and replies are exempt from rate limits |
| **called-by-name** | The bot is called by name without a mention (e.g. its nickname) | FrogNano-4B-2609 decides YES/NO whether the bot is being addressed or merely talked about. If the model fails, times out or is busy, **rules decide** (a message that starts with the name or briefly calls it is a call; "냥미네이터가 …"-style mentions are not). The same rules apply when relay's own 20-second limit runs out first. Same path as direct. Limited to 5 per user per 10 minutes |
| **bot-followup** | Someone the bot just answered continues without a mention (about a 10-minute window) | Processed immediately |
| **repo-request** | A request to modify / open a PR on a named repo | Processed immediately (main community server only) |
| **interject** | A message that doesn't call the bot, where FrogNano-4B-2609 judges that a reply from the bot would clearly help | Processed immediately: tries a note answer, then the research queue, and hands the message to the agent system if neither applies. See "Interjection decision" and "Interjection answer path" below |
| answer-like · tech-question · tech-statement · career-concern | The old regex fast paths | Now used only as the **fallback for the interjection decision** when `interject_rule_fallback` is true (model error, timeout or busy; off by default) |
| **flush** | Batch of ordinary conversation (45 s of quiet (20 s when the batch has technical signals) / 15 messages / 4 minutes) | Sent to gate together with a list of signals (technical, image, amounts, etc.) |
| **quiet-after-active** | Several people were talking actively, then it went quiet for about 7 minutes | Once per channel per hour; skipped at night and if the bot spoke recently |
| **no-response-followup** | No reaction for more than 3 minutes to a substantive technical remark by the bot | Skipped if the remark was short or already repeated |

The `image` signal is added to the batch signals when a message has an image attached.

### Interjection decision (FrogNano-4B-2609)
Whether the bot speaks first on a message that doesn't call it (watched channels of the main server) is decided by one FrogNano-4B-2609 call.
1. Messages with only laughter or emoji, or that are too short, don't reach the model.
2. **The identity guard comes first.** The model tends to jump in on questions about the bot's identity, such as "쟤 무슨 모델 기반이에요?" ("what model is that bot based on?"), so those questions are not sent to the model and get no interjection.
3. The per-channel hourly limit and a 15-second gap after the bot's last post apply.
4. **While the gate is processing a direct call or a bot-followup, the model is not called.** The number of live calls in progress is counted (raised inside `gate.decide`, lowered in `finally`); if it is not zero the decision is skipped at once and logged to `interject-log.jsonl` as `live call in progress`. Both models share the same CPU, and this keeps an interjection check from slowing down an answer someone asked for. It can be turned off with `interject_skip_during_live` (on by default).
5. FrogNano-4B-2609 looks at the target message alone, without conversation context, and outputs one of `INTERJECT | RESEARCH_ONLY | SKIP`. The prompt holds the criteria and 10 examples (taken only from the tuning split of the evaluation) plus one synthetic example. The bot interjects only when P(INTERJECT), computed from the first-token probabilities, is at or above the threshold (`interject_threshold`, currently 0.7).
6. On model error, timeout or busy (no turn within 2 seconds), the bot **stays quiet and skips** (`interject_rule_fallback` false, the current setting). The log line reads `model unavailable (error type), quiet skip`. Setting it to true brings back the old regex rules. When the model is busy the rules interject far more easily, and an unwanted post went out that way once.
7. Every decision is logged to `interject-log.jsonl` with the probability, the decision, what the rules would have done, and any fallback reason.

### Interjection answer path (bak50)
A message chosen for an interjection is answered through notes and research like the other paths (`interject_note_answer`, on by default). The safeguards (identity guard, per-channel hourly limit, 15-second gap, skipping during a direct call) are unchanged.
1. Identity questions, bot internals (messages that mention the frontier model, the agent system and the like), messages with code, and work requests are **handed to the agent system** as before. A question or request with numbers gets a local note answer if a strongly matching note exists, otherwise it goes to the research queue (bak53). Neither notes nor the queue are used for the cases listed before it. A question or request with a link skips the notes and goes straight to the research queue (bak52, [link research first](#link-research-first-bak52)).
2. Any other message is tried against the knowledge notes. If Gemma 4 12B IT passes the intent check and the judge, the result is **LOCAL**: the answer is posted as a reply to the original message. If the bot posted in the same channel within the last 120 seconds, it is not posted.
3. If there is no suitable note or it is weak, the message goes to the **research queue (QUEUE)**: the research job (supplementary frontier model) researches it and writes a note, and then relay posts the answer from that note ([queue lifecycle](knowledge-and-research.en.md)). For interjections the queue also takes technical remarks that are not questions. Since bak67 an acknowledgement reply is posted when a message goes into the queue (except duplicates and interjections, [queue lifecycle](knowledge-and-research.en.md)).
4. If a direct call is being processed, or Gemma 4 12B IT is not free within 5 seconds, no note answer is attempted and the message is quietly skipped (bak58; it used to be handed over), so an answer someone asked for is never delayed.
5. **Late answers are prevented:** a queued interjection older than 30 minutes (`interject_queue_max_age_s`, default 1800 seconds) is dropped (`dropped`) with no research, answer or hand-over. The "already answered?" check before the follow-up still applies.
6. If the note answer fails after research and the message is handed to the agent system, it is marked as an interjection, not a direct call, and the agent system is told to answer only if it helps the conversation as it is now.
7. Setting `interject_note_answer` to false restores "always hand over" with no restart.
8. **Nothing answerable means a quiet skip (bak58).** If the message went through the note answer, local-first answer and research check exactly like the other paths and is neither answerable nor queueable, nobody asked the bot, so the agent system is not woken: **SKIP** (`interject_unanswerable_skip`, on by default). Work requests, questions about the bot itself, internals and identity questions are still handed over as in item 1. With the research queue off they are handed over as before.
9. **Short follow-up (bak58):** a short instruction such as "answer again" that arrives **right after the bot answered the same person's question** (within 5 minutes, nobody else spoke in between, nobody else mentioned) is treated like a reply to that question even if it is not a Discord reply (`followup_implicit_ref`, on by default). The original question becomes the question for note search, search queries and the research queue, and the bot's earlier answer plus an "answer request" line are passed as context. This applies to direct calls and name calls as well as interjections. It is not applied if the question is older than 15 minutes or the message is not an instruction.

Direct mentions, name calls, bot-followup, repo-request, cooldowns, the "already answered" check, spam checks and research signal collection are unchanged. RESEARCH_ONLY gets no reply; research signals stay with the existing research decision.

Evaluation (176 real messages from the past week, held out for testing): the old rules interjected 89 times, 73 of them wrongly, and missed 5. FrogNano-4B-2609 (with examples, no context) interjected 26 times, 10 wrongly, and missed 5. Adding conversation context did not help. A replay through the live code path changed the output on a few borderline messages, so the threshold is 0.7 (18 interjections, 4 wrong, 7 missed). One decision takes about 0.7 seconds (median).

### Limits on the relay side
- Batch wakes (flush): at least 5 minutes between wakes in one channel (2 minutes for messages with amounts), at most 6 per channel per hour and 30 per hour overall. A flush that comes too early is merged back and retried later, not dropped. A social chime-in while several people talk actively: once per 30 minutes per channel.
- direct: 5 per user per 10 minutes, 40 per hour overall (explicit mentions and replies are exempt).
- Messages from the bot itself and from other bots or webhook authors are ignored.

## 2. Stages of gate.decide()

```mermaid
flowchart TD
  A[Wake candidate] --> B[1 Rules<br/>already answered · spam · laughter only · cooldown]
  B -->|SKIP| X1[SKIP]
  B --> C[2 Reply-target resolution<br/>meta instruction · mention only]
  C --> D[3 Identity guard]
  D -->|identity question| X2[Joking deflection LOCAL or FORWARD]
  D --> E[4 FrogNano-4B-2609 classification<br/>SOCIAL / TECH / HARD]
  E --> F[5 FrogNano-4B-2609 work type<br/>WORK / RESEARCH + strong rules]
  F -->|WORK| X3[FORWARD]
  F -->|RESEARCH| G[6 Local-first / note answer<br/>Gemma 4 12B IT + intent + judge]
  G -->|pass| X4[LOCAL]
  G -->|no note · weak| H[7 Research queue check]
  H -->|pass| X5[QUEUE]
  H -->|no| X3
```

### Stage 1 — Rules (no model)
- If the bot already answered the message: SKIP. Spammy messages or messages containing only laughter/stickers: SKIP.
- quiet-after-active: SKIP at night (00:00–08:00 KST), or if the bot just spoke or spoke within the last 30 minutes.
- no-response-followup: SKIP if the bot's earlier remark was short or not technical.
- Messages already delivered through a fast path are not sent again by flush.
- If there is an image: FORWARD (it needs to be understood). repo-request (and, when the rule fallback is on, the fallback kinds tech-question, career-concern and tech-statement) are always FORWARD once these checks pass. interject is FORWARD only when `interject_note_answer` is off or neither a note answer nor the queue applies (see "Interjection answer path").

### Stage 2 — Reply-target resolution
- If the message is a Discord "reply", relay fetches the **replied-to message and its surroundings** (the N messages before it, and later messages from the same author) via read-only REST and passes them to gate. Replies to bot messages don't use this path.
- If the reply is a **meta instruction** (a short instruction such as "다시 답변해줘", "answer again") or a **mention-only reply** (a mention plus trivial filler such as "?", "응" ("yeah") or "답변" ("answer")), the text of the replied-to message becomes the **actual question**. Every later decision (rules, identity, retrieval, queue) is based on that text.
- For a reply that has its own topic, the replied-to message is attached only as context in the prompt.
- If the same question is already in the queue, it is treated as a duplicate (dup) and not researched again.
- **A mention-only message that is not a reply:** if the same person posted a substantive message in the same channel within about 3 minutes, with at most 2 messages from other people in between, that message becomes the question (someone posted a question and then a separate mention). The rest of the path is the same as for a mention-only reply.
- If there is no such earlier message, the target can't be fetched, or the target has no usable content, it is FORWARD as before.
- **Nudges and follow-ups with no content of their own (bak61):** short messages such as "대답해줘" ("answer me"), "답 좀", "아직이야?" ("still waiting?"), "더 자세히 알려줘" ("tell me in more detail"), "왜?" ("why?") or "그래서?" ("so?") are recognised by shape, not by a fixed phrase list (short, no digits, links or technical words, every word is an instruction, nudge or continuation word, and at least one is a cue word such as answer / still / why / more / in detail / so). For such a message the **effective question** is looked up in the same person's earlier conversation; when found, FrogNano-4B-2609 search-query generation, note selection and excerpting, the Perplexity search and the research queue all use that question. (a) "answer me" type: the same person's most recent substantive request that the bot has not answered yet (within 30 minutes in a channel, within 14 days in a DM); (b) "more detail / why / so" type: the question behind the bot's last answer to that person (that answer is passed as context). If there is no earlier request, the message text is used as before. It applies to direct calls, name calls and DMs, not to interjections. The gate log keeps the original text (`excerpt`) and adds `effective_q` and the reason tag "nudge->ctx". Set `nudge_ctx_resolve` to false to turn it off.

### Coalescing wakes
When a question and a mention were sent separately, the question (as an interjection) and the mention (as direct) used to wake the answer routine separately, and the bot answered twice. Now relay remembers each message's wake state (pending, forwarded, local answer, queued, skipped) so that only one answer goes out.
- If the earlier question's wake is still pending or hasn't started, the mention takes the question over and the earlier wake becomes SKIP ("merged into the mention").
- If the earlier question's wake was already forwarded or answered locally, relay waits up to 150 seconds for the bot's answer. If it arrives, the mention is SKIP; if not, the mention answers once.
- If the bot already answered the earlier question (checked the same way as the queue follow-up's "already answered" check), the mention is SKIP.

### Stage 3 — Identity guard
Questions about the bot's own model, provider or identity, such as "무슨 모델이야?" ("what model are you?") or "누가 만들었어?" ("who made you?"), are **not sent down the note path.** They are handled with a light joking deflection (generated by a local model and passing review) or forwarded. Questions about a topic ("리눅스는 누가 만들었어?", "who made Linux?") don't count.

**Messages that only mention AI product or model names (bak51).** A message where an AI product or model name appears **only as a topic** (for example "which is better, subscription A or subscription B?") is not a question about the bot. It used to be forced to the agent system by the hard rule ("bot internals / model identity") as soon as such a name appeared. Now it takes the normal path: **note answer (LOCAL) → research queue (QUEUE) → answer after research** (`model_mention_note_answer`, on by default). Messages aimed at the bot itself are still FORWARD. The test is whether a second-person word ("you", "your", 너/넌/네/니/당신) or one of the bot's names appears together with a model, provider or internals word, and whether bot-internal words such as the frontier model, the agent system, the routine or the prompt appear. Answers on this path get an extra output check: an answer in which the bot states its own identity ("I am … model", "I'm built on …", 저는 … 모델이에요, 제가 … 기반) is dropped. A dropped answer is not posted and is treated like an insufficient note ([safety](safety.en.md)). Other hard rules, such as amounts and fresh information, still apply.

### Link research first (bak52)
When a direct call, name call, bot-followup or interjection contains an http(s) link together with a question or request (`link_research_first`, on by default), the message **skips the note lookup and the note answer and goes straight to the research queue (QUEUE)**, whatever its length and whether or not a matching note exists.
- **Flow:** the queue item is marked `link_research: true` with its `urls` → the research job reads the linked page, creates or improves the related note, and records completion in `research-done.jsonl` → relay has Gemma 4 12B IT write the answer from that note, passes it through the judge, and posts it as a reply to the original message (the link is removed from the question before retrieval). If the answer fails review, or research fails or times out, the message is forwarded to the agent system as before.
- **Hard rules this path takes precedence over:** long or multi-line text, link/media/file reference, current events / numbers / versions, numbers, and "do something" requests.
- **Still FORWARD as before:** questions about the bot itself (identity, model or provider, prompt, the frontier model, the agent system, the routine), work requests (code, PR and issue work, running, deploying or testing, the bot's computer; FrogNano-4B-2609 decides the work type, and reading a link, as in "take a look at this post", counts as research), repository modification requests, the money, leak, career, correction/disagreement and code rules, images and attachments (no link), messages that refer to a link without containing one ("did you read the link?"), a bare link share with no question or request (the old path unchanged), and GIF or Discord attachment links.
- If the queue is full or the channel's hourly limit for local answers is reached, the old path is used.
- Setting `link_research_first` to false restores the old behavior with no restart.

### Numbers and fresh-information questions go research-first too (bak53)
A question or request caught by the hard rule "numbers" or "current events / numbers / versions" that has no usable note (no note, weak match, ambiguous top-2) **goes to the research queue (QUEUE) instead of being handed to the agent system** (`fact_rule_research_first`, on by default). The research job researches it and writes a note, and Gemma 4 12B IT answers from that note. If a strongly matching note exists, the bot answers locally from it (LOCAL) as before.
- **Background:** on 2026-12-12 at 02:49, "이스라엘 8200 부대와 삐삐 폭탄 작전에 대해 알고 싶어" ("I want to know about Israel's Unit 8200 and the pager bomb operation") hit the "numbers" rule because of "8200", and the note match was weak. But the queue's question/request check did not treat "…에 대해 알고 싶어" ("I want to know about …") as a request ("not a question/request"), so the message was FORWARDed.
- **Wider question/request check:** the queue check now counts `알려줘·알려줄래·설명해줘·정리해줘·말해줘·찾아줘·소개해줘` and polite forms (`주세요·줄래요·주실래요`), wish forms (`알고 싶어·알고 싶습니다·궁금`), `뭐야·어때`, question marks and English asks (`tell me, explain, what is`) as questions or requests. This widening also applies to the queue check on the other paths.
- **Treated as factual:** a question or request that contains numbers or fresh-information/version words was already judged by the hard rule to need fact checking, so it counts as worth researching even if the research-topic check (FrogNano-4B-2609 YES/NO) says NO. Messages that refer to the bot with a second-person word or its name ("요즘 네 고민은 뭐야?", "what are you worried about these days?") are excluded.
- **Work-type check failure:** for the "current events / numbers / versions" rule, a question or request that is not about the bot itself and has no link or correction can still reach the queue when the FrogNano-4B-2609 work-type check fails and the rules stand in for it.
- **Still FORWARD as before:** number statements that are not questions ("128기가 통합메모리 머신에 다들어갈거 같아요"), questions about the bot itself, work requests, repository modification requests, the money, leak, career, correction/disagreement and code rules, link/media/file references, and cases where a note answer was dropped by a fact check (for example a past date written in the present tense).
- Setting `fact_rule_research_first` to false restores the old behavior (including the old question/request check) with no restart.

### Local-first answers + Perplexity Search API (bak54)
Config `local_first` (on in the current config; the code default is off). The routine answers directly only **requests that need real work** (changing code or files, handling a PR, issue or commit, deploying, building or running tests, inspecting a specific log or file, checking the bot's server). Gemma 4 12B IT answers everything else locally.

1. The FrogNano-4B-2609 work-type call now returns **the label plus 0–3 search queries (Korean/English)** in one call (`frognano_search_queries`). A grammar fixes the format; for WORK the model stops after the label. Compared with a second call, the prompt is processed once and work requests cost nothing extra. With no queries, the message without request phrasing becomes the query.
2. Each query is first looked up in the accumulated store (identical or similar query within 72 h, 6 h for fresh-information questions); only missing ones call the Perplexity Search API, one query per request. The API accepts up to five queries per request but merges their results into one list, so queries are sent separately to file results under their own query. Hourly and daily request caps apply, and a strongly matching note skips the API unless the question is about fresh information.
3. Gemma 4 12B IT answers from the best note excerpt (900 characters; coverage ≥ 0.3 and score ≥ 4, and ≥ 0.5 / 8 counts as a strong match) + this search + earlier related stored results (deduplicated by URL, at most `search_context_results` = 4 results, 1200 characters for the whole search block), through the existing intent restatement, reply rules, self-identity filters and judge (the Perplexity Decisions API since bak59, the Gemma judge only when the API is unusable).
4. A rejected answer goes to the research queue (for questions/requests), otherwise FORWARD.
5. (bak55) The search evidence in step 3 is, where available, the page-text passages of the stored pages (MarkItDown conversion) instead of the Search API excerpts. Pages are converted in the background and answers never wait for it ([details](knowledge-and-research.en.md#page-text-via-microsoft-markitdown-bak55)).

What happens to the hard rules that used to always forward:

| Rule | bak54 |
|---|---|
| money, leaks/security, career, corrections, long messages, code, repo requests, link/file mentions, numbers/fresh info, requests | FrogNano-4B-2609 decides WORK/RESEARCH; RESEARCH -> local-first answer, WORK -> FORWARD |
| mention only | unchanged (conversation-context path) |
| image/attachment | unchanged FORWARD (no local image reading) |
| questions about the bot itself (identity, internals, routines/webhooks, questions addressing the bot in the second person) | unchanged (identity guard + playful reply, or FORWARD); never searched |
| link + question | unchanged bak52 link research first |

### Answer quality, note selection and speed (bak56)
- **Top 3 pages first:** after the Perplexity search, the top 3 result pages are fetched and converted with MarkItDown before Gemma 4 12B IT answers (`page_markdown_prefetch_top_n` 3, `page_markdown_prefetch_deadline_s` 9 s). Already converted pages are used at once; the rest are fetched in a separate process, in parallel per host (4 s between requests to the same host; internal-address refusal, size and hourly limits unchanged). A page not ready by the deadline falls back to its API excerpt. Measured: 3 new pages (2 on the same host) in 5.5 s.
- **Wrong note picks:** a distinctive name in the question (capitalized, CamelCase, letters + digits, or a 4+ letter latin word found in at most 15% of the notes, e.g. WelsonJS) must appear in the chosen note, otherwise the note is dropped. A note that names it in its title, filename or INDEX line scores 1.5x, in its filename another 1.3x, and the note that talks about the name most wins ties. Phrases such as "최신 소식", "확인해 봐", "근황", "뉴스" carry no topic and are removed from the note query. If a note disappears or shrinks sharply while a research job rewrites it, its previous version is used for up to 15 minutes. The judge FAILs an answer that leans on a note about a different subject.
- **Speed:** answer max tokens 330 -> 220 (`note_answer_max_tokens`), conversation context 8 lines x 160 chars -> 6 x 140. The Gemma 4 12B IT server uses all 8 cores for prompt processing (`-tb 8`, 25 -> 47 tokens/s). The FrogNano-4B-2609 server's prompt cache grew from 256 MB to 640 MB so the work-type prompt is not re-evaluated (9.4 s -> 2.3-3.6 s). The background page worker pauses while an answer is generated (`page_markdown_pause_while_answering`). Letting the judge continue the answer conversation so that llama.cpp reuses its prompt cache (`judge_reuse_prefix`, judge 41 s -> 15 s) is now used only when the Gemma fallback judge runs.
- **The judge is the Perplexity Decisions API (bak59):** the judge for note and search answers is now the Perplexity Decisions API (model `pplx-decider-v1.3`). Ten criteria (factual error, contradicts the note, invented numbers or names, claims of having verified, past date in present tense, not concrete enough, first sentence does not match the intent, irrelevant to the situation, names the bot's model or provider, leans on a note about a different subject) are sent as separate yes/no questions; if any problem probability is 0.5 or higher the result is FAIL (`judge_decisions_fail_threshold`). Only the note excerpt, the intent, the question, the answer and today's date (plus the reply note for a Discord reply) are sent. A call usually takes 0.2–0.3 s; the previous Gemma 4 12B IT judge took about 15 s. Gemma's answer lock is released during the call. **Only when the API is unusable** (no key, 3.5 s timeout, network error, HTTP error, malformed response) the old Gemma 4 12B IT judge (with prompt reuse) runs, and for 60 s after a failure Gemma is used directly. A FAIL from the API is final. `judge_mode` in the log is `decisions` or `gemma-fallback:<reason>`.
- **Where the time goes (measured on one 71 s answer before bak59):** answer writing by Gemma 4 12B IT about 40 s (909 prompt tokens read in 23 s, 68 tokens written in 16 s, about 710 more prompt tokens came from the prompt cache), judge about 15 s (now about 0.3 s), FrogNano-4B-2609 classification 6.6 s, search and page prefetch about 10 s. Writing the answer, at about 4 tokens/s on the CPU, is now the largest cost.

### Stage 4 — Hard rules + FrogNano-4B-2609 classification
- If a hard rule matches (links, code, numbers/amounts, leaks, repos, careers, the bot's internal structure, corrections/rebuttals, etc.), the label is HARD. A question or request with a link is handled first by "link research first" just above and does not get this far (the link rule applies only when that path is off or not used).
- Otherwise FrogNano-4B-2609 labels the message as **SOCIAL / TECH / HARD** (TECH requires a second YES confirmation). If unclear: FORWARD.
- If the message is SOCIAL and addressed to the bot: simple greetings and thanks get a local reply, and jokes or light small talk get a one-line response from Gemma 4 12B IT (if it passes the guard against mentioning models or providers). On failure: FORWARD. Both go through a Gemma 4 12B IT PASS/FAIL review (separate from the note-answer judge) and the rule checks. The per-channel hourly cap on local answers is `local_rate_per_hour` (8), or `local_first_rate_per_hour` (30) when local first is on.

### Stage 5 — FrogNano-4B-2609 work type (WORK / RESEARCH)
**WORK** is a request that needs tools or actions (code, file, repo, PR or issue work; running/building/deploying/testing; a specific file, image, link or log; the bot's computer; multi-step tasks). **RESEARCH** is a question that can be answered in words (explanations, summaries, comparisons, recommendations, how-to, technical Q&A, news, latest versions, prices).
- First, **strong rules** catch definite WORK (no model call): PR/issue requests, anything about the bot's computer, explicit review or code-check requests, and "repo object + action verb". Strong rules can only add WORK.
- For everything else, one FrogNano-4B-2609 call returns `WORK` or `RESEARCH`, and for RESEARCH also writes 0–3 search queries (`frognano_search_queries`; a grammar fixes the format and for WORK it stops after the label; without that setting it outputs only the label). It takes about 1–4 seconds. On error, timeout, busy (`work_type_lock_s`, 6 s wait) or unexpected output, it falls back to the old rule-based result.
- **WORK** → FORWARD, without a note answer or the queue.
- **RESEARCH + real-time question** (latest version, news, etc.): skips the possibly stale notes and goes straight to the research queue to get fresh facts.
- If the config has `work_type_model: false`, it immediately reverts to the rule-only behavior.

### Stage 6 — Local-first / note answer (Gemma 4 12B IT)
- A RESEARCH message first takes the local-first path (`local_first.answer`, bak54): the best note (coverage ≥ 0.3, score ≥ 4) + Perplexity Search API results + page passages are the evidence for `kb_answer.try_answer`. For a message that does not use local first, `kb.py` searches the notes, and only a strongly matching note (coverage ≥ 0.5, score ≥ 8, no similar runner-up) lets `kb_answer.py` write an answer with Gemma 4 12B IT. Generation is limited to 220 tokens with a request timeout of `notes_timeout_s` (110 s), and it waits at most `answer_lock_wait_s` (45 s; 5 s for interjections) for Gemma 4 12B IT.
- **Intent check:** the prompt first rewrites, in one sentence and using the conversation context, "what the asker is actually asking", and then writes a 1–2 sentence answer. If the intent is unclear: FORWARD. The intent sentence is not posted; it is only logged.
- **Judge (bak59):** the **Perplexity Decisions API** reviews with PASS/FAIL whether the answer directly addresses the intent, agrees with the notes and the facts, and contains no invented numbers, dates or claims of having verified something (see "The judge is the Perplexity Decisions API" above). Only when the API is unusable does Gemma 4 12B IT judge with the same criteria. On FAIL: the local-first path goes to the research queue check, anything else is FORWARD.
- Every answer must also pass rule checks (Korean language, length, no links, questions or hedging, etc.) and the output guard ([safety](safety.en.md)).
- Knowledge list requests ("아는 주제 나열해줘", "list the topics you know") build a short categorized list from `INDEX.md` without generation. The review of this list answer is done by Gemma 4 12B IT.

### Stage 7 — Research queue
If there is no note (no note), the match is weak (weak match), the top two are ambiguous (ambiguous top-2), or the model returns SKIP, the decision is QUEUE **when the message is a technical question, is not a work request, and the queue has room**. Otherwise FORWARD. For details, see [knowledge-and-research](knowledge-and-research.en.md).

### Code requests go to the frontier side first (bak66)
Owner request: "a request that asks for code should not go through the local path; answer straight from the frontier side (supplementary or routine), and use the local path only when the frontier side cannot be used."
- **Scope:** only messages the bot answers anyway: direct calls (mention, name call) and follow-ups to a bot answer (`bot-followup`), and only those the old path could have answered locally (work-request rules, hard rules such as links, images, money and leaks, and questions about the bot itself behave as before). Interjections and messages that would be skipped are untouched.
- **Detection (rules only, no model call, `code_request.py`):** regexes over Korean and English request phrasing: (1) "code / source code / snippet + show / write / please", (2) an algorithm or programming term + example / implementation / code + show / tell / do ("백트래킹 알고리즘 예시 보여줘", "다익스트라 구현 알려줘"), (3) a programming language + write / implement ("파이썬으로 피보나치 짜줘"), (4) function / algorithm / script / regex / query + write / make, (5) English imperatives ("show me example code…", "write a … function"). Messages that are not requests, such as "재귀가 뭐야?", "퀵소트 개념 설명해줘", "코드 리뷰 문화 어떻게 생각해?" or "코드 잘 짜네", do not match.
- **Where it hooks in:** in `gate.decide()`, right after the FrogNano-4B-2609 SOCIAL/TECH/HARD classification and before the work-type (WORK/RESEARCH), notes and local-first stages. On a match all of those are skipped and the decision is FORWARD (gate log field `code_request`: the matched phrase, the frontier route, whether a local fallback is armed).
- **Is the frontier side usable? (decided up front, no model or network call):** it is when at least one pool model is neither in cooldown nor over its limit (85%); a merely busy model counts because the dispatcher waits for it. Otherwise the gate checks that the routine hand-off is possible (the webhook is configured and the last hand-off did not fail in the last 5 minutes). If neither works, the old local path (notes + search -> Gemma 4 12B IT + judge) answers from the start; if it cannot answer either, the message is forwarded as before.
- **Failure after forwarding (decided afterwards):** after FORWARD the order is (1) the supplementary frontier model pool (a busy pool is waited for 60 s on a direct call; a limit or auth error retries on another model) -> (2) the answer routine webhook -> (3) the local path. If (2) fails (an error or a non-2xx status) and the bot has not posted in that channel, the request is appended to `frontier/local-fallback-queue.jsonl`; the relay's `local_fallback_loop` takes it every 5 seconds and runs the local path once (it never goes to the fallback twice and never forwards again). If the local path has no answer either, only a log line is written, and the `usage_notice.py` notice goes out after 15 minutes. Entries older than 30 minutes are dropped.
- **Research still happens:** a code request is also a watched-channel message, so `research_gate.collect` adds it to the research buffer regardless of the answer path, and research wake decisions and research jobs run separately. Forwarding straight to the frontier side does not skip research.
- **No double replies:** between the pool and the routine the existing "did the bot post yet" check (`posted_since`) applies; the local fallback checks that the bot has not posted after the original message and then relies on the duplicate guard of `reply.py`.
- **Limit:** a routine that accepts the request but stays silent (for example because its usage is exhausted) can only be noticed when the webhook rejects the call (an HTTP error). A silent accept does not move the request to the local path.
- **Settings (`gate_config.json`, no restart needed):** `code_request_frontier` (true; off = old behavior), `code_request_local_fallback` (true; local fallback after a failure past the hand-off), `code_request_fallback_max_age_s` (1800), `routine_down_s` (300; how long the routine counts as unusable after a failed hand-off).
- **Tests:** `tmp/code_req_test66.py` (8 detector samples, 3 availability cases, routing, fallback queue, all with stubs: no model, Discord or webhook calls); `tmp/pool_test63.py` and `tmp/pool_test65.py` (8 each) still pass.

## 3. Decisions

| Decision | Meaning |
|---|---|
| **LOCAL** | relay posts the answer produced by gate right away with `reply.py --direct` |
| **QUEUE** | Put in the queue and start the research job (bak62, no webhook). Since bak67 an acknowledgement reply is posted to the original question (random pick from 14 variants, not for duplicates or interjections (bak68)). Turned on or off with `research_queue_post_ack`. After research, a local model answers |
| **FORWARD** | Handled first by the supplementary frontier model pool (`forward_backend` `pool`); if the pool cannot take it, the answer routine is woken via webhook (bak63). For a while since 2026-12-12 21:11 KST the answer routine's usage was exhausted and the webhook rejected with HTTP 400. The payload contains the conversation context, attachment paths and the note `brief` |
| **SKIP** | Do nothing |

Gate errors, model errors and model server downtime all result in **FORWARD**. This ensures a local model never posts a wrong answer in the agent's place.

## 4. Multiple servers

- The bot is in the **main community server** and in **additional servers**. The config `allowed_guilds` is `"all"` (or a list of allowed servers), and `watch_guild` points to the main server. DMs are accepted only after a membership check (section 5).
- **All allowed servers:** only direct mentions and replies to bot messages are handled (gate, note answers, queue, reply-target context and local replies all work the same way).
- **Main server only:** passive observation (batching/flush), quiet/no-response interjections, name calls, fast-path signals, research signal collection, and repo modification requests (PRs).
- When the answer routine is woken from an additional server, it makes **one direct reply** only, and it doesn't accept repo modification PR requests.
- Payloads and gate logs carry the actual server identifier and name, so the routine knows which server it is.
- Changing `allowed_guilds` to a list containing only the main server restores the old single-server behavior.

## 5. 1:1 DMs (bak60)

- DM events arrive through the `dm_messages` intent (not a privileged intent). relay checks by REST that the sender is **a current member of the main server** (`dm_allowed_guild`, default `watch`); the result is cached for `dm_member_cache_s` (non-members at most 60 s). A non-member, or a failed check, is **ignored silently** and only written to `relay.log`.
- An allowed DM is handled **like a direct mention**: it is always answered once, without any @mention, and passes the same gate pipeline (rules -> identity guard -> FrogNano-4B-2609 -> note answer / local first / research queue -> routine). The context is the 8 earlier messages of the DM conversation. DMs are not part of passive observation, the research buffer or interjections.
- **Reply path:** LOCAL is posted by relay itself with `reply.py --direct` to the DM channel id. FORWARD goes to the supplementary frontier model pool (or the routine if the pool cannot take it) (`dm: true`, `source: "dm"`, `channel_type: "dm"`, `guild_id: null`, `channel_id` = the DM channel, `dm_user`, and the way to reply in `direct_reason`), and that side answers in the DM with the same `reply.py --direct`. A channel webhook cannot post in a DM, so none is used.
- **Limits:** per user 6 per 10 minutes (`dm_rate_per_user_per_10min`) and 20 per hour (`dm_rate_per_user_per_hour`), 60 per hour overall (`dm_rate_global_per_hour`). Over the limit, DMs are dropped silently.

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
- **Rollback:** `"forward_backend": "routine"` (no restart needed), or restore the `.bak63` files and restart the relay.
