---
title: 할 일과 도구
description: 에이전트가 Quilt에서 하는 일을 하나씩, 부를 도구와 순서로.
---

# 할 일과 도구

섹션마다 한 가지 일이다: 부를 도구를 순서대로, 그다음 주의할 점. 도구 이름은 짧은 이름이고, Codex에서는 `mcp__<server>__<tool>`로 보인다. 모든 도구와 인자는 tools.md에 있다. 영어판이 정본이다.

| 할 일 | 도구, 순서대로 |
|---|---|
| 이 허브에 무엇이 있는지 알기 | `hub_here` |
| Quilt가 어떻게 하는지 찾기 | `hub_docs`(query, 그다음 read) |
| 다른 세션에 일 맡기기 | `hub_here` → `hub_send`(kind handoff) |
| 다른 세션에 묻고 답 기다리기 | `hub_send`(kind ask, wait) → 제때 안 오면 `hub_inbox` |
| 사람에게 묻기 | `hub_ask` |
| 노드에서 명령 실행 | `<piece>.shell`로 `hub_send`(kind ask), 또는 `hub_exec` |
| 노드의 터미널 화면 읽기 | `hub_screen` |
| 노드 깨우기 | `hub_here` → 그 에이전트나 셸로 `hub_send` |
| 플로우 만들고 실행 | `hub_here` → YAML 쓰기 → hubctl flow save · run · publish |
| 플로우 스텝 안에서 일하기 | `flow_read` → 일 → `flow_next` |
| 일 나누기 제안 | 오더 쓰기(orders.md) → `hub_plan_read` → `hub_send`(ask) → `hub_plan_propose` |
| 아티팩트 게시 | `hub_artifact_publish` → `hub_artifact_read` |
| 메시지와 함께 파일 보내기 | files를 넣은 `hub_send` |
| 지난 기록 찾기 | `hub_read`(query, 또는 since · until) |
| 승인 기다리기 | `hub_exec`나 `hub_send`(wait)가 알려 줌. 나에게 넘어온 승인은 `hub_decide` |
| 메일에 답하기(연결된 터미널) | `hub_inbox` → `hub_reply` |
| 받은 일 닫기(허브 세션) | `hub_close` |
| 공유받은 플로우 배치 | `hub_flow_offer_read` → `hub_flow_offer_place` |
| 플러그인 제안 | `hub_skill_propose` |
| 프로젝트 명세대로 일하기 | `kb_spec` → `kb_read` → 변경 → `kb_propose` 또는 `kb_no_change` |

## 이 허브에 무엇이 있는지 알기

`hub_here`를 부른다. 여기서 당신이 누구인지, 노드(이름 · 종류 · 세션 · 셸 유무 · 읽기 전용 · 상태), 기본 에이전트 세션과 터미널, 지식 기반, 연결된 허브와 그 세션을 알려 준다. 이름은 느슨하게 맞춘다: "dev"는 dev-server를 찾고, 다른 언어로 부른 이름도 사람이 뜻한 노드를 찾는다. 이름이 분명하지 않으면 짐작하지 말고 다시 부른다.

## Quilt가 어떻게 하는지 찾기

Quilt 자신의 문서가 허브 안에 그 버전 그대로 들어 있다: 이 안내, 도구 참조, 6개 언어의 사람용 매뉴얼, 버전별 변경 기록, 허브 명세. query를 넣은 `hub_docs`가 단어로 섹션을 찾고(잘 맞는 것 먼저, 각각 ref와 함께), read를 넣은 `hub_docs`가 그 섹션(`flows#the-person-approval-step`)이나 문서 전체(`tasks`)를 준다(길면 페이지로 나눠). 허브의 언어, 그다음 영어로 답한다. Quilt가 어떻게 하는지 짐작하기 전에 읽는다.

## 다른 세션에 일 맡기기

1. `hub_here`로 대상의 이름을 찾는다: `<piece>.claude`, `<piece>.codex`, `term.<folder>`, 연결된 허브라면 `<hub>/<session>`.
2. target, message, kind handoff(기본)로 `hub_send`. 대상이 끝나면 닫고, 그 답은 턴으로(허브 세션) 또는 메일함으로(연결된 터미널) 온다.

넘길 것만 보내고 모든 답을 중계하지 않는다. 중계받은 메시지를 처리하는 동안 `hub_send`는 홉 한도로 거절된다: `hub_close`(허브 세션)나 `hub_reply`(연결된 터미널)로 답한다. 이 허브를 신뢰하지 않는 연결된 허브는 보낸 일을 그쪽 사람이 연결을 허용할 때까지 인박스에 잡아 둔다. 답은 그래도 돌아온다.

## 다른 세션에 묻고 답 기다리기

kind ask로 `hub_send`. 연결된 터미널에서는 wait(초, 최대 1800)를 더하면 답이 올 때 그 호출이 답을 돌려준다. 제때 안 오면 답은 메일함으로 가니 나중에 `hub_inbox`로 읽는다. 상대가 사람을 기다리면(동의, 보류된 중계) 호출이 그렇다고 알려 준다.

## 사람에게 묻기

사람이 정할 분기점에서는 질문과 선택지 2~4개(권하는 것을 맨 앞에)로 `hub_ask`를 부른다. 사람이 콘솔에서 고르면 그 선택이 돌아온다. 질문을 답에 써 놓고 멈추지 않는다. 연결된 터미널에는 `hub_ask`가 없다: 사람이 있는 자기 터미널에서 묻는다.

## 노드에서 명령 실행

- **로컬 노드**: `<piece>.shell`에 kind ask와 완전한 명령 줄로 `hub_send`. 셸은 쓴 그대로 실행하고 출력이 돌아온다.
- **원격 노드**(quilt-piece가 도는 다른 컴퓨터, 또는 ssh로 접속하는 컴퓨터): 노드(`piece`)와 명령으로 `hub_exec`.
- **컨테이너 · 가상 머신 노드**에는 셸 세션이 없다: 그 에이전트에게 `hub_send`로 묻는다.

읽기만 하는 명령부터 시작한다. 그 이상인 명령은 인박스에서 사람의 허락을 기다리고, `hub_exec`는 기다렸다가 어떻게 정해졌는지 알려 준다. 승인 규칙이 거절한 명령은 거절된 채다. 출력은 짧게(`head`, `tail`, `--no-pager`), 입력을 기다리는 프로그램은 피한다.

## 노드의 터미널 화면 읽기

노드를 지정해 `hub_screen`을 부르면 지금 그 터미널에 보이는 것(빌드, 로그, top)을 읽는다. 마지막 몇 줄로 충분하면 lines로 줄인다.

## 노드 깨우기

노드는 일이 오면 스스로 깬다: 그 에이전트나 셸로 `hub_send`를 하면 깨고, 일은 깰 때까지 기다린다. `hub_here`가 상태를 보여 준다(sleeping이나 stopped: 보내면 깸, booting, running). 가상 머신이 가장 오래 걸린다. 자세한 것은 pieces.md에 있다.

## 플로우 만들고 실행

플로우를 쓰는 MCP 도구는 없다: 플로우는 허브가 보관하는 YAML 정의이고, 콘솔의 Flows 화면이나 허브 컴퓨터의 hubctl로 만든다. 그 컴퓨터의 연결된 터미널은 할 수 있다:

1. 스텝이 쓸 노드와 에이전트를 `hub_here`로 본다.
2. 정의를 써서(형식은 flows.md) 초안으로 저장: `hubctl flow save <flow.yaml>`.
3. 시험: `hubctl flow run <flow> --draft --wait`. 명령 스텝은 모두 사람에게 묻는다.
4. `hubctl flow publish <flow>`가 사람의 인박스에 게시 승인을 둔다. 사람이 승인한 뒤에야 `hubctl flow run <flow>`가 게시된 버전을 실행한다.

사람의 승인을 기다려야 하는 곳에는 플로우에 person 스텝을 둔다. 허브 세션의 에이전트는 hubctl을 실행하지 못한다: `hub_send`로 연결된 터미널에 맡기거나 사람에게 묻는다.

## 플로우 스텝 안에서 일하기

플로우의 에이전트 스텝을 맡으면: `flow_read`로 실행의 입력, 지금까지의 스텝과 메모를 읽고, 스텝의 일을 하고, `flow_next`로 다음 경로(route)를 고르고 다음 스텝이 쓸 것(value, state, note)을 넘긴다. `flow_note`는 뒤 스텝이 읽을 메모를 더한다. 마지막 답은 여전히 그 스텝의 글이다.

## 일 나누기 제안

빌더(연결된 터미널)로서: 먼저 오더를 KB에 `_order.yaml`로 쓰고(자리와 틀은 orders.md, `hub_docs`에서 read orders), `hub_plan_read`로 후보 터미널을 보고, 쓸 터미널마다 `hub_send`(kind ask, 짧은 wait)로 자기 상태를 묻고, 오더 경로와 태스크로 `hub_plan_propose`. 사람이 배치하고 정하고 실행한다. 계획 id로 `hub_plan_read`를 부르면 어디까지 진행됐는지 보인다.

## 아티팩트 게시

slug와 파일 · 폴더 · 본문으로 `hub_artifact_publish`를 부르면 아티팩트 호스트 노드에 새 버전이 올라가고 주소가 돌아온다. `hub_artifact_list`와 `hub_artifact_read`로 읽고, `hub_artifact_archive`는 지우지 않고 숨긴다. 허브에 아티팩트 호스트 노드가 있으면 넷 모두 보인다. `hub_artifact_list`는 이 허브에 읽기(read.sessions)를 허락한 연결된 허브의 아티팩트도 허브별로 함께 보여 주고, 지금 연결되지 않는 허브는 목록을 마지막으로 본 시각과 함께 보인다.

연결된 허브의 아티팩트 노드에 올리려면 `hub`에 그 허브의 이름이나 별칭을 준다. 그 허브가 이 허브에 아티팩트 쓰기(연결의 write.artifacts)를 허락해야 하고, 아니면 답이 그렇다고 알려 준다. 그곳의 버전에는 이 허브와 에이전트 · 계정이 남는다. 그 허브에 지금 연결되지 않으면 답이 '맡겨 둠'이라고 알려 준다. 이 허브가 묶음을 24시간 맡아 두고 그 허브가 돌아오면 보내므로 다시 올리지 않는다. 큰 폴더(8 MB 넘음)는 허브가 이 컴퓨터의 경로에서 직접 읽는다.

아티팩트 호스트 노드가 없는 허브에서는, 연결된 허브가 아티팩트 쓰기를 허락했으면 `hub_artifact_publish` 하나만, 읽기를 허락했으면 `hub_artifact_list`가 보인다. 거기서 `hub` 없이 올리면 사람이 아티팩트를 모으기로 한 허브로 간다. 아직 정하지 않았으면 사람에게 인박스에서 한 번 묻고 호출은 5분까지 기다린다. 답이 '맡겨 둠'이면 사람이 답할 때 가므로 다시 올리지 않는다.

아티팩트를 바깥에 내놓는 일(Quilt 공개 링크, 공개 사본, 그 회수)은 사람이 앱의 Share에서 한다. 에이전트에게는 그 도구가 없다.

## 메시지와 함께 파일 보내기

files를 넣은 `hub_send`: 작업 폴더의 텍스트 파일 최대 10개, 그 폴더 기준의 상대 경로(하나 256 KB, 합쳐서 512 KB). 대상은 자기 인박스 폴더에서 찾는다. 메시지 없이 파일만 다른 허브로 보내는 것은 사람의 일이다(콘솔).

## 지난 기록 찾기

query를 넣은 `hub_read`는 허브의 이벤트에서 단어를 찾는다(최신 먼저, 세 글자 이상은 색인을 쓴다). since와 until(RFC 3339)은 시간 범위를 읽는다. selector trace와 turn_id는 한 턴과 그 턴이 시작한 턴들을 따라간다. 전체 기록을 읽는 대신 이것을 쓴다.

## 승인 기다리기

- `hub_exec`는 읽기 전용이 아닌 명령에 대한 사람의 허락을 기다렸다가 어떻게 정해졌는지 알려 준다.
- kind ask와 wait를 넣은 `hub_send`는 상대가 사람을 기다리면 그렇다고 알려 준다.
- `hub_decide`는 허브가 당신에게 검토를 넘긴 승인만 승인하거나 거절한다.
- HighFive는 사람이 자리를 비운 동안 사람이 정한 범위 안에서 대신 답할 수 있다. 플로우 게시, 플로우 스텝의 질문 · 명령, 공유받은 플로우에는 답하지 않는다.

## 메일에 답하기(연결된 터미널)

`hub_inbox`는 기다리는 것을 읽는다: 앱에서 온 사람의 말, 다른 세션의 질문과 일, 내가 물은 것의 답. 각각 그 id로 `hub_reply`. 답이 일을 보고하면 summary, files, tests, links도 채운다. 터미널에 쓴 것은 저절로 돌아가지 않는다.

## 받은 일 닫기(허브 세션)

중계받은 메시지마다 handoff_id가 있다. 끝나면 그 id, 이유(completed, blocked, denied, canceled, escalated), 답을 note로 `hub_close`. blocked, denied, escalated는 note가 있어야 한다.

## 공유받은 플로우 배치

다른 허브가 공유한 플로우를 사람이 맡기면: `hub_flow_offer_read`로 정의와 빈 칸을 읽고, 이 컴퓨터에 맞는 값으로 모든 칸을 채워 `hub_flow_offer_place`. 비밀 값은 사람에게 묻고 지어내지 않는다. 배치한 것은 사람이 승인할 때까지 초안이다.

## 플러그인 제안

`hub_skill_propose`는 Claude Code나 Codex 플러그인을 설치 · 갱신 · 제거하자는 한 줄을 사람의 인박스에 둔다. 아무것도 설치하지 않고, 적용은 사람이 한다.

## 프로젝트 명세대로 일하기

KB 노드가 있으면: 코드를 바꾸기 전에 바꿀 경로로 `kb_spec`, 그 경로를 맡은 명세를 `kb_read`로 읽고 그대로 일한다. 바꾼 뒤에는 `kb_propose`로 명세의 갱신을 제안하거나 `kb_no_change`로 그대로 맞는 이유를 말한다. `kb_search`와 `kb_read`는 프로젝트 지식 기반의 다른 것도 찾는다.
