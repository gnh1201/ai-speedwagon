# Architecture / 구성 요소

**한국어** | [English](architecture.en.md)

이 문서의 구조도와 별개로, 메시지 처리 흐름·모듈 의존·상태 전이를 보여 주는 UML 다이어그램은 [uml.md](uml.md)에 있어요.

## 개요

```
discord-relay/                  # 프로젝트 레이아웃 (상대 경로)
├─ relay.py                     # 디스코드 게이트웨이 클라이언트, 신호 판정, 배치, 웹훅 POST, 큐 루프
├─ gate.py                      # decide(): 규칙 + FrogNano-4B-2609 + Gemma 4 12B IT 판단
├─ kb.py / kb_answer.py         # 노트 검색(BM25 + 고유 이름 규칙) / 노트 기반 답변 생성·규칙 검사·판정
├─ local_first.py               # 로컬 우선 답변: 노트 + Perplexity Search API 결과 + 페이지 구절 → kb_answer
├─ request_intent.py            # 요청 의도 한 문장 요약 (FrogNano-4B-2609) → 노트 답변 프롬프트 참고 (2026-12-19)
├─ search_store.py              # Perplexity Search API 클라이언트, 축적 검색 저장소, 검색 캐시·요청 한도
├─ page_markdown.py             # 결과 페이지 → Markdown(MarkItDown), 백그라운드 작업, 상위 3개 미리 처리
├─ loop_watch.py                # 이벤트 루프·프로세스 멈춤 기록 (bak57)
├─ research_gate.py             # 리서치 웨이크 판단과 리서치 작업 실행 (bak62)
├─ research/                    # run.py(signal/scheduled/precheck), scheduler.sh, 저장된 지침, runs.jsonl, logs/ (bak62)
├─ research_queue.py            # 리서치 대기열과 후속 답변 틱
├─ name_call.py                 # 이름 호출 판단 (FrogNano-4B-2609 YES/NO, 실패 시 규칙)
├─ interject.py                 # 끼어들기 판단 (FrogNano-4B-2609, 프롬프트는 interject_prompt_d.txt)
├─ lang.py                      # 답변 언어 판정(영어 메시지 → 영어 답변), 모델 호출 없음 (bak74)
├─ doc_attach.py                # 문서 첨부를 MarkItDown으로 변환해 로컬 답변 경로에 넘김 (bak81)
├─ deep_research.py             # 심층 조사 요청 인식, 모델 호출 없음 (bak72, bak73)
├─ selfmod.py                   # 소유자의 봇 수정 요청 실행: git 기준 커밋 기록, 검증 뒤 커밋·푸시, 실패 시 git 되돌림 (bak76, 2026-12-19)
├─ prefilter.py                 # 기술 신호 정규식
├─ reply.py                     # 답글 게시 (중복·쿨다운 방지)
├─ code_request.py              # 코드 요청 탐지 정규식, 모델 호출 없음 (bak66)
├─ reply_origin.py              # 답변 출처 기록(프론티어/로컬, 코드 요청 여부) 저장·조회, 최대 300건 (bak69)
├─ routine_webhook.py           # 답변 루틴 웹훅 호출과 마지막 결과 기록 (비밀은 환경 변수에서만)
├─ frontier/                    # 보조 프론티어 모델 풀 (bak63): pool.py, local_fallback.py, usage.json, dispatch-log.jsonl, local-fallback-queue.jsonl, logs/
├─ history.py, typing_indicator.py, usage_notice.py, repo_scope.py, coauthor.py
├─ watchdog-routine-check.py    # 워치독 루틴의 점검 스크립트, 직전 실행 뒤 180초 안의 중복 실행은 건너뜀
├─ start.sh, watchdog.sh, keepawake.sh
├─ gate_config.json             # 핫 리로드 설정
├─ knowledge/                   # 지식 노트 (INDEX.md, research-log.md, 주제별 .md, state.json)
├─ search-store/                # 검색 저장소 (store.sqlite3, searches.jsonl, pages/)
├─ test_intent_hint.py          # 요청 의도 요약 오프라인 단위 테스트 (2026-12-19)
└─ tmp/                         # 테스트와 평가 스크립트
local-llm/
├─ run-llama.sh                 # FrogNano-4B-2609 서버 기동 (watchdog이 호출)
├─ run-gemma.sh                 # Gemma 4 12B IT 서버 기동
└─ models/                      # GGUF 모델 파일
```

## 구성 요소

### relay (`relay.py`)
discord.py 게이트웨이 클라이언트예요(권한 intent: guilds, guild_messages, message_content, dm_messages).
- 메시지마다 **신호**를 판정하고, 일반 대화는 채널별로 **배치**로 모아요(조용해진 뒤 45초, 기술 신호가 있으면 20초 / 15개 / 4분 중 먼저 오는 것).
- 멘션·봇 메시지에 대한 답장은 배치를 거치지 않고 **즉시** 처리해요.
- 이미지 첨부는 웨이크 직전에 내려받아 로컬 경로를 페이로드에 넣어요(메시지당 최대 4장, 10 MB, 24시간 보관). bak70부터 보조 프론티어 모델이 이 경로의 이미지를 직접 열어 봐요.
- 모든 웨이크는 `gated_post` → gate를 거쳐요. gate 오류·타임아웃은 그냥 전달(fail-open)이에요.
- 백그라운드 루프: 리서치 신호 루프, 리서치 대기열 루프(15초 폴링), 이미지 정리, 하트비트 기록, 코드 요청 로컬 대체 루프(`local_fallback_loop`, 5초마다 대체 큐 확인, bak66).
- REST 폴러가 게이트웨이가 놓친 메시지를 보완해요.

### gate (`gate.py`)
`decide(kind, target, recent, now, extra, bot_id)`가 진입점이에요. 동기 함수이고 예외를 던지지 않아요(오류는 FORWARD).
설정은 `gate_config.json`을 mtime으로 다시 읽어요(재시작 불필요). 판단 단계는 [message-flow](message-flow.md) 참고.

### 로컬 모델 서버 (llama.cpp)
| 서버 | 포트 | 모델 | 용도 |
|---|---|---|---|
| FrogNano-4B-2609 | 127.0.0.1:8091 | FrogNano-4B-2609, Q4_K_M (`frognano-4b-2609-q4_k_m.gguf`) | 빠른 판단. 문법(grammar)으로 출력 제한, 생각 모드 끔 |
| Gemma 4 12B IT | 127.0.0.1:8092 | Gemma 4 12B IT, QAT Q4_0 (`gemma-4-12b-it-qat-q4_0.gguf`) | 답변 작성, 의도 확인, 인사·잡담·지식 목록 답변과 그 검수, 노트·검색 답변 판정의 대체 수단. `nice`로 우선순위를 낮춰요 |

- 둘 다 localhost에만 바인딩해요. 컨텍스트 4096, `--parallel 1`, `--ctx-checkpoints 2`, 프롬프트 캐시 한도(`--cache-ram`: FrogNano-4B-2609 640MB, Gemma 4 12B IT 256MB)를 둬요. 기본값(캐시 8GB)에서는 FrogNano-4B-2609가 12GB까지 커져 메모리 부족으로 종료된 적이 있어요.
- 스레드: FrogNano-4B-2609 `-t 4 -tb 4`, Gemma 4 12B IT `-t 4 -tb 8`. 생성 스레드(`-t`)는 합계가 코어 수(8)를 넘지 않게 4+4로 두었어요. 예전(`-t 8`과 `-t 4 -tb 6`)에는 둘이 동시에 돌 때 서로 CPU를 빼앗아 FrogNano-4B-2609의 생성 속도가 초당 약 3.4토큰까지 떨어졌어요(지금은 약 12토큰). 프롬프트 처리(`-tb`)는 bak56부터 Gemma 4 12B IT가 8코어를 모두 써서 약 1100토큰 프롬프트가 초당 25 → 47토큰이 됐고, 동시에 돌 때 FrogNano-4B-2609는 초당 약 90 → 77토큰이에요. 답변 생성 자체는 CPU에서 초당 약 4토큰 안팎이라 가장 큰 시간 비용이에요.
- **프롬프트 캐시.** 모든 요청에 `cache_prompt`를 켜서, 직전 요청과 앞에서부터 똑같은 구간은 다시 계산하지 않아요(서버당 슬롯 1개). `--cache-ram`은 예전 프롬프트의 계산 결과도 메모리에 보관해서, FrogNano-4B-2609의 서로 다른 작업(작업 유형, 분류, 끼어들기)이 번갈아 돌아도 각자의 고정된 지시문 부분은 재사용돼요. 그래서 프롬프트는 고정 지시문을 앞에, 바뀌는 내용을 뒤에 둬요. Gemma 4 12B IT의 답변 프롬프트도 약 700토큰의 시스템 프롬프트 부분이 재사용돼요. (`judge_reuse_prefix`로 판정이 답변 대화를 이어받는 방식은 Decisions API를 쓸 수 없어 Gemma 판정으로 돌아갈 때만 쓰여요.)
- FrogNano-4B-2609 호출은 `_llm_lock`, Gemma 4 12B IT 호출은 별도의 `_answer_lock`을 써요. 끼어들기 판단은 차례를 2초만 기다리고, 못 받으면 조용히 건너뛰어서(기본 설정) 이름 호출과 직접 호출을 막지 않아요. 직접 호출 처리 중에는 아예 모델을 부르지 않아요. 그래서 Gemma 4 12B IT가 느려도 이름 호출 판단은 기다리지 않아요.
- Gemma 4 12B IT가 죽었거나 바쁘면(대기 한도 초과) 답을 FrogNano-4B-2609에 대신 맡기지 않고 에이전트로 넘겨요. 노트·검색 답변의 판정은 Gemma 4 12B IT 없이 Perplexity Decisions API가 맡아요(Gemma 대체는 API를 쓸 수 없을 때만).
- Gemma 4 12B IT 끄기: 표식 파일을 만들면 기동 스크립트가 서버를 띄우지 않아요.
- 각 서버는 워치독이 30초마다 `run-*.sh`를 호출해서 살아 있게 해요.

### 지식 베이스 (`knowledge/`, `kb.py`, `kb_answer.py`)
리서치 작업(보조 프론티어 모델)이 쌓은 주제별 마크다운 노트와 `INDEX.md`. 자세한 내용은 [knowledge-and-research](knowledge-and-research.md).

### 로컬 우선 답변·검색·페이지 본문 (`local_first.py`, `search_store.py`, `page_markdown.py`)
`local_first.py`가 로컬 답변의 근거를 모아요: 가장 맞는 노트 발췌(900자), Perplexity Search API 결과(FrogNano-4B-2609가 쓴 검색어 최대 3개, `search-store/`에 저장·캐시), 상위 결과 페이지를 MarkItDown으로 변환한 구절(답변 전에 상위 3개를 최대 9초까지 미리 처리). 그다음 `kb_answer.try_answer`를 불러 Gemma 4 12B IT가 답을 쓰고 규칙 검사와 판정을 거쳐요. `page_markdown.py`는 대기 중인 페이지를 변환하는 백그라운드 작업도 돌리는데, 답변을 만드는 동안에는 멈춰요(`search-store/answer.busy`). 자세한 내용은 [knowledge-and-research](knowledge-and-research.md).

### 외부 API (Perplexity)
- **Search API** (`search_store.py`): 로컬 우선 답변의 검색 결과. 시간·일 단위 요청 한도와 캐시가 있어요.
- **Decisions API** (`kb_answer.py`): 노트·검색 답변의 판정, 모델 `pplx-decider-v1.3`. 쓸 수 없을 때만 Gemma 4 12B IT 판정으로 돌아가요.
- 둘은 저장소 밖 권한 600 파일의 같은 API 키를 써요. 밖으로 나가는 텍스트는 제한돼요([safety](safety.md)).

### 이벤트 루프 감시 (`loop_watch.py`, bak57)
relay 안에서 루프에 0.5초마다 도장을 찍고 별도 스레드가 지켜봐요. 평소에는 아무것도 기록하지 않고, 루프가 2초 넘게 막히면 `loop-lag`, 프로세스 전체가 멈췄으면 `process-pause`를 `relay.log`에 남겨요([operations](operations.md#게이트웨이-멈춤-진단-bak57)).

### 리서치 대기열 (`research_queue.py`)
노트에 없는 기술 질문을 줄 세워 두고 리서치 작업을 실행하고, 끝나면 로컬 모델이 후속 답변을 달아요.

### 루틴과 리서치 작업
FORWARD 답변은 보조 프론티어 모델 풀이 먼저 맡고(bak63) 에이전트 시스템의 루틴이 대체하며, 리서치는 bak62부터 이 서버에서 직접 도는 **보조 프론티어 모델** 작업이 맡아요. 셋 다 같은 파일 약속을 따라요.

1. **답변 루틴** — FORWARD는 먼저 보조 프론티어 모델 풀이 맡고, 풀이 못 맡을 때 relay가 웹훅(`routine_webhook.py`)으로 루틴을 깨워요. **루틴은 2026-12-12 21:11 KST부터 한동안 사용량 소진으로 웹훅이 HTTP 400으로 거부했어요.** 대화 맥락과 `brief`(노트 발췌)를 읽고, `reply.py`로 답글을 올려요. 레포 수정 요청은 PR로 처리해요(메인 커뮤니티 서버만). 추가 서버에서는 직접 답글만 해요.
2. **신호 기반 리서치 작업** (bak62부터 보조 프론티어 모델, `run.py signal`) — 리서치할 만한 신호가 있거나 대기열에 질문이 들어오면 relay가 백그라운드로 바로 실행해요(웹훅 없음). 대기열 질문과 채팅에서 나온 기술 주제를 조사해 `knowledge/` 노트로 정리하고, `state.json`에 채널별 커서를 저장해요.
3. **45분 주기 리서치 갱신 작업** (bak62부터 보조 프론티어 모델, `run.py scheduled`) — watchdog가 살려 두는 `scheduler.sh`가 45분마다 실행해요(bak67, `research_scheduled_interval_s` 2700). 먼저 스크립트가 대기열과 갱신 대상 노트를 싸게 확인하고, 할 일이 없으면 모델을 부르지 않고 끝나요. 할 일이 있으면 먼저 대기열에 남은 질문을 처리하고, 이어서 최근 5시간 안에 실제로 읽힌 노트(답변 루틴의 `참조` 기록, 로컬 노트 답변 조회)만 골라 내용이 오래되었는지 확인하고 보강해요. 15분 안에 수정됐거나 갱신한 지 60분이 안 된 노트는 건너뛰고, 한 번에 최대 2개만 갱신해요. 대상이 없으면 바로 끝나요.

리서치 작업은 한 번에 하나만 돌고(파일 잠금), 실행 중에 온 신호는 버리지 않고 모아 두었다가 끝난 뒤 한 번 더 실행해요. 시간 제한은 신호 15분, 정기 10분이고, 실행 기록은 `runs.jsonl`, 전체 출력은 `logs/`에 남아요. 루틴과 리서치 작업은 relay와 **파일로만** 약속을 맺어요(대기열 파일은 relay 소유, 완료 파일은 리서치 작업이 추가). 서로의 내부를 몰라도 돼요.

### 워치독 (`watchdog.sh`)
30초마다 relay 프로세스와 하트비트를 확인해요. 프로세스가 없거나 하트비트가 180초 넘게 갱신되지 않으면 재시작하고, 사용량 안내 스크립트, 로컬 모델 서버, 45분 리서치 갱신 스크립트(bak62), keepawake를 함께 살려 둬요. `start.sh`는 워치독이 없을 때만 띄워요.

### 보조 스크립트
- `reply.py` — 답글 게시. 이미 답했거나(중복), `--direct` 없이 120초 안에 같은 채널에 썼다면 건너뛰어요. 멘션은 사용자 멘션만 허용하고 `@everyone`, `@here`, 역할 멘션은 막아요. 답장 대상에게 알림은 가지 않아요.
- `history.py` — 채널 최근 메시지 조회(첨부 포함).
- `typing_indicator.py` — 처리 중 "입력 중" 표시.
- `usage_notice.py` — 답변 루틴이 15분 넘게 응답하지 못한 직접 호출에 "지금은 응답할 수 없는 상태예요."라고만 알려요(모델 없음). gate가 일부러 건너뛴 메시지는 제외해요.
- `repo_scope.py` — 요청된 레포가 운영자가 관리하는 레포인지(그리고 보관 상태가 아닌지) 확인해요.
- `coauthor.py` — PR 커밋에 요청자를 공동 작성자로 남기는 트레일러를 만들어요.

## 데이터 파일 (런타임, 저장소에는 없음)

| 파일 | 주인 | 내용 |
|---|---|---|
| `gate_config.json` | 사람 | gate·큐·가드 설정 (핫 리로드) |
| `gate-log.jsonl` | relay | 판단 기록: 결정, 이유, 라벨, 작업 유형, 노트 답변 정보, 서버 이름 |
| `gate_skipped.json` | relay | gate가 로컬에서 처리해 안내 스크립트가 건너뛸 메시지 |
| `research_buffer.json`, `research_state.json` | relay | 리서치 신호 버퍼, 마지막 웨이크 시각 |
| `research-queue.jsonl` | relay (리서치 작업은 읽기만) | 대기열 항목과 상태 |
| `research-done.jsonl` | 리서치 작업 (추가만) | 항목 완료/실패 기록 |
| `research-queue-log.jsonl`, `research-gate-log.jsonl` | relay | 이벤트 로그 |
| `name-call-log.jsonl`, `brief-log.jsonl` | relay | 이름 호출 판단, 웨이크 브리프 기록 |
| `interject-log.jsonl` | relay | 끼어들기 판단 (확률, 결정, 규칙 비교, 대체 이유) |
| `frontier/usage.json`, `dispatch-log.jsonl`, `local-fallback-queue.jsonl`, `routine-state.json`, `logs/` | 풀, relay | 모델별 사용률·쿨다운, 선택 기록, 코드 요청 로컬 대체 큐, 마지막 루틴 전달 결과(상태 코드와 시각만), 실행별 전체 출력 (bak63, bak66) |
| `search-store/**` | relay, 페이지 작업 | Perplexity Search API 결과(`store.sqlite3`, `searches.jsonl`), 변환된 페이지(`pages/`), `answer.busy` 표식 |
| `quiet_prompted.json`, `last_seen.json`, `usage_notice_state.json` | relay | 끼어들기 쿨다운, 폴러 위치, 안내 상태 |
| `heartbeat` | relay | 워치독이 읽는 생존 신호 |
| `knowledge/**` | 리서치 작업, 답변 루틴(`참조` 기록) | 노트, 목차, 리서치 로그, 커서 |
| `research/runs.jsonl`, `logs/`, `payloads/` | 리서치 작업 | 실행 기록(시작·끝·종료 코드·소요 시간), 전체 출력, 받은 웨이크 payload (bak62) |

## 비밀 정보
봇 토큰과 웹훅 시크릿은 **환경 변수**(그리고 권한 600 파일 하나)로만 전달하고, 디스크의 설정·로그에는 남기지 않아요. 로그에는 상태 코드만 찍어요.

## 보조 프론티어 모델 풀 (bak63, bak65)
- **세 개의 보조 프론티어 모델:** 이 서버에서 헤드리스로 도는 보조 프론티어 모델이 세 개예요(bak63에서 두 개, bak65에서 세 번째를 더했어요). `frontier/pool.py`가 그때그때 여유가 있는 쪽을 골라 일을 맡겨요.
- **맡는 일:** 리서치(신호·대기열 웨이크, 45분 갱신)와 FORWARD 작업(도구가 필요한 작업, 레포 수정 PR, 로컬로 답하지 못한 질문, 리서치 대기열의 후속 전달)이에요.
- **사용량 측정:** 세 모델 모두 요금제 사용률(%)과 초기화 시각을 읽을 수 있어요. 첫째는 실행 출력의 사용량 이벤트(5시간 창, 7일 창)에서, 둘째는 세션 기록의 사용량 정보(기본 창, 보조 창)에서, 셋째는 사용량 조회 명령의 주간 한도 남은 비율(사용률로 바꿔 저장)에서 읽어 `frontier/usage.json`에 저장해요. 고르기 직전에 가장 최근 기록으로 다시 갱신하고(셋째는 1분에 한 번, 모델 호출 없는 조회), 초기화 시각이 지난 창은 0%로 봐요. 셋째의 사용량을 한 번도 읽지 못했다면 여유를 모르는 것으로 취급해요.
- **선택 규칙:** 쿨다운 중이거나 어느 창이든 사용률이 85% 이상이면 제외 → 남은 모델 중 여유가 큰 쪽 → 차이가 10%p 이내면 최근에 덜 쓴 쪽, 그다음 설정의 선호 순서예요. 여유를 모르는 모델은 여유를 아는 모델보다 뒤에 두고, 아는 모델이 하나도 없을 때만 써요.
- **한도·인증·실행 불가 오류(한도 초과, 로그아웃, 실행 파일 없음):** 그 모델은 초기화 시각까지(모르면 30분) 쿨다운에 들어가고, 아직 아무것도 게시하지 않았다면 바로 다른 모델로 다시 시도해요.
- **동시 실행:** 모델마다 한 번에 하나만 돌아요. 리서치와 FORWARD는 서로 다른 모델에서 동시에 돌 수 있어요. 모두 바쁘면 직접 호출은 60초, 그 밖의 FORWARD는 180초, 리서치는 120초까지 기다려요.
- **대체 경로(루틴):** 여유 있는 모델이 없거나, 기다려도 자리가 나지 않거나, 실행이 아무것도 게시하지 못하고 실패하면 예전처럼 답변 루틴 웹훅으로 넘겨요. 넘기기 전에 봇이 그 채널에 이미 게시했는지 확인해서 두 번 답하지 않아요. 리서치는 여유가 없으면 대기열에 남고, 기존의 "2시간 뒤 루틴으로 전달" 규칙이 그대로 적용돼요.
- **답변 지침:** 답변 루틴 지침 원본을 그대로 쓰고 세 군데만 바꿔요. payload는 실행 안에 바로 넣고, 문제를 알리는 상위 호출 대신 마지막 줄에 "FATAL:"을 남기며(실패로 처리), X 검색 도구 대신 웹 검색을 써요. reply.py 사용법, 절제 규칙, dev 브랜치 기준 PR과 공동 저자 표기, 안전 규칙, 모델 이름을 말하지 않는 규칙은 그대로예요.
- **시간 제한:** 레포 요청 15분, 그 밖의 FORWARD 8분이에요. 리서치는 신호 15분, 정기 10분 그대로예요.
- **권한:** 사람이 승인을 눌러야 하는 단계 없이 돌아요. 첫째는 허용 도구 목록과 묻지 않는 모드, 둘째는 승인 없음과 샌드박스 없는 전체 접근(bak64)과 실시간 웹 검색, 셋째는 모든 도구 요청을 묻지 않고 자동 승인하는 모드(작업 폴더 신뢰 확인도 건너뜀)로 돌아요. 그래서 셋 다 셸, 네트워크, 홈 폴더의 설정·캐시 쓰기가 가능해요(실제 점검: 로그인 확인, 설정 폴더 쓰기, 캐시 폴더 만들기, 저장소 원격 조회). 실행 환경에서는 웹훅 시크릿과 Perplexity 키를 빼요.
- **기록:** `frontier/dispatch-log.jsonl`(고른 모델, 이유, 건너뛴 모델과 이유, 대체 경로 이유), 게이트 로그의 `forward_via`(`pool` 또는 `routine`), 전체 출력은 `frontier/logs/`(600 권한)에 남아요.
- **설정(gate_config.json, 실행마다 다시 읽음):** `forward_backend`(`pool` 기본, `routine`이면 예전처럼 바로 웹훅), `pool_engines`(모델 목록, 지금은 세 개), `pool_preference`, `pool_max_used_percent` 85, `pool_tie_margin` 10, `pool_cooldown_default_s` 1800, `pool_forward_wait_direct_s` 60, `pool_forward_wait_s` 180, `pool_forward_timeout_s` 480, `pool_forward_timeout_repo_s` 900, `pool_research_wait_s` 120.
- **확인과 테스트:** `python3 frontier/pool.py status`(모델별 사용률·여유·쿨다운·다음 선택), `python3 tmp/pool_test63.py`(8개, 모델 호출 없음), `python3 tmp/pool_test65.py`(8개, 세 모델 선택과 셋째 모델의 출력·사용량 해석, 가짜 실행 파일 사용, 모델 호출 없음).
- **롤백(셋째 모델만):** `pool_engines`에서 그 항목만 지우면 돼요(재시작 필요 없음). 실행 파일이 없거나 로그아웃 상태면 알아서 쿨다운에 들어가 건너뛰어요.
- **코드 요청(bak66):** 코드를 요구하는 직접 호출은 로컬 답변을 건너뛰고 곧바로 풀로 FORWARD해요(풀 → 답변 루틴 → 둘 다 안 될 때만 로컬 경로). 판별은 규칙만 쓰고(`code_request.py`), 프론티어 사용 가능 여부는 풀의 쿨다운·사용률과 루틴 전달 상태로 미리 판단해요. [message-flow](message-flow.md)의 bak66 절을 보세요. bak69부터 짧은 "언어 + 코드" 요청도 잡고, 봇 답변에 이어진 후속은 부모가 코드 요청이었거나 답변이 프론티어 쪽에서 나왔으면 이어받아요(출처 기록 reply_origin.py, 설정 code_request_inherit).
- **롤백:** `"forward_backend": "routine"`(재시작 필요 없음), 또는 `.bak63` 파일을 되돌리고 relay를 재시작해요.
