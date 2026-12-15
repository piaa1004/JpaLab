# JpaLab

Spring 없이 **순수 JPA(Hibernate)** 만으로 영속성 컨텍스트와 연관관계가 언제 어떤 SQL을 내보내는지 확인한 실험 코드입니다.

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-6.6%20%C2%B7%205.6-59666C?logo=hibernate&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)
![H2](https://img.shields.io/badge/H2-09476B)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

> 2025년 6월부터 2026년 7월까지 만들었습니다. 장마다 Maven 모듈 하나로 나뉘어 있고, 각 모듈의 `main`을 실행해 콘솔에 찍히는 SQL을 보며 확인했습니다. 개념 정리는 [JpaNotes](https://github.com/piaa1004/JpaNotes)에 있습니다.

<br>

## 목차

- [한눈에 보기](#한눈에-보기)
- [모듈별 내용](#모듈별-내용)
- [실행 환경](#실행-환경)

<br>

## 한눈에 보기

<p align="center">
  <img src="docs/images/overview.png" alt="모듈 지도: 영속성 컨텍스트(ch01–04) → ID 전략과 연관관계(ch05–12) → 쿼리와 성능(ch13–14)" width="100%">
</p>

<br>

## 모듈별 내용

| 모듈 | 실험 내용 | 주요 클래스 |
|---|---|---|
| ch01, ch01_1 | `EntityManagerFactory` 생성과 첫 persist | `HelloJpa`, `Main` |
| ch02, ch03 | 엔티티 생명주기: 비영속 → 영속 → 준영속 → 삭제 | `JpaLifecycleMain` |
| ch04 | `clear()`와 `detach()`의 차이, `FlushModeType`(AUTO / COMMIT)에 따라 SQL이 나가는 시점 | `ClearVsDetachTest`, `FlushModeTest`, `EntityLifecycleDemo` |
| ch05 | IDENTITY 전략: persist 시점에 INSERT가 바로 실행되는 것 확인 (MySQL) | `IdentityStrategyDemo` |
| ch05_1, ch05_2 | SEQUENCE 전략: PostgreSQL과 H2에서 시퀀스로 ID를 미리 받아 오는 동작 | `SequenceStrategyDemo` |
| ch06 | One-to-Many 단방향: 외래 키는 `OrderItem` 테이블에 있는데 관리는 `Order`가 하는 구조와, 그 때문에 생기는 SQL 흐름 | `OneToManyUniDirectionalTest` |
| ch07 | Many-to-One 단방향 | `ManyToOneUniDirectionalTest` |
| ch07-1, ch08 | 양방향 연관관계: 연관관계의 주인, 양쪽을 함께 맞추는 편의 메서드, cascade | `ManyToOneBiDirectionalTest`, `BiDirectionalTest` |
| ch09, ch10 | One-to-One 단방향과 양방향 | `OneToOneUniDirectionalTest`, `OneToOneBiDirectionalTest` |
| ch10-1 | 종합 예제: `@MappedSuperclass`, `@Embedded` 값 타입 변경 감지, fetch join(`JOIN FETCH`) | `Program`, `PostService` |
| ch11, ch11-1 | Many-to-Many 양방향과 조인 테이블 (javax / jakarta 두 버전) | `ManyToManyBiDirectionalTest` |
| ch12 | Many-to-Many를 연결 엔티티(`Enrollment`)로 풀어 상태와 날짜를 담기 | `EnrollmentAssociationTest` |
| ch13 | JPQL 실습 19가지: CASE WHEN, 서브쿼리, GROUP BY / HAVING, fetch join, LEFT / RIGHT JOIN ON, DTO 조회 등 | `DataRunner` |
| ch14 | 100만 건을 넣고 인덱스가 있을 때와 없을 때의 조회 시간 비교. `flush()`와 `clear()`로 끊어서 대량 삽입 | `Main` |

<br>

## 실행 환경

- Java 17 이상, Maven
- Hibernate 6.6 (`jakarta.persistence`) 위주이고, 일부 모듈(ch09, ch10, ch11, ch13, ch14)은 Hibernate 5.6(`javax.persistence`)으로 작성했습니다.
- DB: 대부분 H2 서버 모드(`jdbc:h2:tcp://localhost/~/test`)를 씁니다. ch05는 MySQL, ch05_1은 PostgreSQL, ch11-1은 MySQL이 필요합니다.
- 접속 정보는 각 모듈의 `src/main/resources/META-INF/persistence.xml`에 있습니다. 로컬 개발용 값이니 자기 환경에 맞게 바꿔서 실행하세요.

```bash
# H2 서버를 먼저 띄운 뒤, 예: ch04 실행
mvn -pl ch04 compile exec:java -Dexec.mainClass=com.ysy.jpabook.FlushModeTest
```

IDE에서 각 모듈의 `main` 메서드를 바로 실행해도 됩니다.
