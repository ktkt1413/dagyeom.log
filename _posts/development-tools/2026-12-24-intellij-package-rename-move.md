---
title: "IntelliJ에서 Java 패키지 변경하기"
subtitle: "Rename과 Move의 차이"
description: "TableLink의 Java 패키지를 변경하며 Rename과 Move를 선택한 기준과 빌드 검증 방법을 정리한다."
categories: [Development Tools, IDE]
tags: [guide, intellij, java, refactoring, tablelink]
toc: true
comments: true
---

TableLink의 패키지명을 정리하다가 IntelliJ의 Move 창에서 손이 멈췄다. 화면에는 **대상 소스 루트**와 **대상 디렉터리**가 보였다. 내가 하려던 일은 `client.service`에서 `service` 한 단어를 빼는 것뿐이었다. 그런데 왜 파일을 어디로 옮길지 묻는 걸까?

답은 변경 후의 디렉터리 구조에 있었다. `realmatjip`을 `tablelink`로 바꿀 때는 패키지의 이름만 바뀐다. 반면 `client.service`에 있는 클래스를 이미 존재하는 `client`에 두려면 파일이 한 단계 위로 올라가야 한다.

## 1. 한 줄의 import에 담긴 세 가지 변경

Backoffice의 `ApplicationService.java`에서 음식점 서비스 클라이언트를 참조하는 부분을 변경 전후로 비교했다.

```diff
-import com.realmatjip.backoffice.client.service.RestaurantServiceClient;
+import com.tablelink.backoffice.client.RestaurantClient;
```

한 줄에서 바뀐 부분을 나눠 보면 어떤 메뉴를 선택해야 할지 명확해진다.

| 변경 대상 | 의도 | IntelliJ 작업 |
| --- | --- | --- |
| `realmatjip` → `tablelink` | 기본 패키지의 한 구간을 새 이름으로 변경 | 패키지 Rename |
| `RestaurantServiceClient` → `RestaurantClient` | 인터페이스 이름 변경 | 타입 Rename |
| `client.service` → `client` | 인터페이스를 상위 패키지로 이동 | 타입 Move |

만약 `service` 패키지 자체를 `client`로 Rename하면 경로는 `client.client`가 된다. `service` 디렉터리 자체를 상위 `client` 안으로 옮기려고 해도 이미 그 안에 있다. **이번 작업에서 선택해야 할 대상은 폴더 안의 Java 파일들이었다.**

## 2. Rename으로 패키지 이름 바꾸기

기본 패키지 변경은 클래스 이름이 그대로 유지된 Discovery Server에서 가장 쉽게 확인할 수 있다.

```diff
-package com.realmatjip.discovery;
+package com.tablelink.discovery;
```

이 변경을 담은 [Discovery Server 커밋](https://github.com/ktkt1413/tablelink/commit/24ee2585a49fb6737bff8462d9d6169f6876fc6b)에서는 `DiscoveryServerApplication.java`의 패키지 선언 한 줄만 바뀌었다.

### IntelliJ에서 변경하는 순서

1. Project 창에서 `services/discovery-server/src/main/java`를 펼친다.
2. `com.realmatjip.discovery`가 한 줄로 표시되면 Project 창의 보기 옵션에서 **Compact Middle Packages** 또는 **Compact Empty Middle Packages**를 찾는다. 보기 방식에 따라 명칭이 다를 수 있다. 해당 옵션을 끄면 중간 패키지를 개별적으로 선택하기 쉽다.
3. `realmatjip`을 선택하고 **Refactor → Rename**을 실행한다. 기본 단축키는 `Shift + F6`이다.
4. 새 이름으로 `tablelink`를 입력한다. 같은 패키지가 여러 소스 루트에 있다는 안내가 나오면 변경 범위를 확인한다.
5. **Preview**에서 대상 파일과 참조를 확인한 뒤 적용한다.

TableLink에서는 Discovery Server, Backoffice, Restaurant이 모두 `com.realmatjip`으로 시작했다. 한 서비스의 파일만 바꿀 계획이라면 미리보기에서 다른 서비스 경로까지 포함됐는지 먼저 확인하는 편이 좋다.

인터페이스 이름도 같은 방식으로 변경할 수 있다. `RestaurantServiceClient` 선언에 커서를 놓고 Rename을 실행해 `RestaurantClient`로 바꾼다. 이때는 패키지 경로의 `service`가 그대로 남아 있어도 정상이다.

## 3. Move로 상위 패키지에 클래스 옮기기

이제 Backoffice에서 `client.service` 아래에 있는 파일을 `client`로 옮긴다. 아래는 앞 단계의 이름 변경을 마친 상태에서 **이동만** 표현한 예시다.

```text
변경 전
client/
├── dtos/
└── service/
    ├── RestaurantClient.java
    └── OpenAiReviewClientImpl.java

변경 후
client/
├── dtos/
├── RestaurantClient.java
└── OpenAiReviewClientImpl.java
```

### 대상 소스 루트와 대상 디렉터리는 무엇이 다를까?

`RestaurantClient.java`를 옮길 위치를 두 부분으로 나누면 이해하기 쉽다.

```text
services/backoffice/src/main/java/    ← 소스 루트
└── com/tablelink/backoffice/client/  ← 루트 아래의 패키지 경로
    └── RestaurantClient.java
```

**소스 루트**는 IntelliJ가 Java 패키지 경로를 해석하기 시작하는 기준 폴더다. 이 프로젝트에서 운영 코드는 `src/main/java`, 테스트 코드는 `src/test/java` 아래에 있다. **대상 디렉터리**는 파일이 실제로 들어갈 폴더다.

이번 작업은 같은 운영 코드 안에서 한 단계 위로 올라가는 경우다. 따라서 소스 루트는 유지하고 대상 디렉터리로 기존 `client` 폴더를 선택한다.

1. `client/service`를 펼쳐 이동할 Java 파일들을 선택한다.
2. **Refactor → Move**를 실행한다. 기본 단축키는 `F6`이다.
3. 패키지 입력란이 보이면 `com.tablelink.backoffice.client`를 입력한다. 디렉터리 선택 창이라면 `src/main/java` 아래의 `com/tablelink/backoffice/client`를 선택한다.
4. 미리보기에서 이동할 파일과 참조하는 코드를 확인하고 적용한다.
5. 테스트 코드에도 같은 구조가 있다면 `src/test/java` 안에서 별도로 이동한다.

실제로 [Backoffice 커밋](https://github.com/ktkt1413/tablelink/commit/9ebcf80bf02834980e368c1163104c3ddd29d4c7)에서는 구현체와 테스트 클래스가 각각 다음 위치로 이동했다. 두 파일의 패키지명은 같지만 소스 루트는 다르다.

```text
src/main/java/com/tablelink/backoffice/client/OpenAiReviewClientImpl.java
src/test/java/com/tablelink/backoffice/client/OpenAiReviewClientImplTest.java
```

맥에서 기능 키를 눌렀을 때 시스템 기능이 실행되면 `fn`을 함께 누르거나 우클릭 메뉴의 **Refactor**를 사용하면 된다.

## 4. 변경 결과 검증하기

### 코드에서 이전 이름 찾기

먼저 저장소 루트에서 Git이 추적 중인 Java 파일을 검색한다.

```bash
git grep -nE 'com[.]realmatjip|backoffice[.]client[.]service[.]|RestaurantServiceClient' -- '*.java'
```

예전 패키지 선언이 남아 있다면 다음처럼 `파일 경로:줄 번호:해당 코드`가 출력된다. 아래 예시에서는 긴 경로를 `...`로 줄였다.

```text
.../discovery/DiscoveryServerApplication.java:1:package com.realmatjip.discovery;
```

출력이 없으면 검색한 파일에서 이전 이름을 찾지 못한 것이다. 다만 새로 옮긴 파일을 Git이 아직 추적하지 않는다면 검색에서 빠질 수 있다.

### 이동한 파일은 Git에서 어떻게 보일까?

```bash
git status --short --untracked-files=all
```

파일을 옮긴 직후, 아직 스테이징하지 않았다면 다음처럼 보일 수 있다.

```text
 D .../client/service/RestaurantServiceClient.java
?? .../client/RestaurantClient.java
```

기존 경로에서는 파일이 사라졌고 새 경로의 파일은 아직 Git이 추적하지 않는다. 이 상태에서 기존 경로의 삭제와 새 파일을 모두 스테이징한 뒤 다시 비교하면 어떻게 보일까?

```bash
git diff --cached --name-status -M
```

TableLink의 [Backoffice 변경 기록](https://github.com/ktkt1413/tablelink/commit/9ebcf80bf02834980e368c1163104c3ddd29d4c7)에서는 두 경로가 한 줄에 표시됐다.

```text
R060  .../client/service/RestaurantServiceClient.java  .../client/RestaurantClient.java
```

`-M`은 이름 변경을 감지하는 옵션이다. **`R060`은 Git이 두 파일의 유사도를 60%로 계산해 이름 변경으로 판단했다는 뜻**이다. 뒤에는 이전 경로와 새 경로가 차례로 나온다. 내용을 많이 수정했다면 `D`와 `A`로 나뉘어 표시될 수도 있다.

| 기호 | 의미 |
| --- | --- |
| `??` | Git이 아직 추적하지 않는 파일. 위 명령 중 `git status --short`에서만 보인다. |
| `A` (Added) | 파일 추가 |
| `M` (Modified) | 파일 내용 수정 |
| `D` (Deleted) | 파일 삭제 |
| `R` (Renamed) | 파일 이름 또는 경로 변경 |

마지막으로 스테이징한 변경에 공백 오류나 병합 충돌 표시가 남아 있는지 확인한다.

```bash
git diff --cached --check
```

문제가 없으면 아무것도 출력되지 않는다. 줄 끝에 불필요한 공백이 있다면 다음처럼 파일과 줄 번호가 표시된다.

```text
.../client/RestaurantClient.java:12: trailing whitespace.
```

### 설정 파일에 남은 이름은 따로 판단하기

Java 코드 밖에서도 이전 이름을 검색했다.

```bash
git grep -niE 'realmatjip|real-matjip|real_matjip' -- .
```

패키지 변경 직후에도 Restaurant 서비스의 설정 파일에서 다음 줄이 검색됐다.

```text
services/restaurant/src/main/resources/application.yml:5:    name: real-matjip-restaurant
```

예를 들어 `com.realmatjip.restaurant`는 Java 패키지이고, `real-matjip-restaurant`는 당시 Spring 애플리케이션 이름이었다. 후자를 바꾸면 Eureka에 등록되는 이름과 호출 측에서 사용하는 서비스 식별자도 함께 확인해야 한다.

그래서 Java 패키지 변경과 서비스 환경설정 변경을 별도 작업으로 나눴다. 검색 결과를 모두 지우는 것보다 각 이름을 어디에서 사용하는지 파악하는 일이 먼저였다.

### 컴파일과 테스트 실행 구분하기

패키지를 변경한 당시에는 서비스마다 Gradle Wrapper가 있었다. Backoffice를 예로 들면 저장소 루트에서 다음 순서로 확인할 수 있다.

```bash
cd services/backoffice
./gradlew clean testClasses
./gradlew build
```

두 Gradle 명령이 각각 성공하면 로그 끝부분에 다음과 같은 문구가 나온다. 같은 성공 메시지라도 검증 범위는 다르다.

```text
BUILD SUCCESSFUL in 5s
```

| 명령 | 확인하는 내용 |
| --- | --- |
| `clean testClasses` | 이전 빌드 결과를 지우고 운영 코드와 테스트 코드를 컴파일한다. 테스트 메서드는 실행하지 않는다. |
| `build` | 일반적인 Java 플러그인 구성에서 테스트를 포함한 검증과 산출물 생성을 수행한다. |

당시에는 세 서비스에서 `clean testClasses`와 `build`가 모두 성공했다. 특히 테스트 클래스도 함께 옮겼기 때문에 테스트 코드의 참조까지 컴파일 단계에서 확인할 수 있었다.

이후 TableLink는 Gradle 멀티모듈로 전환했다. **현재 구조**에서 Backoffice만 확인하려면 저장소 루트에서 다음 명령을 실행하면 된다.

```bash
./gradlew :services:backoffice:clean :services:backoffice:build
```

이 명령도 성공하면 마지막에 `BUILD SUCCESSFUL`이 표시된다. 빌드가 성공해도 실제로 다른 서비스에 요청을 보낼 수 있는지는 별도로 확인해야 한다. 이번 글의 검증 범위는 패키지 이동 이후의 코드 참조와 빌드까지다.

## 5. 다음에 패키지를 정리할 때 먼저 확인할 것

처음에는 변경 전후의 문자열만 비교했다. 그러다 보니 `realmatjip`을 바꾸는 일과 `service`를 빼는 일이 비슷해 보였다. 다음부터는 먼저 **변경 후 파일이 들어갈 폴더**를 그려 보려고 한다.

- 같은 위치에서 이름만 바뀌면 **Rename**을 선택한다.
- 기존 상위 패키지에 합치려면 **안에 있는 파일을 선택해 Move**한다.
- 운영 코드와 테스트 코드의 소스 루트가 각각 유지됐는지 확인한다.
- Java 참조와 외부 설정값은 구분해서 검증한다.

## 참고 자료

- [JetBrains · Rename refactorings](https://www.jetbrains.com/help/idea/rename-refactorings.html)
- [JetBrains · Move and copy refactorings](https://www.jetbrains.com/help/idea/move-refactorings.html)
- [TableLink · Restaurant 패키지 구조 및 클래스 네이밍 변경](https://github.com/ktkt1413/tablelink/commit/05ec83140857cd701ac17d4db2125740c6bcda56)
