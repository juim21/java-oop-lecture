# 3강. 객체 지향 프로그래밍 (OOP의 시작)

> **한 줄 요약**: 지금까지는 데이터(클래스)와 기능(메서드)이 따로 놀았습니다. **데이터와 그 데이터를 다루는 메서드를 하나의 클래스 안에 똘똘 뭉쳐 넣는 것** — 이것이 바로 객체 지향 프로그래밍의 출발점입니다!

---

## 1. 절차 지향 vs 객체 지향 (🎵 음악 플레이어 만들기)

음악 플레이어(전원 켜기/끄기, 볼륨 올리기/내리기, 상태 확인)를 두 가지 방식으로 만들어 비교해 봅시다!

### ❌ 방식 1: 절차 지향 (데이터와 기능이 분리됨)
```java
// 데이터만 덩그러니 있는 클래스
public class MusicPlayerData {
    int volume = 0;
    boolean isOn = false;
}

// 기능은 밖에서 데이터 필드를 직접 꺼내서 조작!
public class ProceduralMain {
    public static void main(String[] args) {
        MusicPlayerData data = new MusicPlayerData();
        on(data);
        volumeUp(data);
        volumeUp(data);
        showStatus(data);
        off(data);
    }

    static void on(MusicPlayerData data) {
        data.isOn = true;
        System.out.println("음악 플레이어를 시작합니다.");
    }
    static void volumeUp(MusicPlayerData data) {
        data.volume++;
        System.out.println("볼륨: " + data.volume);
    }
    static void showStatus(MusicPlayerData data) {
        System.out.println("상태: " + (data.isOn ? "ON, 볼륨=" + data.volume : "OFF"));
    }
    static void off(MusicPlayerData data) {
        data.isOn = false;
        System.out.println("음악 플레이어를 종료합니다.");
    }
}
```
- **한계**: `MusicPlayerData`의 변수명 `volume`을 `soundLevel`로 바꾸면, 밖에 흩어져 있는 모든 메서드를 찾아 고쳐야 합니다! 데이터와 기능이 떨어져 있어서 유지보수가 힘듭니다.

---

### ✅ 방식 2: 객체 지향 (데이터 + 기능을 한 클래스에 결합!)
"음악 플레이어"라는 현실 세계의 물건처럼, **속성(데이터)과 행동(메서드)을 `MusicPlayer` 클래스 안에 하나로 묶습니다!**

```java
// 파일명: MusicPlayer.java
public class MusicPlayer {
    int volume = 0;
    boolean isOn = false;

    void on() {
        isOn = true;
        System.out.println("음악 플레이어를 시작합니다.");
    }

    void off() {
        isOn = false;
        System.out.println("음악 플레이어를 종료합니다.");
    }

    void volumeUp() {
        volume++;
        System.out.println("볼륨: " + volume);
    }

    void volumeDown() {
        volume--;
        System.out.println("볼륨: " + volume);
    }

    void showStatus() {
        if (isOn) {
            System.out.println("음악 플레이어 ON, 볼륨: " + volume);
        } else {
            System.out.println("음악 플레이어 OFF");
        }
    }
}
```

```java
// 파일명: MusicPlayerMain.java
public class MusicPlayerMain {
    public static void main(String[] args) {
        MusicPlayer player = new MusicPlayer();
        player.on();
        player.volumeUp();
        player.volumeUp();
        player.volumeDown();
        player.showStatus();
        player.off();
    }
}
```
```text
음악 플레이어를 시작합니다.
볼륨: 1
볼륨: 2
볼륨: 1
음악 플레이어 ON, 볼륨: 1
음악 플레이어를 종료합니다.
```

---

## 2. 캡슐화(Encapsulation)의 맛보기

`MusicPlayerMain` 코드를 보세요! 사용하는 사람(`main`)은 **음악 플레이어 내부에 `volume`이나 `isOn` 변수가 어떻게 생겼는지 전혀 몰라도 됩니다!**
그냥 리모컨 버튼 누르듯 `player.on()`, `player.volumeUp()`만 호출하면 끝입니다.

- **캡슐화**: 속성과 기능을 하나로 묶고, 외부에는 꼭 필요한 기능(버튼)만 깔끔하게 제공하는 것!
- **장점**: 나중에 `MusicPlayer` 내부에서 `volume` 변수명을 바꾸거나 최대 볼륨 제한 로직을 추가해도, **`MusicPlayerMain` 코드는 단 한 줄도 고칠 필요가 없습니다!**

---

## 🔥 3. 심화 (Deep Dive): 응집도·결합도와 "Tell, Don't Ask" 원칙

### 3-1. 높은 응집도(High Cohesion) & 낮은 결합도(Low Coupling)
좋은 객체 지향 설계의 2대 지표입니다.
- **응집도**: 한 클래스 안의 데이터와 메서드가 얼마나 긴밀하게 관련되어 있는가? (`MusicPlayer` 안에 `volume`과 `volumeUp()`이 같이 있으므로 응집도 ↑)
- **결합도**: 한 클래스를 수정할 때 다른 클래스를 얼마나 많이 고쳐야 하는가? (`MusicPlayerMain`은 내부 필드를 모르므로 결합도 ↓)

### 3-2. 실무 핵심 원칙: "물어보지 말고 시켜라! (Tell, Don't Ask)"
초보자가 스프링 서비스 코드를 짤 때 가장 흔히 하는 실수(빈약한 도메인 모델)입니다:
```java
// ❌ Ask (데이터를 꺼내서 밖에서 계산 — 절차 지향 습관!)
if (account.getBalance() >= amount) {
    account.setBalance(account.getBalance() - amount);
}

// ✅ Tell (객체 스스로 판단하고 처리하게 시킴 — 진짜 객체 지향!)
account.withdraw(amount);
```
데이터를 가진 객체가 **직접 자기 데이터를 책임지고 변경**하도록 메서드를 만들어야, 비즈니스 규칙(잔액 부족 검증 등)이 한곳에 모여 버그가 사라집니다!

---

## 💻 4. 직접 따라 해보기 미션 & 퀴즈

### 실습 미션: 은행 계좌(`Account`) 객체 만들기
- 속성: `int balance` (잔액, 초기값 0)
- 기능: `deposit(int amount)` (입금), `withdraw(int amount)` (출금 — 잔액 부족 시 `"잔액 부족"` 출력 후 출금 안 함)
- `main`에서 10,000원 입금 → 9,000원 출금 → 2,000원 출금(잔액 부족 출력!) → 최종 잔액 1,000원 출력해 보기!

<details>
<summary>모범 답안 코드 보기</summary>

```java
public class Account {
    int balance;

    void deposit(int amount) {
        balance += amount;
    }

    void withdraw(int amount) {
        if (balance >= amount) {
            balance -= amount;
        } else {
            System.out.println("잔액 부족");
        }
    }
}
```
</details>

### 퀴즈
1. **Q1**: 절차 지향과 객체 지향의 가장 본질적인 차이는 무엇인가?
2. **Q2**: "Tell, Don't Ask" 원칙에 따라 `order.getStatus() == PAID`를 밖에서 일일이 체크하기보다 더 좋은 객체 지향 방식은?

<details>
<summary>정답 및 해설 보기</summary>

1. 절차 지향은 **실행 순서(절차)**를 중심으로 데이터와 기능을 분리해 다루는 반면, 객체 지향은 **객체(사물)**를 중심으로 **관련 데이터와 기능을 하나의 클래스로 묶어** 객체 간의 협력으로 프로그램을 구성합니다.
2. `order.isPaid()` 또는 `order.cancel()`처럼 **객체에게 직접 물어보거나 행동을 시키는 메서드**를 도메인 클래스 내부에 두는 것입니다.

</details>

---
👉 다음 강의: [4강. 생성자 (Constructor)](./04-constructor.md)
