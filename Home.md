
# 백엔드 코딩 컨벤션

## 소개

이 문서는 백엔드 개발팀의 코딩 컨벤션을 정의합니다. 일관된 코드 스타일과 구조를 통해 코드의 가독성을 높이고 유지보수를 용이하게 하는 것이 목적입니다. 컨벤션은 개발 프로세스를 간소화하고 팀 협업을 향상시키는 데 중요한 역할을 합니다.

## 주요 컨벤션 영역

- **아키텍처 설계**: 계층형 구조와 도메인 주도 설계(DDD) 패턴 적용, Spring의 계층별 컴포넌트 분리, 의존선 주입 방법, Spring Bean 설정 관리

- **코드 스타일**: 명명 규칙, 코드 포맷팅, 주석 작성법, Lombok 활용 방안, 빈 생성 및 주입 패턴, 예외 처리 방식

- **데이터베이스 설계**: 엔티티 설계 원칙, JPA 연관관계 매핑 규칙, 지연 로딩(Lazy Loading) 전략, 값 객체(Embedded) 활용, 인덱스 설계 원칙

- **쿼리 최적화**: JPQL 작성 규칙, QueryDSL 활용 방법, N+1 문제 해결 전략, Fetch Join 사용 기준, 페이징 처리 표준화

- **트랜잭션 관리**: @Transactional 사용 규칙, 전파 속성 정의, readOnly 최적화, 격리 수준 설정 기준, 낙관적/비관적 락 사용 지침

- **API 설계**: RESTful API 설계 원칙, 버전 관리, 문서화(Swagger/Spring REST Docs), DTO 설계 원칙, 응답 형식 표준화(@RestControllerAdvice 활용)

- **보안 가이드라인**: Spring Security 구성, 인증/인가 구현, 민감 정보 처리, CSRF/XSS 대응 방안, OAuth2 구현 패턴

- **테스트 전략**: TDD 방법론, JUnit5 활용, Spring Boot Test 구성, @DataJpaTest/@WebMvcTest 사용법, Mock 객체 활용 방안

- **성능 최적화**: JPA 쿼리 최적화, 캐싱 전략(Spring Cache), 비동기 처리 방법(CompletableFuture, @Async), 벌크 연산 활용 기준

- **로깅 및 모니터링**: 로깅 표준(SLF4J+Logback), 로그 레벨 사용 규칙, Spring AOP를 활용한 모니터링, Actuator 활용 방안

## 참조 문서

자세한 내용은 다음 Repository를 참조하세요:

- https://github.com/pluxity/Convention

## 컨벤션 준수의 중요성

일관된 컨벤션 준수는 다음과 같은 이점을 제공합니다:

- 코드 품질 향상
- 개발자 온보딩 시간 단축
- 코드 리뷰 효율성 증가
- 버그 발생 가능성 감소
- 유지보수 비용 절감

모든 팀원은 이 컨벤션을 숙지하고 따르는 것이 권장됩니다. 컨벤션에 대한 질문이나 제안이 있을 경우 discussion을 올려주세요.
