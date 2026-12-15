<div align="center">

<img src="assets/logo.svg" alt="my-fe-harness" width="112" height="112" />

# my-fe-harness

**Claude Code용 프론트엔드 컨벤션 하네스**

규칙은 컨텍스트로 *주입*, 규칙은 ESLint로 *잠그고*, 안전장치는 훅으로 *차단*, 구조는 코드에서 *되읽어 검증*.

[![CI](https://github.com/KimDanwoo/my-fe-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/KimDanwoo/my-fe-harness/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
![node](https://img.shields.io/badge/node-%E2%89%A518-3C873A.svg)
![dependencies](https://img.shields.io/badge/dependencies-0-3C873A.svg)
![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin%20%2B%20npx-8B5CF6.svg)

</div>

---

컨벤션이 위키에 흩어져 아무도(사람도, AI도) 안 읽는 문제를 해결한다.
규칙을 한 곳(`rules/`)에 정의하고 각 프로젝트의 `.claude/rules/`로 배포하면,
Claude Code가 **해당 파일을 편집할 때 자동으로 로드**해 일관된 스타일로 짜게 만든다.

다만 문서로만 둔 규칙은 LLM도 사람도 언젠가 어기고, 코드는 주입 시점 뒤로 계속 자란다.
그래서 이 하네스는 네 축으로 동작한다.

| 축 | 언제 | 무엇 | 성격 |
|---|---|---|---|
| **1. 규칙** | 관련 파일을 편집할 때 | 해당 규칙 팩이 컨텍스트로 로드된다 | 권고 |
| **2. 잠금** | 파일을 고칠 때 · 편집기 · CI | 규칙 문서의 `잠금:` 줄에 적힌 ESLint 규칙이 위반을 에러로 막는다 | 강제 |
| **3. 안전장치** | 도구 실행 **직전** | `PreToolUse` 훅이 비밀·치명적 삭제를 차단하고, 검증 없는 커밋·리뷰 없는 PR을 기록한다(강제 모드면 막는다) | 강제 |
| **4. 되읽기** | 원할 때 · CI | `check`가 실제 코드 전체에서 구조 위반을 찾아낸다 | 검증 |

## 빠른 시작

```bash
# 새 프로젝트 — init 한 번으로 규칙·훅·ESLint 설정·의존성·CI까지
npx github:KimDanwoo/my-fe-harness init --yes --fsd

# Claude Code 플러그인 — 안전장치·검증 게이트·lint 훅이 모든 프로젝트에서 자동으로 켜진다
/plugin marketplace add KimDanwoo/my-fe-harness
/plugin install my-fe-harness@my-fe-harness
```

→ `safety`·`typescript`·`patterns`·`react`(감지한 프레임워크) 규칙이 `.claude/rules/`에 깔리고, 같은 규칙을 잠그는
`eslint.config.mjs`와 CI가 함께 깔린다([`init` 한 번으로 까는 것](#init-한-번으로-까는-것)).
Claude가 고친 파일은 lint 훅이, 사람이 쓴 코드는 편집기·`lint` 스크립트·CI가 **같은 규칙 모듈**로 검사한다.
같은 규칙이 `AGENTS.md`에도 들어가 **Codex 등 AGENTS.md를 읽는 에이전트도 지킨다**([Codex·다른 에이전트](#codex다른-에이전트--agentsmd)).
접근성·폼·테스트 등은 필요할 때 `add`로 얹는다.

---

# 1. 규칙 팩

**과잉 제약 없이 깔끔한 스타일이 딱 나오게** — 기본은 린 코어만, 나머지는 필요할 때 얹는다.

코어 팩은 원칙 나열이 아니라 **❌/✅ 대조 예시**로 쓴다.
LLM에게는 "이렇게 하라"는 문장보다 **틀린 코드와 옳은 코드를 나란히 보여주는 것**이 훨씬 잘 먹힌다.
옵션 팩은 핵심 원칙 몇 줄로 얇게 유지한다.

**코어 (권장 기본)** — `add core react` (또는 `core vue`)

| 팩 | 별칭 | 내용 |
|---|---|---|
| `safety` | `security`, `guard` | **항상 자동 포함·최우선** — 비밀·외부 입력·XSS·토큰·의존성 가드레일 |
| `typescript` | `ts` | `unknown` 좁히기 · `as` 대신 검증/`satisfies` · 판별 유니온 · 배럴 |
| `patterns` | `pattern`, `clean` | 선언형 · early return · 조건 네이밍 · 분기 대신 매핑 |
| `react` | | 이펙트 패칭 금지 · 이벤트 vs 이펙트 · 훅 최상위 · `key`로 상태 리셋 |
| `vue` | | `computed` vs `watch` · `reactive` 구조분해 · `defineModel` · 컴포저블 반응성 |

**옵션 (필요할 때만 `add`)**

| 팩 | 별칭 | 내용 |
|---|---|---|
| `a11y` | `accessibility` | 웹 접근성(WCAG AA) — 시맨틱·키보드·포커스·ARIA·대비 |
| `styling` | `style`, `design`, `tokens` | 디자인 토큰·테마·다크모드·반응형·모션 |
| `forms` | `form` | 스키마 검증·상태·제출·폼 라이브러리 |
| `frontend` | `front`, `fe` | 데이터·에러·SEO·성능·국제화 |
| `testing` | `test` | 동작 중심 테스트·Testing Library·flaky 방지 |
| `commit` | `git` | Conventional Commits, 원자적 커밋 |
| `monorepo` | `mono` | pnpm workspace 구조·의존 방향 |

> `safety`는 어떤 설치에도 **항상 자동 포함**된다.
> `add all`은 코어+옵션 12팩 전부(무거움) — 보통은 `core`로 충분하다.

## 폴더 구조 팩 — 하나만 선택

| 구조 | 별칭 | 적합 규모 | 의존 방향 |
|---|---|---|---|
| `fsd` | | 중·대규모 | `app→pages→features→entities→shared` (widgets는 [공식 비권장](https://github.com/feature-sliced/documentation/pull/933) — 기존 프로젝트만 검사) |
| `feature-based` | `feature` | 중규모 | `app→pages→features→shared` (기능 단위 응집) |
| `layered` | `classic` | 소규모·프로토타입 | `pages→(components·hooks·api·stores)→(utils·types·constants)` |

- 규칙 설치 + `src/` 스캐폴드(레이어별 역할·의존 규칙 README)가 함께 된다.
- 각 규칙에 **"이 코드 어디에 두지?" 배치 결정 규칙**, **안티패턴**, **❌/✅ import 예시**가 들어 있다.
- 구조 팩끼리는 상충하므로 `add all`에 포함되지 않는다 — 명시적으로 하나만 고른다.
- 여기 적힌 의존 방향이 곧 [`check`](#4-되읽기--check로-구조-부식-점검)의 판정 근거다.

## 규칙 로딩 — 토큰 최소화 설계

`paths:` frontmatter가 **없는** 규칙만 세션 시작에 로드되고, 있는 규칙은 매칭 파일을 다룰 때만 로드된다
([공식 문서](https://docs.claude.com/en/docs/claude-code/memory)). 공식 문서도 컨텍스트를 아끼는 수단으로
path 스코핑을 지목한다 — *"Use path-scoped rules to load instructions only when Claude works with matching files."*

그래서 이 하네스는 **가드레일만 항상 로드하고 나머지는 전부 스코핑한다.**

| 규칙 | `paths` | 로드 시점 |
|---|---|---|
| `safety` | (없음) | **항상 · 최우선** — 안전장치 |
| `commit` | (없음) | **항상** — 커밋 규칙(파일 경로 없음) |
| `typescript` | `**/*.{ts,tsx,mts,cts}` | TS 파일 편집 시 |
| `react` | `**/*.{tsx,jsx}` | 컴포넌트 파일 편집 시 |
| `vue` | `**/*.vue` | SFC 편집 시 |
| `a11y` | `**/*.{tsx,jsx,vue,svelte,astro,html}` | 마크업·컴포넌트 편집 시 |
| `styling` | `**/*.{css,scss,less,tsx,jsx,vue,svelte,astro}` | 컴포넌트·스타일 편집 시 |
| `forms` | `**/*.{tsx,jsx,vue,svelte}` | 컴포넌트 편집 시 |
| `patterns`·`frontend` | 코드 파일 전체 | 코드 편집 시 |
| `testing` | `**/*.{test,spec}.*`·`__tests__/**` | 테스트 파일 편집 시 |
| `monorepo` | `apps/**`·`packages/**`·워크스페이스 설정 | 패키지 경계 작업 시 |
| `fsd`·`feature-based`·`layered` | `src/**/*` | `src/` 작업 시 |

- 순수 `.ts` 훅·컴포저블 파일에는 React/Vue **컴포넌트** 규칙이 안 걸릴 수 있으나,
  `safety`·`typescript`·`patterns`는 그대로 적용된다.
- 특정 규칙을 항상 로드하고 싶으면 그 파일의 `paths:` frontmatter를 지운다.

### 실제로 얼마나 드나 — 측정치

추정이 아니라 [`InstructionsLoaded` 훅](https://docs.claude.com/en/docs/claude-code/hooks)으로 로드 시점을 직접 찍었다.
동일한 프로젝트 두 벌(규칙 있음/없음)에 `.tsx` 2개와 `.ts` 1개를 두고 **한 턴에 셋 다 읽혔다.**
환경: Claude Code 2.1.221, 설치 구성 = `core react` + `fsd`.

```
load_reason=session_start    _stack.md, safety.md
load_reason=path_glob_match  patterns.md, react.md, typescript.md, fsd.md   ← prompt_id 하나에 각 1회
```

**파일마다 재주입되지 않는다.** 한 턴에서 매칭 파일을 셋 읽었는데 `react.md`는 정확히 한 번 로드됐다.
훅 페이로드에 `prompt_id` 필드가 있으므로 스코프는 아무리 커도 **프롬프트 단위**이지 파일 단위가 아니다.

| | 토큰 |
|---|---:|
| 항상 로드 (`safety`+`commit`+`_stack`) | 850 ~ 1,100 |
| \+ `.tsx` 편집 (린 코어) | 3,300 ~ 4,200 |
| \+ `src/*.tsx` 편집 (린 코어 + `fsd`) | 4,100 ~ 5,200 |
| \+ `src/*.tsx` 편집 (`add all` + `fsd`) | 5,000 ~ 6,300 |

토큰 수는 문자 비율 기반 **추정 범위**다(한글은 토크나이저에 불리해 상·하한을 함께 냈다).
반면 아래 기준선은 실측이다 — 규칙을 하나도 안 깐 쪽도 사소한 프롬프트 하나에 **약 90,000 토큰**을 썼다.
전역 CLAUDE.md·플러그인·MCP 도구 정의가 이미 그만큼 차지한다.
**하네스가 얹는 4~5천은 그 위의 약 5%다.**

**아직 확인되지 않은 것**: 같은 세션의 *다음* 프롬프트에서 재주입되는지.
`--resume`은 프로세스를 새로 띄우므로 이 질문의 답이 될 수 없다. 재주입되더라도 내용이 동일하므로
프롬프트 캐시에 걸릴 가능성이 높지만, **그건 측정하지 않았다.**
긴 세션 중간에 `/context`를 두 번 찍으면 30초에 확정된다.

> 결론: `add all`(5,000~6,300)보다 **린 코어(3,300~4,200)를 쓰라**는 권장은 취향이 아니라 측정에 근거한다.
> 코어 팩이 두꺼운 건 의도한 거래다 — 규칙이 얇아 에이전트가 안 지키면
> 잘못 짠 코드를 발견하고 고치는 왕복이 생기고, 그 왕복 한 번이 규칙 전체보다 비싸다.

---

# 2. 잠금 — 규칙을 ESLint로

규칙 문서는 권고라서, 막는 장치가 없으면 LLM이 그 자리에 어긴 코드를 박아 넣는다.
그래서 각 규칙 문서의 절 끝에 `잠금:` 줄로 그 절의 규칙 중 ESLint가 강제하는 것을 적고, 하네스가 그 규칙을 켠다.
적힌 규칙이 막는 항목만 기계가 지키고, 나머지는 판단이 필요한 권고다. 문서와 실제 설정이 어긋나지 않게 테스트(`test/ruleDocs`)가 양쪽을 대조한다.

| 규칙 | 막는 것 | 문서 |
|---|---|---|
| `no-nested-ternary` · `complexity`(10) · `max-depth`(3) · `max-lines-per-function`(120) | 중첩 삼항, 복잡한·깊은·긴 함수 | `patterns` |
| `no-magic-numbers`(TS면 `@typescript-eslint/no-magic-numbers`) | 컴포넌트·훅의 이름 없는 숫자(`-1·0·1·2·100` 제외, `config/`·`constants`·테스트 제외) | `patterns` |
| `harness/named-condition` | `if`·삼항·`while` 조건에 바로 쓴 `&&`·`\|\|`, `is`·`has`·`should`·`can`이 아닌 조건 변수 이름 | `patterns` |
| `harness/no-comment` | 주석·JSDoc(도구 지시문·shebang 제외) | `patterns` |
| `harness/component-body` · `harness/no-direct-effect` | 컴포넌트 본문의 핸들러 아닌 함수·중첩 컴포넌트, 직접 부른 `useEffect`·`useLayoutEffect`(Next `error`·`global-error` 파일 제외) | `patterns` |
| `harness/max-props` · `harness/no-store-passthrough` · `harness/component-markup` · `max-lines`(250) | props 6개 이상, 구독한 store 값 릴레이, JSX 깊이 5·HTML 요소 15개 초과, 긴 컴포넌트 파일 | `patterns` |
| `harness/no-relative-import` | 별칭이 있는 프로젝트의 `./`·`../` import(`--fix`로 별칭 경로로 바뀐다) | `typescript`·`fsd` |
| `fsd/*` 6개 | 레이어 방향·공개 API·세그먼트 구조 등 — [FSD 구조 잠금](#fsd-구조-잠금--fsdoptions) | `fsd` |

- `harness/*`는 의존성 0인 ESLint 플러그인(`scripts/lint-guard-plugin.mjs`), 기본 잠금 묶음은 `scripts/lint-guard-baseline.mjs`, `fsd/*`는 `scripts/lint-guard-fsd.mjs`에 있다.
  lint 훅과 프로젝트 `eslint.config`가 **같은 모듈**을 가져다 쓴다.
- 테스트 파일은 매직넘버·컴포넌트 본문·함수 길이 잠금에서 빠진다. 규칙 끄는 인라인 주석(`eslint-disable`)은 무시된다(`noInlineConfig`) — 예외는 설정 파일 한 곳에만 둔다.

## 린트 강제 훅 — Claude가 고친 파일을 그 자리에서

`lint-guard.mjs`는 **그 프로젝트의 ESLint 설정**에 하네스 기본 잠금을 얹어 Claude의 작업을 검사한다.

| 이벤트 | 하는 일 |
|---|---|
| `PostToolUse` (Write·Edit·MultiEdit) | 방금 고친 파일만 ESLint로 검사해, 에러를 exit 2로 Claude에게 되돌린다 — 그 자리에서 고치게 한다 |
| `Stop` | 이번 작업에서 바뀐 파일(`git diff HEAD` + 새 파일)에 에러가 남아 있으면 끝내지 못하게 한다. 같은 세션 3번까지만 막는다(무한 반복 방지) |

- **fail-open** — `node_modules/.bin/eslint`가 없는 프로젝트, ESLint 설정 오류, 시간 초과는 전부 통과.
- **어느 프로젝트에서든**: 프로젝트 ESLint가 있으면 그 설정 아래에 기본 잠금을 깔고, 없으면 `--global` 설치 때 받은 런타임(`~/.claude/my-fe-harness-runtime`)으로 기본 잠금만 검사한다.
  `fsd/*`는 프로젝트 설정에 `fsd()`가 있을 때만 돈다.
- 기존 lint 에러가 많은 프로젝트에서는 파일을 건드릴 때마다 그 파일의 에러를 같이 고치게 된다. 훅은 손댄 파일만 보므로 기존 부채는 그 파일을 고칠 때 함께 정리된다.
- 프로젝트가 ESLint 일괄 억제(`eslint-suppressions.json`)로 기존 부채를 묶어 두었어도, 훅은 빈 억제 파일(`--suppressions-location`)로 검사한다. 억제는 CI가 새 부채를 막는 장치이고, 손댄 파일은 부채까지 고친다.
- 고친 파일은 `eslint --fix`로 먼저 자동 수정하고, 끝낼 때는 그 세션·그 에이전트가 고친 파일만 본다. 서브에이전트 종료(SubagentStop)도 검사한다.
- 끄기: 환경변수 `MY_FE_HARNESS_LINT_GUARD=off`.

```bash
# 프로젝트에 린트 강제 훅 설치(.claude/settings.json의 PostToolUse·Stop에 병합, idempotent)
npx github:KimDanwoo/my-fe-harness lint-guard
```

## 프로젝트 lint·CI에서 같은 규칙 쓰기 — `my-fe-harness/eslint`

훅은 Claude가 고친 파일만 본다. 사람이 쓴 코드와 CI도 같은 기준을 받으려면 프로젝트 ESLint 설정이 하네스를 직접 가져다 쓴다.
규칙을 복사해 두지 않으므로 하네스를 올리면 프로젝트 규칙도 같이 바뀐다.
`init`이 이 설정·의존성·CI를 깔아 준다([`init` 한 번으로 까는 것](#init-한-번으로-까는-것)). 아래는 이미 있는 설정에 직접 합칠 때의 형태다.

```js
// eslint.config.mjs — devDependencies에 "my-fe-harness": "github:KimDanwoo/my-fe-harness#<태그>"
import { quality } from 'my-fe-harness/eslint'

const projectConfigs = [/* 프로젝트 설정(파서·프레임워크 프리셋 등) */]
export default [...quality(projectConfigs), ...projectConfigs]
```

- `quality(projectConfigs)`는 훅의 기본 잠금과 같은 설정 배열이다. 프로젝트 설정을 넘기면 `@typescript-eslint` 사용 여부를 보고 매직넘버 규칙을 고른다.
- `plugin`은 `harness` 플러그인 객체다. 프로젝트가 `plugins: { harness: plugin }`으로 규칙을 직접 켤 수 있다.
- 프로젝트가 `harness` 플러그인을 이미 등록했으면 기본 잠금(훅의 덧씌움 포함)은 그 객체를 재사용한다. ESLint는 같은 이름에 다른 플러그인 객체를 등록하면 `Cannot redefine plugin` 에러를 낸다.
  재사용한 플러그인이 예전 버전이라 없는 규칙은 켜지 않는다(없는 규칙을 켜면 설정 에러로 훅이 잠금 전체를 건너뛴다). 훅 사본과 프로젝트가 고정한 태그는 함께 올린다.
- `quality()`를 인자 없이 부르면 `@typescript-eslint`가 없다고 보고 기본 `no-magic-numbers`를 켠다. TypeScript 프로젝트는 플러그인을 등록한 설정을 넘긴다.
- 도입하면 바뀌는 것: 규칙 끄는 인라인 주석(`eslint-disable`)이 무시된다(`noInlineConfig`), `public/`·`vendor/`·`generated/` 등은 검사하지 않는다,
  별칭이 있는 프로젝트의 `./`·`../` import가 에러가 된다(`--fix`로 바뀜). ESLint 9 이상(flat config)이 필요하다.

## FSD 구조 잠금 — `fsd(options)`

```js
import { fsd, quality } from 'my-fe-harness/eslint'

// Next App Router + FSD 공식 레이어 이름(_app·_pages), jotai 사용
export default [...quality(projectConfigs), ...projectConfigs, ...fsd({ next: true, jotai: true, layers: { app: '_app', pages: '_pages' } })]
```

| 규칙 | 막는 것 |
|---|---|
| `fsd/independent-slices` | 아래 레이어가 위를 import, 같은 레이어의 옆 슬라이스 import(entities의 교차 import 공개 API `A/@x/B`를 B가 쓰는 것은 허용) |
| `fsd/public-api` | 슬라이스 밖에서 세그먼트까지 들어가는 import, shared 항목 안쪽 import, 자기 공개 API 경유, 공개 API의 `export *` |
| `fsd/slice-structure` | 슬라이스 루트에 `index.ts` 외 파일, 목적 이름이 아닌 세그먼트(`ui`·`model`·`api`·`lib`·`config`·`assets`), 세그먼트 안 배럴, shared 도메인 폴더·큰 배럴, entities 밖의 `@x` |
| `fsd/component-file` | `ui/` 밖의 컴포넌트, 파일 이름과 다른 컴포넌트(한 파일 = 한 컴포넌트) |
| `fsd/routing-location` (`next`) | FSD app 레이어 안의 Next 라우팅 파일(`page`·`layout` 등) |
| `fsd/entity-state` (`jotai`) | 슬라이스 `model/` 밖에서 정의한 전역 atom |

- 레이어는 표준 역할(`app`·`pages`·`widgets`·`features`·`entities`·`shared`)로 판정하고, 폴더 이름은 `layers`로 바꾼다(예: `{ pages: 'views' }`).
  쓰지 않는 역할은 `false`로 끈다 — Next Pages Router의 `src/pages`가 FSD pages로 잡히지 않게 `{ pages: false }`. `srcDir` 기본값은 `src`.
- 옵션 오타(`layers`의 알 수 없는 역할, 빈 폴더 이름, `next`·`jotai`·`srcDir`·`layers` 밖의 키, 빈 `srcDir`)는 규칙을 조용히 끄지 않고 설정 로드 때 에러를 낸다.
- import 경로는 가장 가까운 tsconfig·jsconfig의 와일드카드 `paths`로 풀고, 없으면 `@<역할>/`·`@<폴더>/`를 그 레이어로 본다.
  `extends`로 상속한 `paths`, `references`로 나눈 tsconfig(Vite의 `tsconfig.app.json`), `baseUrl`만 쓰는 import는 읽지 않는다 — `paths`를 앱 tsconfig에 직접 둔다.
- 검사하는 import: `import`·`export … from`·`export *`·`import()`·타입 위치 `import()`. `require()`는 보지 않는다.
- `next: true`면 루트 `app/`·루트 파일도 공개 API 규칙을 받는다. 테스트 파일은 공개 API 규칙에서 빠진다.
- 파서는 프로젝트 설정이 맡는다(`.ts`·`.tsx`를 읽는 파서가 먼저 있어야 한다). 플러그인 이름은 `fsd`라 같은 이름의 다른 플러그인과 같이 쓰면 `Cannot redefine plugin`이 난다.
- 상대경로 금지는 `quality()`의 `harness/no-relative-import`가 맡는다(별칭이 있는 프로젝트에서 동작). 두 프리셋을 같이 쓴다.

---

# 3. 안전장치 — 권고 + 강제(2중 방어)

Claude Code는 `.claude/rules/`를 **컨텍스트(권고)로만** 취급한다 — 공식 문서도
"어떤 규칙도 LLM이 무시할 수 있으며, 무조건 막으려면 `PreToolUse` 훅을 쓰라"고 명시한다
([hooks 문서](https://docs.claude.com/en/docs/claude-code/hooks)). 코드 스타일은 ESLint가 잠그고, ESLint가 볼 수 없는 위험(비밀·삭제·커밋)은 규칙 문서와 훅 2층으로 막는다.

| 층 | 무엇 | 성격 |
|---|---|---|
| `safety.md` (규칙) | LLM에게 "왜"를 설명 — 항상 로드·최우선 | **권고** |
| `safety-guard.mjs` (훅) | 도구 실행 **전에** 위반을 물리적으로 차단 | **강제** |

강제 훅이 `PreToolUse`에서 막는 것 — LLM이 무시하려 해도 불가능:

1. **하드코딩된 실제 비밀** 쓰기(개인키·AWS·GitHub·OpenAI·Anthropic·Slack·Google·Stripe 등).
   `.env*` 파일은 예외(비밀의 정당한 위치).
2. **비밀 파일 커밋** — `.env`·`*.pem`·`id_rsa`·`credentials` 등의 `git add`/`commit`.
3. **치명적 삭제** — `rm -rf`로 루트(`/`)·홈(`~`·`$HOME`) 통째 삭제.

설계상 안전(=신뢰성):

- **정상 작업엔 무간섭** — 위 3가지 외에는 아무 출력 없이 통과. 컨텍스트·**토큰 0**, 방해 0.
- **fail-open** — 훅 내부 오류·미지의 입력은 전부 통과. 훅이 세션을 절대 깨지 않는다.
- **의존성 0** — 순수 Node 스크립트. 플러그인이면 자동, npx면 `guard`로 설치.

```bash
# 플러그인 없이 쓸 때 — 강제 훅을 프로젝트에 설치(.claude/settings.json 병합, idempotent)
npx github:KimDanwoo/my-fe-harness guard
```

> 오탐을 극도로 줄이려 **확실한 위반만** 막는다. 더 넓은 정책(예: `dangerouslySetInnerHTML` 차단)은
> 포크해서 `scripts/safety-guard.mjs`에 규칙을 추가하면 된다.

## 검증 게이트 — 증거 없이 커밋하지 않게, 리뷰 없이 PR을 올리지 않게, 변경이 자기 검사를 고치지 못하게

[Claude Code 팀의 검증 원칙](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)을 PreToolUse 훅으로 옮겼다(`verify-gate.mjs`).

| 대상 | 하는 일 | 모드 변수 |
|---|---|---|
| `git commit` | 이 세션이 마지막 커밋 뒤로 검증(verify 스킬·`pnpm verify`/`test`/`e2e`·playwright·vitest·pytest)을 돌렸는지 트랜스크립트로 확인. 커밋 메시지에 `Verified: none — 이유`를 쓰면 통과 | `MY_FE_HARNESS_VERIFY_GATE` |
| `gh pr create`(`gh pr new`) | 이 세션이 마지막 PR 생성 뒤로 **독립 리뷰**를 받았는지 확인 — `code-reviewer` 에이전트 호출, `code-review` 스킬, `ask-codex.py` 실행. PR 본문에 `Reviewed: none — 이유`를 쓰면 통과 | `MY_FE_HARNESS_REVIEW_GATE` |
| 검사 파일 편집 | `eslint.config.*`·`scripts/check-*`·`lintLocks.test.*`·`.claude/hooks/`·`.claude/settings.json`을 고치려면 사용자 승인(ask) | `MY_FE_HARNESS_VERIFY_GATE` |

- 모드: `observe`(기본 — 막지 않고 `~/.claude/my-fe-harness/verify-gate.log`에 기록) · `enforce` · `off`. 게이트마다 따로 켜고 끈다.
  새 게이트는 관찰 모드로 시작해 오탐을 확인한 뒤 강제로 바꾼다.
- 한 세션에서 같은 게이트에 두 번 막히면 그다음은 통과시킨다(갇히지 않게). 커밋 게이트와 리뷰 게이트는 따로 센다.
- 실패했거나 훅에 막힌 커밋·PR 시도는 "마지막 커밋·PR"로 치지 않는다 — 리뷰를 받고 `gh pr create`가 네트워크 오류로 실패해도 다시 리뷰할 필요가 없다.
- 리뷰 지적을 고친 뒤 다시 리뷰받을 필요는 없다(같은 작업의 리뷰를 반복하지 않게). 다음 PR부터 새 리뷰가 필요하다.
- 한계: 트랜스크립트로는 리뷰어를 **불렀는지**만 안다 — 리뷰어에게 결론을 넘기지 않았는지, 리뷰가 성공했는지는 보지 않는다.
  `--body-file`로 본문을 넘기면 `Reviewed: none`이 명령에 보이지 않으니 명령에 함께 적는다. `gh api`로 PR을 만드는 경로는 보지 않는다.

```bash
npx github:KimDanwoo/my-fe-harness verify-gate --global
```

## verify 스킬 틀 — `verify-skill`

커밋·PR 전에 "실제로 앱을 띄워 증거로 확인"하는 절차(`verify` 스킬)와 기준 커밋 대비 화면 비교 스크립트를 대상 프로젝트에 깐다.

```bash
npx github:KimDanwoo/my-fe-harness verify-skill   # 프로젝트 루트에서(프로젝트 전용, --global 없음)
```

- 깔리는 파일: `.claude/skills/verify/SKILL.md`, `scripts/verify/{run.mjs, playwright.verify.config.ts, screens.ts, screens.verify.ts}`. 기존 파일은 `--force` 없이는 보존하고, `uninstall`이 우리가 쓴 그대로인 파일만 걷어낸다.
- 프로젝트 맞춤: package.json scripts에서 빠른 검사(`verify`·`lint`·`typecheck`·`test`)·빌드·e2e(`e2e`·`test:e2e`) 명령을, 락 파일로 패키지 매니저(못 찾으면 pnpm)를 감지해 SKILL.md에 채운다.
- 경로 목록 `screens.ts`: Next.js App Router는 `app/**/page.*`(없으면 `src/app`)에서 동적 세그먼트(`[..]`)·병렬 슬롯(`@..`)·비공개 폴더(`_..`) 없는 경로를,
  Astro는 `src/pages/**/*.astro·.md·.mdx`에서 채운다. 못 찾으면 `['/']`와 채우라는 안내를 남긴다.
- 서버 실행: Next는 `next start`, Astro는 `astro preview`, 그 외는 `preview` 스크립트(`pnpm preview`).
- 자동으로 하지 않는 것: `@playwright/test` 설치(없으면 SKILL.md와 출력에 설치 명령 안내), tsconfig·vitest·ESLint 제외 설정(안내만). `.gitignore`에는 `/.verify/`를 추가한다.

---

# 4. 되읽기 — `check`로 구조 부식 점검

규칙은 설치 시점에 주입되지만 코드는 그 뒤로 계속 자란다.
**설치한 구조 규칙이 지금 코드에서 지켜지고 있는지**는 코드를 되읽어야만 알 수 있다.

```bash
npx github:KimDanwoo/my-fe-harness check
```

```
구조 점검 [fsd] — 프로젝트 ESLint의 fsd 규칙, 파일 92개

  ✖ src/entities/user/ui/UserCard.tsx:1
      fsd/independent-slices  —  entities에서 상위 레이어 features를 참조할 수 없다.
  ✖ src/_pages/home/ui/HomePage.tsx:3
      fsd/public-api  —  …

  위반 2건 — .claude/rules/fsd.md 의 의존 방향 규칙을 보세요.
```

- **FSD는 규칙이 한 곳에만 있다.** `check`가 따로 판정하지 않고 프로젝트 ESLint(`eslint.config`의 `fsd()`)를 돌려 `fsd/*` 결과만 보여준다.
  레이어 이름(`layers`)·`srcDir`·별칭이 편집기·CI와 똑같이 적용되고, 프로젝트 전체를 돌리므로 Next 루트 `app/`의 공개 API 위반도 잡는다.
  ESLint가 없거나, 설정에 `fsd` 규칙이 없거나, ESLint가 읽지 못한 파일(문법 오류)이 있으면 **실패(종료 코드 1)**한다 — 조용히 통과시키지 않는다.
- **feature-based·layered**는 대응하는 ESLint 규칙이 없어 하네스가 import를 직접 스캔한다. 아래→위 import, 옆 슬라이스 직접 참조, 배럴 우회 deep import 셋만 판정하고,
  `tsconfig`/`jsconfig`의 path alias를 그대로 해석한다. 상대경로·외부 패키지·슬라이스 없는 레이어 내부 경로는 위반이 아니다(오탐 방지).
- **볼 곳을 좁혀줄 뿐 자동 수정하지 않는다.** 위반이 있으면 **종료 코드 1** — CI에 그대로 걸 수 있다.

## 스택·컨벤션 스탬프

설치 시 `package.json`·`tsconfig`·소스 디렉토리를 감지해 `.claude/rules/_stack.md`에 기록한다.
**보편 규칙 팩으로는 쓸 수 없고 이 코드베이스에서만 읽어낼 수 있는 사실**을 에이전트 컨텍스트에 고정한다.

- **스택** — 프레임워크(React/Vue/Next)·모노레포 여부·설치된 팩.
  Claude가 **스택과 맞지 않는 규칙은 무시**하도록 돕는다(규칙 파일 자체에도 "적용 조건"이 있어 이중 방어).
- **실제로 쓰는 것** — 데이터/상태·폼/검증·스타일·테스트·API 라이브러리, `src/` 최상위 구조, import alias.
  이미 `jotai`를 쓰는데 `zustand`를 새로 끌어오거나, alias 대신 상대경로로 뒤집히거나,
  구조 밖에 새 디렉토리를 만드는 사고를 줄인다.

**낡음 감지** — 스탬프는 설치 시점 스냅샷이라 **나중에 라이브러리를 깔면 조용히 낡는다.**
낡은 사실은 사실이 없는 것보다 나쁘므로(에이전트가 없는 라이브러리를 쓴다),
`status`가 지금 프로젝트 상태로 스탬프를 다시 렌더해 파일과 비교하고 **다를 때만** 경고한다 → `update`로 갱신.
의존성뿐 아니라 `src/` 구조·alias 변경도 같이 잡히며, 별도 상태를 저장하지 않는다.

전부 결정론적 감지이고 **사실만 적는다** — 판정·권고는 규칙 팩의 몫이다.
감지 단계가 실패하면 그 항목만 비운다(fail-open).
스택도 컨벤션도 하나도 감지되지 않는 프로젝트에서는 항상-로드되는 이 파일을 아예 만들지 않는다.

---

# 설치

## A. Claude Code 플러그인

```
/plugin marketplace add KimDanwoo/my-fe-harness
/plugin install my-fe-harness@my-fe-harness
```

설치하면 모든 프로젝트에서 **안전장치 훅·검증 게이트(관찰 모드)·린트 강제 훅이 자동 활성화**되고(`hooks/hooks.json`),
TS/React/Vue·커밋·구조 작업 시 규칙 요약을 적용하는 **스킬**과 아래 슬래시 커맨드가 붙는다.
플러그인은 `eslint.config.mjs`·의존성·CI를 프로젝트에 깔지 않는다 — 편집기·CI까지 같은 잠금을 받으려면 프로젝트마다 `init`을 돌린다.

| 커맨드 | 하는 일 |
|---|---|
| `/my-fe-harness:install` | 원하는 팩을 프로젝트 `.claude/rules/`에 영구 설치 |
| `/my-fe-harness:scaffold [구조]` | 폴더 구조 선택 스캐폴드 |
| `/my-fe-harness:check` | 구조 팩의 의존 방향이 실제 코드에서 지켜지는지 점검 |
| `/my-fe-harness:status` | 설치된 규칙·훅과 수정 여부, 스탬프 낡음 표시 |
| `/my-fe-harness:update` | 안 건드린 규칙만 최신 원본으로 갱신 |
| `/my-fe-harness:guard` | (플러그인 없이 쓸 때) 강제 훅을 프로젝트에 설치 |
| `/my-fe-harness:uninstall` | 설치한 규칙·훅을 안전하게 걷어냄(해시 검증, 수정본 보존) |
| `/my-fe-harness:list` | 설치할 수 있는 팩·구조 목록 |

직접 불러 쓰는 작업 스킬도 함께 들어 있다. 자동으로 발동하지 않고 이름을 입력할 때만 실행된다.

| 스킬 | 하는 일 |
|---|---|
| `/my-fe-harness:state-machine-hunter` | 앱에 숨은 암묵적 상태 머신을 찾아 UX·DX·AX를 함께 개선할 결정을 내린다 |
| `/my-fe-harness:bug-triager` | 버그를 빈도×심각도(각 1–10)로 점수화 — 곱이 25 미만이면 코드를 건드리지 않고 이슈로만 남긴다(등록 전 확인) |
| `/my-fe-harness:ci-auditor [실행 횟수]` | `gh`로 최근 CI 실행(기본 150회)을 대기·셋업·실행 세 단계로 나눠 가장 느린 작업 5개를 보고한다(코드 수정 없음) |

## B. npx CLI (의존성 0)

```bash
# 대화형: package.json에서 프레임워크 자동 감지 → 규칙 팩·폴더 구조 선택 → 훅·ESLint·CI까지
npx github:KimDanwoo/my-fe-harness init

# 묻지 않고: 감지한 권장 팩 + FSD 구조
npx github:KimDanwoo/my-fe-harness init --yes --fsd
```

### `init` 한 번으로 까는 것

규칙 문서만 깔면 Claude가 고친 파일만 훅이 검사한다. 사람이 쓴 코드·편집기·CI도 같은 규칙을 받도록 `init`은 아래를 순서대로 깐다.
이미 있는 파일·스크립트·의존성은 덮어쓰지 않고, 깐 것은 매니페스트에 기록해 `status`·`uninstall`이 다룬다.

| 순서 | 깔리는 것 |
|---|---|
| 1 | 규칙 팩(`.claude/rules/`)·`AGENTS.md` 블록 → 폴더 구조(고른 경우) |
| 2 | 안전장치 훅(`guard`) · 린트 강제 훅(`lint-guard`) · 검증 게이트(`verify-gate`, 관찰 모드) |
| 3 | `eslint.config.mjs` — `quality()` + (FSD 구조인 TypeScript 프로젝트면) `fsd()`. Next·jotai·`src/_app`·`src/_pages`를 감지해 옵션을 채우고, `.claude/`·빌드 산출물은 무시한다 |
| 4 | `package.json` — 없을 때만 `my-fe-harness`(`#v<지금 버전>` 고정)·`eslint`·`typescript-eslint`·`typescript`(TS일 때), `lint`·`typecheck` 스크립트 |
| 5 | 의존성 설치 — lockfile로 감지한 매니저(pnpm·npm·yarn·bun)로 설치. `--no-install`이면 건너뛰고 설치 명령을 안내한다 |
| 6 | `.github/workflows/harness.yml` — PR·main 푸시에 설치 → `lint` → `typecheck`(스크립트가 있을 때). 권한은 `contents: read` |

- **이미 ESLint 설정이 있으면** 그대로 두고, `my-fe-harness/eslint`를 쓰지 않으면 합칠 예시를 출력한다. 하네스 의존성도 추가하지 않는다.
- **옛 `.eslintrc*`나 ESLint 8 이하면** 설정을 만들지 않고 flat config(ESLint 9 이상)로 옮기라고 안내한다.
- **모노레포 하위 앱**에서 돌리면 lockfile을 git 루트까지 올라가며 찾고, workflow는 git 루트에 앱별 이름(`harness-apps-web.yml`)으로 두고 `working-directory`를 그 앱으로 잡는다. `.nvmrc`·`.node-version`이 있으면 그 Node 버전을 쓴다.
- **lockfile이 없으면** 실행한 매니저(npx·pnpm dlx 등)를, 그것도 없으면 npm을 쓰고, CI는 고정 설치·캐시 없이 설치한다. yarn Berry는 `--immutable`과 corepack을 쓴다.
- `package.json`이 깨져 있으면 아무것도 쓰기 전에 멈춘다.
- 이미 `lint`·`eslint`를 돌리는 workflow가 있으면 `harness.yml`을 만들지 않는다(CI 중복 방지).
- `--global`이면 프로젝트 lint·CI 설정은 건너뛴다(프로젝트 전용).

| 명령 | 하는 일 |
|---|---|
| `add core react` | **권장(린)** — 코어 + 프레임워크. 깔끔한 스타일에 필요한 최소 |
| `add a11y styling` | 옵션 팩 얹기 |
| `add all` | 코어+옵션 12팩 전부 (무거움, 구조 팩 제외) |
| `scaffold feature-based` | 폴더 구조 스캐폴드 + 해당 규칙 설치 (인자 없으면 대화형) |
| `guard` | 안전장치 강제 훅 설치 (`.claude/settings.json` 병합, idempotent) |
| `check` | 구조 의존 방향 점검 — 위반 시 종료 코드 1 (fsd는 프로젝트 ESLint의 fsd 규칙 결과) |
| `status` | 설치·수정 현황 + 스탬프 낡음 여부 |
| `update` | 안 건드린 규칙만 최신 원본으로 (수정본 보존) |
| `uninstall` | 우리가 쓴 그대로인 파일만 안전 삭제 (별칭 `unsync`) |
| `list` · `--version` | 팩·구조 목록 · 버전 |

```bash
# 전역 — 모든 프로젝트에 적용 (~/.claude)
npx github:KimDanwoo/my-fe-harness add core --global
npx github:KimDanwoo/my-fe-harness guard --global      # 안전장치를 항상 켜둠

# 걷어내기 전 미리보기
npx github:KimDanwoo/my-fe-harness uninstall --dry-run
```

`--global`은 Codex가 설치돼 있으면(`~/.codex` 또는 `CODEX_HOME`) `~/.codex/AGENTS.md`에도 규칙 블록을 넣는다.

**옵션** — `--all` 규칙 팩 전체 · `--structure <id>` 구조 지정 · `--fsd` = `--structure fsd` ·
`-t, --target <경로>` 대상 프로젝트 · `-g, --global` `~/.claude`에 설치 ·
`--no-agents` AGENTS.md 블록 생략(Claude 전용) · `-y, --yes` init을 묻지 않고 진행 · `--no-install` init의 의존성 설치 생략 ·
`--force` 덮어쓰기 · `--dry-run` 미리보기 · `-v, --version` · `-h, --help`

CI 등 비-TTY 환경에서는 `init --yes`(구조는 `--structure`·`--fsd`)를 쓰거나 팩·구조를 인자로 지정한다
(예: `add ts react --structure feature-based`). npm에 배포했다면 `npx my-fe-harness init`으로 바로 쓸 수 있다.

## 설치 결과

`init --yes --fsd` 기준:

```
my-project/
├── AGENTS.md                         # 마커 블록에 같은 규칙 — Codex 등이 읽음(블록 밖 내용은 보존)
├── eslint.config.mjs                 # quality() + fsd()(TS) — 편집기·lint 스크립트·CI가 쓰는 잠금(이미 있으면 유지)
├── package.json                      # my-fe-harness·eslint 등 devDependencies, lint·typecheck 스크립트(없을 때만 추가)
├── .github/workflows/harness.yml     # PR·main 푸시에 lint·typecheck(이미 lint를 돌리는 workflow가 있으면 생략)
├── .claude/
│   ├── .my-fe-harness-manifest.json  # 설치본 sha256 기록 — 안전한 update·uninstall용
│   ├── settings.json                 # 안전장치·검증 게이트·린트 강제 훅 배선(기존 내용에 병합)
│   ├── hooks/                        # 훅 스크립트와 기본 잠금 모듈
│   └── rules/                        # 선택한 팩 — Claude Code가 자동 로드
│       ├── _stack.md                 # 감지된 스택·컨벤션 스탬프
│       ├── safety.md  typescript.md  patterns.md  react.md
│       └── fsd.md                    # 선택한 구조 규칙 (배치 규칙 + 안티패턴 + 잠금)
└── src/                              # 선택한 구조로 스캐폴드 (레이어별 README 포함)
```

- 기존 파일은 절대 덮어쓰지 않는다(`--force`를 명시했을 때만).
- 구버전 Claude Code처럼 `.claude/rules/` 자동 로드가 없는 환경에서는
  CLAUDE.md에 `@.claude/rules/typescript.md` 형태로 import 한 줄을 추가하면 된다.
- Next.js에서 `fsd`/`feature-based`를 쓰면 `app`·`pages`가 라우팅 폴더와 충돌하므로 둘 다 `_app`·`_pages`로 바꾼다(FSD 공식 Next.js 가이드). `init`은 `src/_app`·`src/_pages`가 있으면 `fsd()`의 `layers`에 넣고, feature-based의 `check`는 `_` 접두 레이어 폴더를 같은 레이어로 본다.

## Codex·다른 에이전트 — AGENTS.md

Codex는 `.claude/rules/`를 읽지 않고 `AGENTS.md`를 읽는다(전역 `~/.codex/AGENTS.md` → 프로젝트 루트부터 현재 폴더까지).
그래서 `add`·`update`는 **설치된 `.claude/rules/` 규칙을 그대로** `AGENTS.md`의 마커 블록 하나로 내보낸다.

| | Claude Code | Codex 등 |
|---|---|---|
| 프로젝트 | `.claude/rules/` | `<프로젝트>/AGENTS.md` |
| 전역(`--global`) | `~/.claude/rules/` | `~/.codex/AGENTS.md` (Codex 홈이 있을 때만) |

- **원본은 `.claude/rules/`** — 규칙을 고쳤으면 `update`로 블록에 반영한다. 블록을 직접 고치면 `update`·`uninstall`이 보존한다(덮어쓰기는 `--force`).
- `<!-- my-fe-harness:start -->`~`end` 밖의 사용자 내용은 건드리지 않는다. 마커가 깨져 있으면 손대지 않고 알린다.
- AGENTS.md에는 경로별 로드가 없어 블록 전체가 항상 읽힌다. 각 규칙의 `paths`는 `> 적용 대상:` 한 줄로 옮겨 적용 범위를 알려준다.
- 크기: 권장 `core react` 블록은 약 11KB. 파일이 커지면 경고한다 — Codex는 합쳐진 지침에 크기 상한(`project_doc_max_bytes`)이 있다.
- 같은 위치에 `AGENTS.override.md`가 있으면 Codex가 그 파일을 우선하므로 경고한다.
- 강제 훅(`safety-guard`)은 Claude Code 전용이다. Codex에는 규칙(권고)만 적용된다.

## 생애주기 — 안전한 갱신·걷어내기

설치 매니페스트(`.my-fe-harness-manifest.json`)에 **우리가 쓴 각 파일의 sha256**을 기록한다.
아래 세 명령이 전부 이 해시를 근거로 동작하므로, **직접 편집한 파일은 절대 잃지 않는다.**

| 명령 | 동작 |
|---|---|
| `status` | 파일별로 `원본 그대로` / `수정됨` / `없음(삭제됨)`을 표시. 스탬프가 낡았으면 함께 경고 |
| `update` | **해시가 일치하는 파일만** 최신 원본으로 교체. 수정한 파일은 `보존(수정됨)` |
| `uninstall` | 해시가 **정확히 일치할 때만** 삭제. `settings.json`에서는 우리 훅 엔트리만 제거 |

`uninstall`은 매니페스트 경로가 `.claude` 밖을 가리키면(변조된 매니페스트) 건너뛴다 —
파일 단위 삭제만 하며 재귀 삭제는 하지 않는다.

---

# 팀 규칙으로 커스터마이즈

1. 이 저장소를 포크한다.
2. `rules/*.md`를 팀 규칙으로 수정하거나, 새 팩을 추가하고 `src/packs.mjs`에 등록한다.
   구조를 추가하려면 `src/structures.mjs`에 레이어 정의(`rank`·`sliceLayers` 포함)를 등록한다 —
   그 정의가 곧 `check`의 판정 근거가 된다.
3. 팀원들은 포크 저장소로 위 설치 방법 A/B를 그대로 사용한다.

규칙 파일은 순수 마크다운이라 Claude 외에 Cursor 등 다른 도구로도 변환·재사용하기 쉽다.

# 프로젝트 구조

```
my-fe-harness/
├── assets/logo.svg        # 대표 아이콘
├── rules/                 # 규칙 팩 원본 (단일 진실원천, safety.md 포함)
├── bin/ src/              # 의존성 0개 npx CLI (init·add·check·status·update·uninstall)
├── scripts/               # 훅 스크립트(safety-guard·verify-gate·lint-guard)와 ESLint 진입점(eslint.mjs = my-fe-harness/eslint)
├── hooks/hooks.json       # 플러그인 훅 배선(PreToolUse·PostToolUse·Stop·SubagentStop)
├── commands/              # 플러그인 슬래시 커맨드
├── skills/                # 플러그인 스킬 (컨벤션 자동 적용 + 직접 호출 작업 스킬)
├── test/                  # node:test 검증 스위트
├── .github/workflows/     # CI (Node 18/20/22)
└── .claude-plugin/        # plugin.json + marketplace.json
```

# 개발 · 테스트

의존성 0. 테스트는 Node 내장 러너를 쓴다.

```bash
npm test        # 또는 node --test
```

- `test/structure` — 팩↔파일 정합성, JSON 유효성, 경로 스코핑, `node --check`.
- `test/cli` — `add`/`scaffold`/`guard`/`check`/`status`/`update`/`uninstall`/`init`/`--global`/자동 감지
- `test/initProject` — `init`의 ESLint 설정·package.json·CI 생성과 보존 규칙, 모노레포, `uninstall`, ESLint로 넘긴 FSD `check`(런타임이 있으면 실제 ESLint로 생성 설정 로드)
  \+ 매니페스트·스탬프 낡음·구조 위반 판정·경로 탈출 방어 (임시 디렉토리, 실제 `~` 미변경).
- `test/guard` — 비밀·비밀 파일 커밋·`rm -rf` 차단 + 오탐 방지 매트릭스.
- `test/ruleDocs` — 규칙 문서의 `잠금:` 줄과 실제로 켜지는 ESLint 규칙이 서로 빠짐없이 맞는지, 문서에 적은 `harness/`·`fsd/` 규칙 이름이 실재하는지.
- 그 밖에 규칙별(`namedCondition`·`noComment`·`componentBody`·`noRelativeImport`·`fsd`)·훅별(`lintGuard`·`verifyGate`) 테스트가 있다.

# License

MIT
