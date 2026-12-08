# 10강. 다형성 2 - 추상 클래스와 인터페이스

> **한 줄 요약**: 다형성을 쓸 때 "부모 클래스 자체는 `new`로 만들면 안 되는데..." 또는 "자식이 깜빡하고 오버라이딩을 빼먹으면 어떡하지?"라는 고민을 **컴파일 단계에서 원천 차단**해 주는 강력한 도구가 바로 **추상 클래스(`abstract`)**와 **인터페이스(`interface`)**입니다!

---

## 1. 추상 클래스(`abstract`)가 왜 필요할까?

동물(`Animal`)을 상속받는 `Dog`, `Cat`, `Cow`를 만든다고 해봅시다.
- **문제 1**: 추상적인 개념인 `new Animal()`을 누군가 실수로 직접 생성할 수 있음!
- **문제 2**: 새 동물 `Pig`를 만들 때 개발자가 `sound()` 오버라이딩을 깜빡 잊어도 에러가 안 남!

### ✅ 해결책: `abstract` 키워드!
```java
// 추상 클래스: 직접 new AbstractAnimal() 생성 불가!
public abstract class AbstractAnimal {
    // 추상 메서드: 본문({})이 없음! -> 자식 클래스는 반드시 오버라이딩해야 함! (안 하면 컴파일 에러!)
    public abstract void sound();

    // 일반 메서드도 함께 가질 수 있음
    public void move() {
        System.out.println("동물이 이동합니다.");
    }
}

public class Dog extends AbstractAnimal {
    @Override
    public void sound() {
        System.out.println("멍멍!");
    }
}
```

---

## 2. ⭐ 순수 추상 클래스의 진화: 인터페이스 (`interface`)

모든 메서드가 추상 메서드인 "순수 추상 클래스"를 자바는 아예 전용 문법 **`interface`**로 제공합니다!

### 인터페이스 특징 4가지
1. `class` 대신 **`interface`** 키워드 사용, 구현할 때는 `extends` 대신 **`implements`** 사용!
2. 메서드는 `public abstract`가 **자동 생략**됨 (`void sound();`만 쓰면 됨!).
3. 멤버 변수는 `public static final` 상수만 가능 (`double MY_PI = 3.14;`).
4. **🌟 다중 구현(Multiple Implementation) 가능!** — 클래스 상속은 부모가 1개뿐이지만, 인터페이스는 여러 개를 동시에 구현할 수 있습니다!

### 💻 따라 치기 예제: 동물 + 날기 인터페이스 다중 구현
```java
// 인터페이스 1: 소리 내는 역할
public interface Soundable {
    void sound(); // public abstract 자동 적용
}

// 인터페이스 2: 날 수 있는 역할
public interface Flyable {
    void fly();
}

// 새(Bird)는 두 역할을 모두 구현!
public class Bird implements Soundable, Flyable {
    @Override
    public void sound() { System.out.println("짹짹!"); }

    @Override
    public void fly() { System.out.println("새가 날아오릅니다! 🕊️"); }
}

// 강아지(Dog)는 소리 역할만 구현!
public class Dog implements Soundable {
    @Override
    public void sound() { System.out.println("멍멍! 🐶"); }
}
```
```java
public class InterfaceMain {
    public static void main(String[] args) {
        Soundable[] animals = {new Dog(), new Bird()};
        for (Soundable animal : animals) {
            animal.sound(); // 다형성! 어떤 동물이든 똑같은 코드로 소리 내기!
        }

        Flyable flyer = new Bird();
        flyer.fly();
    }
}
```
```text
멍멍! 🐶
짹짹!
새가 날아오릅니다! 🕊️
```

---

## 3. 왜 인터페이스는 다중 구현을 허용해도 괜찮을까?
- 클래스 다중 상속은 두 부모에 똑같은 구현 메서드가 있으면 *"누구 코드를 실행하지?"* 하는 충돌(다이아몬드 문제)이 생깁니다.
- 하지만 인터페이스는 **구현(알맹이)이 없고 껍데기(약속)만 있으므로**, 최종 구현은 어차피 자식 클래스(`Bird`)가 딱 하나만 하기 때문에 충돌이 전혀 발생하지 않습니다!

---

## 🔥 4. 심화 (Deep Dive): 추상 클래스 vs 인터페이스, 언제 뭘 쓸까? & `default` 메서드

### 4-1. 실무 선택 기준 한눈에 보기
| 비교 항목 | 추상 클래스 (`abstract class`) | 인터페이스 (`interface`) |
| :--- | :--- | :--- |
| **핵심 의미** | **"~이다 (IS-A)"** — 공통 상태(필드)와 뼈대 로직을 공유하는 가족 관계 | **"~할 수 있다 / 역할 (CAN-DO)"** — 자유롭게 갈아끼우는 규격/계약 |
| **인스턴스 필드** | 가질 수 있음 (`private int hp;`) | ❌ 못 가짐 (`static final` 상수만 가능) |
| **다중 상속/구현** | ❌ 단일 상속만 가능 | ✅ 여러 개 동시 구현 가능 |
| **실무 빈도** | 공통 템플릿 로직이 꼭 필요할 때만 | **⭐ 압도적으로 많이 사용!** (스프링 Service, Repository, Policy 등) |

### 4-2. Java 8+ `default` 메서드 (참고 지식)
이미 수백 개의 클래스가 구현 중인 인터페이스에 새 메서드를 추가하면 모든 구현체에 컴파일 에러가 터집니다!
이를 구제하기 위해 Java 8부터 인터페이스 안에도 기본 구현을 넣을 수 있는 **`default void log() { ... }`** 문법이 추가되었습니다. 단, 남발하면 다중 구현 충돌이 생기므로 **하위 호환성 유지용**으로만 아껴 쓰는 것이 원칙입니다.

---

## ✅ 5. 핵심 요약 & 퀴즈

### 핵심 요약
1. **추상 클래스**: 직접 생성(`new`) 불가 + 추상 메서드의 **오버라이딩을 컴파일 타임에 강제**.
2. **인터페이스**: 순수한 역할(규격) 정의, `implements`로 구현, **다중 구현 가능**!
3. 인터페이스를 사용하면 **"역할(인터페이스)과 구현(클래스)의 완벽한 분리"**가 가능해진다.

### 퀴즈
1. **Q1**: 인터페이스 안에 `void pay(int amount);`라고만 적었을 때 자동으로 붙는 키워드 2가지는?
2. **Q2**: 자바 클래스가 `extends`로 부모 클래스를 1개 상속받으면서 동시에 `implements`로 인터페이스 2개를 구현할 수 있을까?

<details>
<summary>정답 및 해설 보기</summary>

1. **`public abstract`** (인터페이스의 일반 메서드는 항상 `public abstract`입니다.)
2. **네, 가능합니다!** 예: `public class Bird extends AbstractAnimal implements Flyable, Soundable` (`extends`가 먼저, `implements`가 뒤에 옵니다.)

</details>

---
👉 다음 강의: [11강. 다형성과 좋은 설계 (OCP → 스프링으로의 다리!)](./11-polymorphism-and-design.md)
