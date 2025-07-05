# Docker를 활용한 CI/CD 구축 - 기술적 의사결정

## 문제 배경: 반복되는 수동 작업의 비효율성

프로젝트 진행 과정에서 가장 큰 불편함 중 하나는 PR 후 테스트와 빌드 과정의 수동 작업이다

### 주요 문제점
- 코드 푸시 후 로컬에서 직접 테스트 진행
- 빌드한 .jar 파일을 EC2 서버에 수동으로 복사
- 4명의 팀원 중 매번 누군가가 배포 작업을 담당해야 하는 부담
- 반복적인 수동 작업으로 인한 팀 전체의 피로도 누적

이러한 문제들로 인해 **"빌드와 배포 과정을 자동화할 수 없을까?"**라는 고민이 시작되었다.

## CI/CD 개념 정리
![](https://velog.velcdn.com/images/hosung77/post/c706b265-124f-467a-a466-9f251f80c329/image.png)
### CI (Continuous Integration - 지속적 통합)
개발자가 작성한 코드를 자주 브랜치에 통합하는 과정으로, 코드 병합 시마다 자동으로 테스트나 빌드가 실행되어 문제를 조기에 발견하고 코드 품질을 유지할 수 있습니다.

### CD (Continuous Delivery/Deployment - 지속적 배포)
통합된 코드를 자동으로 배포하는 과정을 의미합니다.

## 기술 선택 과정

### 해결하고자 했던 핵심 문제
- 코드 푸시 이후 자동으로 테스트 및 빌드 실행
- EC2 수동 배포 과정 제거
- 개발 환경 차이 최소화로 동일한 결과 보장

### 기술 선택지 비교

#### CI/CD 도구 비교
| 도구 | 장점 | 단점 | 선택 이유 |
|------|------|------|-----------|
| **GitHub Actions** | - GitHub 내부에서 바로 사용 가능<br>- 별도 설치 불필요<br>- 간단한 설정 | - GitHub 종속적 | 이미 GitHub 기반 협업 중<br>추가 도구 없이 파이프라인 구성 가능 |
| Jenkins | - 유연하고 확장성 뛰어남<br>- 오픈소스 | - 설치 및 유지보수 필요<br>- UI 사용성 부족<br>- 소규모 팀에게 부담 | |
| GitLab CI/CD | - GitLab 사용 팀에게 유용 | - GitHub에서 사용 시 마이그레이션 필요 | |

#### 환경 일관화 도구 비교
| 도구 | 장점 | 단점 | 선택 이유 |
|------|------|------|-----------|
| **Docker** | - 모든 환경을 컨테이너로 일관성 있게 관리<br>- 로컬과 서버 환경 차이 최소화<br>- 가볍고 빠름 | - 초기 학습 곡선 | 개발/배포 환경 일관성 보장<br>업계 표준 도구 |
| 가상머신(VM) | - 환경 가상화 가능 | - 무겁고 리소스 많이 사용<br>- 설정 및 관리 복잡<br>- 전체 OS 부팅 필요 | |

### 최종 선택: Docker + GitHub Actions

**선택 근거:**
- GitHub 기반 협업 환경과 자연스럽게 통합
- 자동화 설정이 간단하고 유지보수가 용이
- Docker로 배포 환경 일관성 보장
- EC2 직접 접속 없이 자동 배포 가능

## CI/CD 파이프라인 구축

### 전체 파이프라인 흐름
![image](https://github.com/user-attachments/assets/fa38512f-897d-47d1-9a68-4d4db17c45c5)

### GitHub Actions 워크플로우 구성

#### 트리거 조건
- `main` 또는 `dev` 브랜치에 push 발생 시 자동 실행
- Pull Request 생성 시 테스트 실행

#### 주요 단계
1. **테스트 단계**: H2 DB를 활용한 테스트 실행
2. **빌드 단계**: Gradle로 Spring Boot 애플리케이션 빌드
3. **배포 단계**:
   - GitHub Secrets로 `.env` 파일 생성
   - Docker 이미지 생성 및 EC2 전송
   - SSH 접속 후 `docker-compose`로 배포
   - `/actuator/health`로 헬스체크

### Docker 설정

#### Dockerfile 구성
```dockerfile
FROM openjdk:17-jdk-slim

RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY build/libs/*.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**주요 설정 설명:**
- `openjdk:17-jdk-slim`: JDK 17 기반 경량 이미지 사용
- `curl` 설치: 헬스체크 및 외부 통신 테스트용
- 작업 디렉토리를 `/app`으로 설정
- Gradle 빌드 결과물을 컨테이너로 복사

#### Docker Compose 구성
```yaml
services:
  redis:
    image: redis:alpine
    container_name: redis-prod
    ports:
      - "6379:6379"
    networks:
      - my-network

  spring-app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: spring-app-prod
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      # 환경변수들...
    depends_on:
      - redis
    networks:
      - my-network

networks:
  my-network:
```

**구성의 핵심:**
- Redis와 Spring Boot 애플리케이션을 하나의 가상 네트워크에 구성
- `.env` 파일에서 환경변수 주입
- `depends_on`으로 실행 순서 보장

### 환경 변수 관리

#### 보안 고려사항
- `.env` 파일은 `.gitignore`에 추가하여 버전 관리에서 제외
- GitHub Secrets에 민감 정보 저장
- 배포 시점에 동적으로 `.env` 파일 생성

#### 환경변수 생성 과정
```yaml
- name: Create .env file
  run: |
    echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> .env
    echo "DB_NAME=${{ secrets.DB_NAME }}" >> .env
    # 기타 환경변수들...
```

## 도입 효과

### 개선된 점
- **작업 효율성 향상**: 수동 배포 작업 제거
- **실수 위험 감소**: 자동화된 프로세스로 휴먼 에러 방지  
- **개발 집중도 향상**: 반복 작업 제거로 코딩에 집중 가능
- **팀 커뮤니케이션 비용 절감**: 배포 담당자 지정 불필요

### 기술적 이점
- **환경 일관성**: Docker를 통한 개발/배포 환경 통일
- **자동화된 품질 관리**: 모든 코드 변경에 대한 자동 테스트
- **신속한 배포**: 코드 변경부터 배포까지 자동화된 파이프라인
- **롤백 용이성**: 컨테이너 기반의 빠른 버전 관리

## 결론

작은 자동화가 팀 전체의 개발 효율을 크게 변화시킬 수 있음을 경험했습니다. 

초기에는 복잡해 보였지만, 직접 구축해보니 많은 개발자들이 CI/CD를 도입하는 이유를 체감할 수 있었습니다. 반복적인 수동 작업을 제거함으로써 개발자는 더욱 가치 있는 작업에 집중할 수 있게 되었습니다.

[Docker를 활용한 CI/CD 구축 - 기술적 의사결정](https://velog.io/@hosung77/Docker%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-CICD-%EA%B5%AC%EC%B6%95with-Git-action)