# krdn-claude Wiki

Claude Code 설정 및 커스터마이징 문서입니다.

## 📚 목차

### 시스템 아키텍처
- [[트리-구조-에이전트-시스템]] - 프로젝트 오케스트레이션 시스템
- [[디렉토리-구조-분석]] - CLI 원본 vs 프레임워크 추가 디렉토리 구분
- [[Framework-사용-가이드]] - 프레임워크 사용법 및 새 프로젝트 추가 방법
- [[Framework-사용-가이드-상세]] - 기존 프로젝트 연결 상세 가이드
- [[Framework-프로젝트-생성-가이드]] - 명령어 레퍼런스 및 실전 예시
- [[예시-AI-챗봇-프로젝트-생성]] - 완전한 프로젝트 생성 튜토리얼
- [[새-OS-설치-가이드]] - 새 서버에 프레임워크 설치하기
- [[설정-일괄-적용-가이드]] - 여러 시스템/프로젝트/팀에 설정 배포
- [[Windows-설정-가이드]] - Windows에서 Ubuntu와 동일한 환경 구성
- [[설정-동기화-가이드]] - Ubuntu ↔ Windows 간 설정 동기화

### 에이전트
- [[Orchestrator-Agent]] - 프로젝트 오케스트레이터
- [[AI-Manager-Agent]] - AI 도메인 관리자
- [[N8N-Manager-Agent]] - N8N 도메인 관리자
- [[Web-Manager-Agent]] - Web 도메인 관리자
- [[Monitor-Agent]] - 시스템 모니터링 에이전트
- [[Code-Reviewer-Agent]] - 코드 리뷰 에이전트

### 스킬
- [[Context-Manager-Skill]] - 세션 컨텍스트 관리
- [[Deploy-Manager-Skill]] - 배포 자동화
- [[System-Check-Skill]] - 시스템 점검
- [[Auto-Doc-Skill]] - 자동 문서화
- [[Notify-Important-Skill]] - 알림 시스템
- [[Port-Manager-Skill]] - 포트 관리

### 구현 로드맵
- [[Phase-1-기반-인프라]] ✅ 완료
- [[Phase-2-도메인-에이전트]] ✅ 완료
- [[Phase-3-CICD]] ✅ 완료
- [[Phase-4-모니터링]] ✅ 완료
- [[Phase-5-문서화]] ✅ 완료

---

## 🏗️ 현재 구성 (심볼릭 링크 구조)

```
~/.claude/
│
├── [CLI 원본 - Anthropic 관리]
│   ├── cache/, debug/, file-history/
│   ├── plugins/, projects/, todos/
│   └── settings.json, .credentials.json
│
├── [프레임워크 저장소]
│   └── frameworks/
│       └── krdn-claude/           # 실제 파일 위치
│           ├── framework.json     # 매니페스트
│           ├── agents/
│           ├── skills/
│           ├── knowledge/
│           ├── rules/
│           └── orchestration/
│
└── [심볼릭 링크 - 프레임워크 연결]
    ├── agents → frameworks/krdn-claude/agents
    ├── knowledge → frameworks/krdn-claude/knowledge
    ├── rules → frameworks/krdn-claude/rules
    ├── orchestration → frameworks/krdn-claude/orchestration
    ├── commands → frameworks/krdn-claude/commands
    └── skills/
        ├── framework-manager/     # 실제 디렉토리 (유지)
        ├── auto-doc → frameworks/krdn-claude/skills/auto-doc
        ├── context-manager → ...
        ├── deploy-manager → ...
        └── ... (8개 스킬 링크)
```

### 프레임워크 관리 명령어

| 명령어 | 설명 |
|--------|------|
| `/framework list` | 설치된 프레임워크 목록 |
| `/framework status` | 활성 프레임워크 상태 |
| `/framework enable [name]` | 프레임워크 활성화 |
| `/framework disable [name]` | 프레임워크 비활성화 |

---

**마지막 업데이트**: 2026-01-10
