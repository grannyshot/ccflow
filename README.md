# ccflow

**Claude Code로 개발하는 프로젝트의 A to Z를 관리하는 도구**

Claude Code의 hooks 시스템과 연동하여 task를 자동 생성하고, 개발 프로세스를 실시간으로 시각화하는 SaaS 대시보드.

## 왜 만들었나

Claude Code로 개발하면 task가 쏟아지고, 어떤 단계에 있는지 파악하기 어렵다.
기존 도구들은 task를 보여주기만 하거나(claude-task-viewer), AI 내부에서만 동작한다(claude-task-master).

ccflow는 **개발 프로세스 자체를 관리**한다.

## 핵심 기능

### Task 자동 관리
- Claude Code가 작업하면 task가 **자동으로 생성**됨
- backlog → 개발전 → 개발중 → 개발후 → 완료, 단계별 자동 이동
- 칸반 보드에서 한눈에 확인

### 실시간 대시보드
- Claude Code가 지금 뭘 하고 있는지 실시간으로 표시
- 어떤 파일을 수정하고, 어떤 테스트를 돌리는지 라이브 피드
- 여러 세션/프로젝트를 하나의 대시보드에서 모니터링

### 워크플로우 트래킹
- plan → implement → test → review 개발 단계를 자동 감지
- 각 단계별 소요 시간을 타임라인으로 시각화
- 수동 단계 전환도 지원

## 어떻게 작동하나

```
Claude Code (hooks) → ccflow CLI → Cloud API → Web Dashboard
```

1. `ccflow init` 한 번 실행
2. Claude Code를 평소처럼 사용
3. hooks가 자동으로 이벤트를 수집해서 클라우드로 전송
4. 웹 대시보드에서 실시간으로 확인

## 기술 스택

| 컴포넌트 | 기술 |
|---------|------|
| CLI | Node.js + TypeScript |
| Backend | NestJS + Prisma + PostgreSQL |
| Frontend | Next.js + Tailwind + shadcn/ui |
| Auth | Better Auth (GitHub OAuth) |
| Real-time | SSE (Server-Sent Events) |
| Hosting | Railway |
| Monorepo | Turborepo |

## 프로젝트 구조

```
ccflow/
├── apps/
│   ├── api/          # NestJS Backend
│   └── web/          # Next.js Dashboard
├── packages/
│   ├── cli/          # CLI Agent (npm)
│   ├── shared/       # 공유 타입, 이벤트 스키마
│   └── prisma/       # Prisma 스키마 + 클라이언트
├── turbo.json
└── package.json
```

## 로드맵

### MVP
- [ ] Claude Code hooks 이벤트 조사 (Step 0)
- [ ] CLI Agent — hooks 등록 + 이벤트 수집 + 클라우드 전송
- [ ] Backend API — NestJS + Prisma + PostgreSQL + SSE + Auth
- [ ] Web Dashboard — 실시간 피드 + 워크플로우 타임라인 + 세션 목록 + 칸반 보드

### Post-MVP
- [ ] 워크플로우 엔진 고도화 — 커스텀 템플릿, 자동 감지 개선
- [ ] 통계/분석 대시보드
- [ ] 팀 협업 기능
- [ ] MCP 서버 연동

## 라이선스

MIT
