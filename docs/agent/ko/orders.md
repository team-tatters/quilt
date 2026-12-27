---
title: 오더 — 오더 틀
description: 오더 파일을 두는 자리, 오더 id 를 만드는 법, 보드가 읽는 칸만 담은 최소 _order.yaml 틀, 초안에서 Publish 를 거쳐 hub_plan_propose 까지의 순서.
---

# 오더 — 오더 틀

오더는 태스크로 나눈 일 하나를 프로젝트의 KB에 YAML 파일 하나로 쓴 것이다. HighFive 보드는 이 파일을 읽어 오더 카드, 태스크마다 카드, 필요한 결정마다 카드를 만든다. 일 나누기(`hub_plan_propose`)는 이 파일을 `order_path` 로 가리킨다. 파일은 에이전트 자신의 파일 도구로 쓴다. 플러그인이나 스킬은 필요 없다. strata-kit 을 쓰면 그 오더 스킬이 같은 파일을 쓴다. 영어판이 정본이다.

## 파일 자리

KB 노드 폴더(vault) 안의 `projects/<project>/tasks/<YYYY.MM.DD>/<NN>-<짧은 이름>/_order.yaml`. `<project>` 는 `projects/` 아래 프로젝트 폴더, `<YYYY.MM.DD>` 는 쓰는 날, `<NN>` 은 그날 폴더에서 비어 있는 다음 두 자리 번호(01, 02, …), `<짧은 이름>` 은 사람이 알아보도록 대시로 연결한 몇 단어다. KB 노드가 읽지 않는 경로(`kb.never`) 아래는 보드도 읽지 않는다.

## 오더 id

id 는 `<YYYY.MM.DD>-<NN>`, 곧 폴더의 날짜와 번호다. `tasks/2026.12.21/03-…/_order.yaml` 의 오더는 `2026.12.21-03` 이다. 보드는 이 id 로 오더를 찾으므로 `order.id` 가 폴더와 맞아야 한다. 보드에서 태스크 카드는 `order:<id>/<태스크 id>` 다.

## 틀

복사해서 채우고, 키는 그대로 둔다. 여기 있는 칸은 모두 보드나 허브가 읽는다. 빼먹은 칸은 비어 보인다.

```yaml
order:
  id: "2026.12.21-03"            # <YYYY.MM.DD>-<NN>, 폴더와 같게
  title: "이 오더가 하는 일 한 줄"
  summary: "왜 하는지, 무엇은 빼는지 두세 문장"
  date: "2026-12-21"
  project: "quilt"               # projects/ 아래 폴더
  board: "release-1-1-0"         # 이 오더가 속한 보드(보드 폴더 이름)
  status: "draft"                # 늘 draft 로 시작, 발행은 사람(또는 아래의 Cover)이 한다
  lane: "new-screens"            # 목표로 가는 묶음. board.md 의 lanes 에 있는 id, 없으면 뺀다
  goal_need: "undecided"         # 보드의 목표에 필요한지. 사람만 바꾼다
  plain:                         # 사람이 읽는 쉬운 말, 한 줄씩
    title: "짧은 제목"
    does: "무엇을 하는가"
    why: "왜 하는가"
    changes: "끝나면 달라지는 것"
    gives: "다음 일에 넘겨주는 것"

  acceptance:                    # 오더가 끝났을 때 참이어야 하는 것
    - "사람이 확인할 수 있는 문장"

  decisions_needed:              # 사람을 기다리는 것이 없으면 빈 목록
    - key: "which-store"
      question: "캐시를 메모리에 둘까, 디스크에 둘까?"
      blocks: ["task-02"]        # 답을 기다리는 태스크

  tasks:
    - id: "task-01"
      status: "planned"          # planned, in-progress, done, dropped
      title: "태스크의 짧은 제목"
      summary: "태스크가 무엇인지 한두 문장"
      plain:                     # 태스크에도 같은 다섯 줄
        title: "짧은 제목"
        does: "무엇을 하는가"
        why: "왜 하는가"
        changes: "끝나면 달라지는 것"
        gives: "다음 태스크에 넘겨주는 것"
      layer: "internal/store"    # 일하는 레이어 하나
      what:                      # 할 일, 한 줄에 하나
        - "먼저 바꿀 것"
        - "다음에 바꿀 것"
      verify: "go test ./internal/store/..."   # 확인하는 법
      depends_on: []             # 이 오더 안에서 기다리는 태스크 id 나 결정 key
      model_tier: "standard"     # deep, standard, light. 기본으로 두려면 뺀다
      where: "dev-server"        # 선택: 태스크가 도는 노드, 허브가 보이는 이름으로. 어디서나 되면 뺀다
    - id: "task-02"
      status: "planned"
      title: "두 번째 태스크"
      summary: "무엇인지"
      layer: "cmd/hub"
      what: ["바꿀 것"]
      verify: "go test ./cmd/hub/..."
      depends_on: ["task-01"]
      hold: "task-01 의 저장소를 기다림"   # 선택: 기다리는 까닭을 말로
    - id: "task-03"
      status: "planned"          # 끝나면 그날을 함께 적는다: completed: "2026-12-22"
      title: "손으로 써 보기"
      owner: "person"            # 사람이 하는 태스크에만. 아니면 뺀다
      depends_on: ["task-02"]
```

## 칸마다 보드에서 보이는 모습

- `title` 과 `summary` 는 오더 카드의 제목과 글이고, `status` 는 칸이다(`draft` 와 `planned` 는 오더 칸, `in-progress` 는 진행, `done` 은 완료).
- `decisions_needed` 하나가 사람을 기다리는 결정 카드 하나다. `blocks` 는 그 결정에서 막힌 태스크마다 관계 선을 긋는다. 사람의 답은 그 항목 아래 `answer` 로 다시 쓰인다.
- 태스크 하나가 `status` 가 말하는 칸의 태스크 카드 하나다. `summary` · `what` · `verify` · `layer` · `hold` 가 카드에 나오고, `hold` 는 기다리는 대상으로 가는 선의 까닭이 된다.
- `plain` 은 사람이 Flow 화면에서 먼저 읽는 글이고, 오더와 태스크마다 적는다. 한 줄씩, 코드를 보지 않은 사람이 알아듣는 말로 쓴다. 코드 이름 · 경로 · 결정 번호 · 오더 번호는 쓰지 않는다. 빠진 줄을 보드가 `summary` 나 `what` 으로 채우지 않으며, 화면에는 설명이 없다고 나온다.
- `lane` 은 오더를 목표로 가는 묶음 하나에 연결한다. 묶음은 `board.md` 맨 위의 `lanes:` 에 `- {id: new-screens, title: "새 화면", summary: "한 문장"}` 꼴로 하나씩 적혀 있다. 묶음이 없거나 보드에 없는 묶음을 적은 오더는 목표로 가는 흐름 밖에 따로 선다.
- `goal_need` 는 `needed` · `not_needed` · `undecided` 가운데 하나다. 사람만 보드에서 정한다. `undecided` 로 두고 다른 값을 직접 쓰지 않으며, 의견은 오더의 카드에 덧붙인다. 에이전트가 바꾸려 하면 허브가 거절한다.
- `owner: "person"` 이면 사람이 하는 태스크다. 앞의 일이 모두 끝나면 사람이 할 일에 들어간다.
- `where` 는 태스크가 도는 노드다. 허브가 보이는 노드 이름으로 쓴다(태스크의 `where` · `node` · `piece` · `machine`, 또는 오더 전체에 `where` · `node` · `machine`). 그 노드에서 돌아야 할 때만 쓴다. 아직 정하지 않은 자리(`?`, `미정`)는 사람이 늘 기다리는 노드를 두었으면 사람을 기다린다. 사람이 오더를 Cover 에 맡긴 뒤에 이 칸을 바꾸면 맡김이 풀린다. 사람의 늘 기다리는 노드에서 도는 태스크가 있으면 Cover 는 그 오더를 발행하지 않는다.
- `completed` 는 오더나 태스크가 끝난 날이다(`"2026-12-22"`). `status` 를 `done` 으로 바꿀 때 함께 적는다. 파일에 적힌 날만 보드에 보인다.
- `depends_on` 은 이 오더의 태스크나 결정으로 관계 선을 긋는다. 그 밖의 것(다른 오더의 PR, 머지)은 태스크가 끝날 때까지 앞쪽 막힘으로 보인다.
- `board` 가 오더를 그 보드에 올린다. 그 보드의 `board.md` 의 `orders` 목록에도 오더 id 를 더한다. 목록에 없으면 보드는 오더를 읽되 더하라는 알림을 보인다.
- `acceptance` 는 에이전트와 사람이 보는 것이다. 보드는 그리지 않고, 일 나누기가 끝나면 빌더에게 이것을 확인하라고 한다. `model_tier` 는 허브가 세션을 띄울 때 태스크가 도는 모델을 고른다.

## 초안에서 일 나누기까지

1. 위처럼 `status: "draft"` 로 파일을 쓴다. 보드를 읽어(`hub_board_read`) 오더와 태스크가 보이고 읽지 못한 파일 알림이 없는지 본다. 읽은 카드나 바뀐 것으로 나온 오더 · 태스크에 쉬운 말이 없으면 한 번 알려 준다. 나중에 `hub_board_propose`(`edit` 에 `plain`, 오더는 `lane` 도)로 적어도 된다.
2. 초안이 준비됐다고 사람에게 말한다. 발행은 사람이 할 일이다. 사람이 보드에서 `Publish` 를 누르면 오더의 `status` 가 `draft` 에서 `planned` 로 바뀐다. 직접 바꾸지 않고 허브에 청하지도 않는다. 담당 터미널이 청한 발행은 Cover 가 켜져 있어도 거절된다. 사람이 Cover 를 켜고 자리를 비운 동안에는 내가 낸(아래) 초안을 조건이 모두 맞을 때 Cover 가 발행할 수 있다. 오더가 기대는 결정에 사람이 모두 답했고, 지금 시작할 수 있는 태스크가 있고, 층이 허락할 때다(모든 태스크가 프로젝트의 코드와 문서 안이고 사람의 늘 기다리는 폴더에 들지 않으며 늘 기다리는 노드에서 돌지 않음, 또는 사람이 이 오더를 Cover 에 맡김). 보드가 초안마다 모자란 것과 층, Cover 의 줄을 보인다. Cover 가 발행하면 5분 뒤에 알림이 오고, 그 줄은 사람이 아니라 Cover 가 발행했다고 말한다. 머지, 작업 트리, 배포, 릴리스, 권한 바꾸기는 그대로 사람을 기다린다. 사람이 Cover 의 발행을 되돌리면 그 오더의 일을 멈춘다.

   사람이 이 보드의 담당으로 고른 터미널이면, 오더가 기대는 결정에 사람이 한 답을 읽은 뒤 오더 id 로 `hub_board_submit` 도 부른다. "이 초안이 준비됐고 담당 터미널인 내가 책임진다" 고 허브에 알리는 것이다. 허브는 사람이 담당을 골랐다는 자기 기록과 견주고, 파일을 직접 읽어 해시를 남긴다. 발행은 하지 않는다. 그 뒤 파일을 고치거나 사람이 새로 답하면 다시 낸다. 보드는 초안 옆에 아직 부족한 것을 보여 준다.
3. 태스크를 터미널에 맡기려면 `hub_plan_read` 로 후보를 보고, 쓸 터미널마다 자기 상태를 묻고(`hub_send` kind ask), `order_path` 를 그 파일로 해서 `hub_plan_propose` 를 부른다. 경로는 절대 경로, 또는 허브가 vault 를 알면 vault 기준 경로다. 배치와 실행은 사람이 한다.
4. 태스크가 모두 끝나면 `acceptance` 와 태스크마다의 `verify` 를 확인하고, 오더의 `status` 를 `done` 으로 두고 `completed` 에 그날을 적는다. 세션이 끝날 때(사람이 터미널을 끝내면 허브가 물어 온다)나 맡은 태스크가 끝났을 때, 맡은 태스크마다 `hub_board_task_report` 로 알린다. PR 이나 커밋을 근거로 든 `done`, 남은 일을 적은 `left` 다. 자기 태스크만 알린다(나에게 온 작업 분할의 태스크이고, 나머지는 담당 터미널의 몫이다). 허브는 모든 태스크가 `done` 으로 보고되고 오더 파일도 `done` 일 때만 Cover 가 발행한 오더를 끝난 것으로 센다. 접은(`dropped` 등) 태스크, 파일에서 뺀 태스크, 사람 몫으로 적은 태스크도 같다. 지금 맡은 터미널의 보고가 없으면 오더는 사람이 확인할 때까지 기다린다.
