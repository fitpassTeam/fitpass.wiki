# 소통 및 커뮤니티 시스템 (Communication & Community System)

## 시스템 개요
FitPass의 소통 및 커뮤니티 시스템은 사용자와 헬스장 간의 원활한 소통을 위한 1:1 실시간 채팅과 헬스장별 커뮤니티 공간을 제공합니다. WebSocket 기반의 실시간 메시징과 다양한 형태의 게시글 작성이 가능한 통합 플랫폼입니다.

## 핵심 특징
- **실시간 1:1 채팅**: WebSocket + STOMP 프로토콜로 즉시 메시징
- **자동 채팅방 생성**: 사용자-헬스장 간 채팅 시작 시 자동 생성
- **헬스장별 커뮤니티**: 공지사항과 일반 게시글로 구분된 커뮤니티
- **멀티미디어 지원**: 이미지 업로드 및 공유 기능
- **권한 기반 관리**: 역할별 차등 기능 제공
- **좋아요 시스템**: 게시글 및 헬스장 좋아요 기능

## 1:1 실시간 채팅 시스템

### 채팅 아키텍처
![image](https://github.com/user-attachments/assets/4026082a-dfad-491f-aa7b-1d3e3bdab664)

### 메시지 타입 관리
| 타입 | 설명 | 용도 | 저장 여부 |
|------|------|------|----------|
| **CHAT** | 일반 채팅 메시지 | 텍스트 메시지 전송 | O |
| **JOIN** | 채팅방 입장 | 사용자 접속 알림 | X |
| **LEAVE** | 채팅방 퇴장 | 사용자 퇴장 알림 | X |

### 발신자 구분
| 발신자 타입 | 설명 | 권한 | 채팅방 접근 |
|-------------|------|------|-------------|
| **USER** | 일반 사용자 | 메시지 송수신 | 본인이 생성한 채팅방 |
| **GYM** | 헬스장 오너 | 메시지 송수신 | 소속 헬스장 관련 채팅방 |

### 채팅방 생성 프로세스
![image](https://github.com/user-attachments/assets/1a277f38-3d38-464f-85b2-2f6ef8eaa4b3)

#### 채팅방 생성 로직
```java
@Transactional
public ChatRoomResponseDto createOrGetChatRoom(Long userId, Long gymId) {
    User user = userRepository.findByIdOrElseThrow(userId);
    Gym gym = gymRepository.findByIdOrElseThrow(gymId);

    // 기존 채팅방 확인 후 없으면 생성
    ChatRoom chatRoom = chatRoomRepository.findByUserAndGym(user, gym)
        .orElseGet(() -> chatRoomRepository.save(ChatRoom.of(user, gym)));

    ChatMessage lastMessage = chatMessageRepository
        .findTopByChatRoomOrderByCreatedAtDesc(chatRoom)
        .orElse(null);

    return ChatRoomResponseDto.from(chatRoom, lastMessage);
}
```

### 실시간 메시지 전송
#### WebSocket 엔드포인트 설정
```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws")
            .setAllowedOriginPatterns("*")
            .withSockJS();
    }
    
    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");
        registry.enableSimpleBroker("/topic", "/queue");
        registry.setUserDestinationPrefix("/user");
    }
}
```

#### 메시지 전송 플로우
![image](https://github.com/user-attachments/assets/a62aa44c-35e2-4d6a-b354-eb88fd5f1021)

#### 메시지 처리 로직
```java
@MessageMapping("/chat.sendMessage")
@SendTo("/topic/public")
public ChatMessageResponseDto sendMessage(@Payload ChatMessageRequestDto request) {
    // 1. 발신자/수신자 정보 추출
    Long senderId = request.senderId();
    Long receiverId = request.receiverId();
    SenderType senderType = request.senderType();
    
    // 2. 사용자 및 헬스장 엔티티 조회
    User user = userRepository.findById(
        senderType == SenderType.USER ? senderId : receiverId)
        .orElseThrow(() -> new EntityNotFoundException("User not found"));
    
    Gym gym = gymRepository.findById(
        senderType == SenderType.USER ? receiverId : senderId)
        .orElseThrow(() -> new EntityNotFoundException("Gym not found"));
    
    // 3. 채팅방 조회 또는 생성
    ChatRoom room = chatRoomRepository.findByUserAndGym(user, gym)
        .orElseGet(() -> chatRoomRepository.save(ChatRoom.of(user, gym)));
    
    // 4. 메시지 저장
    ChatMessage chatMessage = ChatMessage.of(room, request.message(), senderType);
    chatMessage = chatMessageRepository.save(chatMessage);
    
    // 5. 실시간 전송
    ChatMessageResponseDto responseDto = ChatMessageResponseDto.from(chatMessage);
    String receiverDestination = "/user/" + receiverId + "/queue/messages";
    messagingTemplate.convertAndSend(receiverDestination, responseDto);
    
    return responseDto;
}
```

### 채팅 이력 관리
#### 채팅방 목록 조회
**사용자별 채팅방 조회**
```java
public List<ChatRoomResponseDto> getChatRoomsByUser(Long userId, String userType) {
    List<ChatRoom> chatRooms;
    
    if ("USER".equalsIgnoreCase(userType)) {
        User user = userRepository.findByIdOrElseThrow(userId);
        chatRooms = chatRoomRepository.findByUser(user);
    } else {
        Gym gym = gymRepository.findByIdOrElseThrow(userId);
        chatRooms = chatRoomRepository.findByGym(gym);
    }
    
    return chatRooms.stream()
        .map(chatRoom -> {
            ChatMessage lastMessage = chatMessageRepository
                .findTopByChatRoomOrderByCreatedAtDesc(chatRoom)
                .orElse(null);
            return ChatRoomResponseDto.from(chatRoom, lastMessage);
        })
        .collect(Collectors.toList());
}
```

#### 채팅 메시지 조회
```java
public List<ChatMessageResponseDto> getMessageByChatRoomId(Long chatRoomId) {
    ChatRoom chatRoom = chatRoomRepository.getByIdOrThrow(chatRoomId);
    return chatMessageRepository.findByChatRoomOrderByCreatedAtAsc(chatRoom)
        .stream()
        .map(ChatMessageResponseDto::from)
        .toList();
}
```

## 커뮤니티 시스템 (게시글)

### 게시글 타입 관리
| 타입 | 설명 | 작성 권한 | 조회 방식 | 정렬 |
|------|------|----------|----------|------|
| **NOTICE** | 공지사항 | OWNER만 | 전체 조회 | 최신순 |
| **GENERAL** | 일반 게시글 | 모든 사용자 | 페이징 조회 | 최신순 |

### 게시글 상태 관리
| 상태 | 설명 | 표시 여부 | 수정 가능 |
|------|------|----------|----------|
| **ACTIVE** | 활성 상태 | O | O |
| **DELETED** | 삭제된 상태 | X | X |

### 게시글 생명주기
![image](https://github.com/user-attachments/assets/c4b76ff6-05d4-4443-bc78-3e9383277462)

### 게시글 작성 프로세스
![image](https://github.com/user-attachments/assets/dc15f099-62aa-4ec7-a834-3f2169fb0e71)

#### 게시글 생성 로직
```java
@Transactional
public PostResponseDto createPost(PostStatus postStatus, PostType postType, 
    List<String> postImage, String title, String content, Long userId, Long gymId) {
    
    User user = userRepository.findByIdOrElseThrow(userId);
    Gym gym = gymRepository.findByIdOrElseThrow(gymId);
    
    // 공지사항 권한 검증
    if (postType == PostType.NOTICE && user.getUserRole() != UserRole.OWNER) {
        throw new BaseException(ExceptionCode.NOTICE_ONLY_OWNER);
    }
    
    // 게시글 생성 (이미지 포함)
    Post post = Post.of(postStatus, postType, postImage, title, content, user, gym);
    postRepository.save(post);
    
    return PostResponseDto.of(
        post.getId(), post.getPostStatus(), post.getPostType(),
        post.getTitle(), post.getContent(), post.getUser().getId(),
        post.getGym().getId(), post.getCreatedAt(), post.getUpdatedAt()
    );
}
```

### 이미지 관리 시스템
#### S3 연동 이미지 업로드
```java
public static Post of(PostStatus postStatus, PostType postType, 
    List<String> postImage, String title, String content, User user, Gym gym) {
    
    Post post = new Post(postStatus, postType, title, content, user, gym);
    
    // 이미지 URL을 Image 엔티티로 변환하여 연결
    if (postImage != null && !postImage.isEmpty()) {
        for (String photo : postImage) {
            Image image = new Image(photo, post);
            post.getPostImages().add(image);
        }
    }
    return post;
}
```

#### 이미지 수정 처리
```java
@Transactional
public List<String> updatePhoto(List<MultipartFile> files, Long postId, Long userId) {
    Post post = postRepository.findByIdOrElseThrow(postId);
    post.isOwner(userId);  // 권한 확인
    
    // 기존 이미지 S3에서 삭제
    for (Image image : post.getPostImages()) {
        s3Service.deleteFileFromS3(image.getUrl());
    }
    
    // 새 이미지 업로드 및 연결
    List<String> imageUrls = s3Service.uploadFiles(files);
    post.updatePhoto(imageUrls, post);
    postRepository.save(post);
    
    return imageUrls;
}
```

### 게시글 조회 시스템
#### 공지사항 조회 (전체)
```java
@Transactional(readOnly = true)
public List<PostResponseDto> findAllPostByNotice(User user, Long gymId, PostType postType) {
    User finduser = userRepository.findByIdOrElseThrow(user.getId());
    Gym gym = gymRepository.findByIdOrElseThrow(gymId);
    
    List<Post> posts = postRepository.findByGymIdAndPostTypeOrderByCreatedAtDesc(gymId, postType);
    
    return posts.stream()
        .map(PostResponseDto::from)
        .collect(Collectors.toList());
}
```

#### 일반 게시글 조회 (페이징)
```java
@Transactional(readOnly = true)
public Page<PostResponseDto> findAllPostByGeneral(Pageable pageable, User user, Long gymId, PostType postType) {
    User finduser = userRepository.findByIdOrElseThrow(user.getId());
    Gym gym = gymRepository.findByIdOrElseThrow(gymId);
    
    Page<Post> posts = postRepository.findByGymIdAndPostType(gymId, postType, pageable);
    
    return posts.map(PostResponseDto::from);
}
```

### 게시글 수정 시스템
#### 수정 권한 검증 및 처리
```java
@Transactional
public PostResponseDto updatePost(Long postId, PostStatus status, PostType postType, 
    String title, String content, Long userId, Long gymId) {
    
    Post post = postRepository.findByIdOrElseThrow(postId);
    User findUser = userRepository.findByIdOrElseThrow(userId);
    Gym gym = gymRepository.findByIdOrElseThrow(gymId);
    
    // 작성자 본인 확인
    if (!findUser.getId().equals(post.getUser().getId())) {
        throw new BaseException(ExceptionCode.POST_NOT_AUTHOR);
    }
    
    // 공지사항 권한 재확인
    if (postType == PostType.NOTICE && findUser.getUserRole() != UserRole.OWNER) {
        throw new BaseException(ExceptionCode.NOTICE_ONLY_OWNER);
    }
    
    post.update(status, postType, title, content);
    
    return PostResponseDto.of(
        postId, post.getPostStatus(), post.getPostType(),
        post.getTitle(), post.getContent(), post.getUser().getId(),
        post.getGym().getId(), post.getCreatedAt(), post.getUpdatedAt()
    );
}
```

## 좋아요 시스템

### 좋아요 타입
| 타입 | 대상 | 동작 | 제한 |
|------|------|------|------|
| **GYM** | 헬스장 | 좋아요/취소 토글 | 사용자당 1개 |
| **POST** | 게시글 | 좋아요/취소 토글 | 사용자당 1개 |

### 좋아요 처리 로직
#### 토글 방식 좋아요
```java
@Transactional
public void postGymLike(Long userId, Long gymId) {
    User user = userRepository.findByIdOrElseThrow(userId);
    Optional<Like> likeOptional = likeRepository.findByUserAndTargetId(user, gymId);
    
    if (likeOptional.isEmpty()) {
        // 좋아요 생성
        Like like = Like.of(user, LikeType.GYM, gymId);
        likeRepository.save(like);
    } else {
        // 좋아요 취소
        likeRepository.delete(likeOptional.get());
    }
}
```

#### 좋아요 엔티티 구조
```java
@Entity(name = "likes")
public class Like extends BaseEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private LikeType likeType;  // GYM 또는 POST
    
    @Column(nullable = false)
    private Long targetId;      // 좋아요 대상 ID
}
```

## API 명세

### 채팅 관리
| Method | Endpoint                              | 설명                | 권한 |
|--------|---------------------------------------|---------------------|------|
| POST   | /ws/chatRooms                        | 채팅방 생성         | USER |
| GET    | /ws/chatRooms                        | 채팅방 목록 조회    | USER |
| GET    | /ws/chatRooms/{chatRoomId}           | 채팅방 단건 조회    | USER |
| GET    | /ws/chatRooms/{chatRoomId}/messages  | 채팅 메시지 조회    | USER |

### WebSocket 메시징
| Destination              | 설명           | 메시지 타입 |
|--------------------------|----------------|-------------|
| /app/chat.sendMessage    | 메시지 전송    | CHAT        |
| /app/chat.addUser        | 채팅방 입장    | JOIN        |
| /app/chat.leaveUser      | 채팅방 퇴장    | LEAVE       |

### 게시글 관리
| Method | Endpoint                                | 설명              | 권한         |
|--------|-----------------------------------------|-------------------|--------------|
| POST   | /gyms/{gymId}/posts                    | 게시글 작성       | USER         |
| GET    | /gyms/{gymId}/general-posts            | 일반 게시글 조회  | USER         |
| GET    | /gyms/{gymId}/notice-posts             | 공지사항 조회     | USER         |
| GET    | /gyms/{gymId}/posts/{postId}           | 게시글 단건 조회  | USER         |
| PATCH  | /gyms/{gymId}/posts/{postId}           | 게시글 수정       | USER (본인)  |
| PATCH  | /gyms/{gymId}/posts/{postId}/photo     | 게시글 이미지 수정| USER (본인)  |

### 좋아요 관리
| Method | Endpoint                    | 설명           | 권한 |
|--------|-----------------------------|----------------|------|
| POST   | /likes/gyms/{gymId}         | 헬스장 좋아요  | USER |
| POST   | /likes/posts/{postId}       | 게시글 좋아요  | USER |

## 요청/응답 예시

### 채팅방 생성 요청
```json
POST /ws/chatRooms?userId=123&gymId=456
```

### 채팅방 생성 응답
```json
{
  "statusCode": 201,
  "message": "채팅방이 성공적으로 생성되었습니다.",
  "data": {
    "chatRoomId": 789,
    "userId": 123,
    "gymId": 456,
    "lastMessage": null,
    "lastMessageTime": null
  }
}
```

### 실시간 메시지 전송 (WebSocket)
```json
{
  "senderId": 123,
  "receiverId": 456,
  "senderType": "USER",
  "message": "안녕하세요! PT 문의드리고 싶습니다."
}
```

### 게시글 작성 요청
```json
{
  "status": "ACTIVE",
  "postType": "GENERAL",
  "postImage": [
    "https://s3.amazonaws.com/fitpass/images/post1.jpg",
    "https://s3.amazonaws.com/fitpass/images/post2.jpg"
  ],
  "title": "오늘 운동 루틴 공유",
  "content": "오늘 했던 운동 루틴을 공유합니다..."
}
```

### 게시글 작성 응답
```json
{
  "statusCode": 201,
  "message": "게시글이 성공적으로 작성되었습니다.",
  "data": {
    "postId": 101,
    "postStatus": "ACTIVE",
    "postType": "GENERAL",
    "title": "오늘 운동 루틴 공유",
    "content": "오늘 했던 운동 루틴을 공유합니다...",
    "userId": 123,
    "gymId": 456,
    "createdAt": "2025-07-02T14:30:00",
    "updatedAt": "2025-07-02T14:30:00"
  }
}
```

### 페이징된 게시글 조회 응답
```json
{
  "statusCode": 200,
  "message": "일반 게시글 조회가 완료되었습니다.",
  "data": {
    "content": [
      {
        "postId": 101,
        "postStatus": "ACTIVE",
        "postType": "GENERAL",
        "title": "오늘 운동 루틴 공유",
        "content": "오늘 했던 운동 루틴을 공유합니다...",
        "userId": 123,
        "gymId": 456,
        "createdAt": "2025-07-02T14:30:00",
        "updatedAt": "2025-07-02T14:30:00"
      }
    ],
    "pageable": {
      "pageNumber": 0,
      "pageSize": 20,
      "sort": {
        "empty": false,
        "sorted": true,
        "unsorted": false
      }
    },
    "totalElements": 25,
    "totalPages": 2,
    "last": false,
    "size": 20,
    "first": true,
    "numberOfElements": 20
  }
}
```

## 비즈니스 규칙

### 채팅 정책
- **채팅방 생성**: 사용자-헬스장 쌍당 1개만 생성
- **메시지 보관**: 모든 메시지 영구 보관
- **실시간 전송**: WebSocket 연결 시에만 실시간 수신
- **오프라인 메시지**: 연결 재설정 시 미읽은 메시지 전송

### 게시글 정책
- **공지사항 권한**: OWNER 역할만 작성 가능
- **일반 게시글**: 모든 사용자 작성 가능
- **이미지 제한**: 게시글당 최대 10개 이미지
- **수정 권한**: 작성자 본인만 수정 가능
- **삭제 방식**: 논리 삭제 (DELETED 상태로 변경)

### 좋아요 정책
- **중복 방지**: 동일 사용자는 같은 대상에 1개만 좋아요
- **토글 방식**: 재클릭 시 좋아요 취소
- **익명성**: 좋아요 누른 사용자 목록 비공개
- **집계**: 총 좋아요 수만 표시

## 보안 및 권한

### 접근 제어
- **채팅방 접근**: 관련 당사자만 접근 가능
- **게시글 수정**: 작성자 본인 확인 필수
- **공지사항**: OWNER 권한 검증
- **이미지 업로드**: 인증된 사용자만 가능

### 데이터 보호
- **메시지 암호화**: 전송 중 HTTPS 암호화
- **이미지 보안**: S3 접근 권한 제어
- **개인정보**: 채팅 내 개인정보 필터링 권장

### WebSocket 보안
- **Origin 검증**: 허용된 도메인만 WebSocket 연결
- **세션 관리**: 사용자 세션 상태 추적
- **연결 제한**: 동일 사용자 다중 연결 관리

## 성능 최적화

### 채팅 성능
- **메시지 페이징**: 대화 내역 페이징 처리
- **연결 풀링**: WebSocket 연결 효율적 관리
- **메시지 큐**: 대용량 메시지 처리를 위한 큐 시스템

### 게시글 성능
- **이미지 CDN**: S3 + CloudFront로 이미지 최적화
- **페이징 최적화**: 인덱스 기반 효율적 페이징
- **캐싱**: 인기 게시글 Redis 캐싱