# Phase 4: 모니터링 및 자동 복구

트리 구조 에이전트 시스템의 **모니터링 및 자동 복구** 구현 단계입니다.

## 상태: ✅ 완료

**완료일**: 2026-01-08

## 구현 내용

### 1. System-Check 스킬 확장

**파일**: `~/.claude/skills/system-check/SKILL.md`

**추가된 기능**:

| 단계 | 기능 | 설명 |
|------|------|------|
| 4단계 | 예측적 모니터링 | 트렌드 분석, 포화 예측 |
| 5단계 | 자동 복구 | SWAP, Docker, SSL 자동 복구 |
| 6단계 | 인시던트 로그 | incidents.json 기록 |
| 7단계 | 프로젝트 헬스체크 | n8n, news-analyzer 등 |

### 2. Monitor 에이전트

**파일**: `~/.claude/agents/monitor.md`

**특징**:
- **모델**: haiku (비용 효율)
- **색상**: red (경고 표시)
- **역할**: 실시간 모니터링, 이상 감지, 자동 복구

**모니터링 대상**:

| 지표 | 경고 | 위험 | 모니터링 명령 |
|------|------|------|-------------|
| CPU | 70% | 90% | `uptime`, `top -bn1` |
| 메모리 | 70% | 85% | `free -h` |
| 디스크 | 70% | 85% | `df -h` |
| SWAP | 50% | 80% | `free -h` |

**프로덕션 서비스**:

| 서비스 | URL | 헬스체크 |
|--------|-----|---------|
| docker-n8n | localhost:5678 | `/healthz` |
| news-sentiment | localhost:3010 | `/_stcore/health` |

### 3. 인시던트 로그 시스템

**파일**: `~/.claude/knowledge/box/incidents.json`

**인시던트 구조**:
```json
{
  "id": "inc-20260108-001",
  "timestamp": "2026-01-08T12:00:00Z",
  "severity": "critical|warning|info",
  "category": "disk|memory|cpu|service|security|network",
  "service": "docker-n8n|system|nginx",
  "description": "문제 설명",
  "metrics": {
    "value": 95,
    "threshold": 90,
    "unit": "%"
  },
  "auto_recovered": true,
  "recovery_action": "수행된 복구 조치",
  "resolved_at": "2026-01-08T12:05:00Z",
  "notified": true
}
```

### 4. 자동 복구 매트릭스

| 문제 | 자동 복구 | 조건 | 알림 |
|------|----------|------|------|
| SWAP 과다 | ✅ 자동 | >80% | 복구 후 |
| Docker unhealthy | ⚠️ 확인 후 | 연속 3회 | 즉시 |
| 디스크 부족 | ✅ 자동 정리 | >85% | 정리 후 |
| 서비스 다운 | ⚠️ 확인 후 | 헬스체크 실패 | 즉시 |
| SSL 만료 임박 | ✅ 자동 | <7일 | 갱신 후 |

## 인시던트 처리 흐름

```
[이상 감지]
    ↓
[심각도 판단]
    ├─ Critical → 즉시 알림 + 자동 복구 시도
    ├─ Warning → 알림 + 복구 옵션 제시
    └─ Info → 로그 기록만
    ↓
[복구 시도]
    ├─ 성공 → 인시던트 종료 + 결과 알림
    └─ 실패 → 에스컬레이션 + 상세 알림
    ↓
[인시던트 기록]
    → incidents.json에 저장
```

## 알림 채널

| 심각도 | 채널 | 조건 |
|--------|------|------|
| Critical | Email + Telegram | 즉시 |
| Warning | Email | 15분 지속 |
| Info | 로그만 | - |

## 모니터링 주기

| 점검 유형 | 주기 | 설명 |
|----------|------|------|
| Quick Check | 5분 | 핵심 지표만 |
| Service Health | 1분 | 서비스 헬스체크 |
| Full Check | 1시간 | 전체 시스템 점검 |
| Security Check | 6시간 | 보안 점검 |

## 생성된 파일 목록

```
~/.claude/
├── agents/
│   └── monitor.md                    ✅ 신규
├── skills/
│   └── system-check/
│       └── SKILL.md                  ✅ 확장
└── knowledge/
    └── box/
        └── incidents.json            ✅ 신규
```

## 예측적 모니터링

### 예측 알림 임계치

| 지표 | 경고 | 위험 | 예측 기준 |
|------|------|------|----------|
| 디스크 | 70% | 85% | 일일 증가율 × 7일 |
| 메모리 | 70% | 85% | 피크 사용량 추세 |
| CPU | 70% | 90% | 5분 평균 부하 |
| SWAP | 50% | 80% | 메모리 압박 지표 |

### 예측 알림 예시

```markdown
## 예측 경고

### 디스크 공간 부족 예측
- 현재 사용량: 72%
- 일일 증가율: 0.5%
- 예상 포화일: 7일 후

### 권장 조치
1. 불필요한 로그 정리
2. Docker 이미지 정리
3. 오래된 백업 삭제
```

## 연동 시스템

| 시스템 | 연동 내용 |
|--------|----------|
| **system-check** | 상세 점검 실행 |
| **notify-important** | 알림 발송 |
| **orchestrator** | 전체 상태 보고 |
| **n8n-manager** | Docker 서비스 복구 |
| **deploy-manager** | 배포 후 헬스체크 |

## 사용 예시

### 현재 상태 확인
```
사용자: "시스템 상태 확인해줘"

1. 시스템 리소스 확인 (CPU, 메모리, 디스크)
2. 서비스 헬스체크
3. 최근 인시던트 확인
4. 상태 보고서 생성
```

### 문제 발생 시
```
[자동 감지] SWAP 사용량 85%

1. 인시던트 생성
2. 알림 발송
3. 자동 복구 시도 (SWAP 초기화)
4. 결과 확인 및 기록
5. 복구 완료 알림
```

## 다음 단계

[[Phase-5-문서화]]로 진행:
- 자동 문서화 스킬
- 지식 공유 시스템
- ADR 자동 생성

---

**관련 문서**:
- [[트리-구조-에이전트-시스템]]
- [[Phase-3-CICD]]
- [[System-Check-Skill]]
