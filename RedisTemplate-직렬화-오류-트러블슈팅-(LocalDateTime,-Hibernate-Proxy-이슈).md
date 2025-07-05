# RedisTemplate 직렬화 오류 트러블슈팅 (LocalDateTime, Hibernate Proxy 이슈)

## 문제 상황

### 발생한 문제
`RedisTemplate<String, List<Notify>>`를 통해 알림 데이터를 Redis에 저장하는 과정에서 **직렬화 에러**가 연달아 발생

### 증상
**에러 1. LocalDateTime 직렬화 실패**
![](https://velog.velcdn.com/images/hosung77/post/d040337f-117a-460e-bb0a-1c7fcace3c4d/image.png)
- Notify 객체 내부에 LocalDateTime 필드가 존재
- Jackson 기본 설정으로는 Java 8 날짜/시간 타입 처리 불가

**에러 2. Hibernate Lazy 프록시 직렬화 실패**
![](https://velog.velcdn.com/images/hosung77/post/88eeef9e-e245-4ab4-a9a7-df2c10337c1c/image.png)
- Notify → User 엔티티를 `@ManyToOne(fetch = LAZY)`로 참조
- LAZY 로딩으로 인해 Hibernate 프록시 객체(ByteBuddyInterceptor)가 포함
- Jackson이 이 프록시 객체를 직렬화할 수 없어 오류 발생

### 사용한 기술
Redis에 객체를 JSON 형태로 저장하기 위해 `GenericJackson2JsonRedisSerializer`를 사용했지만, Jackson 기본 설정으로는 위 타입들을 처리할 수 없어 연쇄적으로 오류가 발생

## 원인 분석

Jackson은 기본 설정만으로는 모든 객체를 직렬화하지 못함. 특히 날짜/시간 타입이나 Hibernate 프록시 객체처럼 특수한 구조를 가진 데이터는 별도의 모듈 없이 처리할 수 없음.

### 1. Java 8 날짜/시간 타입 (LocalDateTime 등)
- `LocalDateTime`, `LocalDate`, `LocalTime` 같은 Java 8의 날짜/시간 타입은 Jackson이 기본적으로 직렬화할 수 없음
- Jackson에 `JavaTimeModule`을 등록해야 날짜/시간 객체를 문자열 형식으로 직렬화 가능
- `SerializationFeature.WRITE_DATES_AS_TIMESTAMPS` 옵션을 끄면 timestamp 대신 ISO-8601 문자열로 출력

### 2. Hibernate Lazy 프록시 객체
- `@ManyToOne(fetch = FetchType.LAZY)` 설정된 연관관계는 프록시 객체로 로딩됨
- Hibernate가 ByteBuddy로 생성한 프록시 객체를 Jackson이 직렬화하지 못함
- 프록시 객체는 실제 클래스와 다른 동적 클래스이므로 Jackson이 구조를 알 수 없어 예외 발생
- `StackOverflowError`, `UnrecognizedPropertyException` 등의 직렬화 관련 에러 발생

## 해결 과정

### 1단계: 의존성 추가
```gradle
implementation 'com.fasterxml.jackson.datatype:jackson-datatype-jsr310'
// Java 8 날짜/시간 API (LocalDateTime, LocalDate, LocalTime 등)를 Jackson이 인식할 수 있게 해주는 모듈

implementation 'com.fasterxml.jackson.datatype:jackson-datatype-hibernate6:2.18.3'
// Hibernate의 지연 로딩 프록시 객체를 직렬화할 수 있게 해주는 모듈
```

### 2단계: 커스텀 ObjectMapper 생성 및 설정
```java
@Bean
public ObjectMapper redisObjectMapper() {
    ObjectMapper objectMapper = new ObjectMapper();
    objectMapper.registerModule(new JavaTimeModule()); // LocalDateTime 지원
    objectMapper.registerModule(new Hibernate6Module()); // Hibernate 프록시 지원
    objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS); // 날짜 포맷을 문자열로
    return objectMapper;
}
```

### 3단계: RedisTemplate에 적용
**적용 전:**
![](https://velog.velcdn.com/images/hosung77/post/4124fcaf-988a-4296-9b01-36ff9fc6c54d/image.png)

**적용 후:**
![](https://velog.velcdn.com/images/hosung77/post/d0d77786-4da3-440c-8339-1ee2c19d2636/image.png)

## 해결 결과

- **LocalDateTime 직렬화 성공**: JavaTimeModule 등록으로 날짜/시간 타입 정상 처리
- **Hibernate 프록시 직렬화 성공**: Hibernate6Module 등록으로 LAZY 로딩 객체 정상 처리
- **Redis 저장 성공**: JSON 형태로 복잡한 객체 구조 정상 저장

## 트러블슈팅 과정에서 겪은 어려움

### 발생한 이슈들
1. **연쇄적인 에러 발생**
   - LocalDateTime 문제 해결 후 Hibernate 프록시 문제가 드러남
   - 한 번에 모든 직렬화 이슈를 파악하기 어려웠음

2. **Hibernate 버전 확인**
   - Hibernate 5와 6에서 사용해야 하는 Jackson 모듈이 다름
   - 프로젝트의 Hibernate 버전을 정확히 파악하여 적절한 모듈 선택 필요

3. **ObjectMapper 설정 적용**
   - 커스텀 ObjectMapper를 RedisTemplate에 적용하는 방법 확인
   - Bean 등록 순서와 의존성 주입 고려 필요

## 핵심 학습 포인트

### 문제 해결을 통해 배운 점들

1. **Jackson 직렬화의 한계와 확장**
   
   Jackson은 기본 설정만으로는 모든 Java 타입을 처리할 수 없다. Java 8 날짜/시간 타입이나 Hibernate 프록시 같은 특수한 객체는 별도 모듈이 필요하다.

2. **ORM과 직렬화의 충돌 지점**
   
   LAZY 로딩은 성능상 이점이 있지만, 직렬화 과정에서는 프록시 객체로 인한 문제가 발생할 수 있다. 이런 충돌 지점을 미리 고려해야 한다.

3. **연쇄적인 에러 처리**
   
   하나의 직렬화 문제를 해결하면 숨어있던 다른 문제가 드러날 수 있다. 전체적인 객체 구조를 파악하고 모든 잠재적 이슈를 고려해야 한다.

4. **버전 호환성의 중요성**
   
   Hibernate 버전에 따라 사용해야 하는 Jackson 모듈이 다르므로, 의존성 추가 시 프로젝트 환경을 정확히 파악해야 한다.