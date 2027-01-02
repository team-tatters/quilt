# Quilt

언어: [English](README.md) · **한국어** · [日本語](README.ja.md) · [简体中文](README.zh.md) · [Español](README.es.md) · [Français](README.fr.md)

Quilt는 내 구독으로 쓰는 AI 에이전트(Claude Code, Codex, Antigravity)를 기기마다 허브 하나에 모아 실행하는 Mac 앱입니다.
허브가 에이전트 세션을 시작하고 세션 사이에 일을 넘기며, 에이전트가 해서는 안 될 일은 승인 규칙이 막거나 먼저 물어봅니다.
사람의 손이 필요한 것은 모두 인박스 하나에 모이고, 거기서 정합니다.

![허브의 Overview: 나를 기다리는 것, 기본 에이전트 claude-1과 codex-1, 노드와 그 상태, 최근 작업, 잡.](captures/guide/applique.webp)

**[Quilt.dmg 받기](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)** (Apple silicon) · [매뉴얼](https://quilt.tatters.io/ko/docs/) · [시작하기](docs/manual/ko/getting-started.md) · [릴리스](https://github.com/team-tatters/quilt/releases)

이 저장소에는 서명 · 공증된 앱 릴리스와 매뉴얼, 에이전트 안내가 있습니다. 소스는 공개하지 않습니다.

## 설치

1. [최신 릴리스](https://github.com/team-tatters/quilt/releases/latest)에서 `Quilt.dmg`를 받습니다.
2. 열어서 Quilt를 Applications 폴더로 옮깁니다.
3. 처음 열면 `설정 › 설치와 업데이트`에서 이 Mac의 허브를 설치합니다.

모든 릴리스는 Developer ID Application: Tatters Lab INC.로 서명되고 Apple의 공증을 받았습니다.

## 준비물

- Apple silicon Mac.
- 기본 에이전트로 쓸 에이전트 하나(Claude Code, Codex, Antigravity 가운데). 설치하고 내 구독으로 로그인해 둡니다.
- 휴대폰이나 다른 컴퓨터와 연결하려면 Tailscale.
- 필요할 때: 컨테이너 노드는 Docker Desktop, 가상 머신 노드는 QEMU, 셸 세션은 tmux.

자세한 내용과 다른 운영체제에 필요한 것은 [설치 · 업데이트 · 되돌리기](docs/manual/ko/install.md)에 있습니다.

## 둘러보기

| | |
|---|---|
| ![인박스의 승인: 터미널의 에이전트가 srv 노드에서 명령을 실행하려 하고, Approve · Deny · Later가 있습니다.](captures/guide/inbox.webp) | ![승인 규칙: 규칙마다 allow · ask · deny가 붙은 표와, 저장하기 전에 호출을 시험해 보는 칸.](captures/guide/gate.webp) |
| **인박스.** 승인 · 질문 · 나에게 넘어온 일을 한곳에서 정합니다. | **승인 규칙.** 에이전트가 묻지 않고 해도 되는 일과 사람을 기다리는 일을 정합니다. |
| ![Flows 캔버스에서 로컬 도우미 모델이 그린 새 플로우 초안: ask · http · respond 스텝, 말하지 않아 비워 둔 칸에는 검토 표시.](captures/value/flows.webp) | ![다른 허브 연결: 누구의 컴퓨터인지, 양쪽이 무엇을 할 수 있는지 고르고, 상대 쪽 사람이 허락하기 전에는 아무것도 바뀌지 않습니다.](captures/guide/handoffs.webp) |
| **플로우.** 되풀이하는 일을 허브가 실행하는 그래프로 만듭니다. | **허브 연결.** 내 다른 컴퓨터나 동료의 허브에 일을 넘깁니다. |

## 문서

- quilt.tatters.io의 [매뉴얼](https://quilt.tatters.io/ko/docs/), 여섯 언어. 같은 페이지가 이 저장소의 [docs/manual](docs/manual/ko/index.md)에도 있습니다.
- [시작하기](docs/manual/ko/getting-started.md): 허브를 설치하는 데서 첫 일을 승인하기까지.
- [문제 해결과 자주 묻는 질문](docs/manual/ko/troubleshooting.md).
- [에이전트를 위한 Quilt](docs/agent/ko/index.md): 에이전트가 Quilt에서 하는 일과 쓰는 허브 도구.

## 업데이트

앱이 새 버전을 스스로 확인합니다. 새 버전이 있으면 레일 맨 아래의 설정에 표시가 붙고, `설정 › 설치와 업데이트`에서 `download and restart`를 누르면 받아서 다시 시작합니다. 앱에 더 새 허브가 들어 있으면 설치된 앱이 시작할 때 이 컴퓨터의 허브를 스스로 업데이트하고, 결과를 Summary에 알립니다. 손으로 띄운 허브처럼 앱이 대신하지 못할 때는 Summary에 `update the hub` 한 줄이 뜨고, 거기서 업데이트해야 허브가 바뀝니다.

## 릴리스마다 있는 파일

| 파일 | 쓰임 |
|---|---|
| `Quilt.dmg` | 처음 설치 |
| `Quilt.app.tar.gz`, `Quilt.app.tar.gz.sig` | `download and restart`를 누르면 앱이 받는 업데이트와 그 서명 |
| `latest.json` | 앱이 확인하는 최신 버전 정보 |
| `quilt-pieces-<platform>.tar.gz`, `.minisig` | 앱에 들어 있지 않은 Linux · Windows 컴퓨터용 노드 프로그램과 그 서명 |

## 의견과 보안

버그나 바라는 기능은 [이슈](https://github.com/team-tatters/quilt/issues/new/choose)로 남겨 주십시오. 취약점은 [SECURITY.md](SECURITY.md)에 적힌 대로 비공개로 알려 주십시오.

## 이용 조건

© Tatters Lab INC. All rights reserved.

Quilt는 Claude Code · Codex · Antigravity를 각 회사의 약관 아래에서 실행합니다. Quilt가 지키는 것과 책임의 한계: [각 회사 약관과 면책](https://quilt.tatters.io/ko/docs/vendor-terms/).
