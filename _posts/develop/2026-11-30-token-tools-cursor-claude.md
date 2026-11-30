---
layout: post
title: "[DEVELOP] 토큰을 줄이는 도구 4가지 — Cursor와 Claude Code에 붙이는 법"

subtitle: "Ponytail, Graphify, OmniRoute, Headroom. Cursor에 붙는 것과 Claude Code에 붙는 것을 나눠 적는다."

date: 2026-11-30 12:10:00

author: "lim.Chuck"
catalog: true
header-mask: 0.4
header-img: "img/post/2026/11/token_tools_hero.webp"

categories:
  - DEVELOP

tags:
  - Cursor
  - Claude Code
  - Ponytail
  - Graphify
  - OmniRoute
  - Headroom
  - 토큰
  - AI 코딩 에이전트
  - 컨텍스트 관리
---

{% include post/develop_contents.md %}

> 2026년 11월 저장소와 공식 문서를 기준으로, 토큰을 줄인다는 도구 네 가지를 Cursor와 Claude Code에 어떻게 붙이는지 적어 둔다. Cursor에서 바로 쓸 만한 것은 Ponytail과 Graphify다. OmniRoute와 Headroom은 내 맥의 `localhost` 프록시에 요청을 통과시키는 도구라, Claude Code에는 한 줄로 붙고 Cursor 요금제 사용량에는 닿지 않는다.

![Cursor에는 Ponytail과 Graphify, Claude Code에는 네 도구. 프록시는 오른쪽 아래](/img/post/2026/11/token_tools_hero.webp){: #magnific width="1280" height="720"}

아래 그림은 제품 화면이 아니다. 각 도구가 어느 클라이언트에 붙는지 옮겨 둔 것이다. 수치는 각 프로젝트가 자기 벤치마크에서 적은 값이고, 이 블로그 저장소에서 다시 재지는 않았다.

---

## 한눈에

| 도구 | 저장소 | 줄이는 것 | Cursor | Claude Code |
| --- | --- | --- | --- | --- |
| Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 필요한 코드만 쓰게 해서 출력 | `.cursor/rules/ponytail.mdc`가 있으면 이미 켜짐 | 플러그인 두 줄 |
| Graphify | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 파일을 통째로 읽기 전에 그래프에 물어보게 해서 입력 | `graphify install --platform cursor` 뒤 `/graphify .` | `graphify install` 뒤 `/graphify .` |
| OmniRoute | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | 여러 제공사를 한 로컬 게이트웨이로 | IDE 항목의 base URL 지원이 `none` | `omniroute setup-claude` |
| Headroom | [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 로그·파일·도구 출력을 모델에 보내기 전에 압축 | 수동 설정. 요금제 모델에는 미적용 | `headroom wrap claude` |

네 개가 같은 층을 차지하지는 않는다.

- **Ponytail**은 프롬프트다. 에이전트가 이미 있는 코드를 먼저 보고, 과제에 필요한 만큼만 쓰게 한다. 출력 토큰이 줄어드는 것은 코드를 덜 쓰기 때문이다.
- **Graphify**는 로컬 그래프다. 코드 추출은 tree-sitter로 돌고, 그 구간에는 모델 호출이 없다. 문서·이미지의 의미 추출만 모델을 탄다.
- **OmniRoute**와 **Headroom**은 로컬 프록시다. 클라이언트가 `localhost`로 요청을 보내야 효과가 있다.

![위층은 Claude Code 전용 프록시, 가운데는 로컬 그래프, 아래는 프롬프트 규칙](/img/post/2026/11/token_tools_layers.webp){: #magnific width="1280" height="720"}

---

## Ponytail

[Ponytail](https://github.com/DietrichGebert/ponytail)은 에이전트에 넣는 규칙 한 장이다. 본문은 [`skills/ponytail/SKILL.md`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md)이고, 규칙 파일로 읽는 에이전트용 압축본이 [`AGENTS.md`](https://github.com/DietrichGebert/ponytail/blob/main/AGENTS.md)다. 라이선스는 MIT.

저장소가 적은 자기 벤치마크는 Claude Code, 같은 에이전트, 과제 39개(실제 FastAPI + React 저장소 포함), Opus 5.5, 각 5회다. 그 표의 요약은 코드 −53%, 시간 −41%, 비용 −26%, 토큰 −45%다. README는 목표를 “가장 적은 토큰”이 아니라고 적는다. 과제에 필요한 것만 쓰고, 검증·에러 처리·보안·접근성은 자르지 않는다. 코드가 짧아진 결과로 비용이 준다.

![날짜 선택기를 335줄로 새로 짜던 자리가, 있는 Input과 브라우저 날짜 입력 10줄로 바뀐다. 검증·에러·보안·접근성은 남긴다](/img/post/2026/11/ponytail_less_code.webp){: #magnific width="1280" height="720"}

위 그림의 335줄과 10줄은 Ponytail README의 날짜 선택기 예시다. 저장소에 이미 `Input`이 있고, 브라우저에도 날짜 입력이 있으면 그 둘을 붙인다. 달력을 새로 만들지 않는다.

설치는 공식 저장소와 npm 스코프만 쓴다. GitHub는 `DietrichGebert/ponytail`, npm은 `@dietrichgebert/ponytail`. 다른 이름이나 `.exe`, `.dll`이 들어 있는 복사본은 이 프로젝트가 아니라고 README가 경고한다.

### Claude Code

프롬프트를 두 번 나눠 보낸다. 한 메시지에 이어 붙이면 설치가 끝나지 않는다고 문서가 적는다.

```text
/plugin marketplace add DietrichGebert/ponytail
```

```text
/plugin install ponytail@ponytail
```

데스크톱 앱의 Code 탭에서도 같은 두 줄을 넣거나, 프롬프트 옆 **+** → **Plugins**에서 마켓플레이스를 고른다. 지울 때는 `/plugin remove ponytail`.

켜지면 세션마다 규칙이 들어가고, 슬래시 명령으로 세기를 바꾼다.

| 명령 | 하는 일 |
| --- | --- |
| `/ponytail` | 꺼져 있으면 기본 레벨로 켜고, 켜져 있으면 현재 레벨을 보여 줌 |
| `/ponytail lite` · `full` · `ultra` · `off` | 세기 변경, 또는 끄기. 기본은 `full` |
| `/ponytail-review` | 현재 diff를 버그, 보안, 부하, 테스트, 느린 경로, 자를 코드 기준으로 봄 |
| `/ponytail-audit` | 같은 점검을 저장소 전체에, 중요한 것부터 |
| `/ponytail band` | 프롬프트 위 비용·토큰·재사용·테스트 밴드를 숨기거나 다시 켬 |

밴드는 Claude Code 2.1.290 이상, 터미널 또는 데스크톱 앱에서 보인다. VS Code 채팅 패널, 클라우드 세션, `claude -p`에는 안 뜬다. 기본 레벨은 `PONYTAIL_DEFAULT_MODE` 또는 `~/.config/ponytail/config.json`의 `defaultMode`로 고정할 수 있다.

### Cursor

워크스페이스에 `.cursor/rules/ponytail.mdc`가 있으면 Cursor에서는 이미 켜져 있다. 별도 설치는 없다. 다른 프로젝트에는 그 `.mdc`만 복사한다. 이 경로는 항상 켜진 규칙만 실어 온다. `/ponytail-review` 같은 명령은 생기지 않는다.

레벨을 대화 중에 바꾸고 싶으면 훅을 쓴다. 규칙 파일과 훅은 대체 관계다. 워크스페이스에 규칙 파일이 있는 동안 훅은 아무것도 주입하지 않고, 레벨 명령은 안내 문구만 돌려준다. 훅으로 가려면 규칙 파일을 치운 뒤 설치한다.

```bash
git clone https://github.com/DietrichGebert/ponytail
node ponytail/scripts/cursor-hooks.js install
```

`--project`를 붙이면 `~/.cursor/hooks.json` 대신 그 저장소의 `.cursor/hooks.json`에 합친다. 기존 훅은 유지한다. 엔트리는 클론한 디렉터리의 `node`를 부르므로, 폴더를 옮기면 다시 설치한다. `node`가 비대화형 셸의 PATH에 있어야 한다.

새 채팅을 열면 `sessionStart`로 기본 레벨 규칙이 들어온다. `/ponytail lite`, `full`, `ultra`, `off`는 슬래시 메뉴가 아니라 일반 메시지로 보낸다. 서브에이전트는 Cursor의 `subagentStart`가 컨텍스트를 넣지 못해 규칙 없이 돌고, 클라우드 에이전트는 `sessionStart` 자체가 안 탄다. 해제는 `node ponytail/scripts/cursor-hooks.js uninstall`이다.

---

## Graphify

[Graphify](https://github.com/Graphify-Labs/graphify)는 코드, 문서, SQL, 설정, PDF를 로컬 지식 그래프로 만들고, 에이전트가 파일을 처음부터 읽는 대신 그 그래프에 묻게 한다. 이 글이 다루는 것은 호스팅 제품이 아니라 오픈소스 CLI다. PyPI 패키지 이름은 `graphifyy`이고, 치는 명령은 `graphify`다. 이름이 비슷한 다른 패키지는 Graphify Labs 것이 아니다.

코드는 tree-sitter로 로컬에서 뽑는다. 이 구간은 모델도 API 키도 쓰지 않는다. 문서·논문·이미지는 의미 추출이라 도우미의 모델을 탈 수 있다. 코드만 보려면 `graphify extract . --code-only`가 그 경계를 명령으로 고정한다.

토큰이 줄어드는 폭은 말뭉치 크기에 따라 달라진다. 저장소 README의 예시에서 파일 6개짜리 합성 라이브러리는 약 1배, 코드·논문·이미지가 섞인 52개 파일은 질의당 71.5배였다. 파일이 컨텍스트에 다 들어가는 저장소에서는 이득이 토큰보다 구조 쪽에 가깝다. 그래프를 만든 뒤 `graphify benchmark`가, 그래프를 읽는 토큰과 파일을 전부 읽는 토큰을 나란히 보여 준다.

![코드는 tree-sitter로 로컬 그래프가 되고, 에이전트는 파일 전문 대신 query로 묻는다. 6개 파일은 약 1배, 52개 파일은 약 71배](/img/post/2026/11/graphify_local_graph.webp){: #magnific width="1280" height="720"}

6 FILES와 52 FILES는 같은 파이프의 단계가 아니다. 작은 말뭉치와 큰 말뭉치에서 질의당 토큰이 얼마나 줄었는지 저장소가 적어 둔 두 예시다. 코드 추출에는 API 키가 없고, 문서·이미지의 의미 추출만 모델을 탈 수 있다.

필요 환경은 Python 3.11.5–3.14다. uv가 Python을 알아서 받아 온다. uv가 없으면 macOS에서는 `brew install uv`를 먼저 친다.

### Claude Code

`graphify install`에 플랫폼을 안 주면 Claude Code가 기본이다. 사용자 홈에 스킬을 넣고, `CLAUDE.md`와 파일을 읽기 전 훅을 써서 그래프를 먼저 보게 한다.

```bash
uv tool install graphifyy
graphify install
```

그 저장소에만 넣고 커밋하려면 루트에서 `--project`를 붙인다.

```bash
graphify install --project
```

Claude Code를 그 디렉터리에서 열고 다음을 보낸다.

```text
/graphify .
```

결과 폴더 이름은 `graphify-out/`이다. `graph.html`, `GRAPH_REPORT.md`, `graph.json`, 변경된 파일만 다시 처리하는 `cache/`가 들어간다. 이 폴더는 생성물이므로 `.gitignore`에 넣는다. 갱신은 `uv tool upgrade graphifyy` 뒤에 `graphify install`을 다시 친다.

### Cursor

Cursor용 등록은 플랫폼을 이름까지 적는다. 사용자 단위가 기본이고, 팀과 파일을 맞추려면 저장소 루트에서 `--project`를 쓴다. 설치기는 `.cursor/rules/graphify.mdc`를 포함해 자기가 쓴 파일 목록을 출력한다. 커밋 전에 그 목록을 본다.

```bash
uv tool install graphifyy
graphify install --project --platform cursor
```

같은 일을 `graphify cursor install`로도 할 수 있다. 프로젝트에만 한정하려면 거기에 `--project`를 더한다. Cursor를 새로고침한 뒤 채팅에서 Graphify 스킬을 고르고 `/graphify .`를 보낸다. 그래프가 생긴 뒤에는 채팅에서 그래프를 근거로 묻고, 소스 파일과 `EXTRACTED` / `INFERRED` 구분을 같이 요구하면 된다.

터미널에서 그래프만 물을 수도 있다. 이 조회는 모델을 부르지 않는다.

```bash
graphify query "authentication flow"
graphify explain "build_graph"
graphify path "extract" "cluster"
graphify benchmark
```

코드 변경 뒤 그래프를 모델 없이 고치려면 `graphify update .`를, 저장할 때마다 고치려면 `graphify watch .`를 쓴다. `graphify hook install`은 커밋·체크아웃·머지 뒤에 그래프를 다시 만든다.

Ponytail 규칙 파일과 Graphify 규칙 파일은 같이 둬도 된다. 하는 일이 다르다. Ponytail 훅과 Ponytail 규칙 파일만 서로 배타다.

---

## OmniRoute

[OmniRoute](https://github.com/cheaper-inference/OmniRoute)는 여러 모델 제공사를 한 로컬 엔드포인트로 묶는 게이트웨이다. 대시보드는 `http://localhost:20128`, OpenAI 호환 API는 `http://localhost:20128/v1`이다.

```bash
npm install -g omniroute
```

npm 11 이후에는 설치 스크립트가 막힐 수 있다. 경고에 나온 패키지 이름을 `--allow-scripts`에 넣으라고 저장소 문서가 안내한다. 목록은 버전마다 달라지니, 그 설치가 출력한 이름을 쓴다.

### Claude Code

설정 명령이 프로파일을 써 준다. 2026-11-17 자 CLI 통합 문서 기준으로 `omniroute setup-claude`는 `~/.claude/profiles/<모델>/settings.json`에 모델별 프로파일을 만든다. 로컬 서버가 `localhost:20128`에서 떠 있어야 카탈로그를 가져온다.

```bash
omniroute setup-claude
omniroute launch --profile <프로파일>
```

`--only glm,kimi`처럼 모델 아이디를 걸러 쓸 수 있고, `--dry-run`은 쓰기 전에 결과를 보여 준다. 구독 계정을 제3자 게이트웨이로 우회하는 경로는 그 제품의 약관에 걸릴 수 있다. OmniRoute 문서도 일부 제공사를 `tos: avoid`로 표시하고 자동 라우팅에서 빼 둔다. 자기 키로 쓰는 제공사에 붙이는 용도로 두는 편이 안전하다.

### Cursor

2026-11-17 자 `docs/reference/CLI-TOOLS.md`(v3.8.55)의 카탈로그에서 Cursor IDE 항목의 `baseUrlSupport`는 `none`이다. 같은 표의 Cursor CLI는 `partial`이라, IDE와 CLI를 한 칸으로 읽으면 안 된다. `omniroute setup-cursor`는 파일을 쓰지 않고, 앱 안에서 손으로 넣을 단계만 출력한다. Cursor 설정이 SQLite에 있어서다.

유지관리자 설명도 같은 방향이다. Cursor 요금제의 포함 모델은 세션 토큰으로 서명된 비공개 프로토콜로 Cursor 서버를 타고, OpenAI 호환 API가 아니다. OmniRoute를 Cursor에 연결한다는 문구는 방향이 반대다. 내 API 키로 고른 모델을 Cursor의 커스텀 베이스 URL에 넣는 길이고, Cursor 포함 사용량을 OmniRoute 뒤로 빼 주는 길이 아니다.

그 커스텀 베이스 URL조차 `localhost`는 실패한다. 요청이 내 맥이 아니라 Cursor 서버에서 나가기 때문이다. 붙이려면 게이트웨이를 인터넷에 공개해야 하고, 그 주소는 API 키를 가진 프록시가 된다. 터널로 여는 구성은 이 글에서 적지 않는다. 요금제 사용량은 그 경로로도 줄지 않는다.

---

## Headroom

[Headroom](https://github.com/headroomlabs-ai/headroom)은 도구 출력, 로그, 파일, RAG 청크를 모델에 넣기 전에 압축하는 프록시이자 라이브러리다. README가 적는 폭은 코딩 에이전트에서 토큰 약 20%, JSON에서 60–95%다. 출력 토큰 절감은 반사실이라, `headroom output-savings`는 추정치와 신뢰 구간으로 보여 주고 그렇게 라벨을 붙인다.

![로그, 파일, 도구 출력이 Headroom 프록시를 지나 얇아진 뒤 모델로 간다. JSON이 가장 많이 줄어든다](/img/post/2026/11/headroom_compress.webp){: #magnific width="1280" height="720"}

이 압축은 요청이 프록시를 지나갈 때 일어난다. Claude Code는 `headroom wrap claude`가 그 경로를 잡아 준다.

CLI는 PyPI 패키지에만 있다. npm의 `headroom-ai`는 TypeScript SDK라 `headroom` 명령이 없다.

```bash
uv tool install --python 3.13 "headroom-ai[all]"
```

### Claude Code

프로젝트 디렉터리에서 한 줄이면 프록시를 띄우고, 그 프록시를 타도록 Claude Code를 실행한다. 이 세션의 프록시는 에이전트가 끝나면 같이 내려간다. 재부팅 뒤에도 살려 두려면 `headroom deploy` 쪽 문서의 상시 설치를 본다.

```bash
headroom wrap claude
```

되돌릴 때는 래퍼가 써 둔 설정을 지운다.

```bash
headroom unwrap claude
```

프록시가 떠 있는 동안 `headroom dashboard`로 절감량을 볼 수 있다. `headroom doctor`는 라우팅이 붙었는지 확인한다.

### Cursor

호환 표에서 Cursor 칸은 체크가 아니라 Manual setup이다. `headroom wrap cursor`는 Cursor를 프록시 뒤로 실행하지 않고, 프록시를 띄운 뒤 Settings → Models에 넣을 베이스 URL을 출력하고 그 프로세스를 잡아 둔다. 공식 이슈 답변은 이 경로가 자신의 API 키로 여는 OpenAI 호환 엔드포인트에만 적용된다고 적는다. Cursor Ultra 포함 모델은 Cursor 백엔드를 타므로, 키 없이 베이스 URL만 Headroom으로 바꿔도 Ultra 할당량이 Headroom을 지나가지 않는다.

수동 설정이 가리키는 주소도 `127.0.0.1`이다. OmniRoute와 같은 이유로, Cursor 서버에서 나가는 요청은 그 주소에 닿지 않는다.

---

## 로컬 프록시가 Cursor에서 멈추는 자리

![Claude Code는 내 맥의 localhost를 지나 제공사로 간다. Cursor 클라우드에서 나가는 요청은 그 포트에 닿지 않는다](/img/post/2026/11/localhost_proxy_wall.webp){: #magnific width="1280" height="720"}

Ponytail과 Graphify는 요청 경로를 바꾸지 않는다. 하나는 규칙 파일이고, 하나는 내 디스크의 그래프와 그 그래프를 먼저 보라고 적은 규칙이다. Cursor 채팅이 Cursor 서버로 나가도 둘은 그 앞에서 동작한다.

OmniRoute와 Headroom은 요청이 모델 회사에 도착하기 전에 내 컴퓨터의 포트를 지나야 한다. Claude Code는 프로세스가 내 맥에서 뜨고 `ANTHROPIC_BASE_URL` 같은 값으로 `localhost`를 본다. Cursor IDE의 포함 모델은 앱이 서버에 요청을 올리고, 서버가 모델을 호출한다. 그 서버는 내 맥의 `localhost`를 모른다.

그래서 Cursor에서 토큰을 줄이려면 규칙과 그래프를 먼저 둔다. 제공사를 묶거나 도구 출력을 압축하려면 Claude Code 세션에 프록시를 붙인다.

| 상황 | 쓸 것 |
| --- | --- |
| Cursor에서 구현량이 늘어 출력이 길 때 | Ponytail 규칙 파일. 이미 `.mdc`가 있으면 추가 설치 없음 |
| Cursor에서 세기를 대화 중에 바꿀 때 | Ponytail 훅. 규칙 파일과 동시에 켜지 않음 |
| 여러 파일에 걸친 질문을 파일 전문 대신 그래프로 | Graphify. 적용 전 `graphify benchmark` |
| 파일이 적어 그래프 이득이 작을 때 | 코드만이라면 `graphify extract . --code-only`로 구조만 뽑아 두고, 토큰 절감은 기대하지 않음 |
| Claude Code에서 여러 키를 한 엔드포인트로 | `omniroute setup-claude`. 자기 키만 |
| Claude Code에서 로그·파일·도구 출력을 줄여 보낼 때 | `headroom wrap claude` |

---

## 참고

- Ponytail: [github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), [INSTALL.md](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md), [Cursor 훅 한계](https://github.com/DietrichGebert/ponytail/blob/main/docs/cursor-hooks.md)
- Graphify CLI: [github.com/Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify), [설치](https://docs.graphify.com/open-source/installation), [Cursor](https://docs.graphify.com/open-source/agents/cursor), [명령](https://docs.graphify.com/open-source/configuration/cli)
- OmniRoute: [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [CLI 통합 (v3.8.55)](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.55/docs/guides/CLI-INTEGRATIONS.md), [CLI 카탈로그](https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.55/docs/reference/CLI-TOOLS.md)
- Headroom: [github.com/headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom), [프록시](https://docs.headroomlabs.ai/docs/proxy)
