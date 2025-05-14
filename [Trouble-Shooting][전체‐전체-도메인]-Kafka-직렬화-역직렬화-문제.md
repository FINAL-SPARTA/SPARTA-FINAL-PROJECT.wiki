## [1] 문제 발생 배경

MSA 아키텍처 하에서 Kafka를 통한 서비스 간 비동기 이벤트 통신을 구현하던 중, 
다양한 직렬화/역직렬화 관련 문제가 발생했습니다.

### 주요 문제 현상

- **Consumer 수신 실패**
    - 이벤트 수신 시 Payload를 역직렬화하지 못해 `DeserializationException` 발생
- **Payload 타입 불일치**
    - 수신 시 지정한 DTO 타입과 실제 Kafka 메시지의 구조가 불일치하여 오류 발생

Kafka 통신의 핵심은 "**발행 시 직렬화**"와 "**수신 시 역직렬화**"가 
**정확히 일치**해야 한다는 점을 확인했습니다.

## [2] 원인 분석

1. **KafkaProducer와 KafkaConsumer의 직렬화/역직렬화 설정 불일치**
    - 발행(Producer) 시 JSON 직렬화 사용하였으나,
    - 수신(Consumer) 시 올바른 JSON 역직렬화 설정 누락 또는 타입 매칭에 실패했습니다.
2. **KafkaListener의 수신 메서드 파라미터 타입 미지정 또는 불일치**
    - DTO를 직접 매핑하지 않고, 
    Object 형태로 수신해 LinkedHashMap 변환 문제가 발생했습니다.
3. **Kafka Config 설정 미흡**
    - `KafkaConsumerConfig`, `KafkaProducerConfig` 설정에서
    `JsonDeserializer`와 `JsonSerializer`를 명시적으로 지정하지 않았다는 부분을 확인했습니다.

## [3] 해결 방법

### 1. Kafka Config 정비

- Producer 설정

```java
props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
```

- Consumer 설정

```java
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
props.put(JsonDeserializer.TRUSTED_PACKAGES, "*");
props.put(JsonDeserializer.VALUE_DEFAULT_TYPE, "com.example.dto.MyPayloadClass");
```

발행과 수신 모두 명시적으로 `JsonSerializer`와 `JsonDeserializer`를 설정하고, DTO 타입을 지정했습니다.

### 2. KafkaListener 메서드 파라미터 명확화

```java
// order 생성 예시
@KafkaListener(topics = "order-created-topic", groupId = "order-service-group")
public void consume(OrderCreatedPayload payload) {
    // Payload를 직접 매핑하여 LinkedHashMap 문제 방지
}
```

 Consumer에서 DTO를 직접 명시하여 타입 불일치 문제를 해결했습니다.

### 3. AbstractKafkaConsumer 도입

- KafkaListener 공통 로직을 `AbstractKafkaConsumer<T>`로 통합하여, 역직렬화 타입 일관성을 유지했습니다.
- 모든 Consumer가 이 추상 클래스를 상속받아 구현하도록 표준화했습니다.

이벤트 수신, 역직렬화, 로깅까지 일관된 방식으로 통일했습니다.

## [4] 개선 결과

- LinkedHashMap 역직렬화 문제 완전 해결할 수 있었고,
- Kafka 이벤트 발행/수신 신뢰성 향상하였으며
- Kafka 설정 일관성 확보로 서비스 간 통신 안정성을 극대화하였습니다

## [5] 추후 고도화 방향

- **Kafka 메시지 스키마 버전 관리 체계 도입**
    - Schema Registry를 활용해 이벤트 Payload 스키마를 버전별로 관리할 예정입니다.
- **에러 복구 체계 강화**
    - Deserialization 실패 시 Dead Letter Topic(DLT)으로 메시지 전송하여 문제 분석 및 재처리 체계 구축할 예정입니다
- **Kafka Avro/Protobuf 도입 검토**
    - JSON 기반 직렬화 대신 Avro 또는 Protobuf 등 더 정형화된 스키마 직렬화 방식을 도입해 데이터 무결성 강화할 예정입니다