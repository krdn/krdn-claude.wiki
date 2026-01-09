# Windows 설정 가이드

Ubuntu와 동일한 Claude Code 환경을 Windows에서 구성하는 방법입니다.

## 목차

1. [사전 준비](#사전-준비)
2. [자동 설정 (스크립트)](#자동-설정-스크립트)
3. [수동 설정](#수동-설정)
4. [문제 해결](#문제-해결)

---

## 사전 준비

### 1. 개발자 모드 활성화 (권장)

개발자 모드를 활성화하면 관리자 권한 없이 심볼릭 링크를 생성할 수 있습니다.

**GUI 방법:**
```
설정 → 개인 정보 및 보안 → 개발자용 → 개발자 모드 [ON]
```

**PowerShell 방법 (관리자):**
```powershell
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock" /t REG_DWORD /f /v "AllowDevelopmentWithoutDevLicense" /d "1"
```

### 2. Git 설치

[Git for Windows](https://git-scm.com/download/win) 설치 시 **Enable symbolic links** 옵션을 체크하세요.

### 3. Git symlinks 설정

```powershell
git config --global core.symlinks true
```

---

## 자동 설정 (스크립트)

### 원라인 설치

PowerShell에서 실행:

```powershell
# 스크립트 다운로드 및 실행
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/krdn/krdn-claude/main/scripts/setup-windows.ps1" -OutFile "$env:TEMP\setup-windows.ps1"; & "$env:TEMP\setup-windows.ps1"
```

### 스크립트 기능

`setup-windows.ps1` 스크립트는 다음을 수행합니다:

1. ✅ 개발자 모드 확인
2. ✅ Git symlinks 설정
3. ✅ 기존 설정 백업
4. ✅ 저장소 클론 (심볼릭 링크 포함)
5. ✅ 심볼릭 링크 검증 및 수정
6. ✅ 로컬 설정 파일 생성

---

## 수동 설정

### 1. 저장소 클론

```powershell
# Git symlinks 활성화하여 클론
git clone -c core.symlinks=true https://github.com/krdn/krdn-claude.git $env:USERPROFILE\.claude
```

### 2. 심볼릭 링크 확인

클론 후 심볼릭 링크가 제대로 생성되었는지 확인:

```powershell
Get-ChildItem $env:USERPROFILE\.claude | Where-Object { $_.LinkType -eq "SymbolicLink" }
```

### 3. 심볼릭 링크 수동 생성 (필요시)

심볼릭 링크가 제대로 생성되지 않은 경우:

```powershell
$CLAUDE_DIR = "$env:USERPROFILE\.claude"

# 기존 디렉토리 제거 후 심볼릭 링크 생성
Remove-Item "$CLAUDE_DIR\agents" -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType SymbolicLink -Path "$CLAUDE_DIR\agents" -Target "$CLAUDE_DIR\frameworks\krdn-claude\agents"

Remove-Item "$CLAUDE_DIR\commands" -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType SymbolicLink -Path "$CLAUDE_DIR\commands" -Target "$CLAUDE_DIR\frameworks\krdn-claude\commands"

Remove-Item "$CLAUDE_DIR\knowledge" -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType SymbolicLink -Path "$CLAUDE_DIR\knowledge" -Target "$CLAUDE_DIR\frameworks\krdn-claude\knowledge"

Remove-Item "$CLAUDE_DIR\orchestration" -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType SymbolicLink -Path "$CLAUDE_DIR\orchestration" -Target "$CLAUDE_DIR\frameworks\krdn-claude\orchestration"

Remove-Item "$CLAUDE_DIR\rules" -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType SymbolicLink -Path "$CLAUDE_DIR\rules" -Target "$CLAUDE_DIR\frameworks\krdn-claude\rules"
```

### 4. 로컬 설정 파일 생성

```powershell
@"
{
  "permissions": {
    "allow": [],
    "deny": []
  }
}
"@ | Set-Content "$env:USERPROFILE\.claude\settings.local.json" -Encoding UTF8
```

### 5. Claude Code 로그인

```powershell
claude login
```

---

## 문제 해결

### 심볼릭 링크 생성 실패

**증상:** `New-Item : Administrator privilege required for this operation`

**해결:**
1. 개발자 모드 활성화 (권장)
2. 또는 PowerShell을 관리자 권한으로 실행

### Git 클론 시 심볼릭 링크가 파일로 생성됨

**증상:** 심볼릭 링크 대신 경로가 적힌 텍스트 파일이 생성됨

**해결:**
```powershell
# Git 설정 확인
git config --global core.symlinks

# true가 아니면 설정
git config --global core.symlinks true

# 저장소 다시 클론
Remove-Item $env:USERPROFILE\.claude -Recurse -Force
git clone -c core.symlinks=true https://github.com/krdn/krdn-claude.git $env:USERPROFILE\.claude
```

### 권한 오류

**증상:** `Access denied` 또는 권한 관련 오류

**해결:**
1. PowerShell을 관리자 권한으로 실행
2. 또는 개발자 모드 활성화

---

## Ubuntu vs Windows 비교

| 항목 | Ubuntu | Windows |
|------|--------|---------|
| 설정 경로 | `~/.claude` | `%USERPROFILE%\.claude` |
| 심볼릭 링크 | 기본 지원 | 개발자 모드 또는 관리자 권한 필요 |
| 쉘 스크립트 | `.sh` 직접 실행 | PowerShell `.ps1` 사용 |
| 줄바꿈 | LF | CRLF (Git이 자동 변환) |

---

## 설정 동기화

Ubuntu와 Windows 간 설정 동기화:

```powershell
# Windows에서 업데이트
cd $env:USERPROFILE\.claude
git pull origin main
```

```bash
# Ubuntu에서 업데이트
cd ~/.claude
git pull origin main
```

---

## 관련 문서

- [[설정-일괄-적용-가이드]]
- [[새-OS-설치-가이드]]
- [[Framework-사용-가이드]]
