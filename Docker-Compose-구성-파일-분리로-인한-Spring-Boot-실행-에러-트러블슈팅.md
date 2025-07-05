# Docker Compose 구성 파일 분리로 인한 Spring Boot 실행 에러 트러블슈팅

## 문제 상황

### 발생한 문제
Docker Compose 파일을 환경별로 분리한 후 Spring Boot 애플리케이션 실행 시 에러가 발생

### 구성 변경 내용
**기존:** `docker-compose.yml` (단일 파일)
**변경:** 
- `docker-compose-prod.yml` (운영용: spring, redis)
- `docker-compose-local.yml` (로컬용: mysql, redis, 테스트 툴 등)

![](https://velog.velcdn.com/images/hosung77/post/98fc2479-c371-4146-b0ec-690bec24b27a/image.png)

### 증상
- Docker 컨테이너들은 정상 실행됨
- Spring Boot 실행 시 Docker Compose 관련 에러 발생

![](https://velog.velcdn.com/images/hosung77/post/c8466332-2982-40ba-ae45-b410c5d00184/image.png)
![](https://velog.velcdn.com/images/hosung77/post/aba9d038-96d1-40d9-94e2-60af35808bfb/image.png)

## 원인 분석

**Spring Boot 3.1 이상의 자동 Docker Compose 감지 기능**이 원인이었습니다.

- Spring Boot는 자동으로 `docker-compose.yml` 파일을 탐색하여 서비스 구성
- 프로젝트에는 기본 경로에 해당 파일이 없음
- `docker-compose-prod.yml`이나 `docker-compose-local.yml`을 직접 실행했지만 Spring Boot가 이를 감지하지 못함

## 해결 과정

### 해결 방법
`application.properties`에 다음 설정을 추가하여 Spring Boot의 Docker Compose 자동 감지 기능을 비활성화:

```properties
spring.docker.compose.enabled=false
```

## 해결 결과
- Spring Boot 애플리케이션 정상 실행
- Docker Compose 관련 에러 완전 해결
- 환경별 파일 분리 구조 그대로 유지

## 트러블슈팅 과정에서 겪은 어려움

1. **초기 원인 파악의 어려움**
   - Docker는 정상 작동하는데 Spring Boot만 실패하는 상황
   - Spring Boot 로그 분석을 통해 원인 파악

2. **Spring Boot 버전별 차이 인지 부족**
   - 3.1 이상에서 새로 도입된 Docker Compose 자동 감지 기능
   - 공식 문서를 통해 새로운 기능 학습

## 핵심 학습 포인트

1. **Spring Boot 3.1 이상의 새로운 기능 인지**
   
   `docker-compose.yml`이 없더라도 자동으로 Compose를 사용하려 시도하기 때문에, 파일을 분리해서 쓸 경우 의도치 않은 에러가 발생할 수 있다.

2. **자동화 기능과 수동 제어의 충돌**
   
   Compose 파일을 나누는 전략은 유용하지만, Spring Boot의 자동 기능과 충돌하지 않도록 비활성화 설정이 필요하다.

3. **로그 분석의 중요성**
   
   겉으로는 Docker 문제로 보였지만, 실제로는 Spring Boot의 자동 기능이 원인이었다.
