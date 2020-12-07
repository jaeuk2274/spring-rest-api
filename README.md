# spring-rest-api

Spring Boot 기반의 REST API 설계(Self-Descriptive Message, HATEOAS), Spring REST Docs 문서 자동화, OAuth2 인증·인가 및 테스트 주도 개발(TDD) 실습 저장소입니다.

## Environment

- Java 11 / Maven
- Spring Boot 2.2.4 (`spring-boot-starter-web`, `data-jpa`, `hateoas`)
- Spring Security OAuth2 (`spring-security-oauth2-autoconfigure` 2.1.0)
- Spring REST Docs (`spring-restdocs-mockmvc`, `asciidoctor-maven-plugin`)
- PostgreSQL (local runtime) / H2 in-memory DB (`test` profile)
- ModelMapper, Lombok, JUnit 5, JUnitParams

## API Endpoints

모든 응답은 `application/hal+json` 미디어 타입을 사용하며, 응답 본문에 상태 전이 링크(`_links`)와 문서 프로파일 링크(`profile`)를 포함합니다.

| Method | URI | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api` | Public | 루트 엔트리포인트 (`events` 링크 반환) |
| `POST` | `/api/events` | Bearer Token | 이벤트 생성 (`201 Created`, `Location` 헤더 및 `self`/`query-events`/`update-event` 링크 반환) |
| `GET` | `/api/events` | Public (인증 시 `create-event` 링크 추가) | 이벤트 목록 페이징 조회 (`PagedResourcesAssembler`) |
| `GET` | `/api/events/{id}` | Public (작성자 일치 시 `update-event` 링크 추가) | 이벤트 단건 조회 |
| `PUT` | `/api/events/{id}` | Bearer Token (작성자 검증) | 이벤트 수정 |

## Implementation Notes

- **HATEOAS & Self-Descriptive Message**
  - `EventResource`와 `PagedResourcesAssembler`로 리소스별 링크를 조합하고, `profile` 링크를 통해 REST Docs 문서 섹션과 연결했습니다.
  - `ErrorsResource` 및 `ErrorsSerializer`로 유효성 검증 오류 응답을 일관된 JSON 구조와 인덱스 링크로 직렬화합니다.
- **Input Validation & Deserialization**
  - `spring.jackson.deserialization.fail-on-unknown-properties=true` 설정으로 정의되지 않은 요청 필드를 차단합니다.
  - `@Valid` 바인딩 검증과 별도로 `EventValidator`에서 가격 범위·종료일시 역전 등 도메인 제약 조건을 검증합니다.
- **OAuth2 인증·인가 및 직렬화 분리**
  - `AuthServerConfig`와 `ResourceServerConfig`로 토큰 발급 및 리소스 접근 제어를 구성하고, `AppProperties`로 초기 계정·클라이언트 설정을 바인딩합니다.
  - `@CurrentUser` 커스텀 어노테이션으로 인증 주체(`AccountAdapter`)에서 `Account` 엔티티를 컨트롤러 파라미터로 바로 주입받으며, `AccountSerializer`로 응답에는 작성자 `id`만 노출합니다.
- **TDD & Spring REST Docs**
  - `BaseTest`에 `@SpringBootTest`, `@AutoConfigureMockMvc`, `@AutoConfigureRestDocs`, `@ActiveProfiles("test")`를 공통화하고, `EventControllerTest`·`AuthServerConfigTest`·`IndexControllerTest`·`AccountServiceTest`·`EventTest`를 작성했습니다.
  - 테스트 통과 시 생성되는 스니펫과 `src/main/asciidoc/index.adoc`을 Asciidoctor로 빌드해 `/static/docs/index.html`로 패키징합니다.

## Build & Test

```bash
# 테스트 실행 (H2 인메모리 DB 기반, REST Docs 스니펫 생성)
./mvnw test

# 문서 생성 포함 패키징 (target/generated-docs -> static/docs 복사)
./mvnw package
```

## Notes

- [`study.md`](./study.md): Spring Security 필터·메서드 시큐리티 메모
- [`script.md`](./script.md): 로컬 PostgreSQL Docker 실행 및 조회 커맨드 메모
