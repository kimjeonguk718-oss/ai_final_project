# ai_final_project
인지감성ai에이전트_기말고사_코드_202258027_김정욱

# 인지감성 멀티 AI에이전트를 활용한 고립·은둔 청년 상담 및 취업 지원 안내 시스템

사용자의 **감정과 위기 표현**을 먼저 추정하고, **문서 워커(RAG)** 와 **시스템 워커(MCP)** 가 확인한 사실만을 근거로 감정별 응대 지침에 따라 답변을 작성하는 LangGraph 기반 멀티 에이전트입니다. 감정은 말투와 안내 순서에만 반영하고, 규정·기관 정보는 바꾸지 않습니다.

- 데모 영상: https://youtu.be/3rAyHjohRpg
- 논문 보고서: 제출한 PDF 참고

## 구조

```
START → analyze ─┬─(위기 표현) → handoff → END
                 └─(그 외) → research → write → approve → END
```

| 노드 | 역할 |
|---|---|
| analyze | 감정(분노·슬픔·불안·만족·중립), 불확실 여부, 위기 이관 여부 판단 |
| handoff | 위기 표현 시 조사·작성을 건너뛰고 이관 상태만 기록 (**모사**) |
| research | 감독자가 문서 워커(RAG)·시스템 워커(MCP)에게 필요한 조사만 요청 |
| write | 조사 근거 + 감정별 응대 지침으로 답변 작성 |
| approve | 승인/거절 입력을 받는 승인 절차 (**모사**) |

- **문서 워커(RAG)**: 가상 운영 매뉴얼(5개 장, 17개 조항)을 조항 번호 기준으로 분할해 검색 (`search_regulation`)
- **시스템 워커(MCP)**: FastMCP 서버가 조회 도구 제공 (`get_job_centers`, `get_youth_status`)

## 파일 구성

| 파일 | 설명 |
|---|---|
| `project.py` | LangGraph 그래프 정의 및 실행 (`--case` 시나리오 선택) |
| `config.py` | 역할, 모델, 감정별 응대 지침, 위기 이관 기준, 시나리오 문장 |
| `mcp_server.py` | MCP 서버 (운영기관·청년 상태·공공통계 조회 도구) |
| `rag_tools.py` | 규정 문서 검색 도구 |
| `prepare_stats.py` | 실태조사 XLSX를 통계 JSON으로 집계 |
| `test_server.py` | MCP 도구 시험 (API 키 불필요) |
| `test_graph.py` | 그래프 흐름 시험 (API 키 불필요, 모의 응답) |
| `results/` | 실행 로그 (`*.jsonl`) |

## 실행 환경

- Windows / Python 3.12
- 생성 모델: `gemini-3.8-flash`, 임베딩: `gemini-embedding-001` (Google Gemini API)
- 주요 라이브러리 버전은 `requirements.txt` 및 논문 표 4 참고

## 설치 및 실행

```bash
pip install -r requirements.txt
```

프로젝트 폴더에 `.env` 파일을 만들고 본인의 Gemini API 키를 설정합니다. (`.env`는 저장소에 포함되어 있지 않습니다. `.env.example` 참고)

```bash
# 시나리오 실행
python project.py --case neutral   # 감정 표현 없음
python project.py --case angry     # 같은 질문 + 분노 표현
python project.py --case sad       # 같은 질문 + 슬픔 표현
python project.py --case handoff   # 위기 표현 → 이관
python project.py --case missing   # 없는 청년 ID
python project.py --case unknown   # 근거 없는 질문

# 모델 호출 없는 시험
python test_server.py
python test_graph.py
```

시스템 정보를 바꿨을 때 답변이 달라지는 것은 `mcp_server.py`의 `YOUTHS["youth_001"]["stage"]` 값을 바꾼 뒤 `neutral` 시나리오를 다시 실행해 확인할 수 있습니다.

## 데이터

| 데이터 | 사용 위치 |
|---|---|
| 청년일자리도약장려금 사업 운영기관 CSV (고용노동부, 공공데이터포털) | MCP `get_job_centers` |
| 청년(15~29세) 고용지표 (통계청 KOSIS, 2025) | MCP `get_youth_status(topic)` |
| 고립·은둔 청년 실태조사 집계 (보건복지부, 2023) | MCP `get_youth_status(topic)` |
| 청년 상담 상태 `youth_001` | MCP `get_youth_status` (**가상 데이터**) |
| 운영 규정 `youth_support_manual` PDF | RAG `search_regulation` (**가상 문서**) |

## 유의 사항

- **승인(approve)과 이관(handoff)은 모사 동작**입니다. 실제 발송, 접수, 상담 연결은 하지 않습니다.
- 청년 상담 상태와 규정 문서는 가상 데이터이며 개인정보를 포함하지 않습니다.
- 시스템 워커에는 조회 도구만 있고 신청·접수 도구는 없습니다. 서버가 정한 가상 로그인 청년(`youth_001`) 외의 ID는 조회할 수 없습니다.
- 감정 분석은 추정이므로 오분류 가능성이 있으며, 감정 분류 정확도는 별도로 평가하지 않았습니다.
- API 키와 `.env`는 저장소에 올리지 않았습니다.
