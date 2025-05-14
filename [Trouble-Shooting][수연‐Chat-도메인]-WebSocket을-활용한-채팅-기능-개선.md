## [1] WebSocket 채팅 방식의 문제점
실시간성이 중요한 채팅 기능에 **WebSocket을 사용**했습니다.

WebSocket을 활용하여 간단하고 즉각적인 양방향 통신으로 채팅 기능을 구현하였지만,
이것 만으로는 서버 부담이 크고 메시지 유실 위험이 존재합니다.

따라서 **메시지 브로커(Message Broker) 도입을 검토**하게 되었습니다.

## [2] 도입 가능한 메시지 브로커 기술
메시지 브로커(Message Broker)에는 대표적으로 아래 세 가지 종류가 있습니다.

1. RabbitMQ
2. **Kafka**
3. **Redis Pub/Sub**

여기서 RabbitMQ는, 복잡한 큐잉 기능이 강점인 메시지 브로커인데,
현재 구현 중인 채팅과 같은 초고속 실시간 처리에는 Kafka나 Redis가 더 적합하다고 판단하여,
Kafka와 Redis Pub/Sub 방식 두 가지를 비교해보기로 했습니다.

## [3] 테스트 환경 설정
테스트 환경
```java
로컬 PC

OS : Windows 11 Home
CPU : Intel 11th Gen Core
RAM : 16 GB
```

테스트 설정

```java
Thread Properties

Tool : Jmeter
Number of Threads : 100 / 1000
Ramp-Up Period : 1
Loop Count : 10
```

## [4-1] Redis Pub/Sub 방식 코드 구현
[**A**] Redis Pub/Sub

구현 코드
- RedisConfig
    
    ```java
    @Bean
    public ChannelTopic topic() {
    		return new ChannelTopic("chat-message");
    }
    
    @Bean
    public RedisMessageListenerContainer redisMessageListenerContainer(RedisConnectionFactory connectionFactory,
    		RedisConsumer subscriber, ChannelTopic topic) {
    		RedisMessageListenerContainer container = new RedisMessageListenerContainer();
    		container.setConnectionFactory(connectionFactory);
    		container.addMessageListener(subscriber, topic);
    		return container;
    }
    ```
    
- RedisPublisher publish
    
    ```java
    public void publish(ChannelTopic topic, ChatMessage message) {
    		log.info("Redis Publisher로 메시지 넘어옴 : {}", topic.getTopic());
    		redisTemplate.convertAndSend(topic.getTopic(), message);
    }
    ```
    
- RedisConsumer onMessage
    
    ```java
    @Override
    public void onMessage(Message message, byte[] pattern) {
    		try {
    				ChatMessage chatMessage = (ChatMessage)redisTemplate.getValueSerializer().deserialize(message.getBody());
    				log.info("Redis Consumer로 메시지 넘어옴 : {}", chatMessage.getMessage());
    				webSocketHandler.broadcastMessage(UUID.fromString(chatMessage.getChatId()), chatMessage);
    		} catch (Exception e) {
    				log.error(e.getMessage());
    		}
    }
    ```

테스트 결과

| 항목               | Redis Pub/Sub (100 Threads) | Redis Pub/Sub (1000 Threads) |
|--------------------|------------------------------|-------------------------------|
| 평균 응답 시간 (ms) | 311ms                        | 1910ms                        |
| 최대 응답 시간 (ms) | 1089ms                       | 4425ms                        |
| 표준 편차           | 191.52ms                     | 1418.22ms                     |
| 처리량 (req/sec)    | 222.32                       | 317.13815                     |
| 에러율 (%)          | 0.0%                         | 32.23%                        |

Redis Pub/Sub 방식은 처리량이 많아질수록 에러율이 급격하게 상승함을 확인할 수 있었다.

## [4-2] Kafka 방식 코드 구현

[**B**] Kafka 단일 파티션

구현 코드

- KafkaProducer sendMessage
    
    ```java
    public void sendMessage(String topic, ChatMessage chatMessage) throws JsonProcessingException {
    		CompletableFuture<SendResult<String, ChatMessage>> future =
    			kafkaTemplate.send(topic, chatMessage);
    		
    		future.whenComplete((result, ex) -> {
    				if (ex != null) {
    						System.err.println("Kafka 전송 실패: " + ex.getMessage());
    				} else {
    						System.out.println("Kafka 전송 성공: " + result.getRecordMetadata().offset());
    				}
    		});
    }
    ```
    
- KafkaConsumer consumeMessage
    
    ```java
    @KafkaListener(topics = "chat-message", groupId = "${spring.kafka.consumer.group-id}")
    public void consumeMessage(ChatMessage message) throws IOException {
    		// 메시지 브로드캐스트
    		webSocketHandler.broadcastMessage(UUID.fromString(message.getChatId()), message);
    }
    ```
    

테스트 결과

| 항목               | Kafka 단일 파티션 (100 Threads) | Kafka 단일 파티션 (1000 Threads) |
|--------------------|----------------------------------|-----------------------------------|
| 평균 응답 시간 (ms) | 481ms                            | 3706ms                            |
| 최대 응답 시간 (ms) | 1678ms                           | 6329ms                            |
| 표준 편차           | 284.93ms                         | 887.71ms                          |
| 처리량 (req/sec)    | 176.02535                        | 251.18055                         |


[**C**] Kafka 다중 파티션

구현 코드

- KafkaChatConsumerConfig kafkaChatListenerContainerFactory
    
    ```java
    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, ChatMessageDto> kafkaChatListenerContainerFactory() {
    		ConcurrentKafkaListenerContainerFactory<String, ChatMessageDto> factory =
    			new ConcurrentKafkaListenerContainerFactory<>();
    		factory.setConsumerFactory(chatConsumerConfig());
    		factory.setConcurrency(concurrency);
    		factory.setCommonErrorHandler(new DefaultErrorHandler(new FixedBackOff(0L, 0L)));
    		factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);
    		return factory;
    }
    ```
    

테스트 결과

| 항목               | Kafka 다중 파티션 (100 Threads) | Kafka 다중 파티션 (1000 Threads) |
|--------------------|----------------------------------|-----------------------------------|
| 평균 응답 시간 (ms) | 450ms                            | 3370ms                            |
| 최대 응답 시간 (ms) | 1288ms                           | 6265ms                            |
| 표준 편차           | 209.68ms                         | 977ms                             |
| 처리량 (req/sec)    | 177.24                           | 261.19                            |


## [5] 비교하기

[1] 100 Threads

| 항목               | Kafka 단일 파티션 | Kafka 다중 파티션 | Redis Pub/Sub |
|--------------------|-------------------|-------------------|---------------|
| 평균 응답 시간 (ms) | 481ms             | 450ms             | 311ms         |
| 최대 응답 시간 (ms) | 1678ms            | 1288ms            | 1089ms        |
| 표준 편차           | 284.93ms          | 209.68ms          | 191.52ms      |
| 처리량 (req/sec)    | 176.02535         | 177.24            | 222.32        |

[2] 1000 Threads

| 항목               | Redis Pub/Sub | Kafka 단일 파티션 | Kafka 다중 파티션 |
|--------------------|---------------|-------------------|-------------------|
| 평균 응답 시간 (ms) | 1910ms        | 3706ms            | 3370ms            |
| 최대 응답 시간 (ms) | 4425ms        | 6329ms            | 6265ms            |
| 표준 편차           | 1418.22ms     | 887.71ms          | 977ms             |
| 처리량 (req/sec)    | 317.13815     | 251.18055         | 261.19            |


전체적인 결과를 확인해본 결과,
Redis Pub/Sub 방식의 처리 속도가 빠르지만
높은 에러율로 인해 처리량이 많아질수록 메시지 유실의 위험이 크다는 사실을 알 수 있었습니다.

따라서 Kafka를 채택하는 것이 안정적이라고 판단했습니다.

그리고 Kafka 안에서도 파티션을 단일 파티션으로 둘지, 다중 파티션을 설정할지 비교해보았습니다.

파티션 수에 따른 처리량을 비교해보면, 파티션 수의 증가로
TPS의 약간의 차이가 있는데, 이를 통해 어느 정도의 성능 향상을 기대할 수 있었습니다.

이는 파티션 수를 늘림으로써 어느 정도의 성능 향상을 기대할 수 있음을 보여줍니다.

또한, 추후 확장성을 고려해보았을 때, 파티션 수만큼 Consumer 인스턴스 병렬 실행으로 처리량을 높일 수 있다는 것을 감안해
Kafka 다중 파티션 처리가 제일 적합하다고 판단하였습니다.


## [6] 문제 해결
최종적으로 Kafka 다중 파티션을 채택해 채팅 기능을 마무리하기로 결정했습니다.

Redis Pub/Sub 방식이 Kafka보다 빠른 속도를 보여주었지만,
높은 에러율로 미루어보아 메시지 유실의 위험이 크다는 것을 알 수 있었습니다.

따라서 안정적인 메시지 처리를 위해 Kafka를 채택하게 되었고,
그 중에서도 추후 확장성을 고려하며 병렬 처리 등을 생각해보았을 때 다중 파티션으로 작업을 처리하는 것이 제일 적합하다고 판단하였습니다.

단순하게 속도가 빠른 방법을 채택할 수도 있지만,
안정성과 확장성 측면도 고려해서 효율적인 시스템을 구현할 방법을 채택하였습니다.