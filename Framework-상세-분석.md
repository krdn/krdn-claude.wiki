# krdn-claude 프레임워크 상세 분석

> **분석일**: 2026-01-09
> **버전**: v2.3.0
> **관련 이슈**: [#7](https://github.com/krdn/krdn-claude/issues/7)

---

## 개요

krdn-claude는 **트리 구조 에이전트 시스템**으로 AI, N8N, Web 프로젝트를 통합 관리합니다. 이 문서는 프레임워크의 구조, 컴포넌트, 문제점 및 개선 제안을 상세히 분석합니다.

---

## 1. 아키텍처 구조

```
                    ┌─────────────────────┐
                    │   Orchestrator      │ ← opus 모델
                    │   (프로젝트 조율)    │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  AI Manager   │    │  N8N Manager  │    │  Web Manager  │
│   (sonnet)    │    │   (sonnet)    │    │   (sonnet)    │
└───────┬───────┘    └───────┬───────┘    └───────┬───────┘
        │                    │                    │
   ┌────┴────┐          ┌────┼────┐          ┌────┴────┐
   ▼         ▼          ▼    ▼    ▼          ▼         ▼
claude-   ai-note-   docker-  news-  gonsai2  home    home-
code-auto  taking     n8n   sentiment               krdn
```

### 모델 계층화 전략

| 역할 | 모델 | 이유 |
|------|------|------|
| Orchestrator | opus | 복잡한 의사결정, 크로스 도메인 작업 |
| Domain Manager | sonnet | 실제 작업 수행, 균형 잡힌 성능 |
| Monitor | haiku | 단순 상태 체크, 비용 최적화 |

---

## 2. 디렉토리 구조

```
krdn-claude/
├── framework.json          # 프레임워크 메타데이터 및 구성
├── README.md               # 사용 가이드
│
├── agents/                 # 에이전트 정의
│   ├── orchestrator.md     # 루트 오케스트레이터 (opus)
│   ├── monitor.md          # 시스템 모니터링 (haiku)
│   ├── code-reviewer.md    # 코드 리뷰 자동화
│   └── domain/
│       ├── ai-manager.md   # AI 도메인 (sonnet)
│       ├── n8n-manager.md  # N8N 도메인 (sonnet)
│       └── web-manager.md  # Web 도메인 (sonnet)
│
├── skills/                 # 스킬 (명령어)
│   ├── auto-doc/           # /doc - 자동 문서화
│   ├── context-manager/    # /context - 세션 관리
│   ├── deploy-manager/     # /deploy - 배포 관리
│   ├── notify-important/   # 중요 알림
│   ├── port-manager/       # /port - 포트 관리
│   ├── prompt-assistant/   # /prompt - 프롬프트 분석
│   └── system-check/       # /system-check - 시스템 점검
│
├── knowledge/              # 지식 저장소
│   └── box/
│       ├── projects.json   # 프로젝트 맵 (진실의 원천)
│       ├── decisions.json  # ADR 기록
│       ├── learnings.json  # 학습 내용
│       ├── deployments.json # 배포 이력
│       ├── incidents.json  # 인시던트 로그
│       └── index.json      # 크로스 참조 인덱스
│
├── rules/                  # 규칙 파일
│   ├── korean-response.md  # 한국어 응답 규칙
│   ├── framework-conventions.md # 컨벤션
│   └── security.md         # 보안 규칙
│
└── orchestration/          # 오케스트레이션 상태
    ├── state.json          # 에이전트 상태
    └── queue.json          # 작업 큐
```

---

## 3. 핵심 컴포넌트

### 3.1 에이전트 시스템

| 에이전트 | 모델 | 역할 | 담당 프로젝트 |
|---------|------|------|-------------|
| **orchestrator** | opus | 전체 조율, 의사결정 | 모든 도메인 |
| **ai-manager** | sonnet | AI 프로젝트 관리 | claude-code-auto, ai-note-taking |
| **n8n-manager** | sonnet | 자동화 프로젝트 관리 | docker-n8n, news-sentiment-analyzer, gonsai2 |
| **web-manager** | sonnet | 웹 프로젝트 관리 | home, home-krdn |
| **monitor** | haiku | 상태 확인 | 경량 체크, 자동 복구 |
| **code-reviewer** | - | 코드 리뷰 | 배포 전 검토 |

### 3.2 프로젝트 맵

총 **7개 프로젝트**를 3개 도메인으로 관리:

| 도메인 | 프로젝트 | 유형 | 상태 | 우선순위 |
|--------|---------|------|------|---------|
| **AI** | claude-code-auto | npm-package | active | high |
| **AI** | ai-note-taking | nextjs | active | medium |
| **N8N** | docker-n8n | docker-compose | production | **critical** |
| **N8N** | news-sentiment-analyzer | docker-compose | production | high |
| **N8N** | gonsai2 | express | development | medium |
| **Web** | home | nextjs | active | medium |
| **Web** | home-krdn | nextjs | development | low |

### 3.3 스킬 시스템

| 스킬 | 명령어 | 주요 기능 |
|------|--------|----------|
| **deploy-manager** | `/deploy` | 프로젝트별/전체 배포, 롤백, 환경별 배포 |
| **system-check** | `/system-check` | CPU, 메모리, 디스크, 서비스 점검 |
| **port-manager** | `/port` | 개발 포트 등록, 충돌 방지, 서버 시작 |
| **auto-doc** | `/doc` | 자동 문서화, ADR 생성 |
| **context-manager** | `/context` | 세션 저장/복원 |
| **prompt-assistant** | `/prompt` | 프롬프트 분석, 인터뷰 |
| **notify-important** | - | 중요 이벤트 이메일 알림 |

### 3.4 지식 저장소 (Knowledge Box)

| 파일 | 용도 | 설명 |
|------|------|------|
| `projects.json` | 프로젝트 정의 | **진실의 원천** - 모든 프로젝트 정보 |
| `decisions.json` | ADR 기록 | 아키텍처 결정 기록 |
| `learnings.json` | 학습 내용 | 세션별 학습 축적 |
| `deployments.json` | 배포 이력 | 자동 기록 |
| `incidents.json` | 인시던트 로그 | 장애 추적 |
| `index.json` | 크로스 참조 | 전체 연결 |

---

## 4. 작업 흐름

### 4.1 일반적인 배포 흐름

```
사용자 요청: "/deploy ai-note-taking"
       │
       ▼
┌──────────────────┐
│  Orchestrator    │ 1. 요청 분석
│  (opus)          │ 2. 도메인 식별 → AI
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  AI Manager      │ 3. 프로젝트 빌드
│  (sonnet)        │ 4. 테스트 실행
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  deploy-manager  │ 5. 사전 검증
│  (skill)         │ 6. vercel --prod
└────────┬─────────┘ 7. 헬스체크
         │
         ▼
┌──────────────────┐
│  Orchestrator    │ 8. 결과 취합
│  (opus)          │ 9. 사용자 보고
└──────────────────┘
```

### 4.2 크로스 도메인 작업 흐름

```
사용자 요청: "전체 프로젝트 배포해줘"
       │
       ▼
┌──────────────────┐
│  Orchestrator    │ 의존성 분석
│  (opus)          │ N8N → AI → Web 순서 결정
└────────┬─────────┘
         │
    ┌────┼────┐
    ▼    ▼    ▼
  N8N   AI   Web     병렬/순차 실행
Manager Manager Manager
    │    │    │
    └────┼────┘
         ▼
   통합 보고서 작성
```

---

## 5. 주요 명령어

```bash
# 오케스트레이션
/orchestrate                    # 프로젝트 오케스트레이션
"프로젝트 상태 보여줘"

# 배포
/deploy ai-note-taking          # 단일 프로젝트 배포
/deploy all                     # 전체 배포
/deploy rollback ai-note-taking # 롤백

# 시스템
/system-check                   # 시스템 점검
/port list                      # 포트 목록
/port start ai-note-taking      # 개발 서버 시작

# 문서화
/doc                            # 자동 문서화
/context save                   # 세션 저장
```

---

## 6. 발견된 문제점

### 6.1 Critical Issues (3건)

| ID | 문제 | 영향 | 권장 조치 |
|----|------|------|----------|
| CRIT-001 | gonsai2 도메인 불일치 | 오케스트레이터가 잘못된 에이전트 호출 | ai-manager.md에서 제거 |
| CRIT-002 | system-check scripts 누락 | cron 자동화 불가 | scripts 디렉토리 생성 |
| CRIT-003 | 지식 저장소 미활용 | 지식 축적 안됨 | 자동 기록 트리거 구현 |

### 6.2 Warning Issues (4건)

| ID | 문제 | 권장 조치 |
|----|------|----------|
| WARN-001 | 자동화 인프라 미구현 | 스크립트 생성 후 cron 설정 |
| WARN-002 | 알림 채널 제한 (Email만) | Telegram 봇 연동 |
| WARN-003 | 개발 포트 충돌 (3000) | environments.json 포트 분리 |
| WARN-004 | 배포 스크립트 검증 부재 | dry-run 옵션 추가 |

---

## 7. 개선 제안

### 7.1 신규 스킬 제안

| 스킬 | 명령어 | 설명 |
|------|--------|------|
| **dependency-manager** | `/deps check/update/outdated` | 의존성 보안 검사, 업데이트 |
| **version-manager** | `/version bump/changelog/tag` | 시맨틱 버전 관리, CHANGELOG |
| **backup-manager** | `/backup verify/restore/list` | 백업 검증, 복원 |
| **dashboard** | `/dashboard` | 전체 상태 대시보드 |

### 7.2 신규 기능 제안

- `/framework validate` - 설정 검증 도구 (projects.json과 에이전트 일치 검증)
- 자동 기록 트리거 - 배포/인시던트 자동 기록
- GitHub Actions 연동 - CI/CD 상태 통합

---

## 8. 우선순위별 조치 항목

| # | 조치 | 난이도 | 예상 시간 |
|---|------|--------|----------|
| 1 | gonsai2 도메인 정리 | 쉬움 | 10분 |
| 2 | system-check scripts 생성 | 중간 | 1시간 |
| 3 | 기존 배포 이력 추가 | 쉬움 | 30분 |
| 4 | 개발 포트 충돌 해결 | 쉬움 | 15분 |
| 5 | /framework validate 추가 | 중간 | 2시간 |
| 6 | Telegram 알림 구현 | 중간 | 2시간 |
| 7 | dependency-manager 스킬 | 어려움 | 4시간 |

---

## 관련 문서

- [[트리-구조-에이전트-시스템]]
- [[디렉토리-구조-분석]]
- [[Framework-사용-가이드]]
- [[Orchestrator-Agent]]

---

## 관련 이슈

- [#7 - krdn-claude 프레임워크 심층 분석](https://github.com/krdn/krdn-claude/issues/7)
