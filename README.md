# TMI — 대학생 맞춤형 혜택·지출 최적화 솔루션
> 내 주변 매장의 카드·간편결제 할인을 비교해 주는 **지도**와, 소득분위로 장학금을 찾아 신청서 초안까지 써 주는 **챗봇**을 하나로 묶은 대학생 생활비 플랫폼

| 기간 | 형태 | 팀 | 내 역할 | 수상 |
|---|---|---|---|---|
| 2026.08–11 | 2026 KHU Nexus Innovation Challenge · 2026 AI·SW 융합 페스티벌 출품작 | 3명 | 팀장 · 서비스 기획, AI 장학금 에이전트 챗봇 구축 | 🏆 우수상 (KHU Nexus Innovation Challenge, 2026.08) · 최우수상 (AI·SW 융합 페스티벌, 경희대학교 SW중심대학사업단, 2026.09) |

## 문제
대학생의 생활비 문제는 두 갈래다. 쓰는 돈은 **어떤 결제수단이 이 매장에서 가장 싼지** 몰라서 새고,
받을 수 있는 돈은 **장학금·청년정책 공고가 흩어져 있어** 놓친다. 둘을 한 앱에서 해결한다.

## 결과
- **지도 — 지출 방어**: 매장 47곳 + 학생제휴·온누리·서울Pay+·제로페이 가맹점 **1,213곳**의 결제수단별 할인을 비교하고, 보유 카드 기준 `best_deal`을 추천
- **챗봇 — 수입 확보**: 온통청년 API·경희대 장학공지를 **매일 자동 수집** → 소득분위·학점 기반 매칭 → 과거 신청서를 근거로 초안 생성
- **커뮤니티**: 글 단위 익명 번호, 신고·소프트 삭제까지 갖춘 게시판
- **운영 수준의 안정성**: 운영 필수 환경변수가 없으면 부팅 실패, `/ready` 헬스체크, LLM 장애 시 규칙 기반으로 저하, 외부 통신 없는 테스트 스위트

## 접근 방법
```
[수집]  온통청년 API · 경희대 장학공지(hwp/pdf/docx) · 카드사·가맹점 자료
   │      └─ DeepSeek로 마감일·자격·지급액 추출, 일간 스케줄러(APScheduler)
   ▼
[저장]  PostgreSQL + pgvector (로컬은 SQLite)  ·  Alembic 마이그레이션
   ▼
[서비스] FastAPI ── 매장/혜택 조회 · 장학금 매칭 · 챗봇 상태머신 · RAG 초안 생성
   ▼
[화면]  React + Vite ── 지도(Kakao Map) · 챗봇 · 게시판 · 마이페이지
```
카드 혜택은 매장마다 복제하지 않고 **브랜드 단위**로 저장해 조인한다(`이마트24 생협` → `이마트24`).
카드 혜택 다수가 "간편결제 제외" 조건이라, API가 두 경로를 비교해 더 유리한 쪽을 고른다.

## 기술 스택
**Backend** FastAPI · SQLAlchemy · Alembic · PostgreSQL/pgvector · APScheduler · DeepSeek API
**Frontend** React · TypeScript · Vite · Kakao Map
**Infra** Docker Compose · Caddy · Vercel · Supabase

## 폴더 구조
```
├── app/                 백엔드 (FastAPI)
│   ├── api/             stores · meta · me · chat · scholarships · ai · applications · admin
│   ├── crawlers/        온통청년 API · 경희대 장학공지 · 일간 파이프라인
│   ├── services/        matching · rag · chat(상태머신) · llm · scheduler
│   └── scripts/         init_all 및 데이터 시드
├── frontend/            프론트 (React + Vite + TS)
├── migrations/          Alembic 리비전
├── tests/               pytest (임시 DB, 외부 통신 없음)
├── docs/                기술 문서 · 데이터 수집 운영 문서 → docs/README.md
├── tools/               수집·검수 보조 스크립트
└── legacy/              통합 전 정적 지도 서비스 원본
```

## 실행 방법
```powershell
# 백엔드
pip install -r requirements.txt
Copy-Item .env.example .env                       # DEEPSEEK_API_KEY 등
python -m app.scripts.init_all                    # 매장·가맹점·혜택·샘플 장학금 적재 (멱등)
python -m uvicorn app.main:app --reload           # http://localhost:8000/docs

# 프론트엔드
cd frontend; npm install
Copy-Item .env.example .env                       # VITE_KAKAO_MAP_KEY
npm run dev                                       # http://localhost:5173

# 테스트
python -m pytest
```
배포(서버 1대 + Vercel + Supabase), 운영 환경변수, API 엔드포인트, 인증·커뮤니티 설계는 **[docs/TECHNICAL.md](docs/TECHNICAL.md)** 에 정리했다.

## 데이터 & 라이선스
- 장학금·청년정책: [온통청년](https://www.youthcenter.go.kr) Open API, 경희대학교 장학공지(공개 게시판)
- 가맹점: 온누리상품권·서울Pay+·제로페이 공개 가맹점 목록, 학생 제휴 공지
- 카드 혜택: 각 카드사 공개 상품 안내서. 수집·검수 절차는 [docs/operations](docs/operations/) 참고
- API 키·운영 DB는 포함하지 않는다.
- 수집한 혜택·가맹점 데이터(`data/`의 혜택 CSV·JSON, `app/data/local_benefits.json`, `benefits*.json`, `local_currency_merchants.json`, `data.js`)는 저장소에 포함하지 않는다. 파일이 없으면 `init_all`은 해당 시드(제휴·지역화폐 가맹점, 카드 혜택)만 건너뛰고, Docker 빌드도 그대로 된다. 적재하려면 파일을 직접 준비해 같은 경로에 둔다. `reports/`의 공고 캡처·정답 파일도 같다.
