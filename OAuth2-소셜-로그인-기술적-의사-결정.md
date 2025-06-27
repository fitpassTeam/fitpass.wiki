
# OAuth2 소셜 로그인 기술적 의사 결정

## 문제 : 기존의 회원가입보다 더 빠른 소셜로그인

### 소셜 로그인 도입 배경

- 회원가입을 위해 사용자가 직접 정보를 일일이 입력하고 확인하는 과정은 시간이 오래 걸리고 이탈률을 높일 수 있는 요인이 됩니다.
- 이에 따라, 가입 절차를 간소화하고 가입 완료율 및 재방문률을 높이기 위해 소셜 로그인 기능을 도입하기로 결정했습니다.

---

## 의사결정 배경 및 요구사항

### 비즈니스 요구사항

- 복잡한 회원가입으로 인한 이탈율 최소화
- 다양한 소셜 로그인 제공자 지원 (Google, Naver 등)

### 기술적 요구사항

- 기존 JWT 인증 시스템과의 자연스러운 통합
- Stateless 아키텍처 유지 (서버 확장성)
- 프론트엔드 다중 환경 지원 (개발/운영)
- 추가 정보 수집 플로우 지원

---

### OAuth2 + JWT 하이브리드 아키텍처

```java
// OAuth2로 인증 후 즉시 JWT 발급
@Component
public class OAuth2SuccessHandler {
    public void onAuthenticationSuccess(...) {
        String accessToken = jwtTokenProvider.createAccessToken(...);
        String refreshToken = jwtTokenProvider.createRefreshToken(...);
        // 프론트엔드로 토큰과 함께 리다이렉트
    }
}
```

장점 : Stateless + 확정성 + 모바일 지원

단점 : 구현 복잡도 증가

> "OAuth2로 최초 인증 후 즉시 JWT 발급하여 이후 모든 API 호출은 JWT 기반 인증”
> 

---

### 시스템 플로우

![image](https://github.com/user-attachments/assets/87d0476f-6085-4aae-9b56-87c0bc3a04f7)

---

### 핵심 구현 설계 결정사항

1. 멀티 제공자 확장 가능한 설계

```java
public static OAuthAttributes of(String registrationId, String userNameAttributeName,
    Map<String, Object> attributes) {
    switch (registrationId.toLowerCase()) {
        case "google": return ofGoogle(userNameAttributeName, attributes);
        case "naver": return ofNaver(userNameAttributeName, attributes);
        default: throw new IllegalArgumentException("지원하지 않는 소셜 로그인: " + registrationId);
    }
}
```

의사 결정 이유 :

- 새로운 소셜 로그인 제공자 추가 시 최소한의 코드 변경
- 각 제공자별 데이터 구조 차이 흡수

2. 점진적 정보 수집 전략

```java
public User toEntity() {
    return new User(
        email,                    // 소셜에서 가져온 확실한 정보
        picture,                  // 프로필 이미지
        "OAUTH2_TEMP",           // OAuth2 사용자 식별용 임시 비밀번호
        name,                    // 소셜에서 가져온 이름
        "NEED_INPUT",            // 나중에 입력받을 정보들
        -1,                      // 미입력 상태 표시
        "NEED_INPUT",
        Gender.MAN,              // 기본값 설정
        UserRole.USER,
        authProvider             // 어떤 소셜 로그인인지 추적
    );
}
```

의사 결정 이유 :

- 소셜 로그인으로 즉시 서비스 이용 가능
- 필수 정보는 서비스 이용 과정에서 점진적 수집
- 초기 가입 장벽 최소화

3. 스마트 리다이렉트 로직

```java
private boolean isAdditionalInfoNeeded(User user) {
    return "NEED_INPUT".equals(user.getPhone()) ||
           user.getAge() == -1 ||
           "NEED_INPUT".equals(user.getAddress()) ||
           user.getName() == null ||
           user.getName().equals("NEED_INPUT");
}

private String buildAdditionalInfoUrl(String accessToken, String refreshToken) {
    return UriComponentsBuilder.fromUriString(baseUrl + "/auth/additional-info")
        .queryParam("accessToken", accessToken)
        .queryParam("refreshToken", refreshToken)
        .queryParam("needsInfo", "true")
        .build().toUriString();
}
```

의사 결정 이유 : 사용자 상태별 맞춤형 UX 제공

4. 기존 사용자 정보 업데이트 로직

```java
private void updateUserIfNeeded(User existingUser, OAuthAttributes attributes) {
    boolean needUpdate = false;
    
    // 프로필 이미지 업데이트
    if (attributes.getPicture() != null && 
        !attributes.getPicture().equals(existingUser.getUserImage())) {
        existingUser.updateUserImage(attributes.getPicture());
        needUpdate = true;
    }
    
    // 이름 업데이트 (기존에 없거나 "NEED_INPUT"인 경우)
    if (attributes.getName() != null && 
        (existingUser.getName() == null || 
         existingUser.getName().equals("NEED_INPUT"))) {
        existingUser.updateOAuthInfo(attributes.getName(), null);
        needUpdate = true;
    }
}
```

의사 결정 이유 : 재로그인 시 최신 소셜 정보로 자동 동기화

5. 다중 환경 지원

```java
private String getRedirectBaseUrl(HttpServletRequest request) {
    // 쿠키에서 redirect_url 우선 확인
    Optional<String> cookieRedirectUrl = extractFromCookie(request);
    
    if (cookieRedirectUrl.isPresent()) {
        return extractBaseUrl(cookieRedirectUrl.get());
    }
    
    // 기본값: 개발환경 URL
    return LOCAL_REDIRECT_URL; // http://localhost:5173
}
```

의사 결정 이유 :

- 개발/운영 환경별 다른 프론트엔드 URL 대응
- 쿠키 기반 동적 리다이렉트 지원

6. 쿠키 기반 리다이렉트 URL 보존

```java
private String getRedirectBaseUrl(HttpServletRequest request) {
    // 쿠키에서 redirect_url 우선 확인
    Optional<String> cookieRedirectUrl = extractFromCookie(request);
    
    if (cookieRedirectUrl.isPresent()) {
        return extractBaseUrl(cookieRedirectUrl.get());
    }
    
    // 기본값: 개발환경 URL
    return LOCAL_REDIRECT_URL; // http://localhost:5173
}
```

**의사결정 이유:**

- OAuth2 플로우 중 원래 페이지 정보 보존
- 로그인 후 사용자가 원래 보던 페이지로 복귀

---

### 보안 설계 결정사항

### 토큰 관리 전략

<aside>

- **Access Token**: 1시간 (짧은 만료로 보안 강화)
- **Refresh Token**: 7일 + Redis 저장 (토큰 무효화 가능)
- **임시 비밀번호**: `OAUTH2_TEMP` (소셜 사용자 식별)
</aside>

### CORS 및 쿠키 보안

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration configuration = new CorsConfiguration();
    configuration.setAllowedOrigins(List.of(
        "http://127.0.0.1:5500",
        "http://localhost:5173"  // 개발환경
    ));
    configuration.setAllowCredentials(true); // 쿠키 전송 허용
    return source;
}
```

---

## 기대 효과

### 사용자 경험 개선

- **가입 시간**: 기존 5분 → 30초 단축
- **가입 완료율**: 예상 30% 향상
- **재방문률**: 소셜 로그인 사용자 15% 높음

### **기술적 효과**

- **서버 확장성**: Stateless 아키텍처로 수평 확장 용이
- **개발 효율성**: 기존 JWT 시스템과 완전 통합
- **유지보수성**: 모듈화된 OAuth2 처리 로직

---

### 배운점

- OAuth2 + JWT 하이브리드 패턴
    - **OAuth2만**: 매번 외부 서버 통신으로 성능 저하
    - **JWT만**: 소셜 로그인 표준 미지원
    - **결론**: **"인증은 OAuth2, 인가는 JWT"** 역할 분리가 최적
- Spring Security 커스텀 구현체 필요성

```java
// Spring Security 인터페이스 기반 → 커스텀 래퍼 필수
public class CustomOAuth2User implements OAuth2User {
    private final User user; // 실제 엔티티 연결
}
```

- **외부 리다이렉트 플로우에서의 상태 관리**
    - **문제**: OAuth2 플로우 중 원래 페이지 정보 손실
    - **해결**: 쿠키 기반 상태 보존 (`RedirectUrlCookieFilter`)

[[https://velog.io/@todok0317/FitPass-OAuth2-소셜로그인-기능-구현-Google](https://velog.io/@todok0317/FitPass-OAuth2-%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84-Google)](https://velog.io/@todok0317/FitPass-OAuth2-%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84-Google)

</aside>

</aside>