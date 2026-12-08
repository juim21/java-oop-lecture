# 9강. 다형성 1 - 기본 (객체 지향의 꽃 🌸)

> **한 줄 요약**: **다형성(Polymorphism)**은 "한 가지 형태(부모 타입)가 여러 가지 모습(자식 객체)으로 동작하는 능력"입니다. **① 다형적 참조**와 **② 메서드 오버라이딩(항상 자식이 우선!)** — 이 두 가지 공식만 알면 다형성은 정복됩니다!

---

## 1. 다형성의 핵심 기둥 ①: 다형적 참조 (부모는 자식을 담을 수 있다!)

> **대원칙**: **부모 타입 변수는 자식 인스턴스를 참조할 수 있다! (반대는 불가 ❌)**

```java
public class Parent {
    public void parentMethod() { System.out.println("Parent.parentMethod"); }
}

public class Child extends Parent {
    public void childMethod() { System.out.println("Child.childMethod"); }
}
```
```java
public class PolyMain {
    public static void main(String[] args) {
        // ✅ 다형적 참조: 부모 타입 변수에 자식 객체 담기!
        Parent poly = new Child();
        poly.parentMethod(); // ✅ OK!
        // poly.childMethod(); // ❌ 컴파일 에러! Parent 타입은 자식의 고유 기능을 모름!

        // ❌ 반대는 불가!
        // Child c = new Parent(); // 컴파일 에러!
    }
}
```

### 🔄 캐스팅(Casting)과 `instanceof`
`poly` 안에 진짜로 `Child`가 들어있다면, 잠시 `Child` 타입으로 바꿔(**다운캐스팅**) `childMethod()`를 부를 수 있습니다!
```java
// 1. 업캐스팅 (자식 -> 부모): 안전하므로 괄호 생략 가능!
Parent p = new Child();

// 2. 다운캐스팅 (부모 -> 자식): 위험할 수 있으므로 반드시 확인 후 사용!
// 안전 확인: instanceof ("이 변수 안에 진짜 Child 알맹이가 들어있어?")
if (p instanceof Child) {
    Child c = (Child) p;
    c.childMethod(); // ✅ 안전하게 실행!
}
```
- **💥 `ClassCastException` 주의**: `Parent p = new Parent();` (진짜 알맹이가 `Parent`뿐!)인데 `(Child) p`로 강제 다운캐스팅하면 실행 시점에 `ClassCastException` 폭발! → **다운캐스팅 전에는 반드시 `instanceof`로 확인!**

---

## 2. ⭐ 다형성의 핵심 기둥 ②: 오버라이딩된 메서드가 항상 우선권을 가진다!

**자바 객체 지향에서 가장 중요하고 강력한 규칙입니다!**

```java
public class Parent {
    public String value = "parent";
    public void method() { System.out.println("Parent.method"); }
}

public class Child extends Parent {
    public String value = "child";

    @Override
    public void method() { System.out.println("Child.method (오버라이딩!)"); }
}
```
```java
public class OverridingMain {
    public static void main(String[] args) {
        // 겉모습(변수 타입)은 Parent, 실제 알맹이(인스턴스)는 Child!
        Parent poly = new Child();

        System.out.println("value = " + poly.value); // "parent" (변수는 오버라이딩 X!)
        poly.method();                               // ⭐ "Child.method" 실행!! (메서드는 오버라이딩 우선!)
    }
}
```
```text
value = parent
Child.method (오버라이딩!)
```

### 🎯 왜 이런 마법이 일어날까?
- **변수(필드)**: 오버라이딩 되지 않음 → 겉모습 타입(`Parent`)의 값이 출력.
- **메서드**: **오버라이딩된 메서드는 항상 최우선!** 겉모습이 `Parent`여도 실제 알맹이인 `Child`가 `method()`를 오버라이딩했다면 무조건 **`Child.method()`**가 실행됩니다!

---

## 🔥 3. 심화 (Deep Dive): 동적 디스패치(`vtable`) & Java 16+ 패턴 매칭 `instanceof`

### 3-1. 어떻게 겉모습이 `Parent`인데 `Child.method()`가 실행될까? (동적 디스패치!)
- **동적 디스패치(Dynamic Dispatch)**: 어떤 메서드를 실행할지 컴파일할 때 미리 고정하지 않고, **실행하는 그 순간(런타임)에 진짜 알맹이 객체의 주소록(`vtable`)을 보고 결정하는 메커니즘**입니다!
- 힙에 생성된 `Child` 객체의 머리(객체 헤더)가 `Child` 클래스의 `vtable`을 가리키고 있고, 그 주소록의 `method()` 자리가 `Child.method()`로 덮어씌워져 있기 때문에 `poly.method()`가 자동으로 자식을 실행합니다!
- *(스프링 핵심 원리 1강 심화에서 배운 `vtable` & JIT 인라이닝과 정확히 같은 원리입니다!)*

### 3-2. Java 16+ / 21 최신 문법: 패턴 매칭 `instanceof`
예전처럼 `instanceof` 검사 후 굳이 `(Child) p`로 한 줄 더 캐스팅할 필요가 없습니다!
```java
// 옛날 방식
if (p instanceof Child) {
    Child c = (Child) p;
    c.childMethod();
}

// ✅ Java 16+ 패턴 매칭 (검사와 동시에 변수 c 선언!)
if (p instanceof Child c) {
    c.childMethod();
}
```

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. **다형적 참조**: 부모 타입 변수는 자식 인스턴스를 담을 수 있다 (`Parent p = new Child()`).
2. **오버라이딩 최우선**: `Parent p = new Child()`에서 `p.method()`를 호출하면 **오버라이딩된 `Child.method()`가 실행**된다!
3. 다운캐스팅 전에는 반드시 **`instanceof`**로 실제 인스턴스 타입을 확인해야 `ClassCastException`을 막는다.

### 퀴즈
1. **Q1**: `Parent poly = new Parent(); Child c = (Child) poly;`를 실행하면 컴파일 에러가 날까, 런타임 예외(`ClassCastException`)가 날까?
2. **Q2**: `Parent` → `Child` → `GrandChild` 순으로 상속받고 셋 다 `hello()`를 오버라이딩했다. `Parent p = new GrandChild(); p.hello();`를 호출하면 누구의 `hello()`가 실행되는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **런타임 예외(`ClassCastException`)**가 발생합니다! 컴파일러는 다운캐스팅 문법 자체는 통과시키지만, 실행 시점에 실제 힙에 `Child` 공간이 없어서 예외가 터집니다.
2. **`GrandChild.hello()`**: 더 하위 자식의 오버라이딩 메서드가 항상 최우선권을 가집니다!

</details>

---
👉 다음 강의: [10강. 다형성 2 - 추상 클래스와 인터페이스](./10-abstract-and-interface.md)
