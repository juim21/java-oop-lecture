# 11강. 다형성과 좋은 설계 (OCP → 스프링으로 가는 다리 🌉)

> **한 줄 요약**: 지금까지 배운 클래스, 캡슐화, 상속, 인터페이스, 다형성을 모두 합쳐 **"새 결제 수단이 100개 추가되어도 기존 코드를 단 한 줄도 고치지 않는 설계(OCP)"**를 직접 만들어 봅니다! 그리고 여기서 만나는 마지막 한계가 바로 **스프링(Spring)**을 배우는 이유입니다.

---

## 1. 실전 예제: 💳 다중 결제 시스템 만들기

카카오페이, 네이버페이, 토스페이를 지원하는 결제 시스템을 만듭니다.
처음에는 **운전자(`PayService`)가 인터페이스(`Pay`)에만 의존**하도록 설계해 봅시다!

```mermaid
flowchart LR
    PS["PayService (클라이언트)<br/>결제 수단만 호출!"] --> PAY["Pay (인터페이스 - 역할)<br/>boolean pay(int amount)"]
    PAY -.-> K["KakaoPay"]
    PAY -.-> N["NaverPay"]
    PAY -.-> T["TossPay (신규 추가!)"]
```

### 💻 따라 치기 예제: OCP를 지키는 결제 시스템
```java
// 1. 역할(인터페이스): Pay.java
public interface Pay {
    boolean pay(int amount);
}

// 2. 구현체들: KakaoPay.java, NaverPay.java, DefaultPay.java
public class KakaoPay implements Pay {
    @Override
    public boolean pay(int amount) {
        System.out.println("카카오페이와 연결합니다 -> " + amount + "원 결제 완료!");
        return true;
    }
}

public class NaverPay implements Pay {
    @Override
    public boolean pay(int amount) {
        System.out.println("네이버페이와 연결합니다 -> " + amount + "원 결제 완료!");
        return true;
    }
}

// ✅ Null Object 패턴: 없는 결제 수단일 때 null 대신 실패 전용 객체 반환! (NPE 방지!)
public class DefaultPay implements Pay {
    @Override
    public boolean pay(int amount) {
        System.out.println("지원하지 않는 결제 수단입니다.");
        return false;
    }
}
```

```java
// 3. 결제 수단 선택기: PayStore.java
public abstract class PayStore {
    public static Pay findPay(String option) {
        if (option.equals("kakao")) {
            return new KakaoPay();
        } else if (option.equals("naver")) {
            return new NaverPay();
        } else {
            return new DefaultPay();
        }
    }
}

// 4. 클라이언트(사용 영역): PayService.java
public class PayService {
    public void processPay(String option, int amount) {
        System.out.println("=== 결제를 시작합니다: option=" + option + ", amount=" + amount + " ===");

        // ⭐ PayService는 KakaoPay, NaverPay의 존재 자체를 모른다! 오직 Pay 인터페이스만 의존!
        Pay pay = PayStore.findPay(option);
        boolean result = pay.pay(amount);

        System.out.println(result ? "결제가 성공했습니다.\n" : "결제가 실패했습니다.\n");
    }
}
```

```java
// 5. 실행: PayMain.java
public class PayMain {
    public static void main(String[] args) {
        PayService payService = new PayService();
        payService.processPay("kakao", 5000);
        payService.processPay("naver", 10000);
        payService.processPay("bad", 3000);
    }
}
```

---

## 2. OCP (개방-폐쇄 원칙)의 위력 체감하기!

이제 기획자가 말합니다: **"토스페이(`TossPay`)도 추가해 주세요!"**
- **확장에는 열려 있음(Open)**: `class TossPay implements Pay`만 새로 추가!
- **변경에는 닫혀 있음(Closed)**: 핵심 비즈니스 코드인 **`PayService.java`는 단 한 줄도 수정하지 않아도 됩니다!**

---

## 🔥 3. 심화 (Deep Dive): 여기서 '스프링 핵심 원리'로 이어집니다! 🌉

잠깐! 위 코드에서 **아주 작은 아쉬움** 하나가 보이지 않나요?
- `PayService`는 안 고쳐도 됐지만, **`PayStore` 안에는 여전히 `if/else`와 `new KakaoPay()`, `new NaverPay()`가 남아 있습니다!**
- 새 결제 수단이 생길 때마다 누군가는 `PayStore`에 `else if`를 추가하고 `new TossPay()`를 해줘야 하죠.

**이 마지막 매듭을 완벽하게 풀어주는 프레임워크가 바로 스프링(Spring)입니다!**
- 스프링에서는 `TossPay` 위에 `@Component` 딱 한 줄만 붙이면,
- **스프링 DI 컨테이너**가 자동으로 `Map<String, Pay>`에 `"tossPay"`를 꽂아 넣어 **`PayStore`의 `if/else`마저 완전히 사라집니다!**

👉 지금 여기까지 이해하셨다면, 이제 **[🌱 스프링 핵심 원리 강의](https://juim21.github.io/spring-core-lecture/)**의 1강~9강이 말도 안 되게 선명하게 보이실 겁니다!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. **클라이언트(`PayService`)가 인터페이스(`Pay`)에만 의존**하도록 설계하면, 새로운 구현체가 늘어나도 클라이언트 코드를 수정하지 않는 **OCP**를 달성할 수 있다.
2. 존재하지 않는 옵션을 처리할 때 `null` 대신 실패 전용 객체(`DefaultPay`)를 반환하면 NPE를 깔끔하게 없앨 수 있다(**Null Object 패턴**).
3. 남은 `new 구현체()` 조립 책임을 외부 컨테이너에 맡기는 것이 **스프링의 DI(의존관계 주입)**이다!

### 퀴즈
1. **Q1**: 위 결제 시스템에 `ApplePay`를 추가할 때, `PayService`의 코드는 몇 줄 수정해야 하는가?
2. **Q2**: `PayStore.findPay()`에서 일치하는 결제 수단이 없을 때 `return null;` 대신 `return new DefaultPay();`를 반환하면 어떤 장점이 있는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **0줄**: `PayService`는 `Pay` 인터페이스에만 의존하므로 단 한 줄도 바꿀 필요가 없습니다!
2. 호출하는 쪽(`PayService`)에서 매번 `if (pay != null)` 검사를 하지 않아도 **항상 안전하게 `pay.pay(amount)`를 호출**할 수 있고 `NullPointerException`을 원천 차단합니다!

</details>

---
👉 마지막 부록: [부록. 종합 실습 프로젝트 & 자바 OOP 면접 Q&A 15선](./12-practice-and-interview.md)
