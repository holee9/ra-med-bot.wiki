# Project Philosophy — Regula Operating Memory

Regula는 의료기기 RA 전문가 AI 챗봇이면서, 개발 과정 자체도 근거와 추적 가능성을 보존해야 하는 프로젝트입니다. 세션 컨텍스트는 사라질 수 있으므로 프로젝트의 장기 기억은 GitHub Issues, Wiki, README, `.codex/project-memory.md`에 분산 저장합니다.

---

## 핵심 개발 목표

Regula의 핵심 목표는 **공식 규제 코퍼스와 사내 SOP를 근거로 의료기기 RA 질의에 답하는 production-grade RAG 챗봇**을 구축하는 것입니다.

- 개발/QA 실무자가 RA 전문가 없이도 규제 질문을 제출할 수 있어야 합니다.
- FDA, EU MDR, MFDS, NMPA, PMDA, ISO/IEC, 사내 SOP 등 공식/내부 출처를 검색해야 합니다.
- 모든 사실 주장에는 inline citation이 있어야 합니다.
- 답변은 단순 설명이 아니라 체크리스트, 비교표, 제출 타임라인, 후속 질문을 포함해야 합니다.
- 낮은 신뢰도 또는 고위험 질의는 RA 전문가 검토로 자동 게이팅해야 합니다.
- 모든 LLM 호출, 출처 접근, expert review 이벤트는 audit log로 남겨야 합니다.

---

## 운영 원칙

```text
No issue, no implementation.
No ADR/wiki note, no durable architecture decision.
No citation/audit check, no RA feature completion.
```

이 원칙은 사람과 자동화 에이전트 모두에게 적용됩니다.

---

## 4-Layer Memory System

| Layer | 저장소 | 역할 |
|------|------|------|
| Layer 4 | 사용자/에이전트 메모리 | 개인 선호와 반복 작업 습관 |
| Layer 3 | GitHub Wiki | ADR, Lessons Learned, 도메인/아키텍처 장기 기억 |
| Layer 2 | GitHub Issues | 작업 의도, 범위, 진행 이력, PR 연결 |
| Layer 1 | `.moai/project/`, `.codex/project-memory.md` | 로컬 런타임 컨텍스트와 Codex 최소 메모 |

README는 이 네 층으로 들어가는 진입점입니다.

---

## 작업 시작 순서

1. 로컬 Git 상태와 `origin` 접근을 확인합니다.
2. GitHub Issues와 Wiki 접근을 확인합니다.
3. 관련 Issue가 있으면 재사용하고, 없으면 새 Issue를 등록합니다.
4. 작업이 프로젝트 철학, 아키텍처, 장기 기억, 규제 안전성에 영향을 주면 [Issue #1](https://github.com/holee9/ra-med-bot/issues/1)에 연결합니다.
5. handoff, SPEC, ADR을 읽고 작업 범위를 확정합니다.
6. 구현 후 커밋/PR에 Issue 연결을 남깁니다.
7. 오래 유지될 결정이나 교훈은 Wiki ADR 또는 Lessons Learned에 반영합니다.

---

## 완료 기준

Regula 기능은 다음을 만족해야 완료로 볼 수 있습니다.

- 관련 Issue 또는 SPEC에 작업 의도가 기록되어 있습니다.
- 필요한 경우 Wiki ADR 또는 Lessons Learned가 갱신되어 있습니다.
- RAG/RA 기능은 citation, audit log, expert-review 영향을 검토했습니다.
- PR 또는 커밋 메시지가 관련 Issue를 추적할 수 있게 연결합니다.

---

**기준 이슈**: [Issue #1 — 프로젝트 철학 수립 및 4-Layer Memory System 정착](https://github.com/holee9/ra-med-bot/issues/1)

**최종 업데이트**: 2026-04-29
