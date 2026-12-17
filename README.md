# t4core-stat-agent

**국가통계포털(KOSIS) 공식 통계를 근거로, 자연어 질문에 답변 · 차트 · 근거 표 · 출처를 함께 돌려주는 통계 질의응답 서비스**

출력 형식 예시입니다. 실제로는 조회한 값이 채워집니다.

```
질문  최근 5년간 대전의 인구 변화 추이
답변  대전광역시 총인구는 2021년 ○○명에서 2025년 ○○명으로 약 x.x% 감소했습니다. …
      [추이 차트]  [근거 표]  출처: 주민등록인구현황 「행정구역(시군구)별, 성별 인구수」 (KOSIS)
```

비슷한 통계표가 천 개 넘게 있어서, 질문에 맞는 표를 고르고 그 표의 숫자를 틀리지 않게 전하는 것이 이 프로젝트가 푸는 문제입니다.

- **표 찾기** — 키워드 · 의미 · 값 · 표 이름 검색을 합치고, 상위 후보는 LLM 이 표의 구조를 읽고 다시 순서를 매깁니다.
- **표마다 값이 다를 때** — 같은 조건인데 표마다 숫자가 다르면 알아채고, 어느 기준으로 볼지 선택지를 줍니다.
- **숫자 확인** — 답변은 통계표에서 잘라 낸 자료를 근거로 쓰고, 기본 답변에서는 자료에 없는 숫자(세 자리 이상)가 문장에 나오면 따로 표시합니다.
- **이어서 묻기** — "그럼 부산은?", "막대그래프로 바꿔 줘" 같은 후속 질문을 앞 질문의 조건에 이어서 처리합니다.

| | |
|---|---|
| 데이터 | KOSIS 국내통계 > 주제별 > **인구**(전수부문) + 주거 > 주택총조사. 검색 대상 **1,092개** 통계표 |
| 백엔드 | Python · FastAPI · DuckDB/Parquet · LangGraph · Kiwi BM25 · Plotly |
| 모델 | 대화 · 재정렬 `gpt-6.1-terra` (HyperCLOVA X 로 바꿀 수 있음) · 임베딩 CLOVA 임베딩 v2 (bge-m3) |
| 화면 | React 사용자 화면 · 관리자 콘솔 (`frontend/web`), Streamlit 확인용 화면 |
| 배포 | Docker · AWS EC2 3대 · PostgreSQL · pgvector · Redis · GitHub Actions |

> T4-Core 팀 프로젝트로 개발했고, 프로젝트가 끝난 뒤 이 저장소로 옮겼습니다.

## 목차

1. [빠른 시작](#1-빠른-시작)
2. [동작 방식](#2-동작-방식)
3. [API](#3-api)
4. [설정과 데이터 경로](#4-설정과-데이터-경로)
5. [폴더 구조](#5-폴더-구조)
6. [명령줄 도구](#6-명령줄-도구)
7. [평가](#7-평가)
8. [테스트](#8-테스트)
9. [Docker · 배포](#9-docker--배포)
10. [자주 나는 오류](#10-자주-나는-오류)
11. [남은 과제 · 데이터 출처](#11-남은-과제--데이터-출처)

---

## 1. 빠른 시작

**준비물:** Python 3.11 이상, Node.js 22 이상(웹 화면을 쓸 때), API 키 2~3개

| 키 | 쓰는 곳 |
|---|---|
| `KOSIS_API_KEY` | 통계 수집 (이미 수집한 데이터로 시작하면 필요 없음) |
| `HCX_API_KEY` | 임베딩 (표 검색) |
| `OPENAI_API_KEY` | 질의 분석 · 재정렬 · 답변 |

### 백엔드

> **통계 데이터는 저장소에 없습니다.** 이미 수집한 결과를 `storage/kosis_data` 에 두거나 `.env` 의 `KOSIS_DATA_DIR` 로 지정한 뒤 시작하세요 (`catalog.csv`, `meta/`, `raw/` 가 모두 있어야 합니다). 새로 받으려면 [6절](#6-명령줄-도구)의 수집 명령을 먼저 실행합니다 (오래 걸림).

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env                                   # 위의 키 입력 (OPENAI_API_KEY 줄은 주석을 풀어서)

python -m backend.core.config                          # 경로 확인 (KOSIS_DATA_DIR 에 ✓)
python -m backend.rag.ingestion.prepare                # 처음 한 번: 메타 프로필 → 표 색인 → CSV 값 사전
python -m backend.rag.okf build                        # 처음 한 번: 통계 용어 · 별칭 사전 (storage/okf 에서 만듦)

uvicorn backend.app_conversation:app --reload --port 8000   # http://localhost:8000/docs
```

`backend.app_conversation:app` 은 `backend.main:app` 의 모든 API 에 이어서 묻기(멀티턴) API 를 더한 것입니다.
앞 대화를 기억하려면 `.env` 에 `REDIS_URL` 또는 `CONVERSATION_CONTEXT_SIGNING_KEY`(임의의 긴 문자열)가 있어야 합니다. 둘 다 없으면 질문을 하나씩 따로 처리합니다.

### 웹 화면

```bash
cd frontend/web
npm install
cp .env.example .env.local      # 이어서 묻기 버튼을 보려면 VITE_CONVERSATION_API=true
npm run dev:web                 # 사용자 화면 http://localhost:5173
```

관리자 콘솔까지 켜려면 Supabase 설정이 필요합니다 → [frontend/web/README.md](frontend/web/README.md)

### 터미널에서 바로

```bash
python -m backend.agent "최근 5년간 대전의 인구 변화 추이"
pytest -q                       # 외부 API 를 부르지 않는 전체 테스트
```

### HyperCLOVA X 만 쓰기

OpenAI 키 없이 쓰려면 두 파일을 바꿉니다.

- `configs/llm.yaml` → `chat_model: "HCX-007"`
- `configs/search.yaml` → `llm_rerank.enabled: false` (재정렬도 HCX 로 하려면 `model: HCX-007`)

> LLM · 임베딩 API 를 부를 때마다 사용료가 발생합니다.

---

## 2. 동작 방식

```mermaid
flowchart LR
    subgraph PREP["준비 (한 번)"]
        K[KOSIS OpenAPI] -->|수집| R[(통계표 원본<br/>CSV · 메타)]
        R -->|prepare| IDX[(표 색인<br/>CSV 값 사전)]
        OKF[(OKF<br/>통계 용어 · 별칭 사전)]
    end
    subgraph ASK["질문마다"]
        Q[질문] --> T{이어지는<br/>질문?}
        T -->|새 질문| A["① 질의 분석<br/>시점 · 지역 · 대상 추출"]
        T -.->|조건 · 차트 변경| P[앞에서 고른<br/>표 재사용]
        A --> S["② 표 검색<br/>여러 채널 + LLM 재정렬"]
        S --> V["③ View 만들기<br/>조건대로 표 자르기"]
        V --> C{"표마다<br/>값이 다른가"}
        C -->|다름| SEL[선택지 제시]
        SEL -->|기준 선택| G
        C -->|같음| G["④ 계산 · 차트 · 답변"]
        P --> V
    end
    G --> OUT[답변 · 차트 · 근거 표 · 출처]
    IDX -.-> A
    IDX -.-> S
    OKF -.-> S
    R -.->|고른 표만 읽음| V
```

| 단계 | 하는 일 | 코드 |
|---|---|---|
| ① 질의 분석 | '작년', '혼자 사는' 같은 말을 연도와 통계 용어로 바꾸고, 실제 통계표에 있는 값과 연결합니다. 여러 지표를 물으면 질문을 나눕니다. | `backend/rag/query_analyzer` |
| ② 표 검색 | 의미(임베딩) · 값 · 표 이름 · 형태소 · 글자 단위 검색의 순위를 합친 뒤, 수록 연도 · 지역 수준 · 성별 · 연령이 질문과 맞는지로 조정하고 LLM 이 상위 후보를 다시 정렬합니다. 용어 풀이는 OKF(통계 용어 · 별칭 사전)를 씁니다. | `backend/rag/search`, `rerank`, `okf` |
| ③ View · 충돌 판정 | 고른 표를 질문 조건대로 자릅니다(**View**). 같은 조건의 값이 표마다 다르면 선택지를 만듭니다. | `backend/rag/view` |
| ④ 답변 | 차트 종류를 정하고, 증감률 · 비중을 계산하고, 차트와 문장을 만듭니다. | `backend/agent` |
| 이어서 묻기 | 새 질문인지, 조건이나 차트만 바꾼 것인지 판별합니다. 조건이나 차트만 바뀌면 앞에서 고른 표로 ③부터 다시 실행합니다. | `backend/agent/conversation` |

<details>
<summary><b>준비 단계 상세</b></summary>

| 단계 | 하는 일 | 결과 |
|---|---|---|
| 수집 `collector` | KOSIS 목록 → 전수/표본 판별 → 메타 → 수치 (4만 셀 제한 자동 분할, 이어받기) | `kosis_data/catalog.csv`, `meta/`, `raw/<조사>/<기관>_<표>.csv` |
| ① 메타 프로필 | catalog(selected) 표의 메타 JSON → 분류 종류·기간·단위 요약 | `parquet/meta_profiles.jsonl` |
| ② 표 색인 | 표마다 "무엇을 세었는가" 설명문 + Kiwi BM25 토큰 (지역 코드·연도 목록은 넣지 않음) | `indices/table_index/` |
| ③ CSV 값 사전 | 원본 CSV 의 열 머리·분류 값·항목·단위·실제 수록 연도·주석 → 값 → 표 역색인 (바뀐 표만 다시) | `csv_index/` |
| 정규화 (지연) | 검색에서 **처음 뽑힌 표만** 그때 raw → tidy parquet + 프로필 | `parquet/processed/`, `profiles/` |

`python -m backend.rag.ingestion.prepare` 또는 `POST /api/v1/ingest/prepare` 가 ①②③ 을 한 번에 합니다. catalog·meta·raw 가 바뀌면 다시 실행합니다.

`python -m backend.rag.okf build` 는 저장소에 들어 있는 OKF 카탈로그(`storage/okf`: 통계표 1,092개 · 분류 265개 · 개념 36개)에서 어휘 사전과 별칭을 만듭니다. 빌드가 없어도 검색은 되지만 별칭은 쓰이지 않습니다. 형식은 [docs/OKF_FORMAT.md](docs/OKF_FORMAT.md).

</details>

<details>
<summary><b>① 질의 분석 상세</b></summary>

질문 → `QueryAnalysis {status, slots, clarifications, sub_queries, view_bundle, trace}`. 새 질문의 재작성에 LLM 을 보통 1회 부릅니다.

| 단계 | 파일 | 내용 |
|---|---|---|
| 코드 추출 | `extract.py` | 상대 시점(작년·최근 N년)·연대('80~90년대', '2000년대 초반')·연도 범위·시도·성별·연령·국적·출생연도를 정규식 + `dictionary/rule_dict.json` 으로 |
| 용어 사전 | `terms.py` | 일상어 → 통계어 (`dictionary/term_dict.json`, '혼자 사는' → 1인가구) |
| LLM 슬롯 | `slots.py` | 슬롯 12개(시점·지역·전출지·전입지·국적·대상·성별·연령·조건·이동·지표·비교축) + 의도 9종 + 하위 질문 |
| 검증 | `validate.py`, `measures.py` | 질문에 근거 없는 값 빼기, 계산 단어('구성비') 떼기, 하위 질문 정리 |
| 접지 | `lexicon.py`, `grounding.py` | 슬롯 값 → CSV 에 실제로 있는 값·표 (rule_dict > CSV > term_dict > 학습 사전) |
| 시점 규칙 · 되묻기 | `clarify.py` | '요즘' = 자료의 최신 연도, '추이' = 최근 5개 해, 해끼리 비교 = 표의 수록 기간 전체. 필수 슬롯(시점·지역·대상) 확인 |
| 서브쿼리 | `decompose.py`, `roles.py` | 표 단위로 나누기 (지표마다), 분모('…중 비율')·조건('…가 N명 이상') 검색 단위 |
| 검색 문장 · View 입력 | `search_text.py`, `adapter.py` | 지역·시점 단어를 뺀 검색 문장 + View 슬롯(연도 int, 연령 {from,to}, View 의도 4종) |
| 어휘 확인 | `vocab.py`, `vocab_suggest.py` | 표 · 질문 · 용어 사전 어디에도 없는 재작성 값 빼기 ([docs/VOCAB_GROUNDING.md](docs/VOCAB_GROUNDING.md)) |

해끼리 비교: 비교축이 연도(`year_axes`: 연도·해·시점 …)이고 시점이 없으면('혼인건수가 가장 적은 해는?') 시점을 비워 두고, View 가 표의 **수록 기간 전체**를 씁니다 (`year_compare_years: 0`). 최근 N년으로 하려면 `configs/pipeline.yaml` 의 `year_compare_years: N`. '최근 10년 …' 처럼 기간을 적으면 그 기간, '추이' 는 위의 최근 5개 해.

지역: '전국과 서울 비교' 처럼 전국을 다른 지역과 함께 물으면 `지역: [전국, 서울특별시]` 로 넘겨 View 에 전국 합계 행과 서울 행이 함께 들어갑니다. 전국만 물으면 지역을 비워 두고 View 기본값(전국 합계)을 씁니다.

연대: 두 자리 `00·10·20` 은 2000·2010·2020년대, `30~90` 은 1930~1990년대. 초(반) 0~3 · 중(반) 4~6 · 후반·말 7~9 · 전반 0~4 (`extract.DECADE_PART`). 끝은 작년까지, `N0년대생` 은 출생연도.

`clarify_mode: soft`(기본)는 필수 슬롯이 없어도 멈추지 않고 가정(시점=최신, 지역=전국)으로 진행하며 되묻기 후보는 `clarifications` 에 남깁니다. `strict` 면 `needs_clarification` 으로 멈춥니다.

</details>

<details>
<summary><b>② 표 검색 상세</b></summary>

채널마다 상위 200개까지 순위를 매겨 가중 RRF(k=20)로 합친 뒤, 표 구조 계수를 곱합니다.

```
채널 (질문 원문의 가중치)  dense 1.6 · value 1.6 · title 1.4 · lex 1.0 · ngram 0.8
  dense  bge-m3 임베딩           value  질문 속 표현이 어느 표의 항목 · 분류 값인가
  title  표 이름이 질문에 있는가   lex    Kiwi BM25 (표 설명문)      ngram  글자 2·3-gram BM25
  재작성 문장은 더 낮은 가중치로 함께 넣음 (lex 0.7 · value 0.5 · ngram 0.3)
구조 계수 (곱)   시점(실제 수록 연도) · 주기 · 시군구 이름 · 지역 수준 · 시도 · 연령 · 성별 분류 · 조사 이름 · 이동 방향
형제 표 해소     같은 통계의 (계)/(남)/(여) · 전국/시도/시군구판 · 연도판 중 질문에 맞는 표를 앞으로
기간 이어붙이기  같은 통계의 연도판 묶음(+ configs/period_links.csv)으로 요청 연도를 채울 계획을 붙임 (순위는 그대로)
분모 단위        '인구' · '가구' 뿐인 하위 질의는 본 질의 1위 표와 같은 조사의 단순한 표를 찾음
LLM 재정렬       상위 12개 + 형제 · 같은 개념 표를 구조 요약과 OKF 정의로 읽고 다시 정렬 (기본 켬, 검색 단위마다 1회, 분모 단위 제외)
```

재정렬이 실패하면 원래 순서를 그대로 씁니다. 조건은 걸러 내지 않고 계수로만 반영합니다 (메타나 질문 해석이 틀려도 정답 표가 사라지지 않게). 지표 슬롯은 순위에 쓰지 않고 `unmet` 표시용으로만 붙입니다.

</details>

<details>
<summary><b>③ View · 충돌 판정 상세</b></summary>

- 검색 단위(본 질의 또는 서브쿼리)마다 상위 `n_views` 개 표를 슬롯대로 잘라 **Record**(View 카드)를 만듭니다. 표에 없는 조건은 억지로 맞추지 않고 `notes` 에 남깁니다.
- 같은 단위의 View 들을 교차점(시점·지역·성별·연령·지표·단위)으로 펼쳐 비교합니다. 단위가 배수만 다르면(명·천명) 맞춰서 비교합니다.
  - 값이 같으면 `ok`, 다르면 `ambiguous` → 선택지(표 설명·주석·산출 기준·값 미리보기) + 서명된 **선택 토큰**
  - `auto_select` 면 검색 순위가 가장 높은 선택지로 바로 진행, 아니면 `needs_selection` 으로 멈춤
- 선택 토큰은 서버 세션 없이 동작합니다 (토큰 안에 좌표가 있어 다른 서버·CLI 에서도 같은 View 를 다시 만듦).
- 지표를 나누는 분류(`기본항목별: 출생아수(명)·사망자수(명)…`, 합계 없음)에 요청 지표가 없으면 첫 코드로 바꿔치기하지 않습니다.
  그 View 는 `metadata.indicator_missing` 이 붙고 답변으로 넘기지 않으며, 단위의 View 가 모두 그렇다면
  "요청한 지표를 담은 통계표를 찾지 못함" 으로 답합니다 (다른 지표 값으로 답하지 않음).
- `view_stitch: true` 면 검색 결과의 `stitch` 로 같은 통계의 다른 연도 표를 "그 표가 맡은 연도" 로 잘라 View 를 더 만들고,
  부모 Record 바로 뒤에 넘깁니다 (비교·선택 대상이 아님. 끝내 없는 연도는 notes). 같은 묶음의 2순위 표는 경쟁 표로 보지 않습니다.
- `view_first_only_when_same: true` 면 View 2개의 겹치는 교차점 값이 모두 같고 2순위에만 있는 교차점이 없을 때 1순위만 넘깁니다.
- 지표가 표 이름에만 있다고(partial) 판정되면 핵심어('혼인건수' → '혼인')로 항목·분류 값을 다시 찾습니다 (`conflict_indicator_core`).
- 요청 기간이 표 수록 기간과 하나도 겹치지 않으면 notes 와 검색 `unmet` 에 "요청 기간(1980~1999) 이 표 수록 기간(2000~2025) 밖" 을 남기고
  `metadata.period_outside` 를 붙입니다. 값은 가장 가까운 끝 해 하나만 참고로 넣습니다.
- 위 규칙은 View 단계의 것입니다. `modules` 방식의 계산 단계는 `TRUST_VIEW_INDICATOR`(`backend/agent/switches.py`, 기본 켬) 때문에 지표가 딱 맞지 않아도 받은 View 의 값으로 계산할 수 있고, 이때 주의사항에 차이를 남깁니다.
- `backend/rag/judge` 는 View 가 질문 조건을 실제로 담았는지 규칙으로 판정합니다 (`pass/partial/fail` + 사유 코드). `/chat` 응답을 그대로 `POST /api/v1/rag/judge/from-chat` 에 넣으면 됩니다.

</details>

<details>
<summary><b>④ 답변 상세 — 두 가지 방식</b></summary>

| `answer_mode` | 흐름 | 기본으로 쓰는 곳 |
|---|---|---|
| `default` | View 묶음 → LLM 이 답변 작성 (보통 1회, 형식이 어긋나면 1회 더). 자료에 없는 숫자는 `unverified_numbers` 로 표시 (한두 자리 수는 검사하지 않음) | `POST /api/v1/chat` |
| `modules` | 차트 계획 → 계산 → 차트 그림 → 답변 문장 · 근거 표 | 이어서 묻기 API (`/chat` 에서는 `"answer_mode": "modules"`) |

`modules` 의 단계 (설명은 각 폴더의 README · 명세)

| 모듈 | 하는 일 | LLM 호출 (재시도 제외) |
|---|---|---|
| View 고르기 `view_pick.py` | 하위 질문에 View 가 여럿이면 가장 맞는 것을 1순위로 | 0~1회 |
| 2 `chart_decision` | 하위 질문마다 차트 유형 · 지표 · 쓸 View | 규칙으로 못 정한 하위 질문마다 1회 |
| 3 `chart_calculate` | 계산 계획 → 계산(증감률 · 비중 · 순위 …) → 차트 내용 구성 · 검증 | 0~1회 |
| 결과 판정 `answer_compose/review.py` | 계산 결과가 질문의 답인지, 참고인지, 무관한지 | 0~1회 |
| 5 `draw_chart` | 차트 그림 (plotly JSON) | 없음 |
| 6 `answer_compose` | 계산 결과를 자리표시자로 채운 답변 문장 · 근거 표 · 주의사항 | 0~2회 |

`backend/agent/qa` 가 모듈 사이에서 값의 형식을 검사하고, 문제가 있으면 해당 모듈을 다시 실행합니다 (그만큼 LLM 호출도 늘어남). 모델 · 판정 스위치는 `backend/agent/switches.py` 에 있습니다.

역할 단위(분모 · 조건, `query_analyzer/roles.py`)는 따로 답할 질문이 아니라서 모듈 2 · 3 의 질문에서 빼고, 그 View 를 모든 세트에 붙입니다. 모듈 3 은 세트 밖 View 를 분모로 쓰면 비중 계산을 보류하기 때문입니다.

</details>

<details>
<summary><b>이어서 묻기(멀티턴) 상세</b></summary>

메시지마다 먼저 규칙으로, 정하지 못하면 LLM 으로 무엇을 할지 판별합니다 (판별과 질문 문장 완성에 LLM 최대 2회). `REFILTER` · `RECHART` 는 앞에서 고른 표를 다시 쓰고, 그 표로 조건을 맞출 수 없으면 새로 검색합니다.

| 동작 | 예 |
|---|---|
| `NEW` | 다른 주제를 새로 물음 |
| `REFILTER` | "그럼 부산은?" — 조건만 바꿈 |
| `RECHART` | "막대그래프로 바꿔 줘" — 차트만 바꿈 |
| `COMPUTE` · `REPHRASE` | 직전 답변의 값으로 계산 · 한 문장으로 다시 말하기 |
| `CLARIFY` | 무엇을 바꾸려는지 분명하지 않아 되물음 |

| 대화 상태를 두는 곳 | 설정 | 되는 것 |
|---|---|---|
| Redis | `REDIS_URL` | 채팅방 목록 · 다시 열기 · 새로고침 복구 (기본 24시간 보관) |
| 서명된 context | `CONVERSATION_CONTEXT_SIGNING_KEY` | 대화 이어가기만. 다음 요청에 직전 응답의 `conversation.context` · `rev`(`expected_rev` 로)를 같은 `X-Session-Id` · `conversation_id` 와 함께 보냄 |
| 없음 | — | 질문을 하나씩 따로 처리 |

</details>

---

## 3. API

서버를 켜면 http://localhost:8000/docs 에서 전체 API 를 볼 수 있습니다. 대부분은 아래 두 개면 충분합니다.

| 엔드포인트 | 내용 |
|---|---|
| **`POST /api/v1/chat`** | 질문 하나 → 답변. 예: `{"question": "작년 대구의 남자 20대 인구 수"}` |
| **`POST /api/v1/conversation/chat`** | 이어서 묻기. `X-Session-Id` 헤더(16자 이상) 필요, `backend.app_conversation:app` 에서만 |

### `/chat` 응답 상태와 후속 요청

| `status` | 뜻 | 다음 요청 |
|---|---|---|
| `ok` | `result` 에 답변·차트·출처 | — |
| `needs_clarification` | 필수 조건(시점·지역·대상) 없음 (`clarify_mode: strict` 일 때) | `{question, previous: 이 응답, selections: {"지역": ["대전광역시"]}}` — 질의 분석 LLM 을 다시 부르지 않음 |
| `needs_selection` | 같은 조건(시점·지역·성별 등)의 값이 표마다 다름 (`auto_select: false` 일 때) | `{question, previous: 이 응답, view_selections: [{selection_token, option_id}]}` — 분석·검색을 다시 하지 않음 |
| `out_of_scope` | 통계 수치를 묻지 않는 질문 | 검색 없이 안내 답변 |

<details>
<summary><b>요청 · 응답 예시</b></summary>

```jsonc
// 요청
{"question": "최근 5년간 대전의 인구 변화 추이", "today": "2026-11-02", "auto_select": true,
 "overrides": {"clarify_mode": "strict"}}        // configs/pipeline.yaml 값을 요청마다 바꿀 수 있음
// 응답
{"status": "ok", "analysis": {…QueryAnalysis}, "views": {…ViewSet: units[].conflict, records, pending},
 "records": [Record…], "result": {"answer", "chart", "sources", "unverified_numbers", …},
 "notes": [...], "timings": {"analyze": 0.9, "views": 2.1, "answer": 1.4, "total": 4.4}}
```

</details>

<details>
<summary><b>단계별 엔드포인트</b></summary>

| 단계 | 엔드포인트 | 내용 |
|---|---|---|
| system | `GET /health` · `GET /api/v1/system/{paths,pipelines,db}` | 상태 · 경로 · 플러그인 · DB 연결 |
| ⓪ 준비 | `POST /api/v1/ingest/prepare` (+ `/status`) | 메타 프로필 → 표 색인 → CSV 값 사전 (백그라운드) |
| | `GET /api/v1/ingest/meta/profiles[/{tbl_id}]` · `POST /api/v1/ingest/normalize/{tbl_id}` · `GET …/normalize/{tbl_id}/profile` · `GET …/dict/{name}` | 메타 프로필 · 정규화 · 표기 사전 |
| | `POST /api/v1/csv-index/build` · `GET …/summary` · `…/values` · `…/find` · `…/tables/{tbl_id}` | CSV 값 사전 |
| ① 분석 | `POST /api/v1/rag/analyze` · `POST /api/v1/rag/clarify` | 질문 → QueryAnalysis · 되묻기 응답 |
| | `POST /api/v1/rag/lexicon/lookup` · `…/learn` · `GET …/pending` · `POST /api/v1/rag/decompose` · `GET /api/v1/rag/settings` · `GET /api/v1/rag/hcx-check` | 동의어 · 서브쿼리 · 설정 · 대화 모델 확인 |
| ② 검색·View | `POST /api/v1/rag/search` | 자연어(+슬롯) → 표 후보 |
| | `POST /api/v1/rag/views` · `…/views/select` · `…/views/points` | 단위별 View + 충돌 판정 · 선택 반영 · Point 비교만 |
| ②-1 판단 | `POST /api/v1/rag/judge` · `…/judge/from-chat` · `GET …/judge/config` | View ↔ 질문 조건 |
| ③ 답변 | `POST /api/v1/agent/answer` | 질문 + Record 목록 → 답변 |
| ③-1 차트 | `POST /api/v1/chart/decide` · `…/chart/calc` (+ `/trace`) · `GET …/chart/specs` | 모듈 2 차트 계획 · 모듈 3 계산 · 차트 15종 |
| ③-2 답변·표 | `POST /api/v1/answer/compose` (+ `/trace`) | 모듈 6 답변 문장 · 근거 표 |
| | `POST /api/v1/agent/modules` | `/rag/views` 응답을 `views` 에 넣으면 모듈 2→3→5→6 한 번에 |
| 대화 | `GET /api/v1/conversation/rooms[/{conversation_id}]` · `…/rooms/{conversation_id}/chats/{chat_id}` · `…/progress/{chat_id}` | 채팅방 목록 · 다시 열기 · 결과 복구 · 진행 단계 (`rooms` 는 Redis 필요) |
| 이력 | `GET·DELETE /api/v1/sessions/{chat_id}` · `GET /api/v1/history[/{turn_id}]` | 질문 상태(Redis) · 대화 이력(PostgreSQL, `CHAT_HISTORY=on`) |
| ④ | `POST /api/v1/data/source` | Record / source 좌표 → 원본 값 재조회 (Record 를 주면 차트도) |

단계별로 이어 붙이기: `/rag/analyze` 응답 → `/rag/views` 의 `analysis` → 응답 `records` → `/agent/answer` 의 `records`.

모듈 단계별: `/rag/views` 응답을 `/chart/decide` 의 `view_input` 에, 그 `view_bundle` 을 `query_bundle` 에 넣습니다 → 응답 `charts` · `records` → `/chart/calc` → 응답 `calc_results` · `displays` · `chart_plan.answer_steps` → `/answer/compose`. 뒤의 두 요청에도 `query_bundle` 과 `records` 를 함께 넣습니다.

</details>

---

## 4. 설정과 데이터 경로

| 파일 | 내용 |
|---|---|
| `.env` | API 키, 데이터 경로, DB 주소 (`.env.example` 참고) |
| `configs/llm.yaml` | 대화 모델 (이름이 `gpt` 로 시작하면 OpenAI, 아니면 HCX) |
| `configs/search.yaml` | 검색 가중치 · 구조 계수 · LLM 재정렬 (비워 두면 `search/engine.py` 의 기본값) |
| `configs/pipeline.yaml` | 필수 조건 · 기준 해 · 되묻기 방식 · 질문 나누기 · View 수 · 충돌 허용 오차 |
| `configs/colloquial.yaml` | 일상어 → 더할 통계어 ('수도권으로 몰리는' → 순이동) |
| `configs/period_links.csv` | 이름이 바뀐 통계표의 연도판 연결 |
| `backend/rag/query_analyzer/dictionary/` | `rule_dict.json` · `term_dict.json` (`build_dicts.py` 가 원본 사전에서 만듦) |

<details>
<summary><b>설정을 바꾸는 다른 방법 · DB 환경변수</b></summary>

- 다른 설정 파일: `PIPELINE_CONFIG=<경로>`, `SEARCH_CONFIG=<경로>`. 한 값만: `PIPELINE_CLARIFY_MODE`, `PIPELINE_BASE_YEAR_MODE`.
- API 요청의 `overrides` 로 `pipeline.yaml` 값 일부만 바꿀 수 있고, 바꾼 값은 `trace` 의 params 에 남습니다.
- 서버를 여러 대 띄우면 `VIEW_SELECTION_SECRET` 을 같은 값으로 넣어야 표 선택 토큰이 서로 통합니다.

| 변수 | 켜지는 것 (비우면 로컬 파일) |
|---|---|
| `STAT_BACKEND=postgres` + `DATABASE_URL` | 통계값을 PostgreSQL 에서 조회 |
| `VECTOR_STORE=pgvector` + `VECTOR_DB_URL` | 임베딩을 pgvector 에 저장 |
| `REDIS_URL` | 세션 · 채팅방 |
| `CHAT_HISTORY=on` + `DATABASE_URL` | 대화 이력 저장 (`ADMIN_TOKEN` 을 두면 조회에 `X-Admin-Token` 필요) |

</details>

<details>
<summary><b>데이터 경로</b></summary>

모든 경로는 `backend/core/config.py` 한 곳에서 정합니다. 환경변수 → 실제로 있는 후보 → 기본 위치 순입니다.

| 변수 | 내용 | 기본 위치 |
|---|---|---|
| `STORAGE_DIR` | 아래 기본 위치의 뿌리 | `storage/` |
| `KOSIS_DATA_DIR` | 수집 원본 (catalog.csv, meta/, raw/) | `storage/kosis_data` → 없으면 `./kosis_data`, `../kosis_data` |
| `VIEW_OUT_DIR` | 정규화 parquet · 프로필 · 메타 프로필 · View csv · 표기 사전 | `storage/parquet` |
| `TABLE_INDEX_DIR` | 표 설명문 BM25 색인 | `storage/indices/table_index` |
| `CSV_INDEX_DIR` | CSV 값 사전 (+ 학습 사전 · 개념 카탈로그) | `storage/csv_index` |
| `EMBED_CACHE` | HCX 임베딩 캐시 (sqlite) | `storage/indices/embed_cache.sqlite` |
| `RUNS_DIR` | 단계별 실행 기록 · 검색 비교 · 일괄 실행 결과 | `storage/runs` |
| `ANSWERS_DIR` | `/chat` `save: true` 결과 | `storage/answers` |
| `OKF_DIR` · `OKF_BUILD_DIR` | OKF 카탈로그 · 빌드 결과 | `storage/okf` · `storage/okf_build` |
| `EVAL_RUNS_DIR` | 답변 생성 평가 결과 | `storage/runs/eval_generator` |
| `PRIVATE_DIR` | 개인 파이프라인 플러그인 | `./private`, `../private`, `../<저장소>_private` |

`storage/` 에서 git 에 올라가는 것은 `storage/okf` 와 폴더 뼈대뿐입니다.

</details>

<details>
<summary><b>사용자 정의 파이프라인 (선택)</b></summary>

`private/pipelines/<이름>.py` (git 제외)에 `run_chat(question, today=None, top_k=None, n_views=None, **kw) -> dict` 를 두면 자동 등록됩니다. 반환 dict 는 `ChatResponse` 와 같은 키를 권장합니다 (응답 모양은 검사하지 않고 그대로 돌려줌). `DESCRIPTION = "…"` 은 선택.

- 확인: `GET /api/v1/system/pipelines` · 호출: `POST /api/v1/chat {"question": …, "pipeline": "<이름>"}`
- 폴더 위치: 환경변수 `PRIVATE_DIR` → `<저장소>/private` → `<저장소 상위>/private` → `<저장소 상위>/<저장소이름>_private`

</details>

---

## 5. 폴더 구조

```text
t4core-stat-agent/
├── backend/
│   ├── main.py · app_conversation.py   FastAPI 앱 · 이어서 묻기를 더한 앱
│   ├── api/ · schemas/                 엔드포인트 · 요청과 응답 형식
│   ├── core/                           경로 · 설정 · LLM 과 임베딩 호출
│   ├── rag/
│   │   ├── ingestion/ · csv_index/     KOSIS 수집 · 정규화 · 표 색인 · CSV 값 사전
│   │   ├── query_analyzer/             ① 질의 분석
│   │   ├── search/ · rerank/ · okf/    ② 표 검색 · 재정렬 · 통계 용어 카탈로그
│   │   └── view/ · judge/              ③ View · 충돌 판정 · 조건 판정
│   ├── agent/
│   │   ├── pipeline.py · answer.py     한 번에 실행 · 기본 답변
│   │   ├── chart_decision/ · chart_calculate/ · draw_chart/ · answer_compose/   차트 계획 · 계산 · 그림 · 답변
│   │   ├── qa/                         모듈 사이 값 검사
│   │   └── conversation/               이어서 묻기
│   ├── data_engine/                    원본 값 재조회
│   └── db/                             PostgreSQL · pgvector · Redis
├── frontend/
│   ├── web/                            React 사용자 화면 · 관리자 콘솔
│   └── streamlit_app/                  Streamlit 확인용 화면
├── configs/                            설정 파일 (4절)
├── eval/generator/                     차트 · 답변 생성 평가
├── synthetic_gold_pipeline/            합성 평가셋 생성기
├── deploy/                             AWS 배포용 Compose · 스크립트
├── docs/                               설계 문서
├── tests/
└── storage/                            로컬 데이터 (storage/okf 만 git 에 포함)
```

---

## 6. 명령줄 도구

모두 저장소 루트에서 실행합니다.

```bash
# 질문
python -m backend.agent "작년 대전 인구 수" [--select ask|first] [--json out.json]   # 되묻기·선택을 터미널에서
python -m backend.rag.search "2023년 서울 40대 남성 이혼 건수" [--llm] [--no-analyze]  # 검색 순위·채널·계수가 깎인 이유
python -m backend.agent.batch --queries q.csv [--no-answer] [--workers 3]             # 질문 파일 일괄 실행 → results.json
```

`backend.rag.search` 는 `--llm` 을 줄 때만 재정렬합니다. 서버의 검색 결과와 비교하려면 `--llm` 을 붙이세요.

<details>
<summary><b>수집 · 준비 · 용어 사전 · DB 명령</b></summary>

```bash
# 수집 (데이터를 새로 받거나 갱신할 때만)
python -m backend.rag.ingestion.collector catalog     # 목록 트리 → catalog.csv (전수/표본 판별)
python -m backend.rag.ingestion.collector schema      # 메타 → meta/*.json, table_schema.csv
python -m backend.rag.ingestion.collector download    # 수치 → raw/ (오래 걸림, 중단 후 이어받기)
python -m backend.rag.ingestion.collector status      # 조사별 진행 현황
#   옵션: --surveys 인구총조사 … · --root 인구 주거:주택총조사 [--append] · --max-tables 20 · --recent 5 · --max-cells N

# 준비
python -m backend.rag.ingestion.prepare [--workers 4] [--force]          # ①②③ 한 번에
python -m backend.rag.ingestion.normalize --tables DT_1B040A3 [--force]   # 큰 표를 시연 전에 미리 정규화
python -m backend.rag.csv_index find 출생아 수                            # 값 사전 조회 (summary · values 지역 · table <tbl_id>)

# 통계 용어 카탈로그 (OKF)
python -m backend.rag.okf build                                 # 어휘 사전 · 별칭 만들기
python -m backend.rag.okf lint                                  # 형식 검사

# DB (AWS 배포용)
python -m backend.db --help                                     # 스키마 · 적재 · 검증 · 벡터 · 묶음

# 사전
python backend/rag/query_analyzer/dictionary/build_dicts.py    # 원본 사전 → rule_dict.json · term_dict.json
```

</details>

---

## 7. 평가

| 대상 | 도구 | 무엇을 보나 |
|---|---|---|
| 표 검색 | `backend/rag/search/tuning` | 정답 표가 몇 번째에 나오는가 (Hit@k · MRR), 설정 비교와 가중치 조정 |
| 질문부터 답변까지 | `synthetic_gold_pipeline` | 정답을 먼저 계산해 만든 질문으로 표 · View · 답변 숫자를 채점 |
| 차트 · 답변 생성 | `eval/generator` | 차트 계획 · 계산 · 그림 · 답변 문장의 출력 품질 ([설명](eval/generator/README.md)) |

LLM 재정렬을 기본으로 켠 근거입니다. 자체 평가셋 132문항에서 정답 표가 1위인 비율이 0.530 → 0.720 으로 올랐습니다 (같은 값을 주는 다른 표도 정답으로 보면 0.591 → 0.818, 출처: `configs/search.yaml` 의 주석). 평가셋은 합성 질문이라 실제 사용자 질문에서의 성능과는 다를 수 있습니다.

<details>
<summary><b>검색 평가 · 튜닝 명령</b></summary>

dense 채널 (`--dense`, `configs/search.yaml` 의 `dense`)

| 이름 | 모델 | 질문 앞 말 | 어디서 |
|---|---|---|---|
| `hcx` (기본) | HCX bge-m3 | 없음 | HCX API |
| `arctic-ko` | dragonkue/snowflake-arctic-embed-l-v2.0-ko | `query: ` | 내 PC (`search/embedders.py`) |
| `bge-m3-ko` | dragonkue/BGE-m3-ko | 없음 | 내 PC |
| `kure` | nlpai-lab/KURE-v1 | 없음 | 내 PC (warm 기본 목록에는 없음 — 이름을 주면) |
| `ens-ko` | arctic-ko + bge-m3-ko | 각 모델대로 | 내 PC — 정규화 벡터를 이어 붙여 √2 로 나눔 = 두 코사인의 평균 |
| `hash` · `none` | 오프라인 확인용 · 어휘 채널만 | | |

로컬 모델은 각 모델 카드의 사용법대로 씁니다 (arctic-ko 는 질문에만 `query: `, 문서는 그대로 · 정규화 코사인). 질문은 원 질문 문장(하위 단위는 그 단위 문장), 표는 표 설명문(1500자 이하)이라 `EMBED_MAX_LEN`(기본 2048 토큰)에서 잘리지 않습니다. 장치·정밀도는 `EMBED_DEVICE`·`EMBED_DTYPE`(GPU 면 `bfloat16`). 문서 임베딩은 임베딩 캐시 폴더의 `st_docs/` 에 저장되어 앙상블이 단일 모델 결과를 다시 씁니다.

```bash
# 비교: dense 종류 · LLM 재정렬을 같은 질의 분석으로 나란히 (analysis_cache.jsonl 로 질의 분석 LLM 은 한 번만)
python -m backend.rag.search.tuning.compare --golden tests/retrieval_golden.jsonl --dense hcx none --llm
python -m backend.rag.search.tuning.compare --golden <합성 셋.jsonl> --alt <alt_positives.jsonl> --split heldout
#   → storage/runs/search_compare/<시각>_compare/ (report.md · summary.json · per_query.csv)
#   지표: Hit@1·3·5·10 · Groups@5·10(모든 근거 그룹) · MRR · pool@50 · 형제 표 혼동 · 실패 원인
#   dense 를 여러 개 주면 첫 dense 기준으로 질문별 득실 · 부호 검정 p ('dense 비교')

# 임베딩 모델 비교: HCX bge-m3 · 로컬 모델 2개 · 두 로컬 모델 앙상블 (첫 dense 가 기준 → report.md 'dense 비교')
pip install -r requirements-embed.txt                                   # sentence-transformers · torch (GPU 면 CUDA 판 torch 먼저)
python -m backend.rag.search.embedders info                             # 모델 · 장치 · 표 설명문 길이
python -m backend.rag.search.embedders warm arctic-ko bge-m3-ko         # 표 설명문 임베딩을 미리 (처음 한 번만 오래 걸림)
python -m backend.rag.search.tuning.compare --golden <셋> --dense hcx arctic-ko bge-m3-ko ens-ko --out runs/<폴더>
#   모델마다 가장 좋은 상태로 비교: dense 채널 가중치·rrf_k 를 모델별로 맞춘 뒤 (dev 문항) held-out 으로 비교
python -m backend.rag.search.tuning.tune --golden <셋> --dense arctic-ko --cache runs/<폴더>/analysis_cache.jsonl   # → configs/search.tuned.arctic-ko.yaml
python -m backend.rag.search.tuning.compare --golden <셋> --dense hcx arctic-ko bge-m3-ko ens-ko --tuned --split heldout --cache runs/<폴더>/analysis_cache.jsonl --out runs/<새 폴더>
#   (--tuned: dense 마다 search.tuned.<dense>.yaml 을 읽음. 이름 뒤 * = 그 모델에 맞춘 가중치)

# 가중치 맞추기 (dev 로 맞추고 held-out 점수를 같이 봄 → configs/search.tuned.yaml, 확인 후 search.yaml 로)
python -m backend.rag.search.tuning.tune --golden tests/retrieval_golden.jsonl --split dev --cache <compare 폴더>/analysis_cache.jsonl

# 대체 정답 (같은 좌표 값이 정답 값과 같은 다른 표) → compare --alt
python -m backend.rag.search.tuning.alt_gold --golden <합성 셋.jsonl>

# 일상어 사전 후보 캐내기 (dev 레코드 O·P 쌍) → 사람이 골라 configs/colloquial.yaml 로
python -m backend.rag.search.tuning.colloq_mine mine --golden <합성 셋.jsonl> --out colloquial.candidates.yaml
python -m backend.rag.search.tuning.colloq_mine eval --golden <합성 셋.jsonl> --extra colloquial.candidates.yaml

# 개념 카탈로그 (같은 값을 주는 표 묶음) → <CSV 값 사전>/concepts.json
python -m backend.rag.search.concepts build --alt <alt_positives.jsonl> --golden <합성 셋.jsonl>

# 여러 표 질문 상한: 근거 그룹 설명을 하위 단위로 넣었을 때 Groups@5·10 (분석은 compare 캐시 재사용, HCX 없음)
python -m backend.rag.search.tuning.oracle_groups --golden <합성 셋.jsonl> --cache <compare 폴더>/analysis_cache.jsonl --multi-only

# 남은 실패 점검표: Hit@1 을 놓친 문항 → 판정(A 진짜 실패 · B 1위도 답 · C 라벨 이상 · D 질문이 표를 못 정함) → 판정 반영 지표
python -m backend.rag.search.tuning.audit make  --per-query <compare 폴더>/per_query.csv --golden <합성 셋.jsonl> --out audit.csv
python -m backend.rag.search.tuning.audit score --per-query <compare 폴더>/per_query.csv --audit audit.csv
```

- LLM 재정렬(`--llm`): 형제·같은 개념 표는 상위 12개 뒤에 붙여 함께 보여 주고, 하위 검색 단위는 그 단위 문장을 기준으로 줄 세웁니다.
  분모 단위는 규칙이 고른 순서를 그대로 둡니다 (`configs/search.yaml` 의 `llm_rerank.skip_roles`).

- 합성 셋은 레코드 해시로 dev / heldout 을 나눕니다 (`tuning/splits.py`). 사전·카탈로그를 캐낸 문항과 평가 문항을 가르기 위함입니다.
- `tests/retrieval_golden.jsonl` 은 손으로 만든 89문항 검색 골든셋입니다 (split: dev / test).
- 골든셋 정답 표시 검토는 `tuning/gold_audit.py`([docs/GOLDEN_SET_AUDIT.md](docs/GOLDEN_SET_AUDIT.md)), 상위 표가 정답 값을 주는지는 `tuning/value_eval.py` 로 봅니다.

</details>

<details>
<summary><b>합성 평가셋 생성기 (synthetic_gold_pipeline)</b></summary>

KOSIS 원본에서 **정답을 먼저 계산**하고, 그 정답이 나오는 질문을 거꾸로 만드는 평가셋 생성기입니다. `backend` 와 독립적으로 동작하고(`backend.core.llm` 만 선택적으로 재사용), 산출물은 기본으로 `synthetic_gold_pipeline/outputs/`(쉬운 셋은 `outputs_easy/`) 아래에 씁니다. 위치는 `--output-root` 로 바꿉니다.

- LLM 은 연산 계획(JSON)·질문 문장·의미 검수만 맡습니다. 수치는 RAW 행 → DuckDB 조회 → Decimal 계산이며 원본 파일·행 번호·SQL·계산식으로 재현됩니다.
- 유형: 단순 조회(쉬운 셋 전용) · 두 시점 비교(증감률·차이·%p) · 두 표 비율(구성비·천 명당) · 조건부 집계(필터 합·개수·평균·TOP-K …) · 답변 불가(문맥·코퍼스·모호·범위 밖·미래)
- 주요 규칙: 결측 기호를 0 으로 바꾸지 않음 · 같은 단위 계열만 변환·합산 · 주기·실측/추계·모집단 혼합 금지 · 총계·소계는 벡터 집계에서 제외 · Join 행 증폭·코드 체계 불일치 폐기 · 동점 순위 폐기 · 질문에 정답 값 노출 금지 · View 하나씩 빼 보는 Ablation 으로 모든 View 가 필요한지 확인

```bash
pip install -r synthetic_gold_pipeline/requirements.txt

# Demo (API 키 불필요, 가상 KOSIS 데이터 + Mock LLM)
python -m synthetic_gold_pipeline.main_pipeline --config synthetic_gold_pipeline/configs/pipeline.yaml --mode demo --target-count 10
# Real (실제 데이터 + HCX)
python -m synthetic_gold_pipeline.main_pipeline --config synthetic_gold_pipeline/configs/pipeline.yaml --mode real \
    --data-root storage/kosis_data --target-count 100 [--resume] [--llm-provider mock|hcx|hcx_repo|openai_compat]
# 쉬운 셋 (단순 조회·두 시점 비교 위주, 2015년 이후, 분류 조건 1개 이하 → outputs_easy/)
python -m synthetic_gold_pipeline.main_pipeline --config synthetic_gold_pipeline/configs/pipeline_easy.yaml --mode real --target-count 60
```

| 산출물 (`outputs/`) | 내용 |
|---|---|
| `datasets/synthetic_gold_dataset.jsonl` | 전체 레코드 (정답·원본 좌표·SQL·계산식·검증 결과·모듈별 평가 기준) |
| `datasets/synthetic_gold_queries.csv` | `id,survey,test_type,target_module,question` — 공식(-O)·일상어(-P) 질문 |
| `datasets/synthetic_gold_answers_references.csv` | 평가자 전용 정답·참고 (RAG 입력 금지) |
| `reports/generation_report.json`, `run_manifest.json` | 단계별 성공률·분포·실패 사유 · seed·설정 해시·데이터 스냅샷 |

**RAG 채점** — 통합 파이프라인으로 질문 파일을 일괄 실행한 뒤 채점합니다.

```bash
python -m backend.agent.batch --queries synthetic_gold_pipeline/outputs/datasets/synthetic_gold_queries.csv   # --no-answer: 답변 LLM 생략
python -m synthetic_gold_pipeline.score_rag_results --rag-results storage/runs/batch/synthetic_gold_queries
#   → outputs/reports/rag_eval/<실행 이름>/ (per_question.csv · summary.json · original_vs_paraphrased.csv)
```

쉬운 셋을 채점할 때는 `--dataset synthetic_gold_pipeline/outputs_easy/datasets/synthetic_gold_dataset.jsonl` 을 함께 줍니다.

| 지표 | 의미 |
|---|---|
| `Table_Any/All_Hit@K`, `Table_Coverage@K`, `Table_MRR` | 필수 근거 그룹마다 허용 표가 어느 검색 단위 top-K 에 있는가 (All = 모든 그룹) |
| `View_All_Hit`, `Final_Context_All_Hit` | 만든 View · 답변에 넣은 View 의 source 좌표가 필수 원본 좌표를 모두 포함하는가 |
| `query_ok` | 질의 분석이 시점·지역을 맞게 뽑았는가 |
| `ans_Numeric/Unit/Intermediate_Fact_Accuracy`, `Abstention_Accuracy` | 답변 수치 채점 (`--no-answer` 없이 실행했을 때) |
| `first_failure`, `root_cause` | 단계별 최초 실패 · `ORIGINAL_ONLY` = 일상어만 실패 (질의 변환 의심) |

- 메타데이터 인덱스는 표 단위로 캐시되어 중단 후 이어서 진행합니다 (`--rebuild-index` 로 전부 다시).
- 실제 HCX 구조화 출력·실데이터 규모 성능·실제 LLM 질문 품질은 이 저장소의 테스트(가상 데이터 + Mock LLM)로는 검증되지 않았습니다. Demo 레코드는 모두 `NEEDS_HUMAN_REVIEW` 입니다.

</details>

---

## 8. 테스트

```bash
pytest -q                                    # backend (HCX·네트워크 없음)
pytest -q synthetic_gold_pipeline/tests      # 골든셋 생성기
```

LLM · KOSIS 를 부르지 않습니다. `tests/fake_kosis.py` 가 가짜 통계 데이터와 모델 응답을 만듭니다. PostgreSQL · pgvector · Redis 테스트는 접속 주소를 환경변수로 줄 때만 실행되고, CI 에서는 실제 DB 로 돌립니다.

<details>
<summary><b>무엇을 확인하나</b></summary>

| 위치 (`tests/`) | 확인하는 것 |
|---|---|
| `test_pipeline_e2e.py` | 준비 → 분석 → View → 답변 → `/chat` (범위 밖 · 되묻기 · 충돌 선택 · 서브쿼리) → 재조회 → 판단 → 일괄 실행 |
| `query_analyzer/`, `test_query_analysis.py`, `test_decompose_split.py` | 재작성 단계 · 값 연결 · 시점 규칙 · 되묻기 · 질문 나누기 |
| `test_search*.py`, `test_tuning.py`, `test_ce_rerank.py` | 검색 채널 · 구조 계수 · 형제 표 · 재정렬 · 평가 도구 |
| `test_views.py`, `test_view_filters.py`, `test_indicator_missing.py`, `judge/` | 충돌 판정 · 선택 토큰 · 조건대로 자르기 · 지표가 없는 표로 답하지 않기 |
| `test_agent_modules.py`, `chart/`, `chart_calculate/`, `draw_chart/`, `answer_compose/` | 차트 계획 · 계산 · 그림 · 답변 문장 |
| `conversation/` | 이어서 묻기 판별 · 채팅방 · 상태 저장 |
| `test_db_*.py` | PostgreSQL · pgvector · Redis |
| `eval_generator/` | 답변 생성 평가 도구 |

</details>

---

## 9. Docker · 배포

```bash
docker compose up --build                                                   # 운영: 127.0.0.1:8000, storage 를 마운트
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build   # 개발: 127.0.0.1:8001, backend·configs 코드 마운트 + --reload
```

이미지에는 `backend/`, `configs/` 만 들어갑니다. 데이터(`storage/`)는 실행할 때 마운트하고, 키는 `.env` 로 넘깁니다. 이 구성은 `backend.main:app` 을 띄우므로 이어서 묻기 API 는 없습니다 (AWS 구성은 `backend.app_conversation:app`).

**AWS (EC2 3대)** — 통계값은 PostgreSQL, 임베딩은 pgvector, 대화 상태는 Redis 에 둡니다. 구조는 [docs/AWS_DB.md](docs/AWS_DB.md), 순서는 [deploy/README.md](deploy/README.md).

**GitHub Actions** (`.github/workflows/ci.yml`) — `main` · `develop` push 와 PR 에서 백엔드 테스트, 웹 빌드, Docker 이미지 빌드를 확인합니다. EC2 자동 배포는 저장소가 `T4-Core/t4core-stat-agent` 일 때만 실행되므로 이 저장소에서는 동작하지 않습니다. 다시 쓰려면 `deploy` 작업의 저장소 조건과 Secrets 를 바꿔야 합니다.

---

## 10. 자주 나는 오류

| 증상 | 흔한 원인 | 조치 |
|---|---|---|
| HTTP **409** | 표 색인 · 메타 프로필 · CSV 값 사전 · 원본 없음 | 원본이 없으면 먼저 수집하거나 `KOSIS_DATA_DIR` 확인, 그다음 `python -m backend.rag.ingestion.prepare` |
| HTTP **503** | `.env` 에 쓰는 모델의 키 없음 (`OPENAI_API_KEY` 또는 `HCX_API_KEY`), 또는 Redis 연결 실패 | 오류 본문을 보고 `.env` 확인 후 서버 재시작 |
| HTTP **502** | 모델 호출 실패 (429 · 키 · 모델 이름) | `GET /api/v1/rag/hcx-check` — 이름과 달리 지금 설정된 **대화 모델**을 확인합니다 (임베딩은 확인하지 않음) |
| HTTP **404** (표 선택) | 선택 토큰 변조 · 만료 · 없는 `option_id` | 같은 응답에 있던 토큰 사용, 유효 시간은 `selection_ttl_hours` |
| `/conversation/*` 이 404 | `backend.main:app` 으로 실행함 | `uvicorn backend.app_conversation:app` |
| `/conversation/*` 이 401 | `X-Session-Id` 헤더가 없거나 16자보다 짧음 | 헤더 추가 |
| 첫 질문이 매우 느림 | 큰 표를 처음 정규화 + 전체 표 임베딩 | 미리 `python -m backend.rag.ingestion.normalize --tables …` 를 실행하고, 임베딩이 만들어지도록 시험 질문을 한 번 보냄 |
| `pip install` 에서 `cp949` 오류 | Windows 인코딩 | `$env:PYTHONUTF8=1` |

---

## 11. 남은 과제 · 데이터 출처

- [ ] 반기 · 분기 · 월을 지정해 자르는 View (지금은 연도 단위로 자름)
- [ ] 조건부 집계('… N명 이상인 지역') View
- [ ] 검증에 실패하면 다시 검색하는 흐름, Graph RAG
- [ ] 인구 외 주제(고용, 보건 등) 확장

통계 데이터: [국가통계포털(KOSIS)](https://kosis.kr) OpenAPI. 각 통계의 작성기관은 응답 `records` 의 `source.kosis_url` 에서 확인할 수 있으며, KOSIS 공유서비스 이용약관에 따라 답변에 항상 출처를 표기합니다.
