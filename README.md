# BidLive — 실시간 경매 서비스 · 경매 엔진 (Auction Engine)

2026-2 DevOps 팀 프로젝트 **BidLive**(팀 삼세판, 4인, 2026.9.16 ~ 12.9)에서 제가 맡은 **경매 엔진(백엔드)** 파트를 정리한 저장소입니다. 팀장도 함께 맡았습니다.

- 팀 저장소 (전체 코드·커밋·PR): **[ThreeRoun/Realtime-Auction-Service](https://github.com/ThreeRoun/Realtime-Auction-Service)**
- 이 저장소의 `auction-engine/` 폴더는 팀 저장소 `baseline`의 **최종 상태(2026-12-18, 커밋 `50aee1c`)를 복사한 것**입니다. 배포 설정(k8s), 다른 파트, 모니터링 스택은 팀 저장소에 있습니다.

## 프로젝트 개요

물건 하나를 여러 사용자가 동시에 입찰해 최고가로 낙찰받는 서비스입니다. 실결제 없이 가입 시 주는 크레딧(500,000)으로 처리합니다. 서비스 자체보다 **CI/CD와 협업 프로세스 실습**이 목적인 프로젝트였고, 이슈 → 브랜치 → PR → CI → 리뷰 승인 → 머지 → 자동 배포 흐름으로 진행했습니다.

| 파트 | 담당 |
| --- | --- |
| **경매 엔진** (Spring Boot · PostgreSQL) | **오승민 (팀장)** |
| 실시간 중계 엔진 (Node.js · WebSocket) | 김수연 |
| Frontend (React · Playwright) | 최은오 |
| DevOps / Infra (k3s · GitHub Actions) | 이승철 |

**경매 엔진 기술 스택**: Java 21, Spring Boot, JPA, PostgreSQL 16, Flyway, Redis 7 (Pub/Sub), JWT, ShedLock, Prometheus/Micrometer, OpenTelemetry

## 핵심 기술 과제

1. **동시 입찰의 정확한 순서 판정**
   상품 행에 비관적 락(`SELECT ... FOR UPDATE`)을 걸고 그 안에서 금액·마감·쿨다운·크레딧을 검증합니다. 같은 순간에 들어온 입찰 중 하나만 최고가로 확정되고, 진 쪽 입찰도 로그 테이블(`is_valid = false`)에 남습니다. 커밋 후에 Redis로 `bid_placed` 이벤트를 발행합니다.
2. **마감 직전 입찰 처리 (안티 스나이핑)**
   마감 30초 안에 유효 입찰이 들어오면 마감을 1분 연장합니다(1회 제한). 연장 시 `auction_extended` 이벤트를 발행합니다.

## 구현한 기능

**경매 핵심 로직**
- Product / Bid / User 데이터 모델과 Flyway 마이그레이션, 비관적 락 기반 입찰 API
- 마감 연장(안티 스나이핑), 입찰 쿨다운, 판매자 본인 입찰 차단, 마감 시각 이후 입찰 거절
- 낙찰 확정과 크레딧 차감. 1순위 크레딧이 부족하면 차순위로 승계하고, 판매자에게 대금을 지급
- 입찰 시 크레딧 묶기, 보유 크레딧 초과 입찰 차단
- 입찰 취소: 최고 입찰을 취소하면 크레딧이 충분한 직전 입찰로 복원
- 상태 자동 전이 스케줄러 (ShedLock으로 중복 실행 방지)

**API · 인증**
- 회원가입 / 로그인 (JWT), 상품 등록·목록·상세, 입찰 이력, 이미지 업로드, 마이페이지 "내 경매" 조회
- 사용자 조회 API 인증 필수화 (타인에게는 닉네임 등 공개 정보만 반환)
- 응답에 거절 사유·최소 입찰가·입찰자/낙찰자 닉네임 추가

**운영 · 관측**
- Prometheus 지표 (입찰/연장/낙찰/거절 사유별 비즈니스 지표), JSON 로그, Grafana 대시보드 패널
- graceful shutdown, 운영 환경에서 `JWT_SECRET` 기본값 사용 차단, Redis 장애 시 이벤트 발행 대기를 1초로 제한
- CI에 경매 엔진 테스트 job 추가
- **AI 모니터**: Prometheus·Loki 지표를 규칙으로 먼저 거르고, 수상한 경우에만 Claude가 판단해 GitHub 이슈를 자동 등록

## 동시 입찰 정합성 테스트 (최종 발표)

상품 1개에 N개 계정이 같은 금액으로 동시에 입찰하는 상황을 50명부터 10,000명까지 늘려가며 측정했습니다.

| 결과 | 내용 |
| --- | --- |
| 정합성 | 10,000명 동시 입찰에서도 최고가는 **1건만 확정** |
| 처리율 (교내망) | 5,000명까지 100%, 6,000명 76%, 10,000명 62% |
| 외부망 실패 원인 | 1,000명 중 28%가 연결 끊김. 서버 5xx 0건이라 네트워크 구간의 한계로 판단 |
| 6,000명 이상 실패 원인 | DB 커넥션 대기 누적 → 헬스체크 실패 → k8s가 엔진 재시작 → 502 |

한계: 같은 상품의 입찰은 락 때문에 순차 처리되는 구조라, 요청 수 제한(429)이나 헬스체크 완화로는 오류의 형태만 바뀌고 처리량은 그대로입니다.

## 관련 PR (팀 저장소, 주요 항목)

- 기반: [#5 DB 스키마 + 비관적 락](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/5) · [#13 상품/입찰 API](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/13) · [#24 안티 스나이핑](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/24) · [#32 낙찰·크레딧·상태 전이 스케줄러](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/32) · [#37](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/37) / [#38 JWT 인증](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/38)
- 기능 보강: [#77 연장 횟수 제한 + 쿨다운](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/77) · [#155 마감 후 입찰 거절](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/155) · [#171 판매자 대금 지급](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/171) · [#172 크레딧 묶기](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/172) · [#191 입찰 취소](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/191)
- 운영·관측: [#107 Prometheus](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/107) · [#122 ShedLock](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/122) · [#126 비즈니스 지표](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/126) · [#132 AI 모니터](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/132) · [#147 Redis 장애 대응](https://github.com/ThreeRoun/Realtime-Auction-Service/pull/147)

## 이 저장소에만 있는 것: PR 테스트 + AI 실패 분석 파이프라인

`main`으로 PR을 올릴 때마다 `auction-engine` 테스트를 돌리고, 실패하면 Gemini API가 원인과 수정 방향을 PR 코멘트로 남깁니다(`.github/workflows/test-ai-triage.yml`).

시연으로 비관적 락을 일부러 제거해 봤습니다. 동시성 테스트가 `expected: 1, but was: 7`로 바로 실패했고, AI 코멘트는 원인을 Race Condition으로 진단하면서 원래 해법인 `PESSIMISTIC_WRITE` 락을 제안했습니다. 과정은 [DEMO_NOTES.md](DEMO_NOTES.md)에 정리했습니다.

## 실행

```bash
docker compose up -d          # PostgreSQL, Redis
cd auction-engine && ./gradlew test
```
