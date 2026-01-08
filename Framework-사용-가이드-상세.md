# 기존 프로젝트를 프레임워크에 연결하는 방법 (상세)

기존 프로젝트를 트리 구조 에이전트 프레임워크에 연결하는 상세 가이드입니다.

## 개요: 데이터 흐름 이해

```
┌─────────────────────────────────────────────────────────────────┐
│                        사용자 요청                               │
│                "my-app 프로젝트 빌드해줘"                         │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Orchestrator                                 │
│  1. projects.json 로드                                          │
│  2. "my-app" → AI 도메인 식별                                    │
│  3. ai-manager 에이전트 호출                                     │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     AI Manager                                   │
│  1. ai-manager.md의 명령어 참조                                  │
│  2. 프로젝트 경로로 이동                                         │
│  3. CLAUDE.md 참조하여 작업 실행                                 │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                프로젝트 디렉토리 (/path/to/my-app)               │
│  - CLAUDE.md (프로젝트 컨텍스트)                                 │
│  - package.json / docker-compose.yml                            │
│  - 실제 소스 코드                                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## Step 1: 프로젝트 도메인 결정

| 도메인 | 담당 에이전트 | 적합한 프로젝트 유형 |
|--------|-------------|---------------------|
| **AI** | ai-manager | Claude API, ML 서비스, AI 애플리케이션 |
| **N8N** | n8n-manager | 자동화 워크플로우, Docker 서비스 |
| **Web** | web-manager | 프론트엔드, 포트폴리오, 웹 앱 |

### 새 도메인이 필요한 경우
- Mobile, Backend, Data 등 기존 도메인에 맞지 않는 경우
- 별도 관리 정책이 필요한 경우
- Step 5 (새 도메인 추가) 참조

---

## Step 2: projects.json에 프로젝트 등록

**파일 위치**: `~/.claude/knowledge/box/projects.json`

### 기본 등록 형식

```json
{
  "domains": {
    "ai": {
      "projects": [
        {
          "name": "my-new-project",
          "path": "/data/home-data/projects/ai/my-new-project",
          "type": "nextjs",
          "description": "프로젝트 설명",
          "tech_stack": ["Next.js", "TypeScript", "Claude API"],
          "commands": {
            "install": "npm install",
            "dev": "npm run dev",
            "build": "npm run build",
            "test": "npm test",
            "deploy": "vercel --prod"
          },
          "status": "active",
          "priority": "medium"
        }
      ]
    }
  }
}
```

### 필드 상세 설명

| 필드 | 필수 | 설명 | 예시 |
|------|-----|------|------|
| `name` | ✅ | 프로젝트 식별자 | "my-chatbot" |
| `path` | ✅ | 절대 경로 | "/data/projects/my-chatbot" |
| `type` | ✅ | 프로젝트 유형 | "nextjs", "docker-compose", "python" |
| `description` | 권장 | 프로젝트 설명 | "AI 챗봇 서비스" |
| `tech_stack` | 권장 | 기술 스택 배열 | ["Next.js", "Claude API"] |
| `commands` | ✅ | 명령어 맵 | { "build": "npm run build" } |
| `status` | 권장 | 상태 | "active", "development", "production" |
| `priority` | 권장 | 우선순위 | "critical", "high", "medium", "low" |
| `url` | 선택 | 프로덕션 URL | "https://myapp.com" |

### 프로젝트 타입별 템플릿

#### Next.js 프로젝트
```json
{
  "name": "my-nextjs-app",
  "path": "/data/home-data/projects/web/my-nextjs-app",
  "type": "nextjs",
  "tech_stack": ["Next.js", "React", "TypeScript", "Tailwind CSS"],
  "commands": {
    "install": "npm install",
    "dev": "npm run dev",
    "build": "npm run build",
    "test": "npm test",
    "lint": "npm run lint",
    "deploy": "vercel --prod"
  },
  "status": "active",
  "priority": "medium"
}
```

#### Docker Compose 프로젝트
```json
{
  "name": "my-docker-service",
  "path": "/home/gon/my-docker-service",
  "type": "docker-compose",
  "tech_stack": ["Docker", "PostgreSQL", "Redis", "Node.js"],
  "commands": {
    "start": "docker compose up -d",
    "stop": "docker compose down",
    "logs": "docker compose logs -f",
    "restart": "docker compose restart",
    "status": "docker compose ps"
  },
  "status": "production",
  "priority": "critical",
  "url": "https://myservice.krdn.kr"
}
```

#### Python 프로젝트
```json
{
  "name": "my-python-api",
  "path": "/data/home-data/projects/python/my-python-api",
  "type": "python",
  "tech_stack": ["Python", "FastAPI", "PostgreSQL"],
  "commands": {
    "install": "pip install -r requirements.txt",
    "dev": "uvicorn main:app --reload",
    "test": "pytest tests/",
    "lint": "flake8 .",
    "format": "black ."
  },
  "status": "development",
  "priority": "medium"
}
```

---

## Step 3: 도메인 에이전트 업데이트

**파일 위치**: `~/.claude/agents/domain/{domain}-manager.md`

### 추가할 내용

```markdown
### my-new-project

```bash
cd /data/home-data/projects/ai/my-new-project

# 의존성 설치
npm install

# 개발 서버 (포트: 3002)
npm run dev

# 프로덕션 빌드
npm run build

# 테스트
npm test

# 배포
vercel --prod
```

**기술 스택**: Next.js, TypeScript, Claude API
**포트**: 3002
**배포**: Vercel
```

### 에이전트 파일 구조

```markdown
---
name: ai-manager
description: AI 프로젝트 도메인 관리자
model: sonnet
color: blue
---

# AI Domain Manager Agent

## 담당 프로젝트

| 프로젝트 | 경로 | 유형 | 상태 |
|---------|------|------|------|
| claude-code-auto | /data/.../claude-code-auto | npm-package | active |
| my-new-project | /data/.../my-new-project | nextjs | active |  ← 추가

## 프로젝트별 명령어

### claude-code-auto
[기존 내용]

### my-new-project  ← 새 섹션 추가
[명령어 및 설명]

## 작업 유형별 처리
[기존 내용 유지]
```

---

## Step 4: 프로젝트에 CLAUDE.md 생성

**파일 위치**: `{프로젝트 루트}/CLAUDE.md`

### 기본 템플릿

```markdown
# {프로젝트명}

## 개요
{프로젝트 설명}

## 기술 스택
- {기술1}
- {기술2}
- {기술3}

## 주요 명령어

```bash
npm install      # 의존성 설치
npm run dev      # 개발 서버 (localhost:{포트})
npm run build    # 프로덕션 빌드
npm test         # 테스트 실행
npm run lint     # 린트 검사
```

## 환경 변수

| 변수명 | 설명 | 필수 |
|--------|------|-----|
| API_KEY | API 키 | ✅ |
| DATABASE_URL | DB 연결 | ✅ |

## 디렉토리 구조

```
.
├── src/
│   ├── app/           # Next.js App Router
│   ├── components/    # React 컴포넌트
│   └── lib/           # 유틸리티
├── public/            # 정적 파일
└── tests/             # 테스트
```

## 개발 가이드

### 코드 스타일
- TypeScript strict mode
- ESLint + Prettier

### 커밋 컨벤션
- feat: 새 기능
- fix: 버그 수정
- docs: 문서 수정

## 배포

### Vercel (프로덕션)
```bash
vercel --prod
```

### 프리뷰
```bash
vercel
```
```

### /doc 스킬로 자동 생성
```bash
# 자동 분석 및 생성
/doc generate my-new-project
```

---

## Step 5: 새 도메인 추가 (선택)

기존 도메인(AI, N8N, Web)에 맞지 않는 경우에만 진행

### 5.1 도메인 에이전트 생성

**파일**: `~/.claude/agents/domain/{domain}-manager.md`

```markdown
---
name: mobile-manager
description: 모바일 프로젝트 도메인 관리자
model: sonnet
color: purple
---

# Mobile Domain Manager Agent

## 담당 프로젝트

| 프로젝트 | 경로 | 유형 | 상태 |
|---------|------|------|------|
| my-mobile-app | /data/.../my-mobile-app | react-native | development |

## 프로젝트별 명령어

### my-mobile-app

```bash
cd /data/home-data/projects/mobile/my-mobile-app
npm install
npm run android    # Android 실행
npm run ios        # iOS 실행
npm run test       # 테스트
```

## 연동 시스템
- code-reviewer: 코드 리뷰
- notify-important: 배포 알림
```

### 5.2 projects.json에 도메인 추가

```json
{
  "domains": {
    "ai": { ... },
    "n8n": { ... },
    "web": { ... },
    "mobile": {
      "name": "Mobile",
      "description": "모바일 애플리케이션",
      "manager": "mobile-manager",
      "base_path": "/data/home-data/projects/mobile",
      "projects": [
        {
          "name": "my-mobile-app",
          "path": "/data/home-data/projects/mobile/my-mobile-app",
          "type": "react-native",
          ...
        }
      ]
    }
  }
}
```

### 5.3 Orchestrator 업데이트

`~/.claude/agents/orchestrator.md`의 도메인 테이블에 추가:

```markdown
| **Mobile** | mobile-manager | my-mobile-app |
```

---

## Step 6: 프로젝트 간 의존성 설정 (선택)

프로젝트 간 연관관계가 있는 경우

### projects.json에 의존성 추가

```json
{
  "cross_dependencies": [
    {
      "from": "my-frontend",
      "to": "my-backend-api",
      "type": "api",
      "description": "프론트엔드가 백엔드 API 호출"
    },
    {
      "from": "my-app",
      "to": "docker-n8n",
      "type": "workflow",
      "description": "앱에서 n8n 워크플로우 트리거"
    }
  ]
}
```

### 의존성 유형

| type | 설명 |
|------|------|
| `api` | API 호출 의존성 |
| `workflow` | 워크플로우 트리거 |
| `data` | 데이터 전달 |
| `dependency` | 빌드/런타임 의존성 |

---

## Step 7: 포트 등록 (선택)

개발 서버가 포트를 사용하는 경우

```bash
# port-manager로 등록
/port register 3002

# 또는 수동 등록
# ~/.claude/skills/port-manager/data/ports.json 수정
```

---

## 전체 체크리스트

### 필수 작업
- [ ] **Step 2**: projects.json에 프로젝트 등록
- [ ] **Step 3**: 도메인 에이전트 파일에 명령어 추가
- [ ] **Step 4**: 프로젝트 루트에 CLAUDE.md 생성

### 선택 작업
- [ ] **Step 5**: 새 도메인 추가 (필요 시)
- [ ] **Step 6**: 프로젝트 간 의존성 설정
- [ ] **Step 7**: port-manager에 포트 등록

---

## 검증 방법

### 1. 프로젝트 등록 확인
```
"프로젝트 목록 보여줘"
또는
"/orchestrate"
```
→ 새 프로젝트가 목록에 표시되어야 함

### 2. 작업 위임 확인
```
"my-new-project 빌드해줘"
```
→ 올바른 도메인 에이전트가 호출되어야 함

### 3. 명령어 실행 확인
```
"my-new-project 개발 서버 시작해줘"
```
→ CLAUDE.md의 명령어가 실행되어야 함

---

## 실제 예시: "my-chatbot" 프로젝트 연결

### 1. projects.json 수정
```json
// ~/.claude/knowledge/box/projects.json
{
  "domains": {
    "ai": {
      "projects": [
        // ... 기존 프로젝트들
        {
          "name": "my-chatbot",
          "path": "/data/home-data/projects/ai/my-chatbot",
          "type": "nextjs",
          "description": "Claude API 기반 AI 챗봇",
          "tech_stack": ["Next.js", "TypeScript", "Claude API", "Tailwind CSS"],
          "commands": {
            "install": "npm install",
            "dev": "npm run dev",
            "build": "npm run build",
            "test": "npm test",
            "deploy": "vercel --prod"
          },
          "status": "development",
          "priority": "medium"
        }
      ]
    }
  }
}
```

### 2. ai-manager.md 수정
```markdown
// ~/.claude/agents/domain/ai-manager.md

### my-chatbot

```bash
cd /data/home-data/projects/ai/my-chatbot
npm install        # 의존성 설치
npm run dev        # 개발 서버 (포트: 3002)
npm run build      # 프로덕션 빌드
npm test           # 테스트
```

**기술 스택**: Next.js, TypeScript, Claude API
**포트**: 3002
```

### 3. CLAUDE.md 생성
```markdown
// /data/home-data/projects/ai/my-chatbot/CLAUDE.md

# my-chatbot

## 개요
Claude API를 활용한 AI 챗봇 웹 애플리케이션

## 기술 스택
- Next.js 14 (App Router)
- TypeScript
- Claude API (claude-3-sonnet)
- Tailwind CSS

## 주요 명령어
```bash
npm run dev      # 개발 서버 (localhost:3002)
npm run build    # 프로덕션 빌드
npm test         # 테스트 실행
```

## 환경 변수
- ANTHROPIC_API_KEY: Claude API 키 (필수)
```

### 4. 검증
```
"my-chatbot 프로젝트 상태 확인해줘"
"my-chatbot 빌드해줘"
```

---

## 주요 파일 위치 요약

| 파일 | 용도 | 수정 시점 |
|------|------|---------|
| `~/.claude/knowledge/box/projects.json` | 프로젝트 등록 | 새 프로젝트마다 |
| `~/.claude/agents/domain/*.md` | 도메인별 명령어 | 프로젝트 추가 시 |
| `{프로젝트}/CLAUDE.md` | 프로젝트 컨텍스트 | 프로젝트 생성 시 |
| `~/.claude/agents/orchestrator.md` | 도메인 테이블 | 새 도메인 추가 시만 |

---

## 필드 옵션 참조

### type 필드 옵션
| 값 | 설명 |
|---|------|
| `npm-package` | Node.js 패키지 |
| `nextjs` | Next.js 앱 |
| `express` | Express 서버 |
| `docker-compose` | Docker Compose |
| `python` | Python 프로젝트 |
| `fastapi` | FastAPI 앱 |

### status 필드 옵션
| 값 | 설명 |
|---|------|
| `active` | 활발히 개발 중 |
| `development` | 개발 진행 중 |
| `production` | 운영 중 |
| `archived` | 보관됨 |
| `deprecated` | 더 이상 지원하지 않음 |

### priority 필드 옵션
| 값 | 설명 |
|---|------|
| `critical` | 즉시 해결 필요 |
| `high` | 높은 우선순위 |
| `medium` | 중간 우선순위 |
| `low` | 낮은 우선순위 |

---

**관련 문서**:
- [[Framework-사용-가이드]] - 간략 버전
- [[트리-구조-에이전트-시스템]] - 시스템 개요
- [[Orchestrator-Agent]] - 오케스트레이터 상세
- [[AI-Manager-Agent]] - AI 도메인 에이전트
- [[N8N-Manager-Agent]] - N8N 도메인 에이전트
- [[Web-Manager-Agent]] - Web 도메인 에이전트
