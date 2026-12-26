---
title: "이름 하나를 바꾸기 전에 무엇을 확인해야 할까?"
subtitle: "TableLink에서 패키지명, 클래스명, 서비스 ID를 정한 기준"
description: "입점 신청과 음식점 호출 코드를 정리하며 이름이 맡은 역할, 이름을 읽는 주체, 변경이 미치는 범위를 살펴본다."
categories: [Software Design, Refactoring]
tags: [tablelink, java, refactoring, naming, service-discovery, eureka]
mermaid: true
toc: true
comments: true
---

TableLink 백오피스에서 입점 신청 조회 코드를 분리하려고 `application` 디렉터리를 만들려 했다. 그런데 기존 코드에도 `application`이 있었다. 기존 이름은 입점 **신청**을, 새 이름은 **애플리케이션 계층**을 뜻했다. 그대로 두면 경로가 `application.application`이 된다. 코드가 어디에 있는지는 알 수 있어도 각 디렉터리가 맡은 역할은 이름만 보고 구별하기 어려웠다.

`Application`을 `SellerApplication`으로 바꾸면 문제를 하나 해결할 수 있다. 그다음에는 다른 질문이 따라왔다. 데이터베이스의 `application` 테이블도 바꿔야 할까? API 경로의 `application`은 어떨까? Backoffice에서 음식점 서버를 찾을 때 사용하는 이름도 Java 클래스 이름과 함께 바뀔까?

이름을 정할 때는 **무엇을 가리키는지**, **주변 이름과 무엇을 구별해야 하는지**, **누가 그 이름에 의존하는지**를 함께 살펴봐야 했다.

## 1. 입점 신청 패키지는 왜 onboarding이 됐을까?

기존 Backoffice에서 입점 신청 관련 코드만 추리면 다음과 같았다. 경로의 시작은 `com.tablelink.backoffice`다.

```text
application/
├── entity/
│   └── Application.java
└── service/
    └── ApplicationService.java
```

`ApplicationService`라는 이름만 보면 애플리케이션 계층의 서비스인지, 신청서를 처리하는 서비스인지 판단하기 어렵다. 입점 업무의 범위를 문장으로 풀어 보면 이름을 붙일 대상이 보인다.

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

## 2. Service는 어느 이름에 남겨야 할까?

| 변경 전 | 변경 후 | 코드에서 찾고 싶은 역할 |
|---|---|---|
| `RestaurantServiceApplication` | `RestaurantApplication` | Restaurant 서버를 시작하는 진입점 |
| `RestaurantServiceClient` | `RestaurantClient` | Backoffice에서 Restaurant API를 호출하는 인터페이스 |

두 클래스에서는 이미 `Restaurant`이 대상을, `Application`과 `Client`가 각자의 역할을 알려 줬다. 입점 신청 조회에는 같은 업무를 가리키는 `GetSellerApplicationUseCase`와 `GetSellerApplicationService`가 함께 있다. 앞 이름은 호출자가 사용하는 조회 계약이고, 뒤 이름은 그 계약을 구현하는 클래스다. Spring의 `@Service`는 구현체를 컴포넌트로 표시하며, 클래스명 속 `Service`는 코드를 읽는 사람에게 역할을 알려 준다. 그래서 접미사를 정할 때는 **그 단어를 지웠을 때 구별하기 어려워지는 대상이 있는가**를 기준으로 삼았다.

검색할 때 어떤 이름이 보일지도 중요했다. `Application`만 검색하면 Spring Boot 진입점과 신청서가 섞인다. `SellerApplication`을 검색하면 신청서와 관련된 타입을 좁혀 볼 수 있다. 반대로 패키지를 벗어나 import 한 줄만 읽어도 의미가 통하는지 확인해 볼 수 있다.

```java
import com.tablelink.backoffice.onboarding.application.port.out.LoadSellerApplicationPort;
```

이 경로에서는 입점 업무, 애플리케이션 계층, 외부에 요청하는 포트, 신청서 조회라는 역할을 차례로 읽을 수 있다.

## 3. 클래스명을 바꾸면 테이블명과 API 경로도 바꿔야 할까?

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

[첫 글에서 다룬 IntelliJ Rename과 Move](https://ktkt1413.github.io/dagyeom.log/posts/intellij-package-rename-move/)를 사용해 Java 참조를 변경한 뒤에는 설정, 쿼리, API 경로에 남은 문자열을 따로 찾아 각각 유지할지 판단할 수 있다.

## 4. 다른 서비스가 사용하는 이름을 바꾸면 어떻게 될까?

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

Eureka는 서비스 ID에 해당하는 실행 인스턴스 정보를 관리한다. Backoffice의 Feign 설정은 그 목록에서 찾을 이름과, 대상에 연결한 뒤 전송할 요청인 `POST /restaurants`를 각각 지정한다.

**그림 1. 이름을 사용하는 위치**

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

### 호출하는 쪽에서 변경을 확인하기

앞 절의 단건 조회는 `GetSellerApplicationService`가 처리한다. 음식점 서버에 HTTP 요청을 보내는 시점은 관리자가 음식점 입점 신청서를 **승인**할 때다.

`POST /backOffice/application/{id}/approve`를 받은 `OnboardingController`는 `OnboardingService.approveApplication()`을 호출한다. 서비스는 신청서의 사업 유형에 따라 등록을 요청할 클라이언트를 고른다. 실제 음식점 분기는 다음과 같다.

```java
case RESTAURANT:
    restaurantClient.registerRestaurant(
            ApplicationToRestaurantMapper.toRestaurantRequestDto(sellerApplication)
    );
    break;
```

설정 변경을 검토할 때는 먼저 Restaurant의 등록 ID와 Backoffice의 Feign 대상 ID가 일치하는지 대조한다. 로컬에서는 Eureka에 새 이름으로 등록됐는지 확인한 뒤, 승인 권한이 있는 테스트 계정과 음식점 신청서로 승인 요청을 보내 음식점이 생성되는지 확인할 수 있다. 등록 확인과 업무 요청 성공은 각각 별도의 검증 항목이다.

예상 결과는 Restaurant의 생성 API에서 HTTP 201, Backoffice 승인 API에서 HTTP 200이다. 실제 호출 결과를 기록할 때도 두 응답을 구분한다.

## 다음에 이름을 바꿀 때

1. **업무 용어를 기준으로 이름을 붙인다.** `onboarding`은 입점 절차, `SellerApplication`은 신청서 한 건, `onboarding.application`은 입점 업무의 유스케이스를 두는 계층을 표현한다.
2. **이름을 읽는 자리에서 역할이 통하는지 본다.** 같은 패키지 안에서 읽을 때, import 한 줄로 볼 때, 이름으로 검색할 때 각각 무엇이 드러나는지 확인한다.
3. **참조하는 곳을 찾아 검증한다.** 클래스와 패키지는 빌드와 테스트로, 테이블과 경로는 매핑과 기존 호출로, 서비스 ID는 등록 정보와 실제 서비스 간 호출로 확인한다.

TableLink에서 이름을 바꿀 때 가장 먼저 할 일은 새 이름을 고르는 것처럼 보였다. 실제로는 **같은 단어를 어디서 어떤 뜻으로 쓰는지 찾는 일**부터 해야 했다. 그래야 함께 바꿀 대상과 기존 이름을 유지할 대상을 결정할 수 있었다.

## 참고 자료

- [Spring Framework · 컴포넌트 스캔과 빈 이름](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html)
- [Spring Cloud Netflix · Eureka 등록과 서비스 조회](https://docs.spring.io/spring-cloud-netflix/reference/spring-cloud-netflix.html)
- [Spring Cloud OpenFeign · Feign 클라이언트와 URL 설정](https://docs.spring.io/spring-cloud-openfeign/reference/spring-cloud-openfeign.html)
