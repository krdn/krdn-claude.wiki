# 새 OS에 프레임워크 설치 가이드

새 Ubuntu Server에 트리 구조 에이전트 프레임워크를 설치하는 완전한 가이드입니다.

## 사전 요구사항

| 항목 | 요구사항 |
|------|---------|
| **OS** | Ubuntu Server 22.04+ |
| **메모리** | 4GB 이상 권장 |
| **저장공간** | 20GB 이상 |
| **네트워크** | 인터넷 연결 필요 |

---

# Phase 1: 기본 환경 설정

## 1.1 시스템 업데이트

```bash
sudo apt update && sudo apt upgrade -y
```

## 1.2 필수 패키지 설치

```bash
sudo apt install -y git curl wget build-essential tree
```

## 1.3 Node.js 설치 (v20 LTS)

```bash
# NVM 설치
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# 터미널 재시작 후
source ~/.bashrc

# Node.js 20 설치
nvm install 20
nvm use 20
nvm alias default 20

# 확인
node --version  # v20.x.x
npm --version   # 10.x.x
```

## 1.4 Docker 설치

```bash
# Docker 공식 GPG 키 추가
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Docker 저장소 추가
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Docker 설치
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 현재 사용자를 docker 그룹에 추가 (sudo 없이 사용)
sudo usermod -aG docker $USER

# 로그아웃 후 다시 로그인 또는
newgrp docker

# 확인
docker --version
docker compose version
```

---

# Phase 2: Claude Code 설정

## 2.1 Claude Code CLI 설치

```bash
# npm으로 설치
npm install -g @anthropic-ai/claude-code

# 확인
claude --version
```

## 2.2 Claude Code 인증

```bash
# 로그인 (브라우저에서 인증)
claude login

# 또는 API 키로 설정
export ANTHROPIC_API_KEY="your-api-key"
```

---

# Phase 3: 프레임워크 설정

## 3.1 GitHub에서 설정 파일 가져오기

```bash
# 임시 디렉토리에 저장소 클론
cd /tmp
git clone https://github.com/krdn/krdn-claude.git
```

## 3.2 ~/.claude 디렉토리 구조 생성

```bash
# 기본 디렉토리 생성
mkdir -p ~/.claude/{agents/domain,skills,knowledge/box/shared,orchestration,plugins}

# 컨텍스트 및 핸드오프 디렉토리
mkdir -p ~/.claude/knowledge/{contexts,handoffs}

# 공유 지식 디렉토리
mkdir -p ~/.claude/knowledge/box/shared/{patterns,guides,troubleshooting,templates}
```

## 3.3 에이전트 파일 복사

```bash
# 오케스트레이터
cp /tmp/krdn-claude/agents/orchestrator.md ~/.claude/agents/

# 도메인 에이전트
cp /tmp/krdn-claude/agents/domain/*.md ~/.claude/agents/domain/

# 모니터 에이전트
cp /tmp/krdn-claude/agents/monitor.md ~/.claude/agents/

# 코드 리뷰어 에이전트
cp /tmp/krdn-claude/agents/code-reviewer.md ~/.claude/agents/
```

## 3.4 스킬 복사

```bash
# 각 스킬 디렉토리 복사
cp -r /tmp/krdn-claude/skills/* ~/.claude/skills/
```

## 3.5 지식 저장소 초기화

```bash
# projects.json (빈 템플릿으로 시작)
cat > ~/.claude/knowledge/box/projects.json << 'EOF'
{
  "version": "1.0.0",
  "last_updated": null,
  "domains": {
    "ai": {
      "name": "AI",
      "description": "AI 및 Claude API 프로젝트",
      "manager": "ai-manager",
      "base_path": "/data/home-data/projects/ai",
      "projects": []
    },
    "n8n": {
      "name": "N8N",
      "description": "자동화 및 Docker 서비스",
      "manager": "n8n-manager",
      "base_path": "/home/$USER",
      "projects": []
    },
    "web": {
      "name": "Web",
      "description": "웹 프로젝트",
      "manager": "web-manager",
      "base_path": "/data/home-data/projects/web",
      "projects": []
    }
  },
  "cross_dependencies": []
}
EOF

# 기타 JSON 파일 초기화
echo '{"version":"1.0.0","records":[]}' > ~/.claude/knowledge/box/decisions.json
echo '{"version":"1.0.0","items":[]}' > ~/.claude/knowledge/box/learnings.json
echo '{"version":"1.0.0","deployments":[]}' > ~/.claude/knowledge/box/deployments.json
echo '{"version":"1.0.0","incidents":[]}' > ~/.claude/knowledge/box/incidents.json
```

## 3.6 오케스트레이션 상태 초기화

```bash
# state.json
cat > ~/.claude/orchestration/state.json << 'EOF'
{
  "version": "1.0.0",
  "last_updated": null,
  "current_task": null,
  "agent_status": {
    "orchestrator": "idle",
    "ai-manager": "idle",
    "n8n-manager": "idle",
    "web-manager": "idle"
  }
}
EOF

# queue.json
cat > ~/.claude/orchestration/queue.json << 'EOF'
{
  "version": "1.0.0",
  "pending": [],
  "in_progress": [],
  "completed": [],
  "failed": []
}
EOF
```

---

# Phase 4: MCP 플러그인 설치

## 4.1 Claude Code 설정에 MCP 서버 추가

```bash
# ~/.claude/settings.json 생성
cat > ~/.claude/settings.json << 'EOF'
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-playwright"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-chrome-devtools"]
    }
  }
}
EOF
```

## 4.2 (선택) 글로벌 설치

```bash
# Playwright MCP 서버
npm install -g @anthropic-ai/mcp-server-playwright

# Chrome DevTools MCP 서버
npm install -g @anthropic-ai/mcp-server-chrome-devtools
```

---

# Phase 5: 프로젝트 디렉토리 구조 생성

## 5.1 기본 프로젝트 디렉토리

```bash
# 프로젝트 루트 디렉토리 생성 (옵션 A: /data 사용)
sudo mkdir -p /data/home-data/projects/{ai,n8n,web}
sudo chown -R $USER:$USER /data/home-data/projects

# 또는 옵션 B: 홈 디렉토리 사용
mkdir -p ~/projects/{ai,n8n,web}
```

## 5.2 포트 매니저 설정

```bash
# 포트 레지스트리 초기화
mkdir -p ~/.config/dev-ports

cat > ~/.config/dev-ports/registry.json << 'EOF'
{
  "version": "1.0.0",
  "nextPort": 3100,
  "reservedPorts": [3000, 5555],
  "projects": {}
}
EOF
```

---

# Phase 6: 검증

## 6.1 디렉토리 구조 확인

```bash
# ~/.claude 구조 확인
tree ~/.claude -L 3
```

**예상 출력:**
```
~/.claude/
├── agents/
│   ├── orchestrator.md
│   ├── monitor.md
│   ├── code-reviewer.md
│   └── domain/
│       ├── ai-manager.md
│       ├── n8n-manager.md
│       └── web-manager.md
├── knowledge/
│   ├── box/
│   │   ├── projects.json
│   │   ├── decisions.json
│   │   ├── learnings.json
│   │   └── shared/
│   ├── contexts/
│   └── handoffs/
├── orchestration/
│   ├── state.json
│   └── queue.json
├── skills/
│   ├── auto-doc/
│   ├── context-manager/
│   ├── deploy-manager/
│   ├── notify-important/
│   ├── port-manager/
│   └── system-check/
├── plugins/
└── settings.json
```

## 6.2 Claude Code 테스트

```bash
# Claude Code 시작
cd ~/projects
claude
```

**테스트 명령어:**
```
> "프로젝트 목록 보여줘"
> "/orchestrate"
> "/port list"
```

## 6.3 MCP 플러그인 테스트

```
# Playwright 테스트
> "브라우저 열어서 google.com 스크린샷 찍어줘"

# Chrome DevTools 테스트 (Chrome이 설치된 경우)
> "localhost:3000 페이지 분석해줘"
```

---

# Phase 7: 첫 프로젝트 추가

## 7.1 새 프로젝트 생성

```
# Claude Code에서
"AI 도메인에 my-first-project라는 Next.js 프로젝트 만들어줘"
```

## 7.2 프레임워크에 등록

```
/port register 3100
/doc generate my-first-project
"프로젝트 목록 보여줘"
```

---

# 문제 해결

## Node.js 관련

```bash
# NVM 경로 문제
source ~/.nvm/nvm.sh

# 또는 .bashrc에 추가
echo 'source ~/.nvm/nvm.sh' >> ~/.bashrc

# 권한 문제
sudo chown -R $USER:$(id -gn $USER) ~/.npm
```

## Docker 관련

```bash
# 권한 문제
sudo chmod 666 /var/run/docker.sock

# 서비스 재시작
sudo systemctl restart docker

# docker 그룹에 추가 후 적용
newgrp docker
```

## Claude Code 관련

```bash
# 설정 초기화
rm -rf ~/.claude
# 다시 Phase 3부터 진행

# 캐시 정리
claude cache clear

# 재인증
claude logout
claude login
```

## 에이전트가 인식되지 않을 때

```bash
# 에이전트 파일 확인
ls -la ~/.claude/agents/
ls -la ~/.claude/agents/domain/

# 파일 권한 확인 및 수정
chmod 644 ~/.claude/agents/*.md
chmod 644 ~/.claude/agents/domain/*.md
```

---

# 설치 완료 체크리스트

## 필수 항목
- [ ] Node.js v20 설치됨
- [ ] Docker 설치됨
- [ ] Claude Code CLI 설치됨
- [ ] Claude Code 인증됨
- [ ] ~/.claude 디렉토리 구조 생성됨
- [ ] 에이전트 파일 복사됨
- [ ] 스킬 파일 복사됨
- [ ] 지식 저장소 초기화됨

## 선택 항목
- [ ] MCP 플러그인 설정됨
- [ ] 프로젝트 디렉토리 생성됨
- [ ] 포트 매니저 초기화됨

## 검증 항목
- [ ] `"프로젝트 목록 보여줘"` 정상 동작
- [ ] `/orchestrate` 정상 동작
- [ ] `/port list` 정상 동작

---

# 빠른 설치 스크립트

전체 설치를 한 번에 실행하는 스크립트:

```bash
#!/bin/bash
# install-framework.sh

set -e

echo "=== 프레임워크 설치 시작 ==="

# 1. 디렉토리 생성
echo "1. 디렉토리 구조 생성..."
mkdir -p ~/.claude/{agents/domain,skills,knowledge/box/shared,orchestration,plugins}
mkdir -p ~/.claude/knowledge/{contexts,handoffs}
mkdir -p ~/.claude/knowledge/box/shared/{patterns,guides,troubleshooting,templates}
mkdir -p ~/.config/dev-ports

# 2. GitHub에서 설정 클론
echo "2. 설정 파일 클론..."
cd /tmp
rm -rf krdn-claude
git clone https://github.com/krdn/krdn-claude.git

# 3. 파일 복사
echo "3. 에이전트 및 스킬 복사..."
cp /tmp/krdn-claude/agents/*.md ~/.claude/agents/ 2>/dev/null || true
cp /tmp/krdn-claude/agents/domain/*.md ~/.claude/agents/domain/ 2>/dev/null || true
cp -r /tmp/krdn-claude/skills/* ~/.claude/skills/ 2>/dev/null || true

# 4. JSON 파일 초기화
echo "4. 지식 저장소 초기화..."
cat > ~/.claude/knowledge/box/projects.json << 'EOF'
{"version":"1.0.0","last_updated":null,"domains":{"ai":{"name":"AI","manager":"ai-manager","projects":[]},"n8n":{"name":"N8N","manager":"n8n-manager","projects":[]},"web":{"name":"Web","manager":"web-manager","projects":[]}},"cross_dependencies":[]}
EOF

echo '{"version":"1.0.0","records":[]}' > ~/.claude/knowledge/box/decisions.json
echo '{"version":"1.0.0","items":[]}' > ~/.claude/knowledge/box/learnings.json
echo '{"version":"1.0.0","deployments":[]}' > ~/.claude/knowledge/box/deployments.json
echo '{"version":"1.0.0","incidents":[]}' > ~/.claude/knowledge/box/incidents.json

# 5. 오케스트레이션 상태 초기화
echo "5. 오케스트레이션 상태 초기화..."
echo '{"version":"1.0.0","current_task":null,"agent_status":{"orchestrator":"idle"}}' > ~/.claude/orchestration/state.json
echo '{"version":"1.0.0","pending":[],"completed":[],"failed":[]}' > ~/.claude/orchestration/queue.json

# 6. 포트 레지스트리 초기화
echo "6. 포트 매니저 초기화..."
echo '{"version":"1.0.0","nextPort":3100,"reservedPorts":[3000,5555],"projects":{}}' > ~/.config/dev-ports/registry.json

# 7. MCP 설정
echo "7. MCP 플러그인 설정..."
cat > ~/.claude/settings.json << 'EOF'
{"mcpServers":{"playwright":{"command":"npx","args":["-y","@anthropic-ai/mcp-server-playwright"]}}}
EOF

echo "=== 설치 완료! ==="
echo "Claude Code를 시작하려면: claude"
```

**사용법:**
```bash
chmod +x install-framework.sh
./install-framework.sh
```

---

# 다음 단계

1. **첫 프로젝트 생성**: [[예시-AI-챗봇-프로젝트-생성]]
2. **명령어 학습**: [[Framework-프로젝트-생성-가이드]]
3. **상세 가이드**: [[Framework-사용-가이드-상세]]

---

**관련 문서**:
- [[Framework-사용-가이드]] - 프레임워크 개요
- [[Framework-프로젝트-생성-가이드]] - 명령어 레퍼런스
- [[트리-구조-에이전트-시스템]] - 시스템 아키텍처
