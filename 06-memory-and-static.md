# 6강. 자바 메모리 구조와 `static`

> **한 줄 요약**: 자바 메모리는 **메서드(붕어빵 틀), 스택(작업대), 힙(실제 붕어빵 창고)** 3곳으로 나뉩니다. **`static`**을 붙이면 인스턴스마다 따로 생기지 않고, **메서드 영역에 딱 1개만 생겨 모두가 공유**합니다!

---

## 1. 자바 메모리 구조 3대장 (그림으로 한 방에 이해!)

```mermaid
flowchart TB
    subgraph Method["1. 메서드 영역 (Method Area) - 공용 도서관"]
        M1["클래스 설계도(.class 정보)"]
        M2["static 변수 (클래스당 딱 1개 공유!)"]
        M3["상수 풀(Constant Pool)"]
    end
    subgraph Stack["2. 스택 영역 (Stack Area) - 스레드별 작업대"]
        S2["method2() 프레임 (지역변수)"]
        S1["main() 프레임 (args, 참조변수)"]
    end
    subgraph Heap["3. 힙 영역 (Heap Area) - 객체 창고"]
        H1["new Menu()@x001 (인스턴스 변수)"]
        H2["new Menu()@x002 (인스턴스 변수)"]
    end
    S1 -->|"x001"| H1
```

### 🍳 일상 비유: 주방
1. **메서드 영역**: 벽에 붙어있는 **공용 레시피(클래스 정보)**와 **공용 주문 카운터(`static` 변수)**. 모든 요리사가 같이 봅니다.
2. **스택 영역**: 메서드가 호출될 때마다 접시처럼 쌓였다가(LIFO: 후입선출) 끝나면 치워지는 **개인 작업대(지역 변수, 매개변수)**.
3. **힙 영역**: `new` 키워드로 만든 **실제 인스턴스 객체와 배열**이 놓이는 대형 창고 (안 쓰면 GC가 청소!).

> 💡 **꿀 지식**: `new Menu()`를 100개 만들어도 **인스턴스 변수(`name`, `price`)만 힙에 100개 생기고, 메서드 코드는 메서드 영역에 딱 1개만 공유**됩니다! (메모리 절약!)

---

## 2. `static` 변수 (클래스 변수) vs 인스턴스 변수

"지금까지 생성된 커피 주문이 총 몇 잔인지" 세고 싶습니다.

### 💻 따라 치기 예제: `CoffeeOrder.java` & `StaticMain.java`
```java
// 파일명: CoffeeOrder.java
public class CoffeeOrder {
    public String menuName;    // 인스턴스 변수: 주문마다 각자 따로 가짐 (Heap)
    public static int count;   // ⭐ static 변수: 모든 주문이 딱 1개를 공유! (Method Area)

    public CoffeeOrder(String menuName) {
        this.menuName = menuName;
        count++; // 생성될 때마다 공용 카운터 1 증가!
    }
}
```
```java
// 파일명: StaticMain.java
public class StaticMain {
    public static void main(String[] args) {
        CoffeeOrder o1 = new CoffeeOrder("아메리카노");
        CoffeeOrder o2 = new CoffeeOrder("카페라떼");
        CoffeeOrder o3 = new CoffeeOrder("바닐라라떼");

        // ✅ static 변수는 클래스명으로 직접 접근하는 게 정석!
        System.out.println("총 주문 수: " + CoffeeOrder.count); // 3!
    }
}
```
```text
총 주문 수: 3
```

---

## 3. `static` 메서드 (클래스 메서드)와 핵심 제약사항

유틸리티 기능(예: 문자열 꾸미기, 수학 계산 `Math.max(1, 5)`)처럼 **객체 생성(`new`) 없이 바로 불러 쓰고 싶을 때** `static` 메서드를 만듭니다!

```java
public class DecoUtil {
    public static String deco(String str) {
        return "✨ " + str + " ✨";
    }
}
// 객체 생성 없이 바로 호출!
String result = DecoUtil.deco("Hello Java");
```

### ⚠️ `static` 메서드의 절대 규칙 1가지!
> **`static` 메서드는 `static`만 바로 호출할 수 있다! (인스턴스 변수/메서드는 직접 접근 불가!)**

```java
public class DecoData {
    private int instanceValue;
    private static int staticValue;

    public static void staticCall() {
        staticValue++;    // ✅ OK! (둘 다 공용 영역에 이미 존재)
        // instanceValue++; // ❌ 컴파일 에러! 어떤 객체(x001? x002?)의 변수인지 알 수 없음!
    }
}
```
- **이유**: `static` 메서드는 객체(`new`)를 만들지 않고도 호출하므로, 힙에 어떤 인스턴스가 있는지 참조값(`this`)이 아예 없습니다!
- 반대로 **인스턴스 메서드** 안에서는 `static`과 인스턴스 멤버 **모두** 자유롭게 접근할 수 있습니다.
- *(참고: 우리가 맨날 쓰는 `public static void main(String[] args)`가 `static`인 이유도, 프로그램 시작 시점에 아직 어떤 객체도 `new` 되어 있지 않기 때문입니다!)*

---

## 🔥 4. 심화 (Deep Dive): `StackOverflowError` vs `OutOfMemoryError` & 멀티스레드 주의

### 4-1. 실무에서 만나는 2대 메모리 에러
- **`StackOverflowError`**: **스택 영역**이 꽉 참! 주로 끝없는 재귀 호출(종료 조건 누락) 때문에 스택 프레임이 무한정 쌓일 때 발생.
- **`OutOfMemoryError (Java heap space)`**: **힙 영역**이 꽉 참! GC가 지울 수 없는 거대한 객체(예: 무한 리스트 적재, 메모리 누수)가 힙을 가득 채웠을 때 발생.

### 4-2. 멀티스레드(웹 서버) 환경에서 가변 `static` 변수의 위험성
- `static` 변수는 JVM 전체에서 모든 스레드가 공유합니다.
- 위 예제처럼 `static int count`에 100명의 사용자가 동시에 `count++`를 실행하면 **경쟁 상태(Race Condition)**가 발생해 숫자가 누락됩니다!
- **실무 규칙**: **`static` 변수는 가급적 `static final` 불변 상수로만 사용**하고, 정말 공유 카운터가 필요하면 `AtomicInteger`나 `ConcurrentHashMap` 같은 스레드 안전 도구를 써야 합니다. (스프링 5강 무상태 설계와도 연결!)

---

## ✅ 5. 핵심 요약 & 퀴즈

### 핵심 요약
1. 자바 메모리는 **메서드(클래스/`static`) · 스택(지역변수/호출) · 힙(인스턴스)** 3영역으로 나뉜다.
2. `static` 변수는 클래스당 1개만 생성되어 공유되며, **`클래스명.변수명`**으로 접근한다.
3. `static` 메서드는 참조값(`this`)이 없으므로 **인스턴스 변수나 인스턴스 메서드를 직접 부를 수 없다.**

### 퀴즈
1. **Q1**: `CoffeeOrder o1 = new CoffeeOrder("라떼");` 이후 `o1.count`로 접근해도 동작은 하지만 `CoffeeOrder.count`로 쓰는 것이 권장되는 이유는?
2. **Q2**: `main()` 메서드에 왜 반드시 `static`이 붙어야 할까?

<details>
<summary>정답 및 해설 보기</summary>

1. `o1.count`처럼 쓰면 다른 개발자가 읽을 때 `count`가 인스턴스 변수인 것처럼 오해할 수 있기 때문입니다. **`클래스명.변수명`**으로 써야 공용 `static` 변수임이 한눈에 드러납니다.
2. JVM이 프로그램을 처음 시작할 때는 아직 어떤 객체도 생성(`new`)되어 있지 않으므로, 객체 생성 없이 바로 실행할 수 있는 `static` 진입점이 필요하기 때문입니다.

</details>

---
👉 다음 강의: [7강. `final`과 불변](./07-final-and-immutability.md)
