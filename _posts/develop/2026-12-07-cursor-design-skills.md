---
layout: post
title: "[DEVELOP] 디자인 스킬 5가지 — Cursor에 붙이는 법"

subtitle: "frontend-design, design-taste-frontend, ui-ux-pro-max, emil-design-eng, web-design-guidelines. 방향은 하나만 켜고, 모션과 리뷰는 옆에 둔다."

date: 2026-12-07 09:50:00

author: "lim.Chuck"
catalog: true
header-mask: 0.4
header-img: "img/post/2026/12/design_skills_hero.webp"

categories:
  - DEVELOP

tags:
  - Cursor
  - Agent Skills
  - frontend-design
  - web-design-guidelines
  - design-taste-frontend
  - emil-design-eng
  - ui-ux-pro-max
  - UI
  - 프론트엔드
---

{% include post/develop_contents.md %}

> 2026년 12월 7일, [Cursor Agent Skills 문서](https://cursor.com/docs/context/skills)와 각 저장소를 기준으로 적는다. 다섯 개 모두 `SKILL.md`라 Cursor가 읽는다. 화면의 방향을 정하는 셋은 같은 자리라 하나만 켠다. 손맛은 `emil-design-eng`, 나가기 전 점검은 `web-design-guidelines`다.

![방향 셋 중 하나, 그 아래 모션과 리뷰](/img/post/2026/12/design_skills_hero.webp){: #magnific width="1280" height="720"}

아래 그림은 제품 화면이 아니다. 각 스킬이 맡는 자리를 옮겨 둔 것이다. 스타 수와 설치 횟수는 적지 않는다.

---

## 한눈에

| 스킬                  | 저장소                                                                                          | 하는 일                                    | Cursor                         | 라이선스                              |
| --------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------ | ------------------------------------- |
| frontend-design       | [anthropics/skills](https://github.com/anthropics/skills)                                       | 색·서체·레이아웃을 정한 뒤 코드를 씀       | `SKILL.md`를 읽음              | Apache-2.0. 스킬 폴더의 `LICENSE.txt` |
| design-taste-frontend | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)                                 | 회사 사이트를 만들고 브라우저에서 검사     | 지시문은 읽음. Stop 훅은 안 돔 | MIT                                   |
| ui-ux-pro-max         | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 스타일 목록을 검색해 디자인 시스템을 뽑음  | `uipro init --ai cursor`       | MIT                                   |
| emil-design-eng       | [emilkowalski/skills](https://github.com/emilkowalski/skills)                                   | 이징, 누르기, 애니메이션 여부를 정함       | `SKILL.md`를 읽음              | MIT                                   |
| web-design-guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)                         | 만든 UI를 지침과 맞춰 `file:line`으로 적음 | `SKILL.md`를 읽음              | README가 MIT라고 적음                 |

이름을 부를 때의 철자는 `web-design-guidelines`다. 폴더 이름과 `SKILL.md`의 `name`이 이것이다.

---

## Cursor가 스킬을 읽는 자리

스킬은 폴더 하나와 그 안의 `SKILL.md`다. Cursor는 창을 열 때 이 경로를 걷는다.

| 범위                  | 경로                                                 |
| --------------------- | ---------------------------------------------------- |
| 이 저장소             | `.agents/skills/`, `.cursor/skills/`                 |
| 이 맥의 모든 저장소   | `~/.agents/skills/`, `~/.cursor/skills/`             |
| 같은 목적의 호환 경로 | `.claude/skills/`, `.codex/skills/`와 홈의 같은 폴더 |

에이전트는 프론트매터의 `description`을 보고 이번 요청에 맞는지 고른다. 채팅에서 `/`를 누르면 이름으로 그 메시지에만 붙일 수 있다. 세션 내내 켜 두려면 스킬을 Custom Mode로 두고 `Option+Enter`를 쓴다. 문서는 그렇게 적는다.

`npx skills`는 [vercel-labs/skills](https://github.com/vercel-labs/skills)다. README는 Node.js 22.20 이상을 요구한다. Cursor용 설치 경로는 [docs/agents.md](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)에 있다. 프로젝트는 `.agents/skills/`, `-g`는 `~/.cursor/skills/`다. Cursor가 추가로 읽는 `.cursor/skills/`와는 칸이 다르다. 둘 다 있으면 둘 다 잡힌다.

```bash
npx skills add <owner/repo> --skill <이름> -a cursor
```

모든 프로젝트에 두려면 끝에 `-g`를 붙인다. 프로젝트 설치는 `skills-lock.json`에 남는다. 그 파일을 커밋하면 다른 머신에서 `npx skills install`로 같은 스킬을 되돌린다. CLI는 사용 통계를 보낸다. 끄려면 `DISABLE_TELEMETRY=1` 또는 `DO_NOT_TRACK=1`이다.

설치 뒤에는 새 에이전트 채팅을 연다. 사이드바 Customize → Skills에 이름이 보여야 붙은 것이다.

![프로젝트는 .agents/skills, 전역은 ~/.cursor/skills. 스킬 훅은 Cursor에서 안 돈다](/img/post/2026/12/design_skills_paths.webp){: #magnific width="1280" height="720"}

같은 표는 Cursor의 Hooks 칸을 No로 적는다. `SKILL.md` 안에 Claude Code용 Stop 훅이 있어도 Cursor는 그 훅을 실행하지 않는다. 본문 지시는 읽는다.

클라우드 에이전트에는 저장소 안 스킬이 따라간다. `~/.cursor/skills/`는 Settings → Agents의 Sync Skills for Cloud Agents를 켜야 올라간다. `~/.agents/skills/`는 그 동기화 대상이 아니다. 문서는 이렇게 구분한다.

Customize에서 GitHub 저장소를 가져오는 경로는 스킬 폴더가 아니라 플러그인 마켓플레이스다. 저장소에 `.cursor-plugin/marketplace.json`이 있어야 한다. 이 글의 다섯 개는 그 버튼 대신 `npx skills` 또는 `uipro`로 폴더를 둔다.

---

## 방향은 하나만

![위는 방향을 정하는 셋, 가운데는 모션, 아래는 리뷰](/img/post/2026/12/design_skills_stack.webp){: #magnific width="1280" height="720"}

`frontend-design`, `design-taste-frontend`, `ui-ux-pro-max`는 화면이 어떻게 생겨야 하는지를 정한다. 셋을 같이 켜면 에이전트가 서로 다른 팔레트와 레이아웃 규칙을 동시에 따른다.

| 지금 하는 일                               | 방향                  | 옆에 둘 것                          |
| ------------------------------------------ | --------------------- | ----------------------------------- |
| 새 화면. 주제에서 색과 서체를 고르게       | frontend-design       | 컴포넌트를 다듬으면 emil-design-eng |
| 랜딩·회사 사이트. 사진과 브라우저 검사까지 | design-taste-frontend | 그 스킬의 모션 규칙을 그대로 둠     |
| 스타일 목록에서 골라 토큰을 뽑게           | ui-ux-pro-max         | 검색 결과의 motion 값을 따름        |
| 이미 만든 UI를 나가기 전에                 | 방향을 바꾸지 않음    | web-design-guidelines               |

`emil-design-eng`와 `web-design-guidelines`는 방향을 새로 고르지 않는다. 앞의 셋 중 하나와 같이 둔다. taste-skill로 랜딩을 만들 때는 그 스킬이 호버와 히어로 등장을 이미 정해 두므로, 같은 화면에 emil의 이징을 겹치지 않는다.

---

## frontend-design

[Anthropic의 frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design)은 코드를 쓰기 전에 이 브리프만의 방향을 잡으라고 한다. 색은 이름 붙인 hex 4–6개, 서체는 역할까지, 레이아웃은 한 문장과 와이어로 적는다. 그 계획이 어떤 페이지에나 나오는 기본값이면 고친 뒤에 코드를 쓴다.

스킬이 기본값으로 꼽는 모습은 크림 배경에 세리프와 테라코타, 검정에 형광 포인트, 신문 조판, 같은 둥근 카드가 반복되는 SaaS 키트, 제목 위 ALL-CAPS 라벨이다. 브리프가 그 모습을 시키면 따른다. 비어 있는 축을 그 기본값으로 채우지는 말라고 적혀 있다.

품질 바닥도 있다. 모바일까지 줄고, 키보드 포커스가 보이고, `prefers-reduced-motion`을 존중한다. 장식은 한곳에 쓰고 나머지는 조용히 둔다.

```bash
npx skills add anthropics/skills --skill frontend-design -a cursor
```

라이선스 본문은 스킬 폴더의 `LICENSE.txt`다. Apache-2.0이다.

---

## design-taste-frontend

[Taste Skill](https://github.com/Leonxlnx/taste-skill) 2.5.1의 설치 이름은 `design-taste-frontend`다. 폴더는 `skills/taste-skill`이고, `SKILL.md`의 `name`만 저 이름이다. 회사 사이트를 템플릿이 아니라 그 업종의 페이지로 만들라고 한다. 업종을 먼저 적고, 카페·가게는 사진, 소프트웨어·게임·하드웨어만 셰이더와 장면 연출을 쓴다.

검사는 실제 브라우저다. 문서가 요구하는 환경은 Node.js 22 이상, 그리고 Chrome, Edge, Chromium 중 하나다. `ffmpeg`는 WebP와 히어로 사진의 폰 크롭에만 선택이다. API 키는 없고, 작업 파일은 프로젝트의 `.taste-skill/`에 쌓인다.

게이트는 에이전트가 직접 돌린다.

```bash
node <스킬폴더>/scripts/gate.mjs index.html
```

1440과 390에서 검사하고, 카피와 넘침, 탭 크기를 본다. `GATE: PASS` 전에는 페이지를 끝내지 말라고 스킬이 적는다.

Cursor에서는 이 검사가 자동으로 붙지 않는다. `SKILL.md`의 Stop 훅은 `CLAUDE_SKILL_DIR`와 `.claude/skills`, `.agents/skills`를 찾고, skills CLI 호환 표의 Cursor Hooks는 No다. 에이전트가 본문대로 `gate.mjs`를 실행할 때 검사가 돈다. 턴이 끝나는 순간 훅이 대신 돌려 주지는 않는다. `-a cursor`로 깔면 폴더가 `.agents/skills/design-taste-frontend`에 생기므로, 그 경로의 `scripts/gate.mjs`를 시키면 된다.

```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill design-taste-frontend -a cursor
```

라이선스는 MIT다.

---

## ui-ux-pro-max

[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)는 스타일, 업종, 서체, UX 규칙을 로컬에서 검색한 뒤 디자인 시스템을 뽑는다. README가 적는 목록은 검색 가능한 스타일 80개다. 그 중 일반 추천에 쓰는 active가 51개, 이름을 짚을 때 나오는 supplemental이 29개, 순위에서 뺀 deprecated가 9개다. 랭킹은 BM25다. 랜딩 패턴 34개는 스타일 순위와 따로 둔다고 적혀 있다. 이 숫자는 저장소가 자기 목록에 대해 적은 값이다.

검색 스크립트는 Python 3 표준 라이브러리만 쓴다. 스크립트는 패키지를 설치하지 않고 네트워크도 호출하지 않는다고 README가 적는다. Python이 없으면 사람이 설치한다. 스킬은 에이전트에게 그 설치를 시키지 말라고 한다.

이 저장소는 오픈소스 기본판이다. 로고와 브랜드 식별까지 가는 유료판은 별도다.

플랫폼별 파일은 CLI가 만든다. README는 그 길을 권한다. npm 패키지 이름은 `ui-ux-pro-max-cli`이고, 명령은 `uipro`다. 예전 `uipro-cli`는 쓰지 말라고 적혀 있다.

```bash
npm install -g ui-ux-pro-max-cli
uipro init --ai cursor --dry-run
uipro init --ai cursor
```

전역은 `uipro init --ai cursor --global`이고, README는 그 위치를 `~/.cursor/skills/`라고 적는다. `--dry-run`은 프로젝트에 어느 폴더가 생기는지 쓰기 전에 보여 준다. 검색 예시가 `.claude/skills/ui-ux-pro-max/scripts/search.py`로 적혀 있으니, Cursor에 깐 폴더의 `scripts/search.py`로 바꾼다.

```bash
python3 <스킬폴더>/scripts/search.py "fintech dashboard" --design-system -f markdown
```

지원 목록에 Cursor가 있다. UI 작업을 말하면 스킬이 그 검색을 먼저 하게 되어 있다. 라이선스는 MIT다.

---

## emil-design-eng

[Emil Kowalski의 emil-design-eng](https://github.com/emilkowalski/skills)는 애니메이션과 컴포넌트의 손맛에 대한 규칙이다. 질문 없이 스킬만 부르면, 준비됐다는 한 문장만 내고 다른 설명은 하지 말라고 적혀 있다.

애니메이션 전에는 세 가지를 순서대로 답한다. 하루에 얼마나 보는지, 왜 움직이는지, 어떤 이징인지. 하루에 100번 넘는 동작, 키보드로 여는 팔레트 같은 것은 애니메이션을 넣지 않는다. 가끔 보는 모달·드로어·토스트는 표준 길이, 처음 한 번의 온보딩은 여유를 둔다. 들어오는 움직임은 ease-out, 화면 안에서 이동하면 ease-in-out, 색만 바뀌면 ease, 계속 흐르면 linear다. CSS 기본 곡선은 약하다고 보고 커스텀 `cubic-bezier`를 적는다.

리뷰 출력은 표 하나다. 칸은 Before, After, Why다. 목록으로 풀어서 쓰지 말라고 스킬이 못 박는다.

```bash
npx skills add emilkowalski/skills --skill emil-design-eng -a cursor
```

같은 저장소에 애니메이션만 보는 더 좁은 스킬이 있다. 이 글은 대표 스킬만 다룬다. 라이선스는 MIT다.

---

## web-design-guidelines

[Vercel의 web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines)는 화면을 새로 그리지 않는다. 이미 있는 UI를 Web Interface Guidelines에 맞춰 보고, 문제를 `file:line`으로 적는다. 프론트매터 버전은 1.1.0이고, 설명은 "review my UI", "check accessibility", "audit design" 같은 요청에 쓰라고 한다.

규칙은 스킬 안의 `references/command.md`에 고정돼 있다. 리뷰할 때 네트워크에서 최신 지침을 받아 오지 말라고 한다. 이 글을 확인한 스냅샷의 원본 커밋은 [`434b7f9`](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md)다. 파일을 지정하지 않으면 어떤 파일을 볼지 물어본다.

```bash
npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a cursor
```

저장소 README의 License 절은 MIT다. 같은 날 루트 `LICENSE`의 raw 경로는 404였다. 조건은 README 문장을 기준으로 둔다.

방향 스킬로 페이지를 만든 뒤, 이 스킬로 포커스, 폼, 모션, 카피를 한 번 더 본다.

---

## 같이 두는 법

이 블로그처럼 글 페이지의 뼈대는 이미 있는 저장소라면, 새 랜딩을 만들기 전에는 `frontend-design` 하나로 충분하다. 마케팅 페이지를 사진과 브라우저 검사까지 맡기려면 그 자리에 `design-taste-frontend`를 둔다. 대시보드의 색과 간격을 목록에서 고르려면 `ui-ux-pro-max`다. 버튼과 팝오버의 반응이 밋밋하면 `emil-design-eng`를 그 작업에만 붙인다. 머지 전에는 `web-design-guidelines`로 `file:line`을 받는다.

| 상황                              | 명령                                |
| --------------------------------- | ----------------------------------- |
| 이 저장소에만 방향 하나           | `npx skills add … -a cursor`        |
| 내 맥의 모든 저장소               | 같은 명령에 `-g`                    |
| 스타일 검색이 필요할 때           | `uipro init --ai cursor`            |
| 클라우드 에이전트에도 개인 스킬을 | `~/.cursor/skills/`를 Sync          |
| 랜딩 검사를 Cursor에서            | 에이전트에게 `gate.mjs` 실행을 시킴 |
| 만든 화면을 나가기 전에           | `/web-design-guidelines`            |

다섯을 한 번에 설치하는 명령은 적지 않는다. 방향을 정하는 스킬이 세 장 쌓이면, 다음 화면은 그 세 장의 타협이 된다.

---

## 참고

- Cursor가 스킬을 읽는 경로: [cursor.com/docs/context/skills](https://cursor.com/docs/context/skills)
- skills CLI, Cursor 설치 경로와 훅 호환: [vercel-labs/skills](https://github.com/vercel-labs/skills), [agents.md](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
- frontend-design: [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
- design-taste-frontend: [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), [설치와 검사](https://www.tasteskill.dev/docs)
- ui-ux-pro-max: [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- emil-design-eng: [emilkowalski/skills](https://github.com/emilkowalski/skills)
- web-design-guidelines: [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines), [고정된 지침](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md)
