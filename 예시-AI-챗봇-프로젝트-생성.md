# 예시: AI 챗봇 프로젝트 생성부터 배포까지

이 문서는 프레임워크를 사용하여 **my-ai-chatbot** 프로젝트를 처음부터 끝까지 생성하는 완전한 예시입니다.

---

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| **프로젝트명** | my-ai-chatbot |
| **도메인** | AI |
| **타입** | Next.js |
| **기술 스택** | Next.js 14, TypeScript, Claude API, Tailwind CSS |
| **포트** | 3005 |
| **목표** | Claude API를 활용한 대화형 AI 챗봇 웹 애플리케이션 |

---

## Phase 1: 프로젝트 생성

### 1.1 프로젝트 생성 요청

```
👤 User:
"AI 도메인에 my-ai-chatbot이라는 Next.js 프로젝트를 만들어줘.
Claude API를 사용하는 챗봇이야. TypeScript와 Tailwind CSS도 설정해줘."
```

### 1.2 Claude의 작업

```
🤖 Claude:
my-ai-chatbot 프로젝트를 생성하겠습니다.

1️⃣ 프로젝트 디렉토리 생성
   📁 /data/home-data/projects/ai/my-ai-chatbot

2️⃣ Next.js 프로젝트 초기화
   $ npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir

3️⃣ 추가 의존성 설치
   $ npm install @anthropic-ai/sdk

4️⃣ 프로젝트 구조 생성 완료:

   my-ai-chatbot/
   ├── src/
   │   ├── app/
   │   │   ├── api/
   │   │   │   └── chat/
   │   │   │       └── route.ts    # Claude API 엔드포인트
   │   │   ├── layout.tsx
   │   │   ├── page.tsx            # 챗봇 UI
   │   │   └── globals.css
   │   ├── components/
   │   │   ├── ChatInput.tsx
   │   │   ├── ChatMessage.tsx
   │   │   └── ChatWindow.tsx
   │   └── lib/
   │       └── claude.ts           # Claude API 클라이언트
   ├── public/
   ├── .env.example
   ├── package.json
   ├── tsconfig.json
   └── tailwind.config.ts

✅ 프로젝트 생성 완료!
```

---

## Phase 2: 포트 등록

### 2.1 사용 가능한 포트 확인

```
👤 User:
/port list
```

```
🤖 Claude:
## 등록된 개발 포트

| 포트 | 프로젝트 | 경로 | 타입 |
|------|----------|------|------|
| 3000 | home | /data/.../web/home | nextjs |
| 3001 | home-krdn | /data/.../web/home-krdn | nextjs |
| 3100 | ai-note-taking | /data/.../ai/ai-note-taking | nextjs |

다음 사용 가능 포트: 3101
```

### 2.2 포트 등록

```
👤 User:
/port register 3005
```

```
🤖 Claude:
✅ 포트 등록 완료!

| 항목 | 값 |
|------|-----|
| 프로젝트 | my-ai-chatbot |
| 포트 | 3005 |
| 경로 | /data/home-data/projects/ai/my-ai-chatbot |
| 타입 | nextjs |

개발 서버 시작: /port start
```

---

## Phase 3: 문서 자동 생성

### 3.1 CLAUDE.md 생성

```
👤 User:
/doc generate my-ai-chatbot
```

```
🤖 Claude:
프로젝트 분석 중...

📋 분석 결과:
- package.json 확인 ✅
- tsconfig.json 확인 ✅
- 디렉토리 구조 분석 ✅
- .env.example 확인 ✅

📝 CLAUDE.md 생성 완료!

───────────────────────────────────────
# my-ai-chatbot

## 개요
Claude API를 활용한 대화형 AI 챗봇 웹 애플리케이션

## 기술 스택
- Next.js 14 (App Router)
- TypeScript
- Claude API (@anthropic-ai/sdk)
- Tailwind CSS

## 주요 명령어
```bash
npm install      # 의존성 설치
npm run dev      # 개발 서버 (localhost:3005)
npm run build    # 프로덕션 빌드
npm run lint     # 린트 검사
```

## 환경 변수
| 변수명 | 설명 | 필수 |
|--------|------|-----|
| ANTHROPIC_API_KEY | Claude API 키 | ✅ |

## API 엔드포인트
- POST /api/chat - 챗봇 메시지 전송

## 디렉토리 구조
```
src/
├── app/
│   ├── api/chat/route.ts  # API 라우트
│   ├── page.tsx           # 메인 페이지
│   └── layout.tsx         # 레이아웃
├── components/            # UI 컴포넌트
└── lib/                   # 유틸리티
```
───────────────────────────────────────

파일 저장: /data/home-data/projects/ai/my-ai-chatbot/CLAUDE.md
```

---

## Phase 4: 프레임워크 등록

### 4.1 프로젝트 등록 요청

```
👤 User:
"my-ai-chatbot을 AI 도메인 프로젝트로 등록해줘"
```

```
🤖 Claude:
프로젝트를 프레임워크에 등록합니다.

1️⃣ projects.json 업데이트
   파일: ~/.claude/knowledge/box/projects.json

   추가된 내용:
   {
     "name": "my-ai-chatbot",
     "path": "/data/home-data/projects/ai/my-ai-chatbot",
     "type": "nextjs",
     "description": "Claude API 기반 AI 챗봇",
     "tech_stack": ["Next.js", "TypeScript", "Claude API", "Tailwind CSS"],
     "commands": {
       "install": "npm install",
       "dev": "npm run dev",
       "build": "npm run build",
       "lint": "npm run lint",
       "deploy": "vercel --prod"
     },
     "status": "development",
     "priority": "medium"
   }

2️⃣ ai-manager.md 업데이트
   파일: ~/.claude/agents/domain/ai-manager.md

   추가된 섹션:
   ### my-ai-chatbot
   ```bash
   cd /data/home-data/projects/ai/my-ai-chatbot
   npm install        # 의존성 설치
   npm run dev        # 개발 서버 (포트: 3005)
   npm run build      # 프로덕션 빌드
   ```
   **기술 스택**: Next.js, TypeScript, Claude API
   **포트**: 3005

✅ 프레임워크 등록 완료!
```

### 4.2 등록 확인

```
👤 User:
"프로젝트 목록 보여줘"
```

```
🤖 Claude:
## 전체 프로젝트 현황

### AI 도메인 (ai-manager)
| 프로젝트 | 경로 | 타입 | 상태 | 포트 |
|---------|------|------|------|-----|
| claude-code-auto | /data/.../claude-code-auto | npm-package | active | - |
| ai-note-taking | /data/.../ai-note-taking | nextjs | active | 3100 |
| gonsai2 | /data/.../gonsai2 | express | development | - |
| **my-ai-chatbot** | /data/.../my-ai-chatbot | nextjs | development | 3005 | ← 새 프로젝트

### N8N 도메인 (n8n-manager)
| 프로젝트 | 경로 | 타입 | 상태 |
|---------|------|------|------|
| docker-n8n | /home/gon/docker-n8n | docker-compose | production |
| news-sentiment-analyzer | /data/.../news-sentiment-analyzer2 | docker-compose | production |

### Web 도메인 (web-manager)
| 프로젝트 | 경로 | 타입 | 상태 |
|---------|------|------|------|
| home | /data/.../web/home | nextjs | active |
| home-krdn | /data/.../web/home-krdn | nextjs | development |

📊 총 프로젝트: 8개 (AI: 4, N8N: 2, Web: 2)
```

---

## Phase 5: 개발

### 5.1 개발 서버 시작

```
👤 User:
/port start
```

```
🤖 Claude:
🚀 개발 서버 시작

프로젝트: my-ai-chatbot
포트: 3005
명령어: npm run dev -- -p 3005

$ npm run dev -- -p 3005

   ▲ Next.js 14.x.x
   - Local:        http://localhost:3005
   - Environments: .env.local

 ✓ Ready in 2.3s

✅ 개발 서버 실행 중: http://localhost:3005
```

### 5.2 환경 변수 설정

```
👤 User:
".env.local 파일 만들어줘. ANTHROPIC_API_KEY는 내가 나중에 넣을게"
```

```
🤖 Claude:
.env.local 파일 생성 완료!

파일: /data/home-data/projects/ai/my-ai-chatbot/.env.local

───────────────────────────────────────
# Claude API Configuration
ANTHROPIC_API_KEY=your_api_key_here

# Optional: Model Selection
# CLAUDE_MODEL=claude-3-sonnet-20240229
───────────────────────────────────────

⚠️ 주의: ANTHROPIC_API_KEY를 실제 API 키로 교체하세요.
API 키 발급: https://console.anthropic.com/
```

### 5.3 기능 개발 요청

```
👤 User:
"채팅 기록을 로컬 스토리지에 저장하는 기능 추가해줘"
```

```
🤖 Claude:
채팅 기록 저장 기능을 추가합니다.

1️⃣ src/lib/storage.ts 생성
   - 로컬 스토리지 유틸리티 함수
   - 채팅 기록 저장/불러오기

2️⃣ src/components/ChatWindow.tsx 수정
   - useEffect로 채팅 기록 불러오기
   - 메시지 추가 시 자동 저장

3️⃣ 기능 테스트
   - 페이지 새로고침 후 기록 유지 확인

✅ 기능 추가 완료!

변경된 파일:
- src/lib/storage.ts (새 파일)
- src/components/ChatWindow.tsx (수정)
```

### 5.4 빌드 테스트

```
👤 User:
"my-ai-chatbot 빌드해줘"
```

```
🤖 Claude:
🔨 빌드 시작

$ npm run build

   ▲ Next.js 14.x.x

   Creating an optimized production build ...
 ✓ Compiled successfully
 ✓ Linting and checking validity of types
 ✓ Collecting page data
 ✓ Generating static pages (4/4)
 ✓ Collecting build traces
 ✓ Finalizing page optimization

Route (app)                              Size     First Load JS
┌ ○ /                                    5.2 kB         89 kB
├ ○ /api/chat                            0 B            0 B
└ ○ /_not-found                          871 B          85 kB

○  (Static)  prerendered as static content

✅ 빌드 성공!

📊 빌드 결과:
- 총 페이지: 2개
- 번들 크기: 89 kB (First Load)
- 빌드 시간: 12.3초
```

---

## Phase 6: 의사결정 기록

### 6.1 ADR 생성

```
👤 User:
/doc adr "채팅 기록 저장 방식 선택"
```

```
🤖 Claude:
📋 ADR 생성

제목을 입력해주셨네요. 몇 가지 질문을 드리겠습니다:

1. 어떤 결정을 내리셨나요?
2. 다른 대안은 무엇이 있었나요?
3. 이 결정의 이유는 무엇인가요?
```

```
👤 User:
"로컬 스토리지를 선택했어. 대안으로 IndexedDB나 서버 저장이 있었는데,
MVP 단계라서 간단한 로컬 스토리지로 결정했어. 나중에 서버 저장으로 마이그레이션 예정"
```

```
🤖 Claude:
📝 ADR 저장 완료!

───────────────────────────────────────
## ADR-005: 채팅 기록 저장 방식 선택

**날짜**: 2026-01-08
**상태**: accepted
**프로젝트**: my-ai-chatbot

### Context
MVP 단계의 AI 챗봇에서 채팅 기록을 어떻게 저장할지 결정 필요

### Decision
로컬 스토리지(localStorage)를 사용하여 채팅 기록 저장

### Alternatives Considered
1. **IndexedDB** - 더 많은 데이터 저장 가능, 하지만 구현 복잡도 증가
2. **서버 저장** - 여러 기기에서 접근 가능, 하지만 백엔드 구현 필요

### Consequences
**장점**:
- 빠른 구현
- 추가 인프라 불필요
- MVP에 적합

**단점**:
- 브라우저별 데이터 분리
- 용량 제한 (5MB)

### Future Migration
서버 저장 방식으로 마이그레이션 예정

**태그**: #storage #mvp #my-ai-chatbot
───────────────────────────────────────

저장 위치: ~/.claude/knowledge/box/decisions.json
```

---

## Phase 7: 배포 준비

### 7.1 배포 전 체크

```
👤 User:
"my-ai-chatbot 배포 준비 상태 확인해줘"
```

```
🤖 Claude:
🔍 배포 준비 상태 체크

## my-ai-chatbot 배포 체크리스트

### Git 상태
- [x] 모든 변경사항 커밋됨
- [x] main 브랜치에 위치
- [x] 원격 저장소와 동기화됨

### 빌드 상태
- [x] npm run build 성공
- [x] TypeScript 에러 없음
- [x] ESLint 경고 없음

### 환경 변수
- [x] .env.example 존재
- [x] ANTHROPIC_API_KEY 정의됨
- ⚠️ Vercel에 환경 변수 설정 필요

### 문서화
- [x] CLAUDE.md 존재
- [x] README.md 존재

### 보안
- [x] API 키 노출 없음
- [x] .env.local이 .gitignore에 포함

───────────────────────────────────────
✅ 배포 준비 완료!

⚠️ 주의사항:
1. Vercel에 ANTHROPIC_API_KEY 환경 변수 설정 필요
2. 프로덕션 도메인 설정 확인
```

### 7.2 프리뷰 배포

```
👤 User:
/deploy preview my-ai-chatbot
```

```
🤖 Claude:
🚀 프리뷰 배포 시작

프로젝트: my-ai-chatbot
환경: preview

$ vercel

Vercel CLI 33.x.x
? Set up and deploy "my-ai-chatbot"? [Y/n] y
? Which scope do you want to deploy to? krdn
? Link to existing project? [y/N] n
? What's your project's name? my-ai-chatbot
? In which directory is your code located? ./

🔗 Linked to krdn/my-ai-chatbot (created .vercel)
🔍 Inspect: https://vercel.com/krdn/my-ai-chatbot/xxx
✅ Preview: https://my-ai-chatbot-xxx.vercel.app

───────────────────────────────────────
✅ 프리뷰 배포 완료!

🔗 프리뷰 URL: https://my-ai-chatbot-xxx.vercel.app

⚠️ 환경 변수 설정:
Vercel 대시보드에서 ANTHROPIC_API_KEY를 설정하세요.
https://vercel.com/krdn/my-ai-chatbot/settings/environment-variables
```

---

## Phase 8: 프로덕션 배포

### 8.1 환경 변수 설정 확인

```
👤 User:
"Vercel에 환경 변수 설정했어. 프로덕션 배포해줘"
```

### 8.2 프로덕션 배포

```
👤 User:
/deploy my-ai-chatbot
```

```
🤖 Claude:
🚀 프로덕션 배포 시작

## 사전 검증
- [x] Git 상태 확인 ✅
- [x] 빌드 테스트 ✅
- [x] 현재 버전 백업 ✅

## 배포 진행
$ vercel --prod

Vercel CLI 33.x.x
🔍 Inspect: https://vercel.com/krdn/my-ai-chatbot/xxx
✅ Production: https://my-ai-chatbot.vercel.app

## 헬스체크
- [x] HTTP 200 응답 확인 ✅
- [x] API 엔드포인트 정상 ✅
- [x] 로드 타임 < 3초 ✅

───────────────────────────────────────
✅ 프로덕션 배포 완료!

🔗 프로덕션 URL: https://my-ai-chatbot.vercel.app

📊 배포 정보:
| 항목 | 값 |
|------|-----|
| 버전 | v1.0.0 |
| 배포 시간 | 2026-01-08 15:30:00 |
| 소요 시간 | 45초 |
| 환경 | production |

📝 배포 이력이 기록되었습니다.
   ~/.claude/knowledge/box/deployments.json
```

### 8.3 배포 알림

```
🤖 Claude:
📧 배포 완료 알림 발송

수신: your-email@example.com
제목: [배포 완료] my-ai-chatbot 프로덕션 배포

내용:
- 프로젝트: my-ai-chatbot
- 환경: production
- URL: https://my-ai-chatbot.vercel.app
- 상태: 성공
- 시간: 2026-01-08 15:30:00
```

---

## Phase 9: 배포 후 관리

### 9.1 상태 확인

```
👤 User:
/deploy status
```

```
🤖 Claude:
## 배포 상태 현황

### 최근 배포
| 프로젝트 | 환경 | 상태 | URL | 배포 시간 |
|---------|------|------|-----|----------|
| my-ai-chatbot | prod | ✅ 정상 | my-ai-chatbot.vercel.app | 10분 전 |
| home | prod | ✅ 정상 | krdn.kr | 2일 전 |
| docker-n8n | prod | ✅ 정상 | n8n.krdn.kr | 5일 전 |

### 헬스체크
| 서비스 | 상태 | 응답시간 |
|--------|------|---------|
| my-ai-chatbot | 🟢 정상 | 230ms |
| my-ai-chatbot/api/chat | 🟢 정상 | 450ms |
```

### 9.2 학습 내용 기록

```
👤 User:
/doc learn "Vercel 환경 변수 설정 방법"
```

```
🤖 Claude:
📝 학습 내용 기록

───────────────────────────────────────
## Vercel 환경 변수 설정 방법

**카테고리**: tool
**프로젝트**: my-ai-chatbot
**날짜**: 2026-01-08

### 내용
Vercel에서 환경 변수를 설정하는 방법:

1. Vercel 대시보드 접속
2. 프로젝트 선택 → Settings → Environment Variables
3. 변수명과 값 입력
4. 적용할 환경 선택 (Production, Preview, Development)
5. Save 클릭

### 주의사항
- 환경 변수 변경 후 재배포 필요
- Production과 Preview 환경 분리 권장
- 민감한 정보는 Encrypted 옵션 사용

**태그**: #vercel #deployment #환경변수
───────────────────────────────────────

저장 위치: ~/.claude/knowledge/box/learnings.json
```

---

## 최종 결과

### 프로젝트 구조

```
my-ai-chatbot/
├── src/
│   ├── app/
│   │   ├── api/chat/route.ts
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── ChatInput.tsx
│   │   ├── ChatMessage.tsx
│   │   └── ChatWindow.tsx
│   └── lib/
│       ├── claude.ts
│       └── storage.ts
├── public/
├── .env.local
├── .env.example
├── CLAUDE.md              ← 자동 생성
├── package.json
├── tsconfig.json
└── tailwind.config.ts
```

### 등록된 정보

| 위치 | 내용 |
|------|------|
| `projects.json` | 프로젝트 메타데이터 |
| `ai-manager.md` | 도메인 에이전트 명령어 |
| `CLAUDE.md` | 프로젝트 컨텍스트 |
| `ports.json` | 포트 3005 등록 |
| `deployments.json` | 배포 이력 |
| `decisions.json` | ADR 기록 |
| `learnings.json` | 학습 내용 |

### 사용된 명령어 요약

| 단계 | 명령어 |
|------|--------|
| 생성 | 자연어 요청 |
| 포트 | `/port register 3005` |
| 문서 | `/doc generate my-ai-chatbot` |
| 등록 | 자연어 요청 |
| 개발 | `/port start` |
| 빌드 | `"my-ai-chatbot 빌드해줘"` |
| ADR | `/doc adr "제목"` |
| 프리뷰 | `/deploy preview my-ai-chatbot` |
| 배포 | `/deploy my-ai-chatbot` |
| 학습 | `/doc learn "주제"` |

---

## 관련 문서

- [[Framework-사용-가이드]] - 프레임워크 개요
- [[Framework-프로젝트-생성-가이드]] - 명령어 레퍼런스
- [[AI-Manager-Agent]] - AI 도메인 에이전트
- [[Auto-Doc-Skill]] - 자동 문서화 스킬
- [[Deploy-Manager-Skill]] - 배포 관리 스킬
- [[Port-Manager-Skill]] - 포트 관리 스킬
