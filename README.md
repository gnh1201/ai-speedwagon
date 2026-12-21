# ai-speedwagon

**한국어** | [English](README.en.md)

디스코드 봇 **Technical Speedwagon** (닉네임 냥미네이터 / 스피드웨건)의 현재 구성을 정리한 문서 저장소예요.
Documentation of how the Technical Speedwagon Discord bot is put together today. 코드가 아니라 **구조와 동작 원리** 문서예요.

## 이 봇은 무엇인가 / What it is

기술 커뮤니티 디스코드 서버에서 돌아가는 봇이에요. 멘션이나 답장으로 부르면 답하고, 기술 대화가 올라오면 필요할 때만 끼어들어요.
핵심 아이디어는 **역할 분담**이에요.

| 역할 | 맡는 쪽 | 하는 일 |
|---|---|---|
| 빠른 판단 | 로컬 소형 모델 **FrogNano-4B-2609 (Q4_K_M)** | 메시지 분류(SOCIAL/TECH/HARD), 작업 유형(WORK/RESEARCH)과 검색어 0–3개, 요청 의도 판단(한 문장 요약), 이름 호출, 끼어들기 판단, 리서치 필요 여부, API 대화 제목 자동 생성, Gemma 4 12B IT가 바쁠 때 직접 호출에 빠른 선답변, 리서치 대기열·프론티어로 넘기기 전 예비 답변 |
| 답변 작성 | 로컬 모델 **Gemma 4 12B IT** (QAT Q4_0) | 노트·검색 결과 기반 짧은 답변(의도 확인 포함), 인사·잡담·지식 목록 답변과 그 검수, 답변 판정의 대체 수단 |
| 답변 판정·검색 | **Perplexity Decisions API**(`pplx-decider-v1.3`), **Perplexity Search API** | 노트·검색 답변을 PASS/FAIL로 판정(약 0.3초), 로컬 답변의 검색 결과 제공(복수의 검색엔진 failover로 보완). 밖으로 나가는 텍스트는 검색어와 판정용 발췌·질문·답변뿐이에요 |
| 작업 | 이 서버의 **보조 프론티어 모델** 세 개 중 여유 있는 쪽, 대체 경로는 프론티어 모델 기반 **에이전트 시스템** (답변 루틴) | 도구가 필요한 작업, 레포 수정 PR, 로컬로 답하지 못한 질문 |
| 리서치 | 이 서버에서 직접 도는 **보조 프론티어 모델** 작업 (여러 모델 중 여유 있는 쪽) | 웹 리서치, 지식 노트 작성과 갱신 |

## 설계 목표 / Design goals

1. **싸고 빠르게.** 흔한 질문은 로컬 모델이 지식 노트를 보고 바로 답해요. 에이전트는 꼭 필요할 때만 깨워요.
2. **일은 에이전트가, 말은 로컬이.** 도구·파일·레포 작업은 에이전트가 하고, 설명·비교·추천 같은 말로 끝나는 질문은 리서치 후 로컬 모델이 답해요.
3. **정체를 말하지 않아요.** 봇은 자기가 어떤 모델·제공사 위에서 도는지 말하지 않아요. 질문 라우팅과 출력 필터 두 겹으로 막아요.
4. **안전하게 실패해요.** 로컬 모델이 죽었거나 느리거나 판단이 애매하면, 답을 만들어내지 않고 에이전트에게 넘겨요(fail-open / forward).
5. **조용해요.** 한 채널에서 말이 많아지지 않도록 속도 제한과 중복 방지를 여러 겹 둬요.
6. **되돌릴 수 있어요.** 대부분의 기능이 설정 파일의 플래그 하나로 꺼지고, 변경마다 git 커밋으로 이력을 남겨요.

## 한눈에 보는 구조 / Architecture

```mermaid
flowchart LR
  D[Discord 게이트웨이] --> R[relay<br/>메시지 수집·신호 판정]
  R --> G[gate.decide<br/>규칙 + FrogNano-4B-2609 + Gemma 4 12B IT]
  G -->|LOCAL| P[reply.py<br/>디스코드에 답글]
  G -->|QUEUE| Q[(research queue)]
  G -->|FORWARD| FP[보조 프론티어 모델 풀<br/>여유 있는 쪽 선택]
  FP --> P
  FP -.->|여유 없음 또는 게시 전 실패| W[웹훅<br/>답변 루틴으로]
  W -.->|코드 요청이고 루틴도 불가| L[로컬 답변 경로<br/>노트 + 검색 + Gemma 4 12B IT]
  L --> P
  W --> A[답변 루틴<br/>에이전트 시스템]
  A --> P
  Q --> RR[리서치 작업<br/>보조 프론티어 모델 풀]
  S[신호 기반 리서치 웨이크] --> RR
  H[45분 주기 리서치 갱신 작업] --> RR
  RR --> K[(knowledge/ 노트)]
  K --> G
  G <--> SS[(search-store/<br/>로컬 SQLite·pages 캐시)]
  SS <--> D1[(Cloudflare D1<br/>speedwagon-search)]
  SS <--> O
  K <--> O[(Cloudflare R2<br/>knowledge/ · search-pages/)]
  RR -->|research-done| R
  R -->|노트로 후속 답변| P
  F[FrogNano-4B-2609 :8091] <--> G
  M[Gemma 4 12B IT :8092] <--> G
  T[Hy-MT3-1.8B :8094] <--> SS
  T <--> K
  G <--> PS[Perplexity Search API]
  G <-.-> SA[복수의 검색엔진<br/>failover]
  G -->|판정| PD[Perplexity Decisions API]
```

## 메시지 흐름 요약 / Message flow in brief

1. relay가 디스코드 메시지를 받아 **신호**(멘션/답장, 이름 호출, 끼어들기 …)를 판정해요. 봇을 부르지 않은 메시지에 끼어들지는 FrogNano-4B-2609가 정하고, 모델이 실패하거나 직접 호출을 처리 중이면 조용히 넘어가요. 질문과 멘션을 나눠 보내도 답은 한 번만 나가요.
2. 에이전트를 깨우기 전에 **gate**가 먼저 봐요. 규칙 → 정체성 가드 → FrogNano-4B-2609 분류 → FrogNano-4B-2609 작업 유형(+검색어)·요청 의도 판단 → Gemma 4 12B IT 로컬 우선 답변(가장 맞는 노트 + Perplexity Search API 결과, 파악한 의도 반영) → 판정(Perplexity Decisions API) 순서예요.
3. 결과는 **LOCAL**(로컬 모델이 바로 답), **QUEUE**(리서치 후 로컬 모델이 이어서 답), **FORWARD**(에이전트에게 전달), **SKIP**(아무것도 안 함) 중 하나예요.
- **Gemma 4 12B IT가 바쁘면 FrogNano-4B-2609가 먼저 답하고, Gemma가 한가해지면 후속 답변 (2026-12-21):** 봇을 직접 부른 Discord 메시지(멘션, 봇 답장에 대한 답글, 이름 호출, DM)의 로컬 답변 경로(`local_first`·`kb_answer`)가 Gemma 4 12B IT를 부르려는데 Gemma가 바쁘면, 잠금을 최대 45초 기다리는 대신 FrogNano-4B-2609(:8091, thinking 끔)가 같은 근거(노트·검색 발췌, 대화 맥락, 요청 의도 요약)로 짧은 한국어 답을 먼저 써요. 바쁨 판단은 relay 프로세스 안의 Gemma 답변 잠금이 잡혀 있거나, `127.0.0.1:8092/slots`(0.3초 제한)에서 모든 슬롯이 `is_processing`일 때예요(API 요청이 Gemma를 쓰는 경우도 잡아요). `/slots`에 닿지 않으면 바쁘지 않은 것으로 봐요. 빠른 답도 기존 규칙 검사·정체성 가드·근거 토큰 검사를 거치고, LOCAL 답변처럼 원래 메시지에 답장으로 올라가요. FrogNano가 바쁘거나(최대 4초 대기) 시간 초과·SKIP·검사 탈락이면 예전처럼 Gemma를 기다려요. 빠른 답이 올라간 뒤에는 백그라운드 작업(한 번에 하나씩, 대기열 최대 10개, 메시지마다 한 번)이 Gemma가 한가해질 때까지 최대 180초 기다렸다가, 저장해 둔 근거·맥락·의도 요약과 빠른 답을 참고로 넣어 평소의 Gemma 답변(규칙 검사 + 판정)을 만들고, "이어서 정리하면, "으로 시작해 원래 메시지에 새 답장으로 올려요. Gemma 후속 답이 SKIP·판정 FAIL·오류이거나 빠른 답과 거의 같으면 아무것도 올리지 않고 로그만 남겨요. 후속 답을 올릴 때 빠른 답은 확인 답글처럼 취급해(`--ack-id`) 중복 답변 검사에 걸리지 않고, 그 사이 다른 봇 답이 달렸으면 올리지 않아요. 끼어들기와 다른 수동 신호는 두 번 올리지 않도록 이 경로를 쓰지 않아요. 설정 `discord_gemma_busy_frognano_followup`(기본 켬). API 요청은 응답을 여러 번 보낼 수 없어서, Gemma가 바쁘면 FrogNano-4B-2609가 한 번만 답하고 후속 답변은 없어요.
- **넘기기 전 확인 답글은 FrogNano-4B-2609의 예비 답변 (2026-12-21):** 직접 부른 메시지를 리서치 대기열(QUEUE)에 넣으며 확인 답글을 달 때, 그리고 프론티어 쪽으로 FORWARD할 때(확인 답글이 아직 없을 때, 직접 호출과 bot-followup), FrogNano-4B-2609(:8091, thinking 끔, 최대 7초)가 지식 노트·저장된 검색 발췌를 참고해 지금 답할 수 있는 내용을 1–2문장으로 먼저 말하고 "자세한 내용은 더 알아보고 이어서 답할게요."처럼 더 알아보고 이어서 답하겠다는 말로 끝내요. 시간 초과·오류·빈 출력·규칙/정체성 가드 탈락·FrogNano 바쁨(최대 2초 대기)이면 곧바로 기존 무작위 확인 문구를 써서 넘기기가 늦어지지 않아요. 봇 자신에 대한 정체성 질문과 끼어들기에는 쓰지 않아요. 영어 메시지에도 써요(2026-12-21부터, 그 전에는 영어 메시지를 건너뛰었어요). 영어 메시지면 영어 지침으로 영어로 된 예비 답변을 쓰고 "I'll look into the details and follow up."처럼 더 알아보고 이어서 답하겠다는 말로 끝내며, 약속하는 말이 없으면 이 문장을 덧붙여요. 영어 예비 답변은 한국어 문장 검사 대신 영어 검사(한글·일본어·중국어 섞임, 길이, 거절·얼버무림, 링크·멘션·모델 이름, 정체성 주장)를 거치고, 실패하면 영어 확인 문구를 써요. 코드 표기용 백틱은 지우고 내용은 남겨요. 올라간 예비 답변의 메시지 ID는 `preliminary_acks.json`에 기록되어, `reply.py`의 중복 답변 검사, 리서치 대기열의 "이미 답함" 검사, 프론티어 풀의 게시 확인이 이를 답이 아니라 확인 답글로 봐요. 그래서 리서치 뒤 후속 답변과 프론티어 답변은 예전처럼 원래 질문에 올라가요. 설정 `discord_frognano_preliminary_ack`(기본 켬).
- **FrogNano-4B-2609도 이미지를 봐요 (2026-12-21):** FrogNano-4B-2609(:8091)는 멀티모달 프로젝터 `mmproj-FrogNano-4B-2609-bf16.gguf`와 함께 기동해요. 그래서 Gemma 4 12B IT 대신 FrogNano가 답할 때(API에서 Gemma가 바쁘거나 실패했을 때, Discord에서 이미지가 있는 직접 호출 중 Gemma가 바쁘거나 Gemma 멀티미디어 호출이 실패했을 때, 이미지가 있는 직접 호출을 QUEUE·FORWARD로 넘기기 전 예비 답변) 첨부 이미지를 그대로 보고 답해요. Discord에서 Gemma가 바빠 FrogNano가 먼저 답한 이미지 요청은, Gemma가 한가해지면 같은 이미지로 Gemma 후속 답변이 이어져요. 자세한 내용은 [docs/message-flow.md](docs/message-flow.md).
- **리서치 대기열 등록 오류 수정 (2026-12-21):** relay가 리서치 대기열에 넣을 때 `intent_hint`를 키워드 인자로 넘겨 `run_in_executor`가 `TypeError`를 내던 문제를 `functools.partial`로 고쳤어요. 이 오류 때문에 확인 답글을 단 뒤 대기열 등록이 실패해 FORWARD로 넘어가고 있었어요.
4. 리서치는 이 서버의 보조 프론티어 모델 작업(신호 실행, 45분 갱신 실행)이 지식 노트로 쌓고, 끝나면 relay가 그 노트로 원래 질문에 후속 답변을 달아요.

- **시간은 어디에 쓰이나(측정):** Gemma 4 12B IT의 답변 작성이 약 35–60초로 가장 큰 비용이에요. FrogNano-4B-2609 호출은 1–3초 안팎이고, 판정은 약 0.2–0.3초예요(예전 Gemma 판정은 약 15초).

- **끼어들기도 같은 경로:** 끼어들기도 노트 답변 → 로컬 우선 → 리서치 대기열 순서로 처리하고 답할 게 없으면 조용히 SKIP해요. "다시 답해봐" 같은 짧은 후속 지시는 직전 질문과 봇의 이전 답을 맥락으로 써요.
- **리서치는 보조 프론티어 모델:** 호스팅 리서치 루틴 두 개(신호 기반, 15분 갱신)를 지우고, 같은 지침을 이 서버의 보조 프론티어 모델이 헤드리스로 실행해요. 신호·대기열 웨이크는 웹훅 대신 실행기를 백그라운드로 띄우고, 45분 갱신은 워치독이 살려 두는 반복 스크립트가 맡아요. 리서치는 실행마다 보조 프론티어 모델이 자체 검색 도구로 웹 검색을 새로 해요. relay의 Search API는 호출하지 않고, Markdown으로 변환해 쌓아 둔 페이지는 API 호출 없는 읽기 전용 참고예요.
- **정기 리서치 45분 · 대기열 확인 답글:** 정기 리서치 갱신은 45분마다 돌아요(`research_scheduled_interval_s`, 기본 2700초). 질문을 리서치 대기열에 넣을 때는 원래 질문에 짧은 확인 답글을 달고, 문구는 14개 중에서 무작위로 골라요. 예: "잠깐만요, 찾아보고 이어서 답할게요.", "냐옹, 제가 찾아보고 이어서 답할게요 😺", "한번 살펴보고 올게요. 확인되는 대로 답할게요.". 중복 항목과 끼어들기(설정 `research_queue_ack_interject` false)에는 달지 않아요. 후속 답변은 확인 답글을 고치지 않고 원래 질문에 새 답장으로 올라와요.
- **내용 없는 재촉·후속:** "대답해줘", "아직이야?", "더 자세히", "왜?" 같은 메시지는 같은 사람의 앞선 요청을 유효 질문으로 써서 검색어·노트 선택·검색·리서치 대기열에 써요(`nudge_ctx_resolve`).
- **1:1 DM:** Catswords OSS 서버 멤버가 봇에게 보낸 DM은 직접 멘션처럼 같은 파이프라인(노트 답변 → 로컬 우선 → 리서치 → 루틴)으로 답해요. 멤버가 아니면 조용히 무시해요(`dm_enabled`로 끔).
- **보조 프론티어 모델 풀:** 리서치와 FORWARD 작업(도구가 필요한 작업, 레포 수정 PR, 로컬로 답하지 못한 질문)을 사용량 여유가 있는 쪽이 맡아요. 모두 여유가 없거나 실행이 게시 전에 실패하면 예전처럼 답변 루틴으로 넘겨요(2026-12-12 21:11 KST부터 한동안 답변 루틴은 사용량 소진으로 요청을 거부했어요). 자세한 내용은 [docs/architecture.md](docs/architecture.md)의 "보조 프론티어 모델 풀" 절을 보세요.
- **세 번째 보조 프론티어 모델:** 풀에는 보조 프론티어 모델이 세 개 있어요. 세 번째도 같은 풀에서 사용량 여유(주간 한도 남은 비율)로 고르고, 한도·인증·실행 불가 오류가 나면 쿨다운에 들어가 건너뛰며 다른 모델로 다시 시도해요. 사용량을 읽을 수 없으면 여유를 모르는 모델로 보고 여유를 아는 모델 뒤에 둬요. 셋 다 사람의 승인 없이 돌아요. 설정의 모델 목록에서 항목을 지우면 바로 빠져요(재시작 필요 없음). 테스트: `tmp/pool_test65.py`(8개).
- **코드 요청은 프론티어 먼저:** 봇을 직접 부르는 메시지(멘션, 이름 호출, 봇 답변에 이어진 후속)가 코드를 요구하면(예: "백트래킹 알고리즘 예시 보여줘", "파이썬으로 피보나치 짜줘", 코드 작성·구현·예제·스니펫 요청) 로컬 답변(노트 + 검색 + Gemma 4 12B IT)을 거치지 않고 곧바로 FORWARD해서 보조 프론티어 모델 풀이 답해요. 풀이 못 맡으면 답변 루틴이 맡아요. 프론티어 쪽을 아예 못 쓸 때(여유 있는 모델이 없고 루틴 전달도 막힘, 또는 실행이 게시 전에 실패하고 루틴 전달도 실패)에만 예전 로컬 경로로 답해요. "재귀가 뭐야?" 같은 개념 질문, 잡담, 단어 "코드"만 언급한 글, 봇 자신에 대한 질문, 끼어들기는 해당되지 않아요. 설정 `code_request_frontier`(끄면 예전 동작). 자세한 내용은 [docs/message-flow.md](docs/message-flow.md)의 "코드 요청은 프론티어 먼저" 절. 테스트: `tmp/code_req_test66.py`. 코드 요청이어도 리서치는 그대로 돌아요. 감시 채널 메시지의 리서치 신호 수집은 답변 경로와 별개라서 곧바로 FORWARD해도 건너뛰지 않아요.
- **코드 요청 라우팅 보강:** "python insane 코드"처럼 언어로 시작해 코드·예제로 끝나는 짧은 글도 코드 요청으로 인식하고, 봇 답변에 이어진 후속은 부모 메시지가 코드 요청이었거나 봇 답변이 프론티어 쪽에서 나왔으면 코드 요청으로 이어받아 프론티어로 보내요. 설정 `code_request_inherit`(끄면 이어받기 없음). 테스트: `tmp/code_req_test69.py`. 자세한 내용은 [docs/message-flow.md](docs/message-flow.md).
- **이미지·오디오·비디오는 로컬 Gemma 4 12B IT가 먼저 봐요:** `media_local.py`가 디스코드 이미지, 오디오(음성 메시지 포함), 비디오 첨부의 로컬 이해를 한곳에서 맡아요. 봇을 부르는 실시간 메시지(`direct` / `bot-followup`)나 답장·멘션만 있는 답장이 가리키는 메시지에 이런 첨부가 있으면, `--mmproj`로 기동하고 비전·오디오 입력을 켠 로컬 Gemma 4 12B IT(:8092)가 한 번의 멀티모달 호출로 먼저 보고 듣고 답해요. 이미지·오디오·비디오가 하나이거나 섞여 있어도 같아요. 로컬 처리 동안 참조 수로 관리하는 "입력 중" 표시를 유지해요. `image_local.py`와 `audio_local.py`는 `media_local.py`를 다시 내보내는 얇은 호환 모듈로 남아 있어요. 받는 형식은 이미지 `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, 오디오·음성 메시지 `.wav`, `.mp3`, `.ogg`, `.oga`, `.opus`, `.m4a`, `.flac`, `.aac`(`ffmpeg`로 16 kHz 모노 WAV로 변환), 비디오 `.mp4`, `.mov`, `.mkv`, `.webm`, `.avi`, `.m4v`(`ffprobe`가 영상·음성 스트림을 확인하고, `ffmpeg`가 대표 프레임을 최대 768 px로 1–4장 뽑으며, 음성 트랙이 있고 `local_video_extract_audio`가 true이면 16 kHz 모노 WAV로 추출)예요. 실패하면(꺼져 있음, 파일 개수·용량·길이 초과, 지원하지 않는 파일, 내려받기 또는 `ffmpeg`/디코딩 오류, 로컬 모델 바쁨·다운·시간 초과·HTTP 오류, 입력 형식 미지원, 빈 답·`SKIP`·검수 탈락) `(None, info)`를 돌려주고 `gate.py`가 프론티어 쪽(보조 프론티어 모델 풀, 그다음 루틴)으로 넘겨요. 도구 작업이 필요한 요청은 예전처럼 프론티어 쪽으로 가요. 설정 `local_media_enabled`, `local_image_enabled`, `local_audio_enabled`, `local_video_enabled`(끄면 해당 처리를 로컬에서 하지 않고 프론티어 쪽으로), `pool_image_forward`(끄면 예전 동작), `pool_image_engines`. 자세한 내용은 [docs/message-flow.md](docs/message-flow.md).
- **리서치는 검색 옵션을 모두 켜요:** 리서치 실행에서 보조 프론티어 모델의 검색 옵션(실시간 웹 검색, 검색 컨텍스트 크기 high, 웹 페이지 가져오기)을 모두 켜요. 이미 켜져 있던 것은 그대로고, 답변 실행은 바뀌지 않아요. 설정 `pool_research_search_all`(끄면 예전 동작). 테스트: `tmp/research_search_test71.py`. 자세한 내용은 [docs/knowledge-and-research.md](docs/knowledge-and-research.md).
- **심층 조사 요청은 루틴이 직접 리서치해요:** "심층 조사해 줘", "최신 정보로 알려줘", "최대한 찾아봐", "노트로 답하지 말고 조사해 줘"처럼 깊은 조사나 최신 정보를 분명히 요청하면 노트 답변·리서치 대기열·보조 프론티어 모델을 거치지 않고 루틴으로 바로 넘겨요. 루틴이 웹에서 직접 조사해 한 번에 답해요. 앞 대화에 이어진 요청이면 무슨 주제인지 힌트를 함께 보내요. 루틴 전달이 실패할 때만 보조 프론티어 모델이 맡아요. 설정 `deep_research_to_routine`(끄면 예전 동작). 테스트: `tmp/deep_research_test72.py`. 자세한 내용은 [docs/message-flow.md](docs/message-flow.md).
- **심층 조사 인식 넓힘:** 봇에게 하는 요청에 "심층 조사", "심층조사", "심층 리서치", "딥 리서치", "deep research"라는 말이 있으면 뒤에 무엇이 붙든(예: "심층 조사로 확인해 줘") 심층 조사 요청으로 보고 루틴으로 바로 넘겨요. "깊게/깊이 파 줘·파달라·찾아달라" 같은 요청도 포함해요. 같은 문장 안에 "하지 마" 같은 부정이 붙으면 제외해요. 2026-12-13 12:56 KST부터 저장된 답변 루틴 지침에 심층 조사 전용 절이 있어, 루틴이 웹에서 직접 조사해 답하고 오래 쓸 만한 기술 내용은 선택적으로 노트에 남겨요. 자세한 내용은 [docs/message-flow.md](docs/message-flow.md)와 [docs/knowledge-and-research.md](docs/knowledge-and-research.md).
- **검수는 Perplexity Decisions API:** 노트·검색 답변 검수를 `pplx-decider-v1.3`가 맡아 약 15초가 0.3초 안팎으로 줄었어요. API를 쓸 수 없을 때만 Gemma 4 12B IT 검수로 돌아가요. 노트 발췌·질문·답변이 외부 API로 나가요.
- **게이트웨이 멈춤 감시:** `loop_watch.py`가 이벤트 루프가 막힌 건지 상자가 통째로 멈춘 건지 `relay.log`에 구분해서 남겨요.
- **답변 품질·속도:** 상위 3개 검색 결과 페이지를 답변 전에 변환, 질문의 고유 이름이 없는 노트는 고르지 않음, 서버 설정과 프롬프트 캐시로 답변 속도 개선.
- **페이지 본문:** 저장된 검색 결과의 페이지를 백그라운드에서 받아 MarkItDown으로 Markdown 변환·축적하고, 로컬 답변과 리서치 작업이 그 본문 단락을 써요.
- **로컬 우선:** 작업 요청만 루틴이 답하고, 나머지는 Gemma 4 12B IT가 노트 + Perplexity Search API 결과(축적 저장소)로 답해요.
- **영속 백그라운드 파이프라인은 DBOS:** 2026-12-20부터 리서치 대기열의 트리거·후속 답변·타임아웃 전달, 코드 요청의 로컬 대체, 페이지 본문 변환은 relay와 같은 이벤트 루프에서 도는 DBOS 3.9.0(SQLite 모드)의 영속 큐로 실행돼요. relay가 재시작되면 끝난 단계(예: Gemma 4 12B IT 후속 답변 생성)는 저장된 결과를 다시 쓰고, 중복 전송은 별도 장부(`dbos_delivered.sqlite`)로 막아요. 실시간 수신·게이트, llama.cpp 직접 호출, 분리 실행 프로세스와 워치독은 그대로 둬요. 자세한 내용은 [docs/architecture.md](docs/architecture.md)의 "영속 백그라운드 파이프라인" 절을 보세요.
- **한국어·영어 외 축적 자료 자동 영어 번역 (Hy-MT3-1.8B :8094, 2026-12-21):** 웹 페이지 아카이브(`page_markdown.py`·`r2_pages.py`), 검색 결과 캐시(`search_store.py`·`d1_search_store.py`), 지식 노트(`r2_notes.py`)를 저장할 때 본문이 한국어·영어가 아닌 언어(일본어·중국어·유럽어 등)로 판별되면 `mt_translate.py`가 로컬 번역 서버(`Hy-MT3-1.8B`, `Hy-MT3-1.8B-1.25bit.gguf`, `127.0.0.1:8094`)로 영어로 번역해 저장해요(코드 블록·URL 보존, YAML 프론트매터에 `orig_lang`·`translated_to: en` 기록). 한국어·영어 자료는 번역 서버를 호출하지 않고, 번역 서버가 내려가 있거나 실패하면 원문을 그대로 저장해요(fail-open).
- **llama.cpp는 welsonjs 버전으로 고정:** 2026-12-21부터 로컬 모델 서버(FrogNano-4B-2609 :8091, Gemma 4 12B IT :8092)는 `gnh1201/welsonjs` `native/llamacpp` **`b9871.390c307.2`**(커밋 `390c307752ab78fd8189f359d6954c9ba1be74af`, `STQ1_0`용 `0001-stq1_0.patch` 포함)로 빌드한 `llama-server`로 돌아요. 앞으로도 이 welsonjs 버전을 유지하고 다른 llama.cpp 버전으로 바꾸지 않아요. 자세한 내용은 [아키텍처](docs/architecture.md#로컬-모델-서버-llamacpp)와 [운영](docs/operations.md#시작과-중지)에 있어요.
- **설정 스키마는 msgspec:** 2026-12-20부터 `gate_config.json`은 msgspec 0.23.0 구조체(`schemas.py`)로 읽는 시점에 검증해요. 키 이름 오타, 타입 오류, 깨진 JSON이 있으면 오류를 기록하고 마지막으로 정상 읽은 설정을 유지해요. 같은 모듈이 DBOS 워크플로 페이로드와 JSONL 대기열 레코드도 검증해요. 자세한 내용은 [docs/architecture.md](docs/architecture.md)의 "설정·페이로드 스키마 검증" 절을 보세요.
- **연구 노트는 객체 저장소와 맞춰요:** 로컬 `knowledge/`는 BM25 검색용 디스크 캐시로 두고, `r2_notes.py`가 S3 호환 객체 저장소(Cloudflare R2)의 `knowledge/` 접두사와 노트를 맞춰요. relay는 기동 때 게이트웨이 준비를 기다리지 않고 백그라운드로 받아 오고, 리서치 작업은 실행 전에 받고 끝난 뒤 올려요. 저장소에 닿지 않아도 relay·검색·리서치는 멈추지 않아요. 자세한 내용은 [docs/knowledge-and-research.md](docs/knowledge-and-research.md)의 "객체 저장소 동기화" 절을 보세요.
- **터널 상태도 워치독이 점검해요:** 2026-12-21부터 `watchdog.sh`는 30초 주기마다, `cloudflared`가 실행 중이고 로컬 `127.0.0.1:8093/health`가 200일 때만 공개 `/health`를 확인해요. 공개 확인이 연속 2회 실패하고 마지막 터널 재시작 뒤 120초 이상 지났을 때만 멈춘 `cloudflared`를 SIGTERM(10초 안에 끝나지 않으면 SIGKILL)으로 끝내고 같은 명령으로 다시 띄우며, 토큰 없이 `watchdog.log`에 기록해요. 자세한 내용은 [docs/operations.md](docs/operations.md)의 "Cloudflare Tunnel 상태 점검" 절을 보세요.
- **사용자가 적은 URL도 저장하고 다시 써요:** 2026-12-21부터 메시지 본문에 직접 적은 공개 `http(s)` URL도 검색 결과처럼 저장하고 변환·재활용해요. `search_store.extract_user_urls()`가 메시지당 최대 3개를 고르면서 Discord 첨부 CDN, `localhost`·내부 이름, 사설·루프백·링크로컬·예약 IP, 아이디·비밀번호가 든 URL 등을 DNS 조회 없이 걸러 내고, 실제로 받을 때는 `page_markdown`이 리다이렉트마다 DNS로 공개 주소인지 다시 확인해요. Discord 로컬 답변(`local_first.py`)은 이 URL을 기존 미리 처리 한도 안에서 먼저 변환해 보고, API(`api_server.py`)도 2026-12-21부터 답변 전에 상위 페이지를 제한 시간 안에서 미리 변환해요. 이미 변환된 페이지가 있으면 두 경로 모두 이번 답변에서 바로 본문을 참고해요. 자세한 내용은 [docs/knowledge-and-research.md](docs/knowledge-and-research.md)를 보세요.
- **검색 결과·페이지·노트는 Cloudflare D1·R2에 두고 3단계 캐시로 써요:** 2026-12-21부터 누적 검색 결과·페이지 메타데이터·본문 단락은 Cloudflare D1(`speedwagon-search`), 변환된 Markdown 원문은 R2 `speedwagon` 버킷의 `search-pages/`, 연구 노트는 같은 버킷의 `knowledge/`에 영구 보관해요. 답변 경로는 L1 메모리 캐시(토큰 인덱스와 `relevant()` 결과 최대 64건·60초)와 L2 로컬 디스크(`search-store/store.sqlite3`, 온디맨드로 R2에서 받는 `pages/*.md`, 상한 200 MB / 2,000개)만 읽고, 로컬 쓰기는 백그라운드에서 D1·R2로 반영해요. `start.sh`·relay·API 기동 때나 첫 조회 때 로컬 데이터가 비어 있으면 D1·R2에서 자동으로 복원하므로, 로컬 디스크가 비어도 바로 예전 검색 데이터를 써요. 런타임 D1 연결은 클라우드 비밀 저장소의 `cloudflare-d1-api-token`으로 확인됐어요(로컬과 D1의 5개 테이블 건수 일치). relay는 D1을 300초마다, 노트는 900초마다 맞춰요. 자세한 내용은 [docs/knowledge-and-research.md](docs/knowledge-and-research.md)의 "Cloudflare D1·R2 영구 저장" 절을 보세요.
- **검색은 복수의 검색엔진 failover로 보완해요:** 2026-12-20부터 `search_store.py`는 Perplexity Search API에 더해 보조 검색 제공자를 써요. 기본값(`serpapi_mode` `"fallback"`)에서는 Perplexity 키가 없거나 호출이 실패하거나 결과가 비었을 때만 부르고, `"merge"`이면 두 결과를 합쳐요. 보조 검색 결과는 기존 검색 결과와 같은 형식으로 바꿔 같은 캐시와 저장소에 쌓아요. 사용량 제한이 있는 API라서 HTTP 429·인증 오류·할당량 오류·시간 초과·키 없음 같은 실패는 조용히 무시하고, 429·할당량·인증 오류 뒤에는 15분 동안 부르지 않아요. 키는 클라우드 비밀 저장소(Key Vault)에서 읽어 저장소 밖 권한 0600 파일에 둬요. 자세한 내용은 [docs/knowledge-and-research.md](docs/knowledge-and-research.md)의 "SerpApi 검색 제공자" 절을 보세요.

## 문서 / Docs

- [docs/architecture.md](docs/architecture.md) — 구성 요소, 포트, 데이터 파일
- [docs/uml.md](docs/uml.md) — UML 다이어그램: 시퀀스(메시지 처리 흐름), 클래스·모듈 의존, 상태 기계(메시지·리서치 대기열 항목)
- [docs/message-flow.md](docs/message-flow.md) — 신호, gate 단계, 결정, 답장 대상 처리, 다중 서버 규칙
- [docs/knowledge-and-research.md](docs/knowledge-and-research.md) — 지식 노트, 검색, 리서치 대기열, 후속 답변
- [docs/safety.md](docs/safety.md) — 정체성 가드, 출력 가드, 비밀 정보, 속도 제한, 승인 규칙
- [docs/operations.md](docs/operations.md) — 시작/중지, 워치독, 로그, 테스트, 롤백, 버전 이력

## 표기 / Naming

로컬 모델(FrogNano-4B-2609, Gemma 4 12B IT)과 llama.cpp 서버는 실제 이름으로 적어요. 이 서버에서 리서치와 작업을 맡는 세 모델은 "보조 프론티어 모델"로만 적어요. 호스팅되는 답변 쪽은 "프론티어 모델", "에이전트 시스템", "루틴(자동 실행 작업)"처럼 일반 용어로만 적어요.
Local models are named as they are; the hosted side is described generically.

## 범위 / Scope

- **Chat Completions 호환 HTTP API와 Cloudflare Tunnel:** `api_server.py`가 `127.0.0.1:8093`에서 `GET /health`(비인증), `GET /v1/models`(별칭 `GET /models`, 단건 조회 `GET /v1/models/{id}`·`GET /models/{id}` 포함), `POST /v1/chat/completions`(논스트리밍·SSE 스트리밍, Bearer 인증)을 제공하고, 브라우저의 CORS 사전 요청(`OPTIONS`)에도 응답해요. 외부에 노출하고 받아들이는 모델은 `speedwagon`(로컬 BM25 지식 노트 발췌와 필요 시 웹 검색 결과 + Gemma 4 12B IT) 하나뿐이에요. 모델 목록과 단건 조회는 `speedwagon`만 돌려주고, 내부 실행 모델인 Gemma 4 12B IT·FrogNano-4B-2609를 포함한 다른 모델 ID를 직접 고르면 HTTP 400(`Unknown model ... Available models: speedwagon.`)으로 거부해요. `model`을 생략하면 `speedwagon`으로 처리해요. 이 API는 `cloudflared` 터널(`--protocol http2`, `--token-file`)로 공개 HTTPS 호스트에 연결해요. 복원 시 저장소 밖 권한 `0600` 파일인 `~/.config/discord-relay/api.key`(API 키)와 `~/.config/discord-relay/cloudflared-<name>.token`(터널 토큰)을 배치하면 돼요. 2026-12-21부터 자동 제목 요청이 아닌 일반 `speedwagon` 답변 요청도 Discord처럼 FrogNano-4B-2609(`request_intent.py`)로 요청 의도를 한 문장으로 판단해 Gemma 4 12B IT에 참고로 넘기고(자동 제목 요청·단순 인사·계산은 건너뜀), 정체성 가드 지시와 오늘 날짜를 시스템 메시지에 넣으며, 답변 전에 상위 결과 페이지를 미리 변환해요. 2026-12-21부터 `stream: true` 요청은 대기 중에 빈 `data:` 청크를 보내지 않고, 업스트림 모델이 HTTP 200으로 응답한 뒤에만 SSE 헤더를 열어 실제 업스트림 청크만 전달해요(스트림이 열린 뒤 오래 멈추면 `: keepalive` 주석). 스트리밍·논스트리밍 모두 클라이언트 연결이 끊기면 준비 단계와 업스트림 모델 호출을 바로 취소해요. 일반 `speedwagon` 답변 요청 때 Gemma 4 12B IT가 바쁘면(이 API의 다른 답변이 진행 중이거나 Gemma 슬롯이 모두 처리 중이면) 같은 컨텍스트로 FrogNano-4B-2609가 바로 답하고(`route=frognano_fallback(gemma_busy)`), Gemma 4 12B IT가 클라이언트에 응답을 보내기 전에 연결 실패·시간 초과·HTTP 5xx로 실패해도 FrogNano-4B-2609로 한 번 다시 시도해요(`route=frognano_fallback(gemma_error)`). 응답의 모델 이름은 항상 `speedwagon`이에요. 자세한 내용은 [docs/architecture.md](docs/architecture.md)와 [docs/operations.md](docs/operations.md)를 보세요.

이 저장소에는 소스 코드, 토큰, 웹훅 주소, 서버·사용자 식별자, 대화 원문, 실제 지식 노트 내용이 들어 있지 않아요.
No source, secrets, webhook URLs, IDs, chat logs or note contents are included.

## 라이선스 / License

이 저장소의 문서는 [크리에이티브 커먼즈 저작자표시-비영리-동일조건변경허락 4.0 국제 라이선스(CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko)로 배포해요. 전문은 [LICENSE](LICENSE)에 있어요.
The documents in this repository are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE).

© 2026 Namhyeon Go
