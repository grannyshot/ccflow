# TODOS

## [BLOCKER] Step 0: Hooks 이벤트 실제 테스트
- Claude Code hooks에서 실제로 전달되는 JSON 데이터를 기록하는 테스트 스크립트 작성
- `.claude/settings.json`에 간단한 hook 등록, stdin을 파일로 덤프, 몇 번 Claude Code 사용 후 데이터 분석
- 전체 설계가 hooks 데이터 구조에 의존. 이것 없이 워크플로우 엔진 설계는 가설임.
- **Blocked by:** 없음 (첫 번째 할 일)

## 레포 이름 오타 수정
- `task-manger` → `task-manager`로 레포 디렉토리 이름 수정
- npm 패키지, URL, 문서 등에서 오타가 퍼지기 전에 조기 수정 필요
- **Blocked by:** 없음

## DESIGN.md 생성 (/design-consultation)
- 브랜드 컬러, 타이포그래피, 스페이싱 스케일, 컴포넌트 패턴을 정의한 DESIGN.md 생성
- 디자인 시스템 없이 구현하면 일관성 없는 UI가 됨
- `/design-consultation` 스킬로 생성 추천
- **Blocked by:** 없음

## CLI stdout 청결 정책
- `ccflow send`의 stdout/stderr 정책을 코드 컨벤션으로 문서화
- stdout 오염 시 Claude Code hooks가 응답으로 해석 → 오동작
- console.log 금지, console.error만 사용, eslint rule로 강제
- **Blocked by:** CLI 구현 시작
