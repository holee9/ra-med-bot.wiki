# Regula Wiki — 프로젝트 허브

> **Regula** (의료기기 RA 전문가 AI 챗봇) 개발 문서 허브

---

## 📊 프로젝트 현황

| 항목 | 상태 | 비고 |
|------|------|------|
| **Phase** | 1 (기반 구축) | README, Labels, Wiki 초기화 완료 |
| **SPEC** | 작성 예정 | 다음 단계 |
| **구현** | 계획 중 | SPEC 완료 후 시작 |

---

## 🧭 프로젝트 운영 철학

Regula는 코드 저장소이면서 동시에 **장기 기억을 GitHub에 남기는 프로젝트**입니다. 모든 의미 있는 작업은 GitHub Issue로 의도와 범위를 먼저 기록하고, 오래 유지될 의사결정과 교훈은 Wiki에 남깁니다.

```text
No issue, no implementation.
No ADR/wiki note, no durable architecture decision.
No citation/audit check, no RA feature completion.
```

자세한 원칙은 [Project Philosophy](Project-Philosophy)를 참조하세요. 기준 이슈는 [Issue #1](https://github.com/holee9/ra-med-bot/issues/1)입니다.

---

## 🗂️ Wiki 구조

### [Regula One-Page Infographic](Regula-One-Page-Infographic)
프로젝트 핵심 가치, 기능, 신뢰성 장치, 기술 기반을 한 장으로 요약한 인포그래픽


### [Project Philosophy](Project-Philosophy)
프로젝트 장기 기억과 작업 시작 원칙
- GitHub Issues = 작업 의도와 진행 이력
- GitHub Wiki = ADR, Lessons Learned, 도메인/아키텍처 기억
- README + `.codex/project-memory.md` = 신규 참여자/에이전트 진입점

### [Architecture Decisions](Architecture-Decisions/)
아키텍처 의사결정 기록 (ADR)
- 기술 스택 선택 이유
- 규제 준수 설계
- 보안/감사 결정

### [Domain Knowledge](Domain-Knowledge/)
Regula 도메인 지식
- 규제 환경 (FDA, EU MDR, MFDS, NMPA, PMDA)
- Citation 계약
- Expert review 게이팅

### [SPEC Log](SPEC-Log/)
SPEC 문서 이력
- 모든 SPEC 번호 목록
- SPEC 간 의존관계
- 의사결정 이력

### [Development Guide](Development-Guide/)
개발 가이드
- 워크플로우 (Issues → SPEC → PR)
- 설정 방법
- 테스트 전략

### [Lessons Learned](Lessons-Learned)
실수 + 해결법 누적
- 피해야 할 안티패턴
- 문제 해결 사례

---

## 🔗 외부 링크

| 리소스 | 링크 |
|--------|------|
| **GitHub Repo** | https://github.com/holee9/ra-med-bot |
| **Issues** | https://github.com/holee9/ra-med-bot/issues |
| **Design Handoff** | `RA-bot-design/design_handoff_regula/README.md` |
| **abyz-lab** | https://abyz-lab.work |

---

**최종 업데이트**: 2026-04-30
