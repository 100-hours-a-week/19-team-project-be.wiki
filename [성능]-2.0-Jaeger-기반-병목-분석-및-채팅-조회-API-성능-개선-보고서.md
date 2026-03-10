  ## 1. 배경

  채팅 조회 API에서 트래픽 증가 시 응답 지연과 DB 부하 상승이 관찰되었다.
  Jaeger/Grafana 기반으로 병목을 식별하고, DB 커넥션 고갈 원인(인증 조회 반복, N+1, 트랜잭션 점유시간)을 제거하는 개선을 진행했다.

 ---


  ## 2. 관측 환경

  - APM/Tracing: Jaeger + OpenTelemetry Java Agent
  - 모니터링: Grafana (HTTP, WS, JVM, HikariCP, Kafka)
  - 부하테스트: k6 (`monitoring/chat-burst.js`)
  - 대상 서비스: `refit-backend`
  - 부하 프로필: `200 → 800 → 400 → 0` (40s / 40s / 120s / 40s)
  - 워크로드: 세션당 메시지 4개, 전송 간격 150ms, 세션 타임아웃 12000ms
---

 ## 3. Jaeger 기반 병목 분석

  ### 3.1 반복 조회 패턴

  단일 요청 내 아래 span/SQL이 반복 발생했다.

  - `UserRepository.findById`
  - `Session.find org.refit...User`
  - `SELECT refit.users`
  - `SELECT refit.expert_profiles`
  - `ChatRoomRepository.findMyRoomsByCursor`
  - `ChatRequestRepository.findAllById`
  - `SELECT refit.chat_rooms`
  - `SELECT refit.chat_requests`

  이 패턴은 동일 엔티티 재조회 + 연쇄 조회로 요청당 SQL 수를 증가시키는 구조다.
<img width="707" height="436" alt="image" src="https://github.com/user-attachments/assets/6461a940-d047-4de6-9146-3b1e4052be26" />
<img width="707" height="436" alt="image" src="https://github.com/user-attachments/assets/abeedd9f-3c6b-4b88-a470-f6c4666d8c13" />

 ### 3.2 병목 해석

  - 채팅방 조회 후 사용자/프로필/요청 정보가 단계적으로 추가 조회됨
  - 동일 사용자 재참조 시 캐시/배치 조회 없이 반복 DB hit 발생
  - 동시 요청 증가 시 DB 커넥션 사용량 급증 가능

  ---

  ## 4. Grafana 지표 확인


<img width="3780" height="614" alt="image" src="https://github.com/user-attachments/assets/b9fa4e9d-4ead-4c98-a76e-58112be18d7d" />
<img width="3780" height="614" alt="image" src="https://github.com/user-attachments/assets/5fdd470a-8c69-46d9-bf91-b3b584e12f15" />


  핵심 해석:

  - 처리량 증가 구간에서 DB active connection 스파이크 동반
  - pending 스파이크 빈도가 높으면 지연 전조로 해석 가능
  - 본 문서의 1차 KPI는 WS가 아니라 DB 커넥션 풀 안정성

---

  ## 5. 개선 내용

  ### 5.1 인증 조회 최적화

  - 요청당 반복 사용자 조회 제거
  - 인증 컨텍스트 기반 사용자 정보 재사용으로 DB hit 축소

  ### 5.2 N+1 제거

  - 채팅 목록 조회 시 fetch join/DTO projection/배치 조회로 통합
  - `users`, `expert_profiles`, `chat_requests` 반복 SELECT 감소

  ### 5.3 트랜잭션 경량화

  - 트랜잭션 범위 축소로 DB 커넥션 점유 시간 단축

---

  ## 6. 결과 요약 

  - `hikaricp_connections_pending`: [개선 전] → [개선 후]
  - `hikaricp_connections_timeout_total`: [개선 전] → [개선 후]
  - 요청당 SQL 수(대표 API): [개선 전] → [개선 후]
  - `http_req_duration p95`: [개선 전] → [개선 후]
---

 ## 7. 고강도 부하 테스트 결과 (800 VUs)

<img width="600" height="614" alt="image" src="https://github.com/user-attachments/assets/7dd6f31d-b0a0-4055-b7c4-b131bccdf2ba" />
<img width="1928" height="614" alt="image" src="https://github.com/user-attachments/assets/fe8d5799-f289-4b19-88af-ec6d46ffe9d9" />

 ### 7.1 Threshold 판정

  - 통과
  - `http_req_duration p95=2.76s` (`<3s`)
  - `http_req_duration p99=4.45s` (`<6s`)
  - `http_req_failed=1.89%` (`<2%`)
  - `ws_connect_success=96.11%` (`>95%`)

  - 실패
  - `stomp_connected=92.23%` (`<95%`)
  - `ws_message_received=85.71%` (`<90%`)
  - `ws_round_trip_ms p95=7772ms` (`>3000ms`)
  - `ws_round_trip_ms p99=9070ms` (`>6000ms`)

 ### 7.2 판정

  - WS 임계치 일부 미달
  - DB 커넥션 고갈 원인 제거 관점의 개선 효과는 확인
  - WS 안정성은 후속 튜닝 필요


---

  ## 8. 후속 과제

  1. 인증 조회 경로 추가 축소(캐시/컨텍스트 재사용 범위 확장)
  2. 조회 쿼리 통합 지속(N+1 재발 방지 테스트 포함)
  3. Hikari `pending/timeout` 알람 임계치 운영 반영
---
## 9. 결론

  병목의 핵심은 반복/연쇄 조회와 트랜잭션 점유시간 증가에 따른 DB 부하 집중이었다.
  Jaeger/Grafana 기반 개선으로 DB 커넥션 고갈 위험 완화 방향을 확인했으며, 다음 단계는 WS 안정성 튜닝이다.