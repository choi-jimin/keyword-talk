# DB / Storage 스터디 정리 (2)

> 토스 강의의 DB/Storage 슬라이드 중 다음 두 질문을 정리한 내용
> 4. 쿼리 통계는 어떻게 볼까?
> 5. DB가 죽는다면?

---

## 0. 강의 내용 요약

| 질문 | 슬라이드 | 강의 내용 |
|---|---|---|
| 쿼리 통계는 어떻게 볼까? | hibernate intercept: comment(api path로 장애 파악), select query type | Hibernate Interceptor로 쿼리 정보를 모아 **알파 DB 인덱스와 비교**하고, 인덱스를 하나도 안 타면 미리 알려 **슬로우 쿼리를 예방**. 쿼리에 **API path를 comment로** 붙여 장애 시 어느 API, 어느 서버 문제인지 빠르게 파악 |
| DB가 죽는다면? | 이중화 운영, 어떻게 복구되는지까지 이해 | 서버 개발자들에게 **DBA를 초청**해 이중화 운영과 복구 방식을 공유. 구조를 이해해 두면 장애 시 어떻게 대응할지 미리 생각할 수 있음 |

---

## 1. 쿼리 통계는 어떻게 볼까?

### 1-1. 강의 내용

1. **Hibernate Interceptor로 쿼리 정보 수집**
   - 인덱스 확인은 반복적인 일이라, 쿼리에 인덱스가 있는지 미리 파악하려고 만든 장치
2. **알파 DB 인덱스와 비교해서 슬로우 쿼리 예방**
   - 실제로 어떤 인덱스를 쓸지는 옵티마이저가 결정하지만, **타는 인덱스가 하나도 없으면** 미리 알려준다.
3. **쿼리에 comment로 API path 남기기**
   - 문제가 생긴 쿼리가 **어느 API**에서 나왔고 **어느 서버**인지 빠르게 파악

> 전체 구조: **알파에서 인덱스 없는 쿼리를 미리 잡고(예방)**, **운영에서는 comment로 원인을 빨리 찾는다(대응)**.

### 1-2. Hibernate Interceptor는 어디에 있나

**DB가 아니라 애플리케이션(서버 코드) 쪽**에 있다.

- **Hibernate** = Java/Spring 서버에서 쓰는 **ORM 라이브러리**. JPA를 쓰면 보통 내부에서 Hibernate가 동작한다.
- ORM은 자바 코드를 SQL로 바꿔 DB에 보낸다.

```java
pointHistoryRepository.findByUserId(7L);
// → SELECT * FROM point_history WHERE user_id = 7
```

```
[ 포인트 서버 (애플리케이션) ]
  API 요청 (GET /points/history)
      ↓
  서비스 코드 → Repository 호출
      ↓
  Hibernate가 SQL 생성
      ↓
  ★ Interceptor  ← SQL을 가로채서 확인하거나 수정
      ↓
  JDBC로 전송
─────────────── 네트워크 ───────────────
[ MySQL DB ]
  SQL 받아서 실행
```

Interceptor에서 할 수 있는 일
- 어떤 SQL이 나가는지 **기록**, 통계 수집
- SQL 앞에 **API path 주석** 추가
- 인덱스를 안 타는 쿼리 **경고**(분석은 별도로)

**왜 DB가 아니라 애플리케이션에서 하나?**
"이 쿼리가 어느 API에서 나왔는지"는 **서버만 아는 정보**다. DB는 SQL 문자열만 받는다.

### 1-3. Hibernate 자체 기능인가, 직접 구현하나

**Hibernate가 제공하는 인터페이스를 우리가 직접 구현해서 등록**하는 방식이다.
- 틀: `org.hibernate.Interceptor`, `StatementInspector` (Hibernate 제공)
- 내용: 무슨 일을 할지는 직접 구현, Spring 설정으로 등록

**Spring Interceptor와의 차이**

| | Spring `HandlerInterceptor` | Hibernate `StatementInspector` / `Interceptor` |
|---|---|---|
| 제공하는 곳 | Spring MVC | Hibernate |
| 가로채는 것 | **HTTP 요청** (컨트롤러 전후) | **SQL** (DB로 나가기 직전) |
| 아는 정보 | API path, 헤더, 사용자 | 실행될 SQL 문자열 |

**API path 주석은 둘을 같이 써서 만든다**

```
HTTP 요청 (GET /points/history)
   ↓
① Spring Interceptor(또는 Filter): API path를 ThreadLocal에 저장
   ↓
서비스 → Repository → Hibernate가 SQL 생성
   ↓
② Hibernate StatementInspector: ThreadLocal에서 API path를 꺼내 SQL 앞에 주석 추가
   ↓
/* api: GET /points/history */ SELECT * FROM point_history WHERE user_id = 7
```

- **ThreadLocal** = 요청 하나를 처리하는 스레드 안에서만 공유되는 저장 공간. ①에서 넣은 값을 ②에서 꺼낼 수 있다.

```java
// ① Spring: API path 저장
public class ApiPathInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        ApiPathHolder.set(req.getMethod() + " " + req.getRequestURI());
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res, Object handler, Exception ex) {
        ApiPathHolder.clear();  // 스레드가 재사용되므로 꼭 비워야 함
    }
}
```

```java
// ② Hibernate: SQL에 주석 추가
public class ApiPathStatementInspector implements StatementInspector {
    @Override
    public String inspect(String sql) {
        String apiPath = ApiPathHolder.get();
        if (apiPath == null) return sql;
        return "/* api: " + apiPath + " */ " + sql;
    }
}
```

```yaml
# Hibernate에 등록
spring:
  jpa:
    properties:
      hibernate.session_factory.statement_inspector: com.toss.point.ApiPathStatementInspector
```

### 1-4. 인덱스 비교는 어디서, 어떻게 하나

전사문: "인터셉터로 쿼리 정보를 모을 수 있고, **그걸 기반으로** 알파 DB 인덱스와 비교"
→ **인터셉터는 수집, 비교는 수집한 정보를 기반으로** 하는 것으로 읽힌다.

**일반적인 구성 (두 단계)**

```
① 인터셉터 (실시간)
   알파 환경에서 API 테스트 → SQL이 나갈 때마다 기록
        ↓ 수집
② 분석 (별도로, 비동기나 배치)
   모은 SQL마다 알파 DB에서 확인 → 인덱스를 하나도 안 타면 "인덱스 없음"
        ↓
③ 알림
   "GET /points/history 쿼리가 인덱스를 안 탑니다" → 개발자에게
```

**왜 인터셉터 안에서 바로 비교하지 않나?**
인터셉터는 실제 요청 처리 흐름 한가운데 있다. SQL마다 EXPLAIN을 한 번 더 날리면 쿼리 수가 두 배가 되고 응답이 느려진다.

**비교하는 방법 두 가지**

| | 인덱스 목록 대조 | EXPLAIN 실행 |
|---|---|---|
| 하는 일 | 인덱스 목록과 WHERE 컬럼을 **코드로** 비교 | DB에게 **실제로 어떻게 실행할지** 물어봄 |
| 부담 | 가벼움 | 쿼리마다 EXPLAIN 실행 |
| 정확도 | 대략적. 탈 수 있는 인덱스가 있는지까지만 | 정확. 옵티마이저가 실제로 고른 인덱스 |
| 한계 | 옵티마이저가 안 쓰는 경우, 함수 사용(`DATE(created_at)`) 등을 놓치기 쉬움 | 알파 DB 데이터가 적으면 운영과 결과가 다를 수 있음 |

### 1-5. information_schema.STATISTICS로 인덱스 목록 대조하기

- **information_schema** = MySQL 안에 기본으로 있는 **"DB에 대한 정보를 담은 DB"** (메타데이터)
- **STATISTICS** 테이블 = 이름은 "통계"지만 실제로는 **인덱스 목록**

```sql
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME
FROM information_schema.STATISTICS
WHERE TABLE_NAME = 'point_history'
ORDER BY INDEX_NAME, SEQ_IN_INDEX;
```

| INDEX_NAME | SEQ_IN_INDEX | COLUMN_NAME |
|---|---|---|
| PRIMARY | 1 | id |
| idx_user_type_date | 1 | user_id |
| idx_user_type_date | 2 | type |
| idx_user_type_date | 3 | created_at |

- `SEQ_IN_INDEX` = **그 인덱스 안에서** 몇 번째 컬럼인지. 인덱스마다 1번부터 다시 시작한다.
- 주키(PRIMARY)도 인덱스 중 하나라서 같은 방식으로 확인한다.

**대조 방법 (leftmost prefix 규칙 활용)**
"**각 인덱스의 1번 컬럼** 중 **하나라도** WHERE에 있는가?"

| 인덱스 | 1번 컬럼 | 2번 | 3번 |
|---|---|---|---|
| PRIMARY | `id` | - | - |
| idx_user_type_date | `user_id` | `type` | `created_at` |

```sql
WHERE type = ? AND created_at >= ?
-- PRIMARY 1번 id ❌, idx_user_type_date 1번 user_id ❌ → 탈 수 있는 인덱스 없음 → 경고

WHERE user_id = ? AND created_at >= ?
-- idx_user_type_date 1번 user_id ✅ → 통과 (user_id까지만 쓰더라도)
```

### 1-6. 알파와 운영의 역할

| | 알파 | 운영 |
|---|---|---|
| 목적 | **예방**: 슬로우 쿼리가 나가기 전에 잡기 | **대응**: 문제 시 원인 빨리 찾기 |
| 인터셉터가 하는 일 | 쿼리 수집 → 인덱스 비교 → 알림 | SQL에 **API path 주석** 붙이기 |
| 확인 방법 | EXPLAIN, 인덱스 대조 | 슬로우 쿼리 로그, SHOW PROCESSLIST, 모니터링 |

**왜 알파 DB에서 비교하나**
- 운영 DB에 분석용 쿼리를 날려 부하를 주지 않으려고
- 배포 전에 잡아서 슬로우 쿼리가 운영에 나가는 것을 막으려고
- 단, 알파는 데이터가 적어 옵티마이저 판단이 운영과 다를 수 있다 → 인덱스가 **아예 없는** 쿼리를 잡는 데 가장 효과적

운영에서도 인터셉터는 돌고, 쿼리 통계(횟수, 소요 시간)는 모을 수 있다. 다만 DB에 추가 쿼리를 날리는 분석은 부담이 돼서 보통 피한다.

### 1-7. select query type

슬라이드의 **select query type**은 수집한 SELECT 쿼리의 EXPLAIN `type` 값(`ALL`, `index`, `range` 등)을 확인한다는 의미로 보인다. 전사문에 직접 설명이 없어 해석이다.

| 값 | 의미 |
|---|---|
| `const` | PK/유니크 키로 딱 1건 (최고) |
| `ref` | 인덱스로 같은 값 찾음 (좋음) |
| `range` | 인덱스로 범위 검색 (괜찮음) |
| `index` | 인덱스 전체를 훑음 (주의) |
| `ALL` | **테이블 풀 스캔 (위험)** |

### 1-8. API path 주석이 남는 곳

```sql
/* api: POST /points/earn */ INSERT INTO point_history ...
/* api: GET /points/history */ SELECT * FROM point_history WHERE user_id = 7
```

주석이 없으면 SQL만 보고 어느 코드에서 나왔는지 거꾸로 찾아야 한다. 주석이 있으면 담당 API와 팀을 바로 특정할 수 있다.

#### SHOW PROCESSLIST

**지금 이 순간 MySQL에서 실행 중인 연결과 쿼리 목록** (DB판 작업 관리자)

```sql
SHOW FULL PROCESSLIST;   -- FULL: Info에 쿼리 전체 표시 (없으면 앞 100자)
```

| Id | User | Host | db | Command | Time | State | Info |
|---|---|---|---|---|---|---|---|
| 101 | point_app | 10.0.1.5:52311 | point | Query | 45 | Sending data | `/* api: GET /points/history */ SELECT ... WHERE type = 'EVENT'` |
| 102 | point_app | 10.0.1.6:41022 | point | Sleep | 3 | | NULL |
| 103 | point_app | 10.0.1.5:52318 | point | Query | 0 | update | `/* api: POST /points/earn */ INSERT ...` |

| 컬럼 | 의미 |
|---|---|
| **Id** | 연결 번호. 강제 종료 시 사용 |
| **Host** | 어느 서버(IP)에서 연결했는지 |
| **Command** | `Query` 실행 중, `Sleep` 연결만 열고 쉬는 중 |
| **Time** | 현재 상태로 몇 초째인지. **오래 걸리는 쿼리는 숫자가 큼** |
| **State** | 지금 무슨 단계인지 (데이터 읽는 중, 락 대기 중 등) |
| **Info** | 실행 중인 SQL. **API path 주석이 여기 보임** |

**장애 상황 활용**
1. Time이 큰 쿼리 찾기 → Id 101이 45초째
2. Info의 주석 확인 → `GET /points/history`
3. 담당 팀과 서버 특정
4. 급하면 `KILL 101;`

Host IP로 서버는 알 수 있어도, 주석이 없으면 **그 서버의 어느 API**인지는 코드를 뒤져야 한다.

#### SHOW PROCESSLIST vs 슬로우 쿼리 로그

| | SHOW PROCESSLIST | 슬로우 쿼리 로그 |
|---|---|---|
| 보는 시점 | **지금** 실행 중 | **이미 끝난** 느린 쿼리 기록 |
| 용도 | 장애 중 실시간 확인, KILL | 사후 분석, 자주 느린 쿼리 찾기 |
| 기준 | 실행 중인 모든 연결 | `long_query_time`(예: 1초)보다 오래 걸린 쿼리 |

---

## 2. DB가 죽는다면?

### 2-1. 강의 내용

- 서버 개발자들에게 **DBA를 초청**해서 다음을 함께 고민한다.
  - DB를 어떻게 **이중화**하고 운영하는지
  - 장애 시 어떻게 **복구**되는지
- 서버 개발자가 직접 DB를 운영하지 않더라도, 구조를 이해하면 장애 때 어떻게 대응할지 미리 생각할 수 있다.

### 2-2. 이중화 (Replication)

```
Primary (쓰기)  ──복제──▶  Replica 1 (읽기)
                ──복제──▶  Replica 2 (읽기)
```

- 쓰기는 Primary가 받고, 변경 내역(MySQL은 **binlog**)을 Replica에 복제한다.
- 평소에는 읽기를 Replica로 분산하고, 장애 시 대기 서버 역할을 한다.
- (1편의 샤딩 / 파티셔닝 / **복제** 비교에서의 그 복제)

### 2-3. Primary가 죽으면: Failover

1. Primary 장애 감지
2. Replica 하나를 새 Primary로 승격
3. 애플리케이션 연결 대상을 새 Primary로 전환 (DNS, VIP, 프록시 등)

MHA, Orchestrator 같은 도구나 AWS Aurora 같은 관리형 서비스가 자동화한다.

### 2-4. 복제 방식: 비동기 / 반동기 / 동기

차이는 **Primary가 "저장 완료"라고 응답하는 시점**, 즉 Replica를 얼마나 기다리느냐다.
예시: "userId 7번에게 3원 적립"

#### 비동기 복제 (Asynchronous): 안 기다림

```
서버 → Primary: 3원 적립해줘
       Primary: 내 디스크에 저장 ✅
       Primary → 서버: 완료!        ← 바로 응답
       Primary → Replica: (나중에) 복제 전송
```

- MySQL **기본 방식**
- 장점: **가장 빠름**
- 단점: **데이터 유실 가능**

```
① Primary 저장 완료, "완료" 응답
② Replica로 보내기 직전에 Primary가 죽음 💥
③ Replica가 새 Primary로 승격 → 3원 적립 기록이 없음
```

#### 반동기 복제 (Semi-synchronous): 하나만 받았는지 기다림

```
서버 → Primary: 3원 적립해줘
       Primary: 내 디스크에 저장
       Primary → Replica: 복제 전송
       Replica: 받았어 (로그에 기록) ✅
       Primary → 서버: 완료!        ← Replica 1대 이상 수신 후 응답
```

- Replica가 **받기만** 하면 된다. 테이블 반영(적용)까지 기다리지는 않는다.
- 장점: "완료" 응답한 데이터는 최소 Replica 하나에 있음 → **유실 가능성이 크게 줄어듦**
- 단점
  - Replica 응답을 기다리는 만큼 조금 느림 (네트워크 왕복 1번)
  - Replica가 오래 응답이 없으면 설정한 시간 뒤 **비동기로 자동 전환** → 그 순간엔 다시 유실 위험

#### 동기 복제 (Synchronous): 확정까지 기다림

```
서버 → Primary: 3원 적립해줘
       Primary → 모든(또는 과반) 노드: 복제 전송
       노드들: 커밋 확정 ✅
       Primary → 서버: 완료!        ← 다른 노드들이 확정한 뒤 응답
```

- MySQL 기본 복제에는 없고 **Galera Cluster**, **MySQL Group Replication** 같은 별도 구성. 보통 **과반수** 동의로 확정한다.
- 장점: 어느 노드에서 읽어도 같은 데이터, **유실 없음**
- 단점: **가장 느림**. 노드 하나가 느리거나 네트워크가 불안하면 전체 쓰기가 느려짐. 리전이 멀면 쓰기 어려움.

#### 비교

| | 비동기 | 반동기 | 동기 |
|---|---|---|---|
| 응답 시점 | Primary 저장 직후 | Replica 1대 **수신** 후 | 다른 노드들 **확정** 후 |
| 쓰기 속도 | 가장 빠름 | 조금 느림 | 가장 느림 |
| Primary 장애 시 유실 | 있을 수 있음 | 거의 없음 | 없음 |
| Replica 읽기 정합성 | 지연 있음 | 지연 있음 | 거의 같음 |
| MySQL 구성 | 기본값 | 플러그인/설정 | Galera, Group Replication |

**포인트 서버라면?** 포인트는 돈이라 "완료"라고 응답한 데이터가 사라지면 안 된다 → 금융 서비스는 보통 **최소 반동기 이상**을 고려한다.

### 2-5. 서버 개발자가 알아두면 좋은 포인트

- **복제 지연(replication lag)**: Replica는 Primary보다 조금 늦다. 반동기에서도 Replica는 받기만 했지 반영은 아직일 수 있다. 3원 적립 직후 Replica에서 잔액을 읽으면 이전 값이 나올 수 있으므로, **정합성이 중요한 조회는 Primary에서** 읽는다.
- **유실 가능성**: 비동기 복제는 Primary가 죽는 순간 아직 안 넘어간 데이터가 사라질 수 있다 → 반동기로 줄인다.
- **전환 중 에러**: failover에 몇 초~몇십 초가 걸려 그동안 쓰기가 실패한다 → 애플리케이션의 **재시도**와 **커넥션 풀 설정**을 확인한다.
- **완전 복구**: 데이터가 망가졌다면 **백업 + binlog**로 특정 시점까지 되돌린다 (**PITR**, Point-In-Time Recovery).
