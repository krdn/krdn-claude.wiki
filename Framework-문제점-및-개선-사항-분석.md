# krdn-claude 프레임워크 문제점 및 개선 사항 분석

> **분석일**: 2026-01-09
> **버전**: v2.3.0
> **관련 이슈**: [#7](https://github.com/krdn/krdn-claude/issues/7)

---

## 개요

krdn-claude 프레임워크의 심층 분석을 통해 발견된 문제점들과 개선 제안 사항을 정리한 문서입니다. **"문서화된 것"과 "실제 구현된 것"의 차이**를 식별하고, 기술 부채를 해소하기 위한 로드맵을 제공합니다.

---

## 1. 심각한 문제점 (Critical Issues)

### CRIT-001: gonsai2 도메인 불일치

| 항목 | 내용 |
|------|------|
| **심각도** | 🔴 Critical |
| **위치** | `projects.json` vs `ai-manager.md` |
| **문제** | projects.json에서는 **N8N 도메인**, ai-manager.md에서는 **AI 도메인**에 포함 |
| **영향** | 오케스트레이터가 gonsai2 작업 요청 시 어느 에이전트를 호출할지 혼란 발생 |

**현재 상태:**
```
# projects.json
domains.n8n.projects: ["docker-n8n", "news-sentiment-analyzer", "gonsai2"]

# ai-manager.md
담당 프로젝트: claude-code-auto, ai-note-taking, gonsai2  ← 불일치!
```

**권장 조치:**
```bash
# 방법 1: ai-manager.md에서 gonsai2 제거
# 방법 2: projects.json에서 gonsai2를 AI 도메인으로 이동
```

---

### CRIT-002: system-check scripts 디렉토리 누락

| 항목 | 내용 |
|------|------|
| **심각도** | 🔴 Critical |
| **위치** | `skills/system-check/` |
| **문제** | SKILL.md에서 `scripts/quick-check.sh`, `security-check.sh`를 참조하지만 실제 파일 없음 |
| **영향** | cron 자동화 설정 불가, 정기 점검 실행 불가 |

**SKILL.md에서 참조하는 스크립트:**
```bash
# 문서에 명시되어 있지만 존재하지 않음
~/.claude/skills/system-check/scripts/quick-check.sh
~/.claude/skills/system-check/scripts/security-check.sh
```

**실제 디렉토리 상태:**
```
skills/system-check/
└── SKILL.md (스크립트 파일 없음!)
```

**권장 조치:**
1. `scripts/` 디렉토리 생성
2. `quick-check.sh` - CPU, 메모리, 디스크 점검 스크립트 작성
3. `security-check.sh` - 보안 점검 스크립트 작성
4. cron 설정 적용

---

### CRIT-003: 지식 저장소 미활용

| 항목 | 내용 |
|------|------|
| **심각도** | 🔴 Critical |
| **위치** | `knowledge/box/` |
| **문제** | deployments.json (0개), incidents.json (0개), contexts/ (빈 디렉토리) |
| **영향** | 지식 축적 안됨, 회고/분석 불가, 패턴 학습 불가 |

**현재 상태:**
| 파일/디렉토리 | 상태 | 문제 |
|--------------|------|------|
| `deployments.json` | **0개 기록** | 프로덕션 서비스 2개 있는데 배포 이력 없음 |
| `incidents.json` | **0개 기록** | 시스템 장애 이력이 없음 |
| `contexts/` | **빈 디렉토리** | /context save 사용 이력 없음 |
| `handoffs/` | **빈 디렉토리** | 인수인계 문서 없음 |

**권장 조치:**
```markdown
## 자동 기록 트리거 구현
1. /deploy 실행 후 → deployments.json 자동 추가
2. 에러 발생 시 → incidents.json 자동 추가
3. 세션 종료 시 → contexts/ 자동 저장 (옵션)
```

---

## 2. 주의 필요 문제점 (Warning Issues)

### WARN-001: 자동화 인프라 미구현

| 항목 | 내용 |
|------|------|
| **심각도** | 🟡 Warning |
| **문제** | cron 설정이 문서화되어 있지만 실행할 스크립트가 없음 |

**문서화된 cron 설정:**
```bash
# system-check SKILL.md에 명시됨
*/5 * * * * /home/gon/.claude/skills/system-check/scripts/quick-check.sh
0 * * * * /home/gon/.claude/skills/system-check/scripts/security-check.sh
```

**권장 조치:** 실제 스크립트 생성 후 cron 설정

---

### WARN-002: 알림 채널 제한

| 항목 | 내용 |
|------|------|
| **심각도** | 🟡 Warning |
| **문제** | Email만 구현됨, Telegram/Slack 미구현 |

**현재 상태:**
| 채널 | 구현 | 상태 |
|------|------|------|
| Email (msmtp) | ✅ | 설정됨 |
| Telegram | ❌ | 미구현 |
| Slack | ❌ | 미구현 |

**incidents.json의 alert_config:**
```json
"channels": {
  "critical": ["email", "telegram"],  // telegram 미구현!
  "warning": ["email"],
  "info": ["log"]
}
```

**권장 조치:** Telegram 봇 연동 구현

---

### WARN-003: 개발 포트 충돌

| 항목 | 내용 |
|------|------|
| **심각도** | 🟡 Warning |
| **문제** | ai-note-taking과 home 모두 dev 포트 3000 사용 |

**environments.json 분석:**
| 프로젝트 | dev 포트 | 충돌 위험 |
|---------|---------|----------|
| ai-note-taking | 3000 | ⚠️ home과 동일 |
| home | 3000 | ⚠️ ai-note-taking과 동일 |
| home-krdn | 3001 | - |
| gonsai2 | 3002 | - |

**권장 조치:**
```json
// environments.json 수정 제안
{
  "ai-note-taking": { "dev": { "port": 3003 } },
  "home": { "dev": { "port": 3000 } }
}
```

---

### WARN-004: 배포 스크립트 검증 부재

| 항목 | 내용 |
|------|------|
| **심각도** | 🟡 Warning |
| **문제** | deploy.sh, rollback.sh 존재하지만 테스트/검증 메커니즘 없음 |

**deploy-manager/scripts/ 상태:**
```
scripts/
├── deploy.sh      # 7.9KB - 존재
├── healthcheck.sh # 7.8KB - 존재
└── rollback.sh    # 6.3KB - 존재
```

**권장 조치:**
- `--dry-run` 옵션 추가
- 테스트 스크립트 작성
- 배포 전 자동 검증

---

## 3. 개선 제안 (Enhancement Suggestions)

### 3.1 신규 스킬 제안

#### dependency-manager 스킬

```markdown
## 명령어
/deps check              # 의존성 보안 취약점 검사
/deps update [project]   # 의존성 업데이트
/deps outdated           # 오래된 패키지 목록

## 구현 내용
- npm audit, npm outdated 자동화
- 보안 취약점 알림
- 업데이트 일괄 적용
```

#### version-manager 스킬

```markdown
## 명령어
/version bump [major|minor|patch]  # 버전 업
/version changelog                  # CHANGELOG 생성
/version tag                        # Git 태그 생성

## 구현 내용
- 시맨틱 버저닝 자동화
- conventional-changelog 연동
- Git 태그 자동 생성/푸시
```

#### backup-manager 스킬

```markdown
## 명령어
/backup verify [project]   # 백업 검증
/backup restore [id]       # 백업 복원
/backup list               # 백업 목록

## 구현 내용
- 백업 파일 무결성 검증
- 복원 시뮬레이션
- 백업 현황 대시보드
```

#### dashboard 스킬

```markdown
## 명령어
/dashboard              # 전체 프로젝트 상태 한눈에
/dashboard deployments  # 최근 배포 현황
/dashboard incidents    # 인시던트 통계

## 구현 내용
- 실시간 프로젝트 상태
- 배포 통계 시각화
- 인시던트 트렌드 분석
```

---

### 3.2 신규 기능 제안

#### /framework validate 명령

```bash
# 기능
- projects.json과 에이전트 파일 일치 검증
- 포트 충돌 검사
- 경로 존재 여부 확인
- JSON 스키마 검증

# 출력 예시
✅ projects.json 스키마 유효
✅ 모든 프로젝트 경로 존재
⚠️ 포트 충돌 발견: ai-note-taking(3000) ↔ home(3000)
❌ gonsai2 도메인 불일치: projects.json(n8n) ≠ ai-manager.md(ai)
```

#### 자동 기록 트리거

```markdown
## 트리거 조건 → 자동 기록
- 배포 완료 → deployments.json 자동 추가
- 에러 발생 → incidents.json 자동 추가
- 세션 종료 → contexts/ 자동 저장 (옵션)
- 결정 사항 → decisions.json 자동 추가
```

#### GitHub Actions 연동

```markdown
## 기능
- CI/CD 파이프라인 상태 통합 조회
- 빌드 실패 알림
- PR 자동 리뷰 연동
```

---

## 4. 우선순위별 조치 항목

| # | 조치 | 중요도 | 난이도 | 예상 시간 |
|---|------|--------|--------|----------|
| 1 | gonsai2 도메인 정리 (하나로 통일) | 🔴 Critical | 쉬움 | 10분 |
| 2 | system-check scripts 디렉토리 생성 | 🔴 Critical | 중간 | 1시간 |
| 3 | 기존 배포 이력 deployments.json에 추가 | 🟡 중요 | 쉬움 | 30분 |
| 4 | 개발 포트 충돌 해결 (environments.json) | 🟡 중요 | 쉬움 | 15분 |
| 5 | /framework validate 명령 추가 | 🟢 개선 | 중간 | 2시간 |
| 6 | Telegram 알림 구현 | 🟢 개선 | 중간 | 2시간 |
| 7 | dependency-manager 스킬 추가 | 🟢 개선 | 높음 | 4시간 |

---

## 5. 로드맵

### Phase 1: 기술 부채 해소 (1-2일)

- [ ] CRIT-001: gonsai2 도메인 정리
- [ ] CRIT-002: system-check scripts 생성
- [ ] WARN-003: 포트 충돌 해결

### Phase 2: 데이터 축적 시작 (3-5일)

- [ ] CRIT-003: 자동 기록 트리거 구현
- [ ] 기존 배포 이력 소급 입력
- [ ] /framework validate 명령 추가

### Phase 3: 기능 확장 (1-2주)

- [ ] dependency-manager 스킬
- [ ] version-manager 스킬
- [ ] Telegram 알림 연동

### Phase 4: 고도화 (2-4주)

- [ ] backup-manager 스킬
- [ ] dashboard 스킬
- [ ] GitHub Actions 연동

---

## 관련 문서

- [[Framework-상세-분석]]
- [[트리-구조-에이전트-시스템]]
- [[디렉토리-구조-분석]]
- [[Framework-사용-가이드]]

---

## 관련 이슈

- [#7 - krdn-claude 프레임워크 심층 분석](https://github.com/krdn/krdn-claude/issues/7)
