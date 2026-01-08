# 초기화된 프레임워크에서 프로젝트 생성하기

프레임워크가 이미 설정된 상태에서 새 프로젝트를 생성하고 관리하는 방법입니다.

## 개요: 두 가지 시나리오

| 시나리오 | 설명 | 사용 명령어 |
|---------|------|-----------|
| **A. 새 프로젝트 생성** | 프로젝트 폴더부터 새로 만드는 경우 | 자연어 요청 + /doc + /port |
| **B. 기존 프로젝트 연결** | 이미 있는 프로젝트를 프레임워크에 등록 | /doc generate + projects.json 수정 |

---

## 시나리오 A: 새 프로젝트 생성

### Step 1: 프로젝트 생성 요청

**자연어 명령 예시:**
```
"AI 도메인에 my-chatbot이라는 새 Next.js 프로젝트를 만들어줘"
```

```
"새로운 Express API 서버 프로젝트를 n8n 도메인에 추가하고 싶어"
```

```
"home-portfolio라는 웹 프로젝트를 생성해줘. Next.js + Tailwind CSS로"
```

### Step 2: 프로젝트 초기화

**Claude가 수행하는 작업:**
1. 프로젝트 디렉토리 생성
2. 기본 파일 구조 설정
3. package.json 초기화
4. 필요한 의존성 설치

**직접 생성을 원할 경우:**
```
"my-chatbot 프로젝트 폴더만 만들어줘. 나머지는 내가 할게"
```

### Step 3: 포트 등록

**명령어:**
```
/port register 3002
```

또는 자동 할당:
```
/port register
```

**확인:**
```
/port list
```

**예상 출력:**
```markdown
## 등록된 개발 포트

| 포트 | 프로젝트 | 경로 | 타입 |
|------|----------|------|------|
| 3000 | home | /data/.../web/home | nextjs |
| 3001 | home-krdn | /data/.../web/home-krdn | nextjs |
| 3002 | my-chatbot | /data/.../ai/my-chatbot | nextjs |

다음 사용 가능 포트: 3003
```

### Step 4: 문서 자동 생성

**명령어:**
```
/doc generate my-chatbot
```

**Claude가 수행하는 작업:**
1. package.json 분석
2. 디렉토리 구조 파악
3. CLAUDE.md 자동 생성
4. 기술 스택, 명령어, 환경 변수 정리

### Step 5: 프레임워크에 등록

**자연어 명령:**
```
"my-chatbot을 AI 도메인 프로젝트로 등록해줘"
```

**Claude가 수행하는 작업:**
1. `~/.claude/knowledge/box/projects.json` 업데이트
2. `~/.claude/agents/domain/ai-manager.md` 업데이트
3. 프로젝트 경로, 타입, 명령어 등록

### Step 6: 개발 서버 시작

**명령어:**
```
/port start
```

또는:
```
"my-chatbot 개발 서버 시작해줘"
```

---

## 시나리오 B: 기존 프로젝트 연결

### Step 1: 프로젝트 분석 및 문서 생성

**명령어:**
```
/doc generate /path/to/existing-project
```

또는 자연어:
```
"/data/home-data/projects/web/my-existing-app 프로젝트를 분석해서 CLAUDE.md 만들어줘"
```

### Step 2: 도메인 결정 및 등록

**자연어 명령:**
```
"my-existing-app을 Web 도메인에 등록해줘"
```

**상세 정보 제공:**
```
"my-existing-app 프로젝트를 등록해줘.
- 경로: /data/home-data/projects/web/my-existing-app
- 타입: Next.js
- 포트: 3003
- 기술 스택: Next.js, TypeScript, Prisma"
```

### Step 3: 포트 등록

```
/port register 3003
```

### Step 4: 검증

```
"프로젝트 목록 보여줘"
```

또는:
```
/orchestrate
```

---

## 실전 예시: 처음부터 끝까지

### 예시 1: AI 챗봇 프로젝트 생성

```
👤 User: "Claude API를 사용하는 AI 챗봇 프로젝트를 만들어줘.
         Next.js로 하고 이름은 my-ai-chatbot으로 해줘."

🤖 Claude:
1. 프로젝트 디렉토리 생성: /data/home-data/projects/ai/my-ai-chatbot
2. Next.js 프로젝트 초기화
3. Claude API 연동 코드 추가
4. CLAUDE.md 생성
5. projects.json에 등록
6. ai-manager.md 업데이트

👤 User: "/port register 3005"

🤖 Claude: ✅ my-ai-chatbot 프로젝트에 포트 3005 등록 완료

👤 User: "/port start"

🤖 Claude: ✅ 개발 서버 시작: http://localhost:3005

👤 User: "프로젝트 상태 보여줘"

🤖 Claude:
## 프로젝트 현황

### AI 도메인
| 프로젝트 | 상태 | 포트 |
|---------|------|-----|
| claude-code-auto | active | - |
| ai-note-taking | active | 3100 |
| my-ai-chatbot | development | 3005 |
```

### 예시 2: Docker 서비스 추가

```
👤 User: "새로운 PostgreSQL + Redis 서비스를 Docker로 만들어서
         n8n 도메인에 추가해줘. 이름은 my-db-service"

🤖 Claude:
1. /home/gon/my-db-service 디렉토리 생성
2. docker-compose.yml 생성 (PostgreSQL + Redis)
3. .env.example 생성
4. CLAUDE.md 생성
5. projects.json에 등록
6. n8n-manager.md 업데이트

👤 User: "my-db-service 시작해줘"

🤖 Claude:
$ docker compose up -d
✅ PostgreSQL: localhost:5432
✅ Redis: localhost:6379
```

### 예시 3: 기존 프로젝트 연결

```
👤 User: "/doc generate /home/gon/my-old-project"

🤖 Claude:
프로젝트 분석 완료!
- 타입: Express.js API
- 기술 스택: Express, TypeScript, PostgreSQL
- CLAUDE.md 생성 완료

👤 User: "이 프로젝트를 AI 도메인에 등록해줘"

🤖 Claude:
✅ projects.json 업데이트 완료
✅ ai-manager.md 업데이트 완료

👤 User: "/port register 4000"

🤖 Claude: ✅ my-old-project에 포트 4000 등록 완료

👤 User: "프로젝트 목록 보여줘"

🤖 Claude:
## AI 도메인
| 프로젝트 | 경로 | 타입 | 상태 |
|---------|------|------|------|
| claude-code-auto | /data/.../claude-code-auto | npm-package | active |
| ai-note-taking | /data/.../ai-note-taking | nextjs | active |
| my-old-project | /home/gon/my-old-project | express | development |
```

---

## 명령어 레퍼런스

### 프로젝트 관리 (자연어)

| 명령어/요청 | 설명 |
|------------|------|
| `"새 프로젝트 만들어줘"` | 프로젝트 생성 대화 시작 |
| `"[프로젝트]를 [도메인]에 등록해줘"` | 프레임워크에 프로젝트 등록 |
| `"프로젝트 목록 보여줘"` | 전체 프로젝트 현황 |
| `"[도메인] 프로젝트 상태 확인해줘"` | 특정 도메인 상태 |
| `"[프로젝트] 정보 보여줘"` | 프로젝트 상세 정보 |

### 오케스트레이터

| 명령어 | 설명 |
|--------|------|
| `/orchestrate` | 오케스트레이터 호출 |
| `"전체 프로젝트 빌드해줘"` | 모든 프로젝트 빌드 |
| `"전체 배포해줘"` | 모든 프로젝트 배포 |

### 문서화 (/doc)

| 명령어 | 설명 |
|--------|------|
| `/doc generate [project]` | CLAUDE.md 자동 생성 |
| `/doc update` | 변경사항 기반 문서 업데이트 |
| `/doc adr "제목"` | 의사결정 기록(ADR) 생성 |
| `/doc learn "주제"` | 학습 내용 기록 |
| `/doc search "키워드"` | 지식 저장소 검색 |
| `/doc share "주제"` | 공유 지식으로 등록 |

### 포트 관리 (/port)

| 명령어 | 설명 |
|--------|------|
| `/port` 또는 `/port list` | 등록된 포트 목록 |
| `/port register [포트]` | 포트 등록 (자동 할당 가능) |
| `/port start` | 등록된 포트로 개발 서버 시작 |
| `/port free` | 포트 등록 해제 |
| `/port check` | 사용 중인 포트 확인 |

### 배포 (/deploy)

| 명령어 | 설명 |
|--------|------|
| `/deploy [project]` | 프로덕션 배포 |
| `/deploy all` | 전체 프로젝트 배포 |
| `/deploy [project] --env staging` | 환경별 배포 |
| `/deploy preview [project]` | 프리뷰 배포 (Vercel) |
| `/deploy rollback [project]` | 이전 버전으로 롤백 |
| `/deploy status` | 배포 상태 확인 |
| `/deploy history [project]` | 배포 이력 조회 |

### 개발 작업 (자연어)

| 요청 | 설명 |
|------|------|
| `"[프로젝트] 빌드해줘"` | 빌드 실행 |
| `"[프로젝트] 테스트해줘"` | 테스트 실행 |
| `"[프로젝트] 개발 서버 시작해줘"` | 개발 서버 시작 |
| `"[프로젝트] 린트 검사해줘"` | 린트 실행 |
| `"[프로젝트] 의존성 설치해줘"` | npm install 실행 |

---

## 권장 워크플로우

### 새 프로젝트 Quick Start

```
1️⃣ "AI 도메인에 my-project라는 Next.js 프로젝트 만들어줘"
    ↓
2️⃣ /port register
    ↓
3️⃣ /doc generate my-project
    ↓
4️⃣ /port start
    ↓
5️⃣ 개발 진행...
    ↓
6️⃣ /deploy my-project
```

### 기존 프로젝트 연결 Quick Start

```
1️⃣ /doc generate /path/to/project
    ↓
2️⃣ "이 프로젝트를 [도메인]에 등록해줘"
    ↓
3️⃣ /port register [포트]
    ↓
4️⃣ "프로젝트 목록 보여줘" (검증)
```

### 개발 → 배포 플로우

```
1️⃣ /port start                    # 개발 서버 시작
    ↓
2️⃣ 코드 작성 및 테스트
    ↓
3️⃣ "[프로젝트] 빌드해줘"           # 빌드 확인
    ↓
4️⃣ /doc update                    # 문서 업데이트
    ↓
5️⃣ /deploy preview [project]      # 프리뷰 배포
    ↓
6️⃣ /deploy [project]              # 프로덕션 배포
```

### 문제 해결 → 지식 축적 플로우

```
1️⃣ 문제 발생 및 해결
    ↓
2️⃣ /doc learn "해결 방법"         # 학습 내용 기록
    ↓
3️⃣ /doc adr "의사결정 사항"       # 중요 결정 기록
    ↓
4️⃣ /doc share "재사용 패턴"       # 공유 지식 등록
```

---

## 도메인별 프로젝트 유형

### AI 도메인 (ai-manager)
| 프로젝트 유형 | 예시 |
|-------------|------|
| Claude API 서비스 | 챗봇, 요약기, 번역기 |
| ML/AI 애플리케이션 | 이미지 분석, 추천 시스템 |
| AI 도구 | 코드 생성기, 문서 분석기 |

### N8N 도메인 (n8n-manager)
| 프로젝트 유형 | 예시 |
|-------------|------|
| Docker 서비스 | 데이터베이스, 캐시, 큐 |
| 자동화 워크플로우 | n8n, 스케줄러 |
| 백엔드 API | Express, FastAPI |

### Web 도메인 (web-manager)
| 프로젝트 유형 | 예시 |
|-------------|------|
| 프론트엔드 | Next.js, React, Vue |
| 포트폴리오 | 개인 웹사이트 |
| 대시보드 | 관리자 패널, 모니터링 |

---

## 자주 묻는 질문

### Q: 프로젝트를 다른 도메인으로 옮기고 싶어요
```
"[프로젝트]를 [현재 도메인]에서 [새 도메인]으로 이동해줘"
```

### Q: 프로젝트를 삭제하고 싶어요
```
"[프로젝트]를 프레임워크에서 제거해줘"
```
(실제 파일은 삭제되지 않고 등록만 해제됨)

### Q: 프로젝트 정보를 수정하고 싶어요
```
"[프로젝트]의 상태를 production으로 변경해줘"
"[프로젝트]의 포트를 3005로 변경해줘"
```

### Q: 여러 프로젝트를 한 번에 빌드하고 싶어요
```
"AI 프로젝트들 모두 빌드해줘"
"전체 프로젝트 빌드해줘"
```

---

## 관련 문서

- [[Framework-사용-가이드]] - 프레임워크 개요
- [[Framework-사용-가이드-상세]] - 프로젝트 연결 상세 가이드
- [[트리-구조-에이전트-시스템]] - 시스템 아키텍처
- [[Orchestrator-Agent]] - 오케스트레이터 상세
- [[AI-Manager-Agent]] - AI 도메인 에이전트
- [[N8N-Manager-Agent]] - N8N 도메인 에이전트
- [[Web-Manager-Agent]] - Web 도메인 에이전트
- [[Auto-Doc-Skill]] - 자동 문서화 스킬
- [[Port-Manager-Skill]] - 포트 관리 스킬
- [[Deploy-Manager-Skill]] - 배포 관리 스킬
