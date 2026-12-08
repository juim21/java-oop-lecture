# 5강. 패키지와 접근 제어자 (캡슐화 완성)

> **한 줄 요약**: 폴더 정리하듯 클래스를 **패키지(Package)**로 정리하고, 금고에 자물쇠를 채우듯 **접근 제어자(`private`~`public`)**로 내부 데이터를 보호하여 진짜 캡슐화를 완성합니다!

---

## 1. 패키지(Package)와 `import`

클래스가 수백 개로 늘어나면 폴더별로 분류해야 합니다. 자바에서 이 폴더가 바로 **패키지**입니다.
- **규칙 1**: 파일 맨 첫 줄에 현재 폴더 위치를 `package com.beancafe.order;`처럼 선언한다.
- **규칙 2**: 패키지 이름은 모두 **소문자**를 사용하고, 보통 회사 도메인 거꾸로(`com.회사이름.프로젝트명`) 짓는다.
- **다른 패키지 클래스 쓰기**: `import com.beancafe.member.Member;`로 불러오면 짧은 이름 `Member`로 바로 사용 가능! *(이름이 같은 두 클래스를 동시에 써야 하면 하나만 `import`하고 나머지는 전체 경로로 적습니다.)*

---

## 2. 접근 제어자 4가지 (자물쇠 4단계 🔒)

3강에서 만든 `MusicPlayer`에 큰 허점이 하나 있었습니다!
누군가 밖에서 `player.volume = 99999;`라고 직접 값을 조작하면 스피커가 터져 버립니다!
이를 막기 위해 **외부 접근을 통제하는 4단계 자물쇠**를 사용합니다.

| 접근 제어자 | 같은 클래스 | 같은 패키지 | 다른 패키지의 자식 클래스 | 어디서나 (전체) | 비유 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`private`** 🔒 | ✅ | ❌ | ❌ | ❌ | 내 방 금고 (나만 열 수 있음) |
| **`default`** *(생략)* | ✅ | ✅ | ❌ | ❌ | 우리 집 거실 (같은 패키지 식구만) |
| **`protected`** | ✅ | ✅ | ✅ | ❌ | 가족 + 분가한 자식까지 |
| **`public`** 🔓 | ✅ | ✅ | ✅ | ✅ | 공원 (누구나 접근 가능) |

### 💻 따라 치기 예제: 안전한 `Speaker.java`
```java
// 파일명: Speaker.java
public class Speaker {
    private int volume; // 🔒 외부에서 직접 speaker.volume = 200; 못하게 차단!

    public Speaker(int volume) {
        this.volume = volume;
    }

    public void volumeUp() {
        if (volume >= 100) {
            System.out.println("음량을 증가할 수 없습니다. 최대 음량(100)입니다!");
        } else {
            volume += 10;
            System.out.println("음량을 10 증가합니다. 현재 음량: " + volume);
        }
    }

    public void showVolume() {
        System.out.println("현재 음량: " + volume);
    }
}
```
```java
// 파일명: SpeakerMain.java
public class SpeakerMain {
    public static void main(String[] args) {
        Speaker speaker = new Speaker(90);
        speaker.volumeUp(); // 100
        speaker.volumeUp(); // 최대 음량 차단!

        // speaker.volume = 200; // ❌ 컴파일 에러! private이라 외부에서 절대 못 건드림!
        speaker.showVolume();
    }
}
```

---

## 3. 캡슐화(Encapsulation) 완성 공식 2줄

좋은 캡슐화를 만들려면 딱 두 가지만 지키면 됩니다:
1. **데이터(필드)는 무조건 `private`으로 숨겨라!** (외부에서 직접 변수 값을 훼손하지 못하도록!)
2. **외부에서 꼭 써야 하는 기능(메서드)만 `public`으로 열어두고**, 내부 보조용 메서드는 `private`으로 숨겨라!

```java
public class BankAccount {
    private int balance; // 🔒 데이터는 숨김!

    public void deposit(int amount) { // 🔓 꼭 필요한 버튼만 공개!
        if (isAmountValid(amount)) {
            balance += amount;
        } else {
            System.out.println("유효하지 않은 금액입니다.");
        }
    }

    public int getBalance() { return balance; }

    // 🔒 내부 검증용 헬퍼 메서드는 숨김! (사용자가 알 필요 없음)
    private boolean isAmountValid(int amount) {
        return amount > 0;
    }
}
```

---

## 🔥 4. 심화 (Deep Dive): "필드를 `private`으로 막아놓고 `public setXxx()`를 다 열면?"

초보자가 흔히 저지르는 실수:
*"필드는 다 `private`으로 했고, 편하게 쓰려고 모든 필드에 `public` Getter/Setter를 다 만들었어요!"*

- **문제점**: `private int balance;`에 아무 검증 없는 `public void setBalance(int balance)`를 열어두면, 사실상 **`public int balance;`와 똑같이 캡슐화가 깨집니다!** 어디서 잔액이 이상하게 바뀌었는지 추적할 수 없게 됩니다.
- **실무 정석**:
  - **Setter(`setBalance`)를 닫고**, 도메인 의미가 담긴 메서드(**`deposit(amount)`**, **`withdraw(amount)`**)만 여세요!
  - 메서드 이름만 봐도 "왜 값이 바뀌는지" 의도가 드러나고, 검증 로직이 한곳에 모여 안전해집니다.

---

## ✅ 5. 핵심 요약 & 퀴즈

### 핵심 요약
1. **패키지**는 클래스를 논리적 폴더로 묶어 이름 충돌을 막고 구조를 정리한다.
2. 접근 제어자는 좁은 순서대로 **`private` → `default`(생략) → `protected` → `public`**이다.
3. **데이터는 모두 `private`, 외부에 제공할 기능만 `public`**으로 두는 것이 캡슐화의 정석이다.

### 퀴즈
1. **Q1**: 접근 제어자를 아무것도 적지 않았을 때(`int price;`) 적용되는 접근 범위는?
2. **Q2**: 최상위 클래스(`public class Speaker`) 앞에 붙일 수 있는 접근 제어자 2가지는?

<details>
<summary>정답 및 해설 보기</summary>

1. **`default` (package-private)**: 같은 패키지 안의 클래스들만 접근할 수 있습니다.
2. **`public`**과 **`default`(생략)** 2가지만 가능합니다! (최상위 클래스에 `private`이나 `protected`는 붙일 수 없습니다.)

</details>

---
👉 다음 강의: [6강. 자바 메모리 구조와 `static`](./06-memory-and-static.md)
