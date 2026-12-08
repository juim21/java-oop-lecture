# 8강. 상속 (Inheritance)

> **한 줄 요약**: 전기차, 가솔린차 모두 "자동차"의 공통 기능(`move()`, `openDoor()`)을 가집니다. **공통 기능을 부모 클래스에 두고 자식이 물려받는(`extends`) 것**이 상속이며, 자식 객체를 만들면 **메모리 안에 부모와 자식 공간이 함께 생성**됩니다!

---

## 1. 상속 기본과 메서드 오버라이딩 (`@Override`)

### 💻 따라 치기 예제: `Car`, `ElectricCar`, `GasCar`
```java
// 부모 클래스: Car.java
public class Car {
    public void move() {
        System.out.println("차를 이동합니다.");
    }

    public void openDoor() {
        System.out.println("문을 엽니다.");
    }
}
```
```java
// 자식 클래스 1: ElectricCar.java
public class ElectricCar extends Car { // Car의 기능을 그대로 물려받음!
    @Override // ✅ 부모의 move()를 전기차에 맞게 재정의!
    public void move() {
        System.out.println("전기차를 조용하고 빠르게 이동합니다!");
    }

    public void charge() {
        System.out.println("배터리를 충전합니다.");
    }
}
```
```java
// 실행: CarMain.java
public class CarMain {
    public static void main(String[] args) {
        ElectricCar car = new ElectricCar();
        car.move();     // 오버라이딩된 자식 메서드 실행!
        car.openDoor(); // 부모(Car)에게 물려받은 메서드 실행!
        car.charge();   // 자식 고유 메서드 실행!
    }
}
```
```text
전기차를 조용하고 빠르게 이동합니다!
문을 엽니다.
배터리를 충전합니다.
```

> 💡 **자바는 단일 상속만 허용**: `class C extends A, B` ❌ (다이아몬드 문제 방지! 대신 10강의 **인터페이스**는 다중 구현이 가능합니다.)
> 💡 **`@Override`를 꼭 붙이자**: 오타(예: `movee()`)를 내면 컴파일러가 *"부모에 그런 메서드 없는데요?"* 하고 즉시 빨간 줄로 잡아줍니다!

---

## 2. ⭐ 상속과 메모리 구조 (반드시 그림으로 이해!)

`new ElectricCar()`를 호출하면 `ElectricCar`만 생기는 게 아니라, **하나의 인스턴스(참조값 `x001`) 안에 부모(`Car`) 공간과 자식(`ElectricCar`) 공간이 함께 생성**됩니다!

```mermaid
flowchart TB
    V["ElectricCar car = x001"] --> Box
    subgraph Box["Heap: 인스턴스 @x001 (참조값은 1개!)"]
        C["ElectricCar 공간 (자식)<br/>move() [오버라이딩], charge()"]
        P["Car 공간 (부모)<br/>move(), openDoor()"]
    end
```

- **메서드 탐색 규칙**: 호출자 타입(`ElectricCar`) 공간부터 먼저 찾습니다!
  - `car.charge()` → `ElectricCar`에 있음 → 바로 실행!
  - `car.openDoor()` → `ElectricCar`에 없음 → **부모(`Car`) 공간으로 올라가서 찾아 실행!**

---

## 3. `super` 키워드와 생성자 호출 순서

- **`super`**: 부모 클래스의 필드나 메서드를 직접 가리킬 때 사용 (`super.move()`, `super.value`).
- **상속 생성자 절대 규칙**:
  1. 자식이 태어나려면 **부모가 먼저 초기화**되어야 합니다!
  2. 따라서 자식 생성자의 **첫 줄**에는 반드시 `super(...)`가 호출됩니다. *(부모에 기본 생성자가 있으면 `super()` 생략 가능 — 컴파일러가 자동 삽입!)*
  3. **호출 순서**: 자식 → 부모로 거슬러 올라가지만, **실행 완료 순서**는 **최상위 부모 → 중간 부모 → 자식** 순서입니다!

```java
public class ClassA {
    public ClassA() { System.out.println("1. ClassA 생성자 (최상위 부모)"); }
}
public class ClassB extends ClassA {
    public ClassB(int a) {
        super(); // 생략 가능 (부모 기본 생성자 자동 호출)
        System.out.println("2. ClassB 생성자 a=" + a);
    }
}
public class ClassC extends ClassB {
    public ClassC() {
        super(10); // ⚠️ ClassB에 기본 생성자가 없으므로 반드시 직접 super(10) 호출!
        System.out.println("3. ClassC 생성자 (자식)");
    }
}
```
```text
1. ClassA 생성자 (최상위 부모)
2. ClassB 생성자 a=10
3. ClassC 생성자 (자식)
```

---

## 🔥 4. 심화 (Deep Dive): 실무 대원칙 — "상속보다는 조합(Composition)을 사용하라!"

초보자는 코드 중복을 줄이려고 아무 클래스나 막 `extends`로 상속하려 합니다. 하지만 실무에서는 **무분별한 상속을 위험하게 여깁니다!**

- **상속의 단점 (강한 결합)**:
  1. 부모 클래스의 내부 구현을 바꾸면, 수십 개의 자식 클래스가 영문도 모른 채 깨질 수 있습니다(깨지기 쉬운 기반 클래스 문제).
  2. 부모의 불필요한 메서드까지 자식이 전부 물려받아야 합니다.
- **해결책: 조합(Composition) = 부품으로 품기!**
  - `class OrderService extends DiscountPolicy` ❌ ("IS-A" 관계가 아님!)
  - `class OrderService { private final DiscountPolicy discountPolicy; }` ✅ ("HAS-A" 관계: 필드로 품고 위임!)
- **언제 상속을 쓸까?**: 진짜 **"A는 B이다(IS-A)"** 관계가 명확하고(예: 전기차는 자동차다), 다형성(9~10강)을 활용해야 할 때만 사용하세요!

---

## ✅ 5. 핵심 요약 & 퀴즈

### 핵심 요약
1. 상속(`extends`)은 부모의 필드와 메서드를 물려받으며, **자바는 단일 상속**만 지원한다.
2. 자식 인스턴스를 생성하면 **부모와 자식 공간이 한 인스턴스 안에 함께 생성**된다.
3. 자식 생성자 첫 줄에는 반드시 부모 생성자(`super(...)`)가 호출되어 **최상위 부모부터 초기화**된다.

### 퀴즈
1. **Q1**: 부모 클래스에 `public Parent(int x)` 생성자만 있고 기본 생성자가 없을 때, 자식 생성자에서 `super(...)`를 안 적으면 어떻게 되는가?
2. **Q2**: 메서드 오버라이딩 시 `@Override` 애노테이션을 붙이는 가장 큰 이유는?

<details>
<summary>정답 및 해설 보기</summary>

1. **컴파일 에러**가 발생합니다! 컴파일러가 기본으로 넣으려는 `super()`가 부모 클래스에 없기 때문에, 자식이 직접 `super(10)`처럼 명시적으로 호출해 주어야 합니다.
2. 메서드 이름 오타나 파라미터 불일치로 오버라이딩이 실패했을 때, **컴파일러가 즉시 에러로 잡아주는 안전장치** 역할을 하기 때문입니다.

</details>

---
👉 다음 강의: [9강. 다형성 1 - 기본 (캐스팅·instanceof·오버라이딩)](./09-polymorphism-basics.md)
