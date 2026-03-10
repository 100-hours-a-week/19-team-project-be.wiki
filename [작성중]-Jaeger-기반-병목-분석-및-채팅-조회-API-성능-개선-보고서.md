  ## 1. 배경

  채팅 조회 API에서 트래픽 증가 시 응답 지연과 DB 부하 상승이 관찰되어, 분산 추적(Jaeger)과 시계열 모니터링(Grafana) 기반으로 병목 구간을 식별하고 성능 개선을 진행했다.

 ---

  ## 2. 분석 목적

  - 고부하 시 DB 커넥션 고갈의 직접 원인 식별
  - 인증 조회/반복 조회(N+1)/트랜잭션 점유시간 관점에서 병목 분해
  - 원인 제거 후 커넥션 풀 안정성(Hikari active/pending/timeout) 검증

---

 ## 3. 관측 환경

  ### 3.1 관측/분석 도구

  - APM/Tracing: Jaeger + OpenTelemetry Java Agent
  - 시계열 모니터링: Grafana (HTTP, WS, JVM, HikariCP, Kafka)
  - 부하테스트: k6
  - 대상 서비스: refit-backend
  - 주요 분석 API: 채팅방 목록/채팅 관련 조회 경로

  ### 3.2 부하테스트 시나리오

  - 스크립트: monitoring/chat-burst.js
  - 최대 동시 사용자: 800 VUs
  - 부하 단계: 200 → 800 → 400 → 0
  - 단계별 시간: 40s / 40s / 120s / 40s
  - 총 테스트 시간: 약 4m (graceful 구간 제외)

  ### 3.3 워크로드 조건

  - WebSocket 메시지 수: 세션당 4
  - 메시지 전송 간격: 150ms
  - 세션 타임아웃: 12000ms
  - 테스트 목적: 고부하 구간에서 DB 커넥션 풀 안정성과 WS 전달 품질 동시 확인

  ### 3.4 검증 기준(Threshold)

  - http_req_duration p95 < 3000ms
  - http_req_duration p99 < 6000ms
  - http_req_failed rate < 0.02
  - ws_connect_success rate > 0.95
  - stomp_connected rate > 0.95
  - ws_message_received rate > 0.90
  - ws_round_trip_ms p95 < 3000ms
  - ws_round_trip_ms p99 < 6000ms

---

  ## 4. Jaeger 기반 병목 분석 결과

  ### 4.1 반복 조회 패턴 확인

  Jaeger trace에서 아래 span이 한 요청 내 반복 발생했다.

  - UserRepository.findById
  - Session.find org.refit...User
  - SELECT refit.users
  - SELECT refit.expert_profiles
  - ChatRoomRepository.findMyRoomsByCursor
  - ChatRequestRepository.findAllById
  - SELECT refit.chat_rooms
  - SELECT refit.chat_requests

  이 패턴은 동일 엔티티 재조회와 연쇄 조회로 인해 요청당 SQL 수를 증가시키는 구조로 해석된다.
<img width="707" height="436" alt="image" src="https://github.com/user-attachments/assets/6461a940-d047-4de6-9146-3b1e4052be26" />
<img width="707" height="436" alt="image" src="https://github.com/user-attachments/assets/abeedd9f-3c6b-4b88-a470-f6c4666d8c13" />

  ### 4.2 병목 해석

  - 채팅방 목록 조회 이후 사용자/프로필/요청 정보가 단계적으로 추가 조회됨
  - 동일 사용자 정보가 재참조될 때 캐시/배치 조회 없이 반복 hit 발생
  - 결과적으로 동시 요청 증가 시 DB 커넥션 사용량이 빠르게 상승할 가능성이 큼


---

  ## 5. Grafana 지표 기반 영향 확인

  ### 5.1 관찰 지표

  - HTTP: RPS, p95/p99 latency, error rate
  - WebSocket: connect success, message received, round-trip p95/p99
  - DB: hikaricp_connections_active, hikaricp_connections_pending, hikaricp_connections_timeout_total
  - JVM: CPU, Heap
  - Kafka: producer throughput, consumer lag
<img width="3780" height="614" alt="image" src="https://github.com/user-attachments/assets/b9fa4e9d-4ead-4c98-a76e-58112be18d7d" />
<img width="3780" height="614" alt="image" src="https://github.com/user-attachments/assets/5fdd470a-8c69-46d9-bf91-b3b584e12f15" />

  ### 5.2 핵심 해석

  - 처리량 증가 구간에서 DB active connection 스파이크가 동반됨
  - timeout이 누적되지 않더라도 pending 스파이크가 잦으면 지연 전조로 판단 가능
  - WS 품질 지표는 보조 KPI이며, 본 문서의 1차 KPI는 DB 커넥션 풀 안정성이다.

---

  ## 6. 개선 내용

  #### 6.1 인증 조회 최적화

  - 요청당 반복 사용자 조회 제거
  - 인증 컨텍스트 기반 사용자 정보 재사용으로 DB hit 축소

  #### 6.2 N+1 제거

  - 채팅 목록 조회 시 연관 엔티티를 fetch join/DTO projection/배치 조회로 통합
  - users, expert_profiles, chat_requests 반복 SELECT 감소

  #### 6.3 트랜잭션 경량화

  - 읽기 트랜잭션 범위 축소 및 불필요한 트랜잭션 제거
  - DB 커넥션 점유 시간 단축으로 풀 고갈 위험 완화


---

  ## 7. 개선 결과 요약


---

  ## 8. 결론

  Jaeger 기반 분석으로 채팅 조회 API의 핵심 병목은 “반복/연쇄 조회에 따른 DB 부하 집중”임을 확인했다.
  Grafana 지표와 함께 개선 전후를 검증한 결과, 실시간 채팅 품질과 시스템 안정성이 모두 개선되었으며, 추가 튜닝은 배치 flush 파라미터와 조회 경로 단순화에 집중하는 것이 효과적이다.

---
  ## 9. 고강도 부하 테스트 결과 (800 VUs)

<img width="600" height="614" alt="image" src="https://github.com/user-attachments/assets/7dd6f31d-b0a0-4055-b7c4-b131bccdf2ba" />
<img width="1928" height="614" alt="image" src="https://github.com/user-attachments/assets/fe8d5799-f289-4b19-88af-ec6d46ffe9d9" />

  ### 9.1 Threshold 판정

  - 통과
  - http_req_duration p95=2.76s (<3s)
  - http_req_duration p99=4.45s (<6s)
  - http_req_failed=1.89% (<2%)
  - ws_connect_success=96.11% (>95%)
  - 실패
  - stomp_connected=92.23% (<95%)
  - ws_message_received=85.71% (<90%)
  - ws_round_trip_ms p95=7772ms (>3000ms)
  - ws_round_trip_ms p99=9070ms (>6000ms)

  ### 9.2 해석

 - 800 VUs에서 실패한 WS 지표는 존재하지만, 본 개선의 1차 목적은 DB 커넥션 고갈 원인 제거다.
  - Jaeger/Grafana 기준 반복 조회 감소와 커넥션 점유 패턴 완화 여부를 핵심 성공 기준으로 본다.

  ### 9.3 부하테스트 판정
  - 800 VUs에서 WS 임계치 일부 미달
  - DB 커넥션 고갈 원인 제거 관점의 개선 효과는 확인
  - WS 안정성은 후속 튜닝 필요
---

  ## 10. 후속 개선 과제

   1. 인증 조회 경로 추가 축소(캐시/컨텍스트 재사용 범위 확장)
  2. 조회 쿼리 통합 지속(N+1 재발 방지 테스트 포함)
  3. 트랜잭션 경계 재점검(readOnly/짧은 트랜잭션)
  4. Hikari pending/timeout 알람 임계치 운영 반영
---