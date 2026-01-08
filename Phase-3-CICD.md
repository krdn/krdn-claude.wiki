# Phase 3: CI/CD 및 배포 자동화

트리 구조 에이전트 시스템의 **배포 자동화** 구현 단계입니다.

## 상태: ✅ 완료

**완료일**: 2026-01-08

## 구현 내용

### 1. Deploy Manager 스킬

**파일**: `~/.claude/skills/deploy-manager/SKILL.md`

**명령어**:
| 명령어 | 설명 |
|--------|------|
| `/deploy [project]` | 단일 프로젝트 프로덕션 배포 |
| `/deploy all` | 전체 프로젝트 배포 |
| `/deploy [project] --env [env]` | 환경별 배포 |
| `/deploy preview [project]` | 프리뷰 배포 |
| `/deploy rollback [project]` | 롤백 |
| `/deploy status` | 배포 상태 확인 |

### 2. 배포 스크립트

**위치**: `~/.claude/skills/deploy-manager/scripts/`

| 스크립트 | 기능 |
|---------|------|
| `deploy.sh` | 프로젝트 유형별 자동 배포 |
| `rollback.sh` | 이전 버전으로 롤백 |

### 3. 환경별 배포 설정

**파일**: `~/.claude/skills/deploy-manager/config/environments.json`

| 환경 | 설명 | 자동 배포 | 승인 필요 |
|------|------|----------|----------|
| **dev** | 개발 환경 | ❌ | ❌ |
| **staging** | 스테이징 | ✅ | ❌ |
| **prod** | 프로덕션 | ❌ | ✅ |

### 4. 배포 이력 관리

**파일**: `~/.claude/knowledge/box/deployments.json`

```json
{
  "deployments": [
    {
      "id": "deploy-20260108-001",
      "project": "ai-note-taking",
      "environment": "prod",
      "status": "success",
      "deployed_at": "2026-01-08T12:00:00Z"
    }
  ]
}
```

## 지원 프로젝트 유형

| 유형 | 배포 방법 | 프로젝트 |
|------|----------|---------|
| **nextjs** | Vercel | home, home-krdn, ai-note-taking |
| **npm-package** | npm publish | claude-code-auto |
| **docker-compose** | docker compose | docker-n8n, news-sentiment-analyzer |
| **express** | PM2 | gonsai2 |

## 배포 프로세스

```
1. 사전 검증
   ├── Git 상태 확인 (uncommitted changes)
   ├── 브랜치 확인 (main/master)
   ├── 빌드 테스트
   └── 시스템 상태 확인

2. 배포 실행
   ├── 현재 버전 백업
   ├── 배포 명령 실행
   ├── 헬스체크 수행
   └── 배포 결과 기록

3. 롤백 (실패 시)
   ├── 이전 버전 복원
   ├── 서비스 재시작
   └── 알림 발송
```

## 생성된 파일 목록

```
~/.claude/
├── skills/
│   └── deploy-manager/
│       ├── SKILL.md                    ✅ 신규
│       ├── config/
│       │   └── environments.json       ✅ 신규
│       └── scripts/
│           ├── deploy.sh               ✅ 신규
│           └── rollback.sh             ✅ 신규
└── knowledge/
    └── box/
        └── deployments.json            ✅ 신규
```

## 사용 예시

### 단일 프로젝트 배포
```bash
/deploy ai-note-taking

# 또는 스크립트 직접 실행
~/.claude/skills/deploy-manager/scripts/deploy.sh ai-note-taking prod
```

### 환경별 배포
```bash
/deploy ai-note-taking --env staging
```

### 롤백
```bash
/deploy rollback ai-note-taking

# 또는
~/.claude/skills/deploy-manager/scripts/rollback.sh ai-note-taking
```

## 안전 장치

### 배포 전 체크리스트
- Git status clean
- 올바른 브랜치
- 빌드 성공
- 테스트 통과
- 시스템 리소스 확인

### 자동 롤백 조건
- 헬스체크 3회 연속 실패
- 배포 후 5분 내 에러율 급증
- 리소스 임계치 초과

## 연동 시스템

| 시스템 | 연동 내용 |
|--------|----------|
| **orchestrator** | 전체 배포 시 도메인별 조율 |
| **system-check** | 배포 전 시스템 상태 확인 |
| **notify-important** | 배포 결과 알림 |
| **context-manager** | 배포 컨텍스트 저장 |

## 다음 단계

[[Phase-4-모니터링]]으로 진행:
- 실시간 대시보드
- 이상 감지 및 자동 복구
- 다채널 알림 시스템

---

**관련 문서**:
- [[트리-구조-에이전트-시스템]]
- [[Phase-2-도메인-에이전트]]
