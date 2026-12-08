# 4강. 생성자 (Constructor)

> **한 줄 요약**: 객체를 만들 때마다 `member.name = ...; member.age = ...;`를 일일이 채우면 깜빡 빼먹기 쉽습니다. **생성자는 객체를 생성하는 바로 그 순간에 필수 초기값을 강제로 채워 넣는 안전장치**입니다!

---

## 1. 생성자가 왜 필요할까?

```java
// ❌ 생성자 없을 때: 실수로 init을 안 불러도 컴파일 통과 -> 이름 null인 유령 회원 탄생!
Member m = new Member();
// m.name = "홍길동"; 깜빡함!
```
**생성자**를 만들면 `new Member("홍길동", 25, 90)`처럼 **생성 시점에 필수 값을 강제**할 수 있습니다!

### 생성자 작성 규칙 2가지
1. 생성자의 이름은 **클래스 이름과 정확히 같아야** 한다 (대문자 시작!).
2. **반환 타입이 없다** (`void`도 적지 않는다!).

---

## 2. `this` 키워드, 생성자 오버로딩 & `this()`

### 💻 따라 치기 예제: `MemberConstruct.java` & `ConstructMain.java`
```java
// 파일명: MemberConstruct.java
public class MemberConstruct {
    String name;
    int age;
    int grade;

    // 생성자 1: 3개 값 모두 받는 생성자
    MemberConstruct(String name, int age, int grade) {
        this.name = name;   // this.name = 내 객체의 멤버 변수 / name = 파라미터!
        this.age = age;
        this.grade = grade;
    }

    // 생성자 2 (오버로딩): grade 생략 시 기본값 50점 자동 설정!
    MemberConstruct(String name, int age) {
        this(name, age, 50); // ✅ 자기 자신의 다른 생성자 호출! (반드시 첫 줄에 작성!)
    }
}
```

```java
// 파일명: ConstructMain.java
public class ConstructMain {
    public static void main(String[] args) {
        MemberConstruct m1 = new MemberConstruct("김자바", 20, 90);
        MemberConstruct m2 = new MemberConstruct("이초보", 22); // grade는 자동으로 50!

        System.out.println(m1.name + " / 나이:" + m1.age + " / 성적:" + m1.grade);
        System.out.println(m2.name + " / 나이:" + m2.age + " / 성적:" + m2.grade);
    }
}
```
```text
김자바 / 나이:20 / 성적:90
이초보 / 나이:22 / 성적:50
```

### ⚠️ 초보자가 꼭 알아야 할 '기본 생성자' 규칙!
- 클래스에 **생성자가 하나도 없으면**, 자바 컴파일러가 눈에 안 보이는 기본 생성자 `MemberConstruct() {}`를 **자동으로 만들어 줍니다.**
- 하지만 **생성자를 단 하나라도 직접 만들면**, 자바는 기본 생성자를 **자동 생성하지 않습니다!**
  - 그래서 `new MemberConstruct()`를 호출하면 컴파일 에러가 나며, 덕분에 필수 값 누락을 원천 차단할 수 있습니다!

---

## 🔥 3. 심화 (Deep Dive): 실무 객체 생성 패턴 — 정적 팩토리 메서드 & 빌더

### 3-1. 생성자 대신 이름을 붙이는 '정적 팩토리 메서드(Static Factory Method)'
생성자는 이름이 항상 클래스명과 같아서 파라미터가 비슷하면 헷갈립니다. 실무에서는 의미 있는 이름의 `static` 메서드로 생성자를 감싸는 기법(`of`, `from`, `create`)을 아주 자주 씁니다!
```java
public class Member {
    private final String name;
    private final String grade;

    private Member(String name, String grade) {
        this.name = name;
        this.grade = grade;
    }

    // ✅ 메서드 이름만 봐도 의도가 명확!
    public static Member createVip(String name) {
        return new Member(name, "VIP");
    }

    public static Member createBasic(String name) {
        return new Member(name, "BASIC");
    }
}
// 사용: Member vip = Member.createVip("김단골");
```

### 3-2. 파라미터가 5개 이상 많을 때: 빌더 패턴(Builder Pattern)
`new Order(1L, "아메리카노", 4500, 1000, true, false)`처럼 인자가 많으면 순서를 헷갈리기 쉽습니다.
실무에서는 Lombok `@Builder`를 붙여 `Order.builder().menuName("아메리카노").price(4500).build()`처럼 가독성을 극대화합니다.

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 생성자는 객체 생성 직후 필수 초기값을 강제해 **불완전한 객체 탄생을 막는다.**
2. `this`는 **인스턴스 자기 자신의 참조값**, `this()`는 **내 클래스 안의 다른 생성자 호출**(반드시 첫 줄!).
3. 생성자를 하나라도 직접 정의하면 **기본 생성자는 자동 생성되지 않는다.**

### 퀴즈
1. **Q1 (O/X)**: 생성자는 반환값이 없으므로 `public void Member() {}`처럼 `void`를 붙여야 한다.
2. **Q2**: `this(name, age, 50);`을 생성자 코드의 두 번째 줄(예: `System.out.println(...)` 아래)에 작성하면 어떻게 되는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: `void`를 붙이면 생성자가 아니라 이름이 `Member`인 일반 메서드가 됩니다. 생성자에는 반환 타입 자체를 쓰지 않습니다.
2. **컴파일 에러**가 발생합니다! `this()`는 반드시 생성자 본문의 **첫 번째 줄**에서만 호출할 수 있습니다.

</details>

---
👉 다음 강의: [5강. 패키지와 접근 제어자](./05-package-and-access.md)
