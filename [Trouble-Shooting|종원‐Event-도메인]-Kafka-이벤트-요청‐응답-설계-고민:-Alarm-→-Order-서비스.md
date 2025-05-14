## [1] 문제 상황 인지

하루 전 경기 알림을 보내기 위해, 알림 서비스에서는 특정 GameId에 해당하는 예매자(userId) 목록이 필요했습니다.

처음에는 알림 서비스에서 Order 서비스의 API를 직접 호출(FEIGN)하여 데이터를 가져오는 구조를 고려했지만, 다음과 같은 문제점이 있었습니다:

- MSA 환경에서 서비스 간 동기 통신은 네트워크 지연과 장애 전파 위험이 큼
- OrderService가 일시적으로 응답하지 않으면 알림 로직 전체가 중단됨
- 알림 서비스가 Order 서비스에 직접 의존하게 되어 **높은 결합도** 발생
- 추후 알림 요청이 다양한 서비스(예: 이벤트 알림, 쿠폰 발송 등)로 확장될 경우, API 기반 구조는 유지보수 및 확장에 한계

이러한 상황을 인지하고, 비동기 메시지 기반 요청-응답 방식으로 구조 전환이 필요하다는 판단을 내렸습니다.


## [2] 해결 전략

- 동기 HTTP 통신(FeignClient) 대신 Kafka 기반 이벤트 메시징 구조 도입
- 기존 요청/응답 흐름을 **Choreography 패턴**에 맞게 재설계
- AlarmService는 `GameId`를 포함한 Kafka 메시지를 발행
- OrderService는 해당 메시지를 구독하여, 해당 GameId에 대한 예매자 userId 리스트 조회
- 조회 결과를 다시 Kafka로 응답 이벤트로 발행
- AlarmService는 해당 응답 이벤트를 구독하여 userId 리스트를 수신

## [3] 구현 과정

- Alarm → Order 요청 이벤트 구조
    - 토픽: `alarm.game-started`
    - 페이로드: `{ "gameId": UUID }`
    - 발행 시점: 하루 전 알림 발송 스케줄링 시
- OrderService에서 Consumer 구성
    - 해당 GameId에 대한 예매자(userId) 목록 조회
    - 응답 토픽에 `OrderSendAlarmUserIdsPayload` 발행
- Order → Alarm 응답 이벤트 구조
    - 토픽: `order.send-alarm-userIds`
    - 페이로드: `{ "gameId": UUID, "userIds": [Long, Long, ...] }`
- AlarmService에서 Kafka Consumer 구성
    - 응답 메시지 수신 시, userIds 대상으로 알림 발송 로직 실행

## [4] 개선 효과

- **서비스 간 결합도 완화**
    - FeignClient 삭제, 직접적인 HTTP 의존 제거
    - Kafka 기반의 느슨한 연결(loose coupling) 구조 확립
- **확장성과 유연성 확보**
    - 알림 대상 조회 로직을 다양한 서비스(Order, Event, Coupon 등)로 확장 가능
    - 토픽 기반으로 흐름을 분기하기 쉬움
- **장애 전파 최소화 및 비동기 처리**
    - OrderService 일시적 지연 시에도 알림 서비스 로직이 중단되지 않음
    - Kafka의 재시도, DLQ 등 메시지 보장 메커니즘 활용 가능
- **MSA 환경에서 적합한 요청-응답 패턴 구현**
    - 단방향 이벤트 흐름에서의 일방적 발행만이 아니라, 명확한 요청-응답 흐름도 구현 가능함을 확인
