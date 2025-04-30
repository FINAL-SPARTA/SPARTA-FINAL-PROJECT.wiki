## [1] 문제 발생 배경

알림 서비스에서는 특정 날짜의 여러 경기에 대한 알림 정보를 한꺼번에 저장해야 했습니다.

이를 위해 `GameAlarmSchedule` 엔티티 리스트를 저장하는 `saveAll()` 기능이 필요했습니다.

하지만 Spring Data JPA와의 제약으로 인해 예상치 못한 구조적 문제가 발생하였습니다.

- `GameAlarmScheduleRepository`는 도메인 레이어에 위치한 인터페이스였고, 여기에 `saveAll(Iterable<GameAlarmSchedule>)`을 선언하려고 함
- 하지만 Spring Data JPA의 `CrudRepository`에는 이미 `<S> saveAll(Iterable<S>)` 제네릭 메서드가 존재
- 자바의 타입 소거(Type Erasure)로 인해 메서드 시그니처 충돌 발생
- 결과적으로 컴파일 오류 발생 → 도메인 인터페이스에 `saveAll()` 선언 불가능
- 이를 우회하려면 `JpaGameAlarmScheduleRepository`를 서비스 계층에서 직접 주입받아 사용하는 방식 고려
- 그러나 이 방식은 도메인 서비스가 인프라 구현체에 직접 의존하게 되어 DIP(Dependency Inversion Principle) 을 위반
- 도메인 주도 설계(DDD) 원칙을 유지하면서도 `saveAll()` 기능을 사용할 수 있는 구조적 해결 방안이 필요함

## [2] 해결 방식

### DDD 설계 원칙 기반 해결 전략

- 도메인 서비스가 JPA 같은 기술 구현체에 직접 의존하지 않도록 구조적으로 분리해야 했음
- `GameAlarmScheduleRepository`는 도메인 레이어의 Port 인터페이스로만 정의함
- 인프라 레이어에 `GameAlarmScheduleRepositoryImpl` 클래스를 따로 만들고, 해당 인터페이스를 구현하도록 구성
- 구현체 내부에서는 `JpaGameAlarmScheduleRepository`를 주입받아 `saveAll()` 호출을 위임
- 서비스 계층은 `GameAlarmScheduleRepository` 인터페이스에만 의존하도록 주입받아 사용
- 이 구조를 통해 DIP를 지키면서도 Spring Data JPA의 기능(`saveAll`)을 재사용할 수 있게 됨

## [3] 구현 과정

- `GameAlarmScheduleRepository` 인터페이스를 도메인 레이어에 정의하고 `saveAll(List<>)` 메서드 선언
- 인프라 레이어에 `GameAlarmScheduleRepositoryImpl` 클래스를 만들고, 해당 인터페이스를 구현
- `GameAlarmScheduleRepositoryImpl` 내부에서 `JpaGameAlarmScheduleRepository`를 주입받아 `saveAll()` 호출을 위임
- `AlarmService`는 `GameAlarmScheduleRepository`만 주입받고 사용 → 구현체와의 결합 없음
- 이로써 도메인 서비스는 기술 세부 사항을 모르고도 다수의 알림 스케줄을 저장 가능

```
[AlarmService]
   ↓
[GameAlarmScheduleRepository] ← 도메인 Port
   ↓
[GameAlarmScheduleRepositoryImpl] ← Adapter
   ↓
[JpaGameAlarmScheduleRepository] ← Spring Data JPA

```

```java
// 도메인 인터페이스
public interface GameAlarmScheduleRepository {
    void saveAll(List<GameAlarmSchedule> schedules);
}

// 인프라 구현체
@Repository
@RequiredArgsConstructor
public class GameAlarmScheduleRepositoryImpl implements GameAlarmScheduleRepository {
    private final JpaGameAlarmScheduleRepository jpaRepository;

    @Override
    public void saveAll(List<GameAlarmSchedule> schedules) {
        jpaRepository.saveAll(schedules);
    }
}

// 서비스 계층
@RequiredArgsConstructor
@Service
public class AlarmService {
    private final GameAlarmScheduleRepository scheduleRepository;

    public void publishGamesAlarmStartingTomorrow() {
        List<GameAlarmSchedule> schedules = ...
        scheduleRepository.saveAll(schedules);
    }
}

```

## [4] 개선 효과

- 도메인 서비스는 기술 구현체(JPA)에 전혀 의존하지 않게 됨 → DIP 원칙 완벽히 준수
- Spring Data JPA의 `saveAll()` 기능을 안전하게 감싸서 재사용 가능
- 도메인과 인프라 계층이 명확하게 분리되어 구조적 안정성 향상
- 테스트 시 구현체 없이 인터페이스 mocking만으로 유닛 테스트 가능 → 테스트 용이성 확보
- 추후 저장 방식(JPA → MongoDB 등) 변경 시에도 서비스 로직은 영향 없이 유지 가능
- 실제 서비스 로직과 기술 세부사항이 분리되어 유지보수성과 확장성이 크게 향상됨
