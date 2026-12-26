---
title: "클린 아키텍처와 헥사고날 아키텍처는 어떻게 연결될까?"
subtitle: "TableLink의 좌석 예약과 입점 신청 조회로 이해하는 엔티티, 포트, 어댑터"
description: "TableLink의 좌석 예약 규칙과 입점 신청 조회 코드를 따라가며 JPA 엔티티, 입력·출력 포트, 호출 흐름과 소스 코드 의존성의 차이를 정리한다."
categories: [Architecture, Application Architecture]
tags: [concept, clean-architecture, hexagonal-architecture, dependency-inversion, tablelink]
toc: true
mermaid: true
comments: true
---

TableLink의 좌석 예약 코드를 읽다가 두 가지 질문이 생겼다. 좌석이 부족하면 예약을 거절한다는 규칙은 어디에 있어야 할까? 그리고 Redis에서 좌석 수를 읽어 오는데, 왜 Redis에 연결하는 클래스를 **출력** 어댑터라고 부를까?

첫 번째 질문은 **어떤 코드가 업무 규칙을 맡는지**, 두 번째는 **누가 먼저 일을 요청하는지**에 관한 것이었다. 좌석 예약 코드에서 규칙을 찾아보고, Backoffice의 입점 신청 조회 코드에서 실제 포트와 어댑터를 따라가 봤다. 입점 신청 조회는 글을 작성할 당시 로컬에서 리팩터링 중이던 코드다.

## 1. SeatSlots에는 무엇이 들어 있을까?

음식점의 오후 7시 예약 시간대를 하나 떠올려 보자. 잔여 좌석이 4석에서 2석으로 줄어도 같은 시간대다. 무엇이 바뀌었고 무엇이 같은지를 코드로 표현한 예가 TableLink의 JPA 엔티티 `SeatSlots`다. 실제 클래스에서 필요한 필드만 발췌했다.

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

private LocalDateTime startTime;
private LocalDateTime endTime;

private Integer availableSeats;
```

`id`는 슬롯을 식별하고, `availableSeats`는 예약에 따라 달라지는 상태다. 실제 클래스에는 JPA의 `@Entity`와 `@Table(name = "seat_slots", ...)`가 붙어 있어 데이터베이스 테이블에 매핑된다.

여기서 **JPA 엔티티**와 **클린 아키텍처의 Entities**라는 표현이 겹친다. JPA 엔티티는 영속성 매핑에서 쓰는 개념이다. 클린 아키텍처의 Entities는 여러 유스케이스에 걸쳐 적용되는 핵심 업무 규칙을 표현한다. TableLink의 `SeatSlots`에 `@Entity`가 붙어 있다는 사실은 이 클래스가 JPA로 관리된다는 것을 알려 준다. 예약 규칙이 어디에 있는지는 실제 호출 코드를 읽어야 알 수 있다.

## 2. 예약 규칙과 예약을 처리하는 방법

`SeatSlotsService.reserveSlot()`의 첫 부분이다.

```java
if (count < 1 || count > 4) {
    throw new BusinessException(ErrorCode.INVALID_SEAT_COUNT);
}
```

**한 번에 예약할 수 있는 좌석은 1~4석이다.** Redis를 쓰든 다른 저장소를 쓰든 적용할 수 있는 업무 규칙이다. 비슷해 보이는 실패도 원인은 다르다.

| 상황 | 결과 |
| --- | --- |
| 잔여 10석, 요청 5석 | 요청 수가 허용 범위를 벗어나 `INVALID_SEAT_COUNT` |
| 잔여 2석, 요청 3석 | 요청 수는 유효하지만 좌석이 부족해 `INSUFFICIENT_SEATS` |
| 잔여 4석, 요청 2석 | 좌석 차감이 성공하면 잔여 2석을 DB에 저장 |

표는 Redis와 DB의 잔여 좌석 수가 일치하고 저장이 정상적으로 끝나는 단일 요청을 가정한다. 두 번째 사례에서 잔여 좌석이 충분한지 판단하는 곳은 Redis Lua 스크립트다. 스크립트는 잔여 좌석이 충분할 때만 `DECRBY`로 차감하고, 부족하면 `0`을 반환한다. 서비스는 이 결과를 받아 좌석 부족 예외로 바꾼다. **“잔여 좌석보다 많이 예약할 수 없다”는 규칙**과 **“그 확인과 차감을 Redis에서 원자적으로 실행한다”는 구현 방법**을 구분할 수 있다.

**그림 1. TableLink의 좌석 예약에서 규칙이 실행되는 위치**

```mermaid
flowchart TD
    A["예약 요청"] --> B{"요청 수가 1~4석인가?"}
    B -->|아니오| C["요청 좌석 수 오류"]
    B -->|예| D["DB에서 대상 슬롯 찾기"]
    D -->|없음| E["좌석 슬롯 없음"]
    D -->|있음| F["Redis Lua에서 잔여 확인과 차감 실행"]
    F --> G{"Lua 반환값"}
    G -->|"0"| H["잔여 좌석 부족"]
    G -->|"-1"| J["Redis 잔여 좌석 데이터 없음"]
    G -->|"1"| I["DB에 변경된 잔여 좌석 수 저장"]
```

*일반적인 처리 경로를 보여준다. 분산 락 획득, Redis 초기화, 트랜잭션 완료 후 동기화 같은 세부 단계는 그림에서 생략했다.*

아래 네 가지 질문으로 나누면 계층의 역할이 보인다. 현재 코드를 네 패키지로 옮겼다는 뜻은 아니며, 추후 경계를 그려 보기 위한 기준이다.

| 관심사 | 질문 | 좌석 예약에서 맡을 일 |
| --- | --- | --- |
| Presentation | 요청과 응답을 어떻게 주고받는가? | HTTP에서 슬롯 ID와 요청 좌석 수를 받아 전달한다. |
| Application | 이 작업을 어떤 순서로 진행하는가? | 요청을 검사하고 슬롯을 찾은 뒤, 좌석 차감과 저장을 조율한다. |
| Domain | 업무상 무엇이 허용되는가? | 잔여 좌석을 초과한 예약을 거절한다는 규칙과 슬롯 상태 변화를 표현한다. |
| Infrastructure | 외부 기술과 어떻게 연결하는가? | Redis 스크립트를 호출하고 DB에 변경을 반영한다. |

규칙을 도메인 코드에서 표현하더라도 동시 요청에서의 보장은 따로 설계해야 한다. 예를 들어 마지막 1석에 두 요청이 동시에 들어오면 한 요청만 성공해야 한다. 이 코드에서 Lua가 원자적으로 처리하는 범위는 Redis 안의 확인과 차감까지다. 서비스는 락을 얻기 전에 DB에서 슬롯을 읽고, 차감에 성공하면 그 객체의 잔여 수에서 요청 수를 뺀 뒤 저장한다. 동시 요청에서 그 값이 여전히 최신인지, DB 저장 실패 시 두 저장소의 값이 일치하는지는 별도의 검증이 필요하다.

## 3. 입력과 출력의 기준은 요청을 시작하는 쪽이다

### 왜 헥사고날이라고 부를까?

**헥사고날 아키텍처(Hexagonal Architecture)**와 **포트와 어댑터(Ports and Adapters)**는 같은 아키텍처를 가리키는 이름이다. `Hexagonal`은 ‘육각형’을 뜻한다. 육각형은 **애플리케이션을 가운데에 두고, HTTP나 테스트, 데이터베이스와 같은 외부 연결이 포트를 통해 그 경계를 통과한다**는 것을 보여 주는 그림이다. 육각형에는 면이 여섯 개 있지만, 실제 포트의 개수는 애플리케이션에 필요한 연결에 따라 정한다.

**육각형 개념도. 포트를 통해 애플리케이션 안팎을 연결하는 방식**

```mermaid
flowchart LR
    APP@{ shape: hex, label: "애플리케이션<br/>입점 신청 조회 유스케이스 구현" }
    HTTP["HTTP 컨트롤러"] -->|"입력 포트"| APP
    TEST["유스케이스 테스트"] -->|"같은 입력 포트"| APP
    APP -->|"출력 포트"| JPA["JPA 어댑터"]
    JPA --> DB[("데이터베이스")]
```

*컨트롤러와 테스트는 같은 입력 포트에 선언된 메서드를 호출한다. 실행 시에는 그 포트를 구현한 입점 신청 조회 유스케이스가 요청을 처리한다. 오른쪽에서는 애플리케이션이 출력 포트를 통해 조회를 요청하고, JPA 어댑터가 데이터베이스에 연결한다. 화살표는 요청 방향이다.*

**포트**는 경계를 넘을 때 따르는 약속이고, **어댑터**는 그 약속을 구체적인 기술에 연결하는 코드다. TableLink의 입점 신청 조회를 예로 들면 다음과 같다.

| 경계 | 포트가 답하는 질문 | 어댑터가 맡는 일 |
| --- | --- | --- |
| 입력 | 앱에 무슨 일을 요청할 수 있는가? | 컨트롤러가 HTTP 요청에서 신청 ID를 꺼내 조회 유스케이스를 호출한다. |
| 출력 | 앱이 외부에 무슨 일을 요청하는가? | JPA 어댑터가 신청 정보를 읽어 달라는 요청을 실제 DB 조회로 연결한다. |

### TableLink의 조회 흐름 따라가기

처음 질문으로 돌아가 보자. 앱이 Redis에 잔여 좌석 확인과 차감을 요청한다면 호출의 출발점은 앱이다. 이 기능을 포트로 분리할 때 Redis와 연결하는 클래스가 출력 어댑터가 되는 이유다. 현재 좌석 서비스는 Redisson을 직접 호출한다. **현재 TableLink에서 `getSlots()`는 DB를 조회하고, `reserveSlot()`은 예약 과정에서 Redis를 사용한다.**

포트가 실제 코드에서 어떻게 드러나는지는 Backoffice의 입점 신청 조회를 보면 더 명확하다. 다음 그림은 호출 흐름이다.

**그림 2. Backoffice 입점 신청 조회의 실행 흐름**

```mermaid
flowchart TD
    A["HTTP 요청"] --> B["OnboardingController<br/>입력 어댑터"]
    B --> C
    subgraph APP["애플리케이션"]
        direction TB
        C["GetSellerApplicationUseCase<br/>입력 포트"] --> D["GetSellerApplicationService<br/>유스케이스 구현"]
        D --> E["LoadSellerApplicationPort<br/>출력 포트"]
    end
    E --> F["SellerApplicationReadAdapter<br/>출력 어댑터"]
    F --> G["Spring Data 저장소"] --> H[("DB")]
```

*위에서 아래로 요청을 따라간다. 포트를 지나는 화살표는 계약을 통해 호출한다는 뜻이다. 실제 메서드는 연결된 구현체에서 실행되고, 조회 결과는 각 호출을 거슬러 반환된다.*

컨트롤러는 `getSellerApplicationUseCase.getById(id)`를 호출한다. **앱 바깥에서 앱의 일을 시작**하므로 이 기능의 계약이 입력 포트다. 반대로 서비스는 조회를 진행하다가 신청 정보를 읽어 달라고 요청한다. **앱 안쪽이 외부 데이터를 요청**하므로 이 계약이 출력 포트다. DB에서 읽은 데이터는 다시 서비스로 돌아온다. 방향은 **어느 쪽이 호출을 시작하는지**를 기준으로 정한다.

실제 `GetSellerApplicationService`의 메서드를 보면 두 포트의 역할을 한 번에 읽을 수 있다.

```java
@Override
@Transactional(readOnly = true)
public SellerApplicationDetail getById(Long id) {
    return loadSellerApplicationPort.findActiveById(id)
            .orElseThrow(() -> new BusinessException(ErrorCode.APPLICATION_NOT_FOUND));
}
```

`getById`는 입력 포트에 선언된 메서드이고, 그 안의 `findActiveById`는 출력 포트에 선언된 메서드다. 어댑터는 `findByIdAndDeletedAtIsNull`로 삭제되지 않은 신청을 찾아 상세 조회 모델로 변환한다. 조회 결과가 비어 있을 때 `APPLICATION_NOT_FOUND`로 처리하는 결정은 서비스가 맡는다.

## 4. 실행할 때 호출하는 쪽과 코드가 참조하는 쪽

### 안쪽 정책은 무엇인가?

입점 신청 ID를 받아 상세 정보를 돌려주는 일은 애플리케이션의 책임이다. 이를 위해 신청 정보를 읽는 기능이 필요하다. 반면 어떤 JPA 메서드를 호출하고 조회 결과를 어떻게 변환할지는 영속성 구현이 맡는다. 이 글에서 말하는 안쪽과 바깥쪽은 이 **업무 동작과 기술 구현 사이의 경계**를 가리킨다.

### 서비스가 참조하는 타입을 확인하기

서비스에 다음과 같은 필드가 있다고 가정해 보자.

```java
private final SellerApplicationReadAdapter readAdapter;
```

이렇게 선언하면 조회 서비스가 바깥쪽 어댑터의 구체 타입을 직접 사용한다. 어댑터를 다른 클래스로 교체하면 서비스의 필드 타입과 생성자에도 변경이 필요할 수 있다.

TableLink에서 읽은 코드의 구조를 간략히 표현하면 다음과 같다.

```java
// GetSellerApplicationService의 필드 타입
private final LoadSellerApplicationPort loadSellerApplicationPort;
```

```java
// SellerApplicationReadAdapter의 클래스 선언
public class SellerApplicationReadAdapter implements LoadSellerApplicationPort {
    // 저장소를 조회하는 메서드 구현
}
```

서비스는 안쪽에서 정의한 포트를 참조하고, 어댑터는 그 포트를 구현한다. 소스 코드가 상대 타입을 사용하거나 구현하는 방향을 화살표로 그리면 다음과 같다.

**그림 3. 입점 신청 조회 코드가 참조하는 타입**

```mermaid
flowchart TB
    subgraph CORE["안쪽 · 애플리케이션"]
        direction TB
        S["GetSellerApplicationService"]
        P["LoadSellerApplicationPort"]
        S -->|"필드 타입으로 사용"| P
    end
    A["바깥쪽 · SellerApplicationReadAdapter"] -->|"implements"| P
```

*두 화살표 모두 포트를 가리킨다. 서비스는 포트 타입을 사용하고, 어댑터는 그 타입을 구현한다.*

**바깥쪽 어댑터가 안쪽의 계약을 따른다.** 이 구조에서는 저장 기술을 바꿔도 같은 계약을 지키는 구현체를 연결하면 서비스 코드의 변경 범위를 줄일 수 있다. 이 사례에서 의존성 역전이 일어나는 지점이다.

### 실행할 때는 어떻게 어댑터가 호출될까?

Spring이 포트 구현체인 `SellerApplicationReadAdapter`를 서비스에 주입한다. 여기서 역전한 의존성은 저장소 접근에 관한 것이다. 서비스에는 여전히 Spring의 `@Service`와 `@Transactional`이 쓰인다. 서비스가 포트의 메서드를 호출하면 실제로는 주입된 어댑터의 메서드가 수행된다.

| 관점 | 확인하는 것 | 이 사례에서의 방향 |
| --- | --- | --- |
| 실행 중 호출 | 요청이 어떤 객체를 거치는가? | 조회 서비스 → 어댑터 → DB |
| 소스 코드 의존성 | 각 클래스가 어떤 타입을 참조하는가? | 서비스와 어댑터 → 애플리케이션의 포트 |

이 차이는 테스트에도 드러난다. 같은 포트를 구현한 테스트용 객체가 빈 조회 결과를 반환하게 하면, DB 없이도 **신청이 없을 때 서비스가 어떻게 처리하는지** 확인할 수 있다. 실제 쿼리와 데이터 매핑은 어댑터에서 별도로 검증한다.

### 포트의 메서드와 JPA 저장소의 메서드

공부하면서 학습용 예약 저장 예제의 `ReservationRepository`와 `ReservationJpaRepository`가 모두 인터페이스라 헷갈렸다. 이름보다 **누가 그 계약을 쓰고 누가 구현하는지**를 보면 구분하기 쉽다.

| 이름 | 맡는 역할 |
| --- | --- |
| `ReservationRepository` | 유스케이스가 필요로 하는 예약 저장·조회 계약 |
| `ReservationPersistenceAdapter` | 위 계약을 구현하고 도메인 객체와 JPA 엔티티 간 변환을 조율하는 클래스 |
| `ReservationJpaRepository` | Spring Data JPA가 구현을 제공하며 어댑터에서 사용하는 영속성 인터페이스 |

예제에서 어댑터의 `@Override save()`는 `ReservationRepository`에 선언된 메서드의 구현이다. 메서드 안에서 호출하는 `jpaRepository.save(entity)`는 JPA 저장소의 동작이다. 이름이 같아도 앞의 메서드는 유스케이스가 사용하는 계약이고, 안쪽 호출은 그 계약을 수행하는 방법이다. 이 표의 예약 클래스 이름은 학습 예제이며, 앞 절의 입점 신청 클래스는 TableLink 로컬 코드에서 읽은 이름이다.

## 5. 두 아키텍처를 함께 읽기

### 4계층으로 보면 어느 층에 책임이 있을까?

아래는 클린 아키텍처의 의존성 규칙을 **Presentation, Application, Domain, Infrastructure**라는 프로젝트 계층에 적용한 예다. 이 네 이름이 클린 아키텍처 원전의 원과 일대일로 대응하는 것은 아니다. 앞서 본 입점 신청 조회를 이 구조에 놓고 업무 규칙과 외부 기술의 위치를 비교해 보자.

**그림 4. 4계층의 책임과 소스 코드 의존성**

```mermaid
flowchart TD
    PRES["Presentation<br/>HTTP 요청과 응답 변환"]
    APP["Application<br/>입점 신청 조회 유스케이스와 포트"]
    DOM["Domain<br/>신청 상태와 업무 규칙"]
    INF["Infrastructure<br/>JPA 조회와 데이터 변환"]
    PRES -->|"입력 포트를 호출"| APP
    APP -.->|"업무 규칙이 필요한 경우 사용"| DOM
    INF -->|"출력 포트를 구현"| APP
```

*화살표는 코드가 참조하는 방향이다. 실행 중에는 Presentation에서 조회가 시작되고, Application이 출력 포트를 호출하면 연결된 Infrastructure 구현이 DB를 조회한다. 상세 조회처럼 읽기 모델로 충분한 경로에서는 Domain 객체를 매번 거칠 필요가 없다.*

### 헥사고날로 보면 경계를 어떻게 넘을까?

헥사고날에서는 같은 조회에서 **외부가 앱을 호출하는 곳**과 **앱이 외부 기능을 요청하는 곳**을 구분한다. 그림 2가 실제 클래스 이름으로 실행 흐름을 보여 준다면, 아래 그림은 테스트가 HTTP와 DB를 각각 어디에서 대체할 수 있는지 보여 준다.

**그림 5. 헥사고날의 입출력 경계와 테스트 연결**

```mermaid
flowchart LR
    HTTP["HTTP 컨트롤러"] --> IN
    TEST["유스케이스 테스트"] --> IN
    subgraph CORE["애플리케이션 내부"]
        direction LR
        IN["입력 포트"] --> USE["입점 신청 조회"]
        USE --> OUT["출력 포트"]
    end
    OUT --> ADAPTER["JPA 조회 어댑터"]
    ADAPTER --> DB[("DB")]
    OUT -.->|"테스트에서 대체"| DOUBLE["테스트용 구현"]
```

*운영에서는 HTTP 컨트롤러가 입력 포트를 호출하고 JPA 어댑터가 출력 포트를 구현한다. 유스케이스 테스트에서는 HTTP 없이 입력 포트를 호출할 수 있고, DB 없이 정해진 조회 결과를 주는 구현을 연결할 수 있다. 실제 쿼리와 매핑은 어댑터 테스트에서 확인한다.*

| 관점 | 같은 조회에서 먼저 확인할 질문 |
| --- | --- |
| 4계층과 클린 아키텍처의 의존성 규칙 | 각 층이 무엇을 맡고, 조회 서비스가 참조하는 계약은 어디에 있는가? |
| 헥사고날 아키텍처 | 외부 요청은 어떤 포트로 들어오고, DB 접근은 어떤 포트와 어댑터를 통해 이루어지는가? |

좌석 예약을 리팩터링할 때도 같은 질문을 적용할 수 있다. 예를 들어 **“슬롯에 좌석이 충분하면 요청한 수만큼 원자적으로 차감한다”**는 계약을 먼저 정의하면, 유스케이스는 성공과 부족 결과를 처리하고 Redis 어댑터는 그 계약을 Lua로 구현할 수 있다. 이때 확인·차감을 별개 포트 호출로 쪼개면 Redis에서의 원자성 보장을 잃을 수 있다. 결국 포트를 설계할 때 먼저 물어야 할 질문은 “예약이 성공하려면 어떤 조건과 동작이 함께 보장돼야 할까?”다.

## 참고 자료

- [Robert C. Martin · The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Alistair Cockburn · Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture)
