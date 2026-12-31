---
title: "입점 신청 검색 요청은 어떻게 DB까지 전달될까?"
subtitle: "TableLink 리팩토링으로 달라진 DTO, Query, Port의 역할"
description: "판매자 10번의 검색 요청을 따라가며 권한, QueryDSL 필터, 페이지 처리와 테스트의 검증 범위를 살펴본다."
categories: [Architecture, Application Architecture]
tags: [tablelink, refactoring, querydsl, pagination, testing]
mermaid: true
toc: true
---

TableLink 백오피스에서 입점 신청 목록 조회를 분리하다가 컨트롤러에 추가한 `searchDto.toQuery()` 한 줄에서 의문이 들었다. 검색 요청을 받는 DTO와 유스케이스에 넘길 Query를 펼쳐 보니 판매자 ID, 상호명, 등록일 범위까지 일곱 필드가 같았다. 값을 그대로 복사할 거라면 왜 한 번 더 변환할까? QueryDSL을 쓰려면 꼭 필요한 과정일까?

판매자 10번이 상호명에 **김밥**이 들어간 신청서를 10건씩 보다가 두 번째 페이지를 열었다고 하자. 검색창에는 상호명만 입력했다. 그러면 DB는 누구의 신청서를 찾아야 할까? TableLink에서는 로그인한 판매자의 ID로 검색 범위를 제한한다. 그 과정에서 HTTP 요청 형식은 컨트롤러에 남기고, 검색에 필요한 값만 유스케이스에 전달하려고 두 객체를 나눴다.

## 1. 변경 전에는 검색 DTO가 어디까지 내려갔을까?

아래는 `backoffice/onboarding`에서 목록 검색과 직접 관련된 파일만 추린 구조다.

| 역할 | 리팩토링 전 | 리팩토링 후 |
|---|---|---|
| HTTP 요청 받기 | `controller/OnboardingController.java` | `presentation/controller/OnboardingController.java` |
| 검색 요청 형식 | `dtos/SellerApplicationSearchDto.java` | `presentation/dtos/SellerApplicationSearchDto.java` |
| 목록 검색 수행 | `service/OnboardingService.java` | `application/service/SearchSellerApplicationsService.java` |
| 검색 데이터 정의 | 서비스와 저장소가 요청 DTO와 `Pageable` 사용 | `application/query/`의 검색 조건과 페이지 요청, `application/result/PageResult.java` |
| DB 조회 연결 | 서비스가 저장소를 직접 호출 | `application/port/out/SearchSellerApplicationsPort.java`와 `infrastructure/persistence/SellerApplicationSearchAdapter.java` |
| QueryDSL 조회 | `repository/SellerApplicationRepositoryImpl.java` | `infrastructure/persistence/repository/SellerApplicationRepositoryImpl.java` |

기존에는 컨트롤러에서 받은 검색 DTO가 서비스와 저장소를 차례로 거쳤다.

```mermaid
flowchart TD
    A["OnboardingController<br/>검색 DTO와 Pageable 수신"]
    B["OnboardingService<br/>getApplications"]
    C["SellerApplicationRepository"]
    D["QueryDSL 저장소 구현체"]
    E["DB"]
    A -->|"검색 DTO와 Pageable"| B
    B -->|"같은 검색 DTO와 Pageable"| C
    C --> D --> E
```

저장소가 검색 DTO를 입력으로 받으면 HTTP 요청 형식을 바꿀 때 저장소 메서드도 영향을 받을 수 있다. 이번 리팩토링에서는 컨트롤러에서 HTTP 입력을 변환하고, 유스케이스에서 조회 범위를 결정하고, 저장소에서 DB 조건을 만드는 방식으로 책임을 나눴다.

## 2. 변경 후에는 누가 조회 범위를 결정할까?

변경 전 컨트롤러는 요청자 정보를 담은 `Passport`를 받았지만 목록 조회 서비스에는 검색 DTO와 페이지 정보만 넘겼다. 현재는 로그인한 사용자의 정보도 검색 유스케이스에 전달한다. 판매자 10번이 판매자 ID를 생략하면 10번으로 범위를 제한하고, 다른 판매자의 ID를 지정하면 DB에 도달하기 전에 요청을 거절한다.

```mermaid
flowchart TD
    A["컨트롤러"] -->|"입력 포트로 검색 요청"| B["검색 서비스"]
    B --> C{"SellerAccess<br/>조회 범위 확인"}
    C -->|"권한 없음"| D["접근 거절 · HTTP 403"]
    C -->|"허용"| E["검색 서비스가 판매자 ID 반영"]
    E -->|"출력 포트로 조회 요청"| F["검색 어댑터"]
    F --> G["저장소 · QueryDSL"]
    G --> H[("DB")]
```

### 코드에서 흐름 따라가기

| 클래스 또는 포트 | 맡은 역할 |
|---|---|
| `OnboardingController` | HTTP 요청을 읽고 검색 DTO와 페이지 정보를 애플리케이션 입력으로 변환한다. |
| `SearchSellerApplicationsUseCase` | 입력 포트다. 컨트롤러가 어떤 입력으로 목록을 검색할 수 있는지 정의한다. |
| `SearchSellerApplicationsService`와 `SellerAccess` | 서비스가 검색을 조율하고, `SellerAccess`가 요청자 역할에 따라 사용할 판매자 ID를 결정하거나 요청을 거절한다. |
| `SearchSellerApplicationsPort` | 출력 포트다. 유스케이스가 저장소에 어떤 검색을 요청하고 어떤 결과를 받는지 정의한다. |
| `SellerApplicationSearchAdapter` | 출력 포트를 구현한다. `PageQuery`를 Spring Data의 `PageRequest`로 바꾸고, 조회 결과를 `PageResult`로 돌려준다. |
| `SellerApplicationRepositoryImpl` | 검색값을 QueryDSL 필터로 만들고, 같은 필터로 목록과 전체 건수를 조회한다. |

## 3. 같은 필드인데 왜 DTO와 Query를 나눴을까?

TableLink의 `OnboardingController.searchApplication()`은 GET 요청의 본문에서 검색 DTO를 받고, URL의 `?page=1&size=10`은 Spring이 `Pageable`로 해석한다. 요청자 정보는 `Passport`로 들어온다. 아래 코드는 이 세 입력을 유스케이스에 맞게 변환한다.

```java
PageQuery pageQuery = new PageQuery(
        pageable.getPageNumber(),
        pageable.getPageSize()
);

PageResult<SellerApplicationDetail> result =
        searchSellerApplicationsUseCase.search(
                sellerAccess(passport), searchDto.toQuery(),
                pageQuery
        );
```

여기서 검색 DTO의 `toQuery()`를 열어 보면 실제로 일곱 값을 그대로 전달한다.

```java
public SearchSellerApplicationsQuery toQuery() {
    return new SearchSellerApplicationsQuery(
            id, sellerId, registrationNumber, businessName, owner,
            createdFrom, createdTo
    );
}
```

DTO에는 `@JsonFormat`으로 요청 날짜의 형식을 지정한다. `SearchSellerApplicationsQuery`는 검색에 필요한 값만 묶은 Java `record`다. 예를 들어 API에서 상호명을 `storeName`으로 받도록 바꾸더라도 변환할 때 그 값을 기존 `businessName` 자리에 넣을 수 있다. 검색 서비스와 저장소는 계속 같은 이름을 사용한다.

이 변환은 TableLink에서 HTTP 요청 형식과 검색 조건을 분리하기 위해 선택했다. Query는 유스케이스 입력에 붙인 이름이다. QueryDSL은 뒤에서 이 값을 읽어 DB 조건을 작성할 때 쓰는 라이브러리다. 두 객체를 분리한 대가로 필드가 늘 때 매핑도 챙겨야 하지만, HTTP 형식이 바뀔 때 수정할 범위를 줄일 수 있다.

## 4. 입력하지 않은 판매자 ID는 어디서 생겼을까?

`SellerAccess`에는 요청자의 ID와 역할이 담긴다. `SearchSellerApplicationsService.search()`가 이 정보와 요청한 판매자 ID를 함께 사용한다.

```java
Long sellerId = access.forSearch(query.sellerId());

return searchPort.search(
        query.withSellerId(sellerId),
        pageQuery
);
```

| 요청자 | 요청한 판매자 ID | 유스케이스의 처리 |
|---|---|---|
| 판매자 10 | 생략 또는 10 | 판매자 10으로 검색한다. |
| 판매자 10 | 20 | `ACCESS_DENIED`를 발생시키고 검색 포트를 호출하지 않는다. |
| 관리자 | 20 | 판매자 20으로 검색한다. |
| 관리자 | 생략 | 판매자 ID 필터 없이 검색한다. 다른 검색 조건은 적용된다. |

관리자는 코드의 `MASTER`에 해당한다. 일반 사용자 `NORMAL`의 목록 요청은 거절된다. `SellerAccess.forSearch()`가 허용한 판매자 ID를 반환하면 `withSellerId()`는 다른 여섯 필드를 유지한 새 검색 객체를 만든다. `record`의 구성 요소를 직접 덮어쓰지 않고 새 값을 넣은 객체를 돌려주는 방식이다.

| 시점 | sellerId | businessName |
|---|---|---|
| 검색 DTO 및 최초 Query | `null` | 김밥 |
| 판매자 10번의 권한을 적용한 Query | `10` | 김밥 |

## 5. 어댑터는 어떻게 QueryDSL 검색을 호출할까?

`SellerApplicationSearchAdapter`는 출력 포트를 구현한다. 여기서 `PageQuery`의 페이지 번호와 크기를 Spring Data의 `PageRequest`로 바꾼다. 그런데 어댑터가 주입받은 타입은 `SellerApplicationRepository`다. 어떻게 여기에 직접 작성한 검색 메서드가 보일까?

```mermaid
flowchart TD
    A["검색 어댑터"] -->|"searchApplication 호출"| R["SellerApplicationRepository"]
    R -->|"상속"| J["JpaRepository"]
    R -->|"상속"| C["SellerApplicationRepositoryCustom"]
    I["SellerApplicationRepositoryImpl"] -.->|"구현"| C
    I --> Q["JPAQueryFactory"]
```

이 그림은 타입 관계를 보여 준다. 기본 저장소 기능은 `JpaRepository`에서 온다. 검색 메서드는 `SellerApplicationRepositoryCustom`이 선언하고 `SellerApplicationRepositoryImpl`이 구현한다. Spring Data가 이 구현을 저장소 프록시에 연결하므로 어댑터는 같은 저장소를 통해 검색 메서드도 호출할 수 있다.

## 6. 김밥이라는 검색어가 어떻게 필터가 될까?

`buildFilters(query)`는 값이 들어온 항목마다 조건을 만들어 `BooleanBuilder`에 추가한다. 판매자 ID와 상호명에 해당하는 두 조건을 발췌했다.

```java
if (query.sellerId() != null) {
    filters.and(sellerApplicationJpaEntity.sellerId.eq(query.sellerId()));
}
// 중간의 사업자 등록번호 조건은 생략
if (query.businessName() != null) {
    filters.and(sellerApplicationJpaEntity.businessName.containsIgnoreCase(query.businessName()));
}
```

두 조건은 AND로 연결된다. 판매자 10번의 ‘행복김밥’은 포함되지만 판매자 20번의 ‘행복김밥’과 판매자 10번의 ‘행복국수’는 제외된다. 이 필터가 아래 두 쿼리에 똑같이 들어간다.

```java
BooleanBuilder filters = buildFilters(query);

List<SellerApplicationJpaEntity> applications = queryFactory
        .selectFrom(sellerApplicationJpaEntity)
        .where(filters)
        .orderBy(
                sellerApplicationJpaEntity.createdAt.desc().nullsLast(),
                sellerApplicationJpaEntity.id.desc()
        )
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .fetch();

Long total = queryFactory
        .select(sellerApplicationJpaEntity.count())
        .from(sellerApplicationJpaEntity)
        .where(filters)
        .fetchOne();
```

두 쿼리 모두 `.where(filters)`로 판매자 10번의 신청서 중 상호명에 ‘김밥’이 들어간 것만 고른다.

- **목록 조회**의 `.fetch()`는 검색 조건에 맞는 입점 신청서 중 요청한 페이지에 해당하는 신청서를 조회해 리스트(`List<SellerApplicationJpaEntity>`)로 반환한다.
- **전체 건수 조회**의 `.fetchOne()`은 `count()`로 계산한 신청서 수를 숫자 하나로 반환한다. 이 쿼리에는 페이지 범위를 지정하지 않는다.

목록에만 판매자 조건을 적용하면 다른 판매자의 신청서가 전체 건수에 섞일 수 있다.

목록은 등록일이 최신인 순서로 가져오며 등록일이 없는 신청서은 뒤에 둔다. 등록일이 같으면 ID가 큰 순서로 정렬한다. 이렇게 두 번째 기준을 두면 데이터가 같은 상태에서 페이지를 나눌 때 등록일이 같은 신청서도 순서가 정해진다.

## 7. 두 번째 페이지에 한 건인데 전체는 왜 11건일까?

판매자 10번의 신청서 중 상호명에 ‘김밥’이 들어간 신청서가 총 11건이라고 가정하자. 한 화면에 최대 10건씩 보여 주면 두 페이지가 필요하다.

| 화면에서 보는 페이지 | 코드의 페이지 번호 | 이 페이지에 담기는 신청서 |
|---|---:|---|
| 첫 번째 페이지 | 0 | 1~10번째 신청서, 총 10건 |
| 두 번째 페이지 | 1 | 11번째 신청서, 총 1건 |

`PageRequest.of(1, 10)`은 두 번째 페이지에서 최대 10건을 달라는 뜻이다. 앞의 10건을 건너뛰면 남은 신청서는 한 건이다. 따라서 **현재 페이지에는 1건, 검색 조건에 맞는 전체 결과는 11건**이라고 응답한다.

앞에서 본 `page=1&size=10`이 `PageQuery(1, 10)`을 거쳐 어댑터에 도착한다. 여기서 `offset = 페이지 번호 × 페이지 크기 = 1 × 10 = 10`이고 `limit = 10`이다. 전체 11건은 이 계산과 별개로 같은 검색 조건을 만족한 신청서 수다.

## 8. DB 결과는 어떤 형태로 화면에 돌아갈까?

```mermaid
flowchart TD
    A["저장소 · JPA 엔티티 페이지"] --> B["검색 어댑터<br/>엔티티를 상세 정보로 변환"]
    B --> C["PageResult<br/>목록 1건과 전체 건수 11"]
    C --> D["유스케이스를 거쳐 컨트롤러로 반환"]
    D --> E["응답 DTO 목록과 원래 Pageable<br/>PageImpl 생성"]
    E --> F["ApiResponse"]
```

검색 어댑터는 `SellerApplicationDetailMapper.toDetail()`로 각 엔티티를 변환한다. `PageResult`에는 목록과 전체 건수가 들어간다. 그럼 응답에서 두 번째 페이지라는 정보는 어디서 가져올까? 컨트롤러가 처음 받은 `pageable`을 다시 사용한다.

```java
Page<SellerApplicationResponseDto> response = new PageImpl<>(
        result.content().stream()
                .map(SellerApplicationResponseDto::fromDetail)
                .toList(),
        pageable,
        result.totalElements()
);
```

Spring Data의 페이지 타입은 저장소와 HTTP 응답을 구성하는 코드에서 쓰인다. 그 사이의 검색 유스케이스는 `PageQuery`와 `PageResult`로 페이지 정보를 주고받는다.

## 9. 검색 테스트가 통과하면 어디까지 확인한 걸까?

실제 테스트에서는 검색어로 ‘식당’을 사용한다. `SellerAccessFlowTest`는 MockMvc로 요청을 보내 역할별로 검색 포트까지 전달된 판매자 ID, 검색어, 페이지 정보를 검증한다. 판매자 10번이 20번을 지정한 경우에는 HTTP 403과 검색 포트 호출이 없다는 점도 확인한다.

`SearchSellerApplicationsServiceTest`는 Mockito로 검색 포트가 신청서 한 건과 전체 건수 11을 반환하도록 설정한다. 아래는 그 테스트의 일부다.

```java
PageResult<SellerApplicationDetail> expected =
        new PageResult<>(List.of(detail), 11L);

when(searchPort.search(query, pageQuery))
        .thenReturn(expected);

// When — 목록 검색 유스케이스를 실행한다.
PageResult<SellerApplicationDetail> actual =
        service.search(new SellerAccess(10L, SellerAccess.Role.SELLER), query, pageQuery);

// Then — 검색 조건과 페이지 정보가 전달되고 조회 결과가 일치한다.
verify(searchPort).search(query, pageQuery);
assertEquals(List.of(detail), actual.content());
assertEquals(11L, actual.totalElements());
```

`verify`는 포트에 전달한 검색 조건과 페이지 요청을 확인한다. `assertEquals`는 서비스가 반환한 항목과 전체 건수를 확인한다. `11L`은 테스트에서 준비한 전체 건수이며 `L`은 Java의 `long` 타입 표기다. 결과가 없을 때 빈 목록과 전체 건수 0을 반환하는 테스트도 있다.

그런데 저장소에서 판매자 필터 한 줄이 사라져도 이 테스트들은 통과할 수 있다. 검색 포트에서 미리 정한 결과가 돌아오기 때문이다. [이전 Mockito 글](https://ktkt1413.github.io/dagyeom.log/posts/tablelink-mockito-test/)에서 다룬 검증 범위를 실제 검색에 대입하면 다음과 같은 저장소 테스트를 설계할 수 있다.

> 판매자 10번의 ‘김밥’ 신청서 11건과 다른 판매자의 ‘김밥’ 신청서 1건, 판매자 10번의 ‘국수’ 신청서 1건을 저장한다. 판매자 10번의 두 번째 페이지를 조회했을 때 결과가 한 건이고 10번 소유이며 상호명에 ‘김밥’이 들어가는지, 전체 건수가 11인지 함께 확인한다.

처음 본 `toQuery()`에서는 값이 그대로 복사됐다. 실제로 판매자 ID가 정해지는 곳은 `SellerAccess`였고, 그 값이 목록과 전체 건수 양쪽에 적용되는 곳은 저장소였다. 다음에 검색 결과가 이상하다면 우선 **포트에 전달된 조건**을 확인하고, 그 조건이 맞으면 **두 쿼리에 적용한 필터**를 확인할 수 있다.

전후 비교는 TableLink 백오피스의 `6a98afa`와 `c4ca4eb`를 기준으로 했다.
