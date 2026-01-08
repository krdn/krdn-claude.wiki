# 트리 구조 에이전트 프레임워크 사용 가이드

새 프로젝트를 추가하고 프레임워크를 활용하는 방법을 설명합니다.

## 1. 프레임워크 구조 이해

```
사용자 요청
    │
    ▼
[Orchestrator] ─── projects.json 참조
    │
    ├── "AI 프로젝트 빌드해줘" ──► [AI Manager]
    ├── "n8n 상태 확인해줘" ────► [N8N Manager]
    └── "웹 배포해줘" ──────────► [Web Manager]
    │
    ▼
[결과 취합 및 보고]
```

### 핵심 원리

| 원리 | 설명 |
|------|------|
| **중앙 집중식 프로젝트 맵** | `projects.json`이 모든 프로젝트의 "진실의 원천" |
| **도메인별 전문화** | 각 에이전트가 특정 도메인만 담당 |
| **위임 패턴** | Orchestrator → Domain Agent → 실제 작업 |

---

## 2. 새 프로젝트 추가하기

### Step 1: 프로젝트 도메인 결정

| 도메인 | 담당 에이전트 | 프로젝트 유형 |
|--------|-------------|-------------|
| **AI** | ai-manager | Claude API, ML, AI 서비스 |
| **N8N** | n8n-manager | 자동화, Docker 서비스 |
| **Web** | web-manager | 프론트엔드, 포트폴리오 |

### Step 2: projects.json에 등록

```bash
# 현재 프로젝트 맵 확인
cat ~/.claude/knowledge/box/projects.json
```

**새 프로젝트 추가 예시** (AI 도메인에 "my-chatbot" 추가):

```json
{
  "domains": {
    "ai": {
      "manager": "ai-manager",
      "projects": [
        {
          "name": "my-chatbot",
          "path": "/data/home-data/projects/ai/my-chatbot",
          "type": "nextjs",
          "status": "development",
          "commands": {
            "dev": "npm run dev",
            "build": "npm run build",
            "test": "npm test",
            "deploy": "vercel --prod"
          },
          "port": 3002,
          "description": "AI 챗봇 웹 애플리케이션"
        }
      ]
    }
  }
}
```

### Step 3: 도메인 에이전트 업데이트

해당 도메인 에이전트 파일에 프로젝트 정보 추가:

```bash
vim ~/.claude/agents/domain/ai-manager.md
```

**추가할 내용**:
```markdown
### my-chatbot

```bash
cd /data/home-data/projects/ai/my-chatbot
npm install        # 의존성 설치
npm run dev        # 개발 서버 (포트: 3002)
npm run build      # 프로덕션 빌드
```

**기술 스택**: Next.js, TypeScript, Claude API
```

### Step 4: 프로젝트에 CLAUDE.md 생성

```bash
# 자동 생성 (auto-doc 스킬 사용)
/doc generate my-chatbot

# 또는 수동 생성
vim /data/home-data/projects/ai/my-chatbot/CLAUDE.md
```

**CLAUDE.md 템플릿**:
```markdown
# my-chatbot

## 개요
AI 기반 챗봇 웹 애플리케이션

## 기술 스택
- Next.js 14
- TypeScript
- Claude API

## 주요 명령어
```bash
npm run dev      # 개발 서버 (localhost:3002)
npm run build    # 프로덕션 빌드
npm test         # 테스트 실행
```

## 환경 변수
- ANTHROPIC_API_KEY: Claude API 키
- DATABASE_URL: DB 연결 문자열
```

---

## 3. 프레임워크 명령어 사용법

### 3.1 오케스트레이터 호출

```
# 전체 프로젝트 상태 확인
"프로젝트 상태 보여줘"
"전체 프로젝트 목록"
"/orchestrate"

# 크로스 도메인 작업
"전체 프로젝트 빌드해줘"
"모든 프로젝트 테스트해줘"
```

### 3.2 특정 도메인 작업

```
# AI 도메인
"AI 프로젝트들 빌드해줘"
"my-chatbot 개발 서버 시작해줘"

# N8N 도메인
"n8n 상태 확인해줘"
"docker-n8n 재시작해줘"

# Web 도메인
"웹 프로젝트 배포해줘"
"home 프리뷰 배포해줘"
```

### 3.3 특정 프로젝트 작업

```
"my-chatbot 빌드해줘"
"my-chatbot 배포해줘"
"/deploy my-chatbot"
"/deploy my-chatbot --env staging"
```

---

## 4. 스킬 연동 방법

### 4.1 배포 (deploy-manager)

```
/deploy my-chatbot              # 프로덕션 배포
/deploy my-chatbot --env staging  # 스테이징 배포
/deploy rollback my-chatbot     # 롤백
```

**자동 수행 작업**:
1. Git 상태 확인
2. 빌드 테스트
3. 배포 실행
4. 헬스체크
5. 결과 기록 (deployments.json)

### 4.2 문서화 (auto-doc)

```
/doc generate my-chatbot    # CLAUDE.md 자동 생성
/doc adr "상태 관리 선택"   # ADR 작성
/doc learn "CORS 해결법"    # 학습 내용 기록
```

### 4.3 시스템 점검 (system-check)

```
/system-check              # 전체 시스템 점검
"시스템 상태 확인해줘"     # 동일
```

### 4.4 컨텍스트 관리 (context-manager)

```
/context save              # 현재 세션 저장
/context restore [id]      # 이전 세션 복원
/context handoff           # 인수인계 문서 생성
```

---

## 5. 실제 워크플로우 예시

### 예시 1: 새 AI 프로젝트 시작

```
1. 사용자: "새 AI 프로젝트 my-chatbot을 추가하고 싶어"

2. Claude 작업:
   a) projects.json에 프로젝트 등록
   b) ai-manager.md에 프로젝트 정보 추가
   c) 프로젝트 디렉토리에 CLAUDE.md 생성
   d) port-manager에 포트 등록

3. 확인: "AI 프로젝트 목록 보여줘"
   → my-chatbot이 목록에 표시됨
```

### 예시 2: 개발 → 배포 플로우

```
1. 개발 서버 시작
   "my-chatbot 개발 서버 시작해줘"

2. 코드 작성 후 리뷰
   [코드 작성] → code-reviewer 자동 호출

3. 테스트
   "my-chatbot 테스트해줘"

4. 배포
   "/deploy my-chatbot"

5. 문제 발생 시 롤백
   "/deploy rollback my-chatbot"
```

### 예시 3: 크로스 도메인 작업

```
1. 사용자: "전체 프로젝트 상태 확인해줘"

2. Orchestrator 동작:
   a) projects.json 로드
   b) 각 도메인 에이전트 병렬 호출
   c) 결과 취합
   d) 통합 보고서 작성
```

---

## 6. 새 도메인 추가하기

### Step 1: 도메인 에이전트 생성

```bash
vim ~/.claude/agents/domain/mobile-manager.md
```

```markdown
---
name: mobile-manager
description: 모바일 프로젝트 도메인 관리자.
model: sonnet
color: purple
---

# Mobile Domain Manager Agent

## 담당 프로젝트
| 프로젝트 | 경로 | 유형 |
|---------|------|------|
| my-app | /data/projects/mobile/my-app | react-native |
```

### Step 2: projects.json에 도메인 추가

```json
{
  "domains": {
    "ai": { ... },
    "n8n": { ... },
    "web": { ... },
    "mobile": {
      "manager": "mobile-manager",
      "projects": [
        {
          "name": "my-app",
          "path": "/data/projects/mobile/my-app",
          "type": "react-native"
        }
      ]
    }
  }
}
```

### Step 3: Orchestrator 업데이트

`~/.claude/agents/orchestrator.md`의 도메인 에이전트 맵에 추가:
```markdown
| Mobile | mobile-manager | my-app |
```

---

## 7. 연결 구조 다이어그램

```
┌─────────────────────────────────────────────────────────┐
│                    사용자 요청                           │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   Orchestrator                          │
│  ┌─────────────────────────────────────────────────┐   │
│  │  1. projects.json 참조                           │   │
│  │  2. 도메인 식별                                  │   │
│  │  3. 적절한 에이전트에 Task 위임                  │   │
│  └─────────────────────────────────────────────────┘   │
└───────────┬─────────────┬─────────────┬─────────────────┘
            │             │             │
            ▼             ▼             ▼
    ┌───────────┐ ┌───────────┐ ┌───────────┐
    │AI Manager │ │N8N Manager│ │Web Manager│
    │  (sonnet) │ │  (sonnet) │ │  (sonnet) │
    └─────┬─────┘ └─────┬─────┘ └─────┬─────┘
          │             │             │
          ▼             ▼             ▼
    ┌───────────┐ ┌───────────┐ ┌───────────┐
    │프로젝트들  │ │프로젝트들  │ │프로젝트들  │
    │CLAUDE.md │ │CLAUDE.md │ │CLAUDE.md │
    └───────────┘ └───────────┘ └───────────┘
          │             │             │
          └─────────────┴─────────────┘
                        │
                        ▼
            ┌─────────────────────┐
            │   공유 스킬들        │
            │  - deploy-manager   │
            │  - system-check     │
            │  - code-reviewer    │
            │  - notify-important │
            └─────────────────────┘
```

---

## 8. 주요 파일 위치 요약

| 파일/디렉토리 | 용도 |
|--------------|------|
| `~/.claude/agents/orchestrator.md` | 루트 오케스트레이터 |
| `~/.claude/agents/domain/*.md` | 도메인 에이전트들 |
| `~/.claude/knowledge/box/projects.json` | **프로젝트 맵 (핵심!)** |
| `~/.claude/knowledge/box/deployments.json` | 배포 이력 |
| `~/.claude/knowledge/box/incidents.json` | 인시던트 로그 |
| `~/.claude/skills/*/SKILL.md` | 스킬 정의 |
| `{프로젝트}/CLAUDE.md` | 프로젝트별 컨텍스트 |

---

## 9. 빠른 참조 명령어

### 프로젝트 관리
| 명령어 | 설명 |
|--------|------|
| `"프로젝트 상태"` | 전체 현황 |
| `"[프로젝트] 빌드해줘"` | 빌드 |
| `"[프로젝트] 테스트해줘"` | 테스트 |
| `/deploy [프로젝트]` | 배포 |

### 시스템 관리
| 명령어 | 설명 |
|--------|------|
| `/system-check` | 시스템 점검 |
| `"시스템 상태 확인"` | 동일 |

### 문서화
| 명령어 | 설명 |
|--------|------|
| `/doc generate [프로젝트]` | 문서 생성 |
| `/doc adr [제목]` | ADR 작성 |

### 컨텍스트
| 명령어 | 설명 |
|--------|------|
| `/context save` | 세션 저장 |
| `/context restore` | 복원 |

---

## 10. 체크리스트: 새 프로젝트 추가

- [ ] 프로젝트 도메인 결정 (AI/N8N/Web/기타)
- [ ] `projects.json`에 프로젝트 정보 추가
- [ ] 도메인 에이전트 파일에 명령어 추가
- [ ] 프로젝트 루트에 `CLAUDE.md` 생성
- [ ] (필요시) `port-manager`에 포트 등록
- [ ] (필요시) `environments.json`에 배포 설정 추가

---

**관련 문서**:
- [[트리-구조-에이전트-시스템]]
- [[Orchestrator-Agent]]
- [[AI-Manager-Agent]]
- [[N8N-Manager-Agent]]
- [[Web-Manager-Agent]]
