---
layout: post
title: "[DEVELOP] Meta Muse, 프론트엔드에서 확인할 것과 쓰는 법"

subtitle: "Wonder, Spark, Ember 중 무엇을 어디에 쓰는지, 켜기 전에 볼 것, 우리 저장소에서 직접 재는 법."

date: 2026-12-10 16:30:00

author: "lim.Chuck"
catalog: true
header-mask: 0.4

categories:
  - DEVELOP

tags:
  - Meta
  - Muse
  - Muse Spark
  - Muse Code
  - Cursor
  - AI 코딩 에이전트
  - 프론트엔드
---

{% include post/develop_contents.md %}

> 2026년 12월 10일, [Meta Model API 문서](https://dev.meta.ai/docs/models)와 [Meta 개발자 블로그](https://dev.meta.ai/resources/blog), [Cursor 모델 문서](https://cursor.com/docs/models/muse-spark-1-3)를 기준으로 적는다. 가격과 모델 이름은 자주 바뀐다. 벤치마크 수치는 Meta가 낸 값이라 적지 않는다. 우리 저장소에서 재는 방법을 적는다.

---

## Muse가 무엇인가

Muse는 Meta Superintelligence Labs의 모델 묶음이다. 프론트엔드가 보는 것은 코딩·에이전트용 세 줄이다. 문서는 셋을 이렇게 나눈다.

| 모델 | 모델 ID | 문서의 설명 | 가격(100만 토큰, 입력 / 출력) |
| --- | --- | --- | --- |
| Muse Wonder | `muse-wonder-1.0` | 가장 강한 모델. 여러 파일의 큰 변경, 오래 걸리는 작업. 프리뷰 | $4 / $20 |
| Muse Spark | `muse-spark-1.3` | 대규모 에이전트·코딩 작업. 새 작업에는 1.3을 권장 | $1.25 / $4.25 |
| Muse Ember | `muse-ember-1.1` | 같은 요청을 더 싸게. 서브에이전트, 반복 작업, 대량 처리 | $0.07 / $0.35 |

세 모델 모두 입력은 텍스트, 이미지, 영상, 오디오, PDF이고 출력은 텍스트다. Spark와 Wonder의 컨텍스트 창은 1,048,576 토큰이다. 가격은 [Wonder 출시글](https://dev.meta.ai/resources/blog/build-with-muse-wonder), [Spark 1.2 출시글](https://dev.meta.ai/resources/blog/build-with-muse-code), [Ember 1.1 출시글](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)의 정가다.

그 밖에 이미지 생성(`muse-image-1.0`), 음성 받아쓰기, SAM 3.1이 있고, 가중치를 내려받는 `Muse Spark Open`과 `Muse Glimmer`도 있다. 이 글은 코딩 세 줄만 본다.

Meta의 권장은 짝짓기다. 큰 모델이 계획하고, Ember가 반복 작업을 맡는다.

---

## 어디서 쓰나

| 경로 | 한 줄 | 비고 |
| --- | --- | --- |
| Cursor | 모델 목록에서 선택 | Spark 1.3이 들어 있다. Teams·Enterprise는 관리자가 Meta 제공자를 켜야 보인다 |
| Muse Code | 터미널·CI용 코딩 에이전트 | `curl -fsSL https://dev.meta.ai/install.sh \| bash` 뒤 `muse` |
| Meta Model API | 직접 호출 | OpenAI SDK 호환. base URL `https://api.meta.ai/v1` |
| 다른 에이전트 | OpenCode, Claude Code 등 | OpenAI 형식은 Responses·Chat Completions, Claude 계열은 Messages 형식 |

Cursor 문서는 Spark 1.3을 "이전 플래그십"으로 적고 Wonder를 권한다. 목록에 무엇이 보이는지는 계정마다 다르니 열어 확인한다. Cursor의 Spark 1.3은 컨텍스트가 300k이고, Max Mode에서 1M이다. Meta의 1M과 같은 값이 아니다.

OpenAI SDK를 이미 쓰는 서버나 스크립트라면 세 값만 바꾼다.

```ts
import OpenAI from 'openai';

const apiKey = process.env.MODEL_API_KEY;
if (!apiKey) throw new Error('MODEL_API_KEY is not set');

const client = new OpenAI({
  baseURL: 'https://api.meta.ai/v1',
  apiKey,
});

const res = await client.chat.completions.create({
  model: 'muse-spark-1.3',
  messages: [{ role: 'user', content: '이 컴포넌트의 접근성 문제를 찾아줘' }],
});
```

Muse Code는 처음 열면 작업 폴더를 믿을지 묻는다. 믿으면 그 폴더의 스킬, 규칙, 훅을 읽는다. 승인과 OS 샌드박스는 첫 실행부터 켜져 있다고 문서가 적는다. CI에서는 `muse exec "…"`와 `META_API_KEY`다.

---

## 켜기 전에 볼 것

프론트엔드 팀이 먼저 확인할 순서다.

### 1. 모델 ID로 데이터 정책이 갈린다

Spark에는 Standard와 Contributor 두 가지가 있다.

| ID | 내용 사용 |
| --- | --- |
| `muse-spark-1.3` | 학습에 쓰지 않는다고 문서가 적는다 |
| `muse-spark-1.3-contributor` | 앞으로의 Meta 모델 학습에 쓸 수 있다. 대신 싸다 |

ID 끝의 `-contributor` 하나가 다르다. 회사 저장소와 사내 디자인 시스템에는 Standard만 쓴다. Muse Code는 contributor 요금제로 시작한다고 [출시글](https://dev.meta.ai/resources/blog/build-with-muse-code)이 적는다. 쓰는 모델 ID가 무엇인지 첫 세션에서 본다. 보안팀이 있다면 Meta의 [약관과 Geographic Use Policy](https://dev.meta.ai/docs/models)도 같이 본다. 모델은 나라별로 쓸 수 있는 곳이 다르다.

### 2. 이미지를 넣으면 무엇이 달라지나

프론트엔드에서 가장 눈에 띄는 쪽이다. Spark 출시글은 두 가지 흐름을 든다.

- 에이전트가 Playwright 같은 브라우저 도구로 자기가 만든 페이지를 열고, 렌더된 화면을 보고, 고친다.
- 에러 스크린샷을 받으면 파일을 열기 전에 어느 컴포넌트가 깨졌는지 짚는다.

둘 다 Meta의 쿡북 예시다. 우리 앱에서도 되는지는 별개다. 레이아웃 버그 스크린샷 다섯 장을 모아 같은 질문을 해 본다. 맞힌 개수와, 고친 뒤 화면이 정말 바뀌었는지를 센다.

### 3. 추론 토큰이 출력으로 청구된다

Spark는 추론 모델이다. 답하기 전에 생각하고, 그 토큰이 `reasoning_tokens`로 찍혀 출력 단가로 청구된다. `reasoning_effort`로 깊이를 고른다. 1.3은 `minimal`부터 `max`까지, 기본은 `high`다. Cursor는 여섯 단계로 노출한다.

버튼 색 바꾸기에 `max`를 쓸 이유는 없다. 작은 수정은 `low`나 `minimal`, 여러 파일을 건드리는 리팩터링만 올린다. 한 가지 더. 시스템 지침은 `system`보다 `developer` 메시지에 두라고 문서가 권한다.

### 4. 버전마다 빠진 것이 있다

- Spark 1.3은 오디오 이해가 완전하지 않다. 오디오는 1.2나 Muse Voice Transcribe를 쓰라고 문서가 적는다.
- Spark 1.1은 Muse Code에서 못 쓴다.
- Wonder는 프리뷰다. 상위 변종인 Wonder Full은 Muse Code 구독에서만 쓴다.
- Ember 1.1은 12월 15일 23:59(PST)까지 무료 이벤트 중이다. 끝나면 정가다.

---

## 프론트엔드에서 어떻게 쓰나

Meta 문서는 이렇게 쓰라고 한다. 아래 표는 그 문장을 프론트엔드 일에 옮긴 내 제안이다. Meta가 이 표대로 말한 것은 아니다.

| 일 | 모델 | 이유 |
| --- | --- | --- |
| 여러 컴포넌트·라우트에 걸친 리팩터링, 마이그레이션 계획 | Wonder 또는 Spark 1.3 | 계획과 여러 파일 수정 |
| 화면이 깨진 스크린샷에서 원인 찾기 | Spark 1.3 | 이미지 입력과 도구 호출 |
| 같은 변환을 파일 수십 개에 반복(클래스명, 훅 교체, 번역 키 정리) | Ember 1.1 | 단가가 낮고 병렬로 돌리는 용도 |
| 한 파일의 작은 수정 | Spark의 낮은 effort 또는 Ember | 추론 토큰을 아낌 |
| 프로토타입, 3D·시각 효과 | Ember 1.1, 안 되면 Spark | 1.1이 시각·3D 코드를 개선했다고 Meta가 적는다. 결과물은 직접 열어 본다 |

패턴은 하나다. 큰 모델이 `AGENTS.md`와 작업 목록을 만들고, Ember가 항목마다 한 파일씩 바꾼다. 그 항목에는 끝났는지 볼 명령을 붙인다.

```text
이 작업의 끝 조건
- pnpm tsc --noEmit
- pnpm lint
- pnpm test --run src/components/Button
- 변경한 화면의 스크린샷 두 장(390, 1440)
```

Meta의 Spark 쿡북도 테스트 하나를 심판으로 둔 에이전트 루프를 보여 준다. 프론트엔드에서는 심판을 하나 더 둔다. 눈이다. 마지막 스크린샷은 사람이 본다.

---

## 우리 저장소에서 재는 법

벤치마크 표는 우리 컴포넌트를 모른다. 같은 과제 세 개로 모델 둘만 비교한다.

1. 최근에 머지한 작은 PR 하나를 골라, 그 PR 이전 커밋에서 같은 요구를 준다.
2. 같은 규칙 파일, 같은 도구, 같은 끝 조건으로 두 모델을 돌린다.
3. 아래 표를 채운다.

| 볼 것 | 어떻게 |
| --- | --- |
| 통과 | `tsc`, `lint`, 테스트가 한 번에 통과했는지 |
| 되돌림 | 사람이 고친 줄 수. `git diff --stat`으로 |
| 재사용 | 기존 컴포넌트, 토큰, 훅을 썼는지 새로 만들었는지 |
| 접근성 | 포커스, 라벨, 키보드. 눈으로 한 번 |
| 반응형 | 390과 1440에서 스크린샷 |
| 번들 | 의존성을 새로 넣었는지, 빌드 크기 |
| 비용 | 한 과제의 입력, 출력, 추론 토큰 |
| 시간 | 첫 결과가 나올 때까지, 끝까지 |

세 과제로 결론 내지 않는다. 같은 모델이 두 번 다르게 답할 수 있다. 한 과제를 두 번씩 돌린다.

---

## 놓치기 쉬운 것

- 모델 이름에 속지 않는다. Cursor, Muse Code, API가 같은 ID를 같은 설정으로 부르는지 확인한다. 컨텍스트와 기본 effort가 다를 수 있다.
- 에이전트가 만든 화면은 디자인 시스템 규칙을 모른다. 색과 간격 토큰은 규칙 파일에 적는다. 이 블로그의 [디자인 스킬 글](/develop/2026/12/07/cursor-design-skills/)처럼 방향을 정해 주는 스킬과 같이 쓴다.
- 이미지 입력은 비용이 있다. 전체 화면을 매번 넣지 말고, 문제 영역을 잘라서 넣는다.
- 승인과 샌드박스를 끄고 시작하지 않는다. 한 번 고친 뒤에는 `git diff`를 직접 본다.
- 이벤트 가격은 12월 15일에 끝난다. 그 뒤 비용으로 다시 계산한다.

---

## 참고

- 모델 목록과 가격: [Models](https://dev.meta.ai/docs/models), [Muse Spark](https://dev.meta.ai/docs/muse-spark)
- 시작하기: [Quickstart](https://dev.meta.ai/docs/quickstart), [Muse Code](https://dev.meta.ai/docs/muse-code)
- 출시글: [Muse Spark 1.1, Model API](https://dev.meta.ai/resources/blog/build-with-muse-spark), [Muse Spark 1.2, Muse Code](https://dev.meta.ai/resources/blog/build-with-muse-code), [Muse Wonder](https://dev.meta.ai/resources/blog/build-with-muse-wonder), [Muse Ember 1.1](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)
- Cursor에서 쓰기: [Muse Spark 1.3](https://cursor.com/docs/models/muse-spark-1-3)
