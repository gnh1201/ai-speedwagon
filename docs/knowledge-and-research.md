# Knowledge and research / 지식과 리서치

**한국어** | [English](knowledge-and-research.en.md)

## 지식 노트 / Notes

`knowledge/` 폴더에 리서치 루틴이 쌓는 주제별 마크다운 노트가 있어요(현재 100개 안팎).
- **`INDEX.md`** — 한 줄에 한 주제: `- [주제](파일.md) — 핵심 한 줄 (마지막 갱신 시각)`. 검색과 지식 목록 답변의 기반이에요.
- **`research-log.md`** — 루틴이 무엇을 조사·수정했는지, 답변 루틴이 어떤 노트를 읽었는지 남기는 로그.
- **`state.json`** — 리서치 루틴이 채널별로 어디까지 읽었는지 기억하는 커서.
- 노트는 출처와 검증 상태를 적고, 봇의 이전 답이 맞았는지/틀렸는지도 기록해요(오류 발견 시 정정).
- 이 저장소에는 노트 내용을 싣지 않아요.

## 검색 (`kb.py`)
모델 없이 동작하는 검색이에요(차가운 질의 약 40 ms).
- 한글 바이그램 + 영문 단어 토큰, **BM25**에 필드 가중치(파일명 > 제목 > 헤딩 > 본문 등). 노트가 바뀌면 인덱스를 다시 읽어요.
- 신뢰도는 idf 가중 **질의 커버리지**와 점수로 판단해요. 기준에 못 미치면 "약한 매치"예요.
- "그간 조사한 거 말해봐" 같은 요청 문구는 검색에서 걸러내고, 약어 별칭(예: ECC ↔ 타원곡선), 파일명 필드, 짧은 영문 약어의 가중치 보정을 써요.
- `retrieve_file`은 특정 노트 하나로 검색 범위를 제한해요(후속 답변에 사용).

## 웨이크 브리프 / Wake brief
gate가 FORWARD하는 직접 호출·이름 호출·후속 발언 웨이크에 relay가 `brief`를 붙여요: 맞는 노트 최대 3개의 발췌(총 약 1500자). 답변 루틴은 이 발췌를 출발점으로 쓰되, 시간에 민감한 내용은 다시 확인해요. 모델 호출 없이 검색만 하고(약 2 ms), 오류 시엔 브리프 없이 전달해요.

## 노트 기반 로컬 답변 (`kb_answer.py`)
[message-flow](message-flow.md)의 6단계예요. 요점:
- 대화 맥락(앞 8개, 같은 질문자의 뒤 5개)을 익명화(질문자/봇/참여자A…)하고 링크·멘션을 가려서 "신뢰할 수 없는 데이터"로 프롬프트에 넣어요.
- 의도 한 문장 → 답 1~2문장. 첫 문장이 의도에 직접 답해야 해요(예/아니오 먼저).
- 노트에 없는 숫자·날짜·버전·이름은 거부하고, "확인했어요"류 검증 주장과 미래형 과거 날짜도 거부해요. 널리 알려진 안정적인 배경지식 보강은 허용해요.
- 답변에서 "노트/메모에 따르면" 같은 표현은 쓰지 않아요.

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

1. **적재.** QUEUE 결정이면 relay가 `research-queue.jsonl`에 항목을 추가해요(질문 텍스트, 채널·메시지 식별자, 상태 등). 질문에는 답장 대상 해석이 반영된 **유효 텍스트**가 들어가요.
2. **중복 제거.** 같은 메시지는 같은 항목. 같은 정규화 텍스트나 토큰 자카드 유사도 ≥ 0.85인 열린 항목이 최근(기본 6시간) 있으면 `dup_of`로 연결돼서 따로 조사하지 않고, 대표 항목이 끝날 때 함께 끝나요.
3. **트리거.** `research_queue_loop`가 15초마다 틱을 돌려, 아직 트리거되지 않은 항목을 **한 번의 웨이크**로 리서치 루틴에 보내요. 시간당 횟수(기본 4)와 최소 간격(기본 120초)이 있고, 실패한 시도도 횟수에 포함돼요. 일반 신호 기반 웨이크도 대기열 정보를 함께 실어 항목을 처리해요.
4. **리서치.** 루틴이 조사해 노트를 쓰고 `research-done.jsonl`에 `{id, status: done|failed, note_path, done_at}` 한 줄을 추가해요(같은 id는 마지막 줄이 유효). 루틴은 대기열 파일을 읽기만 해요.
5. **후속 답변.** relay가 완료를 감지하면 그 **노트 하나**로 검색 범위를 제한해 Gemma 4 12B IT로 답을 쓰고(같은 규칙·의도·judge), **원래 질문에 답장**으로 올려요. 맥락은 그 시점의 최신 대화를 다시 가져와서 써요.
6. **실패 처리.** 리서치 실패, 노트 없음, judge FAIL, 게시 실패, 2시간 타임아웃이면 답변 루틴에 FORWARD해요(최대 3회 재시도).
7. **이중 답변 방지.** 후속 답변 직전, 게시 직전(Gemma 4 12B IT가 70~90초 걸리므로), 모든 FORWARD 폴백 직전에 relay가 이후 채널 메시지를 읽어 **봇이 이미 그 질문에 답했는지** 확인해요(질문에 대한 답장, 질문의 답장에 대한 답장, 질문자를 멘션한 충분히 긴 비답장 메시지; 확인 답글은 제외). 답했으면 `skipped_already_answered`로 끝내요. 확인 자체가 실패하면 예전처럼 진행해요. 답장이 아닌 멘션만 있는 메시지가 앞 질문을 넘겨받아 대기열에 들어간 경우(bak47)에는, 그 앞 질문에 봇이 단 답도 "이미 답함"으로 봐요.
8. **끼어들기 항목(bak50).** 봇을 부르지 않은 메시지에 끼어들기로 정해진 질문·기술 이야기도 같은 대기열에 들어와요(`kind`가 `interject`). 조사 후 답은 원 메시지에 대한 답장으로 올라가요. 만든 지 `interject_queue_max_age_s`(기본 1800초)를 넘긴 끼어들기 항목은 대화가 이미 지나갔다고 보고 조사 요청·답·넘기기 없이 `dropped`로 끝내요. 에이전트 시스템으로 넘길 때는 직접 호출이 아니라 끼어들기로 표시해요.
9. **링크 항목(bak52).** 링크가 있는 질문·요청은 노트 검색 없이 곧바로 대기열에 들어와요([링크 먼저 리서치](message-flow.md#링크-먼저-리서치-bak52)). 항목에 `link_research: true`와 `urls`가 붙고, 웨이크에도 링크 목록과 "링크된 페이지를 먼저 읽고 관련 노트를 만들거나 보강하라"는 안내가 실려요. 같은 글이어도 링크가 다르면 중복으로 묶지 않아요. 후속 답변은 다른 항목과 같아요(링크를 뺀 질문으로 그 노트에서 Gemma 4 12B IT가 답하고, 실패하면 FORWARD). 대기열 타임아웃(`research_queue_timeout_h`, 2시간)은 그대로예요.
10. **숫자·최신 정보 질문(bak53).** 하드 규칙 "숫자"나 "최신 정보·숫자·버전"에 걸린 질문·요청이 쓸 만한 노트가 없으면 대기열에 들어와요([숫자·최신 정보 질문도 먼저 리서치](message-flow.md#숫자최신-정보-질문도-먼저-리서치-bak53)). "~알고 싶어", "궁금" 같은 바람 표현도 질문·요청으로 봐요. 이후 처리는 다른 항목과 같아요.

## 설정 (비밀 아님)
`research_queue`(켜기/끄기), `research_queue_on`(대기열로 보내는 사유 목록), `research_queue_max_triggers_per_hour`, `research_queue_min_trigger_gap_s`, `research_queue_max_pending`, `research_queue_dedup_h`, `research_queue_timeout_h`, `research_queue_poll_s`, `research_queue_forward_retries`, `research_followup_min_coverage`, `research_followup_min_score`, `research_queue_post_ack`, `research_followup_skip_answered`, `interject_queue_max_age_s`, `link_research_first`, `fact_rule_research_first`.

## 신호 기반 리서치 웨이크 (`research_gate.py`)
대기열과 별개로, 감시 채널의 새 메시지를 버퍼에 모아 두었다가 약 5분마다 확인해요. 인사·감사·웃음·너무 짧은 글은 버리고, 링크·코드·기술 용어·버전·사고·진로·제품명은 조사 대상으로 봐요. 애매한 건 FrogNano-4B-2609가 YES/NO를 판단하고, 모델 오류 시엔 의미 있는 글자 20자 이상이면 통과시켜요. 대상이 있을 때만 리서치 루틴을 깨우고(웨이크 간 최소 5분), 시크릿은 호출 시점에 파일에서 읽어 로그에 남기지 않아요. 이 버퍼는 답변 게이트와 독립이에요.

## 축적 검색 저장소 (`search_store.py`, bak54)
- Perplexity Search API 결과는 모두 `/workspace/discord-relay/search-store/`에 쌓여요. `store.sqlite3`(검색어, 결과는 URL 기준 하나로 합침, 검색어-결과 연결)와 `searches.jsonl`(API 검색어 한 줄씩: 시간, 검색어, 메시지 해시, URL, 제목)이에요. 원래 메시지 식별자는 저장하지 않고 단방향 해시만 남겨요.
- 로컬 답변은 이번 검색 결과와 함께 예전에 쌓인 관련 결과도 근거로 써요.
- 리서치 루틴은 자체 검색과 별도로 저장소를 조회해요(API 호출 없음):
  `cd /workspace/discord-relay && venv/bin/python search_store.py query "주제 키워드" -n 8` (`--days 30`, `--json` 가능), `recent`, `stats`.
- API 키는 git 밖의 권한 600 파일에서 읽고, 오래되면 클라우드 비밀 저장소에서 다시 읽어요. 키는 로그·문서·채팅에 남기지 않아요.
- 설정: `search_enabled`, `search_store_context`, `search_max_queries_per_msg`(3), `search_max_results`(5), `search_max_requests_per_hour`(30), `search_max_requests_per_day`(300), `search_cache_h`(72), `search_cache_h_realtime`(6), `search_context_results`, `search_context_chars`.

## 페이지 본문 변환 (Microsoft MarkItDown, bak55)
Search API 결과는 URL과 짧은 발췌 위주라서, 저장된 결과의 페이지를 받아 Markdown으로 바꿔 쌓아요(`page_markdown.py`, MarkItDown 0.1.10 + PDF 지원).
- **답변을 늦추지 않아요.** 새 검색 결과가 저장되면 relay의 백그라운드 스레드가 깨어나 대기 중인 URL이 있을 때만 짧게 사는 별도 프로세스(`nice 10`, 락 파일로 하나만)를 띄워 최대 25개를 처리해요. MarkItDown과 PDF 도구(약 100MB)는 그 프로세스가 도는 동안에만 메모리를 써요. 로컬 답변은 이 작업을 기다리지 않아요. 방금 검색된 페이지는 아직 변환 전일 수 있어서, 그 답변은 API 발췌를 쓰고 다음 답변부터 본문을 써요.
- **받아오는 규칙:** 요청 12초 제한, 페이지당 3MB 상한, http/https만, 공개 주소만(내부망·로컬·메타데이터 주소는 거부하고 리다이렉트마다 다시 검사), 전체 1초에 1요청 이하 + 같은 호스트는 4초 간격, 시간당 120건, 봇임을 밝히는 User-Agent. HTML·일반 텍스트·Markdown·PDF만 변환하고 그 밖의 형식은 건너뛰어요. 실패는 1시간·6시간·24시간 간격으로 최대 3번 다시 시도하고, 404/410·변환 불가 형식·본문 200자 미만(자바스크립트 전용·유료 벽)·오류 페이지는 최종 처리로 더 시도하지 않아요.
- **정리:** HTML에서 내비게이션·헤더·푸터·사이드바·폼·스크립트·쿠키/동의/메뉴/공유 같은 블록을 먼저 걷어 내고, MarkItDown이 바꾼 뒤 이미지와 링크 주소를 지우고 빈 줄을 줄여요. 본문은 4만 자까지 저장해요.
- **저장 위치:** `search-store/pages/<sha1(URL)>.md`(머리말: url, title, fetched_at KST, source_query, status, content_type, chars, truncated + 본문). `store.sqlite3`의 `pages`(URL당 한 줄: 상태, 제목, 파일 경로, 시도 횟수, 다음 시도 시각, 요약 600자)와 `chunks`(약 520자 단락과 단어 집합)에 이어져요. URL 기준 중복 없음. 변환된 페이지는 14일이 지났고 더 새로운 검색에서 다시 나왔을 때만 다시 받아요.
- **로컬 답변:** Gemma 4 12B IT 프롬프트의 검색 블록이 API 발췌 대신 질문과 가장 잘 맞는 본문 단락을 써요(질문과 FrogNano-4B-2609 검색어 둘로 따로 점수를 매겨 한국어 질문이 영어 페이지에도 맞아요). 이번 검색 결과에 없지만 질문과 잘 맞는 저장 페이지는 본문이 없는 결과를 대신해 최대 2개까지 들어와요. 블록 크기는 예전 발췌 블록과 같은 1200자라서 프롬프트가 길어지지 않아요(같은 질문 측정: 발췌 31.9–32.4초, 본문 30.4–30.5초). 페이지 내용은 신뢰할 수 없는 외부 텍스트로 표시해요.
- **리서치 루틴용 명령(API 호출 없음):**
  `cd /workspace/discord-relay && venv/bin/python search_store.py pages "키워드" -n 5` (제목, URL, 받은 시각, 맞는 단락; `--chars 600 --days 30 --per-page 2`),
  `venv/bin/python search_store.py page <URL 또는 해시 앞부분>` (한 페이지 전문, `--max-chars`),
  `venv/bin/python search_store.py fetch -n 10` (대기 중인 페이지를 지금 변환), `venv/bin/python page_markdown.py stats`.
- **설정(재시작 없이 반영, 기본 켬):** `page_markdown_enabled`, `page_markdown_context`, `page_markdown_context_chars`(1200), `page_markdown_context_extra_pages`(2), `page_markdown_max_chars`(40000), `page_markdown_max_bytes`(3000000), `page_markdown_fetch_timeout_s`(12), `page_markdown_min_gap_s`(1.0), `page_markdown_host_gap_s`(4.0), `page_markdown_max_per_hour`(120), `page_markdown_refetch_days`(14), `page_markdown_max_attempts`(3), `page_markdown_batch`(25).
