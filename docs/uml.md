# UML diagrams / UML 다이어그램

**한국어** | [English](uml.en.md)

이 문서는 구성 요소와 배치를 보여 주는 [구조도](architecture.md)와 별개로, 메시지가 모듈 사이를 어떻게 오가는지(시퀀스), 모듈끼리 어떻게 이어지는지(클래스·모듈 의존), 메시지와 리서치 대기열 항목이 어떤 상태를 거치는지(상태 기계)를 UML로 보여 줘요. 다이어그램은 GitHub에서 그려지는 Mermaid로 적었고, 모두 현재 `discord-relay` 코드를 기준으로 해요. 지면을 위해 세부 분기(다중 서버 규칙, DM, 문서 첨부, 이미지·오디오·비디오 등)는 줄였고, 자세한 규칙은 [message-flow](message-flow.md)와 [knowledge-and-research](knowledge-and-research.md)에 있어요.

## 1. 시퀀스 다이어그램 — 메시지 처리 흐름

relay가 메시지를 받고, 이름 호출·끼어들기를 FrogNano-4B-2609가 판단한 뒤, gate가 규칙 → 분류 → 작업 유형 순서로 판단해요. 로컬 답변 경로에 들어가면 FrogNano-4B-2609가 요청 의도를 별도 호출로 요약하고, Gemma 4 12B IT가 노트·검색 근거와 의도 요약으로 답을 쓰며, 판정을 통과하면 게시해요. 노트가 없으면 리서치 대기열에 들어가 리서치 뒤 같은 경로로 답하고, 로컬로 답할 수 없으면 FORWARD로 보조 프론티어 모델 풀이나 답변 루틴에 넘겨요.

```mermaid
sequenceDiagram
  autonumber
  actor U as 사용자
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
  participant DB as dbos_runtime.py (DBOS 큐)
  participant RJ as 리서치 작업 (보조 프론티어 모델 풀)
  participant FP as 보조 프론티어 모델 풀 · 답변 루틴

  U->>D: 메시지
  D->>R: 게이트웨이 이벤트 (on_message)
  opt 멘션 없이 이름으로 부르거나 봇을 부르지 않은 메시지
    R->>NC: 이름 호출 · 끼어들기 판단
    NC->>F: YES/NO 또는 INTERJECT 확률
    F-->>NC: 판단 결과
    NC-->>R: 신호 (direct · interject) 또는 무시
  end
  R->>G: gate.decide(kind, 대상, 최근 대화)
  G->>G: 1단계 규칙 · 2단계 답장 대상 해석 · 3단계 정체성 가드
  alt 규칙으로 결정됨
    G-->>R: SKIP 또는 FORWARD
  else 모델 단계
    G->>F: classify (SOCIAL / TECH / HARD)
    F-->>G: 라벨
    opt 직접 호출 · bot-followup · 끼어들기이고 SOCIAL이 아님
      G->>F: work_type (WORK / RESEARCH + 검색어 0–3개)
      F-->>G: 작업 유형과 검색어
    end
    alt WORK 또는 코드 요청
      G-->>R: FORWARD
    else RESEARCH · 로컬 답변 경로
      G->>RI: _intent_hint (별도 호출)
      RI->>F: 요청 의도 요약 (최근 대화 맥락 포함)
      F-->>RI: 의도 요약
      RI-->>G: intent_hint (실패 시 없음)
      G->>LF: local_first.answer 또는 kb_answer.try_answer (intent_hint 포함)
      LF->>LF: kb.retrieve 노트 · search_store · page_markdown 근거 모으기 (본문의 공개 URL 저장·재활용 포함, 빈 저장소는 D1에서 복원)
      LF->>M: 노트 · 검색 발췌 · [요청 의도 분석 (참고용)]로 답변 생성
      M-->>LF: 답변
      LF->>LF: 규칙 검사 · 출력 가드
      LF->>J: 의도 적합성과 사실 판정
      J-->>LF: PASS / FAIL
      LF-->>G: 답변 또는 실패 이유
      alt 답변 통과
        G-->>R: LOCAL + 답변
        R->>D: reply.py로 답글 게시
      else 노트 없음 · 약함 → 리서치 대기열 대상
        G->>RI: _intent_for_queue (대기열용 의도 요약)
        RI-->>G: intent_hint
        G-->>R: QUEUE + intent_hint
        R->>D: 확인 답글 (끼어들기 · 중복 제외)
        R->>Q: enqueue (항목에 intent_hint 저장)
        R->>DB: 15초 확인에서 트리거 워크플로 넣기
        DB->>Q: 트리거 대상과 웨이크 내용 준비
        DB->>RJ: 리서치 웨이크 (횟수 제한)
        RJ->>RJ: 객체 저장소에서 노트 받기 (fail-open)
        RJ->>RJ: 조사 후 knowledge/ 노트 작성
        RJ->>RJ: 바뀐 노트를 객체 저장소에 올리기 (fail-open)
        RJ-->>Q: research-done.jsonl
        R->>DB: 완료 감지 후 후속 답변 워크플로 넣기
        DB->>LF: kb_answer.answer_from_note (저장된 intent_hint 포함, 단계로 저장)
        LF->>M: 그 노트로 후속 답변 생성 · 판정
        M-->>LF: 답변
        LF-->>DB: 답변 또는 실패
        alt 후속 답변 성공
          DB->>D: 원래 질문에 답장 (dbos_delivered.sqlite로 중복 방지)
        else 실패 · 2시간 타임아웃
          DB->>FP: FORWARD (최대 3회, 재시도 사이 영속 대기)
        end
      else 대기열 대상 아님 · 판정 FAIL
        G-->>R: FORWARD
      end
    end
  end
  opt FORWARD
    R->>FP: do_forward: 보조 프론티어 모델 풀, 못 맡으면 답변 루틴
    FP->>D: 답글 게시
  end
  D-->>U: 봇의 답
```

- 요청 의도 요약은 게이트 분류·작업 유형 호출과 합치지 않고, 로컬 답변 경로(또는 리서치 대기열 적재)에 들어갈 때만 따로 불러요. 이유는 [message-flow](message-flow.md)의 "별도 호출로 두는 이유"를 보세요.
- 리서치 대기열의 트리거·후속 답변·타임아웃 전달은 2026-12-20부터 DBOS 워크플로로 실행돼요. relay가 재시작되면 끝난 단계(예: Gemma 4 12B IT 후속 답변 생성)는 저장된 결과를 다시 써요([architecture](architecture.md)의 "영속 백그라운드 파이프라인" 절).
- relay는 기동 때 객체 저장소에서 연구 노트를 백그라운드로 받아요. 리서치 작업의 받기·올리기는 실패해도 조사를 멈추지 않아요([knowledge-and-research](knowledge-and-research.md)의 "객체 저장소 동기화" 절).
- 판정은 Perplexity Decisions API가 맡고, API를 쓸 수 없을 때만 Gemma 4 12B IT가 대신 판정해요.
- 심층 조사 요청은 모델 단계 전에 규칙 단계에서 루틴으로 바로 FORWARD돼요(루틴 전달이 실패하면 보조 프론티어 모델 풀).
- 오류·시간 초과·판단 애매는 FORWARD로 끝나요(fail-open).

## 2. 클래스·모듈 의존 다이어그램

핵심 파이썬 모듈과 주요 함수, 모듈 사이의 호출 관계예요. 점선은 필요할 때만 부르는 관계예요.

```mermaid
classDiagram
  direction LR
  class relay_py {
    <<relay.py>>
    +on_message() 게이트웨이 메시지 수신
    +handle_message() 신호 판정과 배치
    +_gate_then_post() gate.decide 호출과 결정별 처리
    +do_forward() 보조 프론티어 모델 풀 또는 루틴으로 전달
    +research_queue_loop() 15초마다 항목을 찾아 DBOS에 넣음
    +local_fallback_loop() JSONL 대체 항목을 DBOS로 옮김
    +page_markdown_poll_loop() 페이지 변환 워크플로 넣기
    +_startup_r2_pull() 기동 때 노트를 백그라운드로 받고, 빈 검색 저장소를 D1에서 복원
    +_cloud_sync_loop() 300초마다 D1, 900초마다 노트 동기화
  }
  class gate_py {
    <<gate.py>>
    +decide() 결정 진입점, 답변 언어 판정
    +deterministic() 1단계 규칙
    +model_stage() 하드 규칙과 classify
    +classify() FrogNano-4B-2609 SOCIAL / TECH / HARD
    +work_type() FrogNano-4B-2609 WORK / RESEARCH + 검색어
    +_intent_hint() 로컬 답변용 의도 요약
    +_intent_for_queue() 대기열용 의도 요약
    +research_queue_check() QUEUE 가능 여부
    +strip_reasoning() Discord 답변에서 추론 블록·남은 태그 제거
    +reasoning_leak() 남은 추론 표시 확인, 게시 차단
  }
  class request_intent_py {
    <<request_intent.py>>
    +enabled() frognano_intent_to_gemma 확인
    +extract() FrogNano-4B-2609 의도 요약과 최근 대화
    +clean() 출력 정리, 쓸 수 없으면 버림
  }
  class local_first_py {
    <<local_first.py>>
    +answer() 노트 + 검색 결과 + 페이지 구절로 답변
  }
  class kb_answer_py {
    <<kb_answer.py>>
    +try_answer() 노트 답변 생성, 의도 확인, 규칙 검사, 판정
    +_gen_note_answer() CoT 없이(thinking 끔) 노트 답변 생성, 섞인 추론 제거
    +answer_from_note() 리서치 뒤 그 노트로 후속 답변
    +_decisions_judge() Perplexity Decisions API 판정
    +try_list_answer() 지식 목록 답변
  }
  class kb_py {
    <<kb.py>>
    +retrieve() BM25 노트 검색
    +retrieve_file() 노트 하나로 범위 제한
    +build_brief() 웨이크 브리프
    +_load() 지문 캐시, 빈 knowledge/는 R2에서 복원
  }
  class search_store_py {
    <<search_store.py>>
    +search() Perplexity Search API, 캐시와 요청 한도
    +_serpapi_api() 복수의 검색엔진 failover, 결과 정규화와 쿨다운
    +serpapi_api_key() 보조 검색 비밀 저장소 키, 0600 파일과 메모리 캐시
    +relevant() 쌓인 결과에서 관련 항목, LRU 캐시 64건·60초
    +context_block() 검색 근거 블록
    +extract_user_urls() 본문의 공개 URL 추출과 안전 검사
    +record_user_urls() 사용자가 적은 URL 저장
  }
  class page_markdown_py {
    <<page_markdown.py>>
    +prefetch() 상위 결과 페이지 미리 변환
    +context_block() 페이지 본문 단락
    +set_wake_callback() 변환 요청을 DBOS 큐로 보냄
    +_spawn_batch() nice -n 10 별도 프로세스로 변환
    +set_busy() 답변 중 변환 멈춤
    +read_page() 페이지 전문, 없으면 R2에서 온디맨드
  }
  class research_queue_py {
    <<research_queue.py>>
    +enqueue() 항목 추가와 중복 연결
    +untriggered(), due() 트리거·완료·타임아웃 대상 조회
    +mark_triggered(), update() 상태 기록
    +build_wake() 리서치 웨이크 내용
    +pick_ack() 확인 답글 문구 선택
  }
  class dbos_runtime_py {
    <<dbos_runtime.py>>
    +launch_dbos() 같은 asyncio 루프에서 DBOS 기동, concurrency=1 큐 등록
    +research_trigger_workflow() 리서치 웨이크
    +research_followup_workflow() 노트로 후속 답변 또는 전달
    +research_timeout_workflow() 타임아웃 전달
    +local_fallback_workflow() 코드 요청 로컬 대체
    +page_markdown_batch_workflow() 페이지 변환 배치
    +DeliveredStore dbos_delivered.sqlite 중복 전송 방지
  }
  class schemas_py {
    <<schemas.py>>
    +load_gate_config() gate_config.json 검증, 잘못되면 마지막 정상 설정
    +GateConfig 유효한 설정 키 276개, 모르는 키 거부
    +check_payload() DBOS 워크플로 페이로드 검증
    +decode_jsonl_line() JSONL 대기열 행 검증
  }
  class research_gate_py {
    <<research_gate.py>>
    +collect() 리서치 신호 수집
    +evaluate() 웨이크 여부 판단
    +post_wake() 리서치 작업 실행
  }
  class selfmod_py {
    <<selfmod.py>>
    +detect() 소유자의 봇 수정 요청 인식
    +run() 기준 커밋 기록과 수정 실행
    +git_commit_and_push() 검증 통과 변경 커밋·푸시
    +git_restore() 실패 시 git으로 되돌림
  }
  class api_server_py {
    <<api_server.py>>
    +handle_health() 비인증 헬스체크
    +handle_models() 모델 목록 조회, speedwagon만 (/v1/models, 별칭 /models)
    +handle_model_retrieve() 단건 모델 조회, speedwagon 외에는 404 (/v1/models/:id, /models/:id)
    +handle_options() CORS 사전 요청, 인증 없이 204
    +cors_middleware() Origin 요청에 CORS 헤더 추가
    +handle_chat_completions() 채팅 완성·SSE 스트리밍, speedwagon 외 모델은 400
    +KeyLoader() 0600 키 파일 검증·자동 재로드
    +gather_web_search() FrogNano 검색 판단·의도(answer/title) 분류, search_store 조회, 결과 블록 생성
    +is_title_generation_request() 클라이언트 자동 제목 요청 규칙 감지, FrogNano로 전달
    +_append_cot_turn_reminder() 멀티턴 마지막 user 메시지에 CoT 리마인더 추가
    +_append_cot_prefill() 끝에 assistant <think> 프리필 추가
    +PrefillStreamRestorer 스트리밍 첫 델타에 프리필 복원, 중복 방지
    +ThinkTagTracker() 응답의 <think> 상태 기록 (think=yes/unclosed/no/skip)
  }
  class r2_notes_py {
    <<r2_notes.py>>
    +pull() 객체 저장소에서 노트 받기
    +push() 바뀐 노트를 객체 저장소에 올리기
    +sync() 받기 다음 올리기
    +status() 비밀값 없는 상태 요약
    +bootstrap_if_empty() 빈 knowledge/를 R2에서 복원
    +schedule_push() 노트 쓰기 뒤 백그라운드 올리기
  }
  class d1_search_store_py {
    <<d1_search_store.py>>
    +mark_dirty() 로컬 쓰기 뒤 백그라운드 D1 반영 예약
    +sync() 증분 올리기·받기
    +bootstrap_if_empty() 빈 로컬 검색 저장소를 D1에서 복원
    +status() 비밀값 없는 상태 요약
  }
  class r2_pages_py {
    <<r2_pages.py>>
    +schedule_upload_page() 변환된 페이지를 R2에 백그라운드 올리기
    +ensure_local_page() 로컬에 없는 페이지를 R2에서 받기
    +enforce_local_cache_cap() 로컬 pages/ 상한 200 MB·2,000개
  }
  class d1_db {
    <<Cloudflare D1 speedwagon-search>>
    +queries, results, qr, pages, chunks
  }
  class r2_bucket {
    <<Cloudflare R2 speedwagon>>
    +knowledge/ 연구 노트
    +search-pages/ 변환 Markdown
  }

  relay_py --> gate_py : gate.decide
  relay_py ..> r2_notes_py : 기동 때 pull
  relay_py ..> d1_search_store_py : 기동 때 복원, 주기 동기화
  relay_py --> research_queue_py : enqueue, 대상 조회
  relay_py --> dbos_runtime_py : launch, 워크플로 넣기
  dbos_runtime_py --> research_queue_py : 대기열 상태 조회·기록
  dbos_runtime_py --> schemas_py : 워크플로 페이로드 검증
  research_queue_py --> schemas_py : JSONL 행 검증
  api_server_py --> schemas_py : gate_config.json 검증
  api_server_py --> kb_py : build_brief
  api_server_py ..> search_store_py : search (speedwagon, 노트가 부족할 때), relevant, 사용자 URL
  api_server_py ..> d1_search_store_py : 기동 때 복원
  gate_py --> schemas_py : gate_config.json 검증
  search_store_py --> schemas_py : gate_config.json 검증
  selfmod_py ..> schemas_py : gate_config.json 검증
  dbos_runtime_py --> research_gate_py : post_wake
  dbos_runtime_py --> kb_answer_py : answer_from_note
  dbos_runtime_py ..> page_markdown_py : 별도 프로세스 변환 실행
  page_markdown_py ..> dbos_runtime_py : wake() 변환 요청
  relay_py --> selfmod_py : _selfmod_launch 분리 실행
  gate_py --> selfmod_py : _selfmod_check
  gate_py --> request_intent_py : _intent_hint, _intent_for_queue
  gate_py --> local_first_py : RESEARCH 로컬 우선 답변
  gate_py --> kb_answer_py : 노트 답변
  gate_py --> research_queue_py : 확인 답글 문구
  request_intent_py --> gate_py : _chat, _llm_lock
  local_first_py --> kb_py : retrieve
  local_first_py --> search_store_py : search, relevant, 사용자 URL
  local_first_py --> page_markdown_py : prefetch, context_block
  local_first_py --> kb_answer_py : try_answer
  kb_answer_py --> kb_py : retrieve, retrieve_file
  kb_answer_py ..> request_intent_py : intent_hint가 없을 때 extract
  search_store_py ..> page_markdown_py : 새 결과 URL을 변환 대기열로
  research_queue_py --> kb_answer_py : relay가 넘긴 answer_from_note 콜백
  research_queue_py --> research_gate_py : post_wake
  r2_notes_py --> schemas_py : gate_config.json 검증
  search_store_py ..> d1_search_store_py : mark_dirty, 비어 있으면 복원
  page_markdown_py ..> r2_pages_py : 변환 뒤 올리기, 온디맨드 받기
  kb_py ..> r2_notes_py : 빈 knowledge/ 복원
  d1_search_store_py --> d1_db : HTTP API 업서트·조회
  r2_pages_py --> r2_bucket : search-pages/
  r2_notes_py --> r2_bucket : knowledge/
```

- `relay.py`는 이름 호출(`name_call.py`), 끼어들기(`interject.py`), 답변 언어(`lang.py`), 답글 게시(`reply.py`)도 불러요. 여기서는 답변 경로의 핵심 모듈만 그렸어요.
- `selfmod.py`는 소유자의 봇 수정 요청만 처리하고, 기준 커밋을 기록한 뒤 검증을 통과한 변경을 git으로 커밋·푸시하며 실패하면 git으로 되돌려요([operations](operations.md)).
- `d1_search_store.py`와 `r2_pages.py`는 로컬 검색 저장소·변환 페이지를 Cloudflare D1(`speedwagon-search`)과 R2(`search-pages/`)에 영구 보관하고, 로컬이 비어 있으면 복원해요. 답변 경로는 로컬 캐시만 읽어요([knowledge-and-research](knowledge-and-research.md)의 "Cloudflare D1·R2 영구 저장" 절).
- `r2_notes.py`는 로컬 `knowledge/`와 S3 호환 객체 저장소(Cloudflare R2)를 맞춰요. relay는 기동 때 `pull()`하고, 리서치 작업(`research/run.py`)은 실행 전 `pull()`, 실행 뒤 `push()`해요.
- `search_store.py`는 Perplexity Search API에 더해 복수의 검색엔진 failover를 써요. 보조 검색이 실패하면 조용히 무시하고, 429·할당량·인증 오류 뒤에는 15분 동안 부르지 않아요([knowledge-and-research](knowledge-and-research.md)의 "SerpApi 검색 제공자" 절).

## 3. 상태 기계 다이어그램 — 메시지와 리서치 대기열 항목

메시지 한 건이 들어온 뒤 끝나기까지의 상태예요. 괄호 안 이름은 리서치 대기열 항목의 상태 이름이에요.

```mermaid
stateDiagram-v2
  [*] --> Received: Discord 메시지 수신
  Received --> Filtered: relay 신호가 아님, 규칙 SKIP
  Received --> Classified: 신호 있음, gate.decide
  Classified --> Filtered: 봇을 부르지 않은 끼어들기에 답할 것 없음
  Classified --> LocalAnswering: RESEARCH, 로컬 답변 경로
  Classified --> Escalated: WORK, 코드 요청, 오류·판단 애매
  state LocalAnswering {
    [*] --> IntentSummary
    IntentSummary --> GroundedAnswer: 의도 요약 또는 실패 시 노트만
    GroundedAnswer --> Judged: 규칙 검사와 판정
    Judged --> [*]
  }
  LocalAnswering --> LocalAnswered: LOCAL, 답변 통과
  LocalAnswering --> QueuedForResearch: 노트 없음·약함, QUEUE
  LocalAnswering --> Escalated: 대기열 대상 아님, FORWARD
  QueuedForResearch --> Researching: 리서치 웨이크에 포함 (triggered)
  QueuedForResearch --> Dropped: 오래된 끼어들기 항목
  Researching --> Researched: research-done, 노트 작성
  Researching --> Escalated: 리서치 실패, 2시간 타임아웃
  Researched --> PostResearchLocalAnswer: 그 노트로 후속 답변
  PostResearchLocalAnswer --> Replied: answered
  PostResearchLocalAnswer --> Escalated: 후속 답변 실패
  PostResearchLocalAnswer --> AlreadyAnswered: 그 사이 봇이 이미 답함
  LocalAnswered --> Replied: reply.py 게시
  Escalated --> Replied: 보조 프론티어 모델 풀 또는 루틴이 답함
  Escalated --> ForwardFailed: 재시도 소진
  Replied --> [*]
  Filtered --> [*]
  Dropped --> [*]
  AlreadyAnswered --> [*]
  ForwardFailed --> [*]
```

- 리서치 대기열 항목만의 상태 전이(중복 `dup_of`, `forward_failed` 등)는 [knowledge-and-research](knowledge-and-research.md)의 대기열 생명주기 그림을 보세요.
- QUEUE로 넣을 때 확인 답글이 먼저 달릴 수 있지만, 확인 답글은 답으로 세지 않아요.
