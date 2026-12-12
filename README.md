# ai-speedwagon

**한국어** | [English](README.en.md)

디스코드 봇 **Technical Speedwagon** (닉네임 냥미네이터 / 스피드웨건)의 현재 구성을 정리한 문서 저장소예요.
Documentation of how the Technical Speedwagon Discord bot is put together today. 코드가 아니라 **구조와 동작 원리** 문서예요.

## 이 봇은 무엇인가 / What it is

기술 커뮤니티 디스코드 서버에서 돌아가는 봇이에요. 멘션이나 답장으로 부르면 답하고, 기술 대화가 올라오면 필요할 때만 끼어들어요.
핵심 아이디어는 **역할 분담**이에요.

| 역할 | 맡는 쪽 | 하는 일 |
|---|---|---|
| 빠른 판단 | 로컬 소형 모델 **FrogNano-4B-2609 (Q4_K_M)** | 메시지 분류(SOCIAL/TECH/HARD), 작업 유형(WORK/RESEARCH)과 검색어 0–3개, 이름 호출, 끼어들기 판단, 리서치 필요 여부 |
| 답변 작성 | 로컬 모델 **Gemma 4 12B IT** (QAT Q4_0) | 노트·검색 결과 기반 짧은 답변(의도 확인 포함), 인사·잡담·지식 목록 답변과 그 검수, 답변 판정의 대체 수단 |
| 답변 판정·검색 | **Perplexity Decisions API**(`pplx-decider-v1.3`), **Perplexity Search API** | 노트·검색 답변을 PASS/FAIL로 판정(약 0.3초), 로컬 답변의 검색 결과 제공. 밖으로 나가는 텍스트는 검색어와 판정용 발췌·질문·답변뿐이에요 |
| 작업 | 이 서버의 **보조 프론티어 모델** 두 개 중 여유 있는 쪽 (bak63), 대체 경로는 프론티어 모델 기반 **에이전트 시스템** (답변 루틴) | 도구가 필요한 작업, 레포 수정 PR, 로컬로 답하지 못한 질문 |
| 리서치 | 이 서버에서 직접 도는 **보조 프론티어 모델** 작업 (bak62, bak63부터 두 모델 중 여유 있는 쪽) | 웹 리서치, 지식 노트 작성과 갱신 |

## 설계 목표 / Design goals

1. **싸고 빠르게.** 흔한 질문은 로컬 모델이 지식 노트를 보고 바로 답해요. 에이전트는 꼭 필요할 때만 깨워요.
2. **일은 에이전트가, 말은 로컬이.** 도구·파일·레포 작업은 에이전트가 하고, 설명·비교·추천 같은 말로 끝나는 질문은 리서치 후 로컬 모델이 답해요.
3. **정체를 말하지 않아요.** 봇은 자기가 어떤 모델·제공사 위에서 도는지 말하지 않아요. 질문 라우팅과 출력 필터 두 겹으로 막아요.
4. **안전하게 실패해요.** 로컬 모델이 죽었거나 느리거나 판단이 애매하면, 답을 만들어내지 않고 에이전트에게 넘겨요(fail-open / forward).
5. **조용해요.** 한 채널에서 말이 많아지지 않도록 속도 제한과 중복 방지를 여러 겹 둬요.
6. **되돌릴 수 있어요.** 대부분의 기능이 설정 파일의 플래그 하나로 꺼지고, 변경마다 백업(`.bakNN`)을 남겨요.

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
  W --> A[답변 루틴<br/>에이전트 시스템]
  A --> P
  Q --> RR[리서치 작업<br/>보조 프론티어 모델 풀]
  S[신호 기반 리서치 웨이크] --> RR
  H[15분 주기 리서치 갱신 작업] --> RR
  RR --> K[(knowledge/ 노트)]
  K --> G
  RR -->|research-done| R
  R -->|노트로 후속 답변| P
  F[FrogNano-4B-2609 :8091] <--> G
  M[Gemma 4 12B IT :8092] <--> G
  G <--> PS[Perplexity Search API]
  G -->|판정| PD[Perplexity Decisions API]
```

## 메시지 흐름 요약 / Message flow in brief

1. relay가 디스코드 메시지를 받아 **신호**(멘션/답장, 이름 호출, 끼어들기 …)를 판정해요. 봇을 부르지 않은 메시지에 끼어들지는 FrogNano-4B-2609가 정하고, 모델이 실패하거나 직접 호출을 처리 중이면 조용히 넘어가요. 질문과 멘션을 나눠 보내도 답은 한 번만 나가요.
2. 에이전트를 깨우기 전에 **gate**가 먼저 봐요. 규칙 → 정체성 가드 → FrogNano-4B-2609 분류 → FrogNano-4B-2609 작업 유형(+검색어) → Gemma 4 12B IT 로컬 우선 답변(가장 맞는 노트 + Perplexity Search API 결과, 의도 확인) → 판정(Perplexity Decisions API) 순서예요.
3. 결과는 **LOCAL**(로컬 모델이 바로 답), **QUEUE**(리서치 후 로컬 모델이 이어서 답), **FORWARD**(에이전트에게 전달), **SKIP**(아무것도 안 함) 중 하나예요.
4. 리서치는 이 서버의 보조 프론티어 모델 작업(신호 실행, 15분 갱신 실행)이 지식 노트로 쌓고, 끝나면 relay가 그 노트로 원래 질문에 후속 답변을 달아요.

- **시간은 어디에 쓰이나(측정):** Gemma 4 12B IT의 답변 작성이 약 35–60초로 가장 큰 비용이에요. FrogNano-4B-2609 호출은 1–3초 안팎이고, 판정은 bak59 이후 약 0.2–0.3초예요(예전 Gemma 판정은 약 15초).

- **bak58 끼어들기도 같은 경로:** 끼어들기도 노트 답변 → 로컬 우선 → 리서치 대기열 순서로 처리하고 답할 게 없으면 조용히 SKIP해요. "다시 답해봐" 같은 짧은 후속 지시는 직전 질문과 봇의 이전 답을 맥락으로 써요.
- **bak62 리서치는 보조 프론티어 모델:** 호스팅 리서치 루틴 두 개(신호 기반, 15분 갱신)를 지우고, 같은 지침을 이 서버의 보조 프론티어 모델이 헤드리스로 실행해요. 신호·대기열 웨이크는 웹훅 대신 실행기를 백그라운드로 띄우고, 15분 갱신은 워치독이 살려 두는 반복 스크립트가 맡아요.
- **bak61 내용 없는 재촉·후속:** "대답해줘", "아직이야?", "더 자세히", "왜?" 같은 메시지는 같은 사람의 앞선 요청을 유효 질문으로 써서 검색어·노트 선택·검색·리서치 대기열에 써요(`nudge_ctx_resolve`).
- **bak60 1:1 DM:** Catswords OSS 서버 멤버가 봇에게 보낸 DM은 직접 멘션처럼 같은 파이프라인(노트 답변 → 로컬 우선 → 리서치 → 루틴)으로 답해요. 멤버가 아니면 조용히 무시해요(`dm_enabled`로 끔).
- **bak63 보조 프론티어 모델 풀:** 보조 프론티어 모델이 두 개가 됐고, 리서치와 FORWARD 작업(도구가 필요한 작업, 레포 수정 PR, 로컬로 답하지 못한 질문)을 사용량 여유가 있는 쪽이 맡아요. 둘 다 여유가 없거나 실행이 게시 전에 실패하면 예전처럼 답변 루틴으로 넘겨요(2026-12-12 21:11 KST부터 한동안 답변 루틴은 사용량 소진으로 요청을 거부했어요). 자세한 내용은 [docs/architecture.md](docs/architecture.md)의 bak63 절을 보세요.
- **bak59 검수는 Perplexity Decisions API:** 노트·검색 답변 검수를 `pplx-decider-v1.3`가 맡아 약 15초가 0.3초 안팎으로 줄었어요. API를 쓸 수 없을 때만 Gemma 4 12B IT 검수로 돌아가요. 노트 발췌·질문·답변이 외부 API로 나가요.
- **bak57 게이트웨이 멈춤 감시:** `loop_watch.py`가 이벤트 루프가 막힌 건지 상자가 통째로 멈춘 건지 `relay.log`에 구분해서 남겨요.
- **bak56:** 상위 3개 검색 결과 페이지를 답변 전에 변환, 질문의 고유 이름이 없는 노트는 고르지 않음, 서버 설정과 프롬프트 캐시로 답변 속도 개선.
- **bak55 페이지 본문:** 저장된 검색 결과의 페이지를 백그라운드에서 받아 MarkItDown으로 Markdown 변환·축적하고, 로컬 답변과 리서치 작업이 그 본문 단락을 써요.
- **bak54 로컬 우선:** 작업 요청만 루틴이 답하고, 나머지는 Gemma 4 12B IT가 노트 + Perplexity Search API 결과(축적 저장소)로 답해요.

## 문서 / Docs

- [docs/architecture.md](docs/architecture.md) — 구성 요소, 포트, 데이터 파일
- [docs/message-flow.md](docs/message-flow.md) — 신호, gate 단계, 결정, 답장 대상 처리, 다중 서버 규칙
- [docs/knowledge-and-research.md](docs/knowledge-and-research.md) — 지식 노트, 검색, 리서치 대기열, 후속 답변
- [docs/safety.md](docs/safety.md) — 정체성 가드, 출력 가드, 비밀 정보, 속도 제한, 승인 규칙
- [docs/operations.md](docs/operations.md) — 시작/중지, 워치독, 로그, 테스트, 롤백, 버전 이력

## 표기 / Naming

로컬 모델(FrogNano-4B-2609, Gemma 4 12B IT)과 llama.cpp 서버는 실제 이름으로 적어요. 이 서버에서 리서치와 작업을 맡는 두 모델은 "보조 프론티어 모델"로만 적어요. 호스팅되는 답변 쪽은 "프론티어 모델", "에이전트 시스템", "루틴(자동 실행 작업)"처럼 일반 용어로만 적어요.
Local models are named as they are; the hosted side is described generically.

## 범위 / Scope

이 저장소에는 소스 코드, 토큰, 웹훅 주소, 서버·사용자 식별자, 대화 원문, 실제 지식 노트 내용이 들어 있지 않아요.
No source, secrets, webhook URLs, IDs, chat logs or note contents are included.
