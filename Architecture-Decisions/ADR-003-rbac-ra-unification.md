# ADR-003: RBAC RA 역할 단일화 — ra-lead/ra-member/qa-lead → `ra`

## 상태

승인됨 (2026-10-27, 사용자 직접 지시)

## 맥락

Phase 5(REQ-ENTERPRISE-017) 이후 `user_role` 체계는 admin/qa-lead/ra-lead/ra-member/viewer/auditor 6역할이었다. RA 리드·RA 담당자의 위계 구분과 독립 QA 감독 역할(qa-lead)은 조직 실체(인허가 담당 인력 규모)에 비해 과도한 세분화였고, qa-lead는 실사용자 0명으로 additionalRoles 예외 처리만 복잡도를 늘렸다.

2026-10-27 사용자 지시: *"ra 리드, 담당자 구분하지마. ra 는 단일 역활로 통일해. qa 는 없어."*

## 결정

**RA 3역할(ra-lead/ra-member/qa-lead)을 단일 `ra` 역할로 통합한다.** 최종 역할 체계는 4역할: `admin`(4) > `ra`(3) > `viewer`(1) > `auditor`(0.5).

- `ra`는 구 ra-lead의 위계 레벨(3)을 승계 — 기존 minRole 게이트 동작 보존
- qa-lead 전용 특전(`validation.run` additionalRoles 등)은 `ra`가 승계
- `user_role` pgEnum 재생성 (마이그레이션 0117 + 롤백, 실DB 양방향 검증)
- 사이드바: 인박스·전문가 검토가 모든 RA에게 노출 (viewer 3개 / ra 5개 / admin 6개 메뉴)

## 이유

- 역할 위계가 실제 조직 구조(단일 RA 팀)와 일치하지 않음 — 구분 없애야 권한 모델이 조직을 정확히 반영
- qa-lead 계층 분리 테스트·additionalRoles 예외는 실사용자 없는 역할을 위한 유지 비용
- 단일화로 RBAC 매트릭스·문서·테스트 전반 복잡도 감소 (140파일 정리)

## 영향

- 위계 복원 불가: 롤백 시 모든 `ra`는 `ra-member`(하한)로 매핑 — 위계 재구분은 불가능
- QA 독립 서명(21 CFR Part 11 관점)이 사라짐 — 조직에 QA 역할이 없으므로 RA+admin 이중 서명 체계로 운영
- 기존 세션은 즉시 신 규칙 적용 (session callback이 매 요청 DB role 조회)

## 참고

- Related: #547 (구현 이슈 — 커밋 `41f37d7`, 실사이트 배포·검증 완료)
- 마이그레이션: `migrations/0117_unify_ra_role.sql` (+ rollback)
- 변경 문서: docs/architecture.md · docs/compliance.md · docs/electronic-signatures.md · docs/api-reference.md · docs/v3/*
