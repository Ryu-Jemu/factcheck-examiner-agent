# factcheck-examiner-agent

> 주장 추출·검사/변호 토론·인용 환각 검증 루프 기반 한국어 팩트체크 멀티에이전트

- **수행 시기 / 형태**: `2026.03 – 2026.06` · 클라우드AI프로그래밍 기말 개인 프로젝트 ([Render 데모](https://factchecker-nlvz.onrender.com/))
- **핵심 스택**: `LangGraph` · `ChromaDB` · `FastAPI`

![Examiner 입력 및 검증 화면](docs/images/examiner-input.jpg)

## 핵심 기능
- **멀티모달 주장 추출 및 양측 전속 리서처 RAG**: 텍스트·SNS 캡처 이미지에서 검증 주장을 추출하고 반박(`prosecution`)·지지(`defense`) 관점별 전용 증거 스니펫을 번들 코퍼스(증거 32건·조작 기법 4종)에서 분리 회수
- **3턴 적대 토론 및 판사 재검색 루프**: `검사 → 변호 반박 → 검사 재반박` 토론 전문과 조작 기법 태깅을 병렬 수행하고, 근거 부족 시 판사가 재검색을 지시하되 4종 종료 조건으로 무한 루프 차단
- **결정론적 종합 등급 및 반론 카드 생성**: 5단계 신뢰도 등급과 혼합 주장(`MIXED`) 집계를 Python 코드로 계산하고 코치형 반론 카드 제공

## 아키텍처
```mermaid
flowchart TD
    START(["START"]) --> EX["extract_claims (텍스트·이미지 주장 추출)"]
    EX --> RE["retrieve_evidence (양측 전속 리서처 RAG)"]
    EX --> TT["tag_techniques (조작 기법 태깅 · 병렬)"]
    RE --> AD["adversarial_debate (검사·변호 3턴 토론)"]
    RE -->|"재검색 신규 증거 0건"| SY["synthesize (최종 리포트)"]
    AD --> JU["judge (판사 · 인용 가드)"]
    JU -->|"증거 부족"| RE
    JU -->|"통과"| SY
    TT --> SY --> END(["END"])
```

## 핵심 트러블슈팅 및 검증
- **가짜 인용 ID 제거 후에도 단정 판정이 남던 환각 경로 차단**
  - **원인**: LLM이 생성한 비존재 인용 ID를 후처리로 삭제한 뒤에도 `TRUE`/`FALSE` 단정 라벨과 높은 신뢰도가 그대로 유지되는 결함 발견
  - **해결**: 실제 회수된 증거 ID 대조 후 유효 인용이 0건이 된 단정 판정을 자동으로 `INSUFFICIENT`(판단 유보)로 강등하고 신뢰도 상한을 `0.5`로 제한(코퍼스 밖 상식 토론 전환 모드는 상한 `0.85` 및 무인용 표기 분리)
- **동일 쿼리 재검색 무한 루프 및 라벨 혼선 해결**
  - **해결**: 재검색에서 신규 증거가 0건이면 토론·판사 재호출을 건너뛰고 즉시 합성 노드로 단락시키며, 개별 주장과 다중 주장 종합의 `MIXED` 라벨 정규화 규칙을 분리해 오프라인 대역·순수함수 테스트 22건 전량 통과 검증 ([개발 기록](docs/engineering-notes.md))

## 빠른 실행
```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
pytest tests/
# 라이브 서버 실행(.env 설정 후): python server.py
```

## 디렉터리 구조
```text
├── factchecker/     # LangGraph 6노드 · 양측 스탠스 RAG · 인용 환각 가드 · 스키마
├── data/            # 번들 데모 증거 코퍼스(32건) 및 조작 기법(4종) JSON
├── web/ · server.py # FastAPI 서버 및 토론 버블·파이프라인 시각화 웹 UI
└── tests/ · docs/   # 오프라인 판정 가드·루프 종료 테스트 및 배포·코퍼스 문서
```
