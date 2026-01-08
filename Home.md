# krdn-claude Wiki

Claude Code 설정 및 커스터마이징 문서입니다.

## 📚 목차

### 시스템 아키텍처
- [[트리-구조-에이전트-시스템]] - 프로젝트 오케스트레이션 시스템
- [[Framework-사용-가이드]] - 프레임워크 사용법 및 새 프로젝트 추가 방법
- [[Framework-사용-가이드-상세]] - 기존 프로젝트 연결 상세 가이드
- [[Framework-프로젝트-생성-가이드]] - 명령어 레퍼런스 및 실전 예시
- [[예시-AI-챗봇-프로젝트-생성]] - 완전한 프로젝트 생성 튜토리얼
- [[새-OS-설치-가이드]] - 새 서버에 프레임워크 설치하기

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

## 🏗️ 현재 구성

```
~/.claude/
├── agents/
│   ├── orchestrator.md      # 프로젝트 오케스트레이터
│   ├── monitor.md           # 시스템 모니터링
│   ├── code-reviewer.md     # 코드 리뷰어
│   └── domain/              # 도메인 에이전트
│       ├── ai-manager.md    # AI 도메인
│       ├── n8n-manager.md   # N8N 도메인
│       └── web-manager.md   # Web 도메인
├── orchestration/           # 오케스트레이션 상태
│   ├── state.json           # 에이전트 상태
│   └── queue.json           # 작업 큐
├── skills/
│   ├── context-manager/     # 컨텍스트 관리
│   ├── deploy-manager/      # 배포 자동화
│   │   ├── scripts/         # 배포/롤백 스크립트
│   │   └── config/          # 환경별 설정
│   ├── system-check/        # 시스템 점검
│   ├── auto-doc/            # 자동 문서화
│   ├── notify-important/    # 알림
│   ├── port-manager/        # 포트 관리
│   ├── interview/           # 인터뷰
│   └── prompt-assistant/    # 프롬프트 개선
├── knowledge/
│   ├── box/                 # 중앙 지식 저장소
│   │   ├── projects.json    # 프로젝트 맵
│   │   ├── deployments.json # 배포 이력
│   │   ├── incidents.json   # 인시던트 로그
│   │   ├── decisions.json   # ADR (의사결정 기록)
│   │   ├── learnings.json   # 학습 내용
│   │   └── shared/          # 공유 지식
│   ├── contexts/            # 세션 컨텍스트
│   └── handoffs/            # 인수인계 문서
└── plugins/
    └── (4개 플러그인 설치됨)
```

---

**마지막 업데이트**: 2026-01-09
