# Regula Wiki — 프로젝트 허브

> **Regula** (의료기기 RA 전문가 AI 챗봇) 개발 문서 허브

---

## 프로젝트 현황

| 항목 | 상태 | 비고 |
|------|------|------|
| **Phase** | 0 (Harness Remediation) | Issue #2 블로킹 해소 필요 |
| **Wave 1** | PENDING | #2 해소 후 Phase 1→2→3→4 순차 진행 |
| **총 이슈** | 14개 (#1~#14) | 전체 Phase 등록 완료 |
| **SPEC** | 12개 (draft) | `.moai/specs/SPEC-REGULA-*/spec.md` |
| **구현** | 미시작 | Phase 0 해소 후 시작 |

---

## 프로젝트 운영 철학

```text
No issue, no implementation.
No ADR/wiki note, no durable architecture decision.
No citation/audit check, no RA feature completion.
```

자세한 원칙: [Project Philosophy](Project-Philosophy) · 기준 이슈: [Issue #1](https://github.com/holee9/ra-med-bot/issues/1)

---

## Wiki 구조

### 개발 가이드

- **[Development Roadmap](Development-Roadmap)** — 4-Wave 구조, Phase별 이슈 매핑, 완료 기준
- **[SPEC Index](SPEC-Index)** — 전체 16개 SPEC 목록 (12 기존 + 4 신규 계획)
- **[Regula One-Page Infographic](Regula-One-Page-Infographic)** — 프로젝트 한 장 요약

### 아키텍처 결정

- **[Architecture Decisions Index](Architecture-Decisions/Index)** — ADR 목록
  - [ADR-001](Architecture-Decisions/ADR-001-tech-stack.md) — Next.js 15 + Drizzle 스택 선택
  - [ADR-002](Architecture-Decisions/ADR-002-roadmap-v2-internal-pivot.md) — Roadmap v2 내부 전용 Pivot

### 운영 기록

- **[Project Philosophy](Project-Philosophy)** — 장기 기억 원칙
- **[Lessons Learned](Lessons-Learned)** — 실수 + 해결법 누적

---

## 빠른 링크

| 리소스 | 링크 |
|--------|------|
| GitHub Issues | [github.com/holee9/ra-med-bot/issues](https://github.com/holee9/ra-med-bot/issues) |
| 현재 블로킹 이슈 | [#2 Phase 0 Harness Remediation](https://github.com/holee9/ra-med-bot/issues/2) |
| Phase 1 이슈 | [#3 Foundation](https://github.com/holee9/ra-med-bot/issues/3) |
| 전략 문서 | `.moai/plans/master-roadmap-v2.md` |
| 핵심 handoff | `RA-bot-design/design_handoff_regula/README.md` |
