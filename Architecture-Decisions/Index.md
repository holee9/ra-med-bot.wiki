# Architecture Decisions — ADR

Regula 아키텍처 의사결정 기록입니다.

## ADR 목록

| 번호 | 제목 | 상태 | 날짜 |
|------|------|------|------|
| [ADR-001](ADR-001-tech-stack.md) | Next.js 15 + Drizzle 기술 스택 선택 | 승인됨 | 2026-04-29 |
| [ADR-002](ADR-002-roadmap-v2-internal-pivot.md) | Master Roadmap v2.0 — Internal-Only Pivot | 승인됨 | 2026-04-23 |
| [ADR-003](ADR-003-rbac-ra-unification.md) | RBAC RA 역할 단일화 (ra-lead/ra-member/qa-lead → ra) | 승인됨 | 2026-10-27 |
| [ADR-004](ADR-004-llm-wiki-knowledge-layer.md) | llm-wiki 지식 계층 ② 도입 + A안(pgvector 임베딩 캐시) 승격 | 승인됨 | 2026-11-05 |

---

## ADR 템플릿

새 ADR 작성 시 다음 구조를 따르세요:

```markdown
# ADR-XXX: [제목]

## 상태
제안됨 / 승인됨 / 거부됨 / 대체됨

## 맥락
현재 문제 또는 상황 설명

## 결정
채택한 해결책

## 이유
대안과 비교한 이 선택의 이유

## 영향
이 결정의 파급 효과

## 참고
관련 링크
```

---

## 작성 기준

- 오래 유지될 아키텍처 결정에만 ADR 작성
- 기존 ADR을 수정하지 않고 새 ADR로 supersede
- GitHub Issue와 연결 (`Closes #N` 또는 `Related: #N`)
