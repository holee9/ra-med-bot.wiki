# SPEC Index — Regula

> **마지막 업데이트**: 2026-05-02

전체 SPEC 문서 목록입니다. 각 SPEC의 상세 내용은 로컬 `.moai/specs/` 디렉토리를 참조하세요.

---

## Wave 1 — Foundation Stack (Phase 1~4)

| SPEC ID | 제목 | Phase | REQ | GitHub Issue | 상태 |
|---------|------|-------|-----|--------------|------|
| SPEC-REGULA-FOUNDATION-001 | Foundation — 스캐폴딩 및 규제 준수 핵심 프리미티브 | 1 | 71 | [#3](https://github.com/holee9/ra-med-bot/issues/3) | draft |
| SPEC-REGULA-CHAT-001 | Chat Core — SSE 스트리밍 RAG 파이프라인, Citation 강제 | 2 | 60 | [#4](https://github.com/holee9/ra-med-bot/issues/4) | draft |
| SPEC-REGULA-STRUCTURED-001 | Structured Outputs — Checklist, ComparisonTable, Timeline | 3 | 37 | [#5](https://github.com/holee9/ra-med-bot/issues/5) | draft |
| SPEC-REGULA-BREADTH-001 | Breadth — 8 Views + 10 APIs + 5 RAG Corpora | 4 | 49 | [#6](https://github.com/holee9/ra-med-bot/issues/6) | draft |

---

## Wave 2 — Trust + Documents (Phase 5~6 + 8)

| SPEC ID | 제목 | Phase | REQ | GitHub Issue | 상태 |
|---------|------|-------|-----|--------------|------|
| SPEC-REGULA-ENTERPRISE-001 | Enterprise Hardening Lite — RBAC + Audit + i18n + 접근성 | 5 | 48 | [#7](https://github.com/holee9/ra-med-bot/issues/7) | draft |
| SPEC-REGULA-LAUNCH-001 | Quality & Launch — LLM Eval + E2E + Security + Deploy | 6 | 33 | [#8](https://github.com/holee9/ra-med-bot/issues/8) | draft |
| SPEC-REGULA-DOCINGEST-001 | Document Ingestion — PII Redact + Tenant 격리 | 8 | 88 | [#10](https://github.com/holee9/ra-med-bot/issues/10) | draft |
| SPEC-REGULA-TENANT-001 | Tenant-Lite — 부서 Attribute RBAC (Phase 5 흡수) | 12→5 | 5 | [#14](https://github.com/holee9/ra-med-bot/issues/14) | draft |

---

## Wave 3 — Workflows + Intelligence (Phase 9~11)

| SPEC ID | 제목 | Phase | REQ | GitHub Issue | 상태 |
|---------|------|-------|-----|--------------|------|
| SPEC-REGULA-WORKFLOWS-001 | Advanced Workflows — 510(k) + CER + De Novo + PCCP Drafter | 9 | 128 | [#11](https://github.com/holee9/ra-med-bot/issues/11) | draft |
| SPEC-REGULA-RADAR-001 | Regulatory Radar — 3 Crawlers + Classifier + Impact Scoring | 10 | 40 | [#12](https://github.com/holee9/ra-med-bot/issues/12) | draft |
| SPEC-REGULA-NETWORK-001 | External Data Enrichment (구 Network Intelligence) | 11 | 10 | [#13](https://github.com/holee9/ra-med-bot/issues/13) | draft |
| *(신규)* SPEC-REGULA-PREDICATE-001 | Predicate Search Engine | 9 부속 | ~30 | 미등록 | 계획 |
| *(신규)* SPEC-REGULA-PCCP-001 | PCCP Drafter | 9 부속 | ~25 | 미등록 | 계획 |
| *(신규)* SPEC-REGULA-CER-001 | CER Drafter + PubMed Integration | 9 부속 | ~40 | 미등록 | 계획 |

---

## Wave 4 — Edge + Co-editing (Phase 7 + COEDIT)

| SPEC ID | 제목 | Phase | REQ | GitHub Issue | 상태 |
|---------|------|-------|-----|--------------|------|
| SPEC-REGULA-CLOUDFLARE-001 | Cloudflare Hybrid — Workers + Vectorize + KV/DO + R2 | 7 | 45 | [#9](https://github.com/holee9/ra-med-bot/issues/9) | draft |
| *(신규)* SPEC-REGULA-COEDIT-001 | Co-editing — Yjs CRDT 실시간 공동 편집 | Wave 4 | ~20 | 미등록 | 계획 |

---

## SPEC 상태 정의

| 상태 | 설명 |
|------|------|
| `draft` | SPEC 문서 존재, 구현 미시작 |
| `in-progress` | 구현 진행 중 |
| `done` | 구현 완료, 테스트 통과 |
| `계획` | SPEC 문서 미작성, Wave 3 진입 전 작성 필요 |

---

## 참고

- 로컬 SPEC 문서: `.moai/specs/SPEC-REGULA-*/spec.md`
- 전략 문서: `.moai/plans/master-roadmap-v2.md`
- [Development Roadmap](Development-Roadmap) — Wave 구조 및 완료 기준
