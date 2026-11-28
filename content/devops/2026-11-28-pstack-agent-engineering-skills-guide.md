---
title: "pstack 가이드: AI 코딩 에이전트에 수석 엔지니어의 규율을 심는 스킬 스택"
tags:
  - pstack
  - ai-agent
  - skills
  - claude-code
  - codex
  - cursor
  - devops
  - workflow
  - engineering
  - harness-engineering
---

AI 코딩 에이전트(Claude Code, Codex, Cursor, OpenCode 등)가 개발 현장의 표준 도구로 자리 잡으면서, 엔지니어들의 고민도 달라지고 있습니다. 초기에는 "AI가 코드를 얼마나 잘 짜는가"에 집중했다면, 이제는 "**AI가 즉흥적으로 코드를 망가뜨리지 않고, 시니어 엔지니어처럼 일관된 규율과 검증 절차를 따르게 할 수 있는가**"가 핵심 과제가 되었습니다.

실제로 많은 개발자가 AI 에이전트와 협업하면서 다음과 같은 문제를 겪습니다.
* 문제의 근본 원인을 파악하지 않고 겉으로 드러난 에러만 덮는 **임시방편 패치(Band-aid fix)**
* 실제 런타임 검증 없이 "테스트를 통과했습니다"라고 선언하는 **근거 없는 확신**
* 불필요한 주석, 장황한 미사여구, 과잉 엔지니어링이 뒤섞인 이른바 **AI Slop**

이러한 한계를 정면으로 해결하기 위해 등장한 오픈소스 에이전트 스킬 스택이 바로 Poteto가 만든 **[pstack (`backnotprop/pstack`)](https://github.com/backnotprop/pstack)** 입니다. 이 글에서는 `pstack`의 핵심 개념부터 기존 에이전트 워크플로우와의 차이점, 실전에서 바로 활용할 수 있는 주요 스킬, 그리고 전체 스킬·원칙·플레이북 카탈로그까지 한 번에 정리합니다.

---

## 1. pstack이란 무엇인가?

**pstack**은 Cursor, Claude Code, Codex, Pi, OpenCode 등 다양한 AI 코딩 에이전트 환경에서 **수석 엔지니어(Staff/Principal Engineer) 수준의 엄격하고 과학적인 엔지니어링 프로세스**를 강제하기 위해 설계된 **Agent Skills, 원칙(Principles), 플레이북(Playbooks) 모음**입니다.

단순한 프롬프트 템플릿 모음이 아니라, 작업의 성격에 따라 에이전트의 사고 과정과 검증 절차를 구조화하는 3계층 체계로 구성되어 있습니다.

![pstack 3계층 아키텍처](/images/pstack-architecture.svg)

1. **모듈식 스킬 (Modular Skills):** `SKILL.md` 표준 포맷으로 작성되어 에이전트 환경에 필요한 기능만 독립적으로 설치하고 호출할 수 있습니다.
2. **엔지니어링 원칙 (24 Principles):** 근본 원인 해결, 컨텍스트 윈도우 보호, 증거 기반 증명 등 에이전트가 모든 턴에서 준수해야 하는 불변의 행동 규범입니다.
3. **표준 플레이북 (Standard Playbooks):** 버그 수정, 성능 최적화, 리팩토링, PR 생성 및 자율 머지까지 작업 유형별 표준 실행 절차를 정의합니다.

### 에이전트 하네스(Agent Harness) 관점에서 본 pstack

최근 AI 엔지니어링에서는 모델 성능 자체를 높이는 것만큼 **에이전트 하네스(Agent Harness)** 설계가 중요해지고 있습니다. 여기서 **하네스(Harness)** 란 말의 안장이나 안전벨트처럼, **LLM 모델 바깥에서 에이전트의 사고 순서·도구 사용·검증 절차·실패 복구를 감싸 제어하는 외부 제어 프레임(가드레일과 실행 루프의 총합)** 을 뜻합니다.

모델이 아무리 뛰어나도 하네스가 없으면 에이전트는 매 턴 즉흥적으로 판단하고, 검증 없이 "완료했다"고 답하거나, 컨텍스트가 길어질수록 초기 제약을 잊어버립니다. **`pstack`은 특정 벤더에 종속되지 않는 순수 마크다운(`SKILL.md`) 기반의 엔지니어링 하네스**로 동작하며, 에이전트 런타임을 다음 4가지 축으로 단단히 묶어줍니다.

* **사고 및 컨텍스트 하네스:** `how`, `why`, `in-your-own-words`, `principle-guard-the-context-window`를 통해 코드를 만지기 전 요구사항과 기존 설계 의도를 먼저 정렬하고 컨텍스트 오염을 차단합니다.
* **검증 및 품질 게이트 하네스:** `tdd`, `principle-prove-it-works`, `correct`, `unslop`이 일종의 자동화된 품질 관문 역할을 하여, 실제 런타임 증거와 테스트 통과 없이는 작업을 종결할 수 없게 만듭니다.
* **하네스 자체 진화 (`eval` & `principle-encode-lessons-in-structure`):** 프롬프트나 스킬을 수정했을 때 에이전트 행동이 실제로 개선됐는지 `eval` 플레이북으로 맹검 평가(Blind Evaluation)하고, 작업 중 발견한 교훈은 일회성 메모가 아니라 린트·테스트·스킬 구조(하네스)에 영구 편입시킵니다.
* **장기 실행 및 자율 운영 하네스:** `babysit`, `autopilot-stack`, `session pickup` / `pause safely` 플레이북을 통해 CI 대기, PR 스택 관리, 세션 중단·재개 과정에서도 상태가 유실되지 않는 안전한 실행 루프를 제공합니다.

---

## 2. 일하는 방식의 차이 구분: 기존 에이전트 vs pstack

`pstack`을 도입했을 때 가장 크게 달라지는 부분은 **에이전트가 코드를 대하는 태도와 작업 순서**입니다. 매번 프롬프트로 주의를 주는 방식에서 벗어나 **하네스가 강제하는 규율** 아래 움직이므로, 요청을 받자마자 파일부터 편집하는 수동적 반응형(Ad-hoc) 패턴 대신 **분석 → 설계 → 근본 원인 교정 → 증거 기반 검증 → 정제**의 사이클을 밟습니다.

![기존 AI 에이전트 vs pstack 워크플로우 비교](/images/pstack-vs-traditional-workflow.svg)

| 비교 항목 | 기존 일반 에이전트 워크플로우 | pstack 기반 워크플로우 |
| :--- | :--- | :--- |
| **문제 접근 방식** | 요청을 받으면 즉시 코드 편집부터 시작 (수동적 반응) | 코드를 건드리기 전 `how` / `why` 스킬과 플레이북으로 기존 설계와 배경을 먼저 분석 |
| **디버깅 및 수정** | 겉으로 드러난 증상만 빠르게 회피하거나 패치 (증상 완화 위주) | `principle-fix-root-causes`에 따라 최초 발생 지점까지 추적하여 근본 원인 해결 |
| **결과물 검증** | 에이전트의 텍스트 답변이나 대충 작성된 단위 테스트로 대체 | 런타임 증거와 `tdd`, `principle-prove-it-works`를 통한 철저한 사후 검증 |
| **출력 및 코드 품질** | 장황한 설명, AI 특유의 미사여구 및 불필요한 주석(AI Slop) 포함 | `unslop`, `no-comments` 원칙을 적용해 군더더기 없는 코드와 간결한 산출물 도출 |

---

## 3. 주요 핵심 스킬 선정 및 실전 사용 방법

방대한 `pstack` 생태계에서 실무에 즉각적인 임팩트를 주는 핵심 스킬 5가지를 먼저 익혀두는 것이 좋습니다.

### 핵심 스킬 5선

1. **`/poteto-mode` (마스터 모드)**
   * 모든 핵심 원칙과 플레이북을 통합 관장하는 마스터 진입점입니다. 작업 시작 시 이 모드를 활성화하면 에이전트의 전반적인 행동 양식(간결한 커뮤니케이션, 엄격한 검증, 서브에이전트 위임)이 한 번에 전환됩니다.
2. **`how` / `why` (선행 분석 스킬)**
   * 코드를 한 줄이라도 수정하기 전에 **"이 코드가 어떻게 동작하는지(`how`)"**, **"왜 이렇게 설계되었는지(`why`)"** 구조적 배경을 먼저 파악하도록 강제합니다. 레거시 코드베이스에서 잘못된 가정으로 인한 회귀 버그를 막아줍니다.
3. **`arena` (병렬 경쟁 설계)**
   * 정답이 하나로 정해지지 않은 복잡한 아키텍처 문제나 어려운 버그에 대해 N개의 병렬 에이전트 후보를 생성해 경쟁시키고, 각 해법의 장점을 추출·결합해 최적의 결과를 도출합니다.
4. **`principle-fix-root-causes` (근본 원인 교정)**
   * 예외를 삼키거나 임시 플래그로 증상만 가리는 땜질식 처방을 금지하고, 문제의 뿌리를 규명해 구조적으로 해결하도록 제어합니다.
5. **`unslop` (AI Slop 제거)**
   * 코드와 문서, 응답에서 AI 특유의 과장된 표현, 당연한 내용을 반복하는 불필요한 주석, 장황한 서술을 걷어내어 사람이 읽기 편한 수준으로 정제합니다.

### 설치 및 실전 활용

CLI 환경에서 `skills` 패키지 매니저를 통해 손쉽게 설치할 수 있습니다.

```bash
# pstack 스킬 스택 설치
npx skills add backnotprop/pstack
```

설치 후에는 에이전트 세션 시작 시 `/poteto-mode`를 호출하거나, 작업 성격에 맞는 플레이북을 지정해 세션을 운영합니다.

```text
# 예시 1: 마스터 모드로 작업 규율 고정 후 버그 수정
/poteto-mode
현재 결제 웹훅 중복 처리 버그를 bug fix 플레이북에 따라 재현 및 근본 원인 분석부터 진행해줘.

# 예시 2: 코드 수정 전 구조 파악 강제
/how 인증 미들웨어가 요청 컨텍스트를 전파하는 방식
/why 세션 스토어 대신 stateless JWT를 선택한 배경과 트레이드오프

# 예시 3: 어려운 설계 문제에 다중 후보 경쟁 적용
/arena 이벤트 소싱 파이프라인의 멱등성 보장 구조를 3가지 대안으로 설계하고 비교해줘.
```

### `/poteto-mode` 실전 활용 사례 3가지

실제 개발 현장에서 `/poteto-mode`를 세션에 켜두고 작업을 지시했을 때, 에이전트가 어떤 순서로 원칙과 플레이북을 조합해 움직이는지 간단한 사례 3가지로 살펴봅니다.

#### 사례 1. 간헐적 버그 수정 — "임시 패치 대신 재현과 근본 원인 교정"
* **상황:** 운영 환경에서 간헐적으로 `500` 에러가 발생하지만, 로컬에서는 바로 재현되지 않는 경우
* **프롬프트:**
  ```text
  /poteto-mode 주문 취소 API에서 간헐적으로 발생하는 500 에러를 고쳐줘.
  ```
* **`poteto-mode` 동작 흐름:**
  1. 즉시 `try/catch`로 에러를 감싸는 땜질 수정을 차단합니다(`principle-fix-root-causes`).
  2. `bug fix` 플레이북에 따라 먼저 실패를 재현하는 테스트 케이스를 작성합니다(`tdd`).
  3. 동시성 경합이나 상태 누락 등 최초 발생 지점을 추적해 수정한 뒤, 테스트 실행 로그로 해결을 증명합니다(`principle-prove-it-works`).

#### 사례 2. 레거시 리팩토링 — "구조 파악과 영향 범위(Blast Radius) 통제"
* **상황:** 여러 모듈이 얽혀 있어 손대기 부담스러운 인증·세션 모듈을 정리해야 하는 경우
* **프롬프트:**
  ```text
  /poteto-mode auth/session.ts의 중복 로직을 정리하되, 기존 동작은 절대 깨지지 않게 해줘.
  ```
* **`poteto-mode` 동작 흐름:**
  1. 코드를 수정하기 전 `how`와 `why` 관점으로 기존 설계 의도를 먼저 파악하고, `blast-radius`로 호출자 영향을 산정합니다.
  2. `refactoring` 플레이북과 `principle-test-behavior-not-implementation`에 따라 외부 동작 기준의 안전망 테스트를 확보한 뒤 내부 구조를 개선합니다.
  3. 불필요한 코드와 중복 주석을 걷어내며(`principle-subtract-before-you-add`, `unslop`) 깔끔하게 마무리합니다.

#### 사례 3. 설계 비교 후 PR 제출 — "다중 대안 검증부터 브리핑 PR 생성까지"
* **상황:** 캐시 무효화 전략처럼 정답이 하나가 아닌 기능을 구현하고 팀 리뷰용 PR까지 올려야 하는 경우
* **프롬프트:**
  ```text
  /poteto-mode 상품 목록 캐시 무효화 전략을 비교해 최적안을 구현하고 PR 본문까지 작성해줘.
  ```
* **`poteto-mode` 동작 흐름:**
  1. 첫 번째 떠오른 답을 바로 코딩하지 않고 `principle-exhaust-the-design-space`와 `arena` 방식으로 대안별 트레이드오프를 비교합니다.
  2. 선정된 설계를 `feature` 플레이북에 맞춰 경계 조건과 함께 구현·검증합니다(`principle-boundary-discipline`).
  3. `opening a pr` 플레이북과 `unslop`을 적용해 군더더기 없는 Conventional Commits 규격의 PR 요약과 검증 체크리스트를 출력합니다.

---

## 4. 전체 스킬 및 기능 리스트업

`pstack`은 크게 **모듈식 스킬(코어·분석·품질)**, **24종의 핵심 원칙(Principles)**, 그리고 **표준 플레이북(Playbooks)** 으로 구성됩니다.

### 4.1 코어 및 조정 스킬 (Core & Control Skills)

| 스킬명 | 기능 및 역할 |
| :--- | :--- |
| **`poteto-mode`** | 에이전트의 엄격한 엔지니어링 수행 모드 (모든 원칙과 플레이북 통합 제어) |
| **`poteto-help`** | 현재 작업 성격에 적합한 pstack 스킬을 선택하고 안내받는 도우미 |
| **`bro`** | 전문 용어나 복잡한 아키텍처 내용을 직관적이고 평범한 언어로 요약·전달 |
| **`recall` / `reflect`** | 이전 세션에서 얻은 교훈을 상기(`recall`)하고 현재 작업을 회고(`reflect`) |
| **`sharpen` / `reframe`** | 모호한 문제 정의를 날카롭게 다듬고(`sharpen`) 접근 관점을 재구성(`reframe`) |
| **`teach`** | 코드 구조나 핵심 개념을 학습형 가이드로 전환 (`how`, `why`와 연동) |
| **`in-your-own-words`** | 구현 전 에이전트가 자신의 언어로 요구사항을 재진술하여 이해도 검증 |

### 4.2 분석 및 설계 스킬 (Analysis & Architecture Skills)

| 스킬명 | 기능 및 역할 |
| :--- | :--- |
| **`how`** | 코드 동작 방식, 호출 흐름, 레이어 정합성 분석 |
| **`why`** | 설계 근거, 아키텍처 의사결정 배경, 회귀 원인 분석 |
| **`architect`** | 구현 전 타입, 인터페이스 시그니처, 모듈 구조 설계 스케치 |
| **`arena`** | 다중 병렬 후보군 생성 및 경쟁 평가를 통한 최적 해법 결합 |
| **`swarm`** | 대규모 독립 태스크 분산 처리 및 교차 검증 |
| **`interrogate`** | 적대적 리뷰(Adversarial Review) 및 다중 모델 교차 검증으로 취약점 색출 |
| **`blast-radius`** | 특정 변경 사항이 시스템 전반에 미치는 영향 범위(반경) 산정 |
| **`statechart`** | 복잡한 상태 전이 로직을 모델링하고 다이어그램으로 시각화 |

### 4.3 품질 및 검증 스킬 (Quality & Verification Skills)

| 스킬명 | 기능 및 역할 |
| :--- | :--- |
| **`tdd`** | 테스트 주도 개발 사이클(Red-Green-Refactor) 강제 |
| **`unslop`** | AI 특유의 불필요한 서술, 장황한 설명, 의미 없는 주석 제거 |
| **`correct`** | 코드 정확성 및 엣지 케이스, 논리적 오류 검증 |
| **`benchmark-checklist`** | 성능 및 품질 기준 충족 여부를 체크리스트 기반으로 검사 |
| **`no-comments`** | 불필요한 인라인 주석을 최소화하고 자체 문서화(Self-documenting) 코드 유도 |
| **`typescript-best-practices`** | TypeScript 모범 사례 및 엄격한 타입 안전성 준수 |
| **`technical-writing`** | Diátaxis 문서화 구조 및 Google 개발자 스타일 가이드 준수 |

### 4.4 핵심 원칙 스킬 (Principles — 24종)

* **`principle-attack-the-premise`**: 주어진 가정과 전제 조건 자체를 의심하고 검증
* **`principle-boundary-discipline`**: 모듈 및 시스템 간 경계와 인터페이스 계약 엄수
* **`principle-build-the-lever`**: 반복되는 수작업을 자동화하는 도구·스크립트(레버리지) 구축
* **`principle-encode-lessons-in-structure`**: 깨달은 교훈을 문서가 아닌 코드 구조와 린트·테스트에 영구 반영
* **`principle-exhaust-the-design-space`**: 첫 번째 떠오른 답을 고집하지 않고 충분한 대안을 검토한 뒤 선택
* **`principle-experience-first`**: 내부 구현 편의보다 사용자 경험과 실제 구동 관점 우선 고려
* **`principle-explain-the-number`**: 성능 수치나 메트릭 변화에 대한 명확한 인과관계 설명
* **`principle-foundational-thinking`**: 임시 요령이 아닌 기저 원리와 근본 개념에 입각한 사고
* **`principle-guard-the-context-window`**: 불필요한 파일 덤프 등으로 컨텍스트 윈도우 낭비 방지
* **`principle-laziness-protocol`**: 불필요한 코드 중복과 과잉 엔지니어링 방지
* **`principle-make-operations-idempotent`**: 재시도 시에도 안전하도록 연산의 멱등성 보장
* **`principle-migrate-callers-then-delete-legacy-apis`**: 레거시 API 제거 전 모든 호출자(Caller) 우선 마이그레이션
* **`principle-minimize-reader-load`**: 코드를 읽는 사람과 후속 에이전트의 인지 부하 최소화
* **`principle-model-the-domain`**: 구현 전 도메인 모델링과 데이터 불변식 명확히 정의
* **`principle-never-block-on-the-human`**: 사소한 확인으로 사람을 멈춰 세우지 않고 에이전트 자율 진행 최대화
* **`principle-outcome-oriented-execution`**: 활동량이 아닌 실질적 결과물과 가치 중심의 실행
* **`principle-prove-it-works`**: 추측이 아닌 실제 실행 결과와 테스트 증거로 동작 증명
* **`principle-redesign-from-first-principles`**: 기존 누더기 구조 개선이 한계에 달했을 때 제1원리부터 재설계
* **`principle-separate-before-serializing-shared-state`**: 공유 상태 직렬화 전 관심사와 상태 분리 원칙 준수
* **`principle-sequence-verifiable-units`**: 한 번에 거대한 변경을 하지 않고 검증 가능한 작은 단위로 순서화
* **`principle-subtract-before-you-add`**: 새 코드를 더하기 전 불필요한 기존 코드 제거 가능성 우선 검토
* **`principle-test-behavior-not-implementation`**: 내부 구현 세부에 종속되지 않는 행동 양식 중심 테스트
* **`principle-type-system-discipline`**: 런타임 검증 부담을 줄이는 엄격한 타입 시스템 활용
* **`principle-fix-root-causes`**: 표면적 증상이 아닌 근본 원인 교정

### 4.5 표준 플레이북 (Playbooks)

| 카테고리 | 플레이북 | 주요 목적 및 실행 절차 |
| :--- | :--- | :--- |
| **진단·분석** | `investigation` | 코드 수정 없는 읽기 전용 심층 분석 및 질문 조사 |
| | `bug fix` | 버그 재현 → 근본 원인 분석 → 런타임 증거 기반 수정 |
| | `perf` | 성능 병목 정량 측정, 트레이스 분석 및 개선 |
| | `hillclimb` | 가설 검증과 벤치마크 측정을 반복하며 단일 지표를 점진 최적화 |
| | `runtime forensics` / `trace forensics` | 라이브 환경 이상 징후 및 프로파일링 아티팩트 정밀 진단 |
| **구현·검증** | `feature` | 명확한 데이터 스펙 및 경계 정의 기반 신규 기능 구현 |
| | `refactoring` | 외부 동작을 보존하면서 내부 구조 개선 |
| | `prototype` | 설계 타당성 검증을 위한 일회성 스파이크 구현 |
| | `visual parity` | UI 변경 전후의 픽셀 단위 시각적 동등성 검증 |
| | `eval` | 프롬프트나 스킬 변경이 에이전트 행동에 미치는 영향 맹검 평가 |
| **배포·운영** | `babysit` / `shipping` / `autonomous run` / `autopilot-full` / `autopilot-stack` | CI 모니터링, 자율 머지, PR 스택 관리 및 완전 자동화 배포 파이프라인 |
| | `session pickup` / `pause safely` | 진행 중인 작업의 안전한 중단, 상태 기록 및 세션 재개 |
| | `multi-phase plan` | 여러 단계로 나뉜 대규모 변경 플랜 관리 |
| | `worktree cleanup` | 작업 완료 후 고아 Git 워크트리 및 불필요한 리소스 정리 |
| | `opening a pr` | Conventional Commits 규격 및 리뷰어 중심 브리핑 형식의 PR 자동 생성 |

---

## 마치며

`pstack`은 AI 에이전트에게 "더 똑똑한 모델"을 쥐여주는 대신 "**더 나은 엔지니어링 습관과 검증 체계**"를 이식하는 접근 방식을 취합니다. 처음부터 모든 스킬과 24가지 원칙을 외울 필요는 없습니다. `/poteto-mode`와 `how`/`why`, 그리고 `unslop`만 실무 워크플로우에 적용해도, AI 에이전트가 만들어내는 코드의 신뢰도와 유지보수성이 눈에 띄게 달라지는 것을 경험할 수 있습니다.
