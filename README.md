<p align="center">
  <img src="banner.svg" alt="debugs-choi-harnes" width="880">
</p>

<p align="center"><img src="https://img.shields.io/badge/Version-0.1.0-brightgreen.svg" alt="Version">&nbsp;<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License"></a>&nbsp;<img src="https://img.shields.io/badge/Claude_Code-Plugin-purple.svg" alt="Claude Code Plugin">&nbsp;<img src="https://img.shields.io/badge/Pipeline-9_Phases-orange.svg" alt="9 Phases">&nbsp;<img src="https://img.shields.io/badge/Gates-5_Human_Approvals-red.svg" alt="5 Gates"></p>

# debugs-choi-harnes — 스펙 주도 개발 하네스

> **"OOO 만들어줘" 한 문장을, 요구사항 확정부터 통합테스트 설계까지 사람 승인 게이트로 끝까지 몰고 가는 Claude Code 플러그인입니다.**

바이브 코딩이 방향을 잃고 폭주하기 전에, **되돌리기 어려운 결정이 굳는 지점마다 사람에게 승인을 받도록** 강제한다.
요구사항 → 기술선정 → 아키텍처 → 작업 분해 → 작업별 스펙/테스트 → 브랜치 단위 구현·커밋 → E2E 통합테스트 설계.

## 왜 쓰나요

- **방향이 틀렸는데 코드부터 쏟아내는 문제** — 요구사항·아키텍처·작업목록을 사람이 승인해야 다음으로 넘어간다.
- **"일단 되게" 뒤의 늪** — 작업마다 `spec.md`(구현 스펙)와 `test.md`(단위테스트 + HITL)를 먼저 못 박는다.
- **master 오염** — 구현·브랜치·커밋은 자동이지만 **master 병합만은 승인 게이트**. 롤백이 늦고 비싼 사고를 막는다.
- **범용** — 특정 프로젝트에 종속되지 않는다. 커밋 메시지도 설치된 프로젝트의 `git log`를 학습해 그 스타일을 따른다.

## 파이프라인 (9단계 · 5게이트)

```
Phase 1  요구사항 정리 → 질의로 확정            ──[G1]──▶  requirements.md
Phase 2  기술스택 후보 → 선택 → 아키텍처 설계   ──[G2][G3]──▶  architecture.md
Phase 3  작업 분해 → 작업목록 문서화            ──[G4]──▶  program_list.md
Phase 4  작업별 상세스펙 + 테스트설계                        tasks/<id>/spec.md · test.md
Phase 5  작업별 브랜치 → 구현 → 커밋           ──[G5]──▶  master 병합 (승인 후)
Phase 6  E2E 통합테스트 설계                                integration_test.md
```

| 게이트 | 승인 대상 | 왜 여기서 멈추나 |
|:---:|---|---|
| **G1** | 요구사항 | 요구사항이 틀리면 이후 전부 틀린다 |
| **G2** | 기술스택 선택 | 스택이 아키텍처 전체를 결정한다 |
| **G3** | 아키텍처 | 코드 작성 전 마지막 설계 검토 |
| **G4** | 작업목록 | **이 승인 후에만 코드 수정 허용** |
| **G5** | master 병합 | master 오염은 롤백이 늦고 비싸다 |

## 설치

> Claude Code 안에서 **슬래시 커맨드**로 진행합니다. 아래 두 단계를 순서대로 입력하세요.

**1단계 — 마켓플레이스 추가** (이 플러그인이 어디 있는지 Claude Code에 알려주는 단계)

Claude Code 입력창에 그대로 칩니다:

```
/plugin marketplace add r0cketspan/debugs-choi-harnes
```

- `r0cketspan/debugs-choi-harnes` = 이 플러그인의 GitHub 저장소 주소(`계정/저장소`)입니다.
- 이걸 치면 저장소 루트의 `marketplace.json`을 읽어 **`debugs-choi-harnes-marketplace`** 라는 마켓이 등록됩니다.
- ✅ "Added marketplace ..." 같은 메시지가 뜨면 성공.

**2단계 — 플러그인 설치** (등록한 마켓에서 실제 플러그인을 내려받는 단계)

```
/plugin install debugs-choi-harnes@debugs-choi-harnes-marketplace
```

- 형식은 **`설치할-플러그인@마켓이름`** 입니다.
- 앞 `debugs-choi-harnes` = 플러그인 이름, 뒤 `debugs-choi-harnes-marketplace` = 1단계에서 등록된 마켓 이름.
- ✅ 설치되면 `/new`, `/feature` 커맨드와 `build-project` 스킬을 바로 쓸 수 있습니다.

**설치 확인 / 문제 해결**

```
/plugin
```
목록에서 `debugs-choi-harnes`가 **enabled**로 보이면 정상입니다. 안 보이거나 오래된 버전이면:

```
/plugin marketplace update debugs-choi-harnes-marketplace   # 최신 내용 다시 받기
```

- 설치가 안 되면: 저장소가 **public**인지, 주소가 정확히 `r0cketspan/debugs-choi-harnes`인지 확인하세요.
- 이름이 헷갈릴 때: **플러그인 이름 ≠ 마켓 이름**입니다. 설치는 항상 `debugs-choi-harnes@debugs-choi-harnes-marketplace`.

## 사용법

설치 후 커맨드로 시작하거나, 자연어로 트리거한다:

```
/new 할일 관리 웹앱
/feature 기존 API에 소셜 로그인 추가
```
```
할일 관리 웹앱 처음부터 설계해서 만들어줘
이 프로젝트에 결제 기능 추가해줘
```

- `/new <만들 것>` — 새 프로젝트를 처음부터 (greenfield)
- `/feature <추가할 기능>` — 기존 프로젝트에 비파괴로 기능 추가 (brownfield)

## 산출물

설치된 프로젝트의 `docs/harness/` 아래에 생성된다:

```
docs/harness/
├── requirements.md          # 확정된 요구사항 (G1 후)
├── architecture.md          # 아키텍처 설계 (G3 후)
├── program_list.md          # 작업목록 (G4 후)
├── tasks/
│   └── <작업id>/
│       ├── spec.md          # 작업별 상세 구현 스펙
│       └── test.md          # 단위테스트(pytest 등) + HITL 절차
└── integration_test.md      # E2E 통합테스트 설계
```

## 플러그인 구조

```
debugs-choi-harnes/
├── .claude-plugin/
│   ├── plugin.json                    # 플러그인 매니페스트
│   └── marketplace.json               # 마켓플레이스 카탈로그 (이 레포 = 마켓)
├── skills/
│   └── build-project/
│       ├── SKILL.md                   # 오케스트레이터 (9단계·5게이트 강제)
│       └── references/
│           ├── phase-flow.md          # 단계별 상세 지침
│           ├── approval-gates.md      # 승인 게이트 규칙
│           ├── git-workflow.md        # 브랜치·커밋·병합 규칙
│           └── artifact-layout.md     # 산출물 위치 & 템플릿
├── agents/                            # 전문 에이전트 6종
│   ├── requirements-analyst.md        #  Phase 1 요구사항
│   ├── solution-architect.md          #  Phase 2 기술선정·아키텍처
│   ├── task-planner.md                #  Phase 3 작업 분해
│   ├── spec-writer.md                 #  Phase 4 작업별 스펙/테스트
│   ├── implementer.md                 #  Phase 5 브랜치·구현·커밋 (유일한 코드 수정자)
│   └── integration-designer.md        #  Phase 6 E2E 통합테스트
├── commands/
│   ├── new.md                         # /new
│   └── feature.md                     # /feature
└── README.md
```

## 설계 원칙

- **게이트 통과는 명시 승인** — "승인"/"진행"이라고 말해야 다음으로 넘어간다. 침묵은 승인이 아니다.
- **읽기 전용 우선** — Phase 1~4는 소스코드를 건드리지 않는다. `implementer`만, G4 승인 후에만 코드를 쓴다.
- **비파괴 (brownfield)** — 기존 모듈·컬럼·필드의 의미를 바꾸지 않고 별도로 확장한다.
- **커밋 메시지 자동 생성** — 설치된 프로젝트의 `git log` 스타일 학습 → 이력 없으면 Conventional Commits 폴백.
- **모델 중립** — 에이전트는 `model: inherit`. 설치한 사용자의 현재 모델을 따른다.

## 라이선스

MIT
