# Cow AI Workflow 사람용 가이드

이 문서는 `cow_ai_workflow` 번들을 사람이 이해하기 쉽게 설명하기 위한 안내서입니다.
이 구조는 AI가 Jira 기반 업무를 수행하도록 설계된 것이지만, 실제로는 사람이 구조를 이해하고, 유지보수하고, 확장할 수 있어야 오래 갑니다.

## 이 문서가 필요한 이유

기존 `cow-jira-*` 스킬들은 실무적으로 잘 동작했지만, 한 파일 안에 여러 책임이 함께 들어 있었습니다.

- 업무 흐름
- 판단 규칙
- Jira 코멘트 형식
- Git/Jira 실행 방법
- Codex 전용 동작 방식

이 방식은 처음에는 빠르게 만들기 좋지만, 시간이 지나면 아래 문제가 생깁니다.

- 다른 AI 플랫폼에서 재사용하기 어렵다
- 사람이 읽었을 때 어디를 고쳐야 할지 찾기 어렵다
- 규칙 하나를 바꾸려는데 여러 파일을 함께 건드리게 된다
- 어떤 문제가 구조 문제인지, 출력 문제인지, 실행 문제인지 구분이 어렵다

그래서 이번 구조는 "잘 돌아가는 스킬"을 "이해 가능한 시스템"으로 바꾸는 것을 목표로 합니다.

## 핵심 생각

이 구조의 핵심은 큰 스킬 몇 개에 모든 것을 담지 않고, 책임을 나눠서 배치하는 것입니다.

- `core/entities`
  - 이 시스템이 다루는 핵심 개념
- `core/usecases`
  - 이 시스템이 실제로 수행하는 업무
- `core/policies`
  - 어떤 기준으로 판단하는지
- `core/contracts`
  - 입력과 출력 형식이 어떻게 생겨야 하는지
- `adapters/presenters`
  - 결과를 Jira 등에 어떻게 보여줄지
- `adapters/runtimes`
  - Codex, Claude, ChatGPT 같은 각 AI 환경에서 어떻게 실행할지
- `orchestrations`
  - 각 단계가 어떤 순서로 이어지는지
- `skills`
  - 실제 진입점 역할을 하는 얇은 스킬 정의

한 줄로 요약하면:

- `Use Case`는 "무엇을 하는가"
- `Policy`는 "어떻게 판단하는가"
- `Orchestration`은 "어떤 순서로 이어지는가"
- `Skill`은 "어디서 시작하는가"

## 이 시스템의 기본 업무 흐름

이 구조가 상정하는 전체 흐름은 아래와 같습니다.

1. Jira 이슈를 분석하고 설계한다
2. 이슈 브랜치를 준비한다
3. 승인된 설계를 구현한다
4. 구현 결과를 리뷰한다
5. 사용자 테스트를 요청한다
6. 승인된 작업을 완료 처리한다

이 흐름을 명시적으로 나눠놓은 이유는 다음과 같습니다.

- 사람이 흐름을 따라가기 쉬워진다
- AI가 단계별 책임을 혼동하지 않는다
- 다른 AI 플랫폼에서도 같은 체인을 재사용할 수 있다

## 처음 읽는 사람을 위한 추천 읽기 순서

이 번들을 처음 보는 사람이라면 아래 순서대로 읽는 걸 추천합니다.

1. `architecture/cow_clean_architecture_overview.md`
2. `migration/cow_current_skill_to_clean_architecture.md`
3. `orchestrations/cow_jira_full_issue_flow.yaml`
4. `core/usecases/`
5. `core/policies/`
6. `skills/`

이 순서대로 보면:

- 전체 구조가 무엇인지 이해하고
- 기존 스킬이 어떻게 새 구조로 바뀌는지 보고
- 전체 흐름을 확인한 뒤
- 실제 업무 단계와 판단 규칙을 읽고
- 마지막에 진입점 스킬을 이해하게 됩니다

## 디렉토리별 설명

### `architecture/`

이 폴더는 시스템 전체 구조를 설명합니다.
누군가 "이 구조는 무엇을 목표로 하며 어떻게 나뉘어 있나?"를 물으면 여기부터 보면 됩니다.

대표 문서:
- `architecture/cow_clean_architecture_overview.md`

### `migration/`

기존 `cow-jira-*` 스킬들을 새 구조로 어떻게 해석하고 옮길지 설명합니다.
기존 방식과 새 방식을 비교할 때 가장 유용합니다.

대표 문서:
- `migration/cow_current_skill_to_clean_architecture.md`

### `core/entities/`

여기는 이 워크플로가 공통으로 다루는 개념을 정의합니다.
플랫폼마다 달라지면 안 되는 최소 업무 모델이라고 보면 됩니다.

예:
- `cow_issue`
- `cow_design_plan`
- `cow_review_report`
- `cow_closeout_result`

어떤 개념이 여러 단계에서 반복해서 쓰인다면 대개 여기 들어갑니다.

### `core/usecases/`

여기가 사실상 시스템의 중심입니다.
각 문서는 "업무 한 단계"를 설명합니다.

예:
- `cow_analyze_and_design_issue`
- `cow_review_implementation`
- `cow_finalize_approved_work`

시스템이 실제로 무엇을 하는지 알고 싶다면 `usecases`를 보면 됩니다.

### `core/policies/`

여기는 판단 규칙을 모아둔 곳입니다.
예를 들면 이런 질문에 답하는 규칙이 여기 있습니다.

- 요구사항이 충분히 명확한가?
- 지금 브랜치 상태가 안전한가?
- 리뷰를 통과시켜도 되는가?
- Jira 완료 처리를 해도 되는가?
- 지금 사용자에게 Slack으로 알려야 하는 상태인가?
- 이 이슈가 애초에 AI가 가져가도 되는 대상인가?

절차와 분리해서 규칙만 따로 두는 이유는, 규칙은 종종 흐름보다 더 자주 바뀌기 때문입니다.

### `core/contracts/`

여기는 입력과 출력의 구조를 정의합니다.
멀티 AI 환경에서는 이 부분이 특히 중요합니다.

왜냐하면 플랫폼이 다르면 같은 의도라도 출력 형식이 조금씩 달라질 수 있기 때문입니다.

계약을 두는 이유:

- 결과 형식을 일정하게 맞추기 위해
- 검증 가능한 구조를 만들기 위해
- 런타임별 해석 차이를 줄이기 위해

### `adapters/presenters/`

여기는 도메인 결과를 사람이 보는 출력으로 바꾸는 레이어입니다.
현재는 Jira 코멘트 렌더링이 대표적입니다.

중요한 구분:

- `Policy`는 "무슨 내용을 말해야 하는가"
- `Presenter`는 "그 내용을 어떤 형식으로 보여줄 것인가"

### `adapters/runtimes/`

여기는 특정 AI 런타임에 맞게 공통 구조를 실행하는 방법을 설명합니다.
현재는 Codex 기준 문서가 들어가 있고, 앞으로 Claude나 ChatGPT용도 여기에 붙일 수 있습니다.

중요한 점은:

- 런타임은 코어 로직을 바꾸면 안 됩니다
- 런타임은 그 환경에서 "어떻게 실행할지"만 다뤄야 합니다
- Slack 알림 같은 외부 통신도 이 레이어와 policy의 조합으로 처리하는 것이 맞습니다

### `orchestrations/`

여기는 각 Use Case를 어떤 순서로 연결할지 정의합니다.
즉, 단계 간 이동 규칙과 복귀 루프를 설명하는 곳입니다.

예:
- 설계 -> 개발
- 리뷰 -> 설계 재검토
- 리뷰 -> 구현 수정
- 테스트 통과 -> 완료 처리

전체 체인을 이해하려면 이 폴더를 봐야 합니다.

### `skills/`

여기는 v2 스킬의 공통 원본 정의입니다.
중요한 점은, 이제 스킬은 예전처럼 모든 걸 품고 있는 큰 문서가 아니라는 것입니다.

각 스킬은 아래만 설명합니다.

- 무엇을 담당하는가
- 무엇을 담당하지 않는가
- 어떤 코어 문서에 의존하는가

즉, 스킬은 더 이상 "업무 로직 저장소"가 아니라 "진입점"입니다.

## 왜 스킬을 얇게 만들었나

이건 이번 구조 개편에서 가장 중요한 변화 중 하나입니다.

예전에는 스킬 하나가 작은 시스템처럼 동작했습니다.

- 흐름도 설명하고
- 규칙도 설명하고
- 출력도 암묵적으로 결정하고
- 플랫폼 제약도 어느 정도 품고 있었습니다

이 방식은 빠르게 만들 때는 편하지만, 시간이 지나면 구조가 무거워집니다.

새 구조에서는 스킬을 입구로만 둡니다.
실제 의미는 아래에 분산됩니다.

- `usecases`
- `policies`
- `contracts`
- `orchestrations`

이렇게 하면 사람이 봐도 책임이 명확해지고, 다른 AI로 옮길 때도 구조를 유지할 수 있습니다.

## 왜 Chain Runner가 따로 있나

모든 작업이 항상 같은 방식으로 시작되지는 않습니다.

이 구조는 두 가지 시작 방식을 허용합니다.

- `chain runner`로 시작
  - 전체 흐름을 자동으로 이어가고 싶을 때
- 개별 `flow skill`로 시작
  - 설계만 하거나, 리뷰만 하거나, 완료만 하고 싶을 때

즉:

- 전체 자동 흐름의 시작점은 `chain runner`
- 부분 수동 흐름의 시작점은 각 `flow skill`

이 둘을 분리한 이유는 실무에서 둘 다 필요하기 때문입니다.

또 하나 중요한 점은, `chain runner`는 단순히 다음 단계를 고르는 역할만 하는 것이 아니라
"지금이 사용자 확인이 필요한 시점인가"를 보고 Jira 코멘트 이후 Slack 알림까지 이어주는 상위 운영 지점이 될 수 있다는 점입니다.

## v1과 v2의 차이

현재는 구조가 두 층으로 존재합니다.

- 기존 등록 스킬
- 새 아키텍처 기반 v2 정의

v2를 별도로 만든 이유는 한 번에 전체를 갈아엎지 않기 위해서입니다.

장점:

- 기존 운영을 깨지 않음
- 새 구조를 안전하게 검토 가능
- 점진적으로 전환 가능

현재 역할 분리는 이렇게 보면 됩니다.

- `docs/cow_ai_workflow/`
  - 공통 원본
- `~/.codex/skills/cow-jira-v2-*`
  - Codex용 등록본

즉, 프로젝트 안 문서는 플랫폼 중립 원본이고, Codex 등록 스킬은 실행용 래퍼입니다.

최신 기준에서는 이 둘의 차이를 줄이기 위해 저장소도 등록본과 같은 구조를 갖습니다.

- `skills/cow-jira-v2-*/SKILL.md`
  - 저장소 안의 canonical 원본
- `~/.codex/skills/cow-jira-v2-*/SKILL.md`
  - 실제 설치본
- `skills/cow-jira-v2-*.md`
  - 예전 문서 호환용 포인터

## 사람이 변경할 때 어디를 먼저 봐야 하나

이건 유지보수할 때 가장 중요합니다.

기준은 이렇게 보면 됩니다.

- 업무 단계 자체가 이상하다
  - `usecases`
- 판정 기준이 이상하다
  - `policies`
- 데이터 구조가 이상하다
  - `contracts`
- Jira 코멘트 형식이 이상하다
  - `presenters`
- 단계 연결이 이상하다
  - `orchestrations`
- 시작 방식이 이상하다
  - `skills`

이 기준이 유지보수 난이도를 크게 줄여줍니다.

## 자주 생길 수 있는 예시

### 예시 1. 요구사항이 애매한데 너무 쉽게 진행해버린다

먼저 볼 곳:

- `core/policies/cow_requirement_clarity_policy.md`
- `core/usecases/cow_analyze_and_design_issue.md`

대부분 이런 경우는 `policy`를 먼저 봐야 합니다.

### 예시 2. 리뷰가 너무 느슨하다

먼저 볼 곳:

- `core/policies/cow_review_policy.md`
- `core/usecases/cow_review_implementation.md`

대부분은 `review policy` 쪽이 핵심입니다.

### 예시 3. Jira 코멘트 형식을 바꾸고 싶다

먼저 볼 곳:

- `adapters/presenters/cow_jira_comment_renderer.md`
- `core/policies/cow_comment_policy.md`

형식만 바꾸는 거면 presenter,
필수 항목 자체를 바꾸는 거면 policy도 같이 봐야 합니다.

### 예시 4. 리뷰 결과에 따라 다음 단계가 잘못 연결된다

먼저 볼 곳:

- `orchestrations/cow_jira_review_loop_flow.yaml`

이건 보통 orchestration 문제입니다.

### 예시 5. AI가 가져오면 안 되는 이슈까지 가져온다

먼저 볼 곳:

- `core/policies/cow_issue_eligibility_policy.md`
- `skills/cow-jira-v2-chain-runner/SKILL.md`

이 경우는 보통 chain runner의 선택 기준 문제이므로,
이슈 타입과 `AI 진행대상` 컬럼 필터가 먼저 맞는지 확인해야 합니다.

### 예시 5. Slack 알림이 너무 많이 오거나, 와야 할 때 안 온다

먼저 볼 곳:

- `core/policies/cow_user_attention_notification_policy.md`
- `adapters/runtimes/codex/cow_tool_mapping.md`
- `skills/cow-jira-v2-chain-runner/SKILL.md`

보통은 policy에서 "언제 보내야 하는지"를 보고,
runtime 쪽에서 "어떻게 보내는지"를 확인하면 됩니다.

## 아직 완성되지 않은 부분

이 번들은 실행 엔진이라기보다, 구조화된 설계 원본에 가깝습니다.
그래서 일부는 아직 가볍게 남겨둔 상태입니다.

예:

- 모든 Use Case에 대한 완전한 input schema
- Claude/ChatGPT 전용 runtime adapter
- 자동 검증 도구
- 실행 가능한 orchestration 엔진

이건 현재 단계에서는 괜찮습니다.
지금 목표는 "공통 구조를 명확히 세우는 것"이기 때문입니다.

## 추천 다음 단계

이 구조를 더 발전시키려면 아래 순서가 좋습니다.

1. 빠진 input contract 추가
2. policy 우선순위 명시
3. Claude runtime adapter 추가
4. 실제 Jira 이슈 하나를 v2 체인으로 검증
5. 점진적으로 v1에서 v2로 전환

## 마지막 정리

이 번들의 목적은 단순히 AI가 돌아가게 하는 것이 아닙니다.
사람도 구조를 이해하고, 문제 지점을 찾고, 자신 있게 수정할 수 있게 만드는 것입니다.

예전에는 큰 스킬 파일 안에 숨어 있던 의미를,
지금은 각 책임 위치에 드러내는 것이 핵심입니다.

바로 그 "보이게 만드는 것"이 이 구조의 가장 큰 장점입니다.
