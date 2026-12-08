# 1강. 클래스와 데이터

> **한 줄 요약**: 비슷한 종류의 데이터(예: 학생의 이름·나이·성적)가 많아지면 배열만으로는 관리하다가 꼬입니다. **관련 데이터를 하나의 '설계도(클래스)'로 묶어 '물건(객체)'으로 찍어내는 것**이 객체 지향의 첫걸음입니다!

---

## 1. 클래스가 왜 필요할까? (배열의 한계)

카페 메뉴 2개의 정보(이름, 가격, 칼로리)를 관리한다고 해봅시다.

### ❌ 클래스 없이 배열로만 관리할 때
```java
String[] menuNames = {"아메리카노", "카페라떼"};
int[] menuPrices = {4500, 5000};
int[] menuCalories = {10, 180};
```
- **문제점**: "아메리카노"를 삭제하려면 배열 3곳에서 전부 인덱스 `0`을 실수 없이 지워야 합니다! 메뉴가 100개, 속성이 10개라면 금방 인덱스가 어긋나는 대형 사고가 납니다.
- **해결책**: 사람이 생각하는 방식 그대로 **"메뉴(`Menu`) 하나에 이름·가격·칼로리를 한 덩어리로 묶자!"**

---

## 2. 클래스(설계도) 만들고 객체(물건) 찍어내기

### 🍪 일상 비유: 붕어빵 틀과 붕어빵
- **클래스(`class Menu`)**: 붕어빵 틀 (설계도) — 아직 먹을 수 없음!
- **객체 / 인스턴스(`new Menu()`)**: 틀로 찍어낸 실제 붕어빵 — 메모리에 만들어져 실제로 사용!

### 💻 따라 치기 예제 1: `Menu.java` & `ClassMain.java`
```java
// 파일명: Menu.java
public class Menu {
    String name;     // 멤버 변수 (필드)
    int price;
    int calorie;
}
```

```java
// 파일명: ClassMain.java
public class ClassMain {
    public static void main(String[] args) {
        // 1. 설계도(Menu)로 실제 객체 2개 생성
        Menu menu1 = new Menu(); // 메모리에 Menu 객체 생성 -> 참조값(예: x001) 반환
        menu1.name = "아메리카노";
        menu1.price = 4500;
        menu1.calorie = 10;

        Menu menu2 = new Menu(); // 또 다른 Menu 객체 생성 -> 참조값(예: x002) 반환
        menu2.name = "카페라떼";
        menu2.price = 5000;
        menu2.calorie = 180;

        // 2. 객체 배열에 담아 반복문으로 깔끔하게 출력!
        Menu[] menus = {menu1, menu2};

        for (Menu m : menus) {
            System.out.println("메뉴: " + m.name + " | 가격: " + m.price + "원 | 열량: " + m.calorie + "kcal");
        }
    }
}
```
```text
메뉴: 아메리카노 | 가격: 4500원 | 열량: 10kcal
메뉴: 카페라떼 | 가격: 5000원 | 열량: 180kcal
```

---

## 3. ⭐ 제일 중요한 핵심 개념: 변수 안에는 객체가 아니라 '참조값(주소)'이 들어있다!

초보자가 가장 많이 착각하는 부분입니다. `menu1` 변수 안에 아메리카노 객체 덩어리가 통째로 들어있는 게 아닙니다!

```mermaid
flowchart LR
    subgraph Var["변수 공간 (Stack)"]
        V1["menu1 = x001"]
        V2["menu2 = x002"]
        ARR["menus = x005"]
    end
    subgraph Heap["실제 객체 공간 (Heap)"]
        O1["Menu@x001<br/>name: 아메리카노<br/>price: 4500"]
        O2["Menu@x002<br/>name: 카페라떼<br/>price: 5000"]
        AO["Menu[]@x005<br/>[0]: x001<br/>[1]: x002"]
    end
    V1 --> O1
    V2 --> O2
    ARR --> AO
    AO -.-> O1
    AO -.-> O2
```

- `new Menu()`를 실행하면 힙(Heap) 메모리에 객체가 만들어지고, 그 **메모리 주소(참조값, 예: `x001`)**가 반환됩니다.
- `menu1.price`의 점(`.`)은 **"참조값(`x001`)을 따라가서 실제 객체 안의 `price`를 찾아가라!"**는 뜻입니다.
- 배열 `menus[0] = menu1;`을 할 때도 객체가 복제되는 것이 아니라 **참조값 `x001`만 복사**됩니다!

### 용어 정리: 클래스 vs 객체 vs 인스턴스
- **클래스(Class)**: 설계도 (`Menu`)
- **객체(Object)**: 설계도로 만든 실체 (독립적 개념)
- **인스턴스(Instance)**: **특정 클래스와의 관계**를 강조할 때 사용 (*"`menu1`은 `Menu` 클래스의 인스턴스다!"*) — 실무에서는 객체와 인스턴스를 거의 같은 뜻으로 혼용합니다.

---

## 🔥 4. 심화 (Deep Dive): 자바 객체는 메모리에 실제로 어떻게 놓일까?

### 4-1. 힙(Heap) 안의 객체 구조 (Object Layout)
`new Menu()`로 만든 객체 안에는 우리가 선언한 필드(`name`, `price`, `calorie`)만 있는 게 아닙니다! JVM(HotSpot)은 모든 객체 맨 앞에 **객체 헤더(Object Header)**를 자동으로 붙입니다.
- **Mark Word**: 이 객체의 해시코드, GC(가비지 컬렉션) 나이, `synchronized` 락 상태 정보 저장.
- **Klass Pointer**: *"나는 `Menu` 클래스에서 태어난 객체야!"*를 가리키는 메타데이터 포인터 (9강 동적 디스패치 `vtable`의 핵심!).
- **인스턴스 데이터**: 실제 필드 값(`name` 참조값, `price`, `calorie`).

### 4-2. 객체 배열 `Menu[]`는 왜 2단계로 찾아갈까?
- C/C++의 구조체 배열은 메모리에 연속으로 데이터가 딱 붙어 있지만, **자바의 객체 배열(`Menu[]`)은 오직 '참조값(주소)'만 연속으로 저장**합니다.
- 따라서 `menus[0].price`는 ① 배열 주소(`x005`)의 0번 칸에서 `x001`을 읽고 → ② 다시 `x001`로 점프해 `price`를 읽는 **간접 참조**로 동작합니다.

---

## 💻 5. 직접 따라 해보기 미션 & 퀴즈

### 실습 미션
영화 리뷰 정보를 담는 `MovieReview` 클래스(`title`, `review`)를 만들고, 영화 2편의 리뷰를 배열에 담아 향상된 `for`문으로 출력해 보세요.

### 퀴즈
1. **Q1 (O/X)**: `Menu[] menus = {menu1, menu2};`를 실행하면 `menu1` 객체가 메모리에 똑같이 하나 더 복제된다.
2. **Q2**: `System.out.println(menu1);`을 실행했을 때 `Menu@3feba861`처럼 출력되는 `@` 뒤의 16진수 값은 무엇을 의미하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: 객체 자체가 복제되는 것이 아니라, `menu1`이 들고 있던 **참조값(주소)**만 배열의 0번 칸에 복사됩니다.
2. 해당 객체의 **참조값(정확히는 `Object.toString()`이 출력하는 해시코드 16진수 표현)**입니다.

</details>

---
👉 다음 강의: [2강. 기본형과 참조형](./02-primitive-and-reference.md)
