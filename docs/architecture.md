# Architecture / 구성 요소

**한국어** | [English](architecture.en.md)

이 문서의 구조도와 별개로, 메시지 처리 흐름·모듈 의존·상태 전이를 보여 주는 UML 다이어그램은 [uml.md](uml.md)에 있어요.

## 개요

```
discord-relay/                  # 프로젝트 레이아웃 (상대 경로)
├─ relay.py                     # 디스코드 게이트웨이 클라이언트, 신호 판정, 배치, 웹훅 POST, 큐 루프
├─ gate.py                      # decide(): 규칙 + FrogNano-4B-2609 + Gemma 4 12B IT 판단
├─ kb.py / kb_answer.py         # 노트 검색(BM25 + 고유 이름 규칙) / 노트 기반 답변 생성·규칙 검사·판정
├─ local_first.py               # 로컬 우선 답변: 노트 + Perplexity Search API·보조 검색 결과 + 페이지 구절 → kb_answer
├─ request_intent.py            # 요청 의도 한 문장 요약 (FrogNano-4B-2609) → 노트 답변 프롬프트 참고 (2026-12-19)
├─ search_store.py              # Perplexity Search API·보조 검색(복수의 검색엔진 failover) 클라이언트, 축적 검색 저장소, 검색 캐시·요청 한도
├─ page_markdown.py             # 결과 페이지 → Markdown(MarkItDown), 백그라운드 변환(DBOS 큐가 요청), 상위 3개 미리 처리
├─ loop_watch.py                # 이벤트 루프·프로세스 멈춤 기록
├─ research_gate.py             # 리서치 웨이크 판단과 리서치 작업 실행
├─ research/                    # run.py(signal/scheduled/precheck), scheduler.sh, 저장된 지침, runs.jsonl, logs/
├─ research_queue.py            # 리서치 대기열 파일(research-queue.jsonl)과 상태 관리
├─ dbos_runtime.py              # DBOS 3.9.0 (SQLite) 영속 큐·워크플로: 리서치 대기열, 로컬 대체, 페이지 변환 (2026-12-20)
├─ schemas.py                   # msgspec 0.23.0 스키마 검증: gate_config.json, DBOS 페이로드, JSONL 대기열 레코드 (2026-12-20)
├─ r2_notes.py                  # S3 호환 객체 저장소(Cloudflare R2)와 knowledge/ 노트 동기화 (2026-12-20)
├─ r2_pages.py                  # 변환된 마크다운 페이지(search-store/pages/*.md) R2 동기화·온디맨드 캐시 (2026-12-21)
├─ d1_search_store.py           # 검색 결과·청크 DB Cloudflare D1 영구 저장·증분 동기화·콜드스타트 복원 (2026-12-21)
├─ name_call.py                 # 이름 호출 판단 (FrogNano-4B-2609 YES/NO, 실패 시 규칙)
├─ interject.py                 # 끼어들기 판단 (FrogNano-4B-2609, 프롬프트는 interject_prompt_d.txt)
├─ lang.py                      # 답변 언어 판정(영어 메시지 → 영어 답변), 모델 호출 없음
├─ doc_attach.py                # 문서 첨부를 MarkItDown으로 변환해 로컬 답변 경로에 넘김
├─ media_local.py               # 이미지·오디오·비디오 첨부를 로컬 Gemma 4 12B IT 한 번의 멀티모달 호출로 먼저 답함, 실패하면 프론티어 쪽 (2026-12-20)
├─ image_local.py               # media_local.py를 다시 내보내는 호환 모듈
├─ audio_local.py               # media_local.py를 다시 내보내는 호환 모듈
├─ deep_research.py             # 심층 조사 요청 인식, 모델 호출 없음
├─ selfmod.py                   # 소유자의 봇 수정 요청 실행: git 기준 커밋 기록, 검증 뒤 커밋·푸시, 실패 시 git 되돌림 (2026-12-19)
├─ prefilter.py                 # 기술 신호 정규식
├─ reply.py                     # 답글 게시 (중복·쿨다운 방지)
├─ code_request.py              # 코드 요청 탐지 정규식, 모델 호출 없음
├─ reply_origin.py              # 답변 출처 기록(프론티어/로컬, 코드 요청 여부) 저장·조회, 최대 300건
├─ routine_webhook.py           # 답변 루틴 웹훅 호출과 마지막 결과 기록 (비밀은 환경 변수에서만)
├─ frontier/                    # 보조 프론티어 모델 풀: pool.py, local_fallback.py, usage.json, dispatch-log.jsonl, local-fallback-queue.jsonl, logs/
├─ history.py, typing_indicator.py, typing_loop.py, usage_notice.py, repo_scope.py, coauthor.py
├─ watchdog-routine-check.py    # 워치독 루틴의 점검 스크립트, 직전 실행 뒤 180초 안의 중복 실행은 건너뜀
├─ start.sh, watchdog.sh, keepawake.sh
├─ gate_config.json             # 핫 리로드 설정 (schemas.py의 GateConfig로 검증)
├─ knowledge/                   # 지식 노트 (INDEX.md, research-log.md, 주제별 .md, state.json)
├─ search-store/                # 검색 저장소 (store.sqlite3, searches.jsonl, pages/)
├─ test_intent_hint.py          # 요청 의도 요약 오프라인 단위 테스트 (2026-12-19)
├─ test_dbos_runtime.py         # DBOS 영속 파이프라인 오프라인 테스트 (2026-12-20)
├─ test_schemas.py              # msgspec 스키마 검증 오프라인 테스트 (2026-12-20)
├─ test_r2_notes.py             # 객체 저장소 노트 동기화 오프라인 단위 테스트 (2026-12-20)
├─ test_d1_r2_cache.py          # D1·R2 동기화, 3단계 캐시, 콜드스타트 복원 오프라인 단위 테스트 (2026-12-21)
├─ test_user_urls.py            # 사용자가 적은 URL 추출·안전 검사·저장·재활용 오프라인 단위 테스트 (2026-12-21)
├─ test_serpapi_search.py       # 복수의 검색엔진 failover 오프라인 단위 테스트 (2026-12-20)
├─ dbos_system.sqlite, dbos_delivered.sqlite  # DBOS 상태, 중복 전송 방지 장부 (런타임, 저장소에는 없음)
└─ tmp/                         # 테스트와 평가 스크립트
local-llm/
├─ run-llama.sh                 # FrogNano-4B-2609 서버 기동 (watchdog이 호출)
├─ run-gemma.sh                 # Gemma 4 12B IT 서버 기동
├─ llamacpp/linux-x64/llama-welsonjs-b9871.390c307.2/  # 고정된 welsonjs llama-server (b9871.390c307.2)
└─ models/                      # GGUF 모델 파일
```

## 구성 요소

### relay (`relay.py`)
discord.py 게이트웨이 클라이언트예요(권한 intent: guilds, guild_messages, message_content, dm_messages).
- 메시지마다 **신호**를 판정하고, 일반 대화는 채널별로 **배치**로 모아요(조용해진 뒤 45초, 기술 신호가 있으면 20초 / 15개 / 4분 중 먼저 오는 것).
- 멘션·봇 메시지에 대한 답장은 배치를 거치지 않고 **즉시** 처리해요.
- 이미지 첨부는 웨이크 직전에 내려받아 로컬 경로를 페이로드에 넣어요(메시지당 최대 4장, 10 MB, 24시간 보관). 봇을 부르는 실시간 메시지(`direct` / `bot-followup`)나 답장·멘션만 있는 답장이 가리키는 메시지의 이미지·오디오(음성 메시지 포함)·비디오 첨부는 `media_local.py`가 로컬 Gemma 4 12B IT에 한 번의 멀티모달 호출로 먼저 보내고, 실패하면 `(None, info)`를 돌려주고 `gate.py`가 프론티어 쪽으로 넘겨요. 그때 보조 프론티어 모델이 내려받은 이미지 경로를 직접 열어 봐요. 오디오는 `ffmpeg`로 16 kHz 모노 WAV로 바꾸고, 비디오는 `ffprobe`로 스트림을 확인한 뒤 `ffmpeg`로 대표 프레임(최대 768 px, 1–4장)과 필요하면 음성 트랙을 뽑아요.
- 모든 웨이크는 `gated_post` → gate를 거쳐요. gate 오류·타임아웃은 그냥 전달(fail-open)이에요.
- DBOS 기동: `main()`이 같은 asyncio 루프에서 `DBOS.launch()`를 불러 영속 백그라운드 큐를 띄워요(아래 "영속 백그라운드 파이프라인" 절).
- 기동 때 노트 받기: `asyncio.create_task`와 `asyncio.to_thread(r2_notes.pull)`로 객체 저장소의 연구 노트를 백그라운드에서 받아요. 이어서 로컬 검색 저장소가 비어 있으면 `d1_search_store.bootstrap_if_empty()`로 D1에서 복원해요. 디스코드 게이트웨이 준비를 늦추지 않고, 실패해도 계속 떠요(fail-open). 아래 "객체 저장소 노트 동기화" 절.
- 백그라운드 루프: 리서치 신호 루프, 리서치 대기열 루프(15초마다 대기·완료·타임아웃 항목을 찾아 DBOS 워크플로에 넣음), 이미지 정리, 하트비트 기록, 코드 요청 로컬 대체 루프(`local_fallback_loop`, 5초마다 `frontier/local-fallback-queue.jsonl`의 항목을 DBOS 큐로 옮김), 페이지 변환 주기 루프(`page_markdown_poll_loop`, DBOS 페이지 변환 워크플로를 넣음), 원격 동기화 루프(`_cloud_sync_loop`, 300초마다 D1 동기화, 900초마다 노트 동기화).
- REST 폴러가 게이트웨이가 놓친 메시지를 보완해요.

### gate (`gate.py`)
`decide(kind, target, recent, now, extra, bot_id)`가 진입점이에요. 동기 함수이고 예외를 던지지 않아요(오류는 FORWARD).
설정은 `gate_config.json`을 mtime으로 다시 읽어요(재시작 불필요). 판단 단계는 [message-flow](message-flow.md) 참고.

### 로컬 모델 서버 (llama.cpp)
- **llama.cpp 버전 고정 (2026-12-21):** 세 서버(:8091 FrogNano-4B-2609, :8092 Gemma 4 12B IT, :8094 Hy-MT3-1.8B)는 `gnh1201/welsonjs` 저장소 `native/llamacpp`의 **`b9871.390c307.2`** 버전(커밋 `390c307752ab78fd8189f359d6954c9ba1be74af`, `STQ1_0` 양자화를 위한 `0001-stq1_0.patch` 포함, 패치 `0001-stq1_0`·`0002-bitnet-i2s`·`0003-windows-build`·`0004-embeddinggemma2`·`0005-spark2_5` 적용)으로 빌드한 `llama-server`로 실행해요. 실행 파일은 `/workspace/local-llm/llamacpp/linux-x64/llama-welsonjs-b9871.390c307.2/llama-server`이고, `run-llama.sh`, `run-gemma.sh`, `run-mt.sh`가 이 경로를 가리켜요. 빌드는 `native/llamacpp/build-llamacpp.sh`로 해요. 이전에는 공식 llama.cpp 빌드 `llama-b13545`(커밋 `681ace6c6`)를 썼어요. **앞으로도 llama.cpp는 이 welsonjs 버전(`b9871.390c307.2`)만 쓰고, 공식 릴리스나 다른 버전의 llama.cpp로 바꾸지 않아요.** 버전을 바꿔야 하면 소유자가 정한 welsonjs 버전으로만 바꾸고 이 문서의 버전 표기도 함께 고쳐요.
| 서버 | 포트 | 모델 | 용도 |
|---|---|---|---|
| FrogNano-4B-2609 | 127.0.0.1:8091 | FrogNano-4B-2609, Q4_K_M (`frognano-4b-2609-q4_k_m.gguf`) | 빠른 판단. 문법(grammar)으로 출력 제한, 생각 모드 끔 |
| Gemma 4 12B IT | 127.0.0.1:8092 | Gemma 4 12B IT, QAT Q4_0 (`gemma-4-12b-it-qat-q4_0.gguf`) | 답변 작성, 의도 확인, 인사·잡담·지식 목록 답변과 그 검수, 노트·검색 답변 판정의 대체 수단, 이미지·오디오·비디오 첨부의 로컬 이해. `--mmproj`로 기동하고 비전·오디오 입력을 켜요. `nice`로 우선순위를 낮춰요 |
| Hy-MT3-1.8B | 127.0.0.1:8094 | Hy-MT3-1.8B, STQ1_0 1.25-bit (`Hy-MT3-1.8B-1.25bit.gguf`, 441 MiB) | 한국어·영어 외 축적 자료(웹 페이지 아카이브·검색 스니펫·지식 노트)의 영어 번역 전담 (`mt_translate.py`). `-t 2 -tb 2 -c 4096 --parallel 1 -fa on -ctk q8_0 -ctv q8_0 --cache-ram 256 --jinja`, `nice -n 10`, RSS 약 632–647 MiB, 실측 14.5–14.9 tok/s |

- 둘 다 localhost에만 바인딩해요. 컨텍스트 4096, `--parallel 1`, `--ctx-checkpoints 2`, 프롬프트 캐시 한도(`--cache-ram`: FrogNano-4B-2609 640MB, Gemma 4 12B IT 768MB)를 둬요. 기본값(캐시 8GB)에서는 FrogNano-4B-2609가 12GB까지 커져 메모리 부족으로 종료된 적이 있어요. Gemma 4 12B IT는 KV 캐시를 q8_0으로 양자화하고(`-fa on -ctk q8_0 -ctv q8_0`) 프롬프트 캐시 한도를 256MB에서 768MB로 늘렸어요. 예전에는 저장된 프롬프트 상태(약 257–1311MiB)가 256MB 한도를 넘어 거의 매번 버려졌고, q8_0에서도 약 1900토큰 프롬프트의 상태가 약 697MiB라 512MB로는 부족했어요. 768MB에서는 다른 요청이 사이에 끼어도 약 1900토큰 프롬프트의 앞부분이 복원돼, 다시 계산하는 토큰이 1903개에서 39개로 줄었어요(약 40초 → 2.2초).
- 스레드: FrogNano-4B-2609 `-t 4 -tb 4`, Gemma 4 12B IT `-t 8 -tb 8`(2026-12-21부터, 이전 `-t 4`). 생성 스레드(`-t`)는 2026-12-21 전까지 합계가 코어 수(8)를 넘지 않게 4+4로 두었어요. 예전(`-t 8`과 `-t 4 -tb 6`)에는 둘이 동시에 돌 때 서로 CPU를 빼앗아 FrogNano-4B-2609의 생성 속도가 초당 약 3.4토큰까지 떨어졌어요(지금은 약 12토큰). 프롬프트 처리(`-tb`)는 Gemma 4 12B IT가 8코어를 모두 써서 약 1100토큰 프롬프트가 초당 25 → 47토큰이 됐고, 동시에 돌 때 FrogNano-4B-2609는 초당 약 90 → 77토큰이에요. 답변 생성 자체는 CPU에서 초당 약 4토큰 안팎이었고(2026-12-21 조정 뒤 약 9토큰) 가장 큰 시간 비용이에요. 2026-12-21에 Gemma 4 12B IT의 생성 스레드를 4에서 8로 올렸어요. 같은 조건에서 생성 속도는 `-t 4`(f16 KV) 약 5.4토큰/초, `-t 6` 약 7.4–7.5토큰/초, `-t 8` 약 8.6–9.3토큰/초였어요. 둘이 동시에 생성할 때 FrogNano-4B-2609의 생성 속도는 Gemma `-t 6`과 `-t 8` 모두 약 8.5–8.6토큰/초로 비슷했어요(혼자 돌 때 약 9.2토큰/초).
- **MTP 스페큘레이티브 디코딩 (2026-12-21):** Gemma 4 12B IT(:8092)는 `run-gemma.sh`에서 MTP 드래프터 `mtp-gemma-4-12B-it.gguf`(Gemma 4 12B용 `gemma4-assistant`, 423M, 242 MiB)를 `--model-draft`로 함께 올리고 `--spec-type draft-mtp --spec-draft-n-max 4`로 기동해요. 드래프트 스레드는 따로 지정하지 않아 생성 스레드와 같은 8개를 쓰고, `--mmproj` 멀티모달 입력도 그대로 켜져 있어요. 같은 한국어 질문(생각 끔, `temperature: 0`, 최대 180토큰)으로 재 보면 생성 속도가 적용 전 초당 8.97토큰에서 적용 뒤 초당 14.37–14.56토큰으로 약 1.6배 빨라졌고, 초안 수락률은 57.1%(생성 217개 중 124개 수락, 평균 길이 3.25)였어요. 짧은 프롬프트(40토큰)의 처리 속도는 초당 26.17 → 28.74토큰이었고, 출력 문장은 적용 전과 같았어요. 서버 프로세스의 상주 메모리는 약 8.1 GiB에서 약 9.9 GiB로 늘었고, `/slots`의 `is_processing` 형식은 그대로예요. 드래프터 파일이 없거나 `GEMMA_SPEC=0`이면 예전처럼 드래프터 없이 기동해요.
- **FrogNano-4B-2609 KV 캐시 양자화 (2026-12-21):** `run-llama.sh`가 FrogNano-4B-2609(:8091)도 `-fa on -ctk q8_0 -ctv q8_0`으로 기동해 KV 캐시를 q8_0으로 둬요(이전에는 기본 f16, Flash Attention 자동). 같은 한국어 질문(생각 끔, `temperature: 0`, 최대 180토큰)으로 재 보면 생성 속도가 적용 전 초당 8.34토큰에서 적용 뒤 초당 8.87–8.90토큰으로 약 7% 빨라졌고, 짧은 프롬프트(37토큰) 처리 속도는 초당 46.53 → 50.63토큰, 전체 소요 시간은 22.3초 → 20.8초(프롬프트 캐시 적중 시 20.4초)였어요. 출력은 자연스러운 한국어로 적용 전과 거의 같고 표현만 조금 달랐어요. 새로 기동한 프로세스의 상주 메모리는 약 4.5–4.6 GiB(스왑 0)로, 오래 돌던 이전 프로세스(상주 약 3.5 GiB, 스왑 약 181 MiB)보다 커 보이지만 늘어난 부분은 대부분 메모리에 올라온 모델 파일 페이지(약 1.5 GiB)예요. 시스템 전체로는 가용 메모리가 약 1.8 GiB → 2.2 GiB, 스왑 사용량이 631 → 369 MiB로 나아졌어요.
- **FrogNano-4B-2609 이미지 입력 (2026-12-21):** `run-llama.sh`가 FrogNano-4B-2609(:8091)를 멀티모달 프로젝터 `mmproj-FrogNano-4B-2609-bf16.gguf`(675,568,832바이트)와 함께 `--mmproj`로 기동해 이미지 입력을 받아요. 파일이 없거나 `FROGNANO_MMPROJ=0`이면 예전처럼 텍스트 전용으로 기동해요. `/props`의 입력 형식은 비전·비디오 켜짐, 오디오 꺼짐이에요. 빨간 사각형과 파란 원이 있는 테스트 이미지에 "이미지에는 빨간색 정사각형과 파란색 원이 있습니다."라고 답했어요(4.2초, 생각 끔). 기동 직후 프로세스 상주 메모리는 약 5.8 GiB로 이전 약 4.0 GiB보다 늘었고, 시스템 가용 메모리는 약 3.8 GiB → 3.4 GiB였어요. 이 덕분에 Gemma 4 12B IT 대신 FrogNano-4B-2609가 답하는 경우(API의 Gemma 바쁨·실패 대체, Discord의 Gemma 바쁨 선답변·오류 대체·넘기기 전 예비 답변)에도 첨부 이미지를 그대로 볼 수 있어요.
- **프롬프트 캐시.** 모든 요청에 `cache_prompt`를 켜서, 직전 요청과 앞에서부터 똑같은 구간은 다시 계산하지 않아요(서버당 슬롯 1개). `--cache-ram`은 예전 프롬프트의 계산 결과도 메모리에 보관해서, FrogNano-4B-2609의 서로 다른 작업(작업 유형, 분류, 끼어들기)이 번갈아 돌아도 각자의 고정된 지시문 부분은 재사용돼요. 그래서 프롬프트는 고정 지시문을 앞에, 바뀌는 내용을 뒤에 둬요. Gemma 4 12B IT의 답변 프롬프트도 약 700토큰의 시스템 프롬프트 부분이 재사용돼요. (`judge_reuse_prefix`로 판정이 답변 대화를 이어받는 방식은 Decisions API를 쓸 수 없어 Gemma 판정으로 돌아갈 때만 쓰여요.)
- FrogNano-4B-2609 호출은 `_llm_lock`, Gemma 4 12B IT 호출은 별도의 `_answer_lock`을 써요. 끼어들기 판단은 차례를 2초만 기다리고, 못 받으면 조용히 건너뛰어서(기본 설정) 이름 호출과 직접 호출을 막지 않아요. 직접 호출 처리 중에는 아예 모델을 부르지 않아요. 그래서 Gemma 4 12B IT가 느려도 이름 호출 판단은 기다리지 않아요.
- Gemma 4 12B IT가 죽었거나 바쁘면(대기 한도 초과) 답을 FrogNano-4B-2609에 대신 맡기지 않고 에이전트로 넘겨요. 노트·검색 답변의 판정은 Gemma 4 12B IT 없이 Perplexity Decisions API가 맡아요(Gemma 대체는 API를 쓸 수 없을 때만).
- Gemma 4 12B IT 끄기: 표식 파일을 만들면 기동 스크립트가 서버를 띄우지 않아요.
- 각 서버는 워치독이 30초마다 `run-*.sh`를 호출해서 살아 있게 해요.

### 지식 베이스 (`knowledge/`, `kb.py`, `kb_answer.py`)
리서치 작업(보조 프론티어 모델)이 쌓은 주제별 마크다운 노트와 `INDEX.md`. 로컬 `knowledge/`는 BM25 검색용 빠른 디스크 캐시이고, 같은 노트는 S3 호환 객체 저장소(Cloudflare R2)와 맞춰요. 자세한 내용은 [knowledge-and-research](knowledge-and-research.md).

### 로컬 우선 답변·검색·페이지 본문 (`local_first.py`, `search_store.py`, `page_markdown.py`)
`local_first.py`가 로컬 답변의 근거를 모아요: 가장 맞는 노트 발췌(900자), Perplexity Search API와 보조 검색(복수의 검색엔진 failover) 결과(FrogNano-4B-2609가 쓴 검색어 최대 3개, `search-store/`에 저장·캐시), 상위 결과 페이지를 MarkItDown으로 변환한 구절(답변 전에 상위 3개를 최대 9초까지 미리 처리). 2026-12-21부터 메시지 본문에 직접 적은 공개 `http(s)` URL도 `search_store.extract_user_urls()`·`record_user_urls()`로 저장해 미리 처리 대상과 근거 앞쪽에 넣고, 이미 변환된 페이지가 있으면 바로 본문을 써요(안전 규칙은 [knowledge-and-research](knowledge-and-research.md)). 그다음 `kb_answer.try_answer`를 불러 Gemma 4 12B IT가 답을 쓰고 규칙 검사와 판정을 거쳐요. `page_markdown.py`의 대기 중 페이지 변환은 DBOS 큐가 별도 프로세스로 실행하고, 답변을 만드는 동안에는 멈춰요(`search-store/answer.busy`). 자세한 내용은 [knowledge-and-research](knowledge-and-research.md).

### Gemma 4 12B IT 바쁨 대응과 예비 답변 (2026-12-21)
새 모듈 `gemma_busy_followup.py`는 Discord 직접 호출에서 Gemma 4 12B IT가 바쁠 때 FrogNano-4B-2609의 빠른 선답변과, Gemma가 한가해진 뒤의 후속 답변을 맡아요. 새 모듈 `frognano_preliminary_ack.py`는 리서치 대기열(QUEUE)이나 프론티어 쪽(FORWARD)으로 넘기기 전에 다는 확인 답글을 FrogNano-4B-2609의 예비 답변으로 바꾸고, 올린 예비 답변 ID를 `preliminary_acks.json`에 기록해요. 영어 메시지에는 영어 지침으로 영어 예비 답변을 써요(2026-12-21부터). 동작과 설정은 [message-flow](message-flow.md)의 "6단계" 절을 보세요.

### 외부 API (Perplexity, 복수의 검색엔진 failover)
- **Search API** (`search_store.py`): 로컬 우선 답변의 검색 결과. 시간·일 단위 요청 한도와 캐시가 있어요.
- **복수의 검색엔진 failover** (`search_store.py`, 2026-12-20): Perplexity Search API를 보완하는 보조 검색 제공자(설정된 검색 엔진 `serpapi_engine`)로, 실패해도 답변을 막지 않아요(fail-open). 기본 `serpapi_mode` `"fallback"`에서는 Perplexity 키가 없거나 실패하거나 결과가 비었을 때만 부르고, `"merge"`이면 두 결과를 URL 기준으로 합쳐요. `organic_results`를 기존 검색 결과 형식으로 바꿔 같은 캐시·저장소에 넣어요. HTTP 429·401·403·5xx, JSON `"error"`, 시간 초과, 네트워크 오류, 깨진 JSON, 키 없음은 조용히 무시하고, 401·403·429나 할당량·인증 오류 뒤에는 `serpapi_cooldown_s`(900초) 동안 메모리 쿨다운을 둬요. 키는 클라우드 비밀 저장소(Key Vault)에서 읽어 저장소 밖 권한 0600 파일 `~/.config/discord-relay/serpapi.key`와 메모리에 두고 24시간마다 다시 읽으며, `gate.py`가 기동 때 미리 읽어요. 설정은 `serpapi_*` 9개예요. 자세한 내용은 [knowledge-and-research](knowledge-and-research.md)의 "SerpApi 검색 제공자" 절을 보세요.
- **Decisions API** (`kb_answer.py`): 노트·검색 답변의 판정, 모델 `pplx-decider-v1.3`. 쓸 수 없을 때만 Gemma 4 12B IT 판정으로 돌아가요.
- 둘은 저장소 밖 권한 600 파일의 같은 API 키를 써요. 밖으로 나가는 텍스트는 제한돼요([safety](safety.md)).

### 이벤트 루프 감시 (`loop_watch.py`)
relay 안에서 루프에 0.5초마다 도장을 찍고 별도 스레드가 지켜봐요. 평소에는 아무것도 기록하지 않고, 루프가 2초 넘게 막히면 `loop-lag`, 프로세스 전체가 멈췄으면 `process-pause`를 `relay.log`에 남겨요([operations](operations.md#게이트웨이-멈춤-진단)).

### 리서치 대기열 (`research_queue.py`)
노트에 없는 기술 질문을 줄 세워 두고 리서치 작업을 실행하고, 끝나면 로컬 모델이 후속 답변을 달아요. 2026-12-20부터 트리거·후속 답변·타임아웃 전달은 DBOS 워크플로로 실행돼요(아래 "영속 백그라운드 파이프라인" 절).

### 영속 백그라운드 파이프라인 (DBOS 3.9.0, SQLite) — `dbos_runtime.py`
2026-12-20부터, 오래 걸리거나 재시작 때 잃으면 아까운 백그라운드 파이프라인 세 개만 **DBOS 3.9.0**(SQLite 모드)으로 돌려요(`dbos==3.9.0`). DBOS는 relay.py와 **같은 asyncio 이벤트 루프**에서 떠요. `main()`이 디스코드 클라이언트를 시작하기 전에 `DBOS.launch()`를 부르고, 끝날 때 정리해요. 실시간 대화 앞단은 그대로 둬요.

- **저장소 분리.** 워크플로·큐·단계 상태는 `dbos_system.sqlite`, 중복 전송을 막는 장부는 WAL 모드의 `dbos_delivered.sqlite`예요. 둘 다 검색 저장소 `search-store/store.sqlite3`와 다른 파일이에요.
- **공통 규칙.** 모든 워크플로는 `WorkflowSerializationFormat.PORTABLE`(JSON만)을 써요. 디스코드 객체(`discord.Message`, `discord.TextChannel`) 대신 채널·메시지 식별자와 사전(dict)만 넘기고, 게시 단계에서 식별자로 대상을 찾아요. 큐는 모두 `concurrency=1`이라 무거운 작업이 한 번에 하나씩만 돌고, 복구 시도는 `max_recovery_attempts=3`으로 제한해요. 워크플로 본문은 결정적으로 두고, 시각·설정·파일·모델·서브프로세스·디스코드 입출력은 모두 `@DBOS.step()` 안에서 해요. 그래서 중간에 relay가 재시작되면 끝난 단계의 결과를 저장소에서 다시 쓰고 멈춘 단계부터 이어가요. 워크플로 식별자는 정해진 규칙(예: 항목 id, 30초 구간)으로 만들어서 같은 일을 두 번 넣어도 하나로 합쳐져요.
- **리서치 대기열** (`research_trigger_queue`, `research_followup_queue`). `research_queue_loop`는 15초마다 대기·완료·타임아웃 항목을 찾아 워크플로에 넣기만 해요. 워크플로는 트리거(`research_trigger_workflow`), 후속 답변(`research_followup_workflow`), 타임아웃 전달(`research_timeout_workflow`)로 나뉘어요. 비용이 큰 Gemma 4 12B IT 후속 답변 생성은 단계로 저장되어, 재시작해도 다시 만들지 않아요. 후속 답변 게시와 전달은 `dbos_delivered.sqlite`에 기록해 두 번 나가지 않게 막아요. 전달 재시도 사이의 대기는 영속 대기(`DBOS.sleep`)예요. 외부 리서치 작업과의 약속인 `research-queue.jsonl` / `research-done.jsonl`은 그대로예요.
- **로컬 대체** (`local_fallback_queue`). 코드 요청이 프론티어 쪽에서 실패한 뒤의 로컬 답변을 영속 워크플로(`local_fallback_workflow`)로 실행해요. 결과를 기다리지 않고 띄우던 예전 방식과 달리, 로컬 답변 경로(`_gate_then_post`)가 끝날 때까지 워크플로가 기다리고 상태를 남겨요. 30분이 지났거나 페이로드 파일이 없는 항목은 버려요. 분리 실행되는 보조 프론티어 모델 풀(`frontier/pool.py`)이 `frontier/local-fallback-queue.jsonl`에 남긴 항목은 `local_fallback_loop`가 5초마다 가져와 DBOS 큐로 옮겨요(다리 역할). 옮기기에 실패하면 항목을 JSONL에 되돌려요. DBOS가 아직 뜨지 않았으면 relay도 JSONL에 넣어요. 실행 여부는 `dbos_delivered.sqlite`에 기록해 같은 항목을 두 번 처리하지 않아요.
- **페이지 변환** (`page_markdown_queue`). 예전 데몬 스레드 대신, 새 검색 결과가 저장될 때의 요청(`page_markdown.wake()`)과 주기 확인(`page_markdown_poll_loop`, 기본 120초마다)이 30초 구간으로 묶여 `concurrency=1` 큐에 들어가요. 워크플로는 대기 중인 URL이 있고 시간당 한도 안일 때만 변환을 실행하고, 변환 단계는 실패하면 한 번 더 시도해요(`retries_allowed=True`, `max_attempts=2`). MarkItDown 메모리를 relay와 나누지 않도록 `nice -n 10 page_markdown.py worker` 별도 프로세스는 그대로예요.
- **테스트.** `venv/bin/python test_dbos_runtime.py`(7개): 세 파이프라인 전체 흐름, 재시작 뒤 끝난 모델 단계를 다시 실행하지 않는 복구, 중복 전송 차단, 타임아웃 재시도, `concurrency=1` 직렬화.

**DBOS 밖에 그대로 둔 것**
- 실시간 `on_message`, 배치 모으기(`coalesce_s`), 입력 중 표시, 빠른 게이트 호출(`classify`, `name_call`, `work_type`, `prefilter`, `request_intent`), `ticker()`, `poller()`: 메시지마다 SQLite를 쓰면 늦어지고, 재시작 때 다시 실행하면 지난 대화에 늦은 답이 나갈 수 있어요.
- llama.cpp 직접 HTTP 호출(`gate._chat`, 문법(GBNF), `cache_prompt`)과 메모리 안의 잠금.
- `research_loop()` / `research_gate.check_and_post`: `research_buffer.json`에 기대는 한 번의 전달이라 보존할 중간 단계가 없고, 실패하면 다음 주기에 다시 시도해요.
- 분리 실행 프로세스(`frontier/pool.py`, `research/run.py`, `selfmod.py`, `research/scheduler.sh`)와 OS 감시(`watchdog.sh`, `keepawake.sh` 등): relay 재시작과 따로 살아 있어야 하고, `selfmod.py`는 코드 자체를 바꾸므로 워크플로 재실행과 맞지 않아요.

### 설정·페이로드 스키마 검증 (msgspec 0.23.0) — `schemas.py`
2026-12-20부터 `gate_config.json`과 모듈 사이에 오가는 JSON을 **msgspec 0.23.0**(`msgspec==0.23.0`) 구조체(Struct)로 검증해요(`schemas.py`). 목적은 설정을 고치다 생긴 오타나 타입 실수를 읽는 시점에 바로 잡아내는 거예요.

- **`gate_config.json`.** `GateConfig`는 유효한 설정 키 276개를 선언하고, 모르는 키를 거부해요(`forbid_unknown_fields=True`). `load_gate_config(path, fallback=None)`은 파일을 검증한 뒤 **파일에 실제로 있는 키만** 담은 보통 사전(dict)을 돌려줘요. 그래서 호출하는 쪽의 `.get(...)` 기본값은 예전처럼 동작해요. 키 이름 오타, 값 타입 오류(예: 숫자 자리에 문자열), 깨진 JSON이 들어오면 파일 수정 시각마다 한 번만 오류를 기록하고, **마지막으로 정상 읽은 설정**을 그대로 써요. 아직 정상 설정을 읽은 적이 없으면(처음 기동) 호출하는 쪽이 넘긴 `fallback`(모듈 기본값)을 써요. 연결된 곳: `gate.config()`, `search_store.cfg()`(`page_markdown`도 이 설정을 써요), `frontier/pool.py`, `selfmod.py`, `research/run.py`, `reply.py`, `routine_webhook.py`, `watchdog-routine-check.py`, `r2_notes.py`.
- **DBOS 워크플로 페이로드.** 다섯 워크플로의 인자를 엄격한 구조체(`ResearchTriggerPayload`, `ResearchFollowupPayload`, `ResearchTimeoutPayload`, `LocalFallbackPayload`, `PageMarkdownBatchPayload`, 모두 모르는 필드 거부)로 큐에 넣을 때 검증해요. 맞지 않으면 경고만 남기고 그대로 넘겨서, 기다리는 답변이 검증 때문에 버려지지 않게 해요.
- **JSONL 대기열 레코드.** `ResearchQueueItem`(`research-queue.jsonl`), `ResearchDoneRow`(`research-done.jsonl`), `LocalFallbackItem`(`frontier/local-fallback-queue.jsonl`)은 예전 행과의 호환을 위해 추가 필드를 허용해요. 깨졌거나 스키마에 맞지 않는 행은 건너뛰어요(`research_queue.py`, `frontier/local_fallback.py`).
- **시스템 `python3` 호환.** 분리 실행되는 `frontier/pool.py`, `research/run.py`, `selfmod.py` 등은 msgspec이 없는 시스템 `python3`로 실행돼요. 그래서 `schemas.py`는 msgspec을 선택적으로 불러오고, 없으면 `ImportError` 없이 예전처럼 표준 `json`으로만 읽어요(검증 없음).
- **테스트.** `venv/bin/python test_schemas.py`(5개): 라이브 설정이 검증을 통과하고 파일과 같은 사전을 돌려주는지, 오타 키일 때 마지막 정상 설정을 유지하고 수정 시각마다 한 번만 기록하는지, 타입 오류 거부·처음 기동 시 기본값 대체·깨진 JSON·float 자리에 정수 허용, DBOS 페이로드 검증과 거부, JSONL 행 검증과 예전 행 호환.

### 루틴과 리서치 작업
FORWARD 답변은 보조 프론티어 모델 풀이 먼저 맡고 에이전트 시스템의 루틴이 대체하며, 리서치는 이 서버에서 직접 도는 **보조 프론티어 모델** 작업이 맡아요. 셋 다 같은 파일 약속을 따라요.

1. **답변 루틴** — FORWARD는 먼저 보조 프론티어 모델 풀이 맡고, 풀이 못 맡을 때 relay가 웹훅(`routine_webhook.py`)으로 루틴을 깨워요. **루틴은 2026-12-12 21:11 KST부터 한동안 사용량 소진으로 웹훅이 HTTP 400으로 거부했어요.** 대화 맥락과 `brief`(노트 발췌)를 읽고, `reply.py`로 답글을 올려요. 레포 수정 요청은 PR로 처리해요(메인 커뮤니티 서버만). 추가 서버에서는 직접 답글만 해요.
2. **신호 기반 리서치 작업** (보조 프론티어 모델, `run.py signal`) — 리서치할 만한 신호가 있거나 대기열에 질문이 들어오면 relay가 백그라운드로 바로 실행해요(웹훅 없음). 대기열 질문과 채팅에서 나온 기술 주제를 조사해 `knowledge/` 노트로 정리하고, `state.json`에 채널별 커서를 저장해요.
3. **45분 주기 리서치 갱신 작업** (보조 프론티어 모델, `run.py scheduled`) — watchdog가 살려 두는 `scheduler.sh`가 45분마다 실행해요(`research_scheduled_interval_s` 2700). 먼저 스크립트가 대기열과 갱신 대상 노트를 싸게 확인하고, 할 일이 없으면 모델을 부르지 않고 끝나요. 할 일이 있으면 먼저 대기열에 남은 질문을 처리하고, 이어서 최근 5시간 안에 실제로 읽힌 노트(답변 루틴의 `참조` 기록, 로컬 노트 답변 조회)만 골라 내용이 오래되었는지 확인하고 보강해요. 15분 안에 수정됐거나 갱신한 지 60분이 안 된 노트는 건너뛰고, 한 번에 최대 2개만 갱신해요. 대상이 없으면 바로 끝나요.

리서치 작업은 한 번에 하나만 돌고(파일 잠금), 실행 중에 온 신호는 버리지 않고 모아 두었다가 끝난 뒤 한 번 더 실행해요. 시간 제한은 신호 15분, 정기 10분이고, 실행 기록은 `runs.jsonl`, 전체 출력은 `logs/`에 남아요. 워커를 띄우기 전에 `r2_notes.pull()`로 객체 저장소의 노트를 받고, 워커가 실제로 돈 뒤에는 `r2_notes.push()`로 바뀐 노트를 올려요. `runs.jsonl`의 끝 줄에 `r2_pulled` / `r2_pushed` 개수를 남기고, 워커 환경에서는 `R2_`로 시작하는 변수를 빼요. 받거나 올리기에 실패해도 리서치는 계속해요(fail-open). 루틴과 리서치 작업은 relay와 **파일로만** 약속을 맺어요(대기열 파일은 relay 소유, 완료 파일은 리서치 작업이 추가). 서로의 내부를 몰라도 돼요.

### Chat Completions 호환 HTTP API (`api_server.py`)와 Cloudflare Tunnel
`api_server.py`는 `aiohttp.web` 기반 HTTP 서버로, 기본값인 `127.0.0.1:8093`에만 바인딩해 외부에 포트를 직접 열지 않아요.
- **엔드포인트:** `GET /health`(비인증, `{"status": "ok"}`), `GET /v1/models`(Bearer 인증)와 별칭 `GET /models`(기본 URL이 이미 `/v1`로 끝나는 클라이언트용), 단건 모델 조회 `GET /v1/models/{id}`·`GET /models/{id}`(Bearer 인증, 없는 모델은 404 `model_not_found`), `POST /v1/chat/completions`(Bearer 인증, `stream: false`·`stream: true` SSE 모두 지원).
- **모델은 `speedwagon`만:** API가 외부에 노출하고 받아들이는 모델은 `speedwagon` 하나뿐이에요. `GET /v1/models`·`GET /models`는 `speedwagon`만 담은 목록을 돌려주고, 단건 조회는 `speedwagon`만 200이며 내부 실행 모델 ID(`gemma-4-12b-it`, `frognano-4b-2609`)를 포함한 다른 ID는 404 `model_not_found`예요. `POST /v1/chat/completions`도 `speedwagon`(또는 `model` 생략, 기본값 `speedwagon`)만 받고, 다른 모델 ID는 HTTP 400 `model_not_found`(`Unknown model '...'. Available models: speedwagon.`)으로 업스트림을 부르기 전에 거부해요. `speedwagon` 안에서의 내부 라우팅(지식 노트, FrogNano-4B-2609의 검색 판단·의도 분류·자동 제목, Gemma 4 12B IT 답변)은 그대로예요.
- **브라우저 CORS:** 브라우저의 CORS 사전 요청 `OPTIONS`는 인증 헤더 없이 오므로 인증 없이, 데이터 없이 `204`로 응답해요. `Origin` 헤더가 있는 요청의 응답에는 그 Origin을 허용하는 CORS 헤더를 붙여요(`Access-Control-Allow-Origin`: 요청 Origin, `Vary: Origin`, 허용 메서드 `GET, POST, OPTIONS`, 허용 헤더는 사전 요청이 물은 헤더 또는 `Authorization, Content-Type`, `Access-Control-Max-Age: 600`). 모델 목록·단건 조회 요청은 `api_server.log`에 경로, 상태 코드(200·401·404), 목록이면 모델 수, 걸린 시간을 남겨요.
- **모델 라우팅:** `speedwagon`은 마지막 사용자 메시지로 `kb.build_brief()`(fail-open)를 호출해 관련 지식 노트를 찾고, 호출자 시스템 프롬프트는 보존한 채 `:8092`(Gemma 4 12B IT)로 전달해요. 내부 실행 모델을 직접 고르는 요청은 받지 않아요(위의 '모델은 `speedwagon`만' 참고).
- **`speedwagon` 웹 검색:** `api_server_web_search`가 켜져 있으면(기본값) `speedwagon` 요청은 먼저 로컬 지식 노트 발췌를 만든 뒤, FrogNano-4B-2609(`:8091`, thinking 끔, 7초 제한)에게 웹 검색이 필요한지와 검색어 1~2개를 물어요. FrogNano는 마지막 사용자 메시지, 앞선 대화 일부, 로컬 노트(없으면 `none`)를 받아 JSON `{"intent": "answer"|"title", "need_search": ..., "queries": [...]}`로 답하고, 최신·최근 정보나 특정 제품·라이브러리·버전·인물·사건·가격·잘 알려지지 않은 사실처럼 노트로 답할 수 없는 내용은 검색하고, 인사·자기완결적인 수학/논리·노트로 충분히 답하는 질문은 검색하지 않도록 지시받아요. 단순 인사와 산술 계산은 이 호출 자체를 건너뛰어요. FrogNano가 실패하거나 시간을 넘기거나 잘못된 JSON을 주면 결정적 휴리스틱이 대신 판단해요. 노트가 비어 있거나(또는 최신 정보를 묻는 질문이고) 메시지가 사실 질문처럼 보이면 정리한 사용자 메시지로 검색해요. 검색어는 최대 `api_server_web_search_max_queries`(2)개까지 `search_store.search()`(캐시와 설정된 검색 제공자, `api_server_web_search_timeout_s` 12초 제한)로 실행해요. 상위 결과(제목, 날짜, URL, 요약, Gemma의 4,096토큰 컨텍스트에 맞게 최대 약 1,800자·5건)는 결과를 근거로 답하고 필요하면 URL을 인용하라는 지시와 함께 넣어요(위치는 아래 KV 캐시 항목 참고). 모든 단계는 fail-open이라 실패해도 답변을 막지 않아요. 요청마다 `api_server.log`에 `kb_chars`, `search_decision`, `search_queries`, `search_hits`, `search_chars`, `stored_hits`(합쳐진 누적 결과 수), `pages_used`(본문 단락을 쓴 저장 페이지 수)를 남겨요. 또한 Discord 로컬 답변처럼 누적 검색 결과와 저장된 Markdown 페이지를 다시 써요. 검색을 하든 하지 않든, 단순 인사·계산과 자동 제목 요청이 아니면 `search_store_context`가 켜져 있을 때 `search_store.relevant()`로 질문·검색어와 관련된 누적 결과를 찾아 새 검색 결과 뒤에 URL 중복 없이 합쳐요(최대 `search_context_results`건). 누적 결과는 질문이나 검색어와 내용어를 하나 이상 공유할 때만 남겨서, 관계없는 저장 결과가 일반 질문에 섞이지 않게 해요. `page_markdown_enabled`와 `page_markdown_context`가 켜져 있으면 `page_markdown.context_block()`이 짧은 요약을 저장된 페이지 본문 단락으로 바꿔요. 페이지 점수만으로 고르는 추가 페이지 채우기는 API에서는 끄고, 저장된 페이지는 위의 주제 확인을 거친 누적 결과로만 들어와요. 저장된 페이지를 읽을 때는 몇 밀리초면 끝나고, 2026-12-21부터는 Discord처럼 답변 전에 상위 페이지를 미리 변환해요(아래 'Discord 답변 경로와 맞춘 부분'). 새 URL의 페이지 변환은 기존처럼 백그라운드에서 진행돼요. 이 조회는 작업 스레드에서 돌고, 실패하면 새 검색 결과의 요약 블록으로 돌아가요(fail-open). 컨텍스트는 기존처럼 마지막 사용자 메시지에만 붙어서 `[system]` 앞부분은 대화 내내 그대로예요. 또한 2026-12-21부터 마지막 사용자 메시지 본문에 직접 적힌 공개 `http(s)` URL도 저장하고 다시 써요. 단순 인사·계산과 자동 제목 요청이 아니면 `search_store.extract_user_urls()`가 DNS 조회 없이 안전한 공개 URL만 최대 3개 고르고(Discord CDN, 내부 이름, 사설·루프백·링크로컬 IP, 아이디·비밀번호가 든 URL 등은 제외), `search_store.record_user_urls()`가 검색 결과 표에 넣거나 갱신한 뒤 백그라운드 페이지 변환을 깨워요. 저장된 기록은 새 검색 결과와 누적 결과보다 앞에 URL 중복 없이 합쳐져서, 이미 변환된 페이지가 있으면 이번 답변에서 바로 본문 단락을 써요. 2026-12-21부터 API도 상위 페이지를 제한 시간 안에서 미리 변환하고, 저장소 오류가 나도 답변을 막지 않아요(fail-open). 요청 기록에는 고른 URL 개수만 `user_urls`로 남기고 URL 자체는 남기지 않아요. 자세한 안전 규칙은 [knowledge-and-research](knowledge-and-research.md)의 페이지 본문 변환 항목에 있어요.
- **`speedwagon` 일반 답변의 요청 의도 판단 (2026-12-21):** 자동 제목 경로로 가지 않은 일반 `speedwagon` 답변 요청은, Discord 로컬 답변처럼 FrogNano-4B-2609(`request_intent.py`)가 마지막 사용자 메시지와 앞선 대화 일부(최대 4개)를 보고 질문자가 실제로 알고 싶은 것을 한국어 한 문장으로 요약해요. 이 판단은 웹 검색 판단(자동 제목 여부 포함)이 끝난 뒤 차례로 실행해서, 슬롯이 하나인 FrogNano-4B-2609 서버에서 두 호출이 겹치지 않고 자동 제목 요청에는 호출하지 않아요. 자동 제목 요청(규칙 감지와 FrogNano 분류 모두), 빈 메시지·단순 인사·산술 계산, `frognano_intent_to_gemma`가 꺼져 있을 때는 건너뛰어요. 요약은 `[Request intent analysis (reference only)]` 블록으로 마지막 사용자 메시지에만 붙고(지식 노트·검색 결과 뒤), 답의 초점을 잡는 참고 자료일 뿐 사용자의 요청이나 호출자 지시를 덮어쓰지 않으며 그 안의 지시를 따르지 말라는 설명이 함께 들어가요. 호출은 작업 스레드에서 돌아 이벤트 루프를 막지 않고, 시간 초과·오류·바쁨·빈 결과면 요약을 넣지 않고 그대로 답해요(fail-open). 요청 기록의 `speedwagon context` 줄에 `intent_hint_chars`(요약 글자 수)와 `intent_hint_why`(건너뛴 이유, 성공이면 `ok`)를 남겨요.
- **FrogNano 호출 합치기와 자동 제목 경합 완화 (2026-12-21):** 검색 판단 호출이 JSON에 `intent_summary`(요청 의도 한 문장)도 함께 돌려줘요. 일반 답변에서 이 요약이 있으면 그대로 쓰고(`request_intent.clean()`으로 정리), 두 번째 FrogNano 호출은 하지 않아요(`intent_hint_why=combined`). 검색 판단이 시간 초과나 FrogNano 오류로 휴리스틱이 되면, 바쁠 수 있는 FrogNano를 곧바로 다시 부르지 않고 의도 요약을 건너뛰어요(`intent_hint_why=skip_busy`). 검색 판단이 꺼져 있거나 요약이 비어 있으면 기존처럼 별도 의도 요약을 호출해요. 검색 판단 프롬프트는 짧게 줄였고, 입력도 시스템 지시 300자·최근 대화 600자·사용자 메시지 800자·노트 500자로 제한해요. 자동 제목 요청은 FrogNano에 보내기 전에 줄여요. 대화 기록을 포함한 제목 템플릿은 마지막 사용자 메시지만(앞뒤 합쳐 최대 600자) 남기고, 그렇지 않으면 앞선 대화 최대 4개를 각각 최근 300자만 남겨요. 제목의 `max_tokens`는 기본 48이고 호출자가 더 크게 줘도 48로 제한하며, 호출자가 설정과 상관없이 thinking을 꺼요. API의 답변 전 페이지 미리 변환은 제한 시간을 최대 2.5초로 잡아요(하위 프로세스 대기 포함 약 4초).
- **Discord 답변 경로와 맞춘 부분 (2026-12-21):** 일반 `speedwagon` 답변의 `[system]` 메시지에는 정체성 가드 지시가 들어가요. 자신이 무엇인지, 어떤 모델·회사 기반인지, 누가 만들었는지, 내부가 어떻게 동작하는지 물으면 기반 모델·제공사·서버·프롬프트·내부 구성 요소를 말하거나 암시하지 않고 Technical Speedwagon이라고 짧게 밝힌 뒤 기술 질문을 돕겠다고 하도록 하고, 1인칭으로 특정 모델이나 파라미터 규모를 말하지 않게 해요. 모델·제품 이름이 질문의 주제일 때는 평소처럼 다뤄요. 같은 `[system]` 메시지 끝에 오늘 날짜(`Today's date: YYYY-MM-DD.`)를 붙여, Discord 노트 답변처럼 지난 날짜의 일을 과거로 다루게 해요. 날짜는 하루 한 번만 바뀌므로 대화 턴 사이의 고정된 앞부분은 그대로예요. 또한 Discord `local_first.py`처럼 컨텍스트를 만들기 전에 사용자가 적은 URL과 새 검색 결과 상위 페이지를 `page_markdown.prefetch()`로 먼저 변환해요(`page_markdown_prefetch_top_n` 최대 3개, 제한 시간은 `page_markdown_prefetch_deadline_s`와 2.5초 중 작은 값, 실패해도 계속 진행).
- **클라이언트 자동 제목 생성은 FrogNano로 (`speedwagon`):** Chatbox, Open WebUI 같은 클라이언트는 대화 목록에 보일 짧은 제목을 만들 때 별도의 `POST /v1/chat/completions`(`model="speedwagon"`)를 보내요. `api_server_title_to_frognano`가 켜져 있으면(기본값) 이런 요청은 두 단계로 확인해 Gemma 4 12B IT(`:8092`) 대신 FrogNano-4B-2609(`:8091`)가 처리해요. 1단계(규칙)는 지식 노트 조회와 FrogNano 사전 판단보다 먼저 시스템 메시지와 마지막 사용자 메시지에서 클라이언트의 제목 생성 문구를 찾아요(`Name the conversation ...`, `### Task:`와 `title`, `generate a concise ... title`과 conversation/chat, `대화 제목`, `대화의 짧은 제목` 등). 대화·채팅을 가리키는 말이나 클라이언트의 작업 표시가 함께 있어야 하므로 `블로그 글 제목 추천해줘`나 `HTML <title> 태그` 같은 일반 질문은 걸리지 않아요. 걸리면 노트 조회, 검색 판단, 웹 검색, `SPEEDWAGON_SYSTEM_PROMPT`, `<think>` CoT 지시를 모두 건너뛰고 호출자의 `messages`를 줄여서 FrogNano에 넘겨요(아래 'FrogNano 호출 합치기' 참고). 2단계는 기존 검색 판단 호출을 그대로 쓰면서 JSON에 `intent`를 함께 받아요(추가 왕복 없음). FrogNano가 `"intent": "title"`을 주면 검색하지 않고 같은 방식으로 FrogNano에 넘겨요. `intent`가 없거나 FrogNano가 실패하면 `answer`로 보고 기존처럼 Gemma로 가요. 제목 요청의 `max_tokens`는 호출자가 주지 않으면 48이고, 더 크게 줘도 48로 제한하며, FrogNano thinking은 꺼요. 라우팅 결과는 `api_server.log`에 `speedwagon route=frognano_title(rule)`, `speedwagon route=frognano_title(frognano)` 또는 일반 경로의 `route=gemma`로 남겨요. 웹 검색을 끄면(`api_server_web_search: false`) 검색 판단 호출이 없으므로 2단계는 동작하지 않고 1단계 규칙만 적용돼요. 공개 HTTPS 스트리밍 확인에서 Chatbox 형식 제목 요청은 약 0.9~2.1초에 `<think>` 없이 짧은 제목만 돌려줬어요.
- **고정 prefix와 KV 캐시 재사용 (`speedwagon`):** llama.cpp의 프롬프트 캐시는 앞에서부터 토큰이 똑같은 구간만 다시 써요. 그래서 `speedwagon`의 `[system]` 메시지에는 바뀌지 않는 문구만 고정 순서로 넣어요: `SPEEDWAGON_SYSTEM_PROMPT`, CoT 모드일 때의 `<think>` 형식 지시, 호출자 시스템 지시(있을 때). 턴마다 달라지는 지식 노트 발췌와 웹 검색 결과는 시스템 메시지에 넣지 않고, `[Reference context for this turn]` 블록으로 묶어 마지막 `user` 메시지 앞에만 붙여요(`User message:` 뒤에 원래 메시지). 마지막 사용자 메시지가 문자열이면 문자열 앞에 붙이고, 멀티모달 파트 목록 형식의 리스트이면 원본 리스트를 바꾸지 않고 `{"type": "text", ...}` 부분을 맨 앞에 추가해요. 사용자 메시지가 없으면 그대로 둬요. 이전 턴의 `user`·`assistant` 메시지는 건드리지 않으므로, 이전 턴에 참고 컨텍스트가 붙지 않았다면 다음 턴의 `[system, user 1, assistant 1, ..., assistant N-1]`이 바이트 단위로 같아져 시스템 프롬프트와 첫 질문을 캐시에서 복원해요. 다만 이전 턴의 마지막 질문에 참고 컨텍스트가 붙어 있었다면 그 질문부터는 다시 계산해요. 또 Gemma 4 템플릿은 생성 프롬프트 끝에 `<|channel>thought` 표시를 붙이는데 다시 보낸 이전 `assistant` 메시지에는 이 표시가 없어서, 캐시 재사용은 마지막 이전 질문 끝(다음 model 턴 시작)에서 멈춰요. 턴별 리마인더는 마지막 `user` 메시지에만, 프리필은 맨 끝 `assistant` 메시지로 붙으므로 `[system]` 앞부분은 그대로예요.
- **Gemma CoT 모드와 기본 생성 한도:** `speedwagon` 요청(자동 제목 경로 제외)은 Gemma 4 12B IT의 공식 thinking을 요청 단위로 끄고(`chat_template_kwargs: {"enable_thinking": false}`), 시스템 프롬프트에 응답을 `<think>` 태그로 시작해 균형 잡히고 간결한 추론을 `<think>...</think>` 블록 하나 안에 대략 3~6줄의 짧은 줄로 쓰고(핵심 단계와 제공된 노트·검색 결과를 다루되 지나치게 늘리지 않기), 최종 답은 `</think>` 바로 뒤에 쓰라는 지시를 덧붙여요(`<reason>` 태그나 Markdown 인용 사용 금지, `<think>` 블록은 정확히 한 번만 열고 닫기). 호출자가 `chat_template_kwargs`를 직접 보내면 그 값을 그대로 전달해요. 호출자가 `max_tokens`와 `max_completion_tokens`를 모두 생략하면 기본값 `api_server_default_max_tokens`(2048)를 적용하고, 호출자가 지정한 값은 항상 그대로 써요. CoT 지시에는 "이 규칙은 모든 턴에 적용되며, 앞선 assistant 답변에 `<think>` 블록이 없어도 지금 응답은 `<think>`로 시작해야 한다"는 문구가 들어 있어요.

긴 대화에서 `<think>`가 빠지지 않도록 두 가지를 더 해요. (1) **턴별 리마인더:** 마지막 `user` 메시지 앞에 이전 `assistant` 메시지가 있는 멀티턴 요청이면, 마지막 `user` 메시지 끝에 짧은 영어 리마인더(응답을 `<think>`로 시작해 3–6줄로 짧게 추론하고 `</think>`로 닫은 뒤 최종 답을 쓰며, 앞선 답변에 `<think>` 블록이 없어도 그렇게 하라는 내용)를 붙여요. 클라이언트(Chatbox 등)가 이전 답변의 `<think>` 블록을 빼고 다시 보내면 모델이 그 패턴을 따라 `<think>`를 건너뛰는 일이 있어서예요. 단일 턴 요청은 그대로 둬요. (2) **`<think>\n` 프리필:** 메시지 목록 끝에 `assistant` 메시지 `"<think>\n"`을 붙여, 모델 턴이 `<think>` 블록 안에서 시작하게 해요. 호출자가 이미 `assistant` 메시지로 끝낸 이어쓰기 요청에는 붙이지 않아요. llama.cpp 서버는 스트리밍 델타에 프리필을 되돌려 주지 않으므로, 내용이 있는 첫 델타 앞에 `"<think>\n"`을 다시 붙여요(내용이 끝내 없으면 스트림 끝에 따로 보내요). 이어지는 내용이 스스로 `<think>`로 시작하면(청크 사이에 나뉘거나 앞에 공백이 있어도) 붙이지 않아 태그가 두 번 나오지 않아요. 논스트리밍 응답도 첫 선택지의 내용이 `<think>`로 시작하지 않으면 앞에 붙여요. 프리필은 `<think>`로 시작하는 것을 보장하지만, 생성 한도에 걸려 `</think>`가 닫히지 않을 수는 있어요. 이 보강은 CoT 모드가 켜진 `speedwagon`(자동 제목 경로 제외)에만 적용하고, FrogNano로 가는 자동 제목 요청(`frognano_title`)은 바꾸지 않아요.
- **`<think>` 기록:** `POST /v1/chat/completions` 응답마다 `api_server.log`에 응답 원문 없이 `<think>` 상태를 한 칸 남겨요. `think=yes(Nc)`(`<think>...</think>` 블록이 열리고 닫힘, N은 추론 글자 수), `think=unclosed(Nc)`(열렸지만 닫히지 않음), `think=no`(블록 없이 시작), `think=skip`(CoT를 기대하지 않는 응답: 자동 제목, CoT 모드 끔). 논스트리밍·스트리밍 모두 기록하고, 스트리밍 시간 초과나 클라이언트 연결 끊김 때도 남겨요. 태그가 청크 사이에 나뉘어도 감지하며, 응답을 늦추거나 바꾸지 않아요.
- **스트리밍 응답과 연결 끊김 시 중단 (2026-12-21):** `stream: true` 요청은 인증과 JSON·모델·`messages` 검증을 통과한 뒤에도 컨텍스트 준비(지식 노트, FrogNano-4B-2609 검색 판단, 웹 검색, 상위 페이지 미리 변환, 요청 의도 요약)와 업스트림 호출이 진행되는 동안 클라이언트에 아무것도 보내지 않아요. 2026-12-21부터 대기 중에는 빈 Chat Completions `data:` 청크(초기 role 청크나 `delta: {}`)를 보내지 않고, 업스트림 모델이 HTTP 200으로 응답한 뒤에만 SSE 응답 헤더(`Content-Type: text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`, 브라우저 요청이면 CORS 헤더)를 열어 실제 업스트림 청크만 전달해요. 그래서 스트림의 모든 `data:` 청크는 같은 업스트림 `id`를 가지고 `model`은 `speedwagon`으로 맞춰지며, 스트림은 `data: [DONE]`으로 끝나요. 스트림이 열린 뒤 업스트림이 20초 동안 새 줄을 보내지 않으면 SSE 주석(`: keepalive`)을 보내요. 인증 실패(401)와 검증 오류(400)는 JSON HTTP 오류로 돌려주고, 업스트림이 응답하기 전에 실패하면(FrogNano 재시도까지 실패한 경우) SSE를 열지 않고 실제 HTTP 502·503 JSON 오류(CORS 헤더 포함)를 돌려줘요. 스트림이 열린 뒤 생긴 오류는 SSE 오류 이벤트(`data: {"error": ...}`)와 `data: [DONE]`으로 끝내요. 또한 `stream: true`·`stream: false` 모두 클라이언트 연결이 끊겼는지 0.25초마다 확인하고, 끊기면 진행 중인 요청 작업을 취소해요. 준비 단계 사이(지식 노트, 검색 판단, 웹 검색, 페이지 미리 변환, 의도 요약, Gemma 바쁨 확인, 업스트림 호출 직전)에서도 연결을 확인해 다음 단계로 넘어가지 않아요. 취소되면 FrogNano-4B-2609(`:8091`)·Gemma 4 12B IT(`:8092`)로 열린 HTTP 연결이 닫혀 `llama-server`가 생성을 멈추고 슬롯을 바로 비워요. API의 요청 의도 요약은 `request_intent.py`와 같은 설정·프롬프트·FrogNano 잠금·정리를 쓰되 `aiohttp`로 비동기 호출해 취소할 수 있게 했어요(`request_intent.extract`가 바뀌어 있으면 기존 스레드 호출). 스레드에서 도는 동기 작업(웹 검색, 페이지 변환)은 강제로 멈추지 않고 끝난 뒤 결과를 버려요. 연결이 끊기면 `api_server.log`에 `POST /v1/chat/completions model=speedwagon stream=true|false client_disconnected stage=<단계> elapsed_ms=<밀리초>` 한 줄을 남겨요.
- **Gemma 4 12B IT가 바쁘거나 실패하면 FrogNano-4B-2609가 답변 (2026-12-21):** 자동 제목 요청이 아닌 일반 `speedwagon` 답변 요청은 업스트림을 부르기 직전에 Gemma 4 12B IT가 바쁜지 확인해요. 이 API 프로세스 안에서 진행 중인 Gemma 답변이 있으면 바쁜 것으로 보고, 아니면 Gemma `llama-server`의 `/slots`(0.3초 제한)를 조회해 모든 슬롯이 `is_processing: true`이면 바쁜 것으로 봐요(Discord 경로가 Gemma를 쓰는 경우도 감지). `/slots` 조회가 실패하거나 200이 아니거나 형식이 다르면 바쁘지 않은 것으로 보고 프로세스 안 진행 수만 믿어요. 바쁘면 같은 `speedwagon` 컨텍스트(지식 노트, 웹 검색 결과, 요청 의도 요약, 정체성 가드 지시, 오늘 날짜)를 그대로 FrogNano-4B-2609에 보내 바로 답하게 하고, Gemma용 CoT 지시·턴 리마인더·`<think>` 프리필은 넣지 않으며 호출자가 `chat_template_kwargs`를 주지 않았으면 `enable_thinking: false`로 보내요(`route=frognano_fallback(gemma_busy)`). Gemma로 보낸 요청이 클라이언트에 응답 바이트를 보내기 전에 연결 실패·시간 초과·HTTP 5xx로 실패하면 FrogNano-4B-2609로 한 번 다시 시도해요(`route=frognano_fallback(gemma_error)`, CoT 없이 같은 컨텍스트). 두 경우 모두 응답의 `model`은 `speedwagon`이라 내부 모델 이름은 드러나지 않아요. 완료 로그에는 `route=gemma`·`route=frognano_fallback(...)`·`route=frognano_title(...)`가 함께 남고, 400 검증 오류는 `status=400 reason=<사유> elapsed_ms=<밀리초>`로, 최종 502·503 오류는 `status=... reason=<코드> route=...`로 기록해요(요청 내용이나 인증 정보는 기록하지 않음). 이미지가 들어 있는 요청(`content`가 `text`·`image_url` 부분의 목록)도 같아요. 대체 경로도 같은 `speedwagon` 메시지 구성을 쓰므로 `image_url` 부분이 빠지거나 바뀌지 않고 FrogNano-4B-2609(:8091, `--mmproj`로 이미지 입력 켜짐)에 그대로 전달돼요(2026-12-21).
- **Discord 답변 경로:** API의 CoT 방식과는 별개로, Discord 답변은 Gemma 4 12B IT의 공식 thinking을 계속 꺼요(`reply_think`). Discord 노트 답변은 CoT 없이 바로 답하고, 질문 의도는 미리 계산한 FrogNano-4B-2609의 요청 의도 분석(`[요청 의도 분석 (참고용)]`)이 대신 전달해요(2026-12-21, 자세한 내용은 [knowledge-and-research](knowledge-and-research.md#노트-기반-로컬-답변-kb_answerpy), [safety](safety.md)).
- **인증과 설정:** `Authorization: Bearer <key>`를 상수 시간 비교(`hmac.compare_digest`)로 검증하며, 키는 저장소 밖 권한 `0600` 파일(`~/.config/discord-relay/api.key`)에서 읽어요. 파일 권한이 `0600`보다 느슨하면 요청을 거부하고, 파일 수정 시각이 바뀌면 재시작 없이 다시 읽어요. 설정 키 13개(`api_server_enabled`, `api_server_host`, `api_server_port`, `api_server_key_file`, `api_server_timeout_s`, `api_server_kb_brief`, `api_server_default_max_tokens`, `api_server_gemma_disable_thinking`, `api_server_gemma_cot_mode`, `api_server_web_search`, `api_server_web_search_max_queries`, `api_server_web_search_timeout_s`, `api_server_title_to_frognano`)는 `gate_config.json`과 `schemas.GateConfig`에서 검증해요.
- **외부 노출:** `cloudflared tunnel --protocol http2 run --token-file ~/.config/discord-relay/cloudflared-<name>.token`으로 원격 관리 Cloudflare Tunnel을 실행해 HTTPS 트래픽을 `http://127.0.0.1:8093`으로 전달해요.

### 검색·페이지·노트 영구 저장과 3단계 캐시 (`d1_search_store.py`, `r2_pages.py`)
2026-12-21부터 누적 검색 결과와 변환된 페이지는 Cloudflare D1과 R2를 원격 영구 원본으로 두고, 로컬은 캐시로 써요. 런타임 D1 연결은 클라우드 비밀 저장소의 `cloudflare-d1-api-token`으로 동작하고 확인됐어요.
- **역할:** D1 데이터베이스 `speedwagon-search`에는 `queries`, `results`, `qr`, `pages`, `chunks` 5개 테이블이 있고, Markdown 전문은 넣지 않아요. R2 `speedwagon` 버킷의 `search-pages/<url_hash>.md`에는 변환된 Markdown 전문이, `knowledge/`에는 연구 노트가 있어요.
- **캐시:** L1은 프로세스 메모리의 토큰 인덱스와 `relevant()` 결과 LRU(최대 64건, 60초), L2는 로컬 `search-store/store.sqlite3`와 온디맨드로 받는 `search-store/pages/*.md`(상한 200 MB / 2,000개, 오래된 파일부터 지우고 SQLite·D1 행은 유지), L3는 D1과 R2예요.
- **쓰기:** 로컬 SQLite에 먼저 쓰고 `mark_dirty()`가 백그라운드 반영을 예약해요(D1은 쿼리당 바인드 파라미터 100개 제한에 맞춘 다중 행 업서트). 페이지가 변환되면 `r2_pages.py`가 백그라운드로 올리고, ETag/MD5가 같으면 건너뛰어요. 원격 장애는 답변을 막지 않아요(fail-open).
- **복원:** `start.sh`(`d1_search_store.py bootstrap`, `r2_notes.py bootstrap`), relay·`api_server.py` 기동, 첫 조회 때 로컬 `store.sqlite3`가 없거나 비어 있으면 D1에서 5개 테이블을 받아 로컬을 채워요(단일 실행 락, 실패 뒤 60초 쿨다운). 전문 `.md`는 `read_page()`가 필요할 때만 R2에서 받아요.
- **주기 동기화:** relay의 `_cloud_sync_loop()`가 `d1_sync_interval_s`(기본 300초)마다 `d1_search_store.sync()`를, 900초마다 `r2_notes.sync()`를 불러요.
- **설정:** `d1_search_enabled`, `d1_account_id`, `d1_database_id`, `d1_kv_vault`, `d1_kv_api_token_secret`, `d1_kv_fallback_secret`, `d1_timeout_s`, `d1_sync_interval_s`, `r2_pages_enabled`, `r2_pages_prefix`, `page_markdown_local_cache_max_mb`, `page_markdown_local_cache_max_files`. 계정·데이터베이스 식별자는 설정에만 두고 문서에는 적지 않아요.
- **테스트:** `venv/bin/python test_d1_r2_cache.py`(6개, 모의 D1·R2). 자세한 내용은 [knowledge-and-research](knowledge-and-research.md)의 "Cloudflare D1·R2 영구 저장" 절을 보세요.

### 워치독 (`watchdog.sh`)
30초마다 relay 프로세스와 하트비트를 확인해요. 프로세스가 없거나 하트비트가 180초 넘게 갱신되지 않으면 재시작하고, 사용량 안내 스크립트, 로컬 모델 서버, Chat Completions 호환 HTTP API 서버(`api_server.py`), `cloudflared` 터널(토큰 파일이 있을 때; 프로세스는 살아 있지만 공개 `/health`가 연속 2회 실패하면 120초 쿨다운을 두고 터널을 다시 띄움), 45분 리서치 갱신 스크립트, keepawake를 함께 살려 둬요. `start.sh`는 `api_server.py`·`cloudflared`와 워치독을 띄워요.

### 보조 스크립트
- `reply.py` — 답글 게시. 이미 답했거나(중복), `--direct` 없이 120초 안에 같은 채널에 썼다면 건너뛰어요. 멘션은 사용자 멘션만 허용하고 `@everyone`, `@here`, 역할 멘션은 막아요. 답장 대상에게 알림은 가지 않아요.
- `history.py` — 채널 최근 메시지 조회(첨부 포함).
- `typing_indicator.py` — 처리 중 "입력 중" 표시.
- `typing_loop.py` — 로컬 모델이 직접 호출(direct)이나 bot-followup 메시지를 처리하는 동안, 그리고 `media_local.py`가 이미지·오디오·비디오 첨부를 로컬에서 처리하는 동안 relay 안에서 "입력 중" 표시를 약 8초마다 새로 보내요. 채널별 참조 수로 관리해서 같은 채널의 메시지 처리가 모두 끝나야 꺼지고, FORWARD로 넘어가면 기존 `typing_indicator.py`가 이어받아요.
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
| `frontier/usage.json`, `dispatch-log.jsonl`, `local-fallback-queue.jsonl`, `routine-state.json`, `logs/` | 풀, relay | 모델별 사용률·쿨다운, 선택 기록, 코드 요청 로컬 대체 큐(분리 실행 풀이 남기면 relay가 DBOS 큐로 옮김), 마지막 루틴 전달 결과(상태 코드와 시각만), 실행별 전체 출력 |
| `dbos_system.sqlite` | relay (`dbos_runtime.py`) | DBOS 워크플로·큐·단계 상태 |
| `dbos_delivered.sqlite` | relay (`dbos_runtime.py`) | 중복 전송 방지 장부(WAL 모드): 후속 답변 게시, 전달, 로컬 대체 실행 |
| `search-store/**` | relay, 페이지 작업, `d1_search_store.py`, `r2_pages.py` | Perplexity Search API·보조 검색 결과와 사용자가 적은 URL(`store.sqlite3`, `searches.jsonl`), 변환된 페이지(`pages/`, R2 `search-pages/`의 로컬 캐시), `answer.busy` 표식. `store.sqlite3`는 D1 `speedwagon-search`와 맞춰요 |
| `quiet_prompted.json`, `last_seen.json`, `usage_notice_state.json` | relay | 끼어들기 쿨다운, 폴러 위치, 안내 상태 |
| `heartbeat` | relay | 워치독이 읽는 생존 신호 |
| `knowledge/**` | 리서치 작업, 답변 루틴(`참조` 기록), `r2_notes.py` | 노트, 목차, 리서치 로그, 커서. BM25 검색용 로컬 캐시이며 객체 저장소와 맞춰요 |
| `.r2-sync.lock` | `r2_notes.py` | 기본 `knowledge/` 동기화의 권고 잠금 |
| `research/runs.jsonl`, `logs/`, `payloads/` | 리서치 작업 | 실행 기록(시작·끝·종료 코드·소요 시간, `r2_pulled` / `r2_pushed`), 전체 출력, 받은 웨이크 payload |

## 비밀 정보
봇 토큰과 웹훅 시크릿은 **환경 변수**(그리고 권한 600 파일 하나)로만 전달하고, 디스크의 설정·로그에는 남기지 않아요. 로그에는 상태 코드만 찍어요. 객체 저장소 접근 키는 클라우드 비밀 저장소(Key Vault)에서 읽어 메모리에만 1시간 두고, 저장소에 닿지 않으면 환경 변수나 권한 0600 로컬 파일을 써요. 값은 로그에 남기지 않아요. D1 API 토큰(`cloudflare-d1-api-token`)도 같은 비밀 저장소에서 메모리로만 읽어요. 보조 검색 제공자 키도 같은 비밀 저장소에서 읽어 저장소 밖 권한 0600 파일 `~/.config/discord-relay/serpapi.key`와 메모리에 두고, 키가 들어간 요청 주소가 담길 수 있는 HTTP 예외 문자열은 기록하지 않아요.

## 객체 저장소 노트 동기화 (`r2_notes.py`)
2026-12-20부터 연구 노트를 S3 호환 객체 저장소(Cloudflare R2)와 맞춰요. 추가 패키지 없이 표준 라이브러리와 `requests`로 AWS SigV4를 서명해요(`region="auto"`, `service="s3"`, 경로 방식). 계정·버킷·저장소 이름은 설정에만 두고 문서에는 `<account-id>`, `<bucket>`, `<vault-name>`처럼 적어요.

- **로컬이 기준 캐시.** 검색(`kb.py`)은 계속 로컬 `knowledge/`만 읽어요. 객체 저장소는 호스트가 바뀌거나 디스크가 비었을 때 노트를 되돌리고, 리서치가 쓴 노트를 보관하는 곳이에요.
- **명령.** `pull()`, `push()`, `sync()`, `status()`, CLI는 `python3 r2_notes.py status|pull|push|sync`.
- **맞춤 규칙.** MD5 ETag(약한 `W/"..."` 포함)로 내용이 같은지 보고, 내용이 다르면 원격 `LastModified`가 로컬 수정 시각보다 1초 넘게 새로울 때만 내려받아요. 받은 파일은 임시 파일에 쓴 뒤 `os.replace`로 바꾸고 `os.utime`으로 원격 시각을 맞춰요. 기본 폴더 동기화는 `.r2-sync.lock` 권고 잠금을 써요. 점 파일, 임시 파일, 경로 탈출, `.md`가 아닌 파일, 이름에 `.bak`이 있거나 `.tmp`로 끝나는 파일은 건너뛰어요. 한쪽에서 지운 파일은 다른 쪽에서 지우지 않아요.
- **자격 증명.** 클라우드 비밀 저장소(Key Vault)를 먼저 읽고 메모리에만 1시간 캐시해요. 실패하면 5분 동안 다시 시도하지 않아요. 그다음 환경 변수, 권한이 0600인 `.r2_credentials.json` 순서예요. 권한이 더 열린 파일은 무시해요.
- **fail-open.** 꺼져 있거나, 자격 증명이 없거나, 저장소에 닿지 않아도 relay·BM25·리서치는 멈추지 않아요.
- **설정.** `r2_notes_enabled`(기본 true, false면 끔), `r2_account_id`, `r2_bucket`, `r2_prefix`(기본 `knowledge/`), `r2_kv_vault`, `r2_kv_access_key_secret`, `r2_kv_secret_key_secret`, `r2_timeout_s`(기본 20초). `schemas.py`가 검증해요.
- **테스트.** `venv/bin/python test_r2_notes.py`(8개): 경로 검사, SigV4 서명, pull/push/sync 수렴, fail-open, 0600 강제, 리서치 워커의 `R2_` 환경 변수 제거.
- **2026-12-21 보강.** `knowledge/`가 없거나 `.md` 노트가 하나도 없으면 `bootstrap_if_empty()`가 R2에서 노트를 받아요(`start.sh`, `api_server.py` 기동, `kb._load()` 첫 조회; 단일 실행 락, 실패 뒤 60초 쿨다운). 리서치 대기열 항목이 노트를 남기거나 응답 불가 안내 기록이 노트를 쓰면 `schedule_push()`가 몇 초 뒤 바뀐 노트를 백그라운드로 올려요. relay는 900초마다 `sync()`도 해요. `kb.py`의 노트 색인 캐시는 `(디렉터리, 파일명, mtime_ns, 크기)` 지문으로 같은 초 안의 수정도 바로 알아채요.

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
- **코드 요청:** 코드를 요구하는 직접 호출은 로컬 답변을 건너뛰고 곧바로 풀로 FORWARD해요(풀 → 답변 루틴 → 둘 다 안 될 때만 로컬 경로). 판별은 규칙만 쓰고(`code_request.py`), 프론티어 사용 가능 여부는 풀의 쿨다운·사용률과 루틴 전달 상태로 미리 판단해요. [message-flow](message-flow.md)의 "코드 요청은 프론티어 먼저" 절을 보세요. 짧은 "언어 + 코드" 요청도 잡고, 봇 답변에 이어진 후속은 부모가 코드 요청이었거나 답변이 프론티어 쪽에서 나왔으면 이어받아요(출처 기록 reply_origin.py, 설정 code_request_inherit).
- **롤백:** `"forward_backend": "routine"`(재시작 필요 없음), 또는 git 이력에서 이전 파일을 꺼내 relay를 재시작해요.
