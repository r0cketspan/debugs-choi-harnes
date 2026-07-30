# debugs-y

내 작업 규칙을 **승인 게이트 파이프라인**으로 강제하는 Claude Code 하네스 플러그인.

## 설치 (다른 사람이 쓰는 법)

```
/plugin marketplace add LegSmith/debugs-y
/plugin install debugs-y@debugs-y-marketplace
```

## 구조

```
debugs-y/
├── .claude-plugin/
│   ├── plugin.json        ← 플러그인 매니페스트
│   └── marketplace.json   ← 마켓플레이스 카탈로그 (이 레포 = 마켓)
├── skills/                ← 단계별 지침 + 오케스트레이터(진입점)
├── agents/                ← 전문 에이전트(일꾼) 정의
└── commands/              ← 슬래시 커맨드
```

## 상태

🚧 초기 골격. 하네스 규칙은 정의 중.
