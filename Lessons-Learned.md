# Lessons Learned — 실수 + 해결법 누적

Regula 개발 중 학습한 교훈입니다.

---

## 2026-04-29: Phase 1 완료

### 성공 요인

1. **GitHub Issues 먼저 구축**
   - 작업 이력 보존
   - 세션 간 컨텍스트 유지
   - Wiki와 연계

2. **Wiki 활성화를 Step A/B로 분리**
   - Web UI 첫 페이지 생성 (사용자 액션)
   - 그 후 git clone 가능
   - 선행 조건 명확화

3. **README를 개발 허브로**
   - 아키텍처 다이어그램 포함
   - Phase 로드맵 시각화
   - Wiki + Issues 링크

4. **운영 원칙은 여러 기억층에 반복 고정**
   - README는 신규 참여자와 에이전트의 첫 진입점
   - Issue #1은 프로젝트 철학과 작업 의도 보존의 기준점
   - Wiki는 ADR/Lessons/도메인 지식을 위한 장기 기억
   - `.codex/project-memory.md`는 Codex가 매 세션 빠르게 로드할 최소 컨텍스트

### 반드시 유지할 원칙

```text
No issue, no implementation.
No ADR/wiki note, no durable architecture decision.
No citation/audit check, no RA feature completion.
```

### 개선할 점

1. **gh CLI PATH 문제**
   - bash 세션에서 `gh` 직접 호출 불가
   - 절대 경로 사용 필요: `/c/Program Files/GitHub CLI/gh.exe`
   - 향후 PATH 등록 필요

2. **Wiki 초기화 자동화 부족**
   - 첫 페이지 생성이 수동
   - 스크립트로 자동화 가능할지 검토

---

## 템플릿

```markdown
## YYYY-MM-DD: [제목]

### 문제
무엇이 잘못되었는가?

### 원인
왜 그런 문제가 발생했는가?

### 해결
어떻게 해결했는가?

### 예방
재발 방지를 위해 무엇을 변경하는가?
```

---

**최종 업데이트**: 2026-04-29
