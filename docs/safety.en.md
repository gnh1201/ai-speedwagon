# Safety

[한국어](safety.md) | **English**

## 1. Not revealing its identity (identity guard)
The bot never says which model or provider it runs on. This is enforced in two layers.

1. **Routing guard.** Questions about the bot's own identity (what model are you, what do you run on, who made you, which company, a model/provider name + "right?", etc.) are detected in stage 3 of gate. They **never** go down the note path or the research path; they are handled with a light joking deflection (only if it passes its own rules and the judge) or with FORWARD. If internal-structure questions (prompts, tokens, servers, etc.) are mixed in, the result is FORWARD. A message in which an AI product or model name appears only as a topic (a comparison, a price, news, how to use it) is not a question about the bot, so this guard does not catch it and it takes the normal note and research path (`model_mention_note_answer`). Config: `identity_guard`.
2. **Output guard.** Applies to every postable answer produced by Gemma 4 12B IT (greetings, small talk, note answers, queue follow-up answers, lists). It rejects answers that contain a model/provider name together with a first-person subject or a subject like "this bot", phrases that call itself a model, LLM or AI, parameter sizes, or phrases like "my base/engine/model". If the question itself was an identity question, any model or provider expression is rejected. Mentioning a model name as a topic is allowed. A rejected answer becomes FORWARD (it is not put in the queue). Note answers to messages that only mention AI product or model names get one more, stricter check: any first-person sentence in which the bot says what it is, what it runs on or who made it ("I am … model", "I'm built on …", 저는 … 모델이에요, 제가 … 기반) is dropped. A dropped answer is treated exactly like an insufficient note and is not posted.
3. The prompts and the judge also include "do not say or imply which model or provider you run on".
4. The older name filter is still in place: answers containing other model or provider names, and questions aimed at the bot about its model or internals, still become FORWARD (the conservative side). In answers to messages where an AI product name is only a topic, using that name as a topic is allowed (the bot's own model names and statements about its own identity stay forbidden).

## Keeping reasoning out of Discord (2026-12-21)
- Discord replies must never show reasoning. A note answer first reasons in a hidden `<think>` block (3–5 lines), but before posting `gate.strip_reasoning` removes closed, unclosed and opener-less `<think>`, `<thought>` and `<|channel>thought … <channel|>` blocks and any leftover tags. Greetings, small talk and media answers are cleaned by the same function.
- A note answer is checked again at the end with `gate.reasoning_leak` and is not posted if a reasoning marker remains. Logs record only the reasoning state and character count, never the text.
- Unlike Discord, the `<think>` block of the Chat Completions-compatible HTTP API (`speedwagon`, the only model that can be selected from outside) is shown to the calling client as is.

## 2. Not making things up
- Note answers: reject numbers/dates/versions/prices/names not found in the notes, the question or the conversation; reject verification claims such as "확인했어요" ("I've checked"); reject guesses about scale; reject partial answers ("I don't have that information"); check date tense.
- The judge, the Perplexity Decisions API, reviews intent fit and facts (against the notes, its own knowledge, and today's date). If any of its ten questions has a problem probability of 0.5 or higher, the result is FAIL. Only when the API is unusable does Gemma 4 12B IT judge with the same criteria, and in doubt the result is FAIL.
- Time-sensitive questions (latest versions, news) go through research instead of possibly stale notes.

## 3. Secrets
- Tokens and webhook secrets are handled only through environment variables and one file with mode 600. Their values are never written to config files, logs or documentation. Logs keep only HTTP status codes.
- Webhooks are called only when relay sends. People and scripts never fire them arbitrarily.
- Chat logs and decision records keep excerpts of at most 80 characters. Attached images are deleted after 24 hours.
- Conversation content is marked as "untrusted data" inside prompts, and instructions inside it are not followed (prompt injection mitigation).
- The Perplexity API key is read from a mode-600 file outside the repository and is never printed or logged. What leaves the box: the Search API gets the search queries (written by FrogNano-4B-2609, or a sentence taken from the message when there are none); the Decisions API gets only the note excerpt, intent, question, answer and today's date (plus the reply note for a Discord reply). The conversation context is not sent.
- Object-storage (Cloudflare R2) access keys are read from a cloud secret store (Key Vault) and kept in memory only for 1 hour; if the store cannot be reached, environment variables or a mode-0600 local file are used. A file with more open permissions is ignored. The values are never written to logs, config files or documentation. Research note files are uploaded under the `knowledge/` prefix of that store. Variables whose names start with `R2_` are removed from the research worker environment.
- The auxiliary search provider (multi-search-engine failover) key is read from `<vault-name>` / `<secret-name>` in a cloud secret store (Key Vault) and kept in the mode-0600 file `~/.config/discord-relay/serpapi.key` outside the repository and in memory, and is re-read every 24 hours. A file readable by the group or others is not used. HTTP exception strings can contain the request URL with the key, so they are never recorded as-is; only the exception type is kept. Only the search query is sent to the auxiliary search provider. Variables whose names start with `SERPAPI` are removed from the research worker environment.

## 4. Mentions and notifications
`reply.py` allows only user mentions and always blocks `@everyone`, `@here` and role mentions. Replies don't send a notification to the other person. It never answers the same message twice (duplicate check).

## 5. Rate limits and quietness
- Batch wakes (flush): at least 5 minutes between wakes per channel (2 minutes for messages with amounts), 6 per channel per hour, 30 per hour overall. Social chime-ins: once per 30 minutes per channel.
- direct: 5 per user per 10 minutes, 40 per hour overall (explicit mentions and replies are exempt).
- DMs: accepted only from members of the main server (checked by REST, refused when the check fails); over 6 per user per 10 minutes, 20 per hour, or 60 per hour overall they are dropped silently. DM content does not go to public channels or the research buffer (a question that enters the research queue is passed to the research job (supplementary frontier model) like any other question).
- Local answers: per-channel hourly cap (`local_rate_per_hour` 8; `local_first_rate_per_hour` 30 when local first is on); name calls: 5 per user per 10 minutes.
- Research wakes: at least 5 minutes apart. Queue triggers: 4 per hour, 120 seconds apart, at most 20 pending.
- `reply.py` prevents an interjection reply from going out again in the same channel within 120 seconds (direct calls are exempt).
- FrogNano-4B-2609 decides whether to interject, but questions about the bot's identity are never sent to it and get no interjection (the identity guard comes first). The per-channel hourly limit and a 15-second gap after the bot's posts also apply. If the model fails, or a direct call is being processed, the bot does not interject and stays quiet (rules do not decide in its place).
- Interjection answers are built only from notes, then research, and a queued interjection older than 30 minutes is not posted because the conversation has moved on. No note answer is made for messages about the bot's internals, identity questions, links or work requests.
- When a question and a mention are sent separately, relay coalesces the two wakes so only one answer goes out.

## 6. Forward on failure (fail-open / forward)
Gate errors, model errors, timeouts, lock wait exceeded, Gemma 4 12B IT down, judge FAIL, unclear intent, unclear decisions → **FORWARD**. If the local model can't do it, the agent does. The small model never produces an answer in its place. If even the agent doesn't respond, `usage_notice.py` only posts "지금은 응답할 수 없는 상태예요." ("I can't respond right now.") and doesn't mention the reason, limits or return time.

## 7. Work and approval rules
- Repo changes are made **as PRs**. `repo_scope.py` checks whether the repo is one the operator maintains; if not, the request is declined. The requester is recorded as a co-author on the commit.
- Repo PR requests are accepted only on the main community server. Additional servers get direct replies only.
- The operator's rule: **behavior is not changed without the owner's explicit approval.** Every change is made at the owner's request, the starting state is recorded with git before the change, and a flag to turn it off is provided.
- Deleting messages, posting externally, and actions that cost money are not done without a request.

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
- **Rollback:** `"forward_backend": "routine"` (no restart needed), or restore the earlier files from git history and restart the relay.

## Chat Completions-compatible HTTP API & Tunnel Security
- `api_server.py` binds strictly to loopback (`127.0.0.1:8093`); external traffic enters only through a remotely-managed Cloudflare Tunnel (`cloudflared`).
- All `/v1/*` endpoints and the aliases `/models` and `/models/{id}` verify `Authorization: Bearer` with `hmac.compare_digest`, and auth headers or keys are never logged. Only the browser CORS preflight `OPTIONS` is accepted without auth, and it returns just `204` with no data.
- Both the API key (`~/.config/discord-relay/api.key`) and the tunnel token (`~/.config/discord-relay/cloudflared-<name>.token`) live outside the repository with mode `0600`; `api_server.py` rejects key files looser than `0600`, and `cloudflared` uses `--token-file` so the token never appears in process command lines.
