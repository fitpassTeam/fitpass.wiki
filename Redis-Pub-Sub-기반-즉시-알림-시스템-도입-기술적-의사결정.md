## 개요

- Fitpass 웹서비스 실시간 알림 시스템 구현을 위해 Redis Pub/Sub 패턴 도입  
- 현재 구현된 시스템과 Kafka, RabbitMQ 등 대안과 비교하여 Redis Pub/Sub 선택의 타당성 분석

---

## 알림 시스템 요구사항

### 핵심 요구사항

- 사용자(User)와 트레이너(Trainer)를 구분한 별도 알림 채널 필요  
- SSE(Server-Sent Events)를 활용한 즉시 알림 전송  
- 오프라인 사용자에 대한 알림 저장 및 후속 전송 지원  
- 다중 서버 환경에서 일관된 알림 전달 보장  
- 다양한 Notification Type 관리 및 확장성

### 알림 타입 예시

```java
public enum NotificationType {
    YATA, REVIEW, CHAT, RESERVATION, MEMBERSHIP
}
```

- 예약 생성/수정/취소 알림

- 예약 승인/거부 알림

- 예약 리마인더 알림 (스케줄러 기반)

- 향후 확장 가능


현재 Redis Pub/Sub 아키텍처 및 구현
시스템 구조
```java
비즈니스 로직(Service) ─▶ NotificationPublisher ─▶ Redis Pub/Sub 채널 ─▶ NotificationSubscriber ─▶ SSE Emitter (즉시 전송)
```
### 주요 컴포넌트
**NotificationPublisher**
- RedisTemplate 이용해 User, Trainer 별로 채널에 메시지 발행

```java
public void publishNotificationToUser(Long userId, NotificationType type, String content, String url) {
    String channel = "notification:USER:" + userId;
    redisTemplate.convertAndSend(channel, new NotificationEvent(...));
}

public void publishNotificationToTrainer(Long trainerId, NotificationType type, String content, String url) {
    String channel = "notification:TRAINER:" + trainerId;
    redisTemplate.convertAndSend(channel, new NotificationEvent(...));
}
```
**NotificationSubscriber**
- Redis 메시지 수신 후 DB 영속 및 SSE 실시간 전송 처리

```java
@Override
public void onMessage(Message message, byte[] pattern) {
    NotificationEvent event = mapper.readValue(message.getBody(), NotificationEvent.class);
    Notify notification = createAndSaveNotification(event);
    sendToSseEmitters(event.getReceiverId(), event.getReceiverType(), notification);
}
```
**채널 구독 설정**
```java
redisMessageListenerContainer.addMessageListener(notificationSubscriber, new PatternTopic("notification:*"));
```

---

## Redis Pub/Sub vs 대안 비교

| 비교 항목      | Redis Pub/Sub       | 기본 구현 (Redis 미사용) | Apache Kafka        | RabbitMQ          |
|---------------|---------------------|--------------------------|---------------------|-------------------|
| 다중 서버 지원 | 완벽 지원           | 불가능                   | 완벽 지원           | 완벽 지원         |
| 메시지 전파    | 모든 서버에 전파    | 서버 내부 한정           | 모든 서버에 전파    | 모든 서버에 전파  |
| 오프라인 처리  | Redis + DB 저장 병행 | 별도 구현 필요           | 가능 (복잡)         | 가능 (복잡)       |
| 구현 복잡도    | 낮음                | 높음                     | 매우 높음           | 높음              |
| 운영 비용     | 낮음                | -                        | 높음                | 중간              |
| 실시간성      | 매우 우수           | 제한적                   | 중간                | 중간              |

---

## Redis Pub/Sub 선택 이유
- 기존 Redis 인프라(Cache 용도) 재활용 가능

- 간단한 API와 낮은 구현 복잡도로 빠른 개발 가능

- User/Trainer별 명확한 채널 분리로 권한 관리 용이

- SSE 연동으로 즉시 알림 전송 가능

- 오프라인 사용자 대응을 위한 Redis 저장 및 DB 영속화 병행

- 패턴 매칭 기반 구독으로 유연한 채널 관리 지원

- Fitpass 규모와 요구사항에 적합한 적정 기술 선택

---

### 실제 사용 사례

**예약 완료 알림**
```java
public void completeReservation(Long userId, ReservationData reservation) {
    // 예약 처리 로직 ...
    notificationPublisher.publishNotificationToUser(userId, RESERVATION_COMPLETE,
        "예약이 완료되었습니다: " + reservation.getClassName(),
        "/reservations/" + reservation.getId());

    notificationPublisher.publishNotificationToTrainer(reservation.getTrainerId(),
        NEW_RESERVATION, "새로운 예약이 접수되었습니다",
        "/trainer/reservations/" + reservation.getId());
}
```

**결제 알림**
```java
public void processPayment(PaymentData payment) {
    if (payment.isSuccess()) {
        notificationPublisher.publishNotificationToUser(payment.getUserId(),
            PAYMENT_SUCCESS, "결제가 완료되었습니다: " + payment.getAmount() + "원",
            "/payments/" + payment.getId());
    } else {
        notificationPublisher.publishNotificationToUser(payment.getUserId(),
            PAYMENT_FAILED, "결제에 실패했습니다. 다시 시도해주세요.",
            "/payments/retry");
    }
}
```

---

### 성능 및 확장성
- 평균 지연시간 1ms 미만으로 즉시성 우수

- 초당 수만 건 처리 가능, Fitpass 규모 충분 대응

- Redis Cluster로 수평 확장 용이

- 서버 인스턴스 추가 시 자동 알림 분산

- 새로운 알림 타입 채널도 쉽게 추가 가능

---

## 운영 및 개발 편의성
- Redis CLI를 통한 실시간 메시지 모니터링 가능

- 테스트 환경에서 Redis 메시지 직접 확인 용이
```java
@Test
public void testNotification() {
    notificationPublisher.publishNotificationToUser(1L, TEST_TYPE, "test", "/test");
    // Redis 메시지 확인 가능
}
```

---

## 제한사항 및 보완 방안

**메시지 영속성 한계**
- Redis Pub/Sub는 구독자 없을 시 메시지 손실 가능 (fire-and-forget)

- DB 영속화 및 Redis 내 별도 저장으로 보완

```java
Notify notification = notifyRepository.save(createNotification(...));
redisDao.saveNotifyToRedis(receiverId, notification);
```
**중요 알림 전달 보장 방안**

---

### 결론

- Redis Pub/Sub은 Fitpass 요구사항에 최적화된 선택

- 기존 Redis 인프라 활용과 개발 생산성 증대

- SSE 연동과 오프라인 처리 통합 시스템 완성

- 확장성 및 운영 효율성 확보

- 대안 대비 적절한 기술 수준과 비용 효과성 보유

[Redis Pub Sub 기반 즉시 알림 시스템 도입 기술적 의사결정](https://velog.io/@flowercat95/%EA%B8%B0%EC%88%A0-%EC%9D%98%EC%82%AC-%EA%B2%B0%EC%A0%95-Redis%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-PubSub-%EC%95%8C%EB%A6%BC-%EC%84%9C%EB%B9%84%EC%8A%A4)
