# DB / Storage 스터디 정리

## 0. 강의 내용 요약

| 질문 | 강의 내용 |
|---|---|
| write가 많아진다면? | MySQL **샤딩**, 트랜잭션이 필요 없는 광고 추천·개인화 데이터는 **Cassandra**, 통계성 데이터는 **StarRocks(OLAP)** |
| 데이터 사이즈가 커진다면? | **파티션**으로 잘라 오래된 데이터를 뒤로 보냄. 파티션 이후에는 쿼리를 어떻게 짜느냐에 따라 부하가 커질 수 있으니 주의 |
| DB 응답이 느리다면? | **인덱스** 확인. 특히 **복합 인덱스(composite index)**는 쿼리 작성 방식에 따라 결과가 달라서 자주 확인. **EXPLAIN**으로 쿼리 검증 |

---

## 1. write가 많아진다면?

### 1-1. 배경: 포인트 서버

**포인트 서버** = 토스 포인트를 관리하는 백엔드 서버
- **적립**: 이벤트, 만보기, 광고 시청, "1원 받기" 등
- **사용**: 결제 시 차감, 현금 출금
- **잔액·이력 관리**: 현재 잔액, 언제 무엇으로 받았는지 기록

송금은 1천 원, 1만 원 단위라 건수가 적지만, 포인트는 **1원, 3원 같은 작은 금액이 수많은 사용자에게 수시로 지급**되어 write가 훨씬 많다.

### 1-2. 데이터 성격별 저장소 선택

핵심: **write가 많다고 다 같은 방법으로 해결하지 않고, 데이터 성격에 맞는 저장소를 고른다.**

| | MySQL 샤딩 | Cassandra | StarRocks |
|---|---|---|---|
| 데이터 예시 | 포인트 잔액/이력 | 광고 노출·클릭 기록, 개인화 데이터 | 일별 지급 통계 |
| 정합성 중요도 | 매우 높음 (돈) | 낮음 | 낮음 (분석용) |
| 트랜잭션 | 필요 | 불필요 | 불필요 |
| 강점 | 정합성 + 부하 분산 | 대량 쓰기, 쉬운 확장 | 대량 집계 |
| 포기하는 것 | 샤드를 넘는 쿼리가 어려움 | JOIN, 트랜잭션 | 실시간 단건 처리 |

**① 포인트 → MySQL 샤딩**
- 포인트는 사실상 돈이라 정합성이 필수다.
- 3원 적립 = 잔액 업데이트(100 → 103) + 이력 추가. **둘 다 성공하거나 둘 다 실패**해야 하므로 트랜잭션이 필요하다.
- DB 한 대로는 write를 감당 못 하니 샤딩으로 분산한다.
- 한 사용자의 잔액과 이력은 같은 샤드에 있으므로 트랜잭션을 그대로 쓸 수 있다.

**② 광고 추천·개인화 데이터 → Cassandra**
- 돈이 아니라서 몇 건 늦게 반영되거나 빠져도 큰 문제가 없다.
- 양이 엄청 많고 계속 쌓인다.
- Cassandra는 쓰기가 빠르고, 서버를 늘리면 성능이 늘어나며(scale-out) 분산을 알아서 해준다.

**③ 통계 데이터 → StarRocks**
- 통계 쿼리는 수백만~수억 건을 훑는다. 운영 DB에서 돌리면 실제 사용자 요청이 느려진다.
- 분석 전용 DB로 분리해서 서로 영향을 주지 않게 한다.

> 💡 **"왜 전부 Cassandra로 안 하나요?"**
> 포인트는 돈이라 트랜잭션을 포기할 수 없다. 그래서 MySQL을 유지하고 샤딩으로 부하만 나눈다.

### 1-3. 샤딩 (Sharding)

**하나의 테이블 데이터를 행(row) 단위로 쪼개서 여러 DB 서버에 나눠 저장하는 것**

```
DB 서버 1: point_balance  ← userId % 4 == 0 인 사용자
DB 서버 2: point_balance  ← userId % 4 == 1 인 사용자
DB 서버 3: point_balance  ← userId % 4 == 2 인 사용자
DB 서버 4: point_balance  ← userId % 4 == 3 인 사용자
```

- 모든 서버의 **테이블 구조는 동일**하고, **들어 있는 행만 다르다** (겹치지 않음).
- 나뉜 각 조각을 **샤드(shard)**라고 한다.

**샤딩할 때 정해야 하는 것**
1. **샤드 키**: 무엇을 기준으로 나눌지 (예: `userId`). 같이 트랜잭션을 걸어야 하는 데이터가 같은 샤드에 오도록 고른다.
2. **나누는 규칙**
   - 해시/나머지 방식: `userId % 4` → 고르게 분산
   - 범위 방식: userId 1~100만은 1번 → 이해하기 쉽지만 특정 샤드에 몰릴 수 있음
3. **라우팅**: 요청을 어느 서버로 보낼지 결정 (애플리케이션 코드나 미들웨어)

```
"userId 7번에게 3원 적립" → 7 % 4 = 3 → DB 서버 4에서만 트랜잭션 실행
```

**얻는 것 / 잃는 것**
- ✅ write 부하 분산, 서버당 데이터 양 감소
- ❌ 여러 샤드에 걸친 트랜잭션이 어려움 (A(서버1) → B(서버2) 포인트 선물)
- ❌ 전체 조회가 번거로움 (전체 합계는 모든 샤드에 물어보고 합쳐야 함)
- ❌ 샤드 추가가 어려움 (`% 4` → `% 8`이면 데이터 대량 이동 = 리샤딩)

### 1-4. 샤딩 vs 파티셔닝 vs 복제

| | 하는 일 | 데이터가 겹치나? | 목적 |
|---|---|---|---|
| **샤딩** | 행을 나눠서 **여러 서버**에 저장 | 안 겹침 | write 부하 분산 |
| **파티셔닝** | 행을 나누지만 **서버 한 대 안에서** 나눔 | 안 겹침 | 큰 테이블 관리, 조회 범위 줄이기 |
| **복제(replication)** | 같은 데이터를 **통째로 복사** | 전부 겹침 | 읽기 분산, 장애 대비(이중화) |

> 비유: 복제는 같은 책을 여러 권 복사하는 것, 샤딩은 백과사전을 ㄱ~ㄹ권, ㅁ~ㅅ권으로 나눠 여러 책장에 꽂는 것

### 1-5. Cassandra

**NoSQL** 중 **와이드 컬럼(wide-column) 스토어**

| NoSQL 종류 | 대표 DB | 특징 |
|---|---|---|
| 키-값 | Redis | key로 값을 바로 꺼냄 |
| 문서형 | MongoDB | JSON 같은 문서 단위로 저장 |
| **와이드 컬럼** | **Cassandra**, HBase | 대량 쓰기, 수평 확장에 강함 |
| 그래프 | Neo4j | 관계 탐색에 강함 |

**MySQL과 다른 점**
- SQL과 비슷한 **CQL** 문법이 있지만 내부 동작은 완전히 다르다.
- **JOIN이 없다** → 필요한 데이터를 한 테이블에 미리 모아 저장 (비정규화)
- **조회 패턴부터 정하고 테이블을 설계**한다.
- **분산이 기본**이다. partition key 기준으로 여러 노드에 알아서 나눠 저장한다.
- 트랜잭션과 강한 정합성이 약한 대신 쓰기가 빠르고 확장이 쉽다.

#### Cassandra 테이블 설계

설계 순서: **쿼리 먼저 → 쿼리 하나당 테이블 하나**

**1단계: 조회 패턴 정하기**
- 쿼리 A: 특정 사용자가 최근에 본 광고 목록
- 쿼리 B: 특정 광고를 하루 동안 본 사용자 목록

**2단계: Keyspace (= MySQL의 database)**

```sql
CREATE KEYSPACE ads
WITH replication = {
  'class': 'NetworkTopologyStrategy',
  'dc1': 3   -- 데이터 하나를 노드 3대에 복제
};
```

**3단계: 쿼리 A용 테이블**

```sql
CREATE TABLE ads.ad_views_by_user (
  user_id    bigint,
  viewed_at  timestamp,
  ad_id      bigint,
  ad_title   text,      -- JOIN이 없으니 광고 제목도 같이 저장
  PRIMARY KEY ((user_id), viewed_at, ad_id)
) WITH CLUSTERING ORDER BY (viewed_at DESC);
```

```
PRIMARY KEY ( (user_id),   viewed_at, ad_id )
              ──────────   ─────────────────
              partition key  clustering column
```

| 구성 | 역할 |
|---|---|
| **partition key** | 어느 노드(서버)에 저장할지 결정. 같은 키의 데이터는 한곳에 모임 |
| **clustering column** | 파티션 안에서의 정렬 순서 |

```sql
SELECT * FROM ads.ad_views_by_user WHERE user_id = 7 LIMIT 20;  -- ✅ 매우 빠름
```

**4단계: 쿼리 B용 테이블은 따로**

```sql
CREATE TABLE ads.ad_views_by_ad (
  ad_id      bigint,
  view_date  date,
  viewed_at  timestamp,
  user_id    bigint,
  PRIMARY KEY ((ad_id, view_date), viewed_at, user_id)
);
```

- 광고 노출 시 애플리케이션이 **두 테이블에 모두 insert** (중복 저장 감수)
- partition key에 `view_date`를 넣은 이유: 인기 광고는 기록이 끝없이 쌓여 한 파티션이 너무 커지므로 **하루 단위로 끊는다 (버킷팅)**

**안 되는 쿼리**

```sql
SELECT * FROM ads.ad_views_by_user WHERE ad_id = 100;  -- ❌ partition key 없음
```

모든 노드를 뒤져야 해서 에러. `ALLOW FILTERING`으로 실행은 되지만 운영에서는 사실상 금지. 필요하면 **그 쿼리용 테이블을 새로 만든다.**

| | MySQL | Cassandra |
|---|---|---|
| 설계 시작점 | 데이터 구조 (정규화) | 조회 쿼리 |
| 테이블 수 | 엔티티당 하나 | **쿼리당 하나** |
| 중복 데이터 | 피함 | 일부러 중복 저장 |
| 새 조회 조건이 생기면 | 인덱스 추가 | 보통 테이블 추가 |
| 핵심 설계 포인트 | 인덱스 | partition key, clustering column |

> ⚠️ Cassandra의 "partition key"는 MySQL 파티셔닝과 이름만 비슷하다. 실제로는 **어느 노드에 저장할지 정하는 키**라서 샤드 키에 가깝다.

### 1-6. LSM-tree (Cassandra의 저장 구조)

**Log-Structured Merge-tree**: 쓰기를 빠르게 하려고 만든 저장 구조 (Cassandra, RocksDB, HBase)

- MySQL(B-tree): 데이터를 정렬된 위치에 두고, 쓸 때 **제자리를 찾아가 수정** → 랜덤 I/O → 쓰기가 많으면 느림
- LSM-tree: **메모리에 모았다가 디스크 끝에 한 번에 이어 붙임** → 순차 I/O → 쓰기가 빠름

**쓰기 흐름**

```
쓰기 요청
  ├─① Commit Log (디스크에 순서대로 기록, 장애 대비)
  └─② Memtable (메모리, 키 순서로 정렬) → 여기까지 되면 쓰기 완료
          │ 가득 차면
          ▼
     ③ SSTable (디스크에 정렬된 파일로 저장, 수정 불가)
          │ 파일이 쌓이면
          ▼
     ④ Compaction (여러 SSTable을 합쳐 오래된 값/삭제된 값 정리)
```

- **수정**: 새 값을 또 쓴다. 읽을 때 가장 최신 값을 사용한다.
- **삭제**: "삭제됨" 표시(**tombstone**)를 쓴다. 실제 삭제는 compaction 때 일어난다.
- **읽기 (약점)**: Memtable → 최신 SSTable → 그다음 SSTable… 여러 곳을 뒤져야 한다.
  - 보완: **Bloom filter**(이 파일에 키가 없음을 빠르게 판단), **Compaction**(파일 수 줄이기)

| | B-tree (MySQL) | LSM-tree (Cassandra) |
|---|---|---|
| 쓰기 방식 | 제자리 수정 (랜덤 I/O) | 모아서 이어 붙이기 (순차 I/O) |
| 쓰기 성능 | 보통 | **매우 빠름** |
| 읽기 성능 | **빠름** | 상대적으로 불리 |
| 수정/삭제 | 바로 반영 | 새 기록 추가, 나중에 정리 |
| 잘 맞는 데이터 | 읽기 많고 정합성 중요 | 쓰기가 아주 많은 로그성 데이터 |

### 1-7. OLTP vs OLAP

**DB를 쓰는 작업 유형**

**OLTP (Online Transaction Processing) - 운영용**
- 포인트 적립, 잔액 조회, 결제 시 차감
- 한 번에 몇 건, 요청은 아주 많이, 응답은 수 ms, 정합성 중요
- MySQL, PostgreSQL, Oracle

**OLAP (Online Analytical Processing) - 분석용**
- 오늘 지급된 포인트 총합, 연령대별 클릭률, 월별 활성 사용자 추이
- 한 번에 수백만~수억 건, 읽기·집계 위주, 쿼리 하나가 무거움, 약간 지연 OK
- StarRocks, ClickHouse, BigQuery, Redshift

| | OLTP | OLAP |
|---|---|---|
| 목적 | 서비스 운영 | 분석, 통계, 의사결정 |
| 쿼리 예시 | `UPDATE ... WHERE user_id = 7` | `SELECT SUM(amount) GROUP BY date` |
| 한 번에 다루는 데이터 | 몇 건 | 수백만~수억 건 |
| 요청 수 | 매우 많음 | 적음 |
| 주 사용자 | 앱 사용자 | 분석가, 기획자, 대시보드 |
| 저장 방식 | 행 단위 | 컬럼 단위 |
| 데이터 신선도 | 실시간 | 약간 지연 OK |

**왜 나누나?** OLAP 쿼리를 운영 DB에서 돌리면 무거운 쿼리가 자원을 잡아먹어 실제 요청(포인트 적립)이 느려진다.

### 1-8. StarRocks와 컬럼 단위 저장

StarRocks = **많은 데이터를 훑어서 합계·평균·그룹별 통계를 빠르게 내는 데 특화된 OLAP DB**

| user_id | name | amount | created_at |
|---|---|---|---|
| 1 | 김토스 | 3 | 12-01 |
| 2 | 이토스 | 1 | 12-01 |
| 3 | 박토스 | 5 | 12-02 |

**행 단위 저장 (MySQL)**
```
[1, 김토스, 3, 12-01] [2, 이토스, 1, 12-01] [3, 박토스, 5, 12-02]
```

**컬럼 단위 저장 (StarRocks)**
```
위치         0        1        2
user_id    : [1,       2,       3      ]
name       : [김토스,   이토스,   박토스  ]
amount     : [3,       1,       5      ]
created_at : [12-01,   12-01,   12-02  ]
```

- **각 컬럼의 n번째 값은 모두 같은 행의 데이터**다. 순서를 똑같이 맞춰 두어 위치(행 번호)만으로 행을 다시 조립할 수 있다.
  - 이 "위치"는 **행 번호(row id, ordinal)**라고 부르며, DB 인덱스와는 다른 개념이다.

**왜 집계가 빠른가**

`SELECT SUM(amount) ...`
- 행 단위: amount만 필요한데 다른 컬럼까지 전부 읽는다.
- 컬럼 단위: `amount` 덩어리만 읽는다.
- 같은 컬럼끼리 모여 있어 **압축이 잘 된다** (`12-01이 1000번`).

**조건이 있는 집계 예시**: `SELECT SUM(amount) WHERE created_at = '12-01'`
1. `created_at` 컬럼만 읽어 조건에 맞는 위치를 찾는다 → 0, 1
2. `amount` 컬럼에서 같은 위치 값만 꺼낸다 → 3, 1
3. 합계 → 4

**왜 전부 컬럼 단위로 안 하나**

한 건 수정·삽입에 불리하다. 잔액 수정이라면 바뀌는 값은 amount 하나지만 그래도 느리다.
1. **위치부터 찾아야 한다**: "userId 2번"이 몇 번째인지 `user_id` 컬럼을 먼저 뒤져야 한다.
2. **값 하나만 고치기 어렵다**: 컬럼 데이터는 블록 단위로 압축돼 있어, 값 하나를 바꾸려면 블록을 풀고 다시 압축해야 한다.
   → 그래서 StarRocks 같은 OLAP DB는 제자리 수정 대신 **기존 행에 삭제 표시 + 새 행 추가** 방식을 쓴다 (LSM-tree와 비슷한 발상). 결국 새 행의 모든 컬럼을 다시 쓴다.
- 포인트 이력의 "3원 적립"은 수정이 아니라 **INSERT**라 처음부터 모든 컬럼에 값을 추가한다. 컬럼 저장은 한 건씩보다 **모아서 한 번에** 넣을 때 효율적이다 → 운영 DB에서 모아 파이프라인으로 넘기는 구조가 잘 맞는다.

| | 행 단위 (MySQL) | 컬럼 단위 (StarRocks) |
|---|---|---|
| 잘하는 것 | 한 건 조회·삽입·수정 | 대량 데이터 집계 |
| 대표 쿼리 | `WHERE user_id = 2` | `SUM`, `COUNT`, `GROUP BY` |
| 용도 | OLTP | OLAP |

- StarRocks는 테이블 생성 시 **정렬 키(sort key)**를 정해 그 순서로 저장한다 → 조건 조회 시 필요한 구간만 읽고, 압축도 잘 된다.

**데이터 흐름**

```
포인트 적립 → MySQL (운영)
                ↓ 복사 (CDC, Kafka 같은 파이프라인)
            StarRocks (통계)
                ↓
            대시보드, 리포트
```

StarRocks 데이터는 운영 DB보다 몇 초~몇 분 늦게 반영된다. 실시간 잔액 같은 건 여전히 MySQL에서 조회한다.

---

## 2. 데이터 사이즈가 커진다면?

### 2-1. 파티셔닝이란

**서버는 한 대 그대로, 큰 테이블을 내부에서 여러 조각으로 나누는 것**

```
point_history (애플리케이션에는 테이블 하나로 보임)
 ├─ p_2026_10  ← 10월 데이터
 ├─ p_2026_11  ← 11월 데이터
 └─ p_2026_12  ← 12월 데이터
```

### 2-2. 왜 하는가

**① 조회가 빨라진다 (파티션 프루닝)**

```sql
SELECT * FROM point_history
WHERE user_id = 7 AND created_at >= '2026-12-01';
```

DB가 p_2026_12만 읽는다. 필요 없는 파티션을 건너뛰는 것을 **파티션 프루닝(가지치기)**이라고 한다.

**② 오래된 데이터를 쉽게 지울 수 있다**
- 파티셔닝 없이: `DELETE ... WHERE created_at < '2023-12-01'` → 수억 행을 한 줄씩 삭제, 오래 걸리고 부하 큼
- 파티셔닝 있으면: `ALTER TABLE point_history DROP PARTITION p_2023_11` → 거의 즉시

**③ 인덱스와 관리 부담이 줄어든다**
- 파티션별로 인덱스가 작아지고, 백업·점검도 파티션 단위로 가능

### 2-3. "오래된 데이터가 뒤로 넘어간다"의 의미

- 강의의 "파티션에서 잘라서 뒤로 넘어가게 되고" = **날짜별 파티셔닝**
- 데이터가 실제로 이동하는 건 아니다. insert 시 자기 날짜 파티션에 들어가 그대로 있다.
- 새 파티션이 계속 생기니 기존 파티션이 상대적으로 뒤로 밀리는 것처럼 보인다.
- 충분히 오래된 파티션은 `DROP PARTITION`으로 떼어 삭제하거나 별도 저장소로 보낸다.

### 2-4. 주의할 점: 파티션 키를 조건에 넣기

```sql
-- ✅ 프루닝 됨: p_2026_12만 읽음
WHERE user_id = 7 AND created_at >= '2026-12-01'

-- ❌ 프루닝 안 됨: 모든 파티션을 다 읽음
WHERE user_id = 7
```

- 파티션 키를 안 넣으면 **프루닝이 안 되어** 모든 파티션을 열어본다. 파티션이 36개면 36번 뒤지는 셈이라 오히려 느려질 수 있다.
- 강의의 "파티션이 생겼을 때 쿼리를 어떻게 짜느냐에 따라 부하가 많을 수 있다"가 이 이야기다.
- EXPLAIN의 `partitions` 항목에서 실제로 읽는 파티션을 확인할 수 있다.

### 2-5. user_id 기준 파티셔닝도 하나?

가능하다. 날짜처럼 범위로 자르는 건 **RANGE 파티셔닝**, 값을 계산해 나누는 건 **HASH 파티셔닝**이다.

```sql
PARTITION BY HASH(user_id) PARTITIONS 8;  -- user_id % 8 → p0 ~ p7
```

```sql
WHERE user_id = 7;                  -- ✅ 7 % 8 = 7 → p7만 읽음 (등호 조건)
WHERE user_id BETWEEN 1 AND 1000;   -- ❌ 범위 조건 → 전체 파티션
WHERE created_at >= '2026-12-01';   -- ❌ user_id 조건 없음 → 전체 파티션
```

**실무에서 덜 쓰이는 이유**: 각 파티션에 옛날·최신 데이터가 섞여 있어서 `DROP PARTITION`으로 오래된 데이터를 정리할 수 없다.

**보통은 이렇게 조합한다**

```
샤딩: user_id 기준  → 어느 DB 서버로 갈지
파티셔닝: 날짜 기준 → 그 서버 안에서 어느 파티션에 둘지
```

"userId 7번의 12월 이력" → `7 % 4 = 3` → 서버 4 → `p_2026_12`만 읽음

### 2-6. 샤딩 vs 파티셔닝

| | 파티셔닝 | 샤딩 |
|---|---|---|
| 해결하려는 문제 | 테이블이 **너무 큼** | 서버 한 대가 **부하를 못 견딤** |
| 나누는 곳 | 서버 한 대 안 | 여러 서버 |
| 슬라이드 질문 | 데이터 사이즈가 커진다면? | write가 많아진다면? |

---

## 3. DB 응답이 느리다면?

예시 테이블: `point_history (user_id, type, amount, created_at)` (수억 행)

### 3-1. 인덱스란

**책 뒤의 "찾아보기"**
- 인덱스 없음 → 처음부터 끝까지 다 봄 (**풀 스캔**)
- 인덱스 있음 → 정렬된 인덱스에서 바로 찾아감 (B-tree)

```sql
CREATE INDEX idx_user ON point_history (user_id);
```

### 3-2. 단일 인덱스 vs 복합 인덱스

- **단일 인덱스**: `(user_id)`
- **복합 인덱스**: `(user_id, type, created_at)`

```sql
CREATE INDEX idx_user_type_date ON point_history (user_id, type, created_at);
```

실제 쿼리는 조건을 여러 개 거는 경우가 많아서, 복합 인덱스가 있으면 여러 조건을 인덱스 안에서 한 번에 좁힐 수 있다.

### 3-3. 복합 인덱스의 정렬 구조

**앞 컬럼부터 순서대로 정렬** (전화번호부: 성 → 이름)

| user_id | type | created_at |
|---|---|---|
| 7 | AD | 12-01 |
| 7 | AD | 12-03 |
| 7 | EVENT | 11-28 |
| 7 | EVENT | 12-01 |
| 7 | EVENT | 12-02 |
| 8 | AD | 11-30 |
| 8 | EVENT | 12-01 |

### 3-4. Leftmost Prefix 규칙

**첫 번째 컬럼부터 순서대로 조건이 있어야 인덱스를 탈 수 있다.**

인덱스 `(user_id, type, created_at)` 기준:

| WHERE 조건 | 인덱스 사용 | 이유 |
|---|---|---|
| `user_id = 7` | ✅ | 첫 컬럼부터 시작 |
| `user_id = 7 AND type = 'EVENT'` | ✅ | 1번 → 2번 순서대로 |
| `user_id = 7 AND type = 'EVENT' AND created_at >= '12-01'` | ✅ | 세 컬럼 모두 사용 |
| `type = 'EVENT'` | ❌ | 첫 컬럼 없음 (성 모르고 이름으로 찾기) |
| `created_at >= '12-01'` | ❌ | 첫 컬럼 없음 |
| `user_id = 7 AND created_at >= '12-01'` | △ | type을 건너뛰어 user_id까지만 사용 |

> WHERE에 쓰는 **순서**는 상관없다. DB가 알아서 맞춘다. 중요한 건 **어떤 컬럼이 조건에 있느냐**다.

### 3-5. 범위 조건 뒤의 컬럼은 못 쓴다

범위 조건(`>`, `<`, `BETWEEN`, `LIKE 'abc%'`)이 나오면 **그 뒤 컬럼은 인덱스로 좁히지 못한다.**

인덱스 `(user_id, created_at, type)` + `WHERE user_id = 7 AND created_at >= '12-01' AND type = 'EVENT'`

| user_id | created_at | type |
|---|---|---|
| 7 | 12-01 | EVENT |
| 7 | 12-01 | AD |
| 7 | 12-02 | AD |
| 7 | 12-02 | EVENT |

- user_id ✅ → created_at 범위 ✅ → type은 날짜마다 섞여 있어 한 줄씩 확인 ❌

**설계 팁: 등호 조건은 앞, 범위 조건은 뒤**

```
❌ (user_id, created_at, type)   → type을 인덱스로 못 씀
✅ (user_id, type, created_at)   → 세 컬럼 다 씀
```

**컬럼 순서 정하는 기준**
1. 자주 쓰는 조건을 앞에
2. 등호 조건을 앞, 범위 조건을 뒤에
3. 값 종류가 많아 많이 걸러지는 컬럼을 앞에 (값이 2~3개뿐인 컬럼만 단독으로 맨 앞에 두면 효과가 약함)

### 3-6. EXPLAIN

```sql
EXPLAIN SELECT * FROM point_history
WHERE user_id = 7 AND type = 'EVENT' AND created_at >= '2026-12-01';
```

| type | possible_keys | key | rows | Extra |
|---|---|---|---|---|
| range | idx_user_type_date | idx_user_type_date | 120 | Using index condition |

**① type: 어떤 방식으로 찾았나** (좋은 순)

| 값 | 의미 |
|---|---|
| `const` | PK/유니크 키로 딱 1건 (최고) |
| `ref` | 인덱스로 같은 값 찾음 (좋음) |
| `range` | 인덱스로 범위 검색 (괜찮음) |
| `index` | 인덱스 전체를 훑음 (주의) |
| `ALL` | **테이블 풀 스캔 (위험)** |

**② key**: 실제로 쓴 인덱스. `possible_keys`는 후보. NULL이면 인덱스 안 씀.

**③ rows**: 예상 스캔 행 수. 결과 10건인데 rows가 1,000만이면 비효율.

**④ Extra**

| 값 | 의미 | 판단 |
|---|---|---|
| `Using index` | 인덱스만 읽고 끝남 | 👍 아주 좋음 |
| `Using where` | 가져온 뒤 조건으로 한 번 더 거름 | 보통 |
| `Using filesort` | 정렬을 인덱스로 못 해서 따로 정렬 | ⚠️ 주의 |
| `Using temporary` | 임시 테이블을 만들어 처리 | ⚠️ 주의 |

### 3-7. Using temporary: 임시 테이블

**쿼리 처리 중간에 DB가 내부적으로 잠깐 만들어 쓰는 테이블.** 중간 결과를 담아 묶거나 정렬한 다음 버린다.

주로 `GROUP BY`, `DISTINCT`, `UNION`에서 **인덱스 순서로 바로 묶을 수 없을 때** 생긴다.

```sql
-- 인덱스 (user_id, type, created_at)
SELECT type, SUM(amount) FROM point_history
WHERE created_at >= '2026-12-01'
GROUP BY type;   -- ❌ 첫 컬럼 없음 → 임시 테이블에 type별 합계를 누적
```

```
[임시 테이블]
type  | 합계
AD    | 누적 중...
EVENT | 누적 중...
```

**왜 주의 신호인가**: 처음엔 메모리에 만들지만 크기 제한을 넘으면 디스크로 내려가 확 느려진다. 동시에 많이 돌면 메모리를 많이 쓴다.

**피하는 법**: GROUP BY 컬럼이 인덱스 순서와 맞게 한다.

```sql
SELECT type, SUM(amount) FROM point_history
WHERE user_id = 7
GROUP BY type;   -- ✅ user_id = 7 안에서 type이 이미 정렬됨
```

대량 집계가 필요하면 StarRocks(OLAP)로 보내는 이유이기도 하다.

### 3-8. Using filesort: 중간 컬럼과 ORDER BY

인덱스 `(user_id, type, created_at)`에서 `ORDER BY created_at`은?
→ **WHERE에서 type을 등호로 고정하면 괜찮고, 고정 안 하면 filesort가 난다.**

```sql
-- ✅ filesort 없음
WHERE user_id = 7 AND type = 'EVENT' ORDER BY created_at DESC;
-- 남은 구간: 11-28, 12-01, 12-02 → 이미 정렬됨

-- ❌ filesort 발생
WHERE user_id = 7 ORDER BY created_at DESC;
-- 12-01, 12-03 | 11-28, 12-01, 12-02 → type별로 따로 정렬돼 전체로는 섞임
```

| 쿼리 | filesort | 이유 |
|---|---|---|
| `WHERE user_id=7 AND type='EVENT' ORDER BY created_at` | 없음 ✅ | 앞 컬럼이 모두 고정 |
| `WHERE user_id=7 ORDER BY type, created_at` | 없음 ✅ | 인덱스 순서 그대로 정렬 |
| `WHERE user_id=7 ORDER BY created_at` | 발생 ❌ | type이 고정 안 됨 |
| `WHERE user_id=7 AND type IN ('AD','EVENT') ORDER BY created_at` | 발생 ❌ | 두 구간을 합치면 날짜가 섞임 |

**규칙**: ORDER BY 컬럼 앞에 있는 인덱스 컬럼들이 WHERE에서 **전부 등호로 고정**돼 있으면 정렬 없이 읽을 수 있다. 하나라도 비거나 `IN`, 범위 조건이면 filesort.

→ "사용자 전체 이력을 최신순으로" 같은 쿼리가 많으면 `(user_id, created_at)` 인덱스를 따로 둔다.

### 3-9. 정리

1. 인덱스는 컬럼 값을 **정렬해 둔 찾아보기**
2. 복합 인덱스는 **앞 컬럼부터 순서대로** 정렬 (전화번호부)
3. **첫 컬럼부터 조건이 있어야** 인덱스를 탐 (leftmost prefix)
4. **범위 조건 뒤의 컬럼**은 인덱스로 못 좁힘 → 등호는 앞, 범위는 뒤
5. **EXPLAIN**으로 `type`, `key`, `rows`, `Extra` 확인
6. `Using temporary`, `Using filesort`가 보이면 GROUP BY / ORDER BY가 인덱스 순서와 맞는지 점검

---

## 한 줄 요약

> write는 데이터 성격에 따라 **샤딩 / Cassandra / OLAP**으로 나누고,
> 커진 데이터는 **날짜 기준 파티셔닝**을 하되 쿼리에 **파티션 키를 꼭 넣고**,
> 느린 쿼리는 **복합 인덱스 컬럼 순서**와 **EXPLAIN**으로 잡는다.
