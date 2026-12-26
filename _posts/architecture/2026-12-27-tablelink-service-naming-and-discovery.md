---
title: "TableLink의 네이밍과 Eureka 서비스 디스커버리"
subtitle: "입점 신청 패키지 변경부터 Backoffice의 Restaurant 호출까지"
description: "입점 신청서를 SellerApplication으로 바꾼 이유와 Backoffice가 음식점 등록 요청을 보낼 서버를 찾는 과정을 실제 코드로 따라간다."
categories: [Architecture]
tags: [tablelink, refactoring, service-discovery, eureka, openfeign]
mermaid: true
toc: true
comments: true
---

TableLink에서 `RestaurantServiceClient`를 `RestaurantClient`로 바꿨을 때, Backoffice가 찾는 서비스 ID는 그대로였다. Java에서 인터페이스를 부르는 이름은 바뀌었지만 Feign은 여전히 `@FeignClient`에 설정된 ID로 Restaurant을 찾았다.

입점 신청 코드를 클린 아키텍처로 옮길 때도 비슷한 질문이 생겼다. 기존 `application` 패키지와 새로 만들 애플리케이션 계층에 같은 이름을 쓰면, 경로만 읽고 두 역할을 구분할 수 있을까? 두 리팩터링에서 이름을 정한 기준은 **누가 이 이름을 읽고, 바꾸면 어디까지 영향이 가는가**였다.

## 1. Backoffice는 어떤 이름으로 음식점 서버를 찾을까?

Backoffice의 `RestaurantClient.java`에는 서버 주소가 한 줄도 없다.

```java
@FeignClient(name="tablelink-restaurant")
public interface RestaurantClient {
    @PostMapping("/restaurants")
    void registerRestaurant(
            @RequestBody RestaurantRequestDto dto
    );
}
```

여기서 서버를 찾을 때 쓰는 값은 `tablelink-restaurant`다. Restaurant의 `application.yml`을 열면 같은 값이 보인다.

```yaml
spring:
  config:
    import: "optional:file:.env[.properties]"
  application:
    name: tablelink-restaurant
```

**그림 1. 하나의 호출에 등장하는 세 가지 이름**

```mermaid
flowchart TD
    J["RestaurantClient"] -->|"Java에서 호출할 메서드"| M["registerRestaurant()"]
    M -->|"Feign의 대상 서비스 ID"| S["tablelink-restaurant"]
    A["Restaurant의 spring.application.name"] -->|"Eureka 등록에 사용"| S
    M -->|"HTTP 메서드와 경로"| P["POST /restaurants"]
```

Git 이력을 보면 Backoffice와 Restaurant의 클래스명을 변경한 커밋은 각각 `9ebcf80`, `05ec831`이다. 이후 `96f4f45`에서 등록하는 쪽과 찾는 쪽의 설정을 함께 바꿨다.

| 위치 | 변경 전 | 변경 후 |
|---|---|---|
| Restaurant의 애플리케이션 이름 | `real-matjip-restaurant` | `tablelink-restaurant` |
| Backoffice의 Feign 호출 대상 | `real-matjip-restaurant` | `tablelink-restaurant` |
| Backoffice 자신의 애플리케이션 이름 | `real-matjip-backoffice` | `tablelink-backoffice` |

마지막 행을 보면 Backoffice에는 자기 이름과 상대방 이름이 모두 필요하다. 자신을 등록할 때는 `tablelink-backoffice`, 음식점 서버를 찾을 때는 `tablelink-restaurant`를 사용한다.

그렇다면 Restaurant만 새 이름으로 등록하고 Backoffice가 계속 예전 이름을 찾으면 어떻게 될까? 이전 이름으로 남아 있는 인스턴스가 없다면 Backoffice는 호출 대상을 선택하지 못한다. 이때도 Eureka 대시보드에는 새 이름의 Restaurant이 정상적으로 보일 수 있다.

## 2. 입점 신청 패키지는 왜 onboarding이 됐을까?

기존 Backoffice에서 입점 신청 관련 코드만 추리면 다음과 같았다. 경로의 시작은 `com.tablelink.backoffice`다.

```text
application/
├── entity/
│   └── Application.java
└── service/
    └── ApplicationService.java
```

`ApplicationService`라는 이름만 보면 애플리케이션 계층의 서비스인지, 신청서를 처리하는 서비스인지 판단하기 어렵다. 그래서 먼저 업무 범위를 문장으로 적어 봤다.

> 판매자가 입점 신청서를 제출한다. 관리자가 신청서를 검토하고 승인하거나 거절한다. 음식점 입점을 승인하면 음식점 등록을 요청한다.

이 문장에서 입점 절차 전체와 그 과정에서 다루는 신청서 한 건은 이름을 따로 붙일 수 있었다.

| 이름을 붙일 대상 | 선택한 이름 | 이름을 읽고 알 수 있는 것 |
|---|---|---|
| 입점 업무를 모은 패키지 | `onboarding` | 신청부터 승인·거절까지의 업무 범위 |
| 입점 신청서 한 건 | `SellerApplication` | 누가 제출한 어떤 문서인지 |
| 신청서의 처리 상태 | `SellerApplicationStatus` | 이 상태가 어느 객체에 속하는지 |
| 입점 관련 업무를 처리하던 서비스 | `OnboardingService` | 여러 입점 절차를 처리한다는 점 |
| 단건 조회 계약 | `GetSellerApplicationUseCase` | 호출자가 요청할 수 있는 작업 |

`sellerApplication`은 코드에서 신청서 한 건을 담는 변수명으로 사용했다. 같은 개념을 타입으로 쓰면 대문자로 시작하는 `SellerApplication`이다. 실제 승인 코드에서 두 이름이 한 줄에 등장한다.

```java
SellerApplication sellerApplication = sellerApplicationRepository.findByIdAndDeletedAtIsNull(id)
        .orElseThrow(() -> new BusinessException(ErrorCode.APPLICATION_NOT_FOUND));
```

패키지 변경(`db601a4`), 엔티티와 상태 이름 변경(`3e4fef5`), 단건 조회 분리(`6a98afa`)를 거친 뒤의 구조다. 관련 파일만 표시했다.

```text
onboarding/
├── application/
│   ├── GetSellerApplicationUseCase.java
│   ├── GetSellerApplicationService.java
│   └── port/out/
│       └── LoadSellerApplicationPort.java
├── entity/
│   └── SellerApplication.java
└── service/
    └── OnboardingService.java
```

이제 `onboarding.application`을 왼쪽부터 읽으면 ‘입점 업무에서 유스케이스를 수행하는 계층’이 된다. 디렉터리 이름을 정할 때 **상위 디렉터리가 이미 알려 주는 정보와 하위 디렉터리가 새로 알려 줄 정보**를 나눠 본 이유다.

### 4계층으로 옮기면서 어떤 이름을 남겼을까?

[이전 글에서 살펴본 4계층](https://ktkt1413.github.io/dagyeom.log/posts/clean-architecture-and-hexagonal-tablelink/)을 입점 신청에 대입해 보면 각 층에서 대답하는 질문이 다르다.

| 계층 | 입점 신청에서 던질 질문 | TableLink에서 확인할 코드 |
|---|---|---|
| Presentation | HTTP 요청에서 신청서 ID를 어떻게 받을까? | `OnboardingController` |
| Application | 신청서를 조회하고, 결과가 없으면 어떻게 처리할까? | `GetSellerApplicationService` |
| Domain | 어떤 상태의 신청서만 승인을 시작할 수 있을까? | `SellerApplication.startApproval()` |
| Infrastructure | 실제 저장소에서는 어떻게 조회할까? | `LoadSellerApplicationPort`를 구현하는 쪽 |

표는 책임을 기준으로 읽은 것이다. 현재 단건 조회는 `onboarding.application`으로 분리했고, 승인 흐름은 `onboarding.service.OnboardingService`에 있다. 신청서 엔티티도 아직 `onboarding.entity`에 있다. 이렇게 전환 중인 코드에서는 **어떤 기능까지 분리했는지**를 디렉터리와 호출 코드 양쪽에서 확인해야 한다.

단건 조회를 예로 들어 보자. 호출자가 알아야 하는 내용은 인터페이스에 담았다.

```java
public interface GetSellerApplicationUseCase {
    SellerApplicationDetail getById(Long id);
}
```

구현체를 열면 어떤 조회를 요청하고 결과가 없을 때 무엇을 할지 보인다.

```java
@Service
@RequiredArgsConstructor
public class GetSellerApplicationService implements GetSellerApplicationUseCase {

    private final LoadSellerApplicationPort loadSellerApplicationPort;

    @Override
    @Transactional(readOnly = true)
    public SellerApplicationDetail getById(Long id) {
        return loadSellerApplicationPort.findActiveById(id)
                .orElseThrow(() -> new BusinessException(ErrorCode.APPLICATION_NOT_FOUND));
    }
}
```

`GetSellerApplicationUseCase`는 단건 조회를 요청하는 쪽에서 보는 계약이다. `GetSellerApplicationService`는 그 작업을 수행하고, 저장소에서 읽어 오는 일은 출력 포트인 `LoadSellerApplicationPort`에 맡긴다. 여기서는 `Service`가 계약과 구현체를 구별해 주므로 남겼다.

`@Service`는 Spring이 컴포넌트 스캔을 통해 이 클래스를 빈으로 등록할 수 있도록 표시한다. 클래스명 끝의 `Service`는 개발자가 역할을 설명하려고 정한 관례다. 클래스명을 바꾸더라도 이 애너테이션은 그대로 작동한다. 다만 기본 빈 이름을 문자열로 참조하는 코드가 있다면 그 부분도 확인해야 한다.

### RestaurantServiceClient에서는 왜 Service를 뺐을까?

| 변경 전 | 변경 후 | 코드에서 찾고 싶은 역할 |
|---|---|---|
| `RestaurantServiceApplication` | `RestaurantApplication` | Restaurant 서버를 시작하는 진입점 |
| `RestaurantServiceClient` | `RestaurantClient` | Backoffice에서 Restaurant API를 호출하는 인터페이스 |

두 클래스에서는 이미 `Restaurant`이 대상을, `Application`과 `Client`가 각자의 역할을 알려 줬다. 반면 앞에서 본 조회 코드에는 같은 업무를 가리키는 계약과 구현체가 함께 있었다. 그래서 접미사를 정할 때는 **그 단어를 지웠을 때 구별하기 어려워지는 대상이 있는가**를 기준으로 삼았다.

검색할 때 어떤 이름이 보일지도 중요했다. `Application`만 검색하면 Spring Boot 진입점과 신청서가 섞인다. `SellerApplication`을 검색하면 신청서와 관련된 타입을 좁혀 볼 수 있다. 반대로 패키지를 벗어나 import 한 줄만 읽어도 의미가 통하는지 확인해 볼 수 있다.

```java
import com.tablelink.backoffice.onboarding.application.port.out.LoadSellerApplicationPort;
```

이 경로에서는 입점 업무, 애플리케이션 계층, 외부에 요청하는 포트, 신청서 조회라는 역할을 차례로 읽을 수 있다.

### 이름을 바꾸기 전에 누가 이 이름을 사용하는지 찾기

엔티티를 바꾸면서 특히 눈에 띈 부분은 DB 테이블 이름이었다. 실제 `SellerApplication.java`에서 매핑과 삭제 관련 선언을 발췌했다.

```java
@Table(name = "application")
@SQLDelete(sql = "UPDATE application SET deleted_at= NOW() WHERE id =?")
@SQLRestriction("deleted_at IS NULL")
public class SellerApplication {
```

Java에서는 `SellerApplication`을 사용하고, JPA 매핑과 삭제 SQL은 기존 `application` 테이블을 가리킨다. 승인 API도 `POST /backOffice/application/{id}/approve` 경로를 사용한다. 여기서 `application`을 일괄 치환하면 SQL이 참조하는 테이블과 클라이언트가 요청하는 주소까지 바뀔 수 있다.

| 변경할 이름 | 함께 확인할 곳 |
|---|---|
| 패키지·디렉터리 | package 선언, import, 컴포넌트 스캔 범위, 테스트 경로 |
| Java 클래스 | 생성자와 타입 참조, 문자열로 지정한 빈 이름, JPQL에서 사용한 엔티티명 |
| DB 테이블 | JPA 매핑, 직접 작성한 SQL, 스키마 변경 이력 |
| HTTP 경로 | 요청을 보내는 클라이언트, 컨트롤러 매핑, API 문서 |
| 서비스 ID | 등록하는 애플리케이션 설정, 호출자의 대상 이름, 실행 환경의 설정값 |

[첫 글에서 다룬 IntelliJ Rename과 Move](https://ktkt1413.github.io/dagyeom.log/posts/intellij-package-rename-move/)로 Java 참조를 정리한 뒤에도 문자열을 따로 검색한 이유다.

## 3. 입점 승인 코드에서 Restaurant 서버까지 어떻게 갈까?

앞 절의 단건 조회는 `GetSellerApplicationService`가 처리한다. 음식점 서버에 HTTP 요청을 보내는 시점은 관리자가 음식점 입점 신청서를 **승인**할 때다.

`POST /backOffice/application/{id}/approve`를 받은 `OnboardingController`는 `OnboardingService.approveApplication()`을 호출한다. 서비스는 신청서의 사업 유형에 따라 등록을 요청할 클라이언트를 고른다. 실제 음식점 분기는 다음과 같다.

```java
case RESTAURANT:
    restaurantClient.registerRestaurant(
            ApplicationToRestaurantMapper.toRestaurantRequestDto(sellerApplication)
    );
    break;
```

이 코드에는 Restaurant 서버의 주소가 없다. Feign에 전달한 서비스 ID가 어떻게 접속 주소로 이어지는지 따라가 보자.

### 이름을 알아도 주소는 어떻게 찾을까?

로컬에서 Restaurant은 기본 포트 `8081`을 사용한다. 실행 환경에 따라 이 값을 바꿀 수 있다.

```yaml
server:
  port: ${RESTAURANT_SERVER_PORT:8081}
```

같은 애플리케이션을 두 곳에서 실행하면 각각의 실행 단위를 **인스턴스**라고 한다. 두 인스턴스의 서비스 ID는 같아도 접속 주소는 다를 수 있다.

**그림 2. 같은 서비스에 두 인스턴스가 있다고 가정한 예시**

```mermaid
flowchart TD
    B["Backoffice"] -->|"tablelink-restaurant 조회"| L["호출 가능한 인스턴스 목록"]
    L --> A["Restaurant A<br/>주소 A"]
    L --> C["Restaurant B<br/>주소 B"]
```

서비스 ID로 현재 접속할 수 있는 인스턴스의 위치를 알아내는 과정을 **서비스 디스커버리**라고 한다. 서비스 ID와 인스턴스 정보를 모아 두는 저장소가 **서비스 레지스트리**다. TableLink에서는 Eureka Server가 이 역할을 맡는다.

Backoffice와 Restaurant 양쪽의 설정을 보면 등록과 조회가 따로 있다.

```yaml
eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    should-unregister-on-shutdown: true
    service-url:
      defaultZone: ${EUREKA_DEFAULT_ZONE}
```

- `register-with-eureka`는 자신의 인스턴스 정보를 등록한다.
- `fetch-registry`는 다른 서비스를 찾을 수 있도록 레지스트리 정보를 가져온다.
- `should-unregister-on-shutdown`은 정상 종료할 때 등록 해제를 시도한다.
- `defaultZone`은 Eureka Client가 접속할 Eureka 서버 주소를 지정한다.

**그림 3. 등록 정보가 Backoffice에 도착하는 과정**

```mermaid
sequenceDiagram
    participant R as Restaurant
    participant E as Eureka Server
    participant B as Backoffice
    R->>E: 인스턴스 정보 등록
    B->>E: 자신의 인스턴스 정보 등록
    B->>E: 레지스트리 조회
    E-->>B: 등록된 인스턴스 정보
    Note over B: 로컬에 저장
    loop 주기적 갱신
        R->>E: 하트비트 전송
        B->>E: 레지스트리 갱신 요청
        E-->>B: 갱신 정보
    end
```

그림은 음식점 호출에 필요한 동작을 중심으로 줄였다. 하트비트는 실행 중인 클라이언트가 등록을 유지하기 위해 보내는 신호다. Backoffice는 가져온 정보를 로컬에 보관하고 주기적으로 갱신한다. 그래서 등록 직후에는 대시보드에 보이는 정보와 Backoffice가 가진 목록 사이에 잠시 차이가 생길 수 있다.

### 인터페이스에 선언한 메서드가 어떻게 HTTP 요청이 될까?

`RestaurantClient`에는 `registerRestaurant()`의 본문이 없다. 그런데도 `OnboardingService`에서 이 메서드를 호출할 수 있다. Backoffice의 시작 클래스에 붙은 `@EnableFeignClients`부터 따라가면 이유를 알 수 있다.

Spring Cloud OpenFeign은 스캔한 `@FeignClient` 인터페이스를 구현하는 프록시를 만들어 Spring 빈으로 등록한다. 프록시는 호출자에게 인터페이스의 구현체로 보이며, 메서드를 호출하면 선언된 매핑을 읽어 HTTP 요청을 구성한다. `OnboardingService`는 이 객체를 주입받아 사용한다.

TableLink의 Restaurant 클라이언트는 URL을 직접 지정하지 않고 서비스 ID를 쓴다. 이 구성에서 Spring Cloud LoadBalancer가 해당 서비스의 인스턴스 목록에서 요청을 보낼 대상을 선택한다. 이 선택이 호출자 내부에서 일어나므로 **클라이언트 측 로드 밸런싱**이라고 부른다.

**그림 4. 음식점 등록 요청 한 건의 흐름**

```mermaid
sequenceDiagram
    box Backoffice 내부
        participant S as OnboardingService
        participant F as Feign 프록시
        participant L as LoadBalancer
        participant D as DiscoveryClient
    end
    participant R as Restaurant
    S->>F: registerRestaurant(dto)
    F->>L: tablelink-restaurant 대상 선택
    L->>D: 인스턴스 목록 요청
    D-->>L: 등록 정보 기반 목록
    L-->>F: 선택한 인스턴스
    F->>R: POST /restaurants
    R-->>F: HTTP 응답
    F-->>S: 정상 반환 또는 예외
```

그림은 캐시와 HTTP 클라이언트 내부 처리를 생략한 개념도다. 그림 3에서는 Eureka와 등록 정보를 주고받았다. 그림 4에서 신청서 데이터를 담은 HTTP 요청은 Backoffice에서 선택된 Restaurant 인스턴스로 직접 간다.

Restaurant의 `createRestaurant()`는 생성에 성공하면 HTTP 201을 반환한다. Feign 호출이 정상적으로 돌아오면 Backoffice는 신청서의 `approve()`를 실행한다. 외부 호출에 실패하면 `EXTERNAL_SERVICE_FAILURE`로 처리한다. 권한 오류를 조사할 때는 Backoffice의 `FeignClientInterceptor`가 현재 요청의 `X-User-Id`와 `X-User-Role`을 전달했는지 확인할 수 있다.

## 4. 이름을 바꾼 뒤 어디까지 확인할까?

이름 변경을 검증할 때는 코드에서 확인할 수 있는 것과 실행 중인 서버에서 확인할 것을 나눴다. 아래 결과는 로컬 기본 설정과 소스 코드를 기준으로 한 예상 예시다.

### ① 등록하는 이름과 찾는 이름 대조하기

TableLink 루트에서 다음 명령을 실행한다.

```bash
git grep -n 'tablelink-restaurant' -- \
  services/restaurant/src/main/resources/application.yml \
  services/backoffice/src/main/java/com/tablelink/backoffice/client/RestaurantClient.java
```

파일 경로를 줄여서 보면 다음 두 줄을 비교할 수 있다.

```text
RestaurantClient.java:8:@FeignClient(name="tablelink-restaurant")
application.yml:5:    name: tablelink-restaurant
```

두 파일에서 같은 ID를 사용하는지 확인하는 단계다. 실행할 때 설정을 덮어썼다면 실제 등록값도 확인해야 한다.

### ② 등록 정보와 서버 상태 확인하기

로컬 기본 포트로 실행했다면 Eureka 대시보드(`http://localhost:8761`)에서 Restaurant과 Backoffice의 등록 이름, 상태, 인스턴스 주소를 확인한다. 이어 Restaurant의 상태 엔드포인트를 직접 호출한다.

```bash
curl -i http://localhost:8081/actuator/health
```

정상 응답 예시에서 주요 부분만 추렸다.

```text
HTTP/1.1 200
{"status":"UP"}
```

여기까지 확인한 것은 해당 주소에서 상태 조회에 응답한다는 점이다. 방금 보낸 요청은 터미널에서 Restaurant으로 직접 갔기 때문에 Backoffice의 Feign 호출은 아직 검증할 차례가 남았다.

### ③ 입점 승인 요청으로 서비스 간 호출 확인하기

로컬 테스트 환경에서 사업 유형이 `RESTAURANT`이고 상태가 `APPROVAL_REQUESTED`인 테스트 신청서와 승인 권한이 있는 관리자 계정을 준비한다. 이 요청은 음식점을 생성하고 신청서 상태를 변경하므로 테스트 데이터로 진행한다.

| 확인 지점 | 코드상 기대하는 동작 |
|---|---|
| Backoffice의 승인 API | `POST /backOffice/application/{id}/approve` 진입 |
| 외부 호출 직전 | 신청서가 `APPROVING`으로 바뀌고 음식점 DTO 생성 |
| Restaurant의 생성 API | `POST /restaurants` 수신 후 생성 성공 시 HTTP 201 반환 |
| Backoffice의 승인 API 응답 | 승인 처리 성공 시 HTTP 200과 ‘승인 완료’ 반환 |
| 처리 후 재조회 | 음식점 생성 결과와 신청서의 `APPROVED` 상태 확인 |

두 서버의 로그나 디버거에서 같은 요청을 따라가면 어느 단계까지 도달했는지 알 수 있다. 특히 Backoffice의 최종 응답과 Restaurant의 생성 응답은 서로 다른 HTTP 요청의 결과다.

### 실패했을 때 어디부터 볼까?

| 관찰한 현상 | 먼저 확인할 내용 |
|---|---|
| 승인 처리 전에 상태 오류가 발생한다 | 신청서가 승인 요청 상태인지 확인한다. |
| Eureka에는 보이는데 후보 인스턴스가 없다 | Feign 대상 ID, 두 서비스의 Eureka 접속 주소, 등록 정보 갱신 여부를 확인한다. |
| 인스턴스를 골랐는데 연결이 거절된다 | 등록된 호스트와 포트에 Backoffice에서 접속할 수 있는지 확인한다. |
| Restaurant에 도달했는데 404 또는 405가 온다 | 양쪽의 경로와 HTTP 메서드를 대조한다. |
| 권한 검사가 실패한다 | 요청 헤더 전달과 수신 측 권한 조건을 확인한다. |

Backoffice에서 `EXTERNAL_SERVICE_FAILURE`만 보인다면 이 코드 하나로 원인을 특정하기 어렵다. 여러 예외가 같은 오류 코드로 변환되기 때문이다. 이때 Restaurant에 요청이 도착했는지를 먼저 확인하면 살펴볼 범위를 줄일 수 있다.

## 다음에 이름을 바꿀 때

처음에는 `Service`를 어디까지 붙여야 할지가 고민이었다. 실제로 코드를 따라가 보니 이름을 정할 때마다 세 가지 질문을 하게 됐다.

1. **이 이름은 무엇을 가리키는가?** 입점 절차 전체는 `onboarding`, 신청서 한 건은 `SellerApplication`, 유스케이스를 둘 계층은 `application`으로 구분했다.
2. **이 단어를 지우면 어떤 역할을 구별하기 어려워지는가?** `RestaurantClient`는 호출 대상과 역할이 이미 드러났다. `GetSellerApplicationService`에서는 조회 계약과 구현체를 구별할 단어가 필요했다.
3. **누가 이 이름을 읽는가?** Java의 타입 참조는 IDE로 따라갈 수 있었다. DB가 읽는 테이블 이름과 다른 서버가 찾는 서비스 ID는 각각 매핑과 호출 설정을 열어 봐야 했다.

Restaurant의 등록 ID와 Backoffice의 Feign 대상 ID를 함께 바꾸면 Backoffice는 같은 Restaurant 서비스를 새 이름으로 찾는다. 배포 후에는 새 ID가 등록됐는지 확인하고 실제 입점 승인 요청까지 보내 두 설정이 함께 작동하는지 검증할 수 있다.

## 참고 자료

- [Spring Framework · 컴포넌트 스캔과 빈 이름](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html)
- [Spring Cloud Netflix · Eureka 등록과 서비스 조회](https://docs.spring.io/spring-cloud-netflix/reference/spring-cloud-netflix.html)
- [Spring Cloud OpenFeign · Feign 클라이언트와 URL 설정](https://docs.spring.io/spring-cloud-openfeign/reference/spring-cloud-openfeign.html)
- [Spring Cloud Commons · Spring Cloud LoadBalancer](https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/loadbalancer.html)
