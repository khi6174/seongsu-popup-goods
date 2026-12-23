# sk_ai — 성수동 팝업 굿즈 글로벌 쇼핑몰

AI 루키 리그 수강생이 **성수동 팝업스토어 방문객(특히 외국인 관광객)을 겨냥한 굿즈
글로벌 쇼핑몰**을 기획부터 직접 구축하며 학습하는 프로젝트입니다.

## 기술 스택
Next.js 16 (App Router), TypeScript, Tailwind CSS v4, Prisma 7 + Supabase(PostgreSQL),
Google Gemini API, 토스페이먼츠 결제창(테스트 모드).
(처음 정한 스택: `docs/planning/06-tech-stack.md`, 그 뒤에 바꾼 기록: `docs/decision-log.md`의 0010, 0015, 0016, 0017)

## 실행 방법
Node.js는 20.19 이상(20 계열), 22.12 이상(22 계열), 24 이상 가운데 하나가 필요합니다.
```bash
cp .env.example .env        # 환경변수 파일 만들기 (최초 1회). 아래 값을 채운 뒤 다음 줄로
npm install                 # 의존성 설치 (최초 1회)
npx prisma db push          # Supabase에 테이블 생성 (최초 1회)
npx tsx prisma/seed.ts      # 시드 데이터(팝업/굿즈) 넣기 (최초 1회)
npm run dev                 # 개발 서버 → http://localhost:3000
```
`.env`에 넣을 값은 `.env.example`에 설명이 있습니다.
- `DATABASE_URL`, `DIRECT_URL`: Supabase(PostgreSQL) 접속 주소. 필수이며 `npx prisma db push` 전에 채웁니다
- `GEMINI_API_KEY`: AI 챗봇과 번역에 씁니다. 비워 두면 챗봇은 안내 메시지로, 번역은 원문으로 대체됩니다
- `NEXT_PUBLIC_TOSS_CLIENT_KEY`, `TOSS_SECRET_KEY`: 토스페이먼츠 테스트 키. 클라이언트 키가 없으면 결제하기를 누를 때 결제가 설정되지 않았다는 안내가 나오고, 시크릿 키가 없으면 결제 승인 API가 503을 돌려줍니다

## 구현된 기능 (MVP)
- 홈(팝업 큐레이션), 팝업 상세, 상품 상세, 장바구니, 체크아웃(비회원, 토스페이먼츠 테스트 결제), 주문완료
- 카테고리 탐색(`/shop`), 한/영 언어 전환, 가격 KRW+USD 표시
- AI 쇼핑 챗봇(`/api/chat`, 한국어와 영어), 상품설명 번역 API(`/api/translate`, 한글 → 영어. 화면에는 아직 연결하지 않음)

## 폴더 안내
- `src/app/` — 화면(라우트) + `api/`(백엔드)
- `src/components/` — UI 컴포넌트
- `src/lib/` — DB, 설정, i18n, AI, 결제 등
- `prisma/` — 스키마와 시드
- `.claude/agents/` — 역할별 서브 에이전트 정의 6개
- `docs/` — 기획/설계 문서와 의사결정, 학습 로그 (아래)

## 문서
- [`docs/00-project-overview.md`](docs/00-project-overview.md) — 배경과 목표
- [`docs/decision-log.md`](docs/decision-log.md) — 의사결정 로그
- [`docs/learning-log.md`](docs/learning-log.md) — 학습한 개념
- `docs/planning/00~06` — 발굴, 컨셉, 화면, 데이터, IA, 시나리오, 스택

## 진행 단계
기획 ✅ → 설계 ✅ → **개발(MVP) ✅** → 디자인(무드보드 적용) ✅ → DB 전환(Supabase) ✅ → 결제 연동 구현(토스페이먼츠 테스트 모드) ✅ → 회원, 실제 청구(2차)
