---
title: "Mockito가 답을 이미 아는데, 나는 뭘 테스트한 걸까?"
description: "TableLink 입점 신청서 생성 테스트에서 서비스가 받은 값과 저장 Port에 넘긴 값을 따라가며 JUnit과 Mockito의 동작을 살펴본다."
categories: [Testing, Unit Testing]
tags: [tablelink, java, junit, mockito, testing, refactoring]
mermaid: true
toc: true
comments: true
---

## 1. BUILD SUCCESSFUL이면 입점 신청도 잘될까?

TableLink 백오피스에서 입점 신청서 생성 기능을 별도 유스케이스로 옮기고 있었다. Gradle로 테스트를 실행하다 문득 궁금해졌다. 내가 방금 고친 코드도 테스트를 거쳤을까?

테스트 디렉터리를 열어 보니 Spring이 정상적으로 시작되는지 확인하는 테스트와 AI 심사 관련 테스트가 있었다. 정작 입점 신청서를 만들 때 어느 판매자의 ID를 저장하는지 확인하는 테스트는 없었다.

그래서 처음으로 단위 테스트를 작성했다. 터미널에 `BUILD SUCCESSFUL`이 뜬 뒤에도 두 줄이 마음에 걸렸다.

```java
when(port.insert(any(NewApplication.class))).thenReturn(savedDetail);
SellerApplicationDetail result = service.create(command);
```

저장하면 `savedDetail`을 돌려주라고 내가 미리 정했다. 서비스도 그걸 그대로 반환한다. **그럼 서비스가 엉뚱한 판매자 ID로 저장을 요청해도 테스트가 통과하는 것 아닐까?**

## 2. 테스트 코드를 읽기 위한 기본 용어

이번에 확인하고 싶은 건 신청서 생성 서비스가 판매자 ID를 고르는 방식이다. 이 서비스 하나를 독립적으로 실행하는 **단위 테스트**를 작성했다. 서비스와 저장 어댑터, DB를 함께 연결해 저장 결과까지 확인하는 건 **통합 테스트**의 한 예다.

| 용어 | 이번 테스트에서 맡은 역할 |
|---|---|
| JUnit | 테스트 메서드를 실행하고 검증 결과를 판정한다. |
| Mockito | 가짜 객체를 만들고 어떤 호출을 받았는지 확인할 수 있게 해 준다. |
| Mock | 실제 저장 어댑터를 대신해 호출을 기록하는 객체다. |
| Stubbing | Mock이 특정 호출에 돌려줄 값을 미리 정하는 작업이다. |
| Fixture | 테스트를 위해 준비한 입력과 데이터다. 여기서는 신청서와 가상의 저장 결과가 해당한다. |
| Verification | 저장을 몇 번 요청했고 어떤 값을 넘겼는지 확인한다. |
| Assertion | 실제 값이 기대한 조건을 만족하는지 검사한다. |

## 3. 판매자 ID가 두 개라면 어느 쪽을 쓸까?

입점 신청서 생성 서비스에는 이런 코드가 있다.

```java
Long sellerId = command.sellerId() != null
        ? command.sellerId()
        : command.userId();
```

`userId`는 로그인한 사용자의 ID이고, `sellerId`는 신청서에 적힌 판매자 ID다. 로그인한 사용자가 10번이라고 가정하고, 현재 코드가 어떻게 동작해야 하는지 두 줄로 적어 봤다.

| 로그인한 사용자 | 신청서에 적힌 판매자 | 저장 요청에 들어가야 할 판매자 |
|---|---|---|
| 10 | 20 | 20 |
| 10 | 입력하지 않음 | 10 |

이 표는 현재 서비스의 ID 선택 동작을 기록한 것이다. 10번 사용자가 20번 판매자를 대신해 신청할 권한이 있는지는 별도의 인가 테스트에서 다룰 문제다.

## 4. 저장 Port에 무엇을 연결할까?

`CreateSellerApplicationPort`는 신청서를 저장할 때 호출하는 `insert()`를 선언한 인터페이스다. 서비스는 생성자를 통해 이 인터페이스를 구현한 객체를 받는다.

### 실제 애플리케이션

Spring이 저장 어댑터를 서비스에 주입한다. 어댑터는 Repository로 신청서를 저장하고 그 결과를 서비스가 사용할 형태로 변환한다.

```mermaid
flowchart TD
    C[OnboardingController] -->|command| S[CreateSellerApplicationService]
    S -->|insert| A[SellerApplicationCreateAdapter]
    A -->|save| R[SellerApplicationRepository]
    R --> D[(DB)]
```

### 단위 테스트

테스트 코드가 같은 서비스에 Mock을 직접 주입한다. 저장 요청이 Mock에 도달하면 어떤 값이 전달됐는지 확인할 수 있다.

```mermaid
flowchart TD
    T[테스트 코드] -->|command| S[CreateSellerApplicationService]
    S -->|NewApplication| M[Mock 저장 Port]
    M -->|savedDetail| S
    S -->|result| T
```

두 번째 그림은 저장 결과까지 준비한 전체 테스트의 흐름이다. 먼저 저장 요청에 들어간 ID만 확인해 보자.

## 5. Given, When, Then으로 첫 테스트 작성하기

앞서 표에 적은 두 번째 경우를 골랐다. **판매자 ID를 비워 두고 신청하면 저장 요청에 로그인한 사용자 ID인 10이 들어가야 한다.**

아래는 실제 테스트에서 이 동작만 남긴 예시다. 7절의 전체 테스트 클래스에 넣어 실행하려면 `org.junit.jupiter.api.Test`를 추가로 import하면 된다.

```java
@Test
void 판매자_ID가_없으면_로그인한_사용자_ID를_사용한다() {
    // Given — 로그인한 사용자는 10번이고 판매자 ID는 비어 있다.
    CreateSellerApplicationPort port = mock(CreateSellerApplicationPort.class);
    CreateSellerApplicationService service = new CreateSellerApplicationService(port);
    CreateSellerApplicationCommand command = new CreateSellerApplicationCommand(
            10L, null, 1234567890L, "테스트 식당", "대표자",
            "서울", "02-123-4567", "owner@example.com"
    );

    // When — 실제 서비스에 신청서 생성을 요청한다.
    service.create(command);

    // Then — 서비스가 저장을 요청할 때 넘긴 판매자 ID를 확인한다.
    ArgumentCaptor<NewApplication> captor =
            ArgumentCaptor.forClass(NewApplication.class);
    verify(port).insert(captor.capture());

    NewApplication actual = captor.getValue();
    assertEquals(10L, actual.sellerId());
}
```

테스트를 **Given(준비) → When(실행) → Then(검증)**으로 나누니 각 줄이 왜 필요한지 읽기 쉬워졌다. 이 예시에서는 저장 요청에 담긴 값만 검사한다. Mock의 `insert()`는 기본값인 `null`을 돌려주고, 현재 서비스는 그 값을 그대로 반환하므로 응답을 미리 설정할 필요가 없다.

## 6. NewApplication은 어디서 생겼을까?

테스트에서 직접 만든 입력은 `command`다. 그런데 검증 단계에서는 `NewApplication`을 꺼낸다. 두 객체 사이를 연결하는 코드는 `CreateSellerApplicationService.create()` 안에 있다. 실제 서비스의 반환문을 두 단계로 풀어 쓰면 다음과 같다.

```java
NewApplication application = new NewApplication(
        sellerId,
        command.registrationNumber(),
        command.businessName(),
        command.owner(),
        command.address(),
        command.contactNumber(),
        command.email(),
        LocalDateTime.now()
);

return createSellerApplicationPort.insert(application);
```

서비스가 판매자 ID를 결정한 뒤 `new NewApplication(...)`으로 저장할 데이터를 만든다. 따라서 **서비스가 내린 판단을 확인하기 가장 좋은 지점은 `insert()`에 전달된 인자**다.

## 7. TableLink에서 작성한 전체 테스트

파일 위치는 `services/backoffice/src/test/java/com/tablelink/backoffice/onboarding/application/CreateSellerApplicationServiceTest.java`다. 아래는 두 경우에 모두 맞도록 주석을 다듬은 코드다.

```java
package com.tablelink.backoffice.onboarding.application;

import com.tablelink.backoffice.onboarding.application.command.CreateSellerApplicationCommand;
import com.tablelink.backoffice.onboarding.application.port.out.CreateSellerApplicationPort;
import com.tablelink.backoffice.onboarding.application.port.out.CreateSellerApplicationPort.NewApplication;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.mockito.ArgumentCaptor;

import java.time.LocalDateTime;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertSame;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

class CreateSellerApplicationServiceTest {

    @ParameterizedTest
    @CsvSource({
            "20, 20",
            ", 10"
    })
    void createUsesRequestedSellerIdOrFallsBackToUserId(
            Long requestedSellerId,
            Long expectedSellerId
    ) {
        // Given — 로그인한 사용자 ID는 10이고 판매자 ID는 CSV에서 받는다.
        CreateSellerApplicationPort port = mock(CreateSellerApplicationPort.class);
        CreateSellerApplicationService service = new CreateSellerApplicationService(port);
        CreateSellerApplicationCommand command = new CreateSellerApplicationCommand(
                10L, requestedSellerId, 1234567890L, "테스트 식당", "대표자",
                "서울", "02-123-4567", "owner@example.com"
        );

        SellerApplicationDetail savedDetail = new SellerApplicationDetail(
                42L, expectedSellerId, 1234567890L, "테스트 식당", "대표자",
                "RESTAURANT", "서울", "02-123-4567", "owner@example.com",
                "PENDING", LocalDateTime.of(2026, 1, 1, 12, 0), null
        );
        when(port.insert(any(NewApplication.class))).thenReturn(savedDetail);

        // When — 실제 생성 서비스 실행
        SellerApplicationDetail result = service.create(command);

        // Then — 저장 요청의 판매자 ID와 서비스가 반환한 객체를 확인한다.
        ArgumentCaptor<NewApplication> captor = ArgumentCaptor.forClass(NewApplication.class);
        verify(port).insert(captor.capture());
        assertEquals(expectedSellerId, captor.getValue().sellerId());
        assertSame(savedDetail, result);
    }
}
```

## 8. @ParameterizedTest와 @CsvSource는 어떻게 연결될까?

`@ParameterizedTest`를 붙이면 입력값을 바꿔 가며 같은 테스트를 반복할 수 있다. 이번에는 `@CsvSource`에 두 줄을 적었으므로 테스트가 두 번 실행된다. JUnit은 각 열을 매개변수의 선언 순서에 맞춰 넣는다.

| CSV | 첫 번째 인자 requestedSellerId | 두 번째 인자 expectedSellerId |
|---|---|---|
| `"20, 20"` | 20 | 20 |
| `", 10"` | null | 10 |

두 번째 줄에서 쉼표 앞의 빈칸은 `null`로 전달된다. 처음에 출처를 찾기 어려웠던 `expectedSellerId`는 내가 CSV의 두 번째 열에 적어 놓은 기대값이었다.

## 9. 판매자 ID가 비어 있을 때의 데이터 흐름

두 번째 실행에서 로그인한 사용자 ID는 10이고, 요청의 판매자 ID는 `null`이다.

| 이름 | 누가 준비하나? | 어떤 값이 들어 있나? |
|---|---|---|
| `command` | 테스트 | 사용자 ID 10, 판매자 ID `null` |
| `NewApplication` | 서비스 | 실제로 저장을 요청할 판매자 ID와 사업장 정보 |
| `savedDetail` | 테스트 | 신청서 ID 42, 판매자 ID 10으로 미리 만든 응답 |
| `result` | 테스트가 서비스 반환값을 받는 변수 | 현재 구현에서는 `savedDetail`과 같은 객체 |
| `captor` | 테스트 | 검증 단계에서 Mock에 전달된 `NewApplication`을 꺼내는 도구 |

```mermaid
sequenceDiagram
    participant T as 테스트
    participant S as 서비스
    participant M as Mock Port
    participant C as Captor
    rect rgba(59,130,246,0.12)
        Note over T,M: Given · 준비
        T->>T: command와 savedDetail 생성
        T->>M: insert 응답 설정
    end
    rect rgba(34,197,94,0.12)
        Note over T,M: When · 실행
        T->>S: create(command)
        S->>S: 판매자 ID 10 결정
        S->>S: NewApplication 생성
        S->>M: insert(NewApplication)
        M->>M: 호출과 인자 기록
        M-->>S: savedDetail
        S-->>T: result
    end
    rect rgba(245,158,11,0.12)
        Note over T,C: Then · 검증
        T->>C: 캡처 도구 생성
        T->>M: insert 호출 검증
        M-->>C: 기록된 인자 캡처
        T->>C: getValue()
        C-->>T: NewApplication
        T->>T: 판매자 ID와 반환 객체 검증
    end
```

## 10. ArgumentCaptor와 verify를 쓰면 저장을 두 번 요청할까?

```java
ArgumentCaptor<NewApplication> captor =
        ArgumentCaptor.forClass(NewApplication.class);
verify(port).insert(captor.capture());
NewApplication actual = captor.getValue();
```

처음에는 `insert()`가 다시 등장하니 저장을 두 번 요청하는 것처럼 보였다. Mockito는 앞서 서비스가 Mock을 호출할 때 메서드와 전달받은 인자를 기록해 둔다. 검증 시점에는 그 기록을 이용한다.

1. `forClass(...)`로 `NewApplication` 타입의 인자를 받을 캡처 도구를 만든다.
2. `verify(port)`로 이 Mock의 기록을 확인한다. 기본 검증 횟수는 한 번이다.
3. `capture()`는 해당 인자 자리에 전달된 값을 캡처하도록 지정한다.
4. `getValue()`로 서비스가 넘겼던 객체를 꺼낸다.

## 11. Mock의 반환값을 미리 정한 이유

```java
when(port.insert(any(NewApplication.class))).thenReturn(savedDetail);
```

`any(NewApplication.class)`는 인자가 어떤 조건에 맞아야 하는지 지정하는 **인자 매처(Argument Matcher)**다. 여기서는 `null`이 아닌 모든 `NewApplication` 객체에 설정이 적용된다. 판매자 ID가 10이든 20이든 Mock은 같은 응답을 돌려준다.

이 설정 덕분에 서비스가 저장 결과를 호출자에게 그대로 돌려주는지도 검사할 수 있다. 그래서 Mockito의 `when(...)`은 준비 단계인 Given에 있다. 실제 서비스를 실행하는 When은 `service.create(command)` 한 줄이다.

## 12. 서비스에 버그가 생겼다고 가정해 보자

서비스가 실수로 항상 로그인한 사용자 ID를 선택한다고 해 보자.

```java
Long sellerId = command.userId();
```

첫 번째 테스트에서는 판매자 ID를 20으로 요청했다. 서비스가 10을 넘겨도 Mock은 우리가 준비한 20번 판매자의 저장 결과를 돌려준다. 두 검증을 각각 평가하면 결과가 갈린다.

| 검증 | 확인한 값 | 결과 |
|---|---|---|
| `assertSame(savedDetail, result)` | 미리 준비한 객체를 그대로 반환했는가? | 통과 |
| `assertEquals(expectedSellerId, captor.getValue().sellerId())` | 기대값 20, 실제 저장 요청 10 | 실패 |

실제 코드에서는 `assertEquals`가 먼저 실패하면 그 아래의 `assertSame`까지 실행되지 않는다.

`assertSame`은 **정확히 같은 객체를 반환한다**는 조건까지 검사한다. 같은 내용의 새 객체를 반환해도 괜찮은 기능이라면 이 검사는 지나치게 엄격할 수 있다. 판매자 ID 선택만 확인하려는 첫 예제에서는 그래서 반환값 검증을 생략했다.

## 13. 테스트가 성공하면 어디까지 확인한 걸까?

프로젝트 루트에서 생성 서비스 테스트만 실행했다.

```bash
./gradlew :services:backoffice:test \
  --tests 'com.tablelink.backoffice.onboarding.application.CreateSellerApplicationServiceTest'
```

처음에는 Command에서 업종을 제거하고 DTO에서 여전히 인자 하나를 더 넘긴 탓에 `compileJava` 단계에서 멈췄다. 인자 수를 맞추고 다시 실행하니 두 케이스가 통과했다. 같은 Gradle 명령을 실행해도 어느 단계에서 멈췄는지에 따라 살펴볼 코드가 달랐다.

이번 단위 테스트로 확인한 범위는 판매자 ID를 선택해 저장을 한 번 요청하고, Port에서 받은 객체를 그대로 돌려주는 동작이다. 신청서 ID `42L`, 초기 상태 `PENDING`, 업종 `RESTAURANT`는 내가 미리 적어 둔 값이다. 실제 저장 결과를 확인하려면 저장 어댑터와 DB를 연결한 통합 테스트에서 저장한 신청서를 다시 조회해야 한다.

## 14. 리팩토링하면서 처음 체감한 의존성 역전

처음 저장 Port를 만들 때는 인터페이스 파일이 하나 더 생긴 이유가 잘 와닿지 않았다. 테스트에서 직접 서비스를 생성해 보니 그 이유가 보였다.

```java
CreateSellerApplicationPort port = mock(CreateSellerApplicationPort.class);
CreateSellerApplicationService service = new CreateSellerApplicationService(port);
```

신청서 생성에 필요한 저장 기능을 Application 계층에서 정의하고, 저장 어댑터가 그 계약을 구현하도록 했다. 이게 이번에 적용한 의존성 역전(DIP)이다. 테스트에서는 내가 직접 생성자에 Mock을 넣었다. 의존성 주입(DI)을 두 줄로 해 본 셈이다.

처음에는 `result`에만 눈이 갔다. 그런데 판매자 ID를 잘못 선택하는 버그를 가정해 보니, Mock이 돌려준 결과는 멀쩡해도 서비스가 보낸 저장 요청은 틀릴 수 있었다. 다음 테스트를 쓸 때도 먼저 이 질문을 적어 두려고 한다.

**서비스가 잘못 판단하면 어느 값이 달라질까?**
