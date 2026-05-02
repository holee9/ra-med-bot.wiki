# ADR-002: Master Roadmap v2.0 — Internal-Only Pivot

## 상태

승인됨 (2026-04-23)

## 맥락

Master Roadmap v1.0.0은 외부 SaaS 고객 다수를 가정한 6-Phase 구조(349 REQ)였다. 실제 사용 컨텍스트를 재검토한 결과, 이 시스템의 1차 수혜자는 **사내 6-8명** (RA 1-2명, Dev 2명, Exec 1명, External 2-3명)임이 확인되었다.

외부 SaaS 가정에서 비롯된 요구사항들 — SOC 2 Type II 외부 감사, ISO 27001, 3-layer RLS isolation, Multi-region 배포, 외부 PMF 단계적 출시 — 은 이 사용 컨텍스트에서 불필요한 오버엔지니어링이다.

## 결정

**Master Roadmap v1.0.0을 v2.0.0으로 대체하고 내부 전용 운영 모델로 전환한다.**

### 주요 변경 사항

| 항목 | v1.0.0 | v2.0.0 |
|------|--------|--------|
| 사용자 가정 | 외부 SaaS (다수 고객) | 사내 6-8명 |
| 시장 깊이 | FDA/EU/KR/JP/CN 동등 | Tier 1 (FDA/EU MDR/MFDS) full, Tier 2 (PMDA/NMPA) best-effort |
| 외부 감사 | SOC 2 Type II + ISO 27001 | 폐기 → 내부 정책 체크리스트 |
| RBAC | 4-role × 2-tier × 3-layer RLS | 2-role (admin/member) + 부서 attribute |
| 운영 모델 | Vercel cloud full | Hybrid (민감 데이터 사내 / 컴퓨트·UI 클라우드) |
| MVP 전략 | 단계적 외부 출시 | Wave 1~4 일괄 빌드 |
| Phase 수 | 7 (Phase 0~6) | 13 (Phase 0~12) |
| SPEC 수 | 6 | 12 기존 + 4 신규 = 16 |
| 총 REQ | 349 | ~765 |

### Phase 재정의

- **Phase 10 TENANT**: 70 REQ → 5 REQ (Phase 5 흡수, 단일 tenant)
- **Phase 11 NETWORK**: k-anonymity 폐기 → External Data Enrichment 10 REQ 보존
- **Phase 5 ENTERPRISE**: 73 REQ → 48 REQ (SOC 2 항목 제거)
- **Phase 4 BREADTH**: 57 REQ → 49 REQ (Tier 2 retriever 최적화 제외)
- **Phase 1 FOUNDATION**: 74 REQ → 71 REQ (auth provider 3개 → 1개)

## 이유

1. **오버엔지니어링 방지**: SOC 2, RLS 3-layer 등은 실제 위협 모델에 맞지 않는 복잡도
2. **빠른 내부 검증**: 외부 PMF 단계 없이 Wave 1~4 일괄 빌드가 더 효율적
3. **Tier 2 현실화**: PMDA/NMPA는 데이터 품질과 접근성 한계로 best-effort가 적합
4. **Hybrid 운영**: 규제 민감 데이터(PII, Trade Secret)는 사내 인프라 유지 필수

## 영향

- `.moai/plans/master-roadmap-v2.md`가 v1.0.0을 supersede
- 12개 SPEC 파일 조정 불필요 (이미 v2.0 기준 반영)
- 4개 신규 SPEC (PREDICATE, PCCP, CER, COEDIT) Wave 3 진입 전 작성 필요
- GitHub Issues #2~#14 생성 완료 (2026-05-02)

## 참고

- `.moai/plans/master-roadmap-v2.md` (전체 전략 문서)
- `.moai/plans/master-roadmap.md` (v1.0.0, 참고용 보존)
- `.moai/plans/ultra-plan-brainstorm.md` (v2.0 입력 문서)
- [Development Roadmap](../Development-Roadmap) (Wiki 요약)
- [Issue #1](https://github.com/holee9/ra-med-bot/issues/1) (프로젝트 철학)
