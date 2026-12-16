## 양다현 · Data & AI

공개된 데이터를 "그래서 무엇을 해야 하는가"로 바꾸는 서비스를 만듭니다.

국민대학교 AI빅데이터융합경영학과 · 데이터사이언스융합전공 · 부전공 인공지능전공 · SQLD · ADsP

---

### 대표 프로젝트

**[재난지원 내비게이터 (disaster-aid-navigator)](https://github.com/ekgus040/disaster-aid-navigator)** — 재난 피해자 지원제도 안내 서비스 · 1인 팀 · 🏆 AI·디지털 기반 사회문제 해결 챌린지 금상(NIA 원장상)
- 지원 제도 67개를 규칙 엔진으로 판정하고, AI는 입력과 설명에만 사용
- 사용자 23명 테스트 의견으로 화면 수정 · [서비스](https://disaster-navi.duckdns.org)

**[Youth-ON](https://github.com/ekgus040/Youth-ON)** — 청년정책 내비게이션 AI 에이전트 · 팀장 · AI 모델
- 청년정책 16,571건 FAISS RAG 검색 → 조건 추출 → 적격성 검증 → 신청 준비 리포트
- 금액·기간·자격은 DB와 규칙 엔진, LLM은 조건 추출·문장만 담당해 LLM 없이도 전체 기능 동작

**[트래블러 (traveler-front)](https://github.com/ekgus040/traveler-front)** — 상황 맞춤 여행 코스 추천 RAG · PM · 프론트엔드 · 한이음 드림업
- PM으로 GitHub 저장소·머지 관리, MVP 기준 스프린트 운영, 일정·문서 관리
- 프론트엔드 27커밋 중 22커밋: SSE 채팅, 네이버 지도 코스 렌더링, OSRM 폴백

**[사사삭 AI 서버 (sasasak-ai)](https://github.com/ekgus040/sasasak-ai)** — 장소 분위기 기반 소셜 지도 · AI 서버 전담 · 🏆 KOSSCCHTHON 특별상
- 5인 팀에서 AI 서버 단독 담당 (30커밋 중 26커밋)
- 분위기 분석·안전 검사·취향 매칭 등 API 10여 종, 베이지안 취향 모델, 테스트·평가 코드, Dockerfile

**한걸음 설명서** — 시니어용 가전 설명서 안내 · AI 담당 · 4인 팀 (팀 저장소 비공개, 2026.09 ~)
- OCR·RAG로 설명서를 단계별 안내로 변환, 처음 보는 설명서 85문항 hit@3 0.800 · MRR 0.685

### 연구 (논문 준비 중, 코드 비공개)

- **EEG-언어 인코더 벤치마크** — 4인 팀 · EEG 데이터 전처리 담당 (THINGS-EEG2·Shatek 재참조 규칙과 변환 코드)
- **비만 치료 강화학습 환경** — 3인 팀 · 시뮬레이터 8종 조사, 가상 환자 프로필 생성

### 데이터 분석

**[HACCP 첫 연장 우선관리 분석](https://github.com/ekgus040/haccp-first-renewal)** — 식품안전관리인증원 공공데이터 경진대회 1차 합격
- 공공데이터 결합 + 생존분석(KM·Cox), 과거 3시점 사후 검증 (첫 연장 이탈 오즈비 1.53)
- 같은 물량 기준 포착률 57.1%, 무작위 대비 +11.3%p · 2027~2028 우선관리 명단 3,171건

**[transitgap](https://github.com/ekgus040/transitgap)** — 서울 대중교통 공백과 단거리 차량 이동 분석 · 숲과나눔·한겨레 교통 데이터 분석 공모전
- 수도권 생활이동 원자료 DuckDB 적재·행정동 집계, 번호순 재실행 스크립트, 원자료 대조 검증
- 1~5km 차량 이동 원인 LightGBM·SHAP 분석, 공백 지역 도출, 탄소 시나리오 제시

### 그 외

- [FertiGuide_AI](https://github.com/ekgus040/Fertiguide_AI) — 공공 통계 + LLM 상담 난임·임신 준비 안내 (단독 개발)

### Stack

`Python` `SQL` `TypeScript` · `RAG` `FAISS` `Pinecone` `PyTorch` `LightGBM` `lifelines` · `FastAPI` `React` `Next.js` · `PostgreSQL` `Redis` `Docker`

### Contact

[Portfolio](https://app.notion.com/p/3b90e07bf3e081dc9b18d690f46ad564) · [Blog](https://ekgus040.tistory.com/) · ekgus040@gmail.com
