## Hibernate Interceptor
Hibernate Interceptor란 Hibernate가 엔티티를 로드하거나 저장하거나 변경 사항을 `flush()`했을 때 사용자의 코드를 호출하는 인터페이스이다.

1. `repository.findById()` 호출
2. Hibernate가 SQL mapper
3. Hibernate가 `inspect()` 메서드를 StatementInspector로 보냄
4. StatementInspector에서 inspect() 메서드에 담긴 SQL을 그대로 반환하거나, API 경로가 붙은 주석을 반환
5. Hibernate가 반환된 SQL을 JDBC로 실행
6. DB가 쿼리 결과 Hibernate로 반환
7. Hibernate가 조회한 값으로 결과를 초기화 하기 전에 `Interceptor.onLoad()` 호출
8. `Interceptor.onLoad()` 콜백이 끝나면 repository의 객체를 채운다.
9. repository 결과 반환

## Query 통계는 어떻게 볼까?

>- hibernate intercept - comment(api path로 장애 파악), select query type

**select query type**: 
- SQL의 종류를 구분해서 SELECT 조회 쿼리를 따로 볼 수 있다.

예를 들어 GET /api/users를 한 번 호출했는데 SELECT가 11번 실행됐다면, 사용자 목록을 조회하는 쿼리 1번과 각 사용자의 연관 데이터를 조회하는 쿼리 10번이 나간 건지 살펴볼 수 있다. 이런 방법으로 N+1 문제를 찾는 데 쓸 수 있다.

## DB가 죽는다면?

>- 이중화 운영, 어떻게 복구되는지까지 이해

### 이중화 운영이란?
이중화 운영은 시스템의 핵심 구성 요소를 두 개 이상 마련하는 것이다. 하나에 장애가 나면 다른 구성 요소가 그 역할을 이어받도록 운영하는 방식이고, 장애가 발생해도 서비스를 계속 제공하거나 중단 시간을 줄이는 것이다.

### Primary - Replica 방식

**Primary**
- `INSERT`, `UPDATE`, `DELETE` 와 같은 write 방식을 사용한다.

**Replica**
- Primary를 복제한 DB이다. 주로 `SELECT`방식을 사용해서 DB 간에 부하를 줄인다.

**주의**
- 결제 시스템 경우 최신 데이터를 바로 반환해줘야 하기 때문에 Primry에서 `SELECT`를 써야할 수도 있다.

### 장애 운용 방식
누가 장애를 감지할지, 누가 Replica를 승격할지, 앱을 새 Primary에 어떻게 연결할지 미리 정해두고 장애 전환을 설정할 수 있다.

`DataSourceConfig`와 `ReplicationRoutingDataSource` 파일을 구성하고, `application.yml`에서 primary와 replica DB를 구성해놓으면 `@Transactional(readOnly = true)`시에 알아서 replica DB에 조회 쿼리가 간다.
