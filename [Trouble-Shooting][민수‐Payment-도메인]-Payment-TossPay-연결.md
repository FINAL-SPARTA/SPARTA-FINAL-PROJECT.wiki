# Payment TossPay 연결

## [1] 문제 발생 배경

Toss Payments API 도입 이후 프론트에서 결제 요청 → 성공 redirect → 백엔드 승인 요청으로 이어지는 실결제 흐름 필요. 동시에 백엔드에서는 Kafka 기반 Saga 흐름으로 **주문 생성 → 결제 처리 → 주문 완료/취소**가 빠르게 이어져야 하는 상황.

두 흐름을 하나로 섞으면 다음 문제가 생겼습니다.

- 부하 테스트용 내부 결제 흐름이 외부 Toss API 응답 시간에 묶임
- Toss 승인 실패와 Kafka 보상 흐름의 책임 경계가 불명확해짐
- 프론트 실결제 흐름과 백엔드 Mock 결제 흐름을 같은 코드 경로로 처리하면 테스트·검증 기준이 흔들림

## [2] 해결 방향

결제 흐름은 두 갈래로 분리.

1. **백엔드 Mock 결제 흐름 (Toss 미사용)**
    - `ORDER_CREATED` 이벤트 수신
    - 백엔드 내부에서 Mock 결제 성공/실패 처리
    - `PAYMENT_COMPLETED` 또는 `PAYMENT_COMPLETION_FAILED` 이벤트 발행
    - 부하 테스트와 Saga 보상 흐름 검증에 사용

2. **프론트 Toss 실결제 흐름**
    - 프론트 Checkout 결제 완료
    - 백엔드 `PaymentConfirmController`로 승인 요청
    - Toss confirm API 호출 후 승인 결과 저장
    - 승인 성공 시 `PAYMENT_COMPLETED` 이벤트 발행

## [3] 동작 흐름

- **백엔드 결제 흐름 (Toss 미사용 Mock 기반)**
    - `PaymentConsumer`가 `ORDER_CREATED` 수신
    - `PaymentEventService`에서 Mock 결제 데이터 생성
    - Kafka로 `PAYMENT_COMPLETED` 또는 `PAYMENT_COMPLETION_FAILED` 발행
    - Kafka 기반 SAGA 패턴 중심
- **프론트 결제 흐름 (Toss 연동)**
    - 프론트 Checkout 결제 완료 → Success Redirect
    - 백엔드 `PaymentConfirmController` 호출
    - Toss API로 최종 승인 요청
    - 승인 성공 시 결제 내역 저장 후 `PAYMENT_COMPLETED` 발행
    - 승인 실패 시 `PAYMENT_COMPLETION_FAILED` 발행 및 실패 내역 저장

## [4] 구현 근거

| 파일 | 확인 포인트 |
|---|---|
| [`PaymentConsumer.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/payments-service/src/main/java/com/fix/payments_service/infrastructure/kafka/PaymentConsumer.java) | `ORDER_CREATED`, `ORDER_CANCELED`, `ORDER_COMPLETED`, `ORDER_COMPLETION_FAILED` 이벤트 소비 |
| [`PaymentEventService.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/payments-service/src/main/java/com/fix/payments_service/application/PaymentEventService.java) | Mock 결제 성공/실패 처리와 결제 결과 이벤트 발행 |
| [`PaymentProducer.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/payments-service/src/main/java/com/fix/payments_service/infrastructure/kafka/PaymentProducer.java) | `PAYMENT_COMPLETED`, `PAYMENT_COMPLETION_FAILED`, `PAYMENT_CANCELLED` 발행 |
| [`PaymentConfirmController.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/payments-service/src/main/java/com/fix/payments_service/presantation/PaymentConfirmController.java) | Toss 승인 요청, 결제 내역 저장, 결제 완료/실패 이벤트 발행 |

## [5] 개선 결과

- Toss 미사용 Mock 결제 흐름과 Toss 실결제 흐름을 분리해 테스트 목적과 실사용 목적을 명확히 구분
- Kafka 기반 주문·결제 Saga 흐름 유지
- Toss 승인 성공 후에도 동일하게 `PAYMENT_COMPLETED` 이벤트를 발행해 주문 완료 흐름으로 연결
- 승인 실패와 Mock 실패 모두 `PAYMENT_COMPLETION_FAILED` 이벤트로 이어져 주문 취소·보상 흐름과 연결

## [6] 개선 효과

외부 Toss API를 거치는 실결제 흐름과 백엔드 내부 Saga 검증 흐름을 분리해, 부하 테스트와 프론트 결제 연동을 동시에 유지. 결제 결과는 두 흐름 모두 Kafka 이벤트로 발행되므로, 주문 서비스는 결제 성공·실패·취소를 동일한 이벤트 계약으로 처리 가능.
