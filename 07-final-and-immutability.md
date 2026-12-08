# 7강. `final`과 불변

> **한 줄 요약**: `final`은 **"최종! 한 번 정하면 절대 다시 못 바꾼다!"**는 제약입니다. 좋은 소프트웨어는 마음대로 바꿀 수 있는 코드가 아니라, **적절한 제약(`final`)이 걸려 실수를 막아주는 코드**입니다!

---

## 1. `final` 변수와 상수 (`static final`)

### 1-1. 지역 변수 & 필드 `final`
```java
public class FinalLocalMain {
    public static void main(String[] args) {
        final int data1;
        data1 = 10;    // 최초 1번만 할당 가능!
        // data1 = 20; // ❌ 컴파일 에러! 다시 못 바꿈!

        final int data2 = 10;
        // data2 = 20; // ❌ 컴파일 에러!
    }
}
```
```java
public class Customer {
    private final String id; // ✅ 생성자에서 딱 1번 초기화 후 평생 불변!
    private String name;     // 이름은 개명 가능

    public Customer(String id, String name) {
        this.id = id;
        this.name = name;
    }

    public void changeName(String newName) {
        // this.id = "new"; // ❌ 컴파일 에러! 고객 ID는 절대 변경 불가!
        this.name = newName;
    }
}
```

### 1-2. 자바 상수(Constant) 공식: `public static final`
- `final`만 필드에 쓰면 인스턴스마다 같은 값(예: `1000`)이 힙에 중복 저장됩니다.
- **`static final`**을 함께 쓰면 **메서드 영역에 딱 1개만 공유되면서 절대 바뀌지 않는 진짜 상수**가 됩니다!
- **네이밍 관례**: 대문자 + 언더스코어(`MAX_USERS`, `DISCOUNT_RATE`).
```java
public class CafeConstants {
    public static final int MAX_ORDER_COUNT = 50;
    public static final double TAX_RATE = 0.1;
}
```

---

## 2. ⭐ 초보자가 가장 헷갈리는 포인트: 참조형 변수에 `final`이 붙으면?

```java
public class Data {
    public int value;
}

public class FinalRefMain {
    public static void main(String[] args) {
        final Data data = new Data(); // 참조형 변수에 final!

        // ❌ 1. 변수에 다른 객체 주소 대입 불가! (상자 바꿔치기 금지!)
        // data = new Data(); // 컴파일 에러!

        // ✅ 2. 객체 안의 필드 값 변경은 가능! (상자 안 물건 교체는 허용!)
        data.value = 10;
        data.value = 20;
        System.out.println("data.value = " + data.value); // 20
    }
}
```

```mermaid
flowchart LR
    V["final Data data = x001<br/>🔒 주소(x001) 변경 불가!"] -->|"고정 연결"| H["Data@x001<br/>value = 10 -> 20 (✅ 변경 가능!)"]
```

- **📦 상자 비유**: `final`은 **"변수가 들고 있는 주소값(`x001`) 자체를 다른 주소(`x002`)로 바꾸는 것"**만 막습니다! `x001` 안에 들어있는 일반 필드(`value`)가 `final`이 아니라면 내부 값은 바꿀 수 있습니다.
- *(그래서 `private static final Map<Long, Member> store = new ConcurrentHashMap<>();`에서 `store.put(...)`이 가능한 것입니다!)*

---

## 🔥 3. 심화 (Deep Dive): 불변 객체(Immutable Object)와 Java `record`

### 3-1. 왜 실무에서 '불변 객체'를 그렇게 좋아할까?
2강에서 배웠듯, 참조형 객체를 여러 곳에서 공유할 때 한쪽에서 값을 바꿔버리면 다른 쪽에 예상치 못한 버그(**사이드 이펙트**)가 터집니다!
- **불변 객체**: 모든 필드를 `private final`로 만들고, 값을 바꾸는 메서드(Setter)를 아예 없앤 객체 (대표 예: 자바의 **`String`**, `Integer`, `LocalDate`).
- 값을 바꿔야 할 때는 기존 객체를 건드리지 않고 **새로운 객체를 만들어 반환**합니다!
- **장점**: 멀티스레드 환경에서도 동기화 없이 100% 스레드 안전(Thread-Safe)하며, 디버깅이 엄청나게 쉬워집니다.

### 3-2. Java 16+ / 21의 선물: `record`
불변 데이터 운반 객체(DTO)를 만들 때 `private final`, 생성자, getter, `equals`, `hashCode`, `toString`을 매번 치는 귀찮음을 **단 1줄**로 끝내줍니다!
```java
// 아래 단 1줄이 private final 필드 + 생성자 + getter + equals/hashCode/toString 전부 자동 생성!
public record MenuDto(String name, int price) {}

// 사용
MenuDto dto = new MenuDto("아메리카노", 4500);
System.out.println(dto.name() + ": " + dto.price());
```

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. `final` 변수는 최초 1회만 값을 넣을 수 있으며 재할당이 불가능하다.
2. 변하지 않는 공용 상수는 **`static final`** + **대문자_스네이크케이스**로 선언한다.
3. 참조형 변수에 `final`을 붙이면 **참조 주소 변경만 막고, 객체 내부의 일반 필드는 변경 가능**하다.
4. 스프링 생성자 주입에서 `private final`을 쓰는 이유는 **의존관계 불변 보장 + 초기화 누락 컴파일 에러 감지** 때문이다!

### 퀴즈
1. **Q1 (O/X)**: `final List<String> list = new ArrayList<>();`로 선언하면 `list.add("커피");`를 호출할 때 컴파일 에러가 난다.
2. **Q2**: 클래스에 `final`을 붙이면(`public final class String`) 어떤 효과가 발생하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: `list` 변수에 다른 리스트 객체를 다시 대입(`list = new ArrayList<>()`)하는 것이 막힐 뿐, 기존 리스트 객체 내부에 요소를 `add`하는 것은 가능합니다!
2. 다른 클래스가 해당 클래스를 **상속(`extends`)할 수 없게** 막습니다. (메서드에 `final`을 붙이면 오버라이딩 불가!)

</details>

---
👉 다음 강의: [8강. 상속 (`extends`와 `super`)](./08-inheritance.md)
