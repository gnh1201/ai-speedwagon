# Knowledge and research / 지식과 리서치

**한국어** | [English](knowledge-and-research.en.md)

## 지식 노트 / Notes

`knowledge/` 폴더에 리서치 작업(보조 프론티어 모델)이 쌓는 주제별 마크다운 노트가 있어요(현재 100개 안팎).
- **`INDEX.md`** — 한 줄에 한 주제: `- [주제](파일.md) — 핵심 한 줄 (마지막 갱신 시각)`. 검색과 지식 목록 답변의 기반이에요.
- **`research-log.md`** — 리서치 작업이 무엇을 조사·수정했는지, 답변 루틴이 어떤 노트를 읽었는지 남기는 로그.
- **`state.json`** — 신호 기반 리서치 작업이 채널별로 어디까지 읽었는지 기억하는 커서.
- 노트는 출처와 검증 상태를 적고, 봇의 이전 답이 맞았는지/틀렸는지도 기록해요(오류 발견 시 정정).
- 이 저장소에는 노트 내용을 싣지 않아요.
- 로컬 `knowledge/`는 BM25 검색용 빠른 디스크 캐시예요. 같은 노트는 아래 객체 저장소와 맞춰요.

## 객체 저장소 동기화 (`r2_notes.py`)
2026-12-20부터 연구 노트를 S3 호환 객체 저장소(Cloudflare R2)의 `knowledge/` 접두사와 맞춰요. 추가 패키지 없이 표준 라이브러리와 `requests`로 AWS SigV4를 서명해요(`region="auto"`, `service="s3"`). 검색은 계속 로컬 폴더만 읽어요.

- **자격 증명.** 접근 키 ID와 비밀 접근 키는 클라우드 비밀 저장소(Key Vault)에서 로그인된 CLI로 읽고, 메모리에만 1시간 캐시해요. 저장소에 닿지 않으면 5분 동안 다시 시도하지 않고, 환경 변수(`R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`)나 권한이 0600인 `.r2_credentials.json`을 써요. 권한이 더 열린 파일은 무시해요. 비밀값은 디스크·로그·문서에 쓰지 않아요. 계정·버킷·저장소 이름은 문서에 `<account-id>`, `<bucket>`, `<vault-name>`처럼만 적어요.
- **받기(`pull`).** 로컬에 없는 노트, 또는 내용(MD5 ETag, 약한 `W/"..."` 포함)이 다르고 원격 `LastModified`가 로컬 수정 시각보다 1초 넘게 새로운 노트를 받아요. 로컬이 더 새면 그대로 둬요.
- **올리기(`push`).** 원격에 없거나 MD5가 다른 로컬 노트를 올려요.
- **맞추기(`sync`).** 받기를 한 뒤 올리기를 해요. 한쪽에서 지운 파일은 다른 쪽에서 지우지 않아요.
- **안전.** 받은 파일은 임시 파일에 쓴 뒤 `os.replace`로 바꾸고, `os.utime`으로 원격 시각을 맞춰요. 기본 `knowledge/` 동기화는 `.r2-sync.lock` 권고 잠금을 써요. 점 파일, 임시 파일, 경로 탈출, `.md`가 아닌 파일, 이름에 `.bak`이 있거나 `.tmp`로 끝나는 파일은 건너뛰어요. 저장소에 닿지 않거나 자격 증명이 없어도 검색과 리서치는 멈추지 않아요(fail-open).
- **언제.** relay는 기동 때 게이트웨이 준비를 기다리지 않고 백그라운드로 `pull()`해요. 리서치 작업은 워커를 띄우기 전에 `pull()`, 워커가 끝난 뒤 `push()`하고(보조 프론티어 모델이 하나도 실행되지 않았으면 올리기는 건너뜀) `runs.jsonl`에 `r2_pulled` / `r2_pushed`를 남겨요. 워커 환경에서는 `R2_`로 시작하는 변수를 빼요.
- **명령.** `python3 r2_notes.py status|pull|push|sync|bootstrap`. `bootstrap`은 `knowledge/`가 비어 있을 때만 R2에서 노트를 받아요. `status`는 비밀값 없이 켜짐 여부, 로컬·원격 개수, 자격 증명 출처를 보여 줘요.
- **설정.** `r2_notes_enabled`(기본 true, false면 끔), `r2_account_id`, `r2_bucket`, `r2_prefix`(기본 `knowledge/`), `r2_kv_vault`, `r2_kv_access_key_secret`, `r2_kv_secret_key_secret`, `r2_timeout_s`(기본 20초).
- **캐시·즉시 복원·쓰기 반영 (2026-12-21).** `kb.py`는 노트 색인을 `(디렉터리, 파일명, mtime_ns, 크기)` 지문으로 캐시해서 같은 초 안의 수정도 바로 다시 읽어요. `knowledge/`가 없거나 `.md` 노트가 하나도 없으면 `r2_notes.bootstrap_if_empty()`가 R2 `knowledge/`에서 노트를 받아요(`start.sh`, `api_server.py` 기동, `kb._load()`; 단일 실행 락과 실패 뒤 60초 쿨다운). 리서치 대기열 항목이 노트를 남기거나 응답 불가 안내 기록이 노트를 쓰면 `r2_notes.schedule_push()`가 몇 초 뒤 바뀐 노트를 백그라운드로 올려요(여러 번 불러도 한 번으로 합침, fail-open). relay는 900초마다 `r2_notes.sync()`로 노트를 맞춰요.
- **테스트.** `venv/bin/python test_r2_notes.py`(8개).

## 검색 (`kb.py`)
모델 없이 동작하는 검색이에요(차가운 질의 약 40 ms).
- 한글 바이그램 + 영문 단어 토큰, **BM25**(k1 1.4, b 0.6)에 필드 가중치(파일명·제목 4, INDEX 줄·헤딩 2, 본문 1). 노트가 바뀌면 색인을 다시 읽어요.
- 신뢰도는 idf 가중 **질의 커버리지**와 점수로 판단해요. 직접 호출 경로의 노트 답변은 커버리지 0.5 이상, 점수 8 이상이어야 해요. 리서치 후속 답변과 로컬 우선 답변의 노트 부분은 0.3 이상, 4 이상이면 받아요(0.5 / 8 이상은 "강한" 일치로 보고, 최신 정보 질문이 아니면 로컬 우선 답변이 검색 API 호출을 건너뛰어요). 2등 노트가 1등 점수의 85%를 넘고 커버리지도 같거나 높으면 "ambiguous top-2", 기준에 못 미치면 "weak match"예요.
- "그간 조사한 거 말해봐" 같은 요청 문구와 "최신 소식", "확인해 봐", "근황", "뉴스" 같은 일반어는 주제가 아니라서 검색어에서 빼요. 약어 별칭(예: ECC ↔ 타원곡선)이 있고, 제목·파일명·INDEX 줄에 이름이 나온 짧은 약어는 가산점(×1.35)을 받아요.
- `retrieve_file`은 특정 노트 하나로 검색 범위를 제한해요(후속 답변에 사용).
- **고유 이름 규칙.** 질문에 나온 이름(대문자로 시작, CamelCase, 전부 대문자, CVE-…처럼 글자+숫자, 또는 흔한 영어 단어가 아니고 노트의 15% 이하에 나오는 4글자 이상 영문 단어, 예: WelsonJS)은 고른 노트에 나와야 하고, 아니면 그 노트는 버려요. 제목·파일명·INDEX 줄에 이름이 있는 노트는 점수 ×1.5, 파일명에 있으면 다시 ×1.3, 이름을 가장 많이 다루는 노트가 동점에서 이겨요. 한글로만 쓴 이름은 이 규칙이 보지 못해요.
- **재작성 보호.** 리서치 작업이 노트를 다시 쓰는 중에 노트가 사라지거나 이전 길이의 30% 아래로 줄면, 이전에 읽은 내용을 최대 15분 동안 써요.
- **발췌.** 제목, "마지막 갱신", "관련:" 줄과 "열린 질문"·"봇 답변 정확도" 섹션은 빼요. 나머지 줄은 질문과 겹치는 단어로 점수를 매기고(사실 섹션 ×1.15, 긴 줄은 약간 감점) 최대 8줄·1000자(`note_answer_excerpt_chars`)를 원래 순서대로 이어 붙여요. 로컬 우선 답변은 가장 맞는 노트에서 900자(`local_first_note_chars`)를 써요.

## 웨이크 브리프 / Wake brief
gate가 FORWARD하는 직접 호출·이름 호출·후속 발언 웨이크에 relay가 `brief`를 붙여요: 맞는 노트 최대 3개의 발췌(총 약 1500자). 답변 루틴은 이 발췌를 출발점으로 쓰되, 시간에 민감한 내용은 다시 확인해요. 모델 호출 없이 검색만 하고(약 2 ms), 오류 시엔 브리프 없이 전달해요.

## 노트 기반 로컬 답변 (`kb_answer.py`)
[message-flow](message-flow.md)의 6단계예요. 요점:
- 대화 맥락(앞 6개 `note_answer_context_msgs`, 같은 질문자의 뒤 최대 5개, 한 줄 140자)을 익명화(질문자/봇/참여자A…)하고 링크·멘션을 가려서 "신뢰할 수 없는 데이터"로 프롬프트에 넣어요.
- 의도 한 문장 → 답 1–2문장. 첫 문장이 의도에 직접 답해야 해요(예/아니오 먼저).
- 노트에 없는 숫자·날짜·버전·이름은 거부하고, "확인했어요"류 검증 주장과 미래형 과거 날짜도 거부해요. 널리 알려진 안정적인 배경지식 보강은 허용해요.
- 답변에서 "노트/메모에 따르면" 같은 표현은 쓰지 않아요.
- **근거 크기.** 노트 발췌는 최대 8줄·1000자예요. 로컬 우선 답변은 노트 900자 + 검색 블록 최대 1200자(합쳐 약 2100자)를 근거로 쓰고, 답변은 220토큰(`note_answer_max_tokens`)까지예요.
- **판정.** 규칙 검사 뒤의 PASS/FAIL 판정은 Perplexity Decisions API(`pplx-decider-v1.3`)가 맡아요. 같은 근거에 대한 예/아니오 질문 10개 중 하나라도 문제 확률이 0.5 이상이면 FAIL이고, API가 낸 FAIL은 최종이에요. API를 쓸 수 없을 때만 Gemma 4 12B IT 판정으로 돌아가요([message-flow](message-flow.md)).
- **CoT 없이 답하고 FrogNano-4B-2609 의도 분석이 대신함(2026-12-21).** Discord 노트 답변(로컬 우선 답변, 리서치 뒤 후속 답변, Gemma가 바쁠 때 FrogNano가 먼저 답한 뒤의 Gemma 후속 답변 포함)은 더 이상 숨김 `<think>` 블록으로 먼저 추론하지 않아요. 2026-12-21에 넣었던 숨김 추론은 시스템 프롬프트에 추론 지시를 덧붙이고 메시지 끝에 `assistant` 프리필 `"<think>\n"`을 붙여 3–5줄 `<think>` 블록을 쓰게 하고 생성 한도를 `note_answer_cot_max_tokens`(480) 이상으로 늘렸어요. 지금은 이 지시, 프리필, 추가 생성 한도를 모두 빼고, Gemma 4 12B IT를 `chat_template_kwargs: {"enable_thinking": false}`와 기존 생성 한도(`note_answer_max_tokens` 220)로 불러 바로 답하게 해요. 질문자가 실제로 알고 싶은 것을 파악하는 역할은 답을 쓰기 전에 FrogNano-4B-2609(`:8091`)가 만든 요청 의도 분석이 맡고, 이 분석은 이전처럼 `[질문]` 앞의 `[요청 의도 분석 (참고용)]` 블록으로 전달돼요. 판정 단계의 프롬프트 앞부분 캐시 재사용은 그대로예요. 모델이 드물게 추론 블록을 내보내면 `gate.strip_reasoning`이 지우고, 추론 표시가 남으면 게시하지 않아요. `discord_note_answer_cot`와 `note_answer_cot_max_tokens` 설정 키는 호환을 위해 남겨 두지만 쓰이지 않고, `discord_note_answer_cot`의 기본값은 false예요. 공개 API `speedwagon`의 CoT 방식은 바뀌지 않았어요.
- **추론 제거와 누출 차단(2026-12-21).** 생성된 글은 `gate.strip_reasoning`으로 정리해요. 닫힌 `<think>`·`<thought>`·`<|channel>thought … <channel|>` 블록, 프리필 때문에 여는 태그가 없이 `</think>`로 끝나는 앞부분, 닫히지 않은 블록(그 블록과 뒤의 내용), 남은 태그를 모두 지워요. 인사(`gate.generate_reply`), 잡담(`gate.generate_banter`), 미디어 답변(`media_local.py`)도 같은 함수로 정리해요. 노트 답변은 게시 직전에 `gate.reasoning_leak`으로 한 번 더 확인해, 추론 표시가 하나라도 남아 있으면 올리지 않아요(사유 `rules: reasoning marker in reply`, 노트가 부족한 경우처럼 다음 경로로 넘어감). `gate-log.jsonl`의 `notes`·`local_first`에는 원문 없이 `reasoning`(`none`·`closed`·`unclosed`·`stray-tag`·`missing`)과 `reasoning_chars`만 남겨요.
- **질문 주제 우선(2026-12-14).** 답변 지침이 질문의 주제와 의도를 먼저 따르게 해요. 근거 노트가 질문에서 묻는 제품·주제와 다르면 쓰지 않고, 질문의 핵심에 답할 신뢰할 근거가 없으면 SKIP해요(되돌리기: git 이력에서 `kb_answer.py` 복원).

## 리서치 대기열 생명주기 / Queue lifecycle

```mermaid
stateDiagram-v2
  [*] --> pending: QUEUE 결정
  pending --> triggered: 리서치 웨이크에 포함
  triggered --> answered: 완료 기록 + 노트로 후속 답변 게시
  triggered --> forwarded: 실패 · 타임아웃 · 검수 실패
  pending --> forwarded: 타임아웃
  triggered --> skipped_already_answered: 그 사이 봇이 이미 답함
  forwarded --> forward_failed: 재시도 소진
```

1. **적재.** QUEUE 결정이면 relay가 `research-queue.jsonl`에 항목을 추가해요(질문 텍스트, 채널·메시지 식별자, 상태 등). 질문에는 답장 대상 해석이 반영된 **유효 텍스트**가 들어가요. 2026-12-19부터는 FrogNano-4B-2609가 요약한 요청 의도(`intent_hint`)도 함께 저장하고, 5단계의 후속 답변에서 Gemma 4 12B IT가 참고해요([message-flow](message-flow.md)).
2. **중복 제거.** 같은 메시지는 같은 항목. 같은 정규화 텍스트나 토큰 자카드 유사도 ≥ 0.85인 열린 항목이 최근(기본 6시간) 있으면 `dup_of`로 연결돼서 따로 조사하지 않고, 대표 항목이 끝날 때 함께 끝나요.
3. **트리거.** `research_queue_loop`가 15초마다 대기열을 확인하고, 아직 트리거되지 않은 항목을 **한 번의 웨이크**로 리서치 작업에 보내요. 시간당 횟수(기본 4)와 최소 간격(기본 120초)이 있고, 실패한 시도도 횟수에 포함돼요. 일반 신호 기반 웨이크도 대기열 정보를 함께 실어 항목을 처리해요. 웨이크는 웹훅이 아니라 이 서버의 보조 프론티어 모델 작업(`run.py signal`)을 백그라운드로 바로 실행해요(`research_backend`: `local`). 2026-12-20부터 이 확인은 항목을 찾아 DBOS 워크플로(`research_trigger_queue`)에 넣기만 하고, 웨이크 전송과 상태 기록은 워크플로 단계가 해요([architecture](architecture.md)의 "영속 백그라운드 파이프라인" 절).
4. **리서치.** 리서치 작업이 조사해 노트를 쓰고 `research-done.jsonl`에 `{id, status: done|failed, note_path, done_at}` 한 줄을 추가해요(같은 id는 마지막 줄이 유효). 리서치 작업은 대기열 파일을 읽기만 해요. 워커를 띄우기 전에 객체 저장소에서 노트를 받고, 워커가 끝난 뒤 바뀐 노트를 올려요(위 "객체 저장소 동기화").
5. **후속 답변.** relay가 완료를 감지하면 그 **노트 하나**로 검색 범위를 제한해 Gemma 4 12B IT로 답을 쓰고(같은 규칙·의도·judge, 저장된 요청 의도 참고 포함), **원래 질문에 답장**으로 올려요. 맥락은 그 시점의 최신 대화를 다시 가져와서 써요. 2026-12-20부터 후속 답변은 DBOS 워크플로(`research_followup_queue`)로 실행돼요. 비용이 큰 Gemma 4 12B IT 답변 생성은 단계로 저장되어 relay가 재시작돼도 다시 만들지 않고, 게시는 `dbos_delivered.sqlite`에 기록해 두 번 올라가지 않게 막아요.
6. **실패 처리.** 리서치 실패, 노트 없음, judge FAIL, 게시 실패, 2시간 타임아웃이면 FORWARD해요(최대 3회 재시도). 2026-12-20부터 이 전달도 DBOS 워크플로로 실행되고, 재시도 사이 대기는 영속 대기라 재시작 뒤에도 이어지며, 전달 성공은 `dbos_delivered.sqlite`에 기록해 두 번 전달하지 않아요. FORWARD는 먼저 보조 프론티어 모델 풀이 맡고(`forward_backend` `pool`), 풀이 못 맡을 때만 답변 루틴 웹훅으로 넘겨요. 답변 루틴은 2026-12-12 21:11 KST부터 한동안 사용량 소진으로 웹훅이 HTTP 400으로 거부했어요. 그래서 풀이 못 맡고 루틴도 거부하면 이 넘기기도 실패하고, 재시도가 소진되면 `forward_failed`로 끝나요.
7. **이중 답변 방지.** 후속 답변 직전, 게시 직전(로컬 답변은 1분쯤 걸리므로), 모든 FORWARD 폴백 직전에 relay가 이후 채널 메시지를 읽어 **봇이 이미 그 질문에 답했는지** 확인해요(질문에 대한 답장, 질문의 답장에 대한 답장, 질문자를 멘션한 충분히 긴 비답장 메시지; 확인 답글은 제외). 답했으면 `skipped_already_answered`로 끝내요. 확인 자체가 실패하면 예전처럼 진행해요. 답장이 아닌 멘션만 있는 메시지가 앞 질문을 넘겨받아 대기열에 들어간 경우에는, 그 앞 질문에 봇이 단 답도 "이미 답함"으로 봐요.
8. **끼어들기 항목.** 봇을 부르지 않은 메시지에 끼어들기로 정해진 질문·기술 이야기도 같은 대기열에 들어와요(`kind`가 `interject`). 조사 후 답은 원 메시지에 대한 답장으로 올라가요. 만든 지 `interject_queue_max_age_s`(기본 1800초)를 넘긴 끼어들기 항목은 대화가 이미 지나갔다고 보고 조사 요청·답·넘기기 없이 `dropped`로 끝내요. 에이전트 시스템으로 넘길 때는 직접 호출이 아니라 끼어들기로 표시해요.
9. **링크 항목.** 링크가 있는 질문·요청은 노트 검색 없이 곧바로 대기열에 들어와요([링크 먼저 리서치](message-flow.md#링크-먼저-리서치)). 항목에 `link_research: true`와 `urls`가 붙고, 웨이크에도 링크 목록과 "링크된 페이지를 먼저 읽고 관련 노트를 만들거나 보강하라"는 안내가 실려요. 같은 글이어도 링크가 다르면 중복으로 묶지 않아요. 후속 답변은 다른 항목과 같아요(링크를 뺀 질문으로 그 노트에서 Gemma 4 12B IT가 답하고, 실패하면 FORWARD). 대기열 타임아웃(`research_queue_timeout_h`, 2시간)은 그대로예요.
10. **숫자·최신 정보 질문.** 하드 규칙 "숫자"나 "최신 정보·숫자·버전"에 걸린 질문·요청이 쓸 만한 노트가 없으면 대기열에 들어와요([숫자·최신 정보 질문도 먼저 리서치](message-flow.md#숫자최신-정보-질문도-먼저-리서치)). "…알고 싶어", "궁금" 같은 바람 표현도 질문·요청으로 봐요. 이후 처리는 다른 항목과 같아요.
11. **확인 답글.** 질문을 대기열에 넣을 때(`research_queue_post_ack` true) relay가 원래 질문에 답장으로 짧은 확인 답글을 먼저 달아요. 문구는 `research_queue_ack_texts`의 14개 중에서 무작위로 골라요. 예: "잠깐만요, 찾아보고 이어서 답할게요.", "냐옹, 제가 찾아보고 이어서 답할게요 😺", "한번 살펴보고 올게요. 확인되는 대로 답할게요.". 직접 호출·이름 호출·봇과의 후속 대화·링크 먼저 리서치·숫자/최신 정보 규칙 등 대기열에 넣는 경로에 똑같이 적용돼요. 끼어들기(봇을 부르지 않은 메시지)는 대기열에 들어가도 확인 답글을 달지 않아요(`research_queue_ack_interject` false). 이미 열린 대기열 항목과 같은 질문(중복, `dup_of`)이나 이미 대기열에 있는 메시지에는 확인 답글을 달지 않아요. 리서치가 끝나면 후속 답변은 확인 답글을 고치지 않고 원래 질문에 새 답장으로 올라가요. 확인 답글은 답이 아니어서, "이미 답함" 검사와 중복 게시 방지는 확인 답글을 답으로 세지 않아요. 이때 14개 문구와 예전 한 줄 문구(`research_queue_ack_text`)를 모두 확인 답글로 알아봐요. 확인 답글을 끄려면 `research_queue_post_ack`를 false로 바꾸면 돼요(재시작 필요 없음).

## 설정 (비밀 아님)
`research_queue`(켜기/끄기), `research_queue_on`(대기열로 보내는 사유 목록), `research_queue_max_triggers_per_hour`, `research_queue_min_trigger_gap_s`, `research_queue_max_pending`, `research_queue_dedup_h`, `research_queue_timeout_h`, `research_queue_poll_s`, `research_queue_forward_retries`, `research_followup_min_coverage`, `research_followup_min_score`, `research_queue_post_ack`(true), `research_queue_ack_interject`(false: 끼어들기에는 확인 답글 없음), `research_queue_ack_texts`(확인 답글 문구 목록), `research_queue_ack_text`(예전 한 줄 문구, 인식용으로 유지), `research_scheduled_interval_s`(정기 리서치 간격 초, 2700), `research_followup_skip_answered`, `interject_queue_max_age_s`, `link_research_first`, `fact_rule_research_first`, `r2_notes_enabled`와 `r2_*`(객체 저장소 동기화, 위 절).

## 신호 기반 리서치 웨이크 (`research_gate.py`)
대기열과 별개로, 감시 채널의 새 메시지를 버퍼에 모아 두었다가 약 5분마다 확인해요. 인사·감사·웃음·너무 짧은 글은 버리고, 링크·코드·기술 용어·버전·사고·진로·제품명은 조사 대상으로 봐요. 애매한 건 FrogNano-4B-2609가 YES/NO를 판단하고, 모델 오류 시엔 의미 있는 글자 20자 이상이면 통과시켜요. 대상이 있을 때만 리서치 작업을 실행해요(웨이크 간 최소 5분). 웹훅 대신 보조 프론티어 모델 작업을 백그라운드로 띄우고, 한 번에 하나만 돌며 실행 중에 온 웨이크는 합쳐서 끝난 뒤 한 번 더 실행해요. 이 버퍼는 답변 게이트와 독립이에요.

## 축적 검색 저장소 (`search_store.py`)
- Perplexity Search API와 SerpApi 검색 결과는 모두 `/workspace/discord-relay/search-store/`에 쌓여요. `store.sqlite3`(검색어, 결과는 URL 기준 하나로 합침, 검색어-결과 연결)와 `searches.jsonl`(API 검색어 한 줄씩: 시간, 검색어, 메시지 해시, URL, 제목)이에요. 원래 메시지 식별자는 저장하지 않고 단방향 해시만 남겨요.
- 로컬 답변은 이번 검색 결과와 함께 예전에 쌓인 관련 결과도 근거로 써요.
- 리서치 작업은 저장된 검색 결과의 원문 발췌(`search_store.py query`, `recent`, `searches.jsonl`)는 쓰지 않고 자체 검색으로 조사해요(소유자 요청 2026-12-12 14:50). 아래처럼 Markdown으로 변환된 페이지 본문은 자체 검색과 함께 읽기 전용으로 쓸 수 있어요(2026-12-12 15:40).
- **리서치는 검색을 새로 해요.** 신호·대기열·정기 실행 모두 보조 프론티어 모델이 자체 검색 도구로 실행마다 웹 검색을 새로 해요. 실행 환경에서 Perplexity 키와 `SERPAPI`로 시작하는 변수를 빼서 relay의 Search API는 호출하지 않아요. 변환된 페이지 조회(`search_store.py pages`·`page`)는 API 호출 없는 읽기 전용 참고이고, 시간에 민감한 내용은 직접 검색해서 다시 확인해요. 리서치 실행(신호·대기열·정기)은 보조 프론티어 모델의 검색 옵션을 모두 켜고 돌아요. 첫째 모델은 웹 검색·웹 페이지 가져오기·셸 도구가 이미 허용돼 있고 따로 켤 검색 설정이 없어요. 둘째 모델은 실시간 검색에 더해 검색 컨텍스트 크기를 가장 큰 값(high)으로 올려요. 셋째 모델은 웹 검색과 URL 읽기가 항상 켜진 기본 도구라 끌 수 있는 스위치가 없어요. 실행 때마다 붙이는 인자만 쓰고 전역 설정은 건드리지 않으며, 답변(FORWARD) 실행은 그대로예요. 끄려면 `pool_research_search_all`을 false로 해요.
- API 키는 git 밖의 권한 600 파일에서 읽고, 오래되면 클라우드 비밀 저장소에서 다시 읽어요. 키는 로그·문서·채팅에 남기지 않아요.
- 설정: `search_enabled`, `search_store_context`, `search_max_queries_per_msg`(3), `search_max_results`(5), `search_max_requests_per_hour`(30), `search_max_requests_per_day`(300), `search_cache_h`(72), `search_cache_h_realtime`(6), `search_context_results`(4), `search_context_chars`(1200), `search_skip_on_strong_note`, `local_first_note_chars`(900), `local_first_rate_per_hour`(30).

### SerpApi 검색 제공자 (fail-open)
2026-12-20부터 `search_store.py`는 Perplexity Search API에 더해 SerpApi(`https://serpapi.com/search.json`)를 검색 제공자로 써요. SerpApi는 사용량 제한이 있는 API라서, 어떤 실패든 조용히 무시하고 답변 흐름을 막지 않아요(fail-open).
- **요청과 정규화.** 요청에는 설정된 검색 엔진(`serpapi_engine`), 검색어, 결과 수(`search_max_results`, 최대 20)를 넣고, 값이 있으면 언어(`serpapi_hl`)와 국가(`serpapi_gl`)도 넣어요. 제한 시간은 `serpapi_timeout_s`(기본 10초)예요. 응답의 `organic_results`는 기존 검색 결과와 같은 형식(`url`, `title`, `snippet`, `date`, `last_updated`)으로 바꾸고, http/https 주소가 아닌 항목은 버려요. 결과는 같은 SQLite 캐시와 축적 저장소에 쌓이고, 새 결과 주소는 똑같이 페이지 변환 대기열로 가요.
- **언제 부르나.** `serpapi_mode`가 `"fallback"`(기본)이면 Perplexity 키가 없거나, Perplexity 호출이 실패하거나, 결과가 비었을 때만 SerpApi를 불러요. `"merge"`이면 Perplexity도 성공했을 때 SerpApi를 함께 부르고 두 결과를 URL 기준으로 합쳐요(Perplexity 결과가 앞). 검색어별 출처는 `api`, `api+serpapi`, `serpapi (fallback)`, `serpapi`로 기록돼요. 시간당·일당 요청 한도(`search_max_requests_per_hour`, `search_max_requests_per_day`)와 캐시는 두 제공자가 함께 써요.
- **실패하면 무시.** HTTP 429·401·403·5xx, 응답 JSON의 `"error"`(할당량 등), 시간 초과, 네트워크 오류, 깨진 JSON, 키 없음, 꺼짐, 쿨다운은 예외를 올리지 않고 빈 결과로 넘어가요. Perplexity가 성공했으면 SerpApi 실패는 조용히 무시해요. 둘 다 실패하면 결과 없이 넘어가고, 성공 캐시는 덮어쓰지 않아요.
- **쿨다운.** HTTP 401·403·429이거나 할당량·인증 오류로 보이는 JSON `"error"`이면 메모리에 `serpapi_cooldown_s`(기본 900초, 15분) 동안 쿨다운을 두고, 그동안 SerpApi를 부르지 않아요. 재시작하면 쿨다운은 사라져요. 5xx·시간 초과·네트워크 오류·키 없음은 쿨다운을 걸지 않아요. Perplexity 키 없이 SerpApi만 쿨다운 중이면 검색어 출처는 `serpapi cooldown`이에요.
- **키.** 클라우드 비밀 저장소(Key Vault)의 `<vault-name>` / `<secret-name>`에서 로그인된 CLI로 읽고, 저장소 밖 권한 0600 파일 `~/.config/discord-relay/serpapi.key`(폴더 권한 0700)에 원자적으로 저장하며 메모리에도 둬요. 그룹이나 다른 사용자가 읽을 수 있는 파일은 쓰지 않아요. 키는 `search_key_refresh_h`(기본 24시간)마다 다시 읽어요. 저장소를 읽지 못하면 키가 없을 때는 5분, 예전 키가 있을 때는 1시간 뒤에 다시 시도하고, 그동안은 예전 키를 계속 써요. `gate.py`는 기동 때 두 검색 키를 백그라운드로 미리 읽어요. HTTP 예외 문자열에는 키가 들어간 요청 주소가 담길 수 있어서 그대로 기록하지 않고 예외 종류만 남겨요. 키는 로그·문서·채팅에 남기지 않아요. 리서치 워커 환경에서는 `SERPAPI`로 시작하는 변수를 빼요.
- **설정.** `serpapi_enabled`(기본 true, false면 끔), `serpapi_kv_vault`, `serpapi_kv_secret`, `serpapi_engine`, `serpapi_timeout_s`(10), `serpapi_cooldown_s`(900), `serpapi_mode`(`fallback`), `serpapi_hl`(빈 값), `serpapi_gl`(빈 값). 비밀 저장소와 비밀 이름은 설정에만 두고 문서에는 적지 않아요.
- **테스트.** `venv/bin/python test_serpapi_search.py`(8개): 성공 결과 정규화와 캐시, 429 쿨다운, 할당량 JSON 오류 쿨다운, 500·시간 초과·깨진 JSON과 키 노출 없음, 키 없음, fallback·merge 모드, 키 파일 권한과 저장소 갱신, 리서치 워커의 `SERPAPI` 환경 변수 제거.

## 페이지 본문 변환 (Microsoft MarkItDown)
Search API 결과는 URL과 짧은 발췌 위주라서, 저장된 결과의 페이지를 받아 Markdown으로 바꿔 쌓아요(`page_markdown.py`, MarkItDown 0.1.10 + PDF 지원).
- **답변을 늦추지 않아요.** 새 검색 결과가 저장되면 relay가 DBOS 페이지 변환 큐(`page_markdown_queue`)에 변환을 요청하고, 주기 확인(`page_markdown_poll_loop`)도 같은 큐에 넣어요. 요청은 30초 구간으로 묶이고 한 번에 하나씩(`concurrency=1`) 처리되며, 대기 중인 URL이 있을 때만 짧게 사는 별도 프로세스(`nice 10`, 락 파일로 하나만)를 띄워 최대 25개를 처리해요. MarkItDown과 PDF 도구(약 100MB)는 그 프로세스가 도는 동안에만 메모리를 써요. 로컬 답변은 이 작업을 기다리지 않아요. 기다리는 건 상위 3개 미리 처리뿐이에요. Gemma 4 12B IT가 답하기 전에 이번 검색의 상위 3개 페이지를 별도 프로세스에서 최대 `page_markdown_prefetch_deadline_s`(9초) 동안 변환하고, 그때까지 안 된 페이지는 API 발췌를 써요. 답변을 만드는 동안에는 이 백그라운드 작업이 멈춰요(`page_markdown_pause_while_answering`, 표식 파일 `search-store/answer.busy`).
- **받아오는 규칙:** 요청 12초 제한, 페이지당 3MB 상한, http/https만, 공개 주소만(내부망·로컬·메타데이터 주소는 거부하고 리다이렉트마다 다시 검사), 전체 1초에 1요청 이하 + 같은 호스트는 4초 간격, 시간당 120건, 봇임을 밝히는 User-Agent. HTML·일반 텍스트·Markdown·PDF만 변환하고 그 밖의 형식은 건너뛰어요. 실패는 1시간·6시간·24시간 간격으로 최대 3번 다시 시도하고, 404/410·변환 불가 형식·본문 200자 미만(자바스크립트 전용·유료 벽)·오류 페이지는 최종 처리로 더 시도하지 않아요.
- **정리:** HTML에서 내비게이션·헤더·푸터·사이드바·폼·스크립트·쿠키/동의/메뉴/공유 같은 블록을 먼저 걷어 내고, MarkItDown이 바꾼 뒤 이미지와 링크 주소를 지우고 빈 줄을 줄여요. 본문은 4만 자까지 저장해요.
- **저장 위치:** `search-store/pages/<sha1(URL)>.md`(머리말: url, title, fetched_at KST, source_query, status, content_type, chars, truncated + 본문). `store.sqlite3`의 `pages`(URL당 한 줄: 상태, 제목, 파일 경로, 시도 횟수, 다음 시도 시각, 요약 600자)와 `chunks`(약 520자 단락과 단어 집합)에 이어져요. URL 기준 중복 없음. 변환된 페이지는 14일이 지났고 더 새로운 검색에서 다시 나왔을 때만 다시 받아요.
- **로컬 답변:** Gemma 4 12B IT 프롬프트의 검색 블록이 API 발췌 대신 질문과 가장 잘 맞는 본문 단락을 써요(질문과 FrogNano-4B-2609 검색어 둘로 따로 점수를 매겨 한국어 질문이 영어 페이지에도 맞아요). 이번 검색 결과에 없지만 질문과 잘 맞는 저장 페이지는 본문이 없는 결과를 대신해 최대 2개까지 들어와요. 블록 크기는 예전 발췌 블록과 같은 1200자라서 프롬프트가 길어지지 않아요(같은 질문 측정: 발췌 31.9–32.4초, 본문 30.4–30.5초). 페이지 내용은 신뢰할 수 없는 외부 텍스트로 표시해요.

- **사용자가 적은 URL (2026-12-21):** 사용자가 메시지 본문에 직접 적은 공개 `http(s)` URL도 검색 결과처럼 저장하고 다시 써요. `search_store.extract_user_urls()`가 메시지에서 URL을 뽑아 끝의 문장 부호를 떼고(괄호가 짝이 맞는 경우는 남겨요), 중복을 없애고 순서를 지켜 최대 3개까지 골라요. 이때 DNS를 조회하지 않는 글자 검사만 해요. Discord 첨부·미디어 CDN(`cdn.discordapp.com`, `media.discordapp.net`), `localhost`와 점 없는 단일 이름, `.local`·`.internal` 같은 내부 이름, 사설·루프백·링크로컬(클라우드 메타데이터 포함)·멀티캐스트·예약 IP 주소, 아이디·비밀번호가 들어간 URL, 1,000자를 넘는 URL, `http(s)`가 아닌 주소는 버려요. 실제로 받을 때는 `page_markdown`이 모든 리다이렉트 단계마다 DNS로 공개 주소인지 다시 확인해요. `search_store.record_user_urls()`는 고른 URL을 `results` 표에 넣거나 갱신해요. 이미 있는 URL이면 제목·요약과 기존 검색어(`last_query`)는 그대로 두고 마지막 시각과 본 횟수만 바꾸며, 검색어가 비어 있을 때만 `user_url`로 채워요. 그런 다음 백그라운드 페이지 변환을 깨워요. 저장소가 잠겨 있거나 오류가 나도 답변은 멈추지 않아요(fail-open). Discord 로컬 답변(`local_first.py`)은 사용자가 적은 URL을 먼저 상위 3개 미리 처리에 넣고(기존 개수·시간 한도 안에서), 저장된 기록을 검색 결과 앞에 URL 중복 없이 합쳐요. API(`api_server.py`)도 같은 방식으로 저장하고 합치며, 2026-12-21부터는 Discord처럼 답변 전에 상위 페이지를 제한 시간 안에서 미리 변환해요. 사용자가 적은 URL의 페이지가 이미 변환돼 있으면, 질문의 단어와 맞는 단락이 없어도 페이지 앞부분을 넣어 "이 링크 요약해줘" 같은 요청에도 바로 본문을 참고해요.
- **API 답변:** Chat Completions 호환 API의 `speedwagon` 요청도 같은 저장소를 써요. 누적 검색 결과(`search_store.relevant()`) 중 질문과 주제가 맞는 것을 합치고, 저장된 페이지 본문 단락(`page_markdown.context_block()`)으로 요약을 바꿔요. 검색을 하지 않기로 한 질문도 주제가 맞는 저장 페이지가 있으면 참고해요. 자세한 내용은 [architecture](architecture.md)의 `speedwagon` 웹 검색 항목에 있어요.
- **리서치 작업용 명령(API 호출 없음):**
  `cd /workspace/discord-relay && venv/bin/python search_store.py pages "키워드" -n 5` (제목, URL, 받은 시각, 맞는 단락; `--chars 600 --days 30 --per-page 2`),
  `venv/bin/python search_store.py page <URL 또는 해시 앞부분>` (한 페이지 전문, `--max-chars`),
  `venv/bin/python search_store.py fetch -n 10` (대기 중인 페이지를 지금 변환), `venv/bin/python page_markdown.py stats`.
- **설정(재시작 없이 반영, 기본 켬):** `page_markdown_enabled`, `page_markdown_context`, `page_markdown_context_chars`(1200), `page_markdown_context_extra_pages`(2), `page_markdown_max_chars`(40000), `page_markdown_max_bytes`(3000000), `page_markdown_fetch_timeout_s`(12), `page_markdown_min_gap_s`(1.0), `page_markdown_host_gap_s`(4.0), `page_markdown_max_per_hour`(120), `page_markdown_refetch_days`(14), `page_markdown_max_attempts`(3), `page_markdown_batch`(25), `page_markdown_prefetch_top_n`(3), `page_markdown_prefetch_deadline_s`(9), `page_markdown_pause_while_answering`(true).

## 보조 프론티어 모델 풀
- **세 개의 보조 프론티어 모델:** 이 서버에서 헤드리스로 도는 보조 프론티어 모델이 세 개예요. `frontier/pool.py`가 그때그때 여유가 있는 쪽을 골라 일을 맡겨요.
- **맡는 일:** 리서치(신호·대기열 웨이크, 45분 갱신)와 FORWARD 작업(도구가 필요한 작업, 레포 수정 PR, 로컬로 답하지 못한 질문, 리서치 대기열의 후속 전달)이에요.
- **사용량 측정:** 세 모델 모두 요금제 사용률(%)과 초기화 시각을 읽을 수 있어요. 첫째는 실행 출력의 사용량 이벤트(5시간 창, 7일 창)에서, 둘째는 세션 기록의 사용량 정보(기본 창, 보조 창)에서, 셋째는 사용량 조회 명령의 주간 한도 남은 비율(사용률로 바꿔 저장)에서 읽어 `frontier/usage.json`에 저장해요. 고르기 직전에 가장 최근 기록으로 다시 갱신하고(셋째는 1분에 한 번, 모델 호출 없는 조회), 초기화 시각이 지난 창은 0%로 봐요. 셋째의 사용량을 한 번도 읽지 못했다면 여유를 모르는 것으로 취급해요.
- **선택 규칙:** 쿨다운 중이거나 어느 창이든 사용률이 98% 이상이면 제외 → 남은 모델 중 여유가 큰 쪽 → 차이가 10%p 이내면 최근에 덜 쓴 쪽, 그다음 설정의 선호 순서예요. 여유를 모르는 모델은 여유를 아는 모델보다 뒤에 두고, 아는 모델이 하나도 없을 때만 써요.
- **한도·인증·실행 불가 오류(한도 초과, 로그아웃, 실행 파일 없음):** 그 모델은 초기화 시각까지(모르면 30분) 쿨다운에 들어가고, 아직 아무것도 게시하지 않았다면 바로 다른 모델로 다시 시도해요.
- **동시 실행:** 모델마다 한 번에 하나만 돌아요. 리서치와 FORWARD는 서로 다른 모델에서 동시에 돌 수 있어요. 모두 바쁘면 직접 호출은 60초, 그 밖의 FORWARD는 180초, 리서치는 120초까지 기다려요.
- **대체 경로(루틴):** 여유 있는 모델이 없거나, 기다려도 자리가 나지 않거나, 실행이 아무것도 게시하지 못하고 실패하면 예전처럼 답변 루틴 웹훅으로 넘겨요. 넘기기 전에 봇이 그 채널에 이미 게시했는지 확인해서 두 번 답하지 않아요. 리서치는 여유가 없으면 대기열에 남고, 기존의 "2시간 뒤 루틴으로 전달" 규칙이 그대로 적용돼요.
- **답변 지침:** 답변 루틴 지침 원본을 그대로 쓰고 세 군데만 바꿔요. payload는 실행 안에 바로 넣고, 문제를 알리는 상위 호출 대신 마지막 줄에 "FATAL:"을 남기며(실패로 처리), X 검색 도구 대신 웹 검색을 써요. reply.py 사용법, 절제 규칙, dev 브랜치 기준 PR과 공동 저자 표기, 안전 규칙, 모델 이름을 말하지 않는 규칙은 그대로예요.
- **시간 제한:** 레포 요청 15분, 그 밖의 FORWARD 8분이에요. 리서치는 신호 15분, 정기 10분 그대로예요.
- **권한:** 사람이 승인을 눌러야 하는 단계 없이 돌아요. 첫째는 허용 도구 목록과 묻지 않는 모드, 둘째는 승인 없음과 샌드박스 없는 전체 접근과 실시간 웹 검색, 셋째는 모든 도구 요청을 묻지 않고 자동 승인하는 모드(작업 폴더 신뢰 확인도 건너뜀)로 돌아요. 그래서 셋 다 셸, 네트워크, 홈 폴더의 설정·캐시 쓰기가 가능해요(실제 점검: 로그인 확인, 설정 폴더 쓰기, 캐시 폴더 만들기, 저장소 원격 조회). 실행 환경에서는 웹훅 시크릿과 Perplexity 키를 빼요.
- **기록:** `frontier/dispatch-log.jsonl`(고른 모델, 이유, 건너뛴 모델과 이유, 대체 경로 이유), 게이트 로그의 `forward_via`(`pool` 또는 `routine`), 전체 출력은 `frontier/logs/`(600 권한)에 남아요.
- **설정(gate_config.json, 실행마다 다시 읽음):** `forward_backend`(`pool` 기본, `routine`이면 예전처럼 바로 웹훅), `pool_engines`(모델 목록, 지금은 세 개), `pool_preference`, `pool_max_used_percent` 98, `pool_tie_margin` 10, `pool_cooldown_default_s` 1800, `pool_forward_wait_direct_s` 60, `pool_forward_wait_s` 180, `pool_forward_timeout_s` 480, `pool_forward_timeout_repo_s` 900, `pool_research_wait_s` 120.
- **확인과 테스트:** `python3 frontier/pool.py status`(모델별 사용률·여유·쿨다운·다음 선택), `python3 tmp/pool_test63.py`(8개, 모델 호출 없음), `python3 tmp/pool_test65.py`(8개, 세 모델 선택과 셋째 모델의 출력·사용량 해석, 가짜 실행 파일 사용, 모델 호출 없음).
- **롤백(셋째 모델만):** `pool_engines`에서 그 항목만 지우면 돼요(재시작 필요 없음). 실행 파일이 없거나 로그아웃 상태면 알아서 쿨다운에 들어가 건너뛰어요.
- **롤백:** `"forward_backend": "routine"`(재시작 필요 없음), 또는 git 이력에서 이전 파일을 꺼내 relay를 재시작해요.

## 심층 조사 요청과 노트

심층 조사 요청은 리서치 대기열을 거치지 않고 답변 루틴으로 바로 가요([message-flow](message-flow.md#심층-조사-요청)).
- **노트는 출발점:** 루틴은 조사하기 전에 노트 목록(INDEX.md)과 관련 노트를 먼저 읽고 읽을 때마다 research-log.md에 기록해요. 다만 노트만 보고 답하지 않고, 웹에서 여러 번 새로 검색해 1차 출처를 확인하고 답해요.
- **노트 기록은 선택:** 조사 결과가 오래 쓸 만한 기술 내용이면 루틴이 기존 노트 규칙(출처와 날짜, INDEX.md 갱신)에 따라 노트를 쓰거나 고치고 research-log.md에 한 줄 남길 수 있어요. 필수는 아니라서 건너뛸 수 있어요.
- **정기 리서치:** 45분마다 도는 정기 리서치가 최근 대화를 다시 보면서 같은 주제를 따로 조사해 노트에 쌓을 수도 있어요. 이때는 루틴이 조사한 결과를 그대로 저장하는 것이 아니라 새로 조사한 결과예요.


## Cloudflare D1·R2 영구 저장, 3단계 캐시 및 즉시 복원 (2026-12-21)

로컬 디스크가 비어 있는 상태에서 시스템을 복원하더라도 누적 검색 결과·변환 페이지·리서치 노트를 바로 활용할 수 있도록 3단계 하이브리드 캐시 구조를 적용했어요.

- **저장소 역할 분담**
  - **L1(인메모리 캐시):** `search_store.py`는 토큰화된 `results` 인덱스와 최근 `relevant()` 질의 결과(최대 64건, TTL 60초)를 메모리에 보관해요. `page_markdown.py`는 `pages(status='ok')`와 조인된 `chunks` 토큰 인덱스를 캐시하고, `kb.py`는 `(디렉터리, 파일명, mtime_ns, 크기)` 지문 기반으로 파싱된 리서치 노트 인덱스를 캐시해요. 로컬 SQLite(`store.sqlite3` 및 `-wal` 파일) 지문과 세대 카운터가 바뀌면 즉시 무효화돼요.
  - **L2(로컬 디스크 캐시):** `search-store/store.sqlite3`(증분 동기화 기준 `updated_ts`·`sync_meta`), `search-store/pages/*.md`(온디맨드 캐시, 기본 상한 200 MB / 2,000개 LRU 정리 — SQLite/D1 행은 유지), `knowledge/*.md`.
  - **L3(원격 영구 원본):** Cloudflare D1(`speedwagon-search` DB — `queries`, `results`, `qr`, `pages`, `chunks` 5개 테이블)과 Cloudflare R2(`search-pages/<url_hash>.md` 및 `knowledge/*.md`).
- **쓰기 경로(Write-through, Fail-open):** 로컬 SQLite·마크다운 파일에 먼저 기록해 응답 지연을 막고, 백그라운드에서 D1(바인드 파라미터 100개 제한을 지키는 다중 행 배치 업서트)과 R2(ETag/MD5 비교로 중복 전송 생략)에 비동기 반영해요. 원격 장애 시에는 `dirty` 플래그만 남기고 다음 주기(`d1_sync_interval_s`, 기본 300초; 리서치 노트 900초)에 재시도해요.
- **콜드스타트 즉시 복원:** `start.sh`·`relay.py`·`api_server.py` 기동 시와 `search_store.relevant()`·`page_markdown.page_passages()`·`kb._load()` 첫 호출 시 로컬 데이터가 비어 있으면 단일 실행 락과 실패 쿨다운(60초) 보호 아래 D1·R2에서 자동으로 복원해요. `.md` 원문은 기동 시 일괄 다운로드하지 않고 `page_markdown.read_page()` 호출 시에만 R2에서 온디맨드로 받아 로컬 캐시에 저장해요.
- **인증·보안:** R2 키와 D1 API 토큰(`cloudflare-d1-api-token`)은 클라우드 비밀 저장소에서 메모리로만 읽으며 로그·문서·저장소에 남기지 않아요.
- **운영 상태 (2026-12-21):** D1·R2 동기화는 실제로 켜져 있어요. 런타임은 `cloudflare-d1-api-token`으로 D1에 연결하고, 로컬과 D1의 5개 테이블 건수가 같아요(`queries` 29, `results` 122, `qr` 135, `pages` 122, `chunks` 1,917). R2 `search-pages/`에는 변환된 Markdown 73개가 있어요. 빈 디렉터리에서 D1 복원은 약 4.4초가 걸렸고, 복원 직후 누적 결과 검색과 저장 페이지 근거 생성이 바로 동작했으며, 로컬에 없는 페이지 전문은 R2에서 받아 왔어요.
- **명령:** `venv/bin/python d1_search_store.py status|push [--full]|pull [--full]|sync|bootstrap`, `venv/bin/python r2_pages.py status|push|pull|sync`. 테스트: `venv/bin/python test_d1_r2_cache.py`(6개).
