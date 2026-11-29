# Quilt

Quilt 는 한 사람이 자기 구독(Claude Code, Codex, Antigravity 등)으로 여러 AI 에이전트를 함께 부리는 맥 앱입니다. 기기마다 허브 하나가 세션과 피스를 돌리고, 휴대폰과 다른 맥에서 같은 허브를 봅니다.

이 저장소에는 **서명 · 공증된 앱 판만** 있습니다. 소스는 공개하지 않습니다.

## 설치

1. [최신 릴리스](https://github.com/team-tatters/quilt/releases/latest)에서 `Quilt.dmg` 를 받습니다.
2. 열어서 Quilt 를 Applications 폴더로 옮깁니다.
3. 처음 열면 This device › Install and update 에서 이 맥의 허브를 세웁니다.

Apple silicon 맥 전용입니다. 모든 판은 Developer ID Application: Tatters Lab INC. 로 서명되고 Apple 의 공증을 받았습니다.

## 업데이트

앱이 새 판을 스스로 확인합니다. 새 판이 있으면 사이드바 아래 This device 에 표시가 붙고, This device › Install and update 에서 `download and restart` 를 누르면 받아서 다시 뜹니다. 앱이 더 새 허브를 들고 있으면 Overview 에 `update the hub` 한 줄이 뜨고, 누를 때만 허브가 바뀝니다.

## 릴리스마다 있는 파일

| 파일 | 쓰임 |
|---|---|
| `Quilt.dmg` | 처음 설치 |
| `Quilt.app.tar.gz`, `Quilt.app.tar.gz.sig` | 앱이 스스로 받는 업데이트와 그 서명 |
| `latest.json` | 앱이 묻는 최신 판 정보 |

## 사용 조건

© Tatters Lab INC. All rights reserved.

---

Quilt is a Mac app for running several AI agent sessions (Claude Code, Codex, Antigravity and more) with your own subscriptions, one hub per machine. This repository holds signed and notarized releases only; the source is not public. Download `Quilt.dmg` from the latest release, move Quilt to Applications, and set up the hub under This device › Install and update. The app checks for new versions by itself and installs one when you press `download and restart`. Apple silicon only.
