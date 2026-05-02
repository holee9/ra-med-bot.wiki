# Development Roadmap — Regula v2.0

> **마지막 업데이트**: 2026-05-02
> **참고 문서**: `.moai/plans/master-roadmap-v2.md` (단일 진실원)

Regula 개발 로드맵입니다. 본 Wiki 페이지는 요약 허브이며, 상세 REQ는 각 SPEC 문서를 참조하세요.

---

## 핵심 지표 (v2.0)

| 지표 | 값 |
|------|-----|
| 총 Wave 수 | 4 |
| 총 Phase 수 | 13 (Phase 0~12) |
| 총 SPEC 수 | 12 기존 + 4 신규(Wave 3) = 16 |
| 총 REQ 수 (목표) | ~765 |
| 사용자 규모 | 내부 6-8명 (RA 1-2, Dev 2, Exec 1, External 2-3) |
| 운영 모델 | Hybrid (민감 데이터 사내 / 컴퓨트·UI 클라우드) |

---

## 4-Wave 구조

```
Wave 1 (Foundation Stack — Phase 0~4)
   └── Wave 2 (Trust + Documents — Phase 5~6 + 8)
            └── Wave 3 (Workflows + Intelligence — Phase 9~11)
                     └── Wave 4 (Edge + Co-editing — Phase 7 + COEDIT)
```

각 Wave는 순차 진행. Wave 내부 Phase는 의존성 허용 한도 내 병렬 가능.

---

## Phase별 이슈 매핑

| Phase | 제목 | Wave | REQ | GitHub Issue | 상태 |
|-------|------|------|-----|--------------|------|
| 0 | Harness Remediation (C1-C4) | 전제 | 하네스 | [#2](https://github.com/holee9/ra-med-bot/issues/2) | OPEN |
| 1 | Foundation — 스캐폴딩 + 규제 프리미티브 | 1 | 71 | [#3](https://github.com/holee9/ra-med-bot/issues/3) | PENDING |
| 2 | Chat Core — SSE RAG + Citation | 1 | 60 | [#4](https://github.com/holee9/ra-med-bot/issues/4) | PENDING |
| 3 | Structured Outputs | 1 | 37 | [#5](https://github.com/holee9/ra-med-bot/issues/5) | PENDING |
| 4 | Breadth — 8 Views + 5 Corpora | 1 | 49 | [#6](https://github.com/holee9/ra-med-bot/issues/6) | PENDING |
| 5 | Enterprise Hardening (Lite) | 2 | 48 | [#7](https://github.com/holee9/ra-med-bot/issues/7) | PENDING |
| 6 | Quality & Launch | 2 | 33 | [#8](https://github.com/holee9/ra-med-bot/issues/8) | PENDING |
| 7 | Cloudflare Hybrid | 4 | 45 | [#9](https://github.com/holee9/ra-med-bot/issues/9) | PENDING |
| 8 | Document Ingestion | 2 | 88 | [#10](https://github.com/holee9/ra-med-bot/issues/10) | PENDING |
| 9 | Advanced Workflows (510k/CER/PCCP) | 3 | 128 | [#11](https://github.com/holee9/ra-med-bot/issues/11) | PENDING |
| 10 | Regulatory Radar (3 crawlers) | 3 | 40 | [#12](https://github.com/holee9/ra-med-bot/issues/12) | PENDING |
| 11 | External Data Enrichment (구 Network) | 3 | 10 | [#13](https://github.com/holee9/ra-med-bot/issues/13) | PENDING |
| 12 | Tenant-Lite (Phase 5 흡수) | 2 | 5 | [#14](https://github.com/holee9/ra-med-bot/issues/14) | PENDING |

---

## Wave 1 완료 기준

> RA 사용자가 한국어 질문 → 5 corpora 검색 → citation 100% 답변 + 4 structured block 표시

- [ ] first token P95 ≤ 1.5s
- [ ] Tier 1 3 corpora + Tier 2 2 corpora ingestion 완료
- [ ] 13-table schema 안정
- [ ] 사내 SSO 1개 로그인 작동

## Wave 2 완료 기준

> RA 사용자가 자사 510(k) 업로드 → redaction → corpus → 차후 신규 submission 검색 시 자사 자료 우선

- [ ] HIPAA 18 ID redaction 100%
- [ ] audit completeness CI gate 0 violations
- [ ] 자사 prior submissions ≥ 10건 인덱싱
- [ ] 내부 LR-001~LR-025 PASS

---

## Non-Negotiable Product Constraints

1. **Citation 100%** — 모든 팩트 클레임에 inline `<sup>N</sup>` citation 강제
2. **SSE 3-phase 계약** — metadata → prose deltas → structured blocks → terminal (변경 불가)
3. **Expert Review 게이팅** — low-confidence/high-risk → 인간 RA 검토 우회 불가
4. **audit_logs Day 1** — append-only, 7-year retention, 모든 LLM 호출 기록
5. **한/영 first-class** — next-intl 런타임, locale 전환 시 대화 상태 보존
6. **noindex** — 인증 앱 전체 검색 엔진 차단

---

## 관련 링크

- [SPEC Index](SPEC-Index) — 전체 SPEC 목록
- [Architecture Decisions](Architecture-Decisions/Index) — ADR 목록
- [Project Philosophy](Project-Philosophy) — 운영 원칙
- [GitHub Issues](https://github.com/holee9/ra-med-bot/issues) — 작업 추적
