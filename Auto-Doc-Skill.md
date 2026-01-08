# Auto-Doc Skill

자동 문서화 및 지식 관리 스킬입니다.

## 개요

| 항목 | 값 |
|------|-----|
| **파일** | `~/.claude/skills/auto-doc/SKILL.md` |
| **명령어** | `/doc` |
| **트리거** | "문서화", "ADR 작성", "/doc" |

## 명령어

| 명령어 | 설명 |
|--------|------|
| `/doc generate [project]` | 프로젝트 문서 자동 생성 |
| `/doc update` | 변경 사항 기반 문서 업데이트 |
| `/doc adr [title]` | ADR 생성 |
| `/doc learn [topic]` | 학습 내용 기록 |
| `/doc search [query]` | 지식 저장소 검색 |
| `/doc share [topic]` | 공유 지식으로 등록 |

## 기능

### 1. CLAUDE.md 자동 생성

프로젝트 분석 후 CLAUDE.md 자동 생성:

**분석 대상**:
| 파일 | 추출 정보 |
|------|----------|
| `package.json` | 이름, 스크립트, 의존성 |
| `README.md` | 프로젝트 설명 |
| `tsconfig.json` | TypeScript 설정 |
| `docker-compose.yml` | Docker 구성 |

### 2. ADR (Architecture Decision Records)

**저장 위치**: `~/.claude/knowledge/box/decisions.json`

**ADR 구조**:
```json
{
  "id": "adr-{NNN}",
  "title": "의사결정 제목",
  "status": "accepted|deprecated|superseded",
  "context": "배경",
  "decision": "결정 내용",
  "consequences": {
    "positive": ["장점"],
    "negative": ["단점"]
  },
  "alternatives": [...]
}
```

**ADR 작성 트리거**:
- 아키텍처 변경 시
- 기술 선택 시
- 중요한 의사결정 시

### 3. 학습 내용 관리

**저장 위치**: `~/.claude/knowledge/box/learnings.json`

**학습 카테고리**:
| 카테고리 | 설명 |
|----------|------|
| **pattern** | 코드/디자인 패턴 |
| **bug** | 버그 원인 및 해결책 |
| **optimization** | 성능 최적화 기법 |
| **tool** | 도구/라이브러리 사용법 |
| **concept** | 개념/원리 |

**자동 감지 상황**:
- 새로운 문제 해결 시
- 최적화 적용 시
- 새 라이브러리 사용 시
- 재사용 가능한 패턴 발견 시

### 4. 지식 공유 시스템

**디렉토리**: `~/.claude/knowledge/box/shared/`

```
shared/
├── patterns/           # 재사용 가능한 코드 패턴
├── guides/             # 가이드 문서
├── troubleshooting/    # 문제 해결 가이드
└── templates/          # 템플릿
```

**공유 등록 기준**:
- 2개 이상 프로젝트에서 사용 가능
- 일반화된 해결책
- 문서화할 가치가 있는 인사이트

## 검색

```bash
# 키워드 검색
/doc search "react hook"

# 카테고리 필터
/doc search --category pattern

# 프로젝트 필터
/doc search --project ai-note-taking
```

**검색 대상**:
| 저장소 | 검색 필드 |
|--------|----------|
| `decisions.json` | title, context, decision, tags |
| `learnings.json` | topic, summary, details, tags |
| `shared/` | 파일 내용 전체 |

## 연동 시스템

| 시스템 | 연동 내용 |
|--------|----------|
| **orchestrator** | 프로젝트별 문서 현황 보고 |
| **context-manager** | 세션 컨텍스트에 관련 ADR/학습 포함 |
| **code-reviewer** | 리뷰 시 관련 학습 내용 참조 |
| **deploy-manager** | 배포 시 문서 업데이트 체크 |

## 사용 예시

### ADR 생성
```
사용자: "/doc adr 상태 관리 라이브러리 선택"

1. 컨텍스트 수집
2. 대안 분석 (Redux, Zustand, Jotai 등)
3. ADR 작성 및 저장
4. 관련 프로젝트 연결
```

### 학습 기록
```
사용자: "/doc learn CORS 에러 해결"

1. 문제 상황 요약
2. 해결 방법 문서화
3. learnings.json에 저장
4. 공유 가치 평가 → shared/troubleshooting/에 추가
```

### 문서 생성
```
사용자: "/doc generate ai-note-taking"

1. 프로젝트 분석
2. package.json, tsconfig.json 등 파싱
3. CLAUDE.md 생성
4. 결과 보고
```

## 주의사항

1. **중복 방지**: 유사한 ADR/학습 내용 감지 및 병합 제안
2. **관련성 유지**: 오래된 문서 자동 아카이브 (1년 이상)
3. **민감 정보**: API 키, 비밀번호 등 자동 필터링
4. **버전 관리**: 문서 변경 이력 추적

---

**관련 문서**:
- [[Phase-5-문서화]]
- [[Context-Manager-Skill]]
