# Operations / 운영

**한국어** | [English](operations.en.md)

## 시작과 중지

필요한 환경 변수: 디스코드 봇 토큰, 답변 루틴 웹훅 시크릿(값은 문서에 두지 않아요). 리서치 웨이크는 웹훅을 쓰지 않아요.

```bash
cd discord-relay
./start.sh                  # 워치독이 없을 때만 띄움 (두 환경 변수 필요)
tail -f relay.log
```

- **relay만 재시작:** relay.py 프로세스만 종료하면 워치독이 약 30–50초 안에 같은 환경으로 다시 띄워요.
- **전체 재시작:** 워치독과 relay를 모두 종료한 뒤 `./start.sh`.
- 박스가 교체·재부팅되어 워치독이 사라졌다면 환경 변수가 있는 셸에서 `./start.sh`를 다시 실행해요. relay가 뜨면 객체 저장소에서 연구 노트를 백그라운드로 받아 로컬 `knowledge/`를 되돌려요(`r2_notes.py`, fail-open).
- 노트 동기화 상태와 수동 실행: `python3 r2_notes.py status|pull|push|sync|bootstrap`.
- `start.sh`는 워치독을 띄우기 전에 `r2_notes.py bootstrap`과 `d1_search_store.py bootstrap`을 실행해요. 로컬 `knowledge/`나 검색 저장소가 비어 있으면 R2·D1에서 자동으로 복원하고, 이미 데이터가 있거나 원격에 닿지 않아도 기동을 막지 않아요. 검색 저장소 복원 상태와 수동 실행: `venv/bin/python d1_search_store.py status|sync|bootstrap`.
- 설정(`gate_config.json`)은 **핫 리로드**라서 대부분 재시작이 필요 없어요.
- **llama.cpp 버전 고정 (2026-12-21):** 로컬 모델 서버는 `gnh1201/welsonjs` `native/llamacpp` **`b9871.390c307.2`**(커밋 `390c307752ab78fd8189f359d6954c9ba1be74af`, `STQ1_0`용 `0001-stq1_0.patch` 포함)로 빌드한 `/workspace/local-llm/llamacpp/linux-x64/llama-welsonjs-b9871.390c307.2/llama-server`를 써요. 워치독이 부르는 `/workspace/local-llm/run-llama.sh`와 `run-gemma.sh`, `run-mt.sh`도 이 경로를 써요. 다시 빌드하거나 새로 배포할 때도 이 welsonjs 버전을 유지하고, 공식 llama.cpp 릴리스나 다른 버전(예: 이전 `llama-b13545`)으로 바꾸지 않아요. 확인: `llama-server --version`은 `390c307`을, 같은 폴더의 `BUILDINFO.txt`는 `b9871.390c307.2`와 커밋 전체를 보여 줘요.
- 파이썬 가상환경은 `python3 -m venv venv && venv/bin/pip install discord.py requests`로 다시 만들 수 있어요. 페이지 변환에는 PDF를 지원하는 MarkItDown도 필요해요(`page_markdown.py`). 필요한 패키지는 `requirements.txt`에 버전을 고정해 두었고, 가상환경이 없거나 깨졌으면 봇을 띄울 때 `ensure-env.sh`가 자동으로 다시 만들어요. Perplexity API 키는 권한 600 파일에서 읽어요.

## 워치독 (`watchdog.sh`)
30초마다: relay 프로세스 확인 + `heartbeat` 파일이 180초 넘게 낡았으면 종료 후 재시작(띄우기 직전에 `ensure-env.sh`로 환경 복원) → 사용량 안내 스크립트 확인 → 로컬 모델 서버 기동 스크립트 호출(FrogNano-4B-2609 :8091, Gemma 4 12B IT :8092) → 45분 리서치 갱신 스크립트 확인(없으면 띄움) → keepawake 확인. `keepawake.sh`는 기기가 멈췄던 시간 공백을 로그로 남겨요.

### relay 중복 실행 방지 (2026-12-21)
`relay.py`가 상대 경로(`venv/bin/python relay.py`)로 떠 있으면 절대 경로만 찾던 기존 `pgrep`이 이를 놓쳐 워치독이 `relay.py`를 하나 더 띄웠고, 두 프로세스가 같은 메시지에 안내를 두 번씩 보낸 적이 있어요. 이를 막기 위해 두 가지를 적용했어요.
- **단일 인스턴스 락:** `relay.py`는 시작할 때 `relay.lock`에 배타적 `flock`(`LOCK_EX | LOCK_NB`)을 걸고, 프로세스 파일 디스크립터를 끝날 때까지 열어 둔 채 현재 PID를 적어요. 이미 다른 `relay.py`가 락을 쥐고 있으면 `relay.log`에 `relay.py already running (pid=...); exiting duplicate instance`를 남기고, Discord 연결·DBOS 시작·백그라운드 작업을 하기 전에 종료 코드 0으로 끝나요. 프로세스가 끝나면 락은 자동으로 풀려요. `relay.lock`은 `.gitignore`의 `*.lock` 규칙으로 커밋되지 않아요.
- **경로와 무관한 프로세스 확인:** `watchdog.sh`와 `start.sh`는 `relay.py`와 `api_server.py`를 `(^|/)venv/bin/python3? ([^ ]*/)?relay\.py([[:space:]]|$)` 같은 패턴으로 찾아요. 그래서 상대 경로로 띄웠든 절대 경로(`/workspace/discord-relay/venv/bin/python relay.py`)로 띄웠든 실행 중인 프로세스를 알아봐요. 이전에는 `api_server.py`를 상대 경로로 띄운 경우에도 워치독이 30초마다 새로 띄우려다 포트 8093 바인딩 실패를 `api_server.log`에 남겼어요. 워치독이 새로 띄울 때는 이전처럼 `/workspace/discord-relay/venv/bin/python relay.py`를 써요.
- **테스트:** `test_relay_lock.py`(4개)가 첫 락 획득과 PID 기록, 다른 프로세스가 락을 쥔 동안의 거부, 락 해제 뒤 재획득을 확인해요.

### Cloudflare Tunnel 상태 점검 (2026-12-21)
`cloudflared` 프로세스는 살아 있는데 엣지 연결이 끊겨 공개 주소가 `530`(오류 1033)을 돌려주는 경우가 있어요. 프로세스 존재만 보는 확인으로는 이런 상태를 되살릴 수 없어서, `watchdog.sh`가 30초 주기마다 터널 상태도 점검해요.
- **점검 조건:** `cloudflared`가 설정되어 실행 중이고, 로컬 `http://127.0.0.1:8093/health`가 200일 때만 공개 `https://speedwagon.catswords.net/health`를 확인해요(`curl`, 최대 8초). 로컬 API 서버가 재시작 중이거나 꺼져 있으면 터널 탓으로 보지 않고 건너뛰며, 연속 실패 횟수를 0으로 되돌려요.
- **재시작 조건:** 공개 확인이 200이 아니면(530, 연결 실패 등) 연속 실패로 세요. 200이 나오면 0으로 되돌려요. 연속 2회 실패했고 마지막 터널 재시작 뒤 120초 이상 지났을 때만 `cloudflared`를 다시 띄워요.
- **재시작 방법:** 멈춘 `cloudflared`에 SIGTERM을 보내고 최대 10초 기다린 뒤, 남아 있으면 SIGKILL로 끝내고, 기존과 같은 명령(`cloudflared tunnel --protocol http2 run --token-file ...`)으로 새로 띄워 `cloudflared.log`에 이어 기록해요.
- **기록:** 실패·복구·건너뜀·재시작 때마다 `watchdog.log`에 `cloudflared health failed (http=530, streak=2) -> restarting cloudflared` 같은 줄을 남겨요. 토큰 값은 남기지 않아요.

### 워치독 루틴 (2026-12-13)
`watchdog.sh`가 30초마다 프로세스를 살리는 일을 한다면, 워치독 루틴은 10분마다(채널 메시지가 없던 03–07시 제외) 더 넓게 살펴봐요. 소유자 요청으로 추가했어요.
- **점검:** 비정상 종료(프로세스·로컬 모델 서버·heartbeat, 로그의 오류, 끝나지 않거나 실패한 리서치 실행), 멈춘 대기(주인 없는 락, 20분 넘게 답이 없는 대기열·로컬 대체 대기열 항목, 시간 초과를 넘긴 엔진 프로세스), 느린 응답(120초 넘는 결정, 300초 넘는 프론티어 전달).
- **복구:** 안전한 것만 문제별로 1시간에 한 번까지 해요. `watchdog.sh` 실행, heartbeat가 낡았을 때 relay만 재시작, 주인 프로세스가 없는 락 삭제, 시간 초과 + 2분을 넘긴 엔진 프로세스 종료.
- **하지 않는 것:** 코드·설정·지침·문서 수정, 웹훅 호출, Discord 게시. 코드 수정이 필요하면 제안만 기록해요.
- **HTTP API 키와 Cloudflare Tunnel 토큰 복원:** 새 환경이나 박스 교체 뒤 Chat Completions 호환 HTTP API와 터널을 복원할 때는 저장소 밖 `~/.config/discord-relay/`(권한 `0700`)에 아래 두 파일을 권한 `0600`으로 배치해요.
  - `~/.config/discord-relay/api.key` — Bearer 인증에 쓸 단일 줄 API 키 (`api_server.py`가 `0600` 권한을 검사하고 변경 시 자동 재로드)
  - `~/.config/discord-relay/cloudflared-<name>.token` — `cloudflared tunnel --protocol http2 run --token-file ...`에 전달할 단일 줄 터널 실행 토큰 (`watchdog.sh`가 파일이 있을 때만 터널 실행)
- **기록:** 실행마다 `watchdog-routine.jsonl`에 한 줄을 남기고, 상태는 `watchdog-routine.state.json`에 둬요. 채팅으로 보고하지 않아요.
- **중복 실행 방지 (2026-12-19):** 점검 스크립트 `watchdog-routine-check.py`는 시작할 때 `watchdog-routine.state.json`의 마지막 실행 시각을 보고, 그 뒤 180초가 지나지 않았으면 아무것도 하지 않고 끝나요. 이 간격은 15분 주기에 맞춘 300초였고, 주기를 10분으로 줄이면서 180초로 낮췄어요.

## 로그와 상태

| 파일 | 내용 |
|---|---|
| `relay.log` (순환), `relay.stdout`, `watchdog.log` | 프로세스 로그. 서버 식별자와 이름이 줄에 찍혀요. `loop-lag`·`process-pause` 경고와 기동 때 노트 받기(`r2_notes`) 결과도 여기에 남아요 |
| `gate-log.jsonl` | 판단 한 건당 한 줄: kind, 결정, 이유, 라벨, `work_type`(라벨·출처·시간·검색어), `notes`(파일·점수·의도·judge, 숨김 추론 상태 `reasoning`·글자 수 `reasoning_chars`), `local_first`(검색, 결과 수, 페이지 미리 처리, `gen_s`·`judge_s`·`judge_mode`, `reasoning`·`reasoning_chars`), `reply_ref`, `effective_text`, `intent_hint`(FrogNano-4B-2609의 요청 의도 요약과 걸린 시간, 또는 실패 이유), 서버. `judge_mode`는 `decisions` 또는 `gemma-fallback:<이유>`예요 |
| `research-queue-log.jsonl` | enqueue, trigger, answered, forwarded, skipped_already_answered 등 |
| `research-gate-log.jsonl`, `name-call-log.jsonl`, `brief-log.jsonl` | 리서치 웨이크 판단, 이름 호출 판단(모델 실패 시 RULE_YES/RULE_NO), 브리프 기록 |
| `interject-log.jsonl` | 끼어들기 판단 한 건당 한 줄: P(INTERJECT), 결정, 규칙이었다면의 결정, 대체 이유, 지연 |
| `search-store/` | Perplexity Search API·보조 검색 결과(`store.sqlite3`, `searches.jsonl`), 변환된 페이지(`pages/`), 답변 중 백그라운드 작업을 멈추는 `answer.busy` 표식 |
| `research/runs.jsonl`, `logs/`, `scheduler.log` | 리서치 작업(보조 프론티어 모델) 실행 기록: start/end/skip, 종료 코드, 소요 시간, 시간 초과 여부, 추가된 완료 줄 수, `r2_pulled` / `r2_pushed` / 실행별 전체 출력 / 정기 실행 스크립트 출력 |
| `frontier/` | 풀 기록: `usage.json`(모델별 사용률·쿨다운), `dispatch-log.jsonl`(선택·건너뜀·대체 경로 이유), `local-fallback-queue.jsonl`(코드 요청 로컬 대체 큐), `routine-state.json`(마지막 루틴 전달 결과), `logs/`(실행별 전체 출력) |
| `reply-origin.json` | 사용자 메시지를 프론티어 쪽이 답했는지 로컬이 답했는지와 코드 요청 여부의 기록(최대 300건, 후속 상속용). 본문은 저장하지 않아요 |
| `usage_notice.log`, `keepawake.log` | 안내 스크립트, 기기 정지 감지 |
| `api_server.log` | Chat Completions 호환 HTTP API 요청 기록: `POST /v1/chat/completions`의 모델, 스트리밍 여부, 상태, `speedwagon` 라우팅(`route=gemma`, `route=frognano_fallback(gemma_busy)`·`route=frognano_fallback(gemma_error)`, `route=frognano_title(rule)`·`route=frognano_title(frognano)`), 검색 판단 값, 누적 검색 결과·저장 페이지 사용량(`stored_hits`, `pages_used`), 요청 의도 요약(`intent_hint_chars`, `intent_hint_why`), 클라이언트 연결 끊김(`client_disconnected stage=<단계>`, 끊긴 준비·업스트림 단계), `<think>` 상태(`think=yes(Nc)`·`think=unclosed(Nc)`·`think=no`·`think=skip`), 걸린 시간. 모델 목록·단건 조회(`GET /v1/models`, `/models`, `/v1/models/{id}`, `/models/{id}`)의 경로·상태 코드·모델 수·걸린 시간. 요청·응답 원문과 인증 키는 남기지 않아요 |
| 로컬 모델 로그 | 모델 서버별 로그와 keepalive 로그 |

문제 추적은 보통 `gate-log.jsonl`에서 메시지 하나의 `reason`과 단계를 따라가면 돼요.

## 테스트
모두 프로젝트 루트에서 `PYTHONPATH=. venv/bin/python tmp/<파일>`로 실행해요. 디스코드·웹훅으로는 아무것도 보내지 않고, 상태·로그 파일은 임시 폴더로 돌려요. 일부는 실제 로컬 모델을 써서 오래 걸려요(의도 테스트는 십수 분).

| 테스트 | 확인하는 것 |
|---|---|
| `work_req_test.py`, `work_type_test44.py` | 작업 요청 규칙, FrogNano-4B-2609 작업 유형 + 강한 규칙 |
| `info_req_test34.py`, `list_detect_test35.py` | 정보·목록 요청 라우팅 |
| `queue_test.py` | 리서치 대기열 전체 흐름 (웹훅 차단, 가짜 전송) |
| `social_banter_test39.py` | 잡담·정체성 질문 답변 |
| `intent_test41.py` | 의도 확인 단계 |
| `reply_target_test42.py`, `identity_guard_test42.py` | 답장 대상 해석, 정체성 가드 |
| `guild_test43.py` | 다중 서버 규칙 |
| `mention_reply_test45.py` | 멘션만 있는 답장, 이중 답변 방지 |
| `name_call_fallback_test46.py` | 이름 호출 모델 실패 시 규칙 판단 (모델 모의) |
| `tmp/`의 노트 선택·속도 테스트 | 노트 이름 가드·가산점·재작성 중 이전 내용 유지, 검수 프롬프트 재사용(Gemma 대체 경로), 상위 페이지 먼저 처리, 답변 중 백그라운드 작업 멈춤 (8개) |
| `local_first_test54.py` | 검색 저장소 캐시·중복 제거·요청 한도, FrogNano-4B-2609 검색어 해석, 로컬 우선 라우팅 (네트워크 모의, 8개) |
| `fact_rule_test53.py` | 숫자·최신 정보 하드 규칙에 걸린 질문이 쓸 만한 노트가 없으면 리서치 대기열로 가는지, 강한 노트는 로컬 답변, 예외와 끄기 스위치 |
| `link_research_test52.py` | 링크 + 질문이 노트 검색 없이 리서치 대기열로 가는지, 예전 경로에 남는 경우, 끄기 스위치 |
| `loop_watch_test57.py` | loop_watch가 막힌 루프(스택 기록)와 멈춘 프로세스를 구분하고 평소엔 조용한지 (5개) |
| `dm_test60.py` | DM: 멤버 허용·비멤버 무시, 사용자당 한도, LOCAL 답변이 DM 채널로, FORWARD 페이로드의 DM 표시, 서버 메시지 영향 없음, 멤버 확인 캐시·실패 시 거부 (8개) |
| `judge_decisions_test59.py` | Decisions API 검수: PASS/FAIL 매핑, FAIL은 최종, 시간 초과·HTTP 500·키 없음·형식 오류·쿨다운 때 Gemma 대체, 실제 API 호출 1회 (8개) |
| `page_markdown_test55.py` | 페이지 받기·MarkItDown 변환(HTML·PDF)·정리, 저장·재시도·내부망 거부, 속도 제한, 단락 검색과 답변 블록, 로컬 답변 연결 (네트워크 모의, 8개) |
| `model_mention_test51.py` | AI 제품·모델 이름만 언급한 글의 노트 답변·리서치 대기열, 봇 자신을 향한 질문은 FORWARD, 자기 정체를 말하는 답 버리기 |
| `interject_followup_test58.py` | 짧은 후속 요청의 질문 복원(끼어들기·직접 호출), 답할 게 없으면 SKIP, 끄는 스위치, 작업 요청은 계속 FORWARD (8개) |
| `replay_followup58.py` | "다시 답해봐" 사례를 실제 FrogNano-4B-2609·Gemma 4 12B IT로 다시 돌림 (임시 저장소, 게시·대기열 추가 없음) |
| `interject_note_test50.py` | 끼어들기의 노트 답변(LOCAL)·리서치 대기열(QUEUE)·정체성·스위치, 대기열 항목 답변과 오래된 항목 버리기, relay 게시 경로 |
| `interject_test48.py` | 끼어들기 조용한 건너뛰기, 처리 중인 직접 호출 수 세기와 건너뛰기, 끄는 스위치 |
| `interject_test47.py` | 끼어들기 판단(모의 모델), 대체 경로, 정체성 가드, 속도 제한, relay 쪽 이름 호출 시간 초과 |
| `interject_replay47.py` | 평가용 176개를 실제 코드 경로와 FrogNano-4B-2609로 다시 돌림 |
| `mention_prev_test47.py` | 질문 뒤 따로 보낸 멘션 (실제 사례 메시지, 읽기 전용), 웨이크 합치기 |
| `test_direct.py` | 직접 호출 경로 (오프라인) |
| `nudge_test61.py` | 내용 없는 재촉·후속 판별과 앞선 요청으로의 유효 질문 결정 |
| `code_req_test66.py` | 코드 요청 탐지(8개), 프론티어 사용 가능 여부 3가지, 라우팅, 대체 큐(모두 모의, 모델·디스코드·웹훅 호출 없음) |
| `code_req_test69.py` | 짧은 언어 + 코드 요청 규칙과 오탐, 후속 상속 ⓐ·ⓑ와 상속하지 않는 경우, 게이트 라우팅과 롤백 설정, 기록 크기 제한(8개, 모두 모의, 모델·디스코드·웹훅 호출 없음) |
| `image_pool_test70.py` | 이미지 FORWARD: 내려받은 이미지 경로 추출, 프롬프트의 경로 목록, 이미지를 볼 수 있는 모델만 선택, 첨부 인자, 볼 수 있는 모델이 없을 때 루틴 대체, 롤백 설정, 다운로드 실패 시 예전 동작(8개, 모의 실행, 모델·디스코드·웹훅 호출 없음) |
| `research_search_test71.py` | 리서치 검색 옵션: 둘째 모델 명령의 검색 인자와 위치, 답변 실행은 인자 없음, 끄면 답변과 동일, 첫째·셋째 모델은 변경 없음, 실행 함수 끝까지 전달(8개, 모의 실행, 모델·디스코드·웹훅 호출 없음) |
| `pool_test63.py`, `pool_test65.py` | 보조 프론티어 모델 풀의 선택·쿨다운·대체 경로(각 8개), 세 번째 모델의 출력·사용량 해석(가짜 실행 파일, 모델 호출 없음) |
| `ack_sched_test67.py` | 대기열 확인 답글 문구 선택·인식, 중복 항목은 확인 답글 없음, 정기 리서치 간격 읽기(모두 모의, 모델·디스코드 호출 없음) |
| `test_dbos_runtime.py` (프로젝트 루트) | DBOS 영속 파이프라인: 리서치 후속 답변·로컬 대체·페이지 변환 전체 흐름, 재시작 뒤 끝난 모델 단계를 다시 실행하지 않는 복구, 중복 전송 차단, 타임아웃 재시도, `concurrency=1` 직렬화 (7개, 임시 SQLite, 모델·디스코드 호출 없음) |
| `test_schemas.py` (프로젝트 루트) | msgspec 스키마 검증: 라이브 `gate_config.json` 통과와 파일과 같은 사전 반환, 오타 키일 때 마지막 정상 설정 유지와 수정 시각마다 한 번 기록, 타입 오류 거부·처음 기동 시 기본값 대체·깨진 JSON, DBOS 페이로드 검증·거부, JSONL 대기열 행 검증과 예전 행 호환 (5개, 임시 파일, 모델·디스코드 호출 없음) |
| `test_r2_notes.py` (프로젝트 루트) | 객체 저장소 노트 동기화: 경로 검사, SigV4 서명, pull/push/sync 수렴, fail-open, 0600 강제, 리서치 워커의 `R2_` 환경 변수 제거 (8개, 임시 폴더, 네트워크·모델·디스코드 호출 없음) |
| `test_api_server.py` (프로젝트 루트) | Chat Completions 호환 HTTP API: 인증, 모델 라우팅, `speedwagon` 외 모델 거부, 스트리밍, 웹 검색, 자동 제목 라우팅, CoT 지시·턴별 리마인더·`<think>\n` 프리필과 복원(중복 없음), `<think>` 기록, 스트리밍 대기 중 빈 `data:` 청크 없음(업스트림 HTTP 200 뒤 SSE 시작), Gemma 바쁨·실패 시 FrogNano 대체 답변, 400 오류 기록, 클라이언트 연결 끊김 시 중단, `/models` 별칭·단건 모델 조회·CORS 사전 요청 (모의 업스트림) |
| `test_discord_reasoning.py` (프로젝트 루트) | Discord 숨김 추론: `gate.strip_reasoning`의 닫힌·닫히지 않은·프리필·남은 태그 처리, `gate.reasoning_leak`, 노트 답변이 CoT 없이(thinking 끔, `<think>` 프리필·추론 지시 없음) 요청되고 FrogNano-4B-2609 요청 의도 분석이 프롬프트에 전달되는지, 추론 누출 시 게시 차단, 공개 API CoT 방식 유지 (15개) |
| `test_serpapi_search.py` (프로젝트 루트) | 복수의 검색엔진 failover: 결과 정규화와 캐시, 429·할당량 오류 뒤 15분 쿨다운, 500·시간 초과·깨진 JSON·키 없음에서 무시, 키 노출 없음, fallback·merge 모드, 키 파일 0600과 저장소 갱신, 리서치 워커의 `SERPAPI` 환경 변수 제거 (8개, 임시 폴더, 네트워크·모델·디스코드 호출 없음) |
| `test_user_urls.py` (프로젝트 루트) | 사용자가 적은 URL: 추출·끝 문장부호 정리, 내부·사설 주소와 Discord CDN 제외, 저장과 기존 제목 유지, Discord 로컬 답변·API 재활용 |
| `test_gemma_busy_followup.py` (프로젝트 루트) | Gemma 4 12B IT 바쁨 판단(프로세스 안 잠금, `/slots`의 `is_processing`, 오류 시 바쁘지 않음), 직접 호출 + 바쁨 → FrogNano 빠른 답과 후속 예약, 한가하면 평소 Gemma 답 한 번, 끼어들기는 두 번 답하지 않음, FrogNano 실패 시 평소 대기, 후속 답 SKIP·중복·대기 초과 시 게시 안 함, 메시지별 한 번 예약, 대기열 가득 참, 설정 끔 (모델·Discord 모의, 25개) |
| `test_preliminary_ack.py` (프로젝트 루트) | FrogNano 예비 답변: 정상 생성, 약속 문장 보충, 시간 초과·빈 출력·정체성 누출·추론만 있음·FrogNano 바쁨·설정 끔·정체성 질문 → 기존 확인 문구, ID 기록, relay QUEUE·FORWARD 연결, 대기열 등록 수정, `reply.py`·프론티어 풀의 예비 답변 제외, 영어 예비 답변(영어 지침·영어 약속 문장 보충·영어 약속 표현 인식, 이미지 첨부 영어 호출, 시간 초과·빈 출력·한국어 섞임·정체성 누출·FrogNano 바쁨 → 영어 확인 문구, 한국어 동작 유지, relay QUEUE·FORWARD의 영어 제외 제거) (32개) |
| `test_d1_r2_cache.py` (프로젝트 루트) | D1·R2 동기화, 3단계 캐시, 콜드스타트 복원, R2 페이지 온디맨드 받기와 로컬 캐시 상한 (6개, 모의 D1·R2, 외부 네트워크 호출 없음) |
| `test_relay_lock.py` (프로젝트 루트) | `relay.py` 단일 인스턴스 락: 첫 획득과 PID 기록, 다른 프로세스가 락을 쥔 동안 거부, 해제 뒤 재획득 (4개, 임시 디렉터리, 디스코드 연결 없음) |

작업 유형 평가에는 실제 메시지에 사람이 정답을 단 데이터셋을 써요(규칙 방식 78% → 작업 유형 모델+강한 규칙 방식 96%, 총 127건. 실제 작업 요청을 리서치로 잘못 보낸 건 44건 중 9건 → 1건).

## 롤백 / Rollback

두 가지 방법이 있어요.
1. **설정 플래그** (재시작 불필요): 아래 표.
2. **git 이력에서 복원(2026-12-19부터):** 코드는 git으로 관리해요. 이전 상태로 되돌리려면 `git log`로 해당 커밋을 찾아 그 커밋의 파일을 꺼내고(`git checkout <커밋> -- <파일>`) relay를 재시작해요. 예전 백업 파일은 더 이상 작업 폴더에 없어요.

| 플래그 (`gate_config.json`) | 끄면 |
|---|---|
| `enabled` | gate 전체 우회 — 예전처럼 모든 웨이크 전달 |
| `model_gate` | 규칙만 사용, 나머지는 FORWARD |
| `local_reply`, `local_reply_notes`, `local_social_banter` | 로컬 답변 / 노트 답변 / 잡담·정체성 농담 |
| `work_type_model` | 작업 유형을 규칙으로만 판단 |
| `research_queue` | 새 대기열 항목 없음 (열린 항목은 끝까지 처리) |
| `research_backend` | `local`(기본): 리서치 웨이크가 이 서버의 보조 프론티어 모델 작업을 실행. `webhook`이면 예전 웹훅 방식(호스팅 리서치 루틴은 삭제돼서 쓰지 않음) |
| `note_answer_intent`, `note_answer_context_msgs` | 의도 확인 / 대화 맥락 |
| `reply_target_context`, `identity_guard` | 답장 대상 해석 / 정체성 라우팅 (출력 가드는 유지) |
| `model_mention_note_answer` | AI 제품·모델 이름만 언급한 글을 노트 답변 → 리서치 경로로 보냄 (끄면 예전 하드 규칙으로 무조건 FORWARD) |
| `mention_only_reply_target`, `research_followup_skip_answered` | 멘션만 있는 답장 해석 / 후속 답변 중복 방지 |
| `name_call`, `wake_brief`, `research_wake` | 이름 호출 / 브리프 / 리서치 웨이크 |
| `name_call_rule_fallback` | 이름 호출 모델이 실패하면 규칙으로 판단 (끄면 "부르지 않음"으로 처리) |
| `page_markdown_prefetch_top_n`, `judge_reuse_prefix` | 답변 전 상위 페이지 변환 개수(0이면 끔) / Gemma 대체 판정이 답변 대화를 이어받기(false면 별도 판정 프롬프트) |
| `local_first`, `frognano_search_queries`, `search_enabled` | 로컬 우선 답변(끄면 노트만 쓰는 예전 경로, 나머지는 FORWARD) / 작업 유형 호출에서 검색어 받기 / Perplexity Search API 호출 (`search_*` 한도는 [knowledge-and-research](knowledge-and-research.md)) |
| `link_research_first`, `fact_rule_research_first` | 링크 + 질문을 곧바로 리서치로 / 숫자·최신 정보 질문을 먼저 리서치로 (끄면 예전 동작) |
| `dm_enabled`, `dm_allowed_guild`, `dm_rate_per_user_per_hour`, `dm_rate_per_user_per_10min`, `dm_rate_global_per_hour`, `dm_member_cache_s` | 1:1 DM 받기(false면 예전처럼 DM 무시) / 허용 서버(`watch` 또는 서버 id) / 사용자당 시간당·10분당 / 전체 시간당 한도 / 멤버 확인 캐시 초 |
| `judge_backend`, `judge_decisions_model`, `judge_decisions_timeout_s`, `judge_decisions_cooldown_s`, `judge_decisions_fail_threshold` | 검수 백엔드(`decisions` = Perplexity Decisions API, `gemma` = Gemma 4 12B IT만), 모델(`pplx-decider-v1.3`), 시간 제한 3.5초, 실패 뒤 Gemma 직행 60초, FAIL 확률 기준 0.5. API를 쓸 수 없을 때만 Gemma로 돌아가요 |
| `page_markdown_enabled`, `page_markdown_context` | 검색 결과 페이지의 백그라운드 변환·축적 / 로컬 답변이 변환 본문 단락을 쓰기 (각각 끄려면 false, 나머지 한도는 [knowledge-and-research](knowledge-and-research.md#페이지-본문-변환-microsoft-markitdown)) |
| `interject_model` | 끼어들기를 FrogNano-4B-2609가 판단 (끄면 예전 정규식 빠른 경로). `interject_threshold`(0.7)로 기준값 조절 |
| `interject_rule_fallback` | 끼어들기 모델이 실패했을 때 true면 예전 정규식 규칙이 판단, false(지금 설정)면 조용히 건너뜀 |
| `interject_note_answer` | 끼어들기를 노트 답변 → 리서치 대기열 순으로 처리 (false면 예전처럼 항상 넘김). `interject_answer_lock_wait_s`(5)는 Gemma 4 12B IT를 기다리는 시간, `interject_queue_max_age_s`(1800)는 대기열 끼어들기의 유효 시간 |
| `interject_unanswerable_skip` | 끼어들기가 노트·로컬 우선·리서치 확인 뒤에도 답할 게 없으면 SKIP (false면 예전처럼 에이전트 시스템으로 넘김) |
| `followup_implicit_ref` | 봇이 답한 직후의 짧은 후속 지시를 그 질문에 대한 답장처럼 처리 (`followup_window_s` 300, `followup_question_window_s` 900) |
| `nudge_ctx_resolve` | "대답해줘"·"아직이야?"·"더 자세히 알려줘"·"왜?" 같은 내용 없는 재촉/후속 메시지를 같은 사람의 앞선 요청(또는 봇의 마지막 답의 질문)으로 바꿔 검색어·노트·검색·대기열에 사용 (`nudge_ctx_window_s` 1800, DM `nudge_ctx_window_dm_s` 14일, `nudge_ctx_max_between` 6, `nudge_ctx_fetch` 100) |
| `interject_skip_during_live` | 직접 호출·bot-followup 처리 중에는 끼어들기 모델을 부르지 않음 (끄려면 false) |
| `mention_only_prev_message` | 답장이 아닌 멘션만 있는 메시지가 바로 앞 질문을 넘겨받음 + 웨이크 합치기 |
| `allowed_guilds` | 메인 서버만 허용하는 목록으로 바꾸면 단일 서버 동작 |
| `code_request_frontier`, `code_request_local_fallback`, `code_request_fallback_max_age_s`, `routine_down_s` | 코드 요청을 프론티어 쪽으로 바로 보내기(false면 예전처럼 로컬 우선) / 전달 뒤 실패 시 로컬 대체 실행 / 대체 큐 항목 유효 시간(1800초) / 루틴 전달 실패 뒤 사용 불가로 보는 시간(300초) |
| `code_request_inherit`, `code_request_inherit_window_s` | 봇 답변에 이어진 후속을 코드 요청으로 이어받기(false면 끔) / 봇 답변과 후속 사이 허용 시간(900초) |
| `pool_image_forward`, `pool_image_engines` | 이미지 메시지를 이미지를 볼 수 있는 보조 프론티어 모델에게 보내기(false면 예전 동작) / 이미지를 볼 수 있는 모델 목록(비우면 이미지는 루틴으로) |
| `local_media_enabled` | 이미지·오디오·비디오 첨부를 로컬 Gemma 4 12B IT로 먼저 처리하기(true). false면 로컬 멀티미디어 처리를 끄고 프론티어 쪽으로 넘겨요. `schemas.py`의 msgspec이 검증하고, 재시작 없이 핫 리로드돼요 |
| `local_image_enabled`, `local_image_max_images`, `local_image_max_bytes`, `local_image_max_dim`, `local_image_timeout_s`, `local_image_max_chars` | 이미지 첨부를 로컬로 먼저 답하기(true) / 최대 3장 / 장당 10000000바이트(10 MB) / 긴 변 1024 / 제한 시간 140초 / 답 길이 900자. 형식은 `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp` |
| `local_audio_enabled`, `local_audio_max_files`, `local_audio_max_bytes`, `local_audio_max_duration_s`, `local_audio_timeout_s`, `local_audio_max_chars` | 오디오 첨부·음성 메시지를 로컬로 먼저 답하기(true) / 최대 2개 / 파일당 15000000바이트(15 MB) / 120초 / 제한 시간 140초 / 답 길이 900자. 형식은 `.wav`, `.mp3`, `.ogg`, `.oga`, `.opus`, `.m4a`, `.flac`, `.aac`이고 `ffmpeg`로 16 kHz 모노 WAV로 바꿔요 |
| `local_video_enabled`, `local_video_max_files`, `local_video_max_bytes`, `local_video_max_duration_s`, `local_video_max_frames`, `local_video_max_dim`, `local_video_extract_audio`, `local_video_download_timeout_s`, `local_video_max_tokens`, `local_video_timeout_s`, `local_video_lock_wait_s`, `local_video_max_chars` | 비디오 첨부를 로컬로 먼저 답하기(true) / 최대 1개 / 25000000바이트(25 MB) / 60초 / 대표 프레임 1–4장 / 최대 768 px / 음성 트랙 추출(true) / 내려받기 제한 20초 / 생성 1500토큰 / 제한 시간 140초 / 락 대기 15초 / 답 길이 900자. 형식은 `.mp4`, `.mov`, `.mkv`, `.webm`, `.avi`, `.m4v` |
| `pool_research_search_all` | 리서치 실행에서 보조 프론티어 모델의 검색 옵션을 모두 켜기(false면 예전 동작) |
| `deep_research_to_routine`, `deep_research_context_window_s` | 심층 조사·최신 정보 요청을 루틴으로 바로 보내기(false면 예전 동작) / 주제 힌트에 쓸 앞선 메시지의 시간 범위(900초) |
| `forward_backend`, `pool_engines`, `pool_*` | FORWARD를 풀 대신 곧바로 루틴 웹훅으로(`routine`) / 풀에서 모델 하나 빼기 / 선택·대기·시간 제한 값(아래 보조 프론티어 모델 풀 절) |
| `frognano_intent_to_gemma`, `frognano_intent_timeout_s`, `frognano_intent_max_tokens`, `frognano_intent_lock_s` | 로컬 답변 전에 FrogNano-4B-2609가 요청 의도를 한 문장으로 요약해 Gemma 4 12B IT에 노트와 함께 참고로 넘기기(기본 켜짐, false면 노트만) / 시간 제한(12초) / 최대 토큰(40) / FrogNano-4B-2609 잠금 대기(3초). 실패하면 노트만으로 답해요 (2026-12-19) |
| `research_queue_post_ack`, `research_queue_ack_interject`, `research_queue_ack_texts`, `research_scheduled_interval_s` | 대기열 확인 답글 켜기·끄기 / 끼어들기에도 확인 답글(기본 false) / 확인 답글 문구 14개 목록 / 정기 리서치 간격(초, 2700, 매 회 다시 읽음) |
| `r2_notes_enabled`, `r2_account_id`, `r2_bucket`, `r2_prefix`, `r2_kv_vault`, `r2_kv_access_key_secret`, `r2_kv_secret_key_secret`, `r2_timeout_s` | 객체 저장소 노트 동기화 켜기(false면 로컬 `knowledge/`만 씀) / 계정·버킷·접두사·비밀 저장소 이름(값은 문서에 두지 않음) / 요청 제한 시간(20초) |
| `serpapi_enabled`, `serpapi_kv_vault`, `serpapi_kv_secret`, `serpapi_engine`, `serpapi_timeout_s`, `serpapi_cooldown_s`, `serpapi_mode`, `serpapi_hl`, `serpapi_gl` | 복수의 검색엔진 failover 켜기(false면 Perplexity Search API만 씀) / 비밀 저장소·비밀 이름(값은 문서에 두지 않음) / 설정된 검색 엔진 / 제한 시간(10초) / 429·할당량·인증 오류 뒤 쿨다운(900초) / `fallback`(기본) 또는 `merge` / 언어·국가(빈 값이면 보내지 않음) |

Gemma 4 12B IT 서버 끄기: 표식 파일을 만들고 8092 서버를 종료해요. 그 사이 노트 답변·잡담 답변은 FORWARD로 가요.

## 버전 이력 / History (2026-12)

기능은 소유자의 요청에 따라 차례로 추가됐어요. 2026-12-19부터 변경 이력은 git 커밋으로 남겨요.

Git으로 옮기기 전의 백업 번호로 남긴 변경은 코드 저장소를 Git으로 옮길 때 커밋 이력으로 복원했어요.

| 날짜 / 단계 | 내용 |
|---|---|
| 2026-12-11 · 초기 구성 | 로컬 모델 웨이크 게이트(FrogNano-4B-2609), 신호 기반 리서치 웨이크 / 이름 호출 판단 (멘션 없이 이름으로 부르기) / 웨이크 브리프 (노트 발췌를 답변 루틴에 전달) / FrogNano-4B-2609 + Gemma 4 12B IT 분리: 빠른 판단은 FrogNano-4B-2609, 답변·검수는 Gemma 4 12B IT / 작업 요청은 로컬 답변 제외, 목록·정보 요청 로컬 답변, 목록 감지 확대 / 노트 검색 개선 (요청 문구 제거, 별칭, 약어 가중치) / 리서치 대기열: 로컬 모델이 답하고 루틴은 리서치만. 확인 답글 기본 끔 / 잡담·정체성 질문 로컬 답변 / "정리/추천해줘"는 작업 요청에서 제외 / 대화 맥락 + 의도 확인 단계 / 답장 대상을 질문으로 사용, 정체성 가드와 출력 가드 / 여러 서버 허용(직접 호출·답장만), 서버 식별 로깅 / FrogNano-4B-2609가 작업 유형(WORK/RESEARCH) 판단 + 강한 규칙 |
| 2026-12-11 · 답장·이름 호출·끼어들기 판단 | 멘션만 있는 답장은 답장 대상을 질문으로 / 이미 답했으면 리서치 후속 답변과 넘기기를 건너뜀 / 이름 호출 모델이 실패하면 규칙으로 판단 / 끼어들기를 FrogNano-4B-2609가 판단 / relay 쪽 이름 호출 시간 초과도 규칙으로 판단 / 질문 뒤 따로 보낸 멘션은 앞 질문으로 한 번만 답함 |
| 2026-12-11 · 끼어들기 안정화 | 끼어들기는 모델이 실패하면 조용히 건너뜀 / 직접 호출 처리 중에는 끼어들기 모델을 부르지 않음 / 두 모델의 스레드를 코어 수 안으로 조정 |
| 2026-12-11 · 끼어들기 노트·대기열 | 끼어들기도 노트 답변 → 리서치 대기열 → 답 순서로 처리 / 30분 지난 대기열 끼어들기는 버림 |
| 2026-12-12 · AI 제품·모델 이름 언급 | AI 제품·모델 이름만 언급한 글도 노트 답변 → 리서치 대기열 → 답 순서로 처리 / 봇 자신을 향한 질문은 그대로 FORWARD / 자기 정체를 말하는 답은 버림 |
| 2026-12-12 · 링크 먼저 리서치 | 링크가 있는 질문·요청은 노트 검색 없이 바로 리서치 대기열 → 링크 읽고 노트 반영 → 로컬 답변 / 봇 자신·작업·레포 수정 요청은 그대로 FORWARD |
| 2026-12-12 · 숫자·최신 정보 질문 | 숫자·최신 정보·버전 하드 규칙에 걸린 질문·요청은 쓸 만한 노트가 없으면 리서치 대기열 → 조사 후 로컬 답변 / "알고 싶어·궁금" 같은 표현도 요청으로 인정 / 강한 노트가 있으면 그대로 로컬 노트 답변 |
| 2026-12-12 · 로컬 우선 답변 | 로컬 우선 답변: 작업 요청만 루틴이 답하고 나머지는 Gemma 4 12B IT가 노트 + Perplexity Search API 결과(축적 검색 저장소)로 답변, FrogNano-4B-2609가 작업 유형 호출에서 검색어도 작성 |
| 2026-12-12 · 페이지 본문 | Search API 결과 페이지를 받아 MarkItDown으로 Markdown 변환·축적(백그라운드), 로컬 답변과 리서치 작업 명령(search_store.py pages / page)이 본문 단락 사용 |
| 2026-12-12 · 답변 품질·노트 선택·속도 | 상위 3개 검색 결과 페이지를 답변 전에 변환 / 질문의 고유 이름이 없는 노트는 고르지 않음 / 검수 프롬프트 캐시 재사용·Gemma 4 12B IT -tb 8·FrogNano-4B-2609 캐시 640MB로 답변 시간 단축 |
| 2026-12-12 · 게이트웨이 멈춤 감시 | 게이트웨이 멈춤 감시(loop_watch): 루프 막힘과 상자 정지를 구분해 기록 |
| 2026-12-12 · 끼어들기 경로 통일 | 끼어들기도 다른 경로와 같은 순서(노트 답변 → 로컬 우선 → 리서치 대기열)로 처리, 답할 게 없으면 조용히 SKIP / "다시 답해봐" 같은 후속 지시는 직전 질문과 봇의 이전 답을 맥락으로 사용 |
| 2026-12-12 · 판정 API | 노트·검색 답변의 판정을 Perplexity Decisions API(`pplx-decider-v1.3`)로 옮김(약 15초 → 0.2–0.3초). API를 쓸 수 없을 때만 Gemma 4 12B IT 판정으로 돌아가고, 실패 뒤 60초는 바로 Gemma를 써요. 롤백: `judge_backend`를 `gemma`로 |
| 2026-12-12 · 1:1 DM | 1:1 DM: 메인 서버 멤버만 직접 멘션처럼 처리(`dm_messages` intent, 멤버 REST 확인, 한도). 롤백: `dm_enabled`를 false로 |
| 2026-12-12 · 내용 없는 재촉·후속 | 내용 없는 재촉·후속 메시지("대답해줘", "더 자세히", "왜?")는 같은 사람의 앞선 요청을 유효 질문으로 써서 검색어 생성·노트 선택·검색·대기열에 적용 |
| 2026-12-12 · 리서치 이전 | 리서치를 보조 프론티어 모델로 이전: 신호·대기열 웨이크는 `run.py signal`을 백그라운드로 실행, 45분 갱신은 `scheduler.sh`(watchdog가 유지) → `run.py scheduled`(할 일 없으면 모델 호출 없음). 한 번에 하나, 실행 중 웨이크는 합쳐서 재실행, 시간 제한 15/10분. 롤백: `research_backend`를 `webhook`으로(호스팅 루틴이 다시 있을 때만) |
| 2026-12-12 · 보조 프론티어 모델 풀 | 보조 프론티어 모델 풀(`frontier/pool.py`): 리서치와 FORWARD 작업을 사용량 여유가 있는 보조 프론티어 모델이 맡고, 여유가 없거나 게시 전에 실패하면 답변 루틴 웹훅으로 넘김(게시 여부 확인으로 이중 답변 방지) / 게이트 로그에 `forward_via`. 롤백: `forward_backend`를 `routine`으로 / 두 번째 보조 프론티어 모델이 승인 없이, 샌드박스 없는 전체 접근과 실시간 웹 검색으로 돌게 함 / 세 번째 보조 프론티어 모델 추가(선호 순서 맨 뒤, 사용량 조회 명령의 주간 한도 남은 비율로 여유 계산, 읽지 못하면 여유 미상으로 뒤에 둠, 쿨다운 규칙은 같음) / `tmp/pool_test65.py`. 롤백: `pool_engines`에서 그 항목만 삭제 |
| 2026-12-12 · 코드 요청 | 코드 요청(예시·구현·스니펫·코드 작성)은 로컬 답변을 건너뛰고 곧바로 프론티어 쪽(보조 프론티어 모델 풀 → 답변 루틴)으로 FORWARD / 프론티어를 못 쓸 때(여유 있는 모델도 루틴 전달도 없음, 또는 전달 뒤 모두 실패)만 로컬 경로 / 게이트 로그에 `code_request` 기록. 롤백: `code_request_frontier`를 false로 / 코드 요청 라우팅 보강: 짧은 "언어 + … + 코드/예제" 요청도 코드 요청으로 인식(오탐 방지: 명사로 끝나고 40자 이하일 때만) / 봇 답변에 이어진 후속은 부모 메시지가 코드 요청이었거나 봇 답변이 프론티어 쪽에서 나왔으면 코드 요청으로 이어받아 프론티어로 보냄(출처 기록 `reply-origin.json`, 최대 300건, 이유는 gate-log에 "inherited from parent ...") / `tmp/code_req_test69.py`. 롤백: `code_request_inherit`를 false로(짧은 요청 규칙은 git 이력에서 `code_request.py` 복원) |
| 2026-12-12 · 정기 리서치 45분·확인 답글 | 정기 리서치 간격을 15분에서 45분으로 변경(`scheduler.sh`가 매 회 `research_scheduled_interval_s`를 읽음, 기본 2700초) / 리서치 대기열에 넣을 때 확인 답글을 다시 켬(`research_queue_post_ack` true), 문구는 `research_queue_ack_texts` 14개 중 무작위(중복 항목은 확인 답글 없음), 모든 문구와 예전 문구를 확인 답글로 인식. 롤백: `research_queue_post_ack`를 false로, `research_scheduled_interval_s`를 900으로(다음 대기부터) / 끼어들기는 리서치 대기열에 들어가도 확인 답글을 달지 않음(`research_queue_ack_interject` false) / 정기 리서치 지침 문구를 45분으로 맞춤. 롤백: `research_queue_ack_interject`를 true로 |
| 2026-12-13 · 이미지 메시지 | 이미지 메시지는 보조 프론티어 모델이 이미지를 직접 보고 판단(프롬프트에 경로 목록과 열어 보라는 지시, 모델별 전달 방식, `pool_image_engines`에 있는 모델만 선택, 하나도 못 쓰면 루틴, dispatch-log에 `images`) / 세 모델 모두 시험 그림 판독 통과 / `tmp/image_pool_test70.py`. 롤백: `pool_image_forward`를 false로(또는 git 이력에서 `frontier/pool.py` 복원) |
| 2026-12-13 · 리서치 검색 옵션 | 리서치 실행(`research-*`)에서 보조 프론티어 모델의 검색 옵션을 모두 켬: 둘째 모델에 실시간 검색을 명시하고 검색 컨텍스트 크기를 high로(실행 인자), 첫째·셋째 모델은 검색 도구가 이미 모두 켜져 있어 변경 없음 / 답변 실행은 그대로 / `tmp/research_search_test71.py`. 롤백: `pool_research_search_all`을 false로(또는 git 이력에서 `frontier/pool.py` 복원, relay 재시작 불필요) |
| 2026-12-13 · 심층 조사 | 심층 조사·최신 정보 요청은 루틴으로 바로 전달: 새 규칙 파일 `deep_research.py`(정규식, 모델 호출 없음), gate가 노트 답변·분류·대기열·보조 프론티어 모델을 건너뛰고 FORWARD, relay가 페이로드에 `deep_research`·주제 힌트·신호 "deep-research" 추가, 루틴 전달 실패 때만 보조 프론티어 모델로 대체 / gate 로그 행에 `deep_research` / `tmp/deep_research_test72.py` / 롤백: `deep_research_to_routine`을 false로(재시작 불필요) 또는 git 이력에서 `gate.py`, `relay.py` 복원 후 relay 재시작 / 심층 조사 인식 넓힘: "심층 조사/심층조사/심층 리서치/딥 리서치/deep research"가 있으면 뒤 표현과 상관없이 인식, 부정이 붙으면 제외. "깊게/깊이 파 줘·파달라·파서 알려줘", "깊게 찾아 달라" 같은 요청 추가 / `deep_research.py`만 변경 / `tmp/deep_research_test72.py` 탐지 목록 확장(8개 유지) / 롤백: git 이력에서 `deep_research.py` 복원 후 relay 재시작, 또는 `deep_research_to_routine`을 false로. 2026-12-13 12:56 KST 저장된 답변 루틴 지침에 심층 조사 웨이크(페이로드 "deep_research": true) 전용 절 추가: 노트는 출발점으로만 쓰고 웹에서 직접 조사, 한국어·영어로 새로 여러 번 검색하고 1차 출처·날짜 확인과 두 곳 이상 교차 확인, 원래 메시지에 답장 하나(5–6문장 또는 짧은 목록, 미확인 내용 표시), 오래 쓸 만한 기술 내용은 선택적으로 노트와 research-log에 기록 |
| 2026-12-13 · 답변 언어 | 영어 메시지에는 영어로 답함: `lang.py`가 답변 언어를 정하고(모델 호출 없음), 영어 메시지는 한국어 전용인 노트·로컬 우선·리서치 대기열 답변을 건너뛰고, 잡담 답변·대기열 확인 답글·응답 불가 안내·FORWARD 답변은 영어로 나감 ([message-flow](message-flow.md)의 "답변 언어") |
| 2026-12-13 · 봇 수정 요청 | 소유자의 봇 수정 요청을 보조 프론티어 모델이 처리: 게이트가 소유자가 보낸 봇 수정 요청("봇/냥미네이터/게이트/릴레이 … 고쳐줘·바꿔줘")을 `selfmod.py` 러너로 넘김. 러너가 스냅샷 → 수정 → 검사·테스트 → 릴레이 재시작 → READY 확인을 하고, 실패하면 자동으로 되돌림. `gate_config.json` `selfmod_enabled`로 켜고 끔 / 봇 수정이 검사·재시작까지 통과하면 러너가 변경 내용(요청, 요약, 파일, 테스트, diff 경로)을 루틴으로 보냄(`selfmod_report_routine`). 루틴은 디스코드에 게시하지 않고 `knowledge/bot-changes.md`에 맥락을 남기고 이 문서를 갱신해 푸시함. 수정 엔진은 문서를 직접 고치지 않음. / 루틴 웹훅 비밀값을 클라우드 비밀 저장소(Key Vault)에서 읽음: `routine_webhook.secret()`이 메모리에만 1시간 캐시하고, 401·403이면 한 번 다시 읽어 재시도함. 저장소에 닿지 않으면 기존 환경 변수를 씀. |
| 2026-12-14 · 노트 답변 주제 우선 | 노트 답변이 질문 주제를 먼저 따름(소유자 봇 수정 요청): `kb_answer.py` 답변 지침에 "[메모]가 질문에서 묻는 제품·주제와 다르면 쓰지 않고, 핵심에 답할 근거가 없으면 SKIP"을 추가. 되돌리기: git 이력에서 `kb_answer.py` 복원 후 relay 재시작 |
| 2026-12-14 · 재시작 후 환경 복원 | 박스 재시작 뒤 환경 자동 복원: 재시작으로 relay 가상환경과 `/usr/local/bin`의 보조 프론티어 모델 실행 파일 링크가 사라져 relay가 뜨지 못하고 봇 수정 요청이 "엔진 없음"으로 끝난 일을 계기로, `watchdog.sh`가 relay를 띄우기 직전 `ensure-env.sh`를 실행함 / 클라우드 CLI(Key Vault 읽기용)도 복원 대상에 추가: 재시작에도 남는 홈 폴더 가상환경에 설치하고 `/usr/local/bin` 링크를 매번 확인함 |
| 2026-12-14 · 문서 첨부 | 문서 첨부를 로컬 답변 경로로 처리(소유자 봇 수정 요청, selfmod 20261214-125910): 예전에는 이미지만 셌고 PDF 같은 문서는 게이트에 보이지 않아, 로컬 답변이 문서 없이 실패한 뒤 리서치 대기열을 거쳐 루틴이 파일을 직접 읽었음(2026-12-14 12:43 KST 요청은 답까지 약 2.5분). 이제 직접 호출·bot-followup에 붙은 문서(또는 답장 대상 메시지의 문서)를 새 `doc_attach.py`가 MarkItDown으로 변환하고, 문서 발췌 + 문서 제목 기반 외부 검색 + 노트를 Gemma 4 12B IT에 넣어 답함. 변환·로컬 답변이 안 되면 예전처럼 루틴으로 넘김. `gate_config.json` `doc_local_answer`로 켜고 끔. 알려진 점: 재구축된 가상환경에 PDF·DOCX·PPTX 변환 모듈이 빠져 있어 `venv/bin/pip install 'markitdown[pdf,docx,pptx]==0.1.10'`을 한 번 실행하기 전까지 PDF는 루틴으로 감(`requirements.txt`는 수정됨) / 문서 질문도 리서치 대기열을 거침(소유자 봇 수정 요청, selfmod 20261214-130806): 처음에는 로컬로 답하지 못한 문서 질문이 리서치 대기열을 건너뛰고 바로 루틴으로 넘어갔음. 이제 `gate.py`의 `doc_queue_plan()`이 첨부 URL을 링크 리서치처럼 리서치 대기열에 넣고, 노트가 생기면 Gemma 4 12B IT가 로컬로 답하며, 안 되면 예전처럼 루틴으로 넘김. 작업 요청, 봇 자신에 대한 질문, 영어 메시지, 대기열 꺼짐·가득 참, 로컬 답변 횟수 제한은 그대로 루틴행. `gate_config.json` `doc_research_queue`로 켜고 끔. 되돌리기: git 이력에서 변경 전 파일 복원 |
| 2026-12-14 · 의존성 설치 | 봇 수정 중 빠진 의존성을 루틴이 설치: 보조 프론티어 모델은 패키지를 직접 설치하지 않고 결과의 `needs_install`에 적은 뒤 `requirements.txt`(pip, 버전 고정)나 `system-packages.txt`(apt)에 추가해요. 러너가 이를 루틴 보고에 실어 보내면 루틴이 venv에는 PyPI 패키지만, 시스템에는 기본 저장소의 apt 패키지만 설치하고 relay를 재시작해요. `ensure-env.sh`는 `requirements.txt`가 바뀌면 다시 설치하고, `system-packages.txt`에서 빠진 패키지를 재설치해요. 같은 날 문서 변환 모듈(PDF·DOCX·PPTX)도 설치했어요 |
| 2026-12-19 · git 전환 | 백업 방식의 버전 관리를 git으로 옮김(비공개 저장소). 원본 백업 파일은 저장소 밖 아카이브에 보관하고, 되돌렸던 시도의 백업은 이력에 넣지 않음. 코드에 직접 적혀 있던 웹훅 URL은 추적하지 않는 로컬 설정 파일(`.webhook_urls.json`, 권한 600)로 분리하고, 과거 이력에서도 가림. `selfmod.py`는 스냅샷 대신 git으로 기준 커밋을 기록하고, 검증을 통과한 변경을 커밋해 푸시하며, 실패하면 git으로 되돌림. 테스트는 `venv/bin/python`으로 실행함 |
| 2026-12-19 · 요청 의도 분석 | 로컬 답변 경로에서 FrogNano-4B-2609가 질문자가 실제로 알고 싶은 것과 핵심 기술 문제를 한 문장으로 요약하고, Gemma 4 12B IT 노트 답변 프롬프트에 노트와 함께 `[요청 의도 분석 (참고용)]`으로 넘김(소유자 요청). 코딩·소프트웨어 질문의 초점을 잡는 참고용이고 사실은 계속 노트·검색 발췌에 근거함. 리서치 대기열 항목에는 `intent_hint`로 저장해 리서치 뒤 답변에도 전달함. 시간 초과·오류·바쁨이면 노트만으로 답함. 게이트 로그에 `intent_hint` 기록. `gate_config.json` `frognano_intent_to_gemma`로 켜고 끔. 되돌리기: git revert |
| 2026-12-19 · 게이트 모델 비교 | 로컬 게이트 모델 후보 Nanbeige4.3-3B Q4_K_M과 OpenFrogNano-4B Q4_K_M을 FrogNano-4B-2609와 비교함. 둘 다 라이브 `llama-server`에서 읽히지 않았고, Nanbeige4.3-3B는 느리고 출력 품질이 떨어졌으며 OpenFrogNano-4B는 품질은 비슷하지만 문법 제약이 붙은 작업에서 3–6배 느리고 메모리를 더 씀. FrogNano-4B-2609 유지 ("로컬 게이트 모델 비교" 절) |
| 2026-12-20 · DBOS 영속 백그라운드 파이프라인 | 오래 걸리거나 재시작 때 잃으면 아까운 백그라운드 파이프라인 세 개(리서치 대기열의 트리거·후속 답변·타임아웃 전달, 코드 요청 로컬 대체, 페이지 본문 변환)를 relay와 같은 asyncio 루프에서 도는 DBOS 3.9.0(SQLite 모드, `dbos_runtime.py`)으로 옮김. 상태는 `dbos_system.sqlite`, 중복 전송 방지는 WAL 모드 `dbos_delivered.sqlite`에 두고 검색 저장소와 분리함. 워크플로는 JSON만 주고받고(`PORTABLE`), 큐는 `concurrency=1`, 복구 시도는 최대 3회. Gemma 4 12B IT 후속 답변 생성은 단계로 저장되어 재시작 뒤 다시 만들지 않음. 페이지 변환은 데몬 스레드 대신 30초 구간으로 묶은 DBOS 큐가 `nice -n 10` 별도 프로세스로 실행하고, 외부 리서치 작업과의 JSONL 약속은 그대로 둠. 실시간 수신·게이트, llama.cpp 직접 호출, 리서치 신호 루프, 분리 실행 프로세스와 워치독은 DBOS 밖에 그대로 둠. 테스트 `test_dbos_runtime.py` 7개 통과 ([architecture](architecture.md)의 "영속 백그라운드 파이프라인" 절) |
| 2026-12-20 · msgspec 스키마 검증 | `msgspec==0.23.0`을 추가하고 `schemas.py`로 `gate_config.json`과 모듈 사이 JSON을 검증함. `GateConfig`(유효한 키 191개, 모르는 키 거부)가 키 오타·타입 오류·깨진 JSON을 읽는 시점에 잡고, 오류는 파일 수정 시각마다 한 번 기록하며 마지막으로 정상 읽은 설정(처음 기동이면 모듈 기본값)을 유지함. 돌려주는 값은 파일에 있는 키만 담은 보통 사전이라 호출하는 쪽의 기본값은 그대로 동작함. `gate.config()`, `search_store.cfg()`(`page_markdown` 포함), `frontier/pool.py`, `selfmod.py`, `research/run.py`, `reply.py`, `routine_webhook.py`, `watchdog-routine-check.py`에 연결함. DBOS 워크플로 페이로드 다섯 개는 큐에 넣을 때 엄격하게 검증하되 맞지 않으면 경고만 남기고 넘겨 답변을 버리지 않음. JSONL 대기열 레코드(`ResearchQueueItem`, `ResearchDoneRow`, `LocalFallbackItem`)는 예전 행과의 호환을 위해 추가 필드를 허용하고 깨진 행은 건너뜀. msgspec이 없는 시스템 `python3`로 도는 분리 실행 스크립트는 표준 `json`으로 읽음. 테스트 `test_schemas.py` 5개 통과 ([architecture](architecture.md)의 "설정·페이로드 스키마 검증" 절) |
| 2026-12-20 · 로컬 멀티모달(이미지·오디오) | 직접 호출·후속의 이미지 첨부와 오디오 첨부(음성 메시지 포함)를 멀티모달 프로젝터를 올린 로컬 Gemma 4 12B IT(:8092)가 먼저 보고 듣고 답함. 실패하거나 도구 작업 요청이면 보조 프론티어 모델 풀, 그다음 답변 루틴으로 넘어감. 새 모듈 `image_local.py`, `audio_local.py`, 설정 `local_image_*`·`local_audio_*`, 테스트 `test_image_local.py`·`test_audio_local.py`. 같은 날 로컬 모델 처리 중 "입력 중" 표시(`typing_loop.py`)와 `/swapfile` 자동 켜기(`ensure-env.sh`)도 추가함 |
| 2026-12-20 · 로컬 멀티미디어 통합(이미지·오디오·비디오) | `media_local.py`가 디스코드 이미지, 오디오(음성 메시지 포함), 비디오 첨부의 로컬 이해를 한곳에서 맡아, `--mmproj`로 기동하고 비전·오디오 입력을 켠 로컬 Gemma 4 12B IT(:8092)에 한 번의 멀티모달 호출로 보냄. `image_local.py`와 `audio_local.py`는 `media_local.py`를 다시 내보내는 얇은 호환 모듈로 남음. 적용 대상은 봇을 부르는 실시간 메시지(`direct` / `bot-followup`)와 답장·멘션만 있는 답장이 가리키는 메시지이고, 로컬 처리 동안 참조 수로 관리하는 "입력 중" 표시를 유지함. 실패하면 `(None, info)`를 돌려주고 `gate.py`가 보조 프론티어 모델 풀, 그다음 루틴으로 넘김. 도구 작업이 필요한 요청은 예전처럼 프론티어 쪽. 설정 `local_media_enabled`와 형식별 `local_image_*`·`local_audio_*`·`local_video_*`는 `schemas.py`의 msgspec이 검증하고 재시작 없이 핫 리로드됨 |
| 2026-12-20 · 객체 저장소 노트 동기화 | 연구 노트(`knowledge/`)를 S3 호환 객체 저장소(Cloudflare R2)와 맞춤. 새 모듈 `r2_notes.py`는 추가 패키지 없이 AWS SigV4로 서명하고, 로컬 `knowledge/`는 BM25 검색 캐시로 둠. 접근 키는 클라우드 비밀 저장소(Key Vault)에서 읽어 메모리에만 1시간 두고, 실패하면 5분 뒤 다시 시도하며, 환경 변수나 권한 0600 로컬 파일로 대체함. relay는 기동 때 백그라운드로 `pull()`하고, 리서치 작업은 실행 전 `pull()`·실행 뒤 `push()`하며 `runs.jsonl`에 `r2_pulled` / `r2_pushed`를 남김. MD5 ETag 비교, 원격이 더 새로울 때만 받기, 원자적 파일 교체, `.r2-sync.lock`, 점 파일·경로 탈출 건너뛰기, fail-open. `ensure-env.sh`는 `knowledge/` 폴더를 만듦. 설정 `r2_notes_enabled`와 `r2_*`는 `schemas.py`가 검증함. 테스트 `test_r2_notes.py` 8개. 롤백: `r2_notes_enabled`를 false로 |
| 2026-12-20 · Chat Completions 호환 HTTP API 및 Cloudflare Tunnel | `api_server.py`를 추가해 `127.0.0.1:8093`에서 `GET /health`, `GET /v1/models`, `POST /v1/chat/completions`(논스트리밍·SSE 스트리밍)을 제공함. `speedwagon`(로컬 BM25 `kb.build_brief` 주입 + Gemma 4 12B IT), `gemma-4-12b-it`, `frognano-4b-2609` 모델을 지원하며 Bearer API 키는 저장소 밖 권한 `0600` 파일 `~/.config/discord-relay/api.key`에서 읽어 `hmac.compare_digest`로 검증하고 권한이 `0600`보다 느슨하면 거부·mtime 변경 시 자동 재로드함. `cloudflared`(`/usr/local/bin/cloudflared`, `--protocol http2`, `--token-file ~/.config/discord-relay/cloudflared-<name>.token`)로 원격 관리 Cloudflare Tunnel에 연결하고 `watchdog.sh`·`start.sh`가 두 프로세스를 자동 감시·복구함. `GateConfig`의 유효한 설정 키는 239개에서 245개가 됨(`api_server_*` 6개). 테스트 `test_api_server.py` 7개. 롤백: `api_server_enabled`를 false로 |
| 2026-12-20 · 복수의 검색엔진 failover | `search_store.py`에 보조 검색 제공자(설정된 검색 엔진 `serpapi_engine`)를 추가해 복수의 검색엔진 failover를 넣음. 기본 `serpapi_mode` `"fallback"`에서는 Perplexity 키가 없거나 호출이 실패하거나 결과가 비었을 때만 부르고, `"merge"`이면 두 결과를 URL 기준으로 합침. `organic_results`를 기존 검색 결과 형식으로 바꿔 같은 SQLite 캐시·저장소에 넣음. HTTP 429·401·403·5xx, JSON `"error"`(할당량 등), 시간 초과, 네트워크 오류, 깨진 JSON, 키 없음은 조용히 무시하고(fail-open), 401·403·429나 할당량·인증 오류 뒤에는 메모리에 `serpapi_cooldown_s`(900초, 15분) 쿨다운을 둠. 키는 클라우드 비밀 저장소(Key Vault)에서 읽어 저장소 밖 권한 0600 파일 `~/.config/discord-relay/serpapi.key`와 메모리에 두고 24시간마다 다시 읽으며, `gate.py`가 기동 때 미리 읽음. HTTP 예외 문자열은 기록하지 않음. 리서치 워커 환경에서는 `SERPAPI`로 시작하는 변수를 뺌. `GateConfig`의 유효한 설정 키는 230개에서 239개가 됨(`serpapi_*` 9개). 테스트 `test_serpapi_search.py` 8개. 롤백: `serpapi_enabled`를 false로 |
| 2026-12-21 · API Gemma CoT 보강과 `<think>` 기록 | 긴 멀티턴 대화에서 Gemma 4 12B IT가 `<think>`를 건너뛰는 일이 있어, CoT 모드의 `speedwagon`(자동 제목 경로 제외)·`gemma-4-12b-it` 요청에 메시지 끝 `assistant` 프리필 `"<think>\n"`을 붙이고(스트리밍 첫 델타와 논스트리밍 내용 앞에 중복 없이 복원), 멀티턴이면 마지막 `user` 메시지에 짧은 CoT 리마인더를 붙이고, CoT 지시에 모든 턴에 적용된다는 문구를 더함. `[system]` 앞부분은 그대로라 KV 캐시 재사용은 유지되고, `frognano_title`과 `frognano-4b-2609`는 바뀌지 않음. `api_server.log`에 원문 없이 `think=yes(Nc)`·`think=unclosed(Nc)`·`think=no`·`think=skip`을 남김. 프리필은 `<think>` 시작을 보장하지만 생성 한도에 걸리면 `</think>`가 닫히지 않을 수 있고, 그 경우 `think=unclosed`로 기록됨 |
| 2026-12-21 · Discord 숨김 추론과 누출 차단 | Discord 노트 답변이 Gemma 공식 thinking 대신 게시 전에 지우는 3–5줄 `<think>` 블록으로 먼저 추론함(`discord_note_answer_cot` true, `note_answer_cot_max_tokens` 480, 판정 단계의 프롬프트 앞부분 캐시 재사용 유지). `gate.strip_reasoning`이 노트·인사·잡담·미디어 답변에서 닫힌·닫히지 않은·여는 태그가 빠진 추론 블록과 남은 태그를 지우고, 노트 답변에 추론 표시가 남으면 `gate.reasoning_leak`이 게시를 막음. `gate-log.jsonl`에 원문 없이 `reasoning`·`reasoning_chars`를 남김. `GateConfig`의 유효한 설정 키에 2개가 더해져 254개가 됨. 테스트 `test_discord_reasoning.py` 9개. 롤백: `discord_note_answer_cot`를 false로 |
| 2026-12-21 · API 모델 목록 별칭·단건 조회·CORS | `api_server.py`에 `GET /models` 별칭, 단건 모델 조회 `GET /v1/models/{id}`·`GET /models/{id}`(없는 모델은 404 `model_not_found`), 인증 없이 데이터 없이 `204`를 주는 CORS 사전 요청 `OPTIONS`, `Origin` 헤더가 있는 응답의 CORS 헤더, 모델 목록·단건 조회의 `api_server.log` 기록을 추가함. 이때 모델 목록은 `speedwagon`, `gemma-4-12b-it`, `frognano-4b-2609`를 돌려줌(이후 `speedwagon`만으로 제한). 같은 날 끊긴 `cloudflared` 터널을 재시작해 공개 HTTPS 주소의 `GET /v1/models`가 다시 응답함 |
| 2026-12-21 · API 모델을 `speedwagon`만으로 제한 | API가 외부에 노출하고 받아들이는 모델을 `speedwagon` 하나로 줄임. `GET /v1/models`·`GET /models`는 `speedwagon`만 돌려주고, 단건 조회 `GET /v1/models/{id}`·`GET /models/{id}`는 `speedwagon`만 200이며 내부 실행 모델 ID `gemma-4-12b-it`·`frognano-4b-2609`를 포함한 다른 ID는 404 `model_not_found`임. `POST /v1/chat/completions`는 `speedwagon`(또는 `model` 생략)만 받고, 다른 모델 ID는 HTTP 400 `model_not_found`(`Unknown model '...'. Available models: speedwagon.`)으로 업스트림 호출 전에 거부함. 내부 실행 모델을 직접 중계하던 경로는 제거했고, `speedwagon` 내부 라우팅(지식 노트, FrogNano-4B-2609 검색 판단·의도 분류·자동 제목, Gemma 4 12B IT 답변과 `<think>` 프리필·기록)은 그대로임. `test_api_server.py` 64개, `test_schemas.py` 5개 통과. 롤백: 이전 커밋으로 되돌림 |
| 2026-12-21 · API의 누적 검색 결과·저장 페이지 재활용 | `api_server.py`가 Discord 로컬 답변처럼 `search_store.relevant()`의 누적 검색 결과와 `page_markdown.context_block()`의 저장 페이지 본문 단락을 `speedwagon` 컨텍스트에 넣어요. 검색 여부와 관계없이 적용하고, 질문과 내용어를 공유하지 않는 누적 결과는 빼며, 답변 전에 페이지를 미리 받느라 기다리지 않아요. 실패하면 요약 블록으로 돌아가요. `api_server.log`의 `speedwagon context` 줄에 `stored_hits`와 `pages_used`를 남겨요 |
| 2026-12-21 · Cloudflare Tunnel 상태 점검 | `watchdog.sh`가 30초마다, `cloudflared`가 실행 중이고 로컬 `127.0.0.1:8093/health`가 200일 때만 공개 `/health`를 확인해요. 연속 2회 실패하고 마지막 재시작 뒤 120초 이상 지났을 때만 멈춘 `cloudflared`를 SIGTERM(필요하면 SIGKILL)으로 끝내고 같은 명령으로 다시 띄우며, `watchdog.log`에 기록해요 |
| 2026-12-21 · 사용자가 적은 URL 저장·재활용 | 메시지 본문에 직접 적은 공개 `http(s)` URL을 `search_store.extract_user_urls()`(메시지당 최대 3개, Discord 첨부 CDN·내부 이름·사설·루프백·링크로컬·예약 IP·인증정보 포함 URL 등을 DNS 없이 제외)로 골라 `record_user_urls()`로 `results` 표에 저장하고 백그라운드 페이지 변환을 깨움. 실제 수집 때는 `page_markdown`이 리다이렉트마다 DNS로 공개 주소인지 다시 확인함. Discord 로컬 답변(`local_first.py`)은 기존 미리 처리 한도 안에서 먼저 변환하고, API(`api_server.py`)는 기다리지 않고 백그라운드 변환에 맡기며 로그에 `user_urls` 개수를 남김. 두 경로 모두 저장된 기록을 검색 결과 앞에 합쳐 이미 변환된 페이지를 바로 씀. 테스트 `test_user_urls.py` |
| 2026-12-21 · Cloudflare D1·R2 영구 저장, 3단계 캐시, 콜드스타트 복원 | 새 모듈 `d1_search_store.py`(D1 `speedwagon-search`의 `queries`·`results`·`qr`·`pages`·`chunks`)와 `r2_pages.py`(R2 `search-pages/`의 변환 Markdown)를 추가함. 로컬 쓰기는 먼저 끝내고 백그라운드에서 D1·R2에 반영하며(fail-open), L1 메모리 토큰 인덱스와 `relevant()` LRU(64건·60초), L2 로컬 SQLite와 온디맨드 `pages/*.md`(200 MB / 2,000개 상한), L3 D1·R2의 3단계 캐시를 둠. `start.sh`·relay·`api_server.py` 기동과 첫 조회 때 로컬이 비어 있으면 D1에서 자동 복원함. 리서치 노트는 `kb.py` 지문 캐시(`mtime_ns`·크기), 빈 `knowledge/`의 R2 자동 복원, 노트 쓰기 뒤 `schedule_push()` 백그라운드 올리기를 추가함. relay는 300초마다 D1, 900초마다 노트를 동기화함. `GateConfig`의 유효한 설정 키는 12개가 더해져 266개가 됨. 테스트 `test_d1_r2_cache.py` 6개. 롤백: `d1_search_enabled`·`r2_pages_enabled`를 false로 |
| 2026-12-21 · relay 중복 실행 방지 | `relay.py`가 시작할 때 `relay.lock`에 배타적 `flock`을 걸고 끝날 때까지 유지함. 이미 실행 중인 `relay.py`가 있으면 `relay.py already running (pid=...); exiting duplicate instance`를 남기고 Discord 연결 전에 종료 코드 0으로 끝남. `watchdog.sh`·`start.sh`의 `relay.py`·`api_server.py` 프로세스 확인을 상대 경로와 절대 경로 모두 알아보는 패턴으로 바꿈. 테스트 `test_relay_lock.py` 4개 |

### 최근 변경 설명
한 질문이 리서치 대기열에 들어간 뒤 질문자가 멘션만으로 답장하면, 예전에는 "맥락 필요"로 에이전트에 넘어가 답이 나가고, 곧이어 리서치 후속 답변도 올라가 **같은 질문에 두 번** 답했어요. 지금은 (1) 멘션만 있는 답장을 "다시 답변해줘"처럼 취급해 답장 대상을 질문으로 삼아 같은 경로·같은 대기열 항목으로 합치고, (2) 후속 답변과 에이전트로 넘기기 전에 봇이 이미 답했는지 확인해 건너뛰어요.

- **이름 호출 모델 실패 시 규칙 판단:** 이름 호출 판단 모델이 시간 초과·오류·바쁨이면 메시지를 버리지 않고 규칙으로 판단해요. 이름으로 시작하거나 짧게 부르는 말("냥미네이터 손")은 호출, 이름을 언급만 한 말("냥미네이터가 어제 그랬잖아")은 호출이 아니에요.
- **relay 쪽 이름 호출 시간 초과:** relay가 이름 호출 판단 전체에 주는 시간(20초)이 먼저 끝나거나 오류가 나도 같은 규칙으로 판단해요. 모델 쪽 시간(차례 대기 4초 + 요청 10초)이 relay 쪽 시간 안에 들어가도록 맞췄어요.
- **끼어들기 판단:** 끼어들기는 FrogNano-4B-2609가 판단해요([message-flow](message-flow.md#끼어들기-판단-frognano-4b-2609)). 모델이 실패하면 예전 규칙으로 판단해요.
- **질문 뒤 따로 보낸 멘션:** 질문을 올리고 멘션만 따로 보내면 앞 질문을 질문으로 삼고, 질문 쪽 웨이크와 합쳐 한 번만 답해요.
- **끼어들기 조용한 건너뛰기와 스레드 조정:** 직접 호출이 처리되는 사이 끼어들기 판단이 FrogNano-4B-2609를 붙잡고 두 모델이 CPU를 나눠 쓰면서 모두 느려졌고, 시간 초과된 판단을 정규식이 대신해 원치 않는 발언이 나간 적이 있어요. 그래서 (1) 끼어들기 모델이 실패하면 조용히 건너뛰고(`interject_rule_fallback` false), (2) 직접 호출·bot-followup 처리 중에는 끼어들기 모델을 아예 부르지 않고(`interject_skip_during_live`), (3) 두 모델 서버의 스레드를 각각 4개로 맞췄어요([architecture](architecture.md), 이후 Gemma 4 12B IT의 프롬프트 처리 스레드는 8개로 늘렸어요). 알려진 점: 스레드를 줄인 뒤 약 1000토큰 끼어들기 프롬프트를 캐시 없이 처음 처리하면 약 10초가 걸려 당시 시간 제한 8초를 넘을 수 있었어요(지금은 12초, `interject_timeout_s`. 넘으면 조용히 건너뜀). 캐시가 있으면 약 1초예요.
- **끼어들기의 노트 답변과 리서치 대기열:** 끼어들기로 정해지면 예전에는 무조건 에이전트 시스템으로 넘겼어요. 지금은 다른 경로처럼 (1) 지식 노트로 답(Gemma 4 12B IT + 의도 확인 + 판정)을 시도하고, (2) 노트가 없거나 약하면 리서치 대기열에 넣어 조사 후 답을 올려요. 정체성·봇 내부·링크·작업 요청은 예전처럼 넘기고, 직접 호출 처리 중에는 노트 답을 시도하지 않아요. 대기열의 끼어들기가 30분을 넘기면 답하지 않고 버려요([message-flow](message-flow.md)). `interject_note_answer`를 false로 바꾸면 되돌려요.
- **AI 제품·모델 이름만 언급한 글:** 예전에는 글에 AI 제품·모델 이름이 하나라도 보이면 하드 규칙("봇 내부·모델 정체")이 걸려 무조건 에이전트 시스템으로 넘어갔어요. 구독 요금제를 비교하는 질문처럼 봇 자신과 상관없는 글도 그랬어요. 지금은 (1) 봇 자신을 향한 글인지 먼저 가려요(2인칭이나 봇 이름 + 모델·제공사·내부 구조 단어, 프론티어 모델·에이전트 시스템·루틴·프롬프트 언급). 봇을 향한 글은 예전처럼 FORWARD예요. (2) 그렇지 않은 글은 일반 질문처럼 노트 답변(Gemma 4 12B IT + 의도 확인 + 판정)을 시도하고, 노트가 없거나 약하면 리서치 대기열에 넣어 조사 후 답해요. (3) 이 경로의 답에서 봇이 자기 정체를 말하는 문장이 나오면 그 답을 버리고 올리지 않아요. `model_mention_note_answer`를 false로 바꾸면 되돌려요([message-flow](message-flow.md), [safety](safety.md)).
- **링크 먼저 리서치:** 예전에는 링크가 있는 글이 길이나 "링크·미디어·파일" 하드 규칙에 걸려 무조건 에이전트 시스템으로 넘어갔어요(링크가 포함된 긴 질문도 그랬어요). 지금은 직접 호출·이름 호출·bot-followup·끼어들기 메시지에 링크와 질문·요청이 함께 있으면 노트가 있든 없든 **리서치 대기열로 바로** 보내요. 리서치 작업이 링크된 페이지를 읽고 관련 노트를 만들거나 보강하면, 그 노트로 Gemma 4 12B IT가 답하고 판정을 거쳐 올려요. 봇 자신에 대한 질문, 작업 요청(PR·코드·실행), 레포 수정 요청, 금액·유출·진로·정정·코드 규칙, 첨부 이미지, 링크 없이 링크를 언급만 한 글, 질문 없이 링크만 공유한 글은 예전 경로 그대로예요. 대기열 타임아웃은 그대로(2시간)이고, 시간당 리서치 웨이크 4회·최소 간격 120초 제한 때문에 링크 항목이 몰리면 답이 늦어질 수 있어요. `link_research_first`를 false로 바꾸면 되돌려요([message-flow](message-flow.md#링크-먼저-리서치), [knowledge-and-research](knowledge-and-research.md)).
- **숫자·최신 정보 질문도 먼저 리서치:** 예전에는 "8200 부대와 삐삐 폭탄 작전에 대해 알고 싶어"처럼 숫자가 들어간 질문이 "숫자" 하드 규칙에 걸리고 맞는 노트가 약하면, 대기열의 질문·요청 검사가 "…알고 싶어"를 요청으로 보지 않아 에이전트 시스템으로 넘어갔어요. 지금은 대기열 검사가 `알려줘·설명해줘·알고 싶어·궁금·뭐야`, 존댓말, 물음표, 영어 요청을 질문·요청으로 보고, "숫자"나 "최신 정보·숫자·버전" 규칙에 걸린 질문·요청은 쓸 만한 노트가 없으면 리서치 대기열로 보내 조사 후 그 노트로 Gemma 4 12B IT가 답해요. 강하게 맞는 노트가 있으면 예전처럼 로컬 노트 답변이에요. 질문이 아닌 숫자 진술, 봇 자신에 대한 질문, 작업·레포 수정 요청, 금액·유출·진로·정정·코드 규칙은 예전 경로 그대로예요. `fact_rule_research_first`를 false로 바꾸면 되돌려요([message-flow](message-flow.md#숫자최신-정보-질문도-먼저-리서치)).

- **끼어들기 경로 통일과 짧은 후속 요청:** 끼어들기로 정해진 "다시 답해봐"가 에이전트 시스템으로 넘어간 일이 있었어요. 메시지가 디스코드 답장 정보 없이 와서 질문이 "다시 답해봐" 다섯 글자뿐이었고, 노트 검색·검색어·리서치 대기열 판정이 모두 이 글자로 돌아 실패한 뒤 마지막에 "끼어들기는 항상 넘김"으로 떨어졌어요. 지금은 (1) 봇이 같은 사람의 질문에 답한 직후의 짧은 지시는 그 질문에 대한 답장으로 다루고(봇의 이전 답과 요청 줄이 맥락), (2) 끼어들기도 다른 경로와 같은 순서로 처리하다 답할 게 없으면 SKIP해요. 일부러 바뀐 기대값은 `interject_note_test50.py` 세 곳(비기술 글·검수 실패·직접 호출 처리 중: FORWARD → SKIP)이에요. 되돌리려면 `interject_unanswerable_skip`·`followup_implicit_ref`를 false로 두면 돼요.
- **내용 없는 재촉·후속:** DM에서 "대답해줘" 한마디가 오자 FrogNano-4B-2609가 그 글자로 검색어("Discord bot response mechanism 2026")를 만들고, 노트 선택도 상관없는 노트를 골랐어요. Gemma 4 12B IT는 맥락에서 의도를 맞게 읽었지만 노트가 틀려 SKIP했고, 대기열 후속 시도도 SKIP해서 결국 루틴까지 갔어요. 진짜 요청(자카르타 EE 백엔드 시험 정리표)은 이틀 전 같은 DM에 있었어요. 지금은 이런 메시지를 모양으로 가려내(짧고, 숫자·링크·기술 단어가 없고, 모든 단어가 재촉·지시·이어가기 말) 같은 사람의 아직 답하지 않은 가장 최근 요청(또는 "더 자세히/왜?"면 봇의 마지막 답의 질문)을 유효 질문으로 써요. 로그에는 원문과 함께 `effective_q`, 사유 "nudge->ctx"가 남아요. 앞선 요청이 없으면 예전 동작이에요. 되돌리려면 `nudge_ctx_resolve`를 false로 두면 돼요(재시작 불필요).
- **리서치를 보조 프론티어 모델로 이전:** 두 리서치 루틴(신호 기반, 15분 갱신)을 지우고 같은 지침을 이 서버의 보조 프론티어 모델이 헤드리스로 실행하게 바꿨어요. 지침은 `routine-discord-2.prompt.md`(신호)와 `routine-discord-90.prompt.md`(정기)에 있고 규칙은 그대로예요(대기열 우선, 노트·INDEX.md·research-log.md·research-done.jsonl, Discord에 직접 글 안 씀). 허용 도구는 셸·파일 읽기/쓰기·검색·웹 검색/읽기로 좁혀 두었고, 실행 환경에서는 웹훅 시크릿을 빼요. 실행 기록: `runs.jsonl`(시작·끝·종료 코드·소요 시간), 전체 출력: `logs/`. 정기 실행 미리보기: `python3 run.py precheck`.

### 로컬 게이트 모델 비교 (2026-12-19)

FrogNano-4B-2609를 대신할 수 있는지 다른 로컬 소형 모델 두 개를 Q4_K_M으로 받아, FrogNano-4B-2609가 맡는 게이트 작업(분류 `classify`, 작업 유형·검색어 `work_type`, 요청 의도 요약 `request_intent`, 이름 호출 `name_call`)을 같은 프롬프트와 샘플로 비교했어요. 결과는 두 모델 모두 FrogNano-4B-2609보다 불리해서 **FrogNano-4B-2609를 그대로 써요.** 라이브 코드와 설정은 바꾸지 않았어요.

| 모델 (Q4_K_M) | 라이브 `llama-server` 호환 | 품질 | 속도 | 메모리 (RSS) | 결론 |
|---|---|---|---|---|---|
| FrogNano-4B-2609 (현재) | 호환 | 기준 | `classify` 1.80초, `work_type` 2.54초, `request_intent` 3.84초, `name_call` 1.20초 (평균) | 3.91 GB | 유지 |
| Nanbeige4.3-3B | 읽지 못함 (`unknown model architecture: 'nanbeige'`), 공식 llama.cpp b13513으로 시험 | 완료된 샘플에서 출력 품질 저하: `request_intent`는 3/3 요약 대신 시스템 지시문을 되풀이했고, 감사 인사에 엉뚱한 영어 검색어를 붙임 | 느림: `classify` 평균 9.3초 (FrogNano-4B-2609 2.2초), `work_type`은 3건 중 2건이 120초 타임아웃, `request_intent`는 모두 12초 시간 제한 초과 | 약 2.11 GB (직접 비교 제한적) | 채택 안 함 |
| OpenFrogNano-4B | 읽지 못함 (`missing tensor 'blk.0.ssm_beta.weight'`), 공식 llama.cpp b13514로 시험 | 비슷함: `classify` 7/8 (FrogNano-4B-2609 6/8), `work_type` 6/7 대 6/7, `request_intent` 8/8 대 8/8, `name_call` 8/8 대 8/8 | 문법 제약이 붙은 게이트 작업에서 3–6배 느림: `classify` 5.24초 대 1.80초, `work_type` 9.41초 대 2.54초, `name_call` 7.70초 대 1.20초 (문법이 있으면 프롬프트 캐시를 재사용하지 못함). `request_intent` 4.18초 대 3.84초 | 5.76 GB | 채택 안 함 |

- **Nanbeige4.3-3B:** 메모리 부족으로 라이브 Gemma 4 12B IT 서버가 한 번 종료됐고 워치독이 곧 다시 띄웠어요. 8개 샘플 중 앞쪽 3–4개만 끝났고, 추가 메모리 부족을 막기 위해 다시 돌리지 않았어요.
- **OpenFrogNano-4B:** 같은 조건으로 공정하게 비교하려고 Gemma 4 12B IT 서버를 약 6분 40초 동안 잠시 내렸다가 시험이 끝나자마자 다시 올렸어요. 그동안 들어온 메시지는 없었어요.

## 게이트웨이 멈춤 진단
"Shard ID None has stopped responding to the gateway"(디스코드 연결 신호를 약 60초 못 받음)는 12월 9일 이후 약 50번 있었고, 거의 모두(53번 중 49번) 같은 초에 `keepawake.log`의 "machine likely paused"(장비 일시정지) 기록과 겹쳐요. 즉 이벤트 루프를 우리 코드가 막은 게 아니라 상자 전체가 잠깐 멈춘 것이고, 로컬 우선 답변을 들이기 전부터 있던 일이에요. 놓친 메시지는 6초 간격 REST 확인이 바로 이어서 처리해요("poll caught message gateway missed").
- `loop_watch.py`(새): 루프에 0.5초마다 도장을 찍는 코루틴과 별도 스레드가 함께 감시해요. 평소엔 아무것도 기록하지 않아요. 루프가 2초 넘게 막히면 `loop-lag` 경고와 함께 메인 스레드의 호출 위치를 남기고(10·30·90초에도 반복, 끝나면 "running again"), 감시 스레드 자신도 멈췄으면 `process-pause`(상자·프로세스 전체 정지)로 구분해 기록해요.
- 다음에 연결이 멈추면 `relay.log`의 이 두 줄로 우리 코드 문제와 상자 정지를 구분할 수 있어요. 테스트: `loop_watch_test57.py`(5개).

## 알려진 한계
- **답변 루틴 웹훅은 2026-12-12 21:11 KST부터 한동안 사용량 소진으로 HTTP 400으로 거부했어요.** FORWARD는 먼저 보조 프론티어 모델 풀이 맡기 때문에 풀이 일을 받는 동안에는 영향이 없어요. 풀이 못 맡아(여유 있는 모델이 없을 때 등) 루틴 웹훅으로 넘어간 FORWARD가 거부되면 그 메시지(작업 요청, 이미지, 로컬로 답하지 못한 질문, 대기열에서 넘긴 항목)는 답이 나가지 않아요. 코드 요청은 이때 로컬 대체 경로로 이어져요. 직접 호출이 15분 넘게 답이 없으면 `usage_notice.py`가 "지금은 응답할 수 없는 상태예요."라고 알려요. 로컬 답변과 리서치 대기열 후속 답변, 리서치 작업은 영향이 없어요.
- 리서치 작업은 보조 프론티어 모델의 요금제 사용 한도를 써요. 한도에 걸리면 실행이 실패하고, 대기열 항목은 2시간 뒤 답변 루틴으로 넘어가요.
- 로컬 우선 답변은 CPU뿐인 박스에서 1분 안팎이 걸려요(답변 작성 35–60초가 가장 큰 몫). 박스 부하가 높거나 박스가 잠깐 멈추면 더 걸려요.
- 판정은 네트워크와 유효한 API 키가 필요해요. 쓸 수 없으면 약 15초짜리 Gemma 판정이 다시 돌아요(실패 뒤 60초는 바로 Gemma).
- DM은 게이트웨이 이벤트로만 받아요(REST 보충 폴링 없음). 릴레이가 멈춘 동안 온 DM은 답하지 않아요. 사용 한도 초과 안내(usage notice)는 서버 채널만 훑어서 DM에는 붙지 않아요.
- 한글로만 쓴 이름(예: 제품·프로젝트 한글 표기)은 노트 선택의 고유 이름 규칙이 보지 못해요.
- 페이지 받기는 robots.txt를 읽지 않아요(공개 주소만, 요청 간격·시간당 한도로 부담을 줄여요).
- 짧은 후속 요청 인식은 "다시 답해봐"처럼 지시 형태의 짧은 글만 대상이에요. "왜?" 같은 열린 질문은 내용 없는 재촉·후속 인식이 맡아요(앞선 요청이 있을 때만 적용).
- 일부 잡담 테스트는 실행마다 결과가 달라요(실패해도 FORWARD 쪽이라 안전).
- 추가 서버의 채널은 REST 폴백이 한 번 본 뒤에야 폴링해요.
- 사용량 안내 스크립트와 공동 작성자 조회는 메인 서버 전용이에요.
- 객체 저장소에 닿지 않거나 자격 증명이 없으면 노트 동기화는 건너뛰고, 로컬 `knowledge/`로 검색과 리서치를 계속해요. 한쪽에서 지운 노트는 다른 쪽에서 자동으로 지워지지 않아요.
- 보조 검색(복수의 검색엔진 failover)은 실패하면 조용히 무시돼요. 키가 없거나, 사용량을 다 썼거나, 쿨다운 중이면 Perplexity Search API 결과와 캐시만으로 검색해요.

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
- **설정(gate_config.json, 실행마다 다시 읽음):** `forward_backend`(`pool` 기본, `routine`이면 예전처럼 바로 웹훅), `pool_engines`(모델 목록, 지금은 세 개), `pool_preference`, `pool_max_used_percent` 98, `pool_tie_margin` 10, `pool_cooldown_default_s` 1800, `pool_forward_wait_direct_s` 60, `pool_forward_wait_s` 180, `pool_forward_timeout_s` 480, `pool_forward_timeout_repo_s` 900, `pool_research_wait_s` 120, `pool_image_forward` true, `pool_image_engines`(이미지를 볼 수 있는 모델, 지금은 세 개 모두). `pool_research_search_all` true(리서치 검색 옵션 모두 켜기).
- **이미지·오디오·비디오 로컬 처리:** 봇을 부르는 실시간 메시지(`direct` / `bot-followup`)와 답장·멘션만 있는 답장이 가리키는 메시지의 이미지·오디오·비디오 첨부는 `media_local.py`가 로컬 Gemma 4 12B IT에 한 번의 멀티모달 호출로 먼저 보내요. 실패하면 `(None, info)`를 돌려주고 `gate.py`가 아래 프론티어 쪽(보조 프론티어 모델 풀, 그다음 루틴)으로 넘겨요. 도구 작업이 필요한 요청은 예전처럼 프론티어 쪽으로 가요([message-flow](message-flow.md)의 "이미지·오디오·비디오 메시지").
- **이미지:** 이미지가 붙은 FORWARD는 `pool_image_engines`에 있는 모델 중에서만 고르고, 내려받은 이미지 경로를 프롬프트에 적어 직접 보게 해요. 볼 수 있는 모델을 하나도 못 쓰면 루틴으로 넘겨요. 자세한 내용은 [message-flow](message-flow.md)의 "이미지·오디오·비디오 메시지".
- **확인과 테스트:** `python3 frontier/pool.py status`(모델별 사용률·여유·쿨다운·다음 선택), `python3 tmp/pool_test63.py`(8개, 모델 호출 없음), `python3 tmp/pool_test65.py`(8개, 세 모델 선택과 셋째 모델의 출력·사용량 해석, 가짜 실행 파일 사용, 모델 호출 없음).
- **코드 요청:** 코드를 요구하는 직접 호출은 로컬 답변 없이 풀로 FORWARD돼요. 풀이 못 맡으면 루틴, 둘 다 실패하면 `frontier/local-fallback-queue.jsonl` → relay의 `local_fallback_loop`가 로컬 경로를 한 번 실행해요. 루틴 전달 결과는 `frontier/routine-state.json`(상태 코드와 시각만)에, 대체 큐 이벤트는 `dispatch-log.jsonl`(`local-fallback-enqueued`)과 `relay.log`(`local fallback`)에 남아요. 자세한 내용은 [message-flow](message-flow.md).
- **롤백(셋째 모델만):** `pool_engines`에서 그 항목만 지우면 돼요(재시작 필요 없음). 실행 파일이 없거나 로그아웃 상태면 알아서 쿨다운에 들어가 건너뛰어요.
- **롤백:** `"forward_backend": "routine"`(재시작 필요 없음), 또는 git 이력에서 이전 파일을 꺼내 relay를 재시작해요.

## 봇 수정 요청

- **누가:** 서버 소유자만. 다른 사람의 같은 요청은 평소 경로로 가요.
- **흐름:** 게이트(`_selfmod_check`) → 릴레이 `_selfmod_launch`(분리 실행) → `selfmod.py run`: 기준 커밋 기록(`git rev-parse HEAD`, 2026-12-19부터; 그 전에는 코드·설정·지침 스냅샷 `frontier/selfmod/<시각>/snapshot.tar.gz`) → 시작 안내 → 보조 프론티어 모델이 `frontier/selfmod.prompt.md` 지침대로 수정 → 러너가 바뀐 파일의 문법·JSON 검사, 엔진이 적은 테스트(최대 4개) 실행 → 릴레이 재시작 후 READY(150초) 확인 → 결과 보고.
- **커밋(2026-12-19부터):** 검사·테스트·재시작을 모두 통과하고 바뀐 파일이 있으면, 러너가 기준 커밋과의 차이를 `changes.diff`로 저장하고 `git add -A` 후 `selfmod: <요약>`으로 커밋한 뒤 `origin main`에 푸시해요. 푸시가 실패해도 로컬 커밋은 되돌리지 않고 기록에 경고를 남겨요. 커밋 해시는 `result.json`과 루틴 보고에 들어가요.
- **테스트 실행(2026-12-19부터):** 테스트는 시스템 `python3` 대신 `venv/bin/python`으로 실행하고, 저장소 루트를 모듈 경로에 넣어요.
- **되돌림:** 검사·테스트 실패, 파일 삭제, 러너·지침 수정 시도, READY 없음, 러너 오류 중 하나라도 있으면 git으로 되돌려요(`git checkout -- .`로 추적 파일을 되돌리고 `git clean -fd`로 새로 생긴 추적 대상 파일을 지움. `.gitignore`에 있는 런타임 파일은 그대로 둬요). 그다음 릴레이를 다시 켜요.
- **제한:** 한 번에 하나(`frontier/locks/selfmod.lock`). 엔진은 프로세스 재시작, 디스코드 게시, 웹훅, 비밀값 출력, 파일 삭제를 하지 않아요.
- **기록:** `frontier/selfmod-log.jsonl`. 테스트: `tmp/selfmod_test76.py`(엔진·게시·재시작은 가짜, 6개 사례).

### 수정 보고와 비밀값

- **보고:** 수정이 끝나면 러너가 `selfmod_report: true` 페이로드를 루틴으로 보내요. 루틴은 diff(`changes.diff`, 권한 0600)를 읽고 `knowledge/bot-changes.md`에 기록을 남긴 뒤 이 문서(한국어·영어)를 갱신하고 푸시해요. 결과는 `selfmod.log_file`에 `docs-updated` 또는 `docs-skipped`로 남아요.
- **비밀값:** 웹훅 비밀값은 클라우드 비밀 저장소(Key Vault)에 있고, 릴레이는 로그인된 CLI로 읽어 메모리에만 둬요. 값은 로그나 파일에 남기지 않아요. 객체 저장소 접근 키도 같은 저장소에서 읽고 메모리에만 둬요. 보조 검색 제공자 키도 같은 저장소에서 읽어 저장소 밖 권한 0600 파일과 메모리에 둬요.

### 재시작 후 환경 복원

박스가 재시작되면 작업 폴더 밖의 시스템 경로가 초기화되고 relay 가상환경도 사라질 수 있어요. 그래서 `watchdog.sh`가 relay를 띄우기 직전 `ensure-env.sh`를 실행해요. 이미 정상이면 아무것도 하지 않아요.

- **가상환경:** 필요한 패키지를 불러올 수 없으면 `venv`를 지우고 `requirements.txt`로 다시 만들어요.
- **보조 프론티어 모델 실행 파일:** 풀(`frontier/pool.py`)은 `/usr/local/bin`에서 실행 파일을 찾아요. 링크가 없고 홈 폴더(`~/.local/bin`)에 실제 파일이 있으면 링크를 다시 걸어요.
- **쿨다운 해제:** 링크를 다시 걸었다면, 실행 파일이 없어서 생긴 쿨다운만 `frontier/usage.json`에서 지워요. 그래야 복원 직후 요청이 막히지 않아요.
- **클라우드 CLI:** 홈 폴더 가상환경(`~/.local/az-venv`)에 설치해 두고 `/usr/local/bin` 링크를 복원해요. 가상환경 자체가 없으면 다시 설치해요. 로그인 정보는 홈 폴더에 남아서 다시 로그인할 필요가 없었어요. CLI를 쓸 수 없는 동안에는 비밀값을 환경 변수에서 읽어요.
- **패키지 목록:** `requirements.txt`가 마지막 설치 이후 바뀌었으면(`venv/.req-sha`로 비교) 다시 설치해요. `system-packages.txt`에 적힌 apt 패키지 중 빠진 것도 다시 설치해요.
- **스왑 파일:** `/swapfile`(8 GiB)이 켜져 있지 않으면 만들고 켜요. 이 환경은 부팅 때 `/etc/fstab`의 스왑을 자동으로 켜지 않고 재시작하면 루트 파일시스템이 초기화될 수 있어서, 이렇게 매번 확인해요. 켤 때 `vm.swappiness`를 10으로 낮춰 로컬 모델이 불필요하게 스왑되지 않게 하고, `/etc/fstab`에도 등록해요. 16 GB 메모리에서 로컬 모델 두 개와 멀티모달 프로젝터를 함께 올릴 때 메모리 부족을 줄여 줘요.
- **지식 노트 폴더:** `knowledge/`가 없으면 만들어요. 폴더가 비어 있으면 relay 기동 때 객체 저장소에서 노트를 받아요.
- **기록:** 복원할 때마다 `watchdog.log`에 `ensure-env:` 줄이 남아요.


## 검색·페이지·노트 원격 동기화 및 복원 (D1·R2, 2026-12-21)

- **CLI 점검·수동 동기화:**
  - `venv/bin/python d1_search_store.py status|push [--full]|pull [--full]|sync|bootstrap`
  - `venv/bin/python r2_pages.py status|push|pull|sync`
  - `venv/bin/python r2_notes.py status|pull|push|sync|bootstrap`
- **단위 테스트:** `venv/bin/python -m unittest test_d1_r2_cache.py test_r2_notes.py -v` (모의 D1/R2 사용, 외부 네트워크 호출 없음).
- **비밀 저장소 키:** R2는 기존 액세스 키·시크릿 키를 재사용하며, D1 런타임 동기화에는 클라우드 비밀 저장소의 `cloudflare-d1-api-token`(Account → D1 → Edit 권한)을 사용해요.
- **운영 상태:** D1 런타임 동기화는 켜져 있고 연결이 확인됐어요. `d1_search_store.py status`는 `cloudflare-d1-api-token`으로 인증하고, 로컬과 D1의 5개 테이블 건수가 같아요.
| 2026-12-21 · API 일반 답변의 요청 의도 판단과 Discord 경로 맞춤 | 자동 제목 요청이 아닌 일반 `speedwagon` 답변 요청에서 FrogNano-4B-2609(`request_intent.py`)가 요청 의도를 한 문장으로 요약해 마지막 사용자 메시지에 참고 블록으로 붙임(자동 제목·단순 인사·계산·`frognano_intent_to_gemma` 끔은 건너뜀, fail-open). Discord 경로와 맞춰 시스템 메시지에 정체성 가드 지시와 오늘 날짜를 넣고, 답변 전에 `page_markdown.prefetch()`로 상위 페이지를 미리 변환함 |
| 2026-12-21 · API 스트리밍 조기 응답과 연결 끊김 시 중단 | `stream: true`는 인증·검증 직후 SSE 헤더와 빈 Chat Completions `data:` 청크(`delta: {"role":"assistant","content":""}`)를 바로 보내고(이후 첫 데이터 전까지 5초마다 빈 `delta: {}` 청크), 준비 단계와 첫 토큰 대기가 길어도 첫 바이트가 곧바로 도착하게 함. 401·400은 이전처럼 SSE 전에 JSON 오류. SSE 헤더 뒤 업스트림 오류는 SSE 오류 이벤트와 `data: [DONE]`으로 끝냄. `stream: true`·`false` 모두 0.25초마다 클라이언트 연결을 확인해 끊기면 작업을 취소하고, 준비 단계 사이에서도 확인해 다음 단계를 건너뜀. 취소 시 FrogNano-4B-2609·Gemma 4 12B IT 연결이 닫혀 슬롯이 바로 비워짐. API 요청 의도 요약은 취소 가능한 `aiohttp` 비동기 호출로 바꿈. 끊김은 `api_server.log`에 `client_disconnected stage=... elapsed_ms=...`로 기록 |
| 2026-12-21 · API FrogNano 호출 합치기와 자동 제목 경합 완화 | 자동 제목 요청과 본 답변 요청이 동시에 들어와 슬롯이 하나인 FrogNano-4B-2609에서 본 답변의 검색 판단이 시간 초과되고, 이어서 별도 의도 요약 호출까지 기다리면서 Gemma 시작 전 준비가 약 14.8초 걸린 문제를 줄였어요. 제목 요청은 약 990토큰 프롬프트를 약 9.7초 동안 처리하고 있었어요. 이제 검색 판단 한 번으로 의도 요약까지 받고(`intent_hint_why=combined`), 검색 판단이 시간 초과되면 의도 요약을 위한 추가 호출을 하지 않으며(`skip_busy`), 제목 프롬프트를 줄이고 `max_tokens`를 48로 제한하고, 검색 판단 제한은 7초, API 페이지 미리 변환 제한은 최대 2.5초예요. |
| 2026-12-21 · Discord: Gemma 바쁨 시 FrogNano 선답변 + Gemma 후속 답변, 넘기기 전 예비 답변 | 직접 호출의 로컬 답변 경로가 Gemma 4 12B IT를 부르려는데 Gemma가 바쁘면(relay 안 Gemma 잠금 보유 또는 `:8092/slots` 모두 `is_processing`) FrogNano-4B-2609가 같은 근거로 먼저 답하고, 백그라운드 작업이 Gemma가 한가해지면(최대 180초 대기) 평소 Gemma 답변을 만들어 "이어서 정리하면, "으로 시작하는 후속 답장을 올려요. 끼어들기는 제외하고, FrogNano 실패 시 평소처럼 Gemma를 기다려요. 리서치 대기열(QUEUE) 확인 답글과 프론티어 쪽 FORWARD 전에는 FrogNano-4B-2609가 지금 답할 수 있는 내용을 말하고 더 알아보고 이어서 답하겠다고 하는 예비 답변을 달며, 실패하면 기존 확인 문구를 써요. 예비 답변 ID는 `preliminary_acks.json`에 기록돼 후속 답변을 막지 않아요. API 요청은 Gemma가 바쁘면 FrogNano-4B-2609가 한 번만 답하고 후속 답변은 없어요. 함께 고침: 리서치 대기열 등록 때 `intent_hint` 키워드 인자로 `run_in_executor`가 `TypeError`를 내 등록이 실패하던 문제. 설정 `discord_gemma_busy_frognano_followup`, `discord_frognano_preliminary_ack`(둘 다 기본 켬). 유효한 `GateConfig` 키는 266개에서 276개가 됐어요(10개 추가). 테스트 `test_gemma_busy_followup.py` 25개, `test_preliminary_ack.py` 15개 통과. 되돌리기: 두 설정을 false로 |
| 2026-12-21 · API 대기 중 빈 청크 제거와 Gemma 바쁨·실패 시 FrogNano 답변 | `stream: true`는 대기 중 빈 `data:` 청크(초기 role 청크·5초 간격 `delta: {}`)를 더 보내지 않고, 업스트림이 HTTP 200으로 응답한 뒤 SSE 헤더를 열어 실제 업스트림 청크만 전달함(열린 스트림이 20초 멈추면 `: keepalive` 주석). 업스트림이 응답 전에 실패하면 SSE를 열지 않고 HTTP 502·503 JSON 오류를 돌려줌. 일반 `speedwagon` 답변은 Gemma 4 12B IT가 바쁘면(API 안의 다른 Gemma 답변 진행 중, 또는 `/slots`의 모든 슬롯 `is_processing: true`, `/slots` 실패 시 바쁘지 않음으로 간주) 같은 컨텍스트로 FrogNano-4B-2609가 바로 답함(`route=frognano_fallback(gemma_busy)`, CoT 없음, `enable_thinking: false`). Gemma가 응답 전에 연결 실패·시간 초과·HTTP 5xx이면 FrogNano-4B-2609로 한 번 재시도(`route=frognano_fallback(gemma_error)`). 응답 모델 이름은 항상 `speedwagon`. 클라이언트 연결 끊김 시 즉시 취소는 유지하고, 400 검증 오류와 최종 502·503을 `api_server.log`에 기록 |
| 2026-12-21 · Gemma 4 12B IT MTP 스페큘레이티브 디코딩 | `run-gemma.sh`가 Gemma 4 12B IT(:8092)를 MTP 드래프터 `mtp-gemma-4-12B-it.gguf`와 `--spec-type draft-mtp --spec-draft-n-max 4`로 기동함. 같은 한국어 질문(생각 끔, 최대 180토큰)에서 생성 속도가 초당 8.97 → 14.37–14.56토큰(약 1.6배), 초안 수락률 57.1%, 출력은 적용 전과 동일. `--mmproj`와 `/slots`는 정상. 상주 메모리는 약 8.1 → 9.9 GiB. 끄려면 `GEMMA_SPEC=0`으로 기동 |
| 2026-12-21 · Discord Gemma CoT 끄고 FrogNano 의도 분석으로 대체 | Discord 노트 답변(`local_first`·`kb_answer`, 리서치 뒤 후속 답변, Gemma 바쁨 시 Gemma 후속 답변)이 숨김 `<think>` 블록으로 먼저 추론하던 것을 끄고, 추론 지시·`assistant` 프리필 `"<think>\n"`·추가 생성 한도를 빼서 Gemma 4 12B IT가 thinking 끔, `note_answer_max_tokens` 220으로 바로 답함. 질문 의도 파악은 이전처럼 FrogNano-4B-2609의 요청 의도 분석(`[요청 의도 분석 (참고용)]`)이 맡음. 섞인 추론 블록 제거와 추론 표시가 남은 답변의 게시 차단은 유지. `discord_note_answer_cot` 기본값을 false로 바꾸고 이 키는 무시함. 공개 API `speedwagon`의 CoT 방식은 그대로. `test_discord_reasoning.py` 15개 통과 |
| 2026-12-21 · FrogNano-4B-2609 KV 캐시 q8_0 양자화 | `run-llama.sh`가 FrogNano-4B-2609(:8091)를 `-fa on -ctk q8_0 -ctv q8_0`으로 기동함(이전 f16 KV). 같은 한국어 질문(생각 끔, 최대 180토큰)에서 생성 속도 초당 8.34 → 8.87–8.90토큰, 프롬프트(37토큰) 처리 초당 46.53 → 50.63토큰, 전체 22.3 → 20.8초. 출력은 거의 같고 표현만 조금 다름. 새 프로세스 상주 메모리 약 4.5–4.6 GiB(스왑 0, 늘어난 부분은 대부분 상주한 모델 파일 페이지), 시스템 가용 메모리 약 1.8 → 2.2 GiB, 스왑 사용 631 → 369 MiB |
| 2026-12-21 · FrogNano-4B-2609 이미지 입력과 대체 답변의 이미지 전달 | `run-llama.sh`가 FrogNano-4B-2609(:8091)를 `--mmproj mmproj-FrogNano-4B-2609-bf16.gguf`(675,568,832바이트, 파일 없으면 텍스트 전용)로 기동함. 로그에 `loaded multimodal model` 확인, `/props` 비전 켜짐. 테스트 이미지(빨간 사각형, 파란 원)를 한국어로 맞게 설명(4.2초). 기동 직후 상주 메모리 약 4.0 → 5.8 GiB, 시스템 가용 메모리 약 3.8 → 3.4 GiB. Discord: 이미지만 있는 직접 호출에서 Gemma가 바쁘면 FrogNano가 이미지로 먼저 답하고 Gemma가 한가해지면 같은 이미지로 후속 답변, Gemma 멀티미디어 호출이 실패하면 FrogNano가 이미지로 대체 답변, QUEUE·FORWARD 전 예비 답변에도 이미지 포함. API: Gemma 바쁨·실패 대체 시 `image_url` 부분이 그대로 FrogNano에 전달됨(기존 동작 확인, 코드 변경 없음). |
| 2026-12-21 · 영어 메시지의 FrogNano 예비 답변 | 리서치 대기열(QUEUE) 확인 답글과 프론티어 쪽 FORWARD 전의 FrogNano-4B-2609 예비 답변이 영어 메시지를 건너뛰던 것을 없앴어요. `frognano_preliminary_ack.preliminary(..., lang="ko")`가 `lang="en"`이면 영어 지침으로 영어 예비 답변을 쓰고, 약속하는 말이 없으면 "I'll look into the details and follow up."을 덧붙여요. 영어 출력은 한국어 문장 검사 대신 영어 검사(한글·일본어·중국어 섞임, 길이, 거절·얼버무림, 링크·멘션·모델 이름, 정체성 주장)를 거치고, 시간 초과·오류·빈 출력·검사 탈락·FrogNano 바쁨이면 영어 확인 문구를 써요. FORWARD의 기존 확인 문구도 메시지 언어에 맞춰 골라요(`research_queue.pick_ack`). 이미지 첨부도 한국어와 같이 전달해요. 한국어 동작은 그대로예요. `relay.py`는 QUEUE·FORWARD에서 `lang`을 넘겨요. 테스트 `test_preliminary_ack.py` 32개 통과. 되돌리기: `discord_frognano_preliminary_ack`를 false로(예비 답변 전체 끔) |
| 2026-12-21 · llama.cpp를 welsonjs b9871.390c307.2로 교체 | 소유자 요청으로 실행 중이던 프로세스(워치독, relay, api_server, 두 llama-server)를 내리고, `llama-server`를 `gnh1201/welsonjs` `native/llamacpp` **`b9871.390c307.2`**(커밋 `390c307752ab78fd8189f359d6954c9ba1be74af`, 패치 `0001-stq1_0`·`0002-bitnet-i2s`·`0003-windows-build`·`0004-embeddinggemma2`·`0005-spark2_5`)로 `build-llamacpp.sh`를 써서 빌드해 `/workspace/local-llm/llamacpp/linux-x64/llama-welsonjs-b9871.390c307.2/`에 설치함(이전 공식 빌드 `llama-b13545`). `run-llama.sh`·`run-gemma.sh`의 실행 경로를 바꿈. FrogNano-4B-2609(:8091, mmproj 포함)와 Gemma 4 12B IT(:8092, mmproj와 MTP `--spec-type draft-mtp` 포함) 모두 적재·추론 정상. 같은 한국어 질문(생각 끔, 최대 180토큰)에서 생성 속도는 Gemma 4 12B IT 초당 14.47–15.34토큰(초안 수락률 57.4%, 136개 중 78개), FrogNano-4B-2609 초당 8.83토큰으로 이전과 비슷함. 앞으로도 이 welsonjs 버전을 유지하고 다른 llama.cpp 버전을 쓰지 않음 |
