# phase-flow — 단계별 상세 지침

오케스트레이터(`SKILL.md`)가 각 Phase에서 무엇을 하고, 무엇을 다음 Phase로 넘기는지의 상세.
각 Phase는 지정된 에이전트를 `Agent` 도구로 호출한다.

## Phase 1 — 요구사항 (agent: `requirements-analyst`)
1. 사용자 요청("OOO 만들어줘")에서 요구사항 초안을 뽑는다.
2. 기능/비기능 요구사항으로 **목록화**한다.
3. 빠졌거나 모호한 항목을 **질문으로** 사용자에게 확인한다 (한 번에 몰아 묻는다).
4. 확정된 요구사항을 `docs/harness/requirements.md`에 쓴다.
5. **[G1]** 사용자 승인 → Phase 2.

## Phase 2 — 기술선정 + 아키텍처 (agent: `solution-architect`)
### 2a. 기술스택 후보
1. 요구사항을 충족하는 기술스택·라이브러리·(필요시)모델 후보를 **선택지와 트레이드오프**로 나열한다.
2. **[G2]** 사용자가 스택을 선택·확정.
### 2b. 아키텍처 설계
3. 확정 스택으로 아키텍처를 설계한다: 모듈 구성, 데이터 흐름, 외부 의존, 디렉터리 구조.
4. `docs/harness/architecture.md`에 쓴다.
5. **[G3]** 사용자 검토·승인 → Phase 3. (수정 요청이면 2b 재작성.)

## Phase 3 — 작업 분해 (agent: `task-planner`)
1. 아키텍처를 **구현 작업 단위**로 쪼갠다 (의존 순서 포함).
2. 각 작업의 작업명·생성될 소스파일명·각 파일의 역할·핵심 스펙 요약을 `docs/harness/program_list.md`에 쓴다.
3. **[G4]** 사용자가 작업목록 승인 → Phase 4. **이 게이트 통과 전에는 코드 수정 금지.**

## Phase 4 — 작업별 스펙 (agent: `spec-writer`)
1. `program_list.md`의 **작업마다** `docs/harness/tasks/<작업id>/`에 두 파일을 쓴다:
   - `spec.md` — 그 작업 구현에 필요한 상세 스펙 (입출력, 함수 시그니처, 엣지케이스, 완료 기준).
   - `test.md` — 두 방향: ① 생성 함수들의 **단위테스트(pytest 등)** 계획, ② 사용자가 직접 돌리는 **HITL 테스트** 절차.
2. 모든 작업의 스펙을 먼저 작성한다(구현 전 일괄). 사용자가 원하면 작업 하나씩 인터리브도 가능.

## Phase 5 — 구현 (agent: `implementer`)
작업마다 `git-workflow.md`의 절차를 따른다: 브랜치 생성 → spec대로 구현 → 단위테스트 → 커밋(메시지 자동 생성).
**master 병합은 `[G5]` 사용자 승인 후에만.** 상세는 `git-workflow.md`.

## Phase 6 — 통합테스트 설계 (agent: `integration-designer`)
1. 모든 작업 완료 후, 전체 흐름을 **end-to-end**로 검증하는 설계서를 `docs/harness/integration_test.md`에 쓴다.
2. 시나리오·전제조건·기대결과·실행절차를 포함한다.
