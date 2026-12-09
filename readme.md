# 🌱 Spring Boot 웹 개발 학습 기록

> 학번 **20250642** · 수강 기간 **2026.09 ~ 2026.12**
>
> 회원 · 권한 · 게시판 · 파일 업로드 · 실시간 알림 · 선착순 신청
>
> 한 학기 동안 하나의 Spring Boot 프로젝트를 직접 키워 가며 배운 내용을 정리한 기록
>
> Claude Code가 내용, 형식을 md파일에 맞게 다듬었습니다.

<br>

## 📑 목차

1. [주차별 학습 기록](#-주차별-학습-기록)
2. [프로젝트 구조](#-프로젝트-구조)

<br>

## 📚 주차별 학습 기록

| 주차 | 주제 | 핵심 키워드 |
|:---:|---|---|
| 2 | [개발환경 설정](#2주차--개발환경-설정과-첫-페이지) | Spring Boot, Controller, Thymeleaf |
| 3 | [포트폴리오 페이지](#3주차--포트폴리오-페이지-제작) | 정적 리소스, Bootstrap 템플릿 |
| 4 | [데이터베이스 연동](#4주차--데이터베이스-연동) | JPA, Entity, Repository, Service |
| 5 | [로그인 · 회원가입](#5주차--로그인--회원가입) | Spring Security, BCrypt |
| 6 | [권한 접근 제어](#6주차--권한role-접근-제어) | ROLE, `@PreAuthorize`, `sec:authorize` |
| 7 | [회원 관리 REST API](#7주차--회원-관리-rest-api) | REST, JSON, DTO, HTTP Method |
| 8 | 중간고사 | — |
| 9 | [게시판 CRUD](#9주차--게시판-crud와-본인-확인) | CRUD, 작성자 본인 확인 |
| 10 | [페이징 · 댓글 · 조회수](#10주차--페이징--검색--댓글--조회수) | `Pageable`, JPQL, 연관관계 |
| 11 | [파일 업로드 · 신청 바구니](#11주차--파일-업로드--신청-바구니--트랜잭션) | `MultipartFile`, `@Transactional` |
| 12 | [실시간 알림](#12주차--웹소켓과-실시간-알림) | WebSocket, STOMP, `@TransactionalEventListener` |
| 13 | [동시성 제어](#13주차--동시성-제어와-선착순-신청) | 비관적 락, `SELECT ... FOR UPDATE` |

---

### 2주차 · 개발환경 설정과 첫 페이지

**📖 배운 개념**
- Spring Boot 프로젝트 생성과 내장 톰캣 서버 실행 흐름
- `@Controller` → 메서드 → 뷰 이름 반환 → `templates/*.html` 렌더링으로 이어지는 MVC 기본 구조
- Git / GitHub 에 프로젝트 올리기

**🔨 구현한 내용**
- `index.html` 실행 및 수정, `hello.html` 을 만들어 `index.html` 과 연결

**💻 핵심 코드** — [DemoController.java](src/main/java/com/example/demo/controller/DemoController.java)
```java
@GetMapping("/hello") // 전송 방식 GET
public String hello(Model model) {
    ...
    return "hello"; // templates/hello.html
}
```

---

### 3주차 · 포트폴리오 페이지 제작

**📖 배운 개념**
- `static/` 폴더의 CSS · JS · 이미지가 URL 로 바로 제공되는 정적 리소스 구조
- Bootstrap 템플릿을 가져와 내 콘텐츠로 바꾸는 방법

**🔨 구현한 내용**
- 포트폴리오 메인 페이지 제작, 프로필 사진 변경

---

### 4주차 · 데이터베이스 연동

**📖 배운 개념**
- `application.properties` 로 MySQL 접속 정보와 JPA 옵션(`ddl-auto=update`) 설정
- **Entity → Repository → Service → Controller** 로 나누는 계층 구조와 각 계층의 역할
- `JpaRepository` 를 상속하기만 하면 `save`, `findAll`, `findById`, `delete` 가 생기는 원리

**🔨 구현한 내용**
- `TestDB` 엔티티를 만들고 DB 데이터를 `/testdb` 화면에 출력

**💻 핵심 코드** — [TestRepository.java](src/main/java/com/example/demo/model/repository/TestRepository.java), [TestService.java](src/main/java/com/example/demo/model/service/TestService.java)

---

### 5주차 · 로그인 · 회원가입

**📖 배운 개념**
- Spring Security 의 `SecurityFilterChain` 으로 로그인 · 로그아웃 처리를 맡기는 방법
- 비밀번호를 평문이 아닌 **BCrypt 해시(60자)** 로 저장해야 하는 이유
- 폼 입력을 받는 DTO(`MemberForm`)와 DB 에 저장되는 Entity(`Member`)의 분리

**🔨 구현한 내용**
- 회원가입 · 로그인 · 로그아웃 화면과 처리

**💻 핵심 코드** — [SecurityConfig.java](src/main/java/com/example/demo/config/SecurityConfig.java)
```java
@Bean // 비밀번호 암호화 객체 등록 (BCrypt 해시)
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

---

### 6주차 · 권한(ROLE) 접근 제어

**📖 배운 개념**
- `USER` / `MANAGER` / `ADMIN` 권한에 따라 URL 접근을 나누는 `hasRole()`
- URL 잠금(1차)과 서비스 메서드 잠금 `@PreAuthorize`(2차)를 함께 거는 이중 방어
- 화면에서 권한별로 요소를 보여주고 숨기는 `sec:authorize`
- 권한이 없을 때 보여줄 403 에러 페이지

**🔨 구현한 내용**
- `/admin/**` 관리자 페이지 분리, 권한 배지, 마이페이지, 403 페이지

**💻 핵심 코드** — [MemberService.java](src/main/java/com/example/demo/model/service/MemberService.java)
```java
@PreAuthorize("hasRole('ADMIN')") // 관리자만 실행 가능 (2차 잠금)
public Member changeRole(Long id, String role) { ... }
```

---

### 7주차 · 회원 관리 REST API

**📖 배운 개념**
- 화면(HTML)을 돌려주는 `@Controller` 와 데이터(JSON)를 돌려주는 `@RestController` 의 차이
- 하나의 주소에서 **HTTP 메서드(GET · POST · PATCH · DELETE)** 로 할 일을 구분하는 REST 설계
- 비밀번호 같은 민감 정보를 빼고 응답하기 위한 응답 DTO(`MemberResponse`)
- `fetch()` 로 API 를 호출해 화면을 갱신하는 방법

**🔨 구현한 내용**

| Method | URL | 설명 |
|---|---|---|
| GET | `/api/me` | 내 정보 |
| GET | `/api/admin/members/{id}` | 회원 1명 조회 |
| PATCH | `/api/admin/members/{id}/role` | 권한 변경 |
| DELETE | `/api/admin/members/{id}` | 회원 삭제 |

**💻 핵심 코드** — [AdminApiController.java](src/main/java/com/example/demo/controller/AdminApiController.java), [members-api.html](src/main/resources/templates/admin/members-api.html)

---

### 9주차 · 게시판 CRUD와 본인 확인

**📖 배운 개념**
- 글 작성 · 조회 · 수정 · 삭제(CRUD)의 URL 설계
- 화면에서 버튼을 숨기는 것만으로는 부족하고, **서버에서도 작성자 본인인지 다시 확인**해야 하는 이유
- 존재하지 않는 글에 대한 404 처리

**🔨 구현한 내용**
- `/board` 목록 · 상세 · 작성 · 수정 · 삭제, 작성자 또는 관리자만 수정/삭제 가능

**💻 핵심 코드** — [BoardController.java](src/main/java/com/example/demo/controller/BoardController.java), [PostService.java](src/main/java/com/example/demo/model/service/PostService.java)

---

### 10주차 · 페이징 · 검색 · 댓글 · 조회수

**📖 배운 개념**
- `Pageable` / `Page<T>` 로 목록을 나눠 가져오는 페이징
- `@Query` 로 직접 작성하는 JPQL 검색 쿼리
- 게시글–댓글의 **1:N 연관관계**와 URL 계층 구조(`/board/{postId}/comments`)

**🔨 구현한 내용**
- 페이지 이동, 제목·내용 검색, 댓글 작성/삭제, 댓글 수와 조회수 표시

**💻 핵심 코드** — [PostRepository.java](src/main/java/com/example/demo/model/repository/PostRepository.java)
```java
@Query("SELECT p FROM Post p WHERE p.title LIKE %:keyword% OR p.content LIKE %:keyword%")
Page<Post> search(@Param("keyword") String keyword, Pageable pageable);
```

---

### 11주차 · 파일 업로드 · 신청 바구니 · 트랜잭션

**📖 배운 개념**
- `MultipartFile` 로 파일을 받고, `static/` 이 아닌 별도 `uploads/` 폴더에 저장하는 이유
- 업로드 용량 제한(5MB)과 초과 시 413 에러 페이지
- 세션에 담아 두는 신청 바구니
- **`@Transactional`** : 여러 건을 신청할 때 하나라도 실패하면 전부 취소(롤백)

**🔨 구현한 내용**
- 모집글 포스터 업로드, 바구니 담기/빼기, 신청 확정

**💻 핵심 코드** — [FileStore.java](src/main/java/com/example/demo/model/service/FileStore.java), [EnrollmentService.java](src/main/java/com/example/demo/model/service/EnrollmentService.java)
```java
@Transactional // 하나라도 실패하면 모두 취소 (롤백)
public int confirm(String username, Collection<Long> postIds) { ... }
```

---

### 12주차 · 웹소켓과 실시간 알림

**📖 배운 개념**
- 요청해야만 응답하는 HTTP 와 달리, 서버가 먼저 보낼 수 있는 **WebSocket**
- STOMP 의 구독 주소 구분 : `/topic` = 여러 명에게, `/queue` = 한 사람에게
- **`@TransactionalEventListener`** : DB 커밋이 성공한 뒤에만 알림을 보내야 하는 이유 (롤백됐는데 알림이 가면 안 된다)

**🔨 구현한 내용**
- 신청 시 남은 자리 수를 모든 접속자에게 실시간 반영, 개인 알림 전송

**💻 핵심 코드** — [WebSocketConfig.java](src/main/java/com/example/demo/config/WebSocketConfig.java), [RealtimeNotifier.java](src/main/java/com/example/demo/model/service/RealtimeNotifier.java)
```java
@TransactionalEventListener // 기본 = AFTER_COMMIT : 커밋이 성공했을 때만 전송
public void sendSeats(SeatMessage message) {
    messagingTemplate.convertAndSend("/topic/seats", message);
}
```

---

### 13주차 · 동시성 제어와 선착순 신청

**📖 배운 개념**
- 여러 사람이 동시에 마지막 자리를 신청할 때 생기는 **경쟁 상태(Race Condition)** 와 정원 초과 문제
- **비관적 락** `PESSIMISTIC_WRITE` = `SELECT ... FOR UPDATE` : 먼저 잡은 트랜잭션이 끝날 때까지 다른 요청은 기다린다
- API 는 화면을 거치지 않으므로 **서버에서 모든 조건을 다시 검사**해야 한다

**🔨 구현한 내용**
- 선착순 신청 및 동시 요청 테스트 페이지(`rush.html`)

**💻 핵심 코드** — [PostRepository.java](src/main/java/com/example/demo/model/repository/PostRepository.java)
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM Post p WHERE p.id = :id")
Optional<Post> findByIdForUpdate(@Param("id") Long id);
```

<br>

## 📂 프로젝트 구조

```
src/main/java/com/example/demo
├── config/          # 설정 : Security, WebSocket, 업로드 경로
├── controller/      # 요청을 받아 서비스 호출 → 화면 또는 JSON 응답
└── model/
    ├── domain/      # Entity : DB 테이블과 연결되는 클래스 (Member, Post, Comment, Enrollment)
    ├── dto/         # 요청/응답 전용 객체 (MemberForm, PostForm, MemberResponse ...)
    ├── repository/  # DB 접근 (JpaRepository)
    └── service/     # 비즈니스 로직, 트랜잭션, 권한 검사

src/main/resources
├── templates/       # Thymeleaf 화면 (board, admin, error ...)
├── static/          # CSS, JS, 이미지
└── application.properties
```
