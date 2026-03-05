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

  ## 4. 부하테스트 결과 요약

  ### 4.1 OFF(기존 경로: Redis/Kafka 비활성)

<img width="1903" height="678" alt="image" src="https://github.com/user-attachments/assets/56340a31-1c78-43b5-bbe4-9f2c4087de35" />
<img width="1903" height="616" alt="image" src="https://github.com/user-attachments/assets/049e6291-6023-4115-a083-3f0206a39d49" />
<img width="952" height="499" alt="image" src="https://github.com/user-attachments/assets/c353b3be-30bd-4299-8b17-477bfc2dafbf" />
<img width="952" height="499" alt="image" src="https://github.com/user-attachments/assets/30aceae5-02ce-4d7f-b97f-9cb5527f84b7" />

  - 토글:
    - APP_CHAT_REALTIME_REDIS_ENABLED=false
    - APP_CHAT_PERSISTENCE_ASYNC_ENABLED=false
  - 결과 요약:
    - http_req_duration p95: 2.55s
    - http_req_duration p99: 6.63s
    - ws_connect_success: 59.49%
    - stomp_connected: 18.98%
    - ws_message_received: 41.56%
    - ws_round_trip_ms p95: 9560ms 

  ### 4.2 ON(개선 경로: Redis/Kafka 활성)

  - 토글:
    - APP_CHAT_REALTIME_REDIS_ENABLED=true
    - APP_CHAT_PERSISTENCE_ASYNC_ENABLED=true
  - 결과 요약:


  ### 시나리오
  - 최대 1000 VU burst
  - warmup → burst → sustain → cool-down

  ### 관찰
  - HTTP 경로는 상대적으로 안정 (`p95` 허용 범위 내)
  - WS 구간 임계치 초과:
    - `ws_connect_success`, `stomp_connected`, `ws_message_received` 미달
    - `ws_round_trip_ms p95` 상승

  ### 해석
  - 병목은 DB 저장보다 **WS 연결/구독/수신 단계**에서 먼저 발생
  - Redis+Kafka 전환은 영속화 분리 측면에서 유효하나, 초고부하 구간 WS 안정화 추가 작업 필요


  ---

  ## 6. 남은 과제
  1. WS 전용 성능 테스트 분리(REST 영향 제거)
  2. STOMP inbound/outbound executor 튜닝
  3. WS 연결 유지 전략 최적화(클라이언트 재연결 정책 포함)
  4. consumer lag/큐 적체 모니터링 강화
  5. 운영 기준치(에러율/지연) 확정 및 알람 룰 설정

  ---

  ## 7. 결론
  실시간 전달(Redis)과 영속화(Kafka) 분리를 통해 채팅 처리 구조를 확장 가능한 형태로 전환했습니다.
  다만 1000 VU burst 수준에서는 WS 계층이 한계에 도달하므로, 다음 단계는 WS 처리 경로 튜닝과 운영 임계치 기반 최적화입니다.