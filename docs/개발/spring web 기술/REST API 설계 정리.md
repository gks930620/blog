# REST API 설계 정리 (REST API Design Rulebook 현대판)

『REST API Design Rulebook』(Mark Massé, 2011)의 규칙 중 **지금도 유효한 것만** 골라서
Spring Boot REST API + React 웹 + 모바일 앱 + Swagger(springdoc-openapi) 환경 기준으로 재정리.

책에서 버린 내용과 이유는 문서 맨 아래에 정리.

---

## 1. URI 설계 규칙 (지금도 그대로 유효)

URI는 리소스(명사)를 표현하고, 행위(동사)는 HTTP 메서드로 표현한다. 이게 전부의 기본.

### 형식 규칙
| 규칙 | O | X |
| --- | --- | --- |
| 소문자 사용 | `/user-profiles` | `/User-Profiles` |
| 단어 구분은 하이픈 | `/chat-rooms` | `/chat_rooms`, `/chatRooms` |
| 마지막 슬래시 금지 | `/users/1` | `/users/1/` |
| 확장자 금지 | `/users/1` | `/users/1.json` |
| 계층 관계는 `/` | `/chat-rooms/5/messages` | — |

- 확장자 대신 `Accept` 헤더로 포맷 협상. (실무에선 어차피 JSON 고정이 대부분)
- URI에 CRUD 동사 금지: `/getUsers`, `/users/delete` ❌ → `GET /users`, `DELETE /users/1`

### 리소스 원형 4가지 (책에서 제일 써먹기 좋은 개념)
URI 이름 지을 때 "이건 넷 중 뭐지?"부터 정하면 이름이 자동으로 정해진다.

| 원형 | 설명 | 이름 규칙 | 예시 |
| --- | --- | --- | --- |
| **document** | 단일 리소스 (한 건) | 단수 명사 or ID | `/users/1`, `/users/1/profile` |
| **collection** | 서버가 관리하는 목록. 서버가 ID 생성 | **복수 명사** | `/users`, `/chat-rooms` |
| **store** | 클라이언트가 관리하는 저장소. 클라이언트가 ID(키) 지정 | 복수 명사 | `PUT /users/1/favorites/song-123` |
| **controller** | CRUD로 표현 안 되는 절차/행위 | **동사** (예외적으로 허용) | `POST /users/1/password-reset`, `POST /orders/3/cancel` |

- 실무에서 대부분은 collection + document.
- "URI에 동사 쓰면 안 된다"의 유일한 예외가 controller. 억지로 명사화(`/cancellation`)하지 말고 마지막 세그먼트에 동사 쓰고 POST로 호출.

### 쿼리스트링 용도
필터링·검색·정렬·페이징은 path가 아니라 쿼리로.

```
GET /orders?status=SHIPPED&sort=createdAt,desc&page=0&size=20
```

- Spring에서는 `Pageable` 파라미터 받으면 page/size/sort 자동 바인딩.
- 페이징 방식: 관리자 화면 등은 offset(page/size)으로 충분. 앱의 무한스크롤은 커서 기반(`?cursor=xxx&size=20`)이 유리 (offset 깊어질수록 느려짐 + 스크롤 중 데이터 추가되면 중복/누락 발생).

---

## 2. HTTP 메서드

### 의미와 멱등성
| 메서드 | 용도 | 멱등 | Spring |
| --- | --- | --- | --- |
| GET | 조회. **절대 상태 변경 금지** | O | `@GetMapping` |
| POST | collection에 생성 / controller 실행 | X | `@PostMapping` |
| PUT | **전체 교체** (store에선 생성도) | O | `@PutMapping` |
| PATCH | **부분 수정** (책엔 없음, 현대 표준) | 설계에 따라 | `@PatchMapping` |
| DELETE | 삭제 | O | `@DeleteMapping` |

- 멱등 = 같은 요청을 여러 번 보내도 결과가 같음. 앱 환경에서 특히 중요 — 네트워크 불안정으로 클라이언트가 재시도할 때 멱등한 API는 안전하게 재시도 가능.
- **터널링 금지**: 모든 요청을 POST 하나로 처리하거나(`POST /api?method=deleteUser`), GET으로 상태를 바꾸는 것(`GET /users/1/delete`) 금지. GET은 캐시·프리페치 대상이라 조회 외 용도로 쓰면 사고 남.
- 책은 "수정은 PUT"이었지만, 현대엔 부분 수정은 PATCH, 전체 교체만 PUT. 실무에선 수정 API를 PATCH로 통일하는 팀도 많음 — 팀 내 일관성이 더 중요.

---

## 3. 상태 코드

프론트(React/앱)가 분기 처리하는 근거이므로 대충 200/500 두 개만 쓰지 말 것.

### 성공
| 코드 | 의미 | 언제 |
| --- | --- | --- |
| 200 OK | 성공 | 조회, 수정 성공 |
| 201 Created | 생성됨 | POST 생성 성공. **Location 헤더에 새 리소스 URI 포함** |
| 202 Accepted | 접수됨 | 비동기 처리 시작 (배치, 긴 작업) |
| 204 No Content | 성공, 본문 없음 | DELETE 성공 등 |

```java
@PostMapping("/users")
public ResponseEntity<UserResponse> create(@RequestBody @Valid UserCreateRequest req) {
    UserResponse user = userService.create(req);
    URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}").buildAndExpand(user.id()).toUri();
    return ResponseEntity.created(location).body(user);  // 201 + Location
}
```

### 클라이언트 오류 (4xx)
| 코드 | 의미 | 언제 |
| --- | --- | --- |
| 400 Bad Request | 요청 자체가 잘못됨 | 형식 오류, 유효성 실패 |
| 401 Unauthorized | **인증** 안 됨 | 토큰 없음/만료 → 프론트는 로그인 화면 or 토큰 갱신 |
| 403 Forbidden | **인가** 안 됨 | 로그인은 했지만 권한 없음 |
| 404 Not Found | 리소스 없음 | 없는 ID 조회 |
| 405 Method Not Allowed | 메서드 미지원 | `/users`에 DELETE 등 |
| 409 Conflict | 상태 충돌 | 중복 가입, 이미 취소된 주문 |
| 415 Unsupported Media Type | 본문 타입 미지원 | JSON 아닌 걸 보냄 |
| 422 Unprocessable Entity | 형식은 맞지만 의미상 처리 불가 (책엔 없음) | 400과 구분해 쓰는 팀도 있음 |
| 429 Too Many Requests | 요청 과다 (책엔 없음) | rate limit |

- 401/403 구분이 실무에서 제일 중요. 401 → 클라이언트가 재로그인/토큰 리프레시 로직 태움. 403 → 권한 안내 화면.
- 5xx는 서버 잘못. 클라이언트 잘못을 500으로 내려보내지 말 것 (앱 에러 모니터링이 오염됨).

---

## 4. 에러 응답 형식 — 통일이 핵심

책의 규칙: "에러 표현은 일관된 형식 하나로". 이건 지금 더 중요해짐 — React와 앱이 **같은 에러 파싱 코드**를 공유하려면 형식이 하나여야 한다.

현대 표준은 RFC 7807(Problem Details). Spring Boot 3부터 `ProblemDetail` 내장.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderAlreadyCanceledException.class)
    public ProblemDetail handle(OrderAlreadyCanceledException e) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.CONFLICT);
        pd.setTitle("이미 취소된 주문");
        pd.setProperty("errorCode", "ORDER_ALREADY_CANCELED");  // 프론트 분기용 코드
        return pd;
    }
}
```

- HTTP 상태 코드와 별개로 **비즈니스 에러 코드**(`errorCode`)를 본문에 넣기. 프론트는 상태 코드로 큰 분기, errorCode로 세부 분기.
- 표준 ProblemDetail 대신 자체 포맷(`{ "code": ..., "message": ... }`)을 써도 됨. 중요한 건 **전 API가 형식 하나를 쓰는 것**.
- 에러 메시지에 스택트레이스, 내부 클래스명 노출 금지 (보안 + 앱 심사).

---

## 5. 표현(Representation) — JSON 본문 규칙

| 책 규칙 | 현대 적용 |
| --- | --- |
| JSON 필드명은 lowerCamelCase | 그대로. Java 필드명이 그대로 직렬화되므로 자연스럽게 지켜짐 |
| 숫자는 문자열로 감싸지 말 것 | 그대로. 단 **금액·정밀 소수는 예외적으로 문자열** 고려 (JS `Number` 정밀도 한계) |
| 날짜는 ISO 8601 | 그대로: `2026-07-22T09:30:00Z`. 타임스탬프 숫자보다 디버깅·Swagger 문서 가독성 좋음 |
| null 필드 표현 일관성 | Jackson `@JsonInclude` 정책을 전역으로 하나 정해서 통일 |

- Entity를 그대로 응답으로 내보내지 말고 응답 DTO 분리 (내부 스키마 노출 방지 + 필드 추가/삭제 자유).
- 필드 삭제·이름 변경은 클라이언트(특히 **업데이트 강제 못 하는 배포된 앱**)를 깨뜨리는 breaking change. 추가는 안전, 삭제는 버전 업 사유.

---

## 6. 메타데이터 · 캐싱 (모바일 앱에서 특히 가치 있음)

책의 캐싱 규칙 중 살아남은 것:

- `Content-Type` 정확히: `application/json` (Spring이 자동 처리).
- **`ETag` + `If-None-Match` → 304**: 변경 안 됐으면 본문 없이 304만 응답. 모바일 데이터 절약에 유효.
  - Spring: `ShallowEtagHeaderFilter` 등록하면 응답 본문 기반 ETag 자동 생성 (단, 서버는 응답을 만들긴 하므로 절약되는 건 전송량).
- `Cache-Control`: 잘 안 변하는 리소스(코드 테이블, 설정값)는 `max-age` 주고, 민감/개인 데이터는 `no-store`.
- GET을 규칙대로 썼을 때만 이 캐싱이 공짜로 따라온다 — 메서드 터널링 금지의 실질적 이유.

---

## 7. 버전 관리

책은 미디어 타입에 버전을 넣는 방식을 다뤘지만(사장됨), 현대 실무는 **URI 버전**이 사실상 표준:

```
/api/v1/users
```

- 이유: Swagger 문서 분리 쉬움, 로그·모니터링에서 버전이 바로 보임, 클라이언트(앱) 구현 단순.
- 버전 올리는 기준: breaking change(필드 삭제/의미 변경/URI 변경)가 있을 때만. 필드 추가는 버전 유지.
- 앱 환경 주의: 웹과 달리 구버전 앱이 시장에 계속 남는다. v1을 바로 죽이지 말고 deprecation 기간 운영 + 강제 업데이트 정책과 연계.

---

## 8. 클라이언트 관심사 (React · 앱)

- **CORS**: React 개발/운영 도메인이 API와 다르면 필수. 책의 JSONP를 완전히 대체.
  ```java
  @Configuration
  public class CorsConfig implements WebMvcConfigurer {
      @Override
      public void addCorsMappings(CorsRegistry registry) {
          registry.addMapping("/api/**")
                  .allowedOrigins("https://myapp.com")
                  .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE");
      }
  }
  ```
  (네이티브 앱은 CORS 무관 — 브라우저 정책이므로.)
- **보안**: 전 구간 HTTPS + 토큰 기반 인증(JWT/OAuth2). 책도 OAuth를 권장했고 방향은 그대로, 구현만 현대화(Spring Security + JWT가 일반적).
- **부분 응답 / 화면 맞춤 응답**: 책의 partial response(`?fields=...`) 아이디어의 목적(모바일 대역폭 절약)은 유효. 다만 실무에선 fields 파라미터 파싱보다 **목록용 요약 DTO / 상세용 DTO를 분리**하는 게 단순하고 충분한 경우가 대부분.
- **N번 호출 문제**: 한 화면 그리는 데 API 5번 호출해야 하면 앱에선 체감 느림. 화면 단위 조합 API(BFF성 endpoint)를 만드는 것도 REST 원칙 위반이 아니라 controller/조회 리소스 설계의 일부.

---

## 9. Swagger (springdoc-openapi) — 책의 '발견성'을 대체하는 도구

책이 HATEOAS(응답에 링크 넣어서 API를 탐색 가능하게)로 풀려던 문제 — "클라이언트 개발자가 API를 어떻게 아는가" — 를 현대에는 **OpenAPI 문서**로 푼다.

```groovy
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.x'
// → /swagger-ui.html, /v3/api-docs
```

잘 쓰는 법:
- `@Operation(summary = "...")`, `@Schema(description = "...", example = "...")`로 설명·예시 채우기. 프론트/앱 개발자가 문서만 보고 개발 가능해야 함.
- 에러 응답도 문서화: `@ApiResponse(responseCode = "409", ...)` — 4장의 통일된 에러 형식을 스키마로 등록해두면 전 API에 재사용.
- `GroupedOpenApi`로 v1/v2, 공개/관리자 API 문서 분리.
- 운영 환경에서는 swagger-ui 비활성화 또는 인증 뒤로 (`springdoc.swagger-ui.enabled=false`).
- 이 문서의 URI·메서드·상태 코드 규칙을 지켜야 Swagger 문서도 깔끔해진다 — 규칙이 무너진 API는 문서로 만들어도 읽기 어려움.

---

## 10. 책에서 버린 내용과 이유 (2011 → 현재)

| 책 내용 | 버린 이유 |
| --- | --- |
| **WRML** (저자가 만든 리소스 모델링 언어) | 업계에서 채택 안 됨. 그 역할은 OpenAPI(Swagger)가 가져감 |
| **커스텀 미디어 타입** (`application/vnd.xxx+json`) | 실무 거의 안 씀. `application/json` + OpenAPI 스키마로 충분 |
| **미디어 타입 버전 관리** | URI 버전(`/v1`)이 사실상 표준이 됨 |
| **HATEOAS 전면 적용** (응답마다 링크 포함) | 공개 표준 API가 아닌 자사 React/앱 클라이언트 대상에선 비용 대비 이득 없음. 발견성은 Swagger로 해결 |
| **JSONP** | CORS로 완전 대체 |
| `Pragma: no-cache` 등 HTTP/1.0 헤더 | `Cache-Control`로 대체 |

---

## 요약 — 이것만 지켜도 된다

1. URI는 소문자·하이픈·복수 명사, 동사는 controller 리소스에서만.
2. 행위는 HTTP 메서드로, GET은 절대 상태 변경 금지, 재시도 대비해 멱등성 의식.
3. 상태 코드 제대로: 201+Location, 401 vs 403, 404, 409.
4. 에러 응답은 전 API가 형식 하나 (`@RestControllerAdvice` + ProblemDetail/자체 포맷 + errorCode).
5. JSON은 camelCase, 날짜는 ISO 8601, 응답은 DTO로, 필드 삭제는 breaking change.
6. 버전은 `/api/v1`, 구버전 앱 고려해서 천천히 폐기.
7. 문서는 Swagger — 설명·예시·에러 응답까지 채워서 문서만으로 개발 가능하게.
