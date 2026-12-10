# 문서 목차

TMI 프로젝트 문서. 개요는 [README](../README.md).

## 설계·기술

- [실서비스 공개 전 보완 작업](CHANGELOG_PRELAUNCH.md)
- [챗봇 역할 분리 구현 — 2026-10-23](CHATBOT_ARCHITECTURE_20261023.md)
- [장학금·청년정책 상담 분리](CONSULTATION_SPLIT_20261024.md)
- [배포 세팅](DEPLOY.md)
- [장학금 빈 결과 진단 및 청년정책 공고 기반 문진](POLICY_INTAKE_AND_CATALOG_20261024.md)
- [수집 시 공고 원문 대조 검증](POSTING_DOCUMENT_VALIDATION_20261024.md)
- [TMI PPT 원본 내용 (사용자 제공 / 작업용 보관)](ppt_content_source.md)
- [발표 템플릿 형식 분석 (사용자 제공 PDF 6p 기준 / 작업용)](ppt_template_spec.md)
- [TMI 기술 스펙 및 발표 질의응답(Q&A) 가이드](TECH_SPECS_AND_QA.md)
- [TMI 기술 문서](TECHNICAL.md)
- [청년정책 API 원문 대조 파이프라인](YOUTH_POLICY_VALIDATION_20261027.md)
- [결제 혜택 데이터 수집 전략 (페이 / 통신사)](%EB%8D%B0%EC%9D%B4%ED%84%B0_%EC%88%98%EC%A7%91_%EC%A0%84%EB%9E%B5.md)
- [혜택 데이터 조사 로그 (검증 근거 및 신뢰도)](%EC%88%98%EC%A7%91_%EC%A1%B0%EC%82%AC%EB%A1%9C%EA%B7%B8.md)

## 구현 계획

- [장학 상담·작성 구현 계획](plans/SCHOLARSHIP_IMPLEMENTATION_PLAN.md)

## 운영 — 카드 혜택 수집

- [카드 혜택 조건 추출·버전 저장](operations/card/CARD_BENEFIT_EXTRACTION.md)
- [카드 혜택 기간 조사 및 갱신 정책](operations/card/CARD_BENEFIT_REFRESH_PLAN.md)
- [카드 공식 출처 수집: 현재 구현 및 실행](operations/card/CARD_COLLECTION_RUNBOOK.md)
- [Day 실적·유예·공유 한도 계산 진단](operations/card/CARD_DAY_CALCULATION.md)
- [Deep Oil 이용금액 한도 계산 진단](operations/card/CARD_DEEP_OIL_CALCULATION.md)
- [Deep Oil 공식 안내장 수집·교차 검증](operations/card/CARD_DEEP_OIL_DOCUMENT_CROSSCHECK.md)
- [신한 Deep Oil 생활서비스 추출](operations/card/CARD_DEEP_OIL_EXTRACTION.md)
- [공식 설명서 수집·복원·교차 검증](operations/card/CARD_DOCUMENT_CROSSCHECK.md)
- [하나카드 Day 조건 추출 확대](operations/card/CARD_HANA_DAY_EXTRACTION.md)
- [카드사 상품·혜택 수집 범위](operations/card/CARD_ISSUER_COLLECTION_SCOPE.md)
- [공식 가맹점 조회 페이지 수집과 DB 보관](operations/card/CARD_ISSUER_MERCHANT_CAPTURE.md)
- [카드사 업종과 지도 매장 연결 준비](operations/card/CARD_ISSUER_MERCHANT_MATCHING.md)
- [카드사 혜택 수집 파이프라인 설계](operations/card/CARD_ISSUER_PIPELINE_DESIGN.md)
- [K-패스 접힌 상세 안내 복원](operations/card/CARD_KPASS_DOCUMENT_EXTRACTION.md)
- [K-패스 연결 문서 경로와 수집 제한](operations/card/CARD_KPASS_LINKED_DOCUMENTS.md)
- [Mr.Life TIME 계산 진단](operations/card/CARD_MR_LIFE_CALCULATION.md)
- [신한카드 Mr.Life TIME 혜택 추출](operations/card/CARD_MR_LIFE_EXTRACTION.md)
- [카드 수집·재검토 우선순위 알림](operations/card/CARD_OPERATIONS_RUNBOOK.md)
- [공식 조건 확인 요청서](operations/card/CARD_POLICY_REVIEW.md)
- [카드 혜택 변경 비교와 재검토](operations/card/CARD_PROGRAM_CHANGE_REVIEW.md)
- [카드 혜택 승인·지도 게시](operations/card/CARD_PUBLICATION_RUNBOOK.md)
- [지도에서 보유 카드 등록](operations/card/CARD_REGISTRATION_RUNBOOK.md)
- [카드 프로그램 관리자 검토·재검증](operations/card/CARD_REVIEW_RUNBOOK.md)
- [카드 출처 수집 실패 진단·복구](operations/card/CARD_SOURCE_RECOVERY.md)
- [토스 오프라인 혜택 첫 로컬 게시](operations/card/CARD_TOSS_LOCAL_RELEASE.md)
- [토스 로컬 재검토·게시 갱신](operations/card/CARD_TOSS_LOCAL_RENEWAL.md)

## 운영 — 매장 수집

- [메가MGC커피 공식 매장 수집과 장소 대조](operations/store/MEGA_STORE_COLLECTION.md)
- [아웃백 공식 매장 수집 및 좌표 대조](operations/store/OUTBACK_STORE_COLLECTION.md)
- [파리바게뜨 공식 매장 수집 준비](operations/store/PARIS_STORE_COLLECTION.md)
- [매장 전체 주소 보완과 장소 조회 검증](operations/store/STORE_ADDRESS_COMPLETION.md)
- [공식 브랜드 매장 대조 및 시드 보호](operations/store/STORE_BRAND_REVIEW.md)
- [공식 매장 변경 감지와 검토 기록](operations/store/STORE_DIRECTORY_REVIEW.md)
- [공식 매장 정기 수집 워커](operations/store/STORE_DIRECTORY_SCHEDULER.md)

## 운영 — 지도 파이프라인

- [할인 지도 데이터 연결 및 갱신](operations/map/MAP_IMPLEMENTATION_PLAN.md)
- [할인 지도 목적 정합성 및 신뢰성 보완계획](operations/map/MAP_IMPROVEMENT_PLAN.md)
- [지도 혜택 통합 파이프라인 운영](operations/map/MAP_PIPELINE_RUNBOOK.md)

## 인수인계

- [인수인계 문서 — 대학생 혜택 통합 서비스](handover/HANDOVER_2026-08-29.md)

## 작업 현황

- [[2026-11-06] DB 수집 현황 개요](%EC%9E%91%EC%97%85%ED%98%84%ED%99%A9/DB%EA%B5%AC%EC%B6%95/DB_%EC%88%98%EC%A7%91%ED%98%84%ED%99%A9_%EA%B0%9C%EC%9A%94_20261106.md)
- [[2026-11-06] 데이터 출처·약관 결정 사항](%EC%9E%91%EC%97%85%ED%98%84%ED%99%A9/DB%EA%B5%AC%EC%B6%95/%EB%8D%B0%EC%9D%B4%ED%84%B0_%EC%B6%9C%EC%B2%98_%EC%95%BD%EA%B4%80_%EA%B2%B0%EC%A0%95%EC%82%AC%ED%95%AD_20261106.md)
- [[2026-11-06] 장학금 챗봇 (장학금 + 청년정책) — 구조도와 수집 현황](%EC%9E%91%EC%97%85%ED%98%84%ED%99%A9/%EC%9E%A5%ED%95%99%EA%B8%88%20%EC%B1%97%EB%B4%87/%EC%9E%A5%ED%95%99%EA%B8%88_%EC%B1%97%EB%B4%87_%EA%B5%AC%EC%A1%B0%EB%8F%84_%EC%88%98%EC%A7%91%ED%98%84%ED%99%A9_20261106.md)
- [[2026-11-06] 카드 혜택 지도 — 구조도와 수집 현황](%EC%9E%91%EC%97%85%ED%98%84%ED%99%A9/%ED%98%9C%ED%83%9D%20%EB%A7%B5/%EC%B9%B4%EB%93%9C_%ED%98%9C%ED%83%9D%EC%A7%80%EB%8F%84_%EA%B5%AC%EC%A1%B0%EB%8F%84_%EC%88%98%EC%A7%91%ED%98%84%ED%99%A9_20261106.md)
