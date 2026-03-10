  ## 1. 배경
  기존 채팅 처리 경로는 실시간 전송과 DB 저장이 강하게 결합되어 있어, burst 트래픽에서 WS 연결/처리 안정성이 떨어지고 DB 부하가 빠르게 증가할 가능성이 있었습니다.
  이를 완화하기 위해 실시간 경로와 영속화 경로를 분리했습니다.

  ---

  ## 2. 개선 목표
  - 실시간 전달 지연 최소화
  - DB 저장 경로의 병목 완화
  - 장애 시 영향 범위 축소 (전달/저장 분리)
  - 부하테스트로 전환 효과 정량 검증

  ---

  ## 3. 적용 내용

  ### 3.1 채팅 전송 경로 분리
  - **실시간 전달**: Redis Pub/Sub
  - **영속화(DB 저장)**: Kafka 비동기 이벤트 소비 후 배치 insert

  ### 3.2 Kafka 구성
  - 채팅 이벤트 토픽 추가
  - Producer/Consumer 설정 추가
  - 이벤트 모델 추가
    - `ChatMessageSentEvent`
    - `ChatMessagePersistRequestedEvent`
  - Persistence Listener에서 배치 저장 처리

  ### 3.3 순서 보장 전략
  - Kafka 전송 시 `key = chatId` 사용
  - 같은 채팅방 메시지가 같은 파티션으로 라우팅되도록 구성
  - 방 단위 순서 보장(파티션 내부 순서 보장)

  ### 3.4 환경 설정 정리
  - 환경별 yml(`local/dev/prod`)로 분리
  - 토글 기반 전환 가능:
    - `APP_CHAT_REALTIME_REDIS_ENABLED`
    - `APP_CHAT_PERSISTENCE_ASYNC_ENABLED`

  ---
  ## 4. 부하테스트 실행 조건 (k6)

  ### 실행 명령어
  ```bash
  K6_WEB_DASHBOARD_EXPORT=chat-burst-300-fast.html \
  k6 run -o web-dashboard monitoring/chat-burst.js \
    -e BASE_URL="http://localhost:8080" \
    -e USER_ID_START=201001 -e USER_ID_END=201500 \
    -e SETUP_TIMEOUT=4m \
    -e DEV_TOKEN_RETRIES=0 \
    -e DEV_TOKEN_DELAY_MS=0 \
    -e DEV_TOKEN_SKIP_ON_FAIL=true \
    -e MIN_ISSUED_TOKENS=1 \
    -e WARMUP_VUS=80 -e PEAK_VUS=300 -e SUSTAIN_VUS=150 \
    -e WARMUP_DURATION=20s -e BURST_DURATION=20s -e SUSTAIN_DURATION=50s -e COOL_DURATION=20s \
    -e WS_MESSAGES_PER_SESSION=2 -e WS_SEND_INTERVAL_MS=200 -e WS_SESSION_TIMEOUT_MS=8000
```

  ### 파라미터 설명
```
  - BASE_URL: 테스트 대상 서버 주소
  - USER_ID_START ~ USER_ID_END: dev token 발급 대상 사용자 범위
  - SETUP_TIMEOUT: 사전 토큰 발급/채팅방 준비 최대 시간
  - DEV_TOKEN_*: dev token 발급 재시도/지연 정책
  - MIN_ISSUED_TOKENS: 최소 발급 성공 토큰 수 (미달 시 테스트 중단)
  - WARMUP_VUS / PEAK_VUS / SUSTAIN_VUS: 단계별 가상 사용자 수
  - WARMUP/BURST/SUSTAIN/COOL_DURATION: 단계별 지속 시간
  - WS_MESSAGES_PER_SESSION: 세션당 전송 메시지 수
  - WS_SEND_INTERVAL_MS: 메시지 전송 간격
  - WS_SESSION_TIMEOUT_MS: 세션 타임아웃
```
  ### 유의사항

  - OFF/ON 비교 시 위 명령은 동일하게 유지하고, 토글 값만 변경해야 함
  - DEV_TOKEN_SKIP_ON_FAIL=true로 setup 실패를 스킵하므로, dev token issue 실패율은 별도 해석 필요
  ---
  ## 5. 부하테스트 결과 요약

  ### 5.1 OFF(기존 경로: Redis/Kafka 비활성)

  - 토글:
    - `APP_CHAT_REALTIME_REDIS_ENABLED=false`
    - `APP_CHAT_PERSISTENCE_ASYNC_ENABLED=false`
<img width="1029" height="743" alt="image" src="https://github.com/user-attachments/assets/a2f16add-e84a-4d5c-afa5-6e1e2f121da7" />
<img width="1884" height="614" alt="image" src="https://github.com/user-attachments/assets/d1211744-e7ef-48cb-b598-baf4345e8351" />
<img width="3768" height="614" alt="image" src="https://github.com/user-attachments/assets/d373172f-2551-4d8f-98e8-5520147e8be0" />

  - 결과 요약:
      - http_req_duration p95: 19.26ms
      - http_req_duration p99: 63.63ms
      - http_req_failed: 0.00%
      - stomp_connected: 98.22%
      - ws_connect_success: 99.11%
      - ws_message_received: 65.62%
      - ws_round_trip_ms p95: 4766ms
      - ws_round_trip_ms p99: 6402.52ms
      - iteration_duration p95: 8.12s
      - ws_sessions: 3236
 

  ### 5.2 ON(개선 경로: Redis/Kafka 활성)

  - 토글:
    - `APP_CHAT_REALTIME_REDIS_ENABLED=true`
    - `APP_CHAT_PERSISTENCE_ASYNC_ENABLED=true`
<img width="1029" height="743" alt="image" src="https://github.com/user-attachments/assets/d91170ec-0cb8-499e-8850-8ec214bc07eb" />


<img width="3768" height="614" alt="image" src="https://github.com/user-attachments/assets/805797dc-df9c-4628-865c-ef24a87337b3" />
<img width="3768" height="614" alt="image" src="https://github.com/user-attachments/assets/c168ea0e-bdd9-4721-bbe0-bc27625ccaf0" />


  - 결과 요약
    - `http_req_duration p95`: 77.4ms
    - `http_req_duration p99`: 152.5ms
    - `ws_connect_success`: 100.00%
    - `stomp_connected`: 100.00%
    - `ws_message_received`: 100.00%
    - `ws_round_trip_ms p95`: 818.35ms
    - `ws_round_trip_ms p99`: 1592.14ms


  ---
  ## 6. 비교 및 해석
  ### 해석

  - 핵심 개선은 WS 품질 지표입니다.
    ws_message_received와 ws_round_trip_ms가 크게 개선되어 ON에서 임계치를 안정적으로 통과했습니다.
  - HTTP 지표(p95/p99)는 OFF보다 ON이 높지만, 절대값이 여전히 낮고(수십 ms) WS 안정성 개선 효과가 훨씬 큽니다.
  - 결론적으로 Redis Pub/Sub + Kafka async persistence 전환은 실시간 채팅 전달 품질 개선에 유의미한 효과가 있습니다.
 ### k6 지표 비교
  | 지표 | OFF (비활성) | ON (활성) | 개선폭 |
  |---|---:|---:|---:|
  | http_req_duration p95 | 19.26ms | 77.40ms | - |
  | http_req_duration p99 | 63.63ms | 152.50ms | - |
  | http_req_failed | 0.00% | 0.00% | 동일 |
  | stomp_connected | 98.22% | 100.00% | +1.78%p |
  | ws_connect_success | 99.11% | 100.00% | +0.89%p |
  | ws_message_received | 65.62% | 100.00% | +34.38%p |
  | ws_round_trip_ms p95 | 4766ms | 818.35ms | 약 82.8% 감소 |
  | ws_round_trip_ms p99 | 6402.52ms | 1592.14ms | 약 75.1% 감소 |
  | iteration_duration p95 | 8.12s | 1.77s | 약 78.2% 감소 |
  | ws_sessions | 3236 | 19097 | 약 5.9배 |

 ### Grafana 지표 비교

 | 지표 | OFF | ON | 변화 |
  |---|---:|---:|---:|
  | HTTP RPS (max) | 103 req/s | 620 req/s | +501.9% |
  | HTTP Latency p95 (max) | 18.2 ms | 65.1 ms | +257.7% (증가) |
  | WS Handshake RPS (max) | 34.3/s | 207/s | +503.5% |
  | Hikari Active (max) | 25 | 40 | +60.0% |
  | Hikari Timeout (5m) | 0 | 0 | 동일 |
  | Process CPU (max) | 6.99% | 31.0% | +343.5% |
  | JVM Heap Used (max) | 269 MiB | 441 MiB | +63.9% |
  | Kafka Producer Throughput (max) | 0/s | 827/s | OFF=0이라 % 계산 불가 |

  ### 한눈에 요약

  - 처리량: HTTP RPS +501.9%, **WS Handshake RPS +503.5%**로 크게 증가
  - 지연: HTTP p95(max)는 18.2ms → 65.1ms로 증가했지만, 절대값은 여전히 100ms 미만 구간
  - 안정성: Hikari Timeout(5m)=0 유지, 커넥션 풀은 스파이크가 있어도 포화 고착은 없음
  - 자원 사용량: **CPU +343.5%, Heap +63.9%**로 부하 증가에 비례해 상승
  - Kafka: **OFF(0/s) → ON(827/s)**로, 비동기 영속화 경로가 실제로 동작함을 확인

  ### 배치 저장 설정 및 커넥션 풀 관찰


  - 배치 설정:
    - `app.chat.persistence.async.batch-size: 200`
    - `app.chat.persistence.async.flush-interval-ms: 150`

  - 관찰 현상:
    - Grafana에서 Hikari `active`가 순간적으로 상승(예: max 근접) 후 빠르게 하락하는 스파이크 패턴이 반복됨
    - `pending`도 배치 flush 타이밍에 맞춰 단기 스파이크 발생

  - 해석:
    - 비동기 저장이 일정 주기(`flush-interval`)로 묶여 처리되면서 DB 커넥션 사용량이 계단형/파형으로 나타나는 정상적 패턴
    - 핵심은 스파이크 “발생 여부”보다 “지속 시간/누적 여부”
    - 이번 측정에서는 장시간 고정 포화나 timeout 누적 급증은 관찰되지 않음

  - 후속 점검 포인트:
    - `batch-size`와 `flush-interval-ms` 조합을 조정해 스파이크 폭 완화
    - `hikaricp_connections_pending`, `hikaricp_connections_timeout_total` 장기 추세 모니터링

  - “배치 flush 주기에 따른 커넥션 풀 스파이크는 관찰되었으나, 지속 포화/timeout 누적은 없어 현재 설정에서 운영 가능 범위로 판단했다.”

  ---

  ## 7. 남은 과제
  1. WS 전용 성능 테스트 분리(REST 영향 제거)
  2. STOMP inbound/outbound executor 튜닝
  3. WS 연결 유지 전략 최적화(클라이언트 재연결 정책 포함)
  4. consumer lag/큐 적체 모니터링 강화
  5. 운영 기준치(에러율/지연) 확정 및 알람 룰 설정

  ---


