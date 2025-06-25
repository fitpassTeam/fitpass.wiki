# 예약 시스템 (Reservation System)

## 시스템 개요
FitPass의 예약 시스템은 실시간 PT 예약을 지원하며, Redis 분산 락을 통한 동시성 제어로 안정적인 예약 서비스를 제공합니다.

## 핵심 특징
- **실시간 예약**: 헬스장 운영시간 기반 예약 가능 시간 제공
- **동시성 보장**: Redis 분산 락으로 중복 예약 완벽 차단
- **유연한 관리**: 2일 전까지 예약 수정/취소 가능
- **자동 환불**: 취소시 포인트 100% 즉시 환불
- **실시간 알림**: 예약 완료시 사용자 + 헬스장 오너 동시 알림

## 예약 상태 관리
| 상태 | 설명 | 수정 기간 | 취소 기간 |
|------|------|----------|----------|
| **PENDING** | 예약 대기 | 2일 전까지 | 1일 전까지 |
| **CONFIRMED** | 예약 확정 | 7일 전까지 | 7일 전까지 |
| **COMPLETED** | 이용 완료 | 불가 | 불가 |
| **CANCELLED** | 예약 취소 | 불가 | 불가 |


## 예약 가능 시간 조회 프로세스
사용자 요청 → 헬스장 운영시간 조회 → 기존 예약 필터링 → 가능 시간 반환

### 시간 슬롯 생성 로직
**운영시간 기반 슬롯 생성**
```java
private List<LocalTime> generateTimeSlots(LocalTime start, LocalTime end, int intervalMinutes) {
    List<LocalTime> timeSlots = new ArrayList<>();
    LocalTime current = start;
    
    while (!current.isAfter(end.minusMinutes(intervalMinutes))) {
        timeSlots.add(current);
        current = current.plusMinutes(intervalMinutes);
    }
    return timeSlots;
}
```

### 예약 된 시간 제외
* 해당 트레이너의 특정 날짜 예약 조회
* 예약 된 시간을 가능 시간에서 제외
* 최종 예약 가능 시간 반환

## 예약 생성

### 전체 프로세스
분산 락 획득 → 엔티티 조회 → 중복 확인 → 포인트 차감 → 예약 생성 → 알림 발송 → 락 해제

### 분산 락 처리
```
public ReservationResponseDto createReservation(...) {
    // Redis 분산 락 키 생성
    String lockKey = String.format("reservation:lock:%d:%s:%s",
        trainerId, reservationDate, reservationTime);
        
    RLock lock = redissonClient.getLock(lockKey);
    
    try {
        // 락 획득 시도 (10초 대기, 30초 후 자동 해제)
        if (!lock.tryLock(10, 30, TimeUnit.SECONDS)) {
            throw new BaseException(ExceptionCode.RESERVATION_ALREADY_EXISTS);
        }
        
        // 실제 예약 생성 로직 호출
        return reservationCreate(...);
        
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new BaseException(ExceptionCode.RESERVATION_INTERRUPTED);
    } finally {
        if (lock.isHeldByCurrentThread()) {
            lock.unlock();
        }
    }
}
```

### 실제 예약 생성(reservationCreate)
```
@Transactional
public ReservationResponseDto reservationCreate(...) {
    // 1. 엔티티 조회 및 검증
    User user = userRepository.findByIdOrElseThrow(userId);
    Gym gym = gymRepository.findByIdOrElseThrow(gymId);
    Trainer trainer = trainerRepository.findByIdOrElseThrow(trainerId);
    
    // 2. 중복 예약 확인
    boolean alreadyExists = reservationRepository
        .existsByTrainerAndReservationDateAndReservationTime(
            trainer, reservationDate, reservationTime);
    if (alreadyExists) {
        throw new BaseException(ExceptionCode.RESERVATION_ALREADY_EXISTS);
    }
    
    // 3. 포인트 차감
    String description = "PT 예약 - " + trainer.getName();
    PointUseRefundRequestDto pointRequest = new PointUseRefundRequestDto(
        trainer.getPrice(), description);
    pointService.usePoint(userId, pointRequest.amount(), pointRequest.description());
    
    // 4. 예약 생성
    Reservation reservation = ReservationRequestDto.from(
        reservationDate, reservationTime, status, user, gym, trainer);
    Reservation savedReservation = reservationRepository.save(reservation);
    
    // 5. 알림 발송
    String url = "/gyms/" + gymId + "/trainers/" + trainerId + 
                 "/reservations/" + savedReservation.getId();
    String content = user.getName() + "님의 예약이 완료되었습니다. " +
                    "예약 날짜는 " + reservation.getReservationDate() + " " +
                    reservation.getReservationTime() + " 입니다.";
    
    notifyService.send(user, NotificationType.RESERVATION, content, url);
    notifyService.send(trainer.getGym().getOwner(), NotificationType.RESERVATION, content, url);
    
    return ReservationResponseDto.from(savedReservation);
}
```

## 예약 수정

### 수정 가능 조건
* 본인 예약 : 예약 소유자만 수정 가능
* 상태 제한 : 
| 상태           | 설명       | 수정 가능 기간         | 취소 가능 기간         |
|----------------|------------|-------------------------|-------------------------|
| **PENDING**    | 예약 대기   | 예약일 **2일 전까지**   | 예약일 **1일 전까지**   |
| **CONFIRMED**  | 예약 확정   | 예약일 **7일 전까지**   | 예약일 **7일 전까지**   |
| **COMPLETED**  | 이용 완료   | 불가                    | 불가                    |
| **CANCELLED**  | 예약 취소   | 불가                    | 불가                    |

