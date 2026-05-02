# Lessons Learned — 실수 + 해결법 누적

Regula 개발 중 학습한 교훈입니다.

---

## 2026-05-02: GitHub-First 워크플로우 미준수 — 교훈

### 문제

AI 에이전트(abyz-lab)가 세션 시작 시 `.codex/project-memory.md`와 `README.md`의 프로젝트 철학을 확인하지 않고 MoAI SPEC 워크플로우를 직접 적용함. GitHub Issues + Wiki 선행 등록 없이 구현 논의가 진행됨.

### 원인

- `CLAUDE.md`(전역 MoAI 규칙)가 프로젝트 고유 철학(`README.md`, `.codex/project-memory.md`)보다 우선 적용됨
- 에이전트가 세션 시작 시 GitHub 상태(이슈, Wiki) 확인을 건너뜀

### 해결법

1. 세션 시작 시 **반드시** 다음 순서를 지킬 것:
   - `gh issue list` — 기존 이슈 확인
   - Wiki 페이지 확인 (clone 또는 페이지 직접 읽기)
   - `.codex/project-memory.md` 로드
2. 모든 작업 전 관련 Issue 존재 여부 확인, 없으면 먼저 등록
3. 아키텍처 결정은 Wiki ADR로 즉시 기록

### 정착된 원칙

```text
No issue, no implementation.
No ADR/wiki note, no durable architecture decision.
```

---

## 2026-05-02: 전수 이슈 등록 완료

### 내용

Master Roadmap v2.0의 모든 Phase (Phase 0~12)를 GitHub Issues #2~#14로 등록 완료.

| 등록 항목 | 수량 |
|-----------|------|
| GitHub Issues | 13개 (#2~#14) |
| Wiki 신규 페이지 | Development-Roadmap, SPEC-Index, ADR-002 |
| Wiki 업데이트 | ADR Index, Lessons-Learned |

### 의미

이후 모든 구현 작업은 해당 Phase 이슈를 참조하고 PR에 `Closes #N`을 붙여 추적 가능하게 유지할 것.

---

## 2026-04-29: Phase 1 완료 (초기 메모리 시스템 구축)

### 성공 요인

1. **GitHub Issues 먼저 구축** — 작업 이력 보존, 세션 간 컨텍스트 유지
2. **Wiki 활성화를 Step A/B로 분리** — Web UI 첫 페이지 생성 후 git clone 가능
3. **README를 개발 허브로** — 아키텍처 다이어그램, Phase 로드맵, Wiki/Issues 링크
4. **운영 원칙은 여러 기억층에 반복 고정** — README + Issue #1 + Wiki + `.codex/project-memory.md`

### 개선할 점

1. **gh CLI PATH 문제** — bash 세션에서 절대 경로 필요 (향후 PATH 등록)
2. **Wiki 초기화 자동화 부족** — 첫 페이지 생성이 수동

---

## Lessons 작성 기준

- 반복되는 실수 패턴
- 비직관적인 해결책
- 중요한 운영 원칙 재확인
- 도구/환경 제약 사항

새 항목: 날짜 역순으로 추가 (최신이 위)
