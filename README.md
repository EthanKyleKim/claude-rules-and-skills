# claude-rules-and-skills

프로젝트에 종속되지 않는, 어떤 코드베이스에서도 재사용 가능한 **AI 코딩 에이전트(Claude Code 등)용 룰과 스킬** 모음입니다.

- **룰·스킬 본문은 영어**로 작성되어 있습니다(에이전트가 소비하는 지침이므로). 아래 카탈로그의 **설명만 한국어**입니다.
- 특정 제품·레포에 묶인 항목(디자인 토큰 파일 경로, 팀 PR 규약, Storybook/Figma 파이프라인 등)은 제외했고, 보편 원칙만 남기거나 일반화했습니다.

## 사용법

- **룰**: `rules/*.md`를 프로젝트의 `.claude/rules/`(또는 `.cursor/rules/`)에 두거나, 루트 `CLAUDE.md`에서 참조하세요.
- **스킬**: `skills/<name>/`를 `~/.claude/skills/`(전역) 또는 프로젝트 `.claude/skills/`에 복사하세요.
- **전역 선호**: `global-preferences.md`의 내용을 `~/.claude/CLAUDE.md`에 붙여넣으면 모든 프로젝트에 적용됩니다.

---

## Skills

### `running-review-campaigns`
코드베이스를 **여러 차원(버그·보안·성능·품질·유지보수성)**으로 리뷰하고 다수의 수정을 적용하는 "찾아서 고치기" 캠페인 방법론. 핵심: ① 모든 발견은 검증 전까지 가설 — 실제 코드로 적대적 검증해 거짓양성을 걸러낸다, ② 대형 배치를 한 변경으로 적용하지 말고 **파일이 겹치지 않는 작은 단위/PR로 분할**한다(그래야 리뷰 가능하고 병합충돌을 줄인다), ③ 테스트가 인코딩한 동작을 바꿔야 하면 말없이 덮어쓰지 말고 중단·보고, ④ 단위별 검증뿐 아니라 **단위들이 충돌 없이 병합되고 결합 빌드가 통과**하는지까지 확인.

### `cleanup`
파일/기능을 **안전하게 제거**할 때. 삭제 전에 전체 의존성(임포트·배럴 재익스포트·라우트 정의·목 데이터·타입·훅 사용)을 grep으로 분석하고, 영향 범위(저·중·고)를 사용자에게 먼저 보여준 뒤, 모든 참조를 같은 세션에서 함께 정리하고, 마지막에 잔여 참조 0건 + 타입체크로 검증한다. "전체 영향 분석 없이 삭제 금지"가 핵심.

### `commit`
스테이징된 변경에서 **영문 전용 커밋 메시지**를 생성한다. 보호 브랜치(main/develop/master)면 타입별 피처 브랜치를 먼저 만들고, 선택적으로 push + PR까지. Conventional-commit 타입(`feat`/`fix`/`perf`/`refactor`/`chore`/...)이 릴리스 라벨·버전 범프로 매핑되며, 브랜치 prefix는 커밋 타입과 일치해야 한다. 비밀값/`.env`는 절대 스테이징하지 않는다.

---

## Rules

### `testing-fundamentals.md`
좋은 단위 테스트를 **어떻게** 쓰는가(보편 원칙). F.I.R.S.T(빠르게·독립적·반복가능·자가검증·적시), AAA(Arrange/Act/Assert), 구현이 아닌 **동작**을 테스트, 명세처럼 네이밍, 엣지케이스를 추측 말고 공식으로 도출(경계값·null/NaN·에러 경로), 경계에서만 목, 테스트에 로직 금지, 진짜 TDD의 RED→GREEN→REFACTOR.

### `testing-policy.md`
**언제** 테스트를 쓰고 쓰지 않는가. 조용히 깨지고·분기가 있고·목 비용이 낮은 로직만 작성한다. 기존 테스트는 **ADD 기본, EDIT 금지** — 변경이 기존 테스트를 깨면 멈추고 보고(말없이 재작성 금지). 카테고리별 우선순위(보안 경계·API 클라이언트 코어·비즈니스 필터/정렬·데이터 변환 = Must) 표 포함.

### `react-patterns.md`
React/TypeScript 코드 규칙. 번들 최적화(배럴 임포트 금지, 비핵심 라우트 `React.lazy` 기본), 재렌더 방지(`memo`+`displayName` 한 쌍, derived state는 렌더에서 계산, functional setState, 컴포넌트 내부 컴포넌트 정의 금지, stable-instance-memo 함정), 렌더 안전성, TypeScript 엄격성(no `any`, `strict` 패밀리, 제네릭 함수에 `ReturnType` 금지).

### `context-patterns.md`
React Context 사용 규칙. `undefined`로 초기화 + Provider 밖 사용 시 throw하는 가드 훅, Context(인증·테마·동기 가용 필요) vs 서버 데이터 캐시(TanStack Query) 구분, **value를 `useMemo`로 메모이즈** + 메서드는 `useCallback`, Provider는 의존성 순서로 중첩.

### `performance-patterns.md`
60fps 유지(애니메이션·가상화 중심). paint vs compositor 속성 선택 — `box-shadow`/`background`를 매 프레임 보간하지 말고 **정적 레이어 두 개를 opacity로 크로스페이드**. 가상화 행 핫패스(행 내부 훅을 부모로 호이스트, 무거운 래퍼는 조건부, 행 루트에 `contain`), 최적화 우선순위(속성 축 전환 → 핫패스 밖으로 → 조건부 렌더 → containment)와 "측정 없이 5개 쌓지 말 것".

### `api-patterns.md`
API & 데이터 패칭 패턴. 도메인별 파일 분리, 구조화된 타입드 에러, TanStack Query v5(중앙 `queryKeys`, `queryOptions()` 팩토리, `useInfiniteQuery` 중복제거, 낙관적 업데이트 + 롤백, 데이터 행위 기반 캐시 티어), 스펙 우선 필드 검증, `use*Data` 훅 설계.

### `hook-patterns.md`
커스텀 훅 규칙. 공유 훅(2+ 기능에서 사용) vs 기능 훅 위치, `use` 접두·`use*Data`·`useIs<Breakpoint>` 네이밍, React 18 패턴(외부 구독은 `useSyncExternalStore`, 잦은 값은 `useRef`, 비싼 초기값은 lazy init), 항상 정리(cleanup)/`AbortController`, 공유 훅에서 직접 REST 호출 금지(실시간 구독은 예외).

### `utils-patterns.md`
공유 유틸 함수 규칙. 순수 함수(부수효과·DOM 접근 금지, JSX 반환 `.tsx`는 예외), nullable 입력에 안전한 기본값 반환, 정의 전 중복 검색·관심사별 파일 분리, 색상/스타일 유틸은 하드코딩 hex 대신 CSS 변수, 테스트는 프로젝트 테스트 정책 적용.

### `design-system-styling.md`
디자인 토큰 시스템 + 컴포넌트 라이브러리를 쓰는 프로젝트의 보편 스타일링 규칙. 컴포넌트 코드에 하드코딩 색상(hex/rgb/rgba) 금지 → 시맨틱 토큰, **모든 색은 라이트/다크 둘 다에서 동작**(다크모드 버그 1순위), raw HTML 대신 DS 컴포넌트, 타이포는 유틸 클래스, 값 도메인당 **단일 매핑 함수**, 정의/생성 전 검색.

### `debugging-discipline.md`
버그 처리 순서(실제 사고에서 도출). ① 먼저 재현, 코드는 그 다음, ② "빠진 가드"는 가설일 뿐 — 이미 처리하는 메커니즘이 있는지 먼저 탐색하고 인과사슬을 추적, ③ "예전엔 됐다"면 `git log -S`로 히스토리 확인, ④ 인과사슬 완성 전 "근본원인 식별" 단정 금지, ⑤ 의심되면 revert가 싸다(틀린 수정은 비싸다).

---

## Global preferences

### `global-preferences.md`
모든 프로젝트에 적용할 에이전트 작업 선호. 한국어 소통 시 한국어 응답·주석, 이중언어 커밋, env 변수 선호, 룰/스킬은 영문, **가정 전 검증**(외부 도구·프레임워크는 최신 표준 웹검색), `rg`/`fd` 사용, 전문가로 대우·직설·진실 우선·기본 회의주의·강한 반론 제시 등.

---

## License

MIT — see [LICENSE](./LICENSE).
