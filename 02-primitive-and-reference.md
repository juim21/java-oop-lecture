# 2강. 기본형과 참조형

> **한 줄 요약**: 자바의 모든 대입(`=`)과 메서드 전달은 **무조건 "변수 안에 들어있는 값을 복사"**합니다! 기본형은 **숫자 자체**가 복사되고, 참조형은 **주소(참조값)**가 복사된다는 딱 한 가지만 깨우치면 자바의 절반은 끝입니다.

---

## 1. 기본형(Primitive) vs 참조형(Reference) 한눈에 비교

| 구분 | 기본형 (Primitive Type) | 참조형 (Reference Type) |
| :--- | :--- | :--- |
| **종류** | `int`, `long`, `double`, `boolean`, `char` 등 8가지 (소문자 시작!) | 클래스(`Menu`, `String`), 배열(`int[]`), 인터페이스 등 나머지 전부 (대문자 시작!) |
| **변수에 저장되는 것** | **실제 값** (`10`, `true`) | **객체가 있는 메모리 주소** (`x001`) |
| **연산** | `+`, `-`, `*`, `/` 바로 계산 가능 | 산술 연산 불가 (점 `.`으로 내부 접근) |
| **`null` 대입** | 불가능 (`int a = null;` ❌) | 가능 (`Menu m = null;` ✅) |

> 💡 참고: `String`은 사실 **클래스(참조형)**입니다! 너무 자주 써서 자바가 특별히 `"안녕"`처럼 기본형처럼 편하게 쓰도록 지원해 줄 뿐입니다.

---

## 2. ⭐ 자바의 절대 대원칙: "항상 변수의 값을 복사해서 대입한다!"

### 🏠 일상 비유: 현금 복사 vs 집 주소 쪽지 복사
- **기본형(`int b = a;`)**: A가 가진 **1만 원권 지폐를 복사**해서 B에게 줌 → B가 돈을 써도 A의 돈은 그대로!
- **참조형(`Data b = a;`)**: A가 가진 **"강남구 101호" 주소 쪽지를 복사**해서 B에게 줌 → B가 그 주소로 찾아가서 방을 어지르면, A가 찾아갔을 때도 방이 어질러져 있음!

### 💻 따라 치기 예제: 기본형 vs 참조형 대입 & 메서드 호출
```java
// 파일명: Data.java
public class Data {
    int value;
}
```
```java
// 파일명: RefMain.java
public class RefMain {
    public static void main(String[] args) {
        // 1. 기본형 대입
        int a = 10;
        int b = a; // 10이라는 숫자 복사
        b = 20;
        System.out.println("기본형 a = " + a + ", b = " + b); // a=10, b=20 (서로 독립!)

        // 2. 참조형 대입
        Data dataA = new Data();
        dataA.value = 10;
        Data dataB = dataA; // 주소값(x001) 복사! 같은 객체를 가리킴!
        dataB.value = 20;
        System.out.println("참조형 dataA.value = " + dataA.value); // 20!
        System.out.println("참조형 dataB.value = " + dataB.value); // 20!

        // 3. 메서드 호출 시에도 원리는 100% 똑같다!
        changePrimitive(a);
        System.out.println("메서드 호출 후 a = " + a); // 여전히 10!

        changeReference(dataA);
        System.out.println("메서드 호출 후 dataA.value = " + dataA.value); // 999로 변경됨!
    }

    static void changePrimitive(int x) {
        x = 999; // 복사받은 지역변수 x만 바뀜
    }

    static void changeReference(Data dataX) {
        dataX.value = 999; // 복사받은 주소(x001)를 따라가 실제 객체 내부를 바꿈!
    }
}
```
```text
기본형 a = 10, b = 20
참조형 dataA.value = 20
참조형 dataB.value = 20
메서드 호출 후 a = 10
메서드 호출 후 dataA.value = 999
```

---

## 3. 변수 초기화 규칙 & `null`, `NullPointerException`

### 변수의 초기값
- **멤버 변수(필드)**: 직접 초기화하지 않으면 자바가 자동으로 초기화! (`int` → `0`, `boolean` → `false`, 참조형 → `null`)
- **지역 변수(메서드 안)**: 자동 초기화 ❌! **반드시 직접 초기화**해야 사용 가능.

### 💥 자바 개발자가 가장 많이 만나는 에러: `NullPointerException (NPE)`
`null`은 **"가리키는 주소가 없음(빈 주소 쪽지)"**을 뜻합니다.
```java
Data data = null;
data.value = 10; // 💥 NullPointerException 발생!
```
- **원인**: 주소가 없는 `null`에 **점(`.`)을 찍어서 찾아가려고 했기 때문**입니다!
- **디버깅 공식**: NPE가 터지면 에러가 난 줄에서 **점(`.`) 왼쪽에 있는 변수가 `null`인지**부터 바로 확인하세요!

### 🧹 가비지 컬렉터(GC)란?
`Data data = new Data();` 후 `data = null;`로 바꾸면, 힙에 남아있는 `Data` 객체는 이제 아무도 주소를 알지 못해 영원히 찾아갈 수 없는 **쓰레기 객체**가 됩니다.
자바의 **GC(Garbage Collector)**가 이런 아무도 참조하지 않는 객체를 주기적으로 자동 청소해서 메모리를 회수해 줍니다!

---

## 🔥 4. 심화 (Deep Dive): "자바는 100% Call-by-Value다" & NPE 방어 전략

### 4-1. 면접 단골 함정: "자바는 참조형을 Call-by-Reference로 넘기나요?"
**정답: 아니요! 자바는 기본형이든 참조형이든 100% Call-by-Value(값에 의한 호출)입니다!**
- 참조형을 넘길 때 변수 자체의 메모리 위치(포인터의 포인터)를 넘기는 게 아니라, **"참조 주소값(예: `x001`)이라는 값을 복사해서"** 넘깁니다.
- **증거 코드**:
  ```java
  static void replace(Data dataX) {
      dataX = new Data(); // dataX에 새 주소(x002)를 넣어도
      dataX.value = 500;
  }
  // 호출한 쪽의 원래 dataA는 여전히 x001을 가리킵니다! (Call-by-Reference였다면 dataA도 바뀌었을 것!)
  ```

### 4-2. 실무에서 `NullPointerException`을 원천 차단하는 3가지 습관
1. **빈 컬렉션 반환**: 데이터가 없을 때 `return null;` 대신 `return Collections.emptyList();` (`List.of()`) 반환.
2. **문자열 비교 시 상수를 앞으로**: `if ("VIP".equals(grade))` (만약 `grade`가 `null`이어도 NPE가 터지지 않고 깔끔하게 `false` 반환!).
3. **Java 8+ `Optional<T>` 활용**: 반환값이 없을 수도 있는 조회 메서드(`findById`)는 `Optional<Member>`로 감싸서 호출자에게 `null` 체크를 강제!

---

## ✅ 5. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. 자바는 대입과 메서드 호출 시 **항상 변수 안의 값을 복사**한다.
2. 기본형은 실제 숫자가 복사되고, 참조형은 **객체의 주소(참조값)**가 복사된다.
3. `null`에 점(`.`)을 찍으면 **`NullPointerException`**이 발생한다.

### 퀴즈
1. **Q1**: `String`은 기본형인가, 참조형인가?
2. **Q2**: 메서드 안에서 매개변수로 받은 `Data d`의 `d.value = 100;`을 실행하면 호출한 쪽 객체의 `value`도 바뀐다. 반면 `d = new Data();`를 실행하면 호출한 쪽 변수가 가리키는 객체도 바뀔까?

<details>
<summary>정답 및 해설 보기</summary>

1. **참조형(클래스)**입니다. (앞 글자가 대문자 `S`!)
2. **아니요, 바뀌지 않습니다!** `d`는 참조값(예: `x001`)을 복사받은 지역 변수이므로, `d` 자체에 새 주소(`x002`)를 덮어써도 원래 호출한 쪽 변수는 여전히 `x001`을 가리킵니다.

</details>

---
👉 다음 강의: [3강. 객체 지향 프로그래밍](./03-oop-basics.md)
