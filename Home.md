# FIX/TeePick GitHub Wiki

FIX/TeePick은 경기 조회, 좌석 예약, 주문, 결제, 알림을 연결한 MSA 기반 야구 티켓팅 플랫폼입니다.  
이 Wiki는 팀 전체 설계 기록과 함께 **minsujeong**이 담당한 **Order·Payment 도메인, Kafka Saga, Toss Payments 연동** 작업을 빠르게 확인할 수 있도록 정리합니다.

---

## ✅ 성과 요약

| 영역 | 개선·해결한 문제 | 효과 |
|---|---|---|
| 주문 생성 | `ticket-reserved` 이벤트에 티켓 가격 정보를 포함하고 주문 서비스에서 `totalPrice` 계산 | 금액 계산 책임을 주문 생성 흐름으로 모아 가격 누락으로 인한 주문 생성 실패 위험 감소 |
| 주문 상태 전이 | 결제 완료·실패·취소 이벤트를 주문 상태 변경과 보상 이벤트로 연결 | `CREATED → COMPLETED/CANCELLED` 흐름이 코드와 이벤트 타입에 드러나도록 정리 |
| 결제 흐름 | Toss 미사용 Mock 결제 흐름과 Toss 실결제 승인 흐름 분리 | 부하 테스트용 내부 Saga 흐름과 실제 프론트 결제 흐름을 동시에 유지 |
| 서비스 결합도 | 주문·결제 간 직접 동기 호출 대신 Kafka 이벤트 계약 사용 | 결제 지연·실패가 주문 요청에 직접 전파되는 문제 완화 |

문서는 `문제 → 원인 → 해결 방향 → 구현 근거 → 개선 효과` 흐름으로 구성. 주문과 결제를 이벤트 계약으로 분리해 예외·취소 상황에서도 주문 상태와 보상 흐름이 이어지도록 만든 점을 중심으로 확인 가능.

## 📌 추천 읽는 순서

| 순서 | 문서 | 확인할 강점 |
|---|---|---|
| 1 | [민수 담당 작업 모음](민수-담당-작업) | 담당 범위, 핵심 문제, 구현 근거, 성과 요약 |
| 2 | [[Trouble Shooting] 주문 상태 전이 및 금액 계산 구조 문제]([Trouble-Shooting][민수‐Order-도메인]-주문-상태-전이-및-금액-계산-구조-문제) | 티켓 예약 이벤트, `totalPrice` 계산, 주문 완료·취소 흐름 |
| 3 | [[Trouble Shooting] Payment TossPay 연결]([Trouble-Shooting][민수‐Payment-도메인]-Payment-TossPay-연결) | Toss 미사용 Mock 결제 흐름과 Toss 실결제 흐름 분리 |
| 4 | [[Trouble Shooting] Saga Choreography Pattern 구현]([Trouble-Shooting][전체‐전체-도메인]-Saga-Choreography-Pattern-구현) | 주문·결제·티켓 서비스 간 공통 Saga 흐름 |
| 5 | [[Trouble Shooting] Kafka 직렬화 역직렬화 문제]([Trouble-Shooting][전체‐전체-도메인]-Kafka-직렬화-역직렬화-문제) | Kafka 메시지 처리 공통 이슈 |

## 페이지 구성

| 페이지 | 설명 |
|---|---|
| [민수 담당 작업 모음](민수-담당-작업) | Order·Payment 도메인, Kafka 기반 주문·결제 흐름, Toss Payments 연동 담당 문서 모음 |
| [[Trouble Shooting] 주문 상태 전이 및 금액 계산 구조 문제]([Trouble-Shooting][민수‐Order-도메인]-주문-상태-전이-및-금액-계산-구조-문제) | `ticket-reserved` payload 보강, 주문 금액 계산 책임 정리, 결제 결과에 따른 상태 전이 |
| [[Trouble Shooting] Payment TossPay 연결]([Trouble-Shooting][민수‐Payment-도메인]-Payment-TossPay-연결) | Toss 미사용 Mock 결제 흐름과 Toss 실결제 흐름 분리, 결제 완료/실패 이벤트 발행 |

## 프로젝트 공통 문서

- [[Trouble Shooting] Saga Choreography Pattern 구현]([Trouble-Shooting][전체‐전체-도메인]-Saga-Choreography-Pattern-구현)
- [[Trouble Shooting] Kafka 직렬화 역직렬화 문제]([Trouble-Shooting][전체‐전체-도메인]-Kafka-직렬화-역직렬화-문제)
- [Teepick WIKI](Teepick-WIKI)
- [FIX's Teepick WIKI](FIX's-Teepick-WIKI)

## 📝 각 페이지 작성 항목

담당 작업 문서는 아래 항목을 기준으로 읽히도록 정리합니다.

- **문제** — 주문·결제 흐름에서 상태, 금액 계산, 외부 결제 연동이 흔들리는 지점
- **원인** — 서비스 분리, 이벤트 비동기 처리, Toss 승인 흐름과 내부 Saga 흐름의 차이
- **해결 방향** — Kafka 이벤트 계약, 주문 상태 전이, Toss 미사용 Mock/실결제 흐름 분리
- **구현 근거** — 실제 Producer/Consumer, Service, Controller 파일
- **개선 효과** — 장애 전파 완화, 금액 계산 책임 명확화, 테스트 흐름과 실결제 흐름 동시 확보
