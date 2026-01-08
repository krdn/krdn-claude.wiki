# Phase 2: 도메인 에이전트

트리 구조 에이전트 시스템의 **도메인별 에이전트** 구현 단계입니다.

## 상태: ✅ 완료

**완료일**: 2026-01-08

## 구현 내용

### 1. 도메인 에이전트 (3개)

| 에이전트 | 파일 | 모델 | 담당 |
|---------|------|------|------|
| **AI Manager** | `domain/ai-manager.md` | sonnet | claude-code-auto, ai-note-taking, gonsai2 |
| **N8N Manager** | `domain/n8n-manager.md` | sonnet | docker-n8n, news-sentiment-analyzer |
| **Web Manager** | `domain/web-manager.md` | sonnet | home, home-krdn |

### 2. 오케스트레이션 상태 관리

**파일**: `~/.claude/orchestration/`

```
orchestration/
├── state.json    # 에이전트 상태, 도메인 헬스
└── queue.json    # 작업 큐, 설정
```

#### state.json 구조
```json
{
  "agent_status": {
    "orchestrator": "idle",
    "ai-manager": "idle",
    "n8n-manager": "idle",
    "web-manager": "idle"
  },
  "domain_health": {
    "ai": { "status": "healthy" },
    "n8n": { "status": "healthy" },
    "web": { "status": "healthy" }
  }
}
```

#### queue.json 구조
```json
{
  "pending": [],
  "in_progress": [],
  "completed": [],
  "failed": [],
  "config": {
    "max_concurrent_tasks": 3,
    "task_timeout_seconds": 300
  }
}
```

## 도메인 에이전트 상세

### AI Manager (ai-manager)
- **색상**: Blue
- **프로젝트**:
  - claude-code-auto (npm-package)
  - ai-note-taking (nextjs)
  - gonsai2 (express)
- **기능**: 빌드, 테스트, 배포, 개발서버

### N8N Manager (n8n-manager)
- **색상**: Orange
- **프로젝트**:
  - docker-n8n (docker-compose, production)
  - news-sentiment-analyzer (docker-compose, production)
- **기능**: 서비스 관리, 백업, 업데이트, 로그 분석

### Web Manager (web-manager)
- **색상**: Green
- **프로젝트**:
  - home (nextjs)
  - home-krdn (nextjs)
- **기능**: 빌드, Vercel 배포, 개발서버

## 생성된 파일 목록

```
~/.claude/
├── agents/
│   ├── orchestrator.md          ✏️ 수정
│   └── domain/
│       ├── ai-manager.md        ✅ 신규
│       ├── n8n-manager.md       ✅ 신규
│       └── web-manager.md       ✅ 신규
└── orchestration/
    ├── state.json               ✅ 신규
    └── queue.json               ✅ 신규
```

## 트리 구조 완성

```
                    [Orchestrator]
                    (opus, gold)
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    [AI Manager]   [N8N Manager]   [Web Manager]
    (sonnet, blue) (sonnet, orange)(sonnet, green)
         │               │               │
    ┌────┴────┐     ┌────┴────┐     ┌────┴────┐
    ▼         ▼     ▼         ▼     ▼         ▼
 claude-   ai-note docker-  news-  home   home-
 code-auto taking  n8n    sentiment       krdn
```

## 검증 방법

### 테스트 1: 도메인 작업 위임
```
입력: "AI 프로젝트 빌드해줘"
예상: 오케스트레이터 → ai-manager → 빌드 실행
```

### 테스트 2: 크로스 도메인 작업
```
입력: "전체 프로젝트 상태 확인해줘"
예상: 모든 도메인 에이전트 호출 → 통합 보고서
```

### 테스트 3: 상태 관리
```
입력: 작업 실행 중 state.json 확인
예상: agent_status 변경 확인
```

## 다음 단계

[[Phase-3-CICD]]로 진행:
- deploy-manager 스킬 생성
- 환경별 배포 자동화
- GitHub Actions 연동
- 롤백 자동화

---

**관련 문서**:
- [[트리-구조-에이전트-시스템]]
- [[Orchestrator-Agent]]
- [[Phase-1-기반-인프라]]
