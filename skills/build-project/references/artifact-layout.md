# artifact-layout — 산출물 위치 & 템플릿

모든 하네스 산출물은 설치된 프로젝트의 `docs/harness/` 아래에 생성한다.
(소스코드는 프로젝트 규칙에 맞는 위치에, 산출물 문서는 여기로 분리 — 감사 추적용.)

## 레이아웃
```
docs/harness/
├── requirements.md         (Phase 1, G1 후)
├── architecture.md         (Phase 2b, G3 후)
├── program_list.md         (Phase 3, G4 후)
├── tasks/
│   └── <작업id>/
│       ├── spec.md         (Phase 4)
│       └── test.md         (Phase 4)
└── integration_test.md     (Phase 6)
```
`<작업id>`는 program_list의 작업 순번/슬러그 (예: `01-user-model`).

## 문서 템플릿 (최소 골격)

### requirements.md
- 배경/목표 · 기능 요구사항(목록) · 비기능 요구사항 · 범위 밖(out of scope) · 미해결 질문

### architecture.md
- 확정 기술스택 · 모듈 구성 · 데이터 흐름 · 외부 의존 · 디렉터리 구조 · 주요 설계 결정과 근거

### program_list.md
- 작업 표: | 작업id | 작업명 | 생성 소스파일 | 각 파일 역할 | 의존 작업 | 스펙 요약 |

### tasks/<id>/spec.md
- 작업 목표 · 입출력 · 함수/클래스 시그니처 · 엣지케이스 · 완료 기준(Definition of Done)

### tasks/<id>/test.md
- **단위테스트**: 대상 함수 · 케이스(입력→기대) · 프레임워크
- **HITL**: 사용자가 직접 실행하는 절차 · 확인 포인트 · 기대 결과

### integration_test.md
- E2E 시나리오 목록 · 전제조건 · 실행 절차 · 기대 결과 · 통과 기준
