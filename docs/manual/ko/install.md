---
title: 설치 · 업데이트 · 되돌리기
description: Mac, Linux 데스크톱, Windows, Linux 서버에 허브를 설치하고, 새 버전으로 올리고, 이전 버전으로 되돌리는 법. 운영체제마다 되는 것.
---

# 설치 · 업데이트 · 되돌리기

어느 운영체제에서든 허브는 같은 `hub init`으로 설치합니다. Mac과 Linux 데스크톱은 앱의 `설정 › 설치 · 업데이트 · 백업`이 그것을 화면으로 보여 주고, Windows는 `install.ps1` 한 줄이, 화면 없는 Linux 서버는 셸이 실행합니다. 이미 설치한 허브에 다시 실행하면 업데이트입니다. 업데이트는 먼저 바뀌는 것을 알려 주고, 설정과 이전 바이너리를 백업하며, `hub rollback`이 되돌립니다.

## 준비물

| 컴퓨터 | 필요한 것 |
|---|---|
| Mac | Apple silicon. 기본 에이전트로 쓸 에이전트 하나(Claude Code · Codex · Antigravity)의 설치와 로그인. 다른 기기와 연결하려면 Tailscale. 컨테이너 노드는 Docker Desktop, VM 노드는 QEMU, 셸 세션은 tmux |
| Linux 데스크톱 | 앱은 실제 컴퓨터에서 아직 확인하지 않았습니다(아래). 에이전트 하나와 Tailscale. 터미널에 그림을 붙여 넣으려면 `wl-clipboard` 또는 `xclip`. VM 노드는 KVM과 QEMU, 컨테이너 노드는 Docker |
| Windows PC | Claude Code, Tailscale. Git for Windows가 있으면 셸 세션이 bash로 돌아갑니다 |
| Linux 서버 | 에이전트 하나와 Tailscale. VM 노드는 KVM과 QEMU |
| 보기만 컴퓨터로 붙일 서버 | 허브에 접속할 방법(Tailscale 등)과 `curl`. 에이전트는 필요 없습니다 |

## Mac

1. [Quilt.dmg를 내려받아](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)(Apple silicon) 열고, Quilt를 응용 프로그램 폴더로 옮깁니다.
2. Quilt를 엽니다. Mac 앱은 Developer ID로 서명되고 Apple의 공증을 받아서, macOS는 인터넷에서 받은 앱을 열지 한 번만 묻습니다.
3. 허브가 없으면 `설정 › 설치 · 업데이트 · 백업`의 첫 설치 검토가 뜹니다. 기본 에이전트, 다른 기기, 백그라운드 서비스, 기본 에이전트가 할 수 있는 일을 확인하고 `set up the hub`를 누릅니다. 자세한 순서는 [시작하기](getting-started.md)를 보십시오.

VM · 컨테이너 노드가 필요하면 같은 페이지의 `Virtual machine nodes`, `Container nodes` 묶음이 무엇이 모자란지 보여 주고 이미지도 거기서 받습니다.

같은 페이지의 **Permissions** 묶음은 macOS가 Quilt에 허락한 것을 보여 줍니다. Files and folders(전체 디스크 접근), Screen recording(화면을 찍는 에이전트), Automation(다른 앱을 다루는 에이전트), Local network입니다. 줄마다 `Open System Settings`가 시스템 설정의 그 항목을 엽니다.

앱으로 설치한 Mac의 허브는 앱 안에 든 프로그램이고, 앱이 자기 로그인 항목(launchd 에이전트)으로 등록합니다. 그래서 시스템 설정의 로그인 항목과 권한 목록에 Quilt로 보입니다. 앱을 업데이트하거나 옮기면 앱이 다음에 뜰 때 다시 등록합니다.

## Linux 데스크톱

Mac과 같은 앱, 같은 화면입니다. 릴리스에 두 가지 형식이 있습니다.

- **AppImage**: 실행 권한을 주고(`chmod +x`) 엽니다. 새 버전을 앱이 스스로 알고, 설치와 업데이트의 앱 줄에서 `download and restart`로 올립니다.
- **.deb**: `sudo apt install ./Quilt_….deb`로 설치합니다. 새 버전은 직접 받아 다시 설치합니다.

허브는 systemd 사용자 서비스로 돌아갑니다. 로그아웃 뒤에도 돌게 하려면 관리자가 `sudo loginctl enable-linger <사용자>`를 실행합니다. 앱은 시스템 패키지를 스스로 설치하지 않고, 모자라면 `sudo apt install …` 한 줄을 보여 줍니다. Linux 데스크톱 앱은 코드는 갖췄지만, 실제 컴퓨터에서 빌드하고 실행해 보는 확인이 아직 남아 있습니다.

## Windows

릴리스 zip(`quilt-windows-amd64.zip`)을 풀고, 그 폴더의 PowerShell에서:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Device my-mac
```

파일 차단을 풀고, Claude Code와 Tailscale을 확인하고, `hub init`(로그인할 때 내 계정으로 시작하는 예약 작업, 관리자 권한 없음)을 실행한 뒤 `-Device`로 이름 붙인 쪽의 연결 코드를 출력합니다. Windows 허브는 앱이 없는 허브이므로, 그 코드는 Mac 콘솔의 `다른 허브 연결`(`설정 › 시작하기`의 넷째 단계) 연결 화면 맨 아래 고급 칸의 `앱 없는 허브`에 붙여 넣습니다([일 넘기기와 허브 연결](handoffs.md)).

## Linux 서버

```bash
tar xzf quilt-linux-amd64.tar.gz && quilt-linux-amd64/bin/hub init
```

허브가 systemd 사용자 서비스로 돌아갑니다. 첫 노드는 `hubctl piece add <이름> --folder <폴더>`로 만듭니다. 앱의 검토 화면이 하는 일을 셸에서는 인자로 합니다.

```bash
hub init --plan          # 무엇을 바꾸고 무엇을 둘지, 리드 후보와 로그인. 아무것도 바꾸지 않습니다
hub init --lead codex    # 리드를 정해 세웁니다: auto(기본), claude, codex, antigravity, none
hub init --listen none   # 다른 기기를 받지 않습니다
```

## 서버를 보기만 컴퓨터로

허브를 설치하지 않고 상태만 보내게 할 Linux 서버에는 `quilt-piece` 하나만 설치합니다. 허브의 노드 추가에서 `다른 컴퓨터` › `그쪽에서 연결`을 고르고 `보내기만 — 상태와 목록만 보내고 아무것도 실행하지 않습니다`에 체크하면 서버에 붙여 넣을 한 줄을 줍니다([노드](pieces.md)).

## 운영체제마다 되는 것

| 기능 | Mac | Linux | Windows |
|---|---|---|---|
| 첫 설치 | 앱, 또는 `hub init` | 데스크톱은 앱, 서버는 `hub init` | `install.ps1` |
| 허브를 서비스로 | 앱의 로그인 항목(launchd). `hub init`으로 설치하면 launchd 서비스 | systemd 사용자 서비스 | 예약 작업(관리자 권한 없음) |
| 셸 세션 | tmux | tmux | Git Bash가 있으면 bash, 없으면 PowerShell |
| 앱 안의 터미널(닫아도 돎) | 됨 | 빌드에 들어 있음, 확인 전 | 없음 |
| 컨테이너 노드 | Docker Desktop | Docker | Docker Desktop(WSL2), 확인 전 |
| VM 노드 | QEMU + HVF | QEMU + KVM | 없음 |
| 보기만 컴퓨터(서버 쪽) | 없음 | 됨 | 없음 |
| 콘솔 앱 | 됨(공증) | AppImage · .deb, 확인 전 | 코드만 갖춤, 확인 전 |

없는 기능은 쓰려 할 때 "이 플랫폼에서는 아직 없다"는 오류를 냅니다.

Windows 노드에서 플로우의 명령 스텝을 실행하려면 Git Bash가 필요합니다. Git Bash가 없거나 `QUILT_WINDOWS_SHELL=powershell`로 두면 그 스텝은 까닭을 알려 주고 멈춥니다.

## 업데이트

같은 설치를 다시 하면 업데이트입니다. 허브가 앱이 가진 것보다 오래됐으면 설치된 Mac · Linux 앱이 시작할 때 스스로 업데이트하고, 결과를 Summary에 알립니다. 실패하면 까닭과 `try again`이 나옵니다. 손으로 띄운 허브처럼 앱이 대신하지 못할 때는 Summary에 `update the hub` 한 줄이 뜹니다. 누르면 `설정 › 설치 · 업데이트 · 백업` 맨 위의 Update the hub 상자가 누르기 전에 다음을 보여 줍니다.

- **바뀌는 것**: 바이너리 버전, 승인 규칙 모듈, 이미지 재료, 재시작.
- **그대로인 것**: 설정, 승인 규칙, 토큰과 허브 키, 기기 · 상태 · 기록, 노드.

업데이트는 바이너리를 바꾸기 전에 설정 · 토큰 · 키 · 상태와 이전 바이너리를 `~/.quilt/backups/<시각>-<이전 버전>`에 복사하고(최근 세 개를 남김), 끝나면 설정 · 승인 규칙 · 토큰 · 키가 그대로인지 확인하고 알려 줍니다. 셸에서는 `hub init --plan`이 같은 것을 알려 줍니다. 이 컴퓨터의 다른 허브 가운데 돌고 있던 것도 같은 바이너리로 다시 띄웁니다. 열린 터미널은 업데이트해도 끊기지 않습니다.

### 바뀐 것과 할 일

버전마다 변경 기록이 있습니다. 새로 생긴 것, 바뀐 것, 고친 것, 그리고 업데이트 뒤에 할 일입니다. 업데이트하기 전에 `설정 › 설치 · 업데이트 · 백업`의 새 버전 카드가 그 세 줄, 할 일(꼭 해야 하는 것이 먼저), `Full change record`를 보여 줍니다. 변경 기록이 생기기 전의 버전은 지금처럼 노트만 보입니다.

업데이트한 뒤 허브가 새 버전으로 처음 뜨면 인박스에 알림 하나를 남깁니다: `Quilt was updated: what changed and what to do`. 버전을 건너뛰었으면(1.0.0-beta.14에서 17로) 한 알림에 버전마다 섹션으로 묶입니다([인박스](inbox.md)). 콘솔에도 한 번 보입니다. 오른쪽 위(휴대폰은 아래쪽)에 작은 창이 뜨고, 꼭 해야 할 일이 있거나 버전을 건너뛰었으면 업데이트 화면이 대신 열립니다.

휴대폰 앱이 허브보다 낮은 버전이면 휴대폰의 상단 막대 아래에 한 줄(`Hub 1.0.0-beta.17: update this app to use what is new`)이 나오고, Mac의 `설정 › 기기와 다른 허브 › 내 기기`에서 그 휴대폰의 줄도 같은 내용을 보여 줍니다. 연결된 허브가 낮은 버전이면 그 카드에 같은 한 줄이 있습니다. 업데이트 뒤 처음 붙는 에이전트는 바뀐 도구를 한 번 안내받고, 기록은 `hub_docs`로 읽습니다.

## 되돌리기

```bash
hub rollback            # 가장 최근 백업의 바이너리로
hub rollback --files    # 설정 · 토큰 · 키 · 상태까지 그 백업으로
hub rollback --list     # 백업 목록
```

`--files` 없이 되돌리면 업데이트 뒤에 바꾼 설정은 남습니다. 설정 하나만 이전으로 돌리려면 `설정 › 설치 · 업데이트 · 백업 › 백업과 옮기기`에서 그 버전을 되살립니다.

업데이트 백업에는 `quilt.db`의 사본도 들어 있습니다. `hub rollback --files`는 지금의 `quilt.db`를 지우지 않고 `replaced/<시각>/`로 옮긴 뒤 백업의 것을 되돌립니다. 기록을 `quilt.db`로 옮긴 버전(2026-12-15)은 처음 뜰 때 예전 파일(`transcript.jsonl` · `terminals.json` · `state.json`)을 한 번 가져오고, 그 버전 동안에는 예전 파일에도 계속 씁니다. 그래서 이전 버전으로 되돌려도 그 사이의 기록 · 메일 · 상태가 그대로 보입니다. 다시 이 버전으로 올리면 이전 버전이 그동안 쓴 기록 · 메일 · 상태도 `quilt.db`로 가져옵니다.

## 허브 폴더

허브가 쓰는 것은 모두 `~/.quilt`(Windows는 `%USERPROFILE%\.quilt`)에 있습니다. 한 컴퓨터에 더 만든 허브는 `~/.quilt/appliques/<이름>/`에 같은 구조로 있습니다. 이 폴더의 파일은 직접 고치지 않고 앱의 설정이나 `hubctl`로 고칩니다.

| 위치 | 내용 |
|---|---|
| `hub.json` | 허브 · 에이전트 · 노드 · 잡의 설정 |
| `policy.json` | 승인 규칙 |
| `operator.token` | 사람(운영자)의 토큰. 이 컴퓨터 밖으로 나가지 않습니다 |
| `quilt.db` | 기록 · 터미널 메일 · 허브 상태(2026-12-15 버전부터). 기록이 200MB를 넘으면 오래된 것은 옆의 `quilt-archive-<날짜>.db`로 옮겨지고 지워지지 않습니다. 크기는 `설정 › 설치 · 업데이트 · 백업 › 저장 공간`에서 봅니다 |
| `history/`, `backups/` | 설정의 이전 버전, 업데이트 전 백업 |
| `lead/work/` | 기본 에이전트가 일하는 폴더 |
