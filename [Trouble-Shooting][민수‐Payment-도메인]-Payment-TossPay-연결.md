## [1] Payments TossPayment API 도입 후 문제점

기존 Toss Patments API를 직접 도입하여 실 사용자가 결제하는 흐름으로 프론트에서 결제 요청 → 성공 → 승인 완료 흐름을 구축했으나,

 Kafka 기반 SAGA 패턴으로 처리되는 **주문 생성 → 결제 → 주문 완료** 비즈니스 로직과 Toss 프론트 연동 흐름이 단절되는 문제가 발생.

Toss 결제 승인(confirm)dms Toss 서버를 거쳐야 하지만, Kafka 이벤트 흐름은 백엔드 내부 프로세스로 빠르게 이어져야 성능 및 부하 테스트를 할 수 있었다.

프론트 요청과 백엔드 처리 흐름을 하나로 통합할 경우, Saga Rollback/보상 로직과 실시간 외부 통신(Toss API 호출) 충돌 등 문제

## [2] 기술 정리

결제 흐름 분리 설계 - 백엔드용 모킹(Mock) 흐름과 프론트 Toss 흐름을 완전 독립

Kafka 기반 이벤트 드리븐 아키텍처 - 주문 생성, 결제 완료, 주문 완료까지 SAGA 패턴 유지

Toss Payments API 직접 연동 - 프론트 결제 완료 후 백엔드로 승인 요청 처리

## [3] 동작 흐름

- **백엔드 결제 흐름 (Mock 기반)**
    - PaymentEventProcessor에서 Mock 결제 처리 (성공/실패)
    - Kafka로 PaymentCompleted, PaymentCompletionFailed 발행
    - 주문 완료(ORDER_COMPLETED/보상 처리 유지
    - Kafka 기반 SAGA 패턴 중심
- **프론트 결제 흐름 (Toss 연동)**
    - 프론트 Checkout 결제 완료 → Success Redirect
    - 백엔드 PaymentConfirmController 호출
    - Toss API로 최종 승인 요청 후, 승인 성공 시 Kafka PaymentCompleted 발행
- 결과적으로 **Kafka 기반 비즈니스 로직의 일관성 유지**
- **프론트 Toss API 연동 흐름도 정상 연동 - 실결제 흐름 (외부 API 통신)**


## [4] 요약

백엔드 전용(Mock 기반)

- 프론트 없이 백엔드에서 자체로 모킹(mock) 결제 성공/실패 처리하는 흐름
- Kafka 기반 SAGA 패턴 흐름 유지 (order-created → payment-mock → success/fail → order 완료/보상)

프론트 연동용(Toss API 기반)

- 실제 프론트 UI(Checkout, Success, Fail)에서 Toss 결제 API를 호출하고, 결제 완료 시 백엔드로 Confirm 요청을 보내는 흐름
- 프론트 + Toss API → 백엔드 PaymentConfirmController 통해 검증 및 Kafka 이벤트 발행
