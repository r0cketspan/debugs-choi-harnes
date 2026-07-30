# debugs-choi-harnes

새 프로젝트 생성/기능 추가를 **스펙 주도(spec-driven) 승인 게이트 파이프라인**으로 끝까지 몰고 가는 Claude Code 하네스 플러그인.

요구사항 정리 → 질의로 확정 → 기술스택 선정 → 아키텍처 설계 → 작업 분해 → 작업별 스펙/테스트 → 브랜치 단위 구현·커밋 → E2E 통합테스트 설계.

## 설치 (다른 사람이 쓰는 법)

```
/plugin marketplace add LegSmith/debugs-choi-harnes
/plugin install debugs-choi-harnes@debugs-choi-harnes-marketplace
```

설치 후:
- `/new <만들 것>` — 새 프로젝트를 처음부터
- `/feature <추가할 기능>` — 기존 프로젝트에 기능 추가

## 구조

```
debugs-choi-harnes/
├── .claude-plugin/
│   ├── plugin.json        ← 플러그인 매니페스트
│   └── marketplace.json   ← 마켓플레이스 카탈로그 (이 레포 = 마켓)
├── skills/build-project/  ← 오케스트레이터(진입점) + 단계별 지침(references/)
├── agents/                ← 전문 에이전트(일꾼) 6종
└── commands/              ← 슬래시 커맨드 (/new, /feature)
```

## 파이프라인 (9단계 · 5게이트)

| 단계 | 하는 일 | 사람 승인 | 산출물 |
|------|---------|:---:|--------|
| 1 | 요구사항 정리·질의 확정 | ✅ | `requirements.md` |
| 2 | 기술스택 후보 → 선택 → 아키텍처 설계·검토 | ✅✅ | `architecture.md` |
| 3 | 작업 분해 → 작업목록 문서화 | ✅ | `program_list.md` |
| 4 | 작업별 상세스펙 + 테스트설계(단위+HITL) | | `tasks/<id>/spec.md`, `test.md` |
| 5 | 작업별 브랜치·구현·커밋, master 병합은 승인 후 | ✅ | 소스코드 + 커밋 |
| 6 | E2E 통합테스트 설계 | | `integration_test.md` |

산출물은 설치된 프로젝트의 `docs/harness/` 아래에 생성된다.

## 모델
에이전트는 `model: inherit` — 설치한 사용자의 현재 모델을 따른다. 특정 모델을 강제하지 않는다.

## 상태
🚧 v0.1.0 — 초기 구현.
