# ADR-004: llm-wiki 지식 계층 ② 도입 + A안(pgvector 임베딩 캐시) 승격

## 상태

승인됨 (2026-11-05, #550·#552 완결 기준)

## 맥락

Regula 검색은 지식 계층 ①(NAS 문서 리트리버)만으로 운영되었다. llm-wiki(내부 Gitea `ra-llm-wiki`, 규제 지식 위키 — LLM이 생성·갱신하는 살아있는 문서)가 성숙하면서 이를 답변 근거로 병합할지가 과제였다(#550). B안(키워드 검색)으로 1차 병합 후 시험은행 40건 A/B에서 NAS 10% → 병합 15%(상승 +2, 회귀 0)를 확인, 계층 ②를 유지했다.

한글 재현율이 키워드 검색의 한계(유사도 ~0.50)에 걸렸고, 전량 임베딩(64K 엔트리 ≈ 4시간)은 매일 갱신되는 catalog 계약상 비용이 컸다.

## 결정

**llm-wiki를 지식 계층 ②로 Regula 검색에 병합하고, 검색 방식은 B안(키워드)에서 A안(pgvector 임베딩 캐시)으로 승격한다.**

- `llm_wiki_catalog_entries` 테이블 (마이그레이션 0118): title+summary MRL 1536 벡터, `content_hash` 증분 키 — 텍스트 불변 엔트리는 재임베딩 생략
- 리트리버(`lib/ai/retrievers/llm-wiki.ts`): 벡터 검색 우선 → B안 키워드 폴백(테이블 공석·임베딩 장애 시 자동) — 계층 ② 장애가 답변을 끊지 않음
- 증분 색인 `scripts/index-llm-wiki-catalog.ts` + 일 1회 갱신 래퍼 `scripts/refresh-llm-wiki.sh` (cron 03:25)

## 이유

- 한글 질의 유사도 실측: 키워드 0.50 → 벡터 0.81 — 한글 재현율이 A안 승격의 직접 근거
- content_hash 증분으로 재실행 시 임베딩 0건 — 매일 갱신 계약과 비용 양립
- 폴백 유지로 계층 ②는 "가용하면 더 좋은" 계층이지 단일 장애점이 아님

## 영향

- llm-wiki catalog(약 64K 엔트리)가 pgvector 캐시로 상시 유지됨 — catalog 구조 변화(매니페스트+타입별 JSONL 샤드)는 색인 스크립트가 흡수
- NAS(①)가 답변 신뢰도의 기저를 유지 — ②는 보강 계층
- 실측(2026-11-05 배포 후): 임베딩 64,126건 전량 캐시, 벡터 검색 유사도 0.845 (EU MDR CEP 질의)

## 참고

- Related: #550 (계층 ② 병합 — PR #551), #552 (A안 승격 — PR #553, main `ee8c7b8`)
- 설계문서: `docs/proposals/llm-wiki-retriever-design-2026-10-23.md`
- 마이그레이션: `migrations/0118_llm_wiki_catalog_embeddings.sql`
