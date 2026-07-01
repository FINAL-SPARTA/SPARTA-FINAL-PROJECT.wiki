# 주문 상태 전이 및 금액 계산 구조 문제

## [1] 문제 발생 배경

`order-service`는 주문 생성, 결제, 티켓 예약 기능을 Kafka 이벤트 기반으로 처리하는 MSA 환경의 핵심 서비스입니다. 이 과정에서 아래 두 가지 문제 발생.

1. **주문 상태 전이 불일치 문제**
    - 주문 생성 후 결제 완료·실패·취소 이벤트가 비동기로 도착하므로, 어떤 이벤트가 어떤 주문 상태를 책임지는지 명확해야 함
2. **금액 계산 책임 모호 문제**
    - 주문 총금액(totalPrice) 계산을 위해 ticket의 가격 정보가 필요하지만, ticket-service가 발행하는 이벤트에 가격 정보가 누락될 경우 계산이 불가능해짐

## [2] 원인

- 티켓 예약 성공 이벤트에 주문 생성에 필요한 티켓 가격 정보가 충분히 담기지 않으면, 주문 서비스가 `totalPrice`를 계산할 수 없음
- 주문 생성, 결제 승인, 결제 실패, 결제 취소가 서로 다른 서비스에서 이벤트로 이어지기 때문에 상태 전이 책임이 분산됨
- 결제 결과를 동기 호출로만 연결하면 결제 서비스의 지연·실패가 주문 요청에 직접 전파될 수 있음

## [3] 해결 방식

### 1. Kafka Payload 보강

- `ticket-reserved` 이벤트에 `ticketId`, `price` 정보를 포함하여 발행하도록 ticket-service 수정
- order-service는 해당 정보를 기반으로 각 ticket의 가격을 합산하여 `totalPrice` 계산

### 2. 주문 생성 책임 정리

- `OrderFeignService.createOrderFromTicket()`에서 티켓 목록을 받아 주문 생성
- 코드 기준 주문 상태는 `CREATED`, `COMPLETED`, `CANCELLED` 중심으로 관리
- 주문 생성 시 `ORDER_CREATED`, 주문 완료 시 `ORDER_COMPLETED`, 주문 취소 시 `ORDER_CANCELED` 이벤트 발행

### 3. 결제 결과와 보상 흐름 연결

- `PAYMENT_COMPLETED` 수신 시 주문 완료 처리
- `PAYMENT_COMPLETION_FAILED`, `PAYMENT_CANCELLED` 수신 시 주문 취소 처리
- 주문 취소 이벤트를 발행해 티켓·알림 등 후속 서비스가 보상 흐름을 이어갈 수 있도록 구성

## [4] 구현 근거

| 파일 | 확인 포인트 |
|---|---|
| [`OrderConsumer.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/order-service/src/main/java/com/fix/order_service/infrastructure/kafka/OrderConsumer.java) | `ticket-reserved` 이벤트 수신 후 주문 생성 요청 |
| [`OrderFeignService.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/order-service/src/main/java/com/fix/order_service/application/OrderFeignService.java) | 티켓 가격 합산, 주문 저장, `ORDER_CREATED` 발행 |
| [`OrderPaymentConsumer.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/order-service/src/main/java/com/fix/order_service/infrastructure/kafka/OrderPaymentConsumer.java) | 결제 완료·실패·취소 이벤트 소비 |
| [`OrderService.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/order-service/src/main/java/com/fix/order_service/application/OrderService.java) | 결제 실패·취소 시 주문 취소 처리 |
| [`OrderStatus.java`](https://github.com/FINAL-SPARTA/SPARTA-FINAL-PROJECT/blob/develop/order-service/src/main/java/com/fix/order_service/domain/OrderStatus.java) | `CREATED`, `COMPLETED`, `CANCELLED` 상태 정의 |

## [5] 개선 결과

- 주문 처리 흐름이 명확하게 정의되고 상태 기반으로 안정성 확보
- `ticket-reserved` 이벤트 구조가 개선되어, 가격 정보 누락 없이 `order-service`에서의 합산 처리 가능
- 결제 완료·실패·취소 이벤트가 주문 완료 또는 주문 취소 흐름으로 이어지도록 정리
- 주문과 결제를 직접 동기 호출로 묶지 않아 결제 지연·실패가 주문 요청에 직접 전파되는 문제 완화

## [6] 추후 고도화 예정

- 상태 기반 행동 매핑 표준화
    - 각 상태별 허용 이벤트/로직을 명확히 정의한 매핑 테이블 구축
- 이벤트 중복 처리와 멱등성 기준 문서화
    - 동일 이벤트 재수신 시 주문 상태가 잘못 덮어써지지 않도록 정책 추가 정리

## [7] 개선 효과

티켓 예약 이벤트의 가격 정보를 주문 생성 흐름에 포함해 `totalPrice` 계산 책임 명확화. 또한 결제 완료·실패·취소 이벤트를 주문 완료 또는 취소 흐름으로 연결해, 주문과 결제를 분리한 MSA 환경에서도 사용자가 확인하는 주문 상태가 결제 결과를 따라가도록 정리.
