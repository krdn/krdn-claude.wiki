# System Check Skill

Ubuntu 서버 전체 시스템 점검 및 문제 해결 스킬입니다.

## 개요

| 항목 | 값 |
|------|-----|
| **파일** | `~/.claude/skills/system-check/SKILL.md` |
| **명령어** | `/system-check` |
| **트리거** | "시스템 점검", "서버 상태 확인", "system check" |

## 점검 단계

### 1단계: 기본 시스템 상태 점검 (병렬 실행)

| 명령어 | 확인 내용 |
|--------|----------|
| `systemctl is-system-running` | 시스템 상태 |
| `systemctl --failed` | 실패한 서비스 |
| `df -h` | 디스크 사용량 |
| `free -h` | 메모리 및 SWAP |
| `uptime` | 시스템 로드 |
| `journalctl -p err -b` | 최근 오류 로그 |
| `docker ps -a` | Docker 컨테이너 상태 |
| `sensors` | 온도 확인 |
| `nvidia-smi` | GPU 상태 |

### 2단계: 보안 점검 (병렬 실행)

| 명령어 | 확인 내용 |
|--------|----------|
| `sudo ufw status` | 방화벽 상태 |
| `sudo fail2ban-client status sshd` | fail2ban 상태 |
| SSH 로그 분석 | 실패 시도 횟수 |
| `last -5` | 최근 로그인 |

### 3단계: 추가 점검 (병렬 실행)

| 명령어 | 확인 내용 |
|--------|----------|
| `docker system df` | Docker 디스크 사용량 |
| `certbot certificates` | SSL 인증서 만료일 |
| `apt list --upgradable` | 업데이트 가능한 패키지 |
| `ss -tulpn` | 열린 포트 |

### 4단계: 예측적 모니터링 (확장)

| 명령어 | 확인 내용 |
|--------|----------|
| `sar -u` | CPU 사용량 추이 |
| `vmstat` | 메모리 사용량 추이 |
| `iostat -x` | 디스크 I/O 추이 |
| `sar -n DEV` | 네트워크 트래픽 추이 |

**예측 알림 임계치**:

| 지표 | 경고 | 위험 | 예측 기준 |
|------|------|------|----------|
| 디스크 | 70% | 85% | 일일 증가율 × 7일 |
| 메모리 | 70% | 85% | 피크 사용량 추세 |
| CPU | 70% | 90% | 5분 평균 부하 |
| SWAP | 50% | 80% | 메모리 압박 지표 |

### 5단계: 자동 복구 (확장)

| 문제 | 자동 복구 | 명령어 |
|------|----------|--------|
| SWAP 과다 사용 | ✅ | `sudo swapoff -a && sudo swapon -a` |
| Docker 디스크 부족 | ✅ | `docker system prune -f` |
| 실패한 서비스 | ⚠️ 확인 후 | `sudo systemctl restart [서비스]` |
| 메모리 부족 | ⚠️ 캐시만 | `sync && echo 3 > /proc/sys/vm/drop_caches` |
| SSL 인증서 갱신 | ✅ | `sudo certbot renew` |

### 6단계: 인시던트 로그

**기록 위치**: `~/.claude/knowledge/box/incidents.json`

**인시던트 구조**:
```json
{
  "id": "inc-20260108-001",
  "timestamp": "2026-01-08T12:00:00Z",
  "severity": "critical|warning|info",
  "category": "disk|memory|cpu|service|security|network",
  "description": "문제 설명",
  "auto_recovered": true,
  "recovery_action": "수행된 복구 조치"
}
```

### 7단계: 프로젝트 서비스 점검

**헬스체크 대상**:

| 서비스 | URL | 헬스체크 |
|--------|-----|---------|
| docker-n8n | localhost:5678 | `/healthz` |
| news-sentiment | localhost:3010 | `/_stcore/health` |

## 결과 표시 형식

### 심각한 문제 (빨간색)
- 시스템 상태가 degraded인 경우
- SWAP 사용량 80% 이상
- 실패한 서비스 존재
- 디스크 사용량 90% 이상

### 주의 필요 (노란색)
- Docker 정리로 확보 가능한 공간이 10GB 이상
- SSL 인증서 만료 30일 이내
- 메모리 사용량 80% 이상

### 정상 (녹색)
- 위 항목 외 모든 것

## 결과 예시

```
## 시스템 분석 결과

### 심각한 문제
| 문제 | 상태 | 설명 |
|------|------|------|
| **SWAP 과다 사용** | 97.5% | 8GB 중 7.8GB 사용 |

### 정상
| 항목 | 상태 |
|------|------|
| 디스크 | 루트 57% |
| CPU 온도 | 54.8°C |

### 권장 조치
1. SWAP 초기화: `sudo swapoff -a && sudo swapon -a`
```

## 문제 해결 방법

### SWAP 과다 사용 (80% 이상)
```bash
sudo swapoff -a && sudo swapon -a
```

### 실패한 systemd 서비스
1. 서비스 상태 확인: `systemctl status [서비스명]`
2. 로그 확인: `journalctl -u [서비스명] -n 50`
3. 서비스 재시작: `sudo systemctl restart [서비스명]`

### Docker 정리 (디스크 공간 확보)
```bash
docker system prune -a -f --volumes
```

### SSH 브루트포스 공격 감지 시
- fail2ban 활성화 확인
- 차단된 IP 확인: `sudo fail2ban-client status sshd`

## 점검 주기 권장

| 점검 유형 | 주기 | 자동화 |
|----------|------|--------|
| 기본 상태 | 5분 | cron/systemd timer |
| 보안 점검 | 1시간 | cron |
| 트렌드 분석 | 6시간 | cron |
| 전체 점검 | 1일 | systemd timer |

## 연동 시스템

| 시스템 | 연동 내용 |
|--------|----------|
| **monitor 에이전트** | 정기적 자동 점검 트리거 |
| **notify-important** | 문제 발견 시 알림 발송 |
| **deploy-manager** | 배포 후 헬스체크 연동 |
| **orchestrator** | 전체 시스템 상태 보고 |

---

**관련 문서**:
- [[Monitor-Agent]]
- [[Phase-4-모니터링]]
- [[Notify-Important-Skill]]
