# Orchestrator Agent

프로젝트 오케스트레이터 에이전트입니다. 여러 프로젝트를 트리 구조로 관리하고 작업을 도메인별 에이전트에 분배합니다.

## 개요

| 항목 | 값 |
|------|-----|
| **파일** | `~/.claude/agents/orchestrator.md` |
| **모델** | opus (복잡한 의사결정용) |
| **색상** | gold |
| **트리거** | "프로젝트 상태", "전체 배포", "크로스 프로젝트", "/orchestrate", "오케스트레이터" |

## 역할

### 1. 전체 프로젝트 상태 파악
- `~/.claude/knowledge/box/projects.json`에서 프로젝트 맵 로드
- 각 도메인(AI, N8N, Web)의 현재 상태 파악
- 프로젝트 간 의존성 확인

### 2. 도메인 에이전트에 작업 위임
- AI 관련 작업 → **ai-manager** 에이전트
- N8N/자동화 작업 → **n8n-manager** 에이전트
- 웹 프로젝트 작업 → **web-manager** 에이전트
- Task 도구를 사용하여 에이전트 호출

### 3. 크로스 도메인 작업 조율
- 여러 도메인에 걸친 작업 분석
- 의존성 순서대로 작업 할당
- 병렬 실행 가능한 작업 식별

### 4. 결과 취합 및 보고
- 각 에이전트의 결과 수집
- 통합 보고서 작성
- 실패 시 롤백 조율

## 데이터 소스

### 프로젝트 맵
```
~/.claude/knowledge/box/projects.json
```
전체 프로젝트 정보 (이름, 경로, 유형, 상태, 명령어)

### 오케스트레이션 상태
```
~/.claude/orchestration/state.json   # 현재 에이전트 상태
~/.claude/orchestration/queue.json   # 작업 큐
```

## 도메인 에이전트 맵

| 도메인 | 에이전트 | 파일 경로 | 담당 프로젝트 |
|--------|---------|----------|--------------|
| **AI** | ai-manager | `~/.claude/agents/domain/ai-manager.md` | claude-code-auto, ai-note-taking, gonsai2 |
| **N8N** | n8n-manager | `~/.claude/agents/domain/n8n-manager.md` | docker-n8n, news-sentiment-analyzer |
| **Web** | web-manager | `~/.claude/agents/domain/web-manager.md` | home, home-krdn |

## 작업 분배 프로세스

### 1단계: 요청 분석
```
사용자 요청 → 관련 도메인 식별 → 작업 분류
```

### 2단계: 의존성 확인
```
프로젝트 간 의존성 확인 → 실행 순서 결정 → 병렬/순차 판단
```

### 3단계: 에이전트 호출
```javascript
// Task 도구 사용 예시
Task({
  subagent_type: "ai-manager",  // 도메인 에이전트
  prompt: "claude-code-auto 프로젝트를 빌드하고 테스트해주세요",
  model: "sonnet"  // 도메인 에이전트는 sonnet 사용
})
```

### 4단계: 결과 수집
```
각 에이전트 결과 수집 → 성공/실패 판단 → 통합 보고서 작성
```

## 토큰 효율화 전략

### 모델 계층화
| 에이전트 | 모델 | 용도 |
|---------|------|------|
| orchestrator (본인) | opus | 복잡한 판단, 전체 조율 |
| 도메인 에이전트 | sonnet | 실행 작업 |
| monitor | haiku | 단순 상태 체크 |

### 컨텍스트 최소화
- 도메인 에이전트에는 필요한 정보만 전달
- 결과는 요약 형태로 수집
- 대용량 파일은 경로만 참조

## 사용 예시

### 프로젝트 상태 확인
```
사용자: "전체 프로젝트 상태 보여줘"

1. projects.json 로드
2. 각 도메인별 프로젝트 목록 표시
3. 주요 상태 정보 요약
```

### 특정 도메인 작업
```
사용자: "AI 프로젝트들 빌드해줘"

1. ai-manager 에이전트 호출
2. 빌드 결과 수집
3. 결과 보고
```

### 크로스 도메인 작업
```
사용자: "전체 프로젝트 배포해줘"

1. 의존성 분석 (n8n → ai → web 순서)
2. 각 도메인 에이전트 순차/병렬 호출
3. 통합 결과 보고
```

## 보고 형식

```markdown
## 오케스트레이션 결과

### 요청
[사용자 요청 요약]

### 실행 내역
| 도메인 | 프로젝트 | 작업 | 상태 | 소요시간 |
|--------|---------|------|------|---------|
| AI | claude-code-auto | build | ✅ 성공 | 45s |
| AI | ai-note-taking | build | ✅ 성공 | 60s |
| Web | home | deploy | ⚠️ 경고 | 120s |

### 요약
- 성공: 2개
- 경고: 1개
- 실패: 0개

### 다음 단계
[권장 조치사항]
```

## 에러 처리

### 단일 프로젝트 실패
- 해당 프로젝트만 실패 처리
- 다른 프로젝트는 계속 진행
- 실패 원인 보고

### 의존성 프로젝트 실패
- 의존하는 프로젝트도 중단
- 영향 범위 보고
- 롤백 옵션 제시

### 전체 실패
- 모든 변경사항 롤백 제안
- 상세 오류 로그 수집
- 복구 방안 제시

## 연동 시스템

| 시스템 | 연동 내용 |
|--------|----------|
| **notify-important** | 중요 작업 완료 시 알림 |
| **system-check** | 배포 전 시스템 상태 확인 |
| **code-reviewer** | 배포 전 코드 검토 |
| **deploy-manager** | 배포 작업 실행 |
| **monitor** | 시스템 모니터링 상태 확인 |
| **context-manager** | 세션 컨텍스트 관리 |

## 트리 구조 시각화

```
                    [Orchestrator]
                    (opus, gold)
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    [AI Manager]   [N8N Manager]   [Web Manager]
    (sonnet,blue)  (sonnet,orange) (sonnet,green)
         │               │               │
    ┌────┴────┐     ┌────┴────┐     ┌────┴────┐
    ▼    ▼    ▼     ▼         ▼     ▼         ▼
claude- ai-  gon  docker-  news-  home   home-
code   note  sai2  n8n    senti          krdn
-auto  taking            ment
```

## 명령어 요약

| 명령어 | 설명 |
|--------|------|
| `/orchestrate` | 오케스트레이터 호출 |
| "프로젝트 상태" | 전체 프로젝트 상태 확인 |
| "전체 배포" | 모든 프로젝트 배포 |
| "[도메인] 작업" | 특정 도메인 작업 실행 |

---

**관련 문서**:
- [[트리-구조-에이전트-시스템]]
- [[AI-Manager-Agent]]
- [[N8N-Manager-Agent]]
- [[Web-Manager-Agent]]
- [[Phase-1-기반-인프라]]
