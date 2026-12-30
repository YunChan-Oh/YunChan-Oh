# 오윤찬 · Backend Developer

**문제의 원인을 끝까지 찾고, 같은 문제가 다시 생길 곳까지 고치는 백엔드 개발자입니다.**

B2B HR SaaS 「CLAP」에서 1년 3개월간 7개 피처의 서버를 맡아 설계부터 출시 후 운영까지 진행했습니다.
맡은 기능 외에도 팀에 필요한 개선안을 직접 준비해 발표했고, 장애 리포트 작성을 AI 에이전트로 자동화해 서버팀의 공통 스킬로 만들었습니다.
서버 온콜을 7주간 맡아 CSM 등 다른 부서와 소통하며 고객사 이슈에도 대응했습니다.

## 실무 경험

### 디웨일 「CLAP」 · 백엔드 개발자 (2025.08 – 2026.11)

- **설문 도메인 개발**: 1:1 만족도 설문 서버를 처음부터 설계하고 개발했습니다. (엔티티 14개, PR 92건)
- **락 제거**: 설문을 제출할 때마다 걸리던 비관적 락을 없애고, 완료 확인은 5분 주기 배치로 옮겼습니다.
- **데드락 재시도**: 데드락이 발생해도 재시도가 동작하지 않던 문제를 해결했습니다. 재시도가 트랜잭션 안에서 실행되고 있었고, 지정한 예외 타입도 실제와 달랐습니다.
- **N+1 제거**: 평가 그룹마다 2번씩 나가던 쿼리를 전체 2번으로 줄였습니다.
- **변경 이력 누락 수정**: 구성원을 생성하거나 상태를 변경하는 코드 17곳을 모두 확인해, 이력이 남지 않던 부분을 수정했습니다.

## 오픈소스 · 프로젝트

- **[graphql-spring-handler-method](https://github.com/graphql-spring/graphql-spring-handler-method)** · Maven Central 배포

  Spring MVC처럼 GraphQL 인터셉터에서도 컨트롤러 메서드의 어노테이션을 읽을 수 있게 해 주는 라이브러리입니다.
- **[dirtychecking-mongo-spring](https://github.com/dirtychecking-mongo/dirtychecking-mongo-spring)** · Maven Central 배포

  Spring Data MongoDB에서도 JPA처럼 `save()`를 호출하지 않아도 변경 내용이 저장되게 해 주는 라이브러리입니다.
- **[SPACE-SERVER](https://github.com/SPACE-FOR-SPACE/SPACE-SERVER)** · PM, 백엔드, 인프라

  초등 사고력 교육 플랫폼의 서버입니다. Blue/Green 무중단 배포를 구축하고 LLM의 비정상 응답 문제를 해결했습니다.

## 연락처

oyunchan9@gmail.com · [LinkedIn](https://www.linkedin.com/in/%EC%9C%A4%EC%B0%AC-%EC%98%A4-552571319/)
