# 부록. 종합 실습 미션 & 자바 OOP 면접 Q&A 15선

> **이 문서의 목적**: 1강~11강의 모든 개념을 한 번에 연습할 수 있는 **종합 실습 프로젝트**와, 백엔드 신입·주니어 면접에 가장 자주 나오는 **자바 OOP 핵심 질문 15선**을 정리합니다.

---

## 1. 🛠️ 종합 따라하기 실습: 쇼핑몰 장바구니(`ShoppingCart`) 만들기

1~11강 개념(클래스, 생성자, `private` 캡슐화, `final`, 상속/다형성)을 총동원해 직접 만들어 보세요!

### 요구사항
1. **추상 부모 상품 `Item`**: `private final String name`, `private final int price`, `public void print()`
2. **자식 상품 2종**:
   - `Book extends Item`: `author`(저자) 추가, `print()` 오버라이딩
   - `Album extends Item`: `artist`(아티스트) 추가, `print()` 오버라이딩
3. **장바구니 `ShoppingCart`**:
   - `private final Item[] items = new Item[10];` (최대 10개)
   - `addItem(Item item)`: 다형성 덕분에 `Book`이든 `Album`이든 모두 담을 수 있음! (10개 초과 시 `"장바구니가 가득 찼습니다."` 출력)
   - `displayItems()`: 담긴 모든 상품의 `print()` 호출 + 전체 총 가격 계산 출력!

<details>
<summary>모범 구현 코드 보기</summary>

```java
public abstract class Item {
    private final String name;
    private final int price;

    protected Item(String name, int price) {
        this.name = name;
        this.price = price;
    }

    public String getName() { return name; }
    public int getPrice() { return price; }

    public void print() {
        System.out.println("상품명: " + name + ", 가격: " + price + "원");
    }
}

public class Book extends Item {
    private final String author;

    public Book(String name, int price, String author) {
        super(name, price);
        this.author = author;
    }

    @Override
    public void print() {
        super.print();
        System.out.println("  - 저자: " + author);
    }
}

public class Album extends Item {
    private final String artist;

    public Album(String name, int price, String artist) {
        super(name, price);
        this.artist = artist;
    }

    @Override
    public void print() {
        super.print();
        System.out.println("  - 아티스트: " + artist);
    }
}

public class ShoppingCart {
    private final Item[] items = new Item[10];
    private int itemCount = 0;

    public void addItem(Item item) {
        if (itemCount >= items.length) {
            System.out.println("장바구니가 가득 찼습니다!");
            return;
        }
        items[itemCount++] = item;
    }

    public void displayItems() {
        System.out.println("=== 장바구니 상품 출력 ===");
        int totalPrice = 0;
        for (int i = 0; i < itemCount; i++) {
            items[i].print(); // 다형성! Book/Album 각각의 print() 실행!
            totalPrice += items[i].getPrice();
        }
        System.out.println("전체 가격 합: " + totalPrice + "원");
    }
}
```
</details>

---

## 2. 자바 OOP 기술 면접 핵심 Q&A 15선

### Q1. 클래스, 객체, 인스턴스의 차이는 무엇인가요?
> **모범 답안**: **클래스**는 객체를 만들기 위한 설계도이고, **객체**는 클래스에서 정의한 특징을 가진 실체입니다. **인스턴스**는 객체가 어떤 클래스로부터 생성되었는지 **관계를 강조**할 때 사용하는 용어입니다(예: `menu1`은 `Menu`의 인스턴스).

### Q2. 기본형(Primitive)과 참조형(Reference)의 가장 큰 차이는?
> **모범 답안**: 기본형 변수는 실제 값(`10`, `true`)을 직접 저장하고, 참조형 변수는 힙 메모리에 생성된 객체의 **참조값(메모리 주소)**을 저장합니다. 따라서 대입이나 메서드 호출 시 기본형은 값이 복사되어 독립적이지만, 참조형은 주소가 복사되어 같은 객체를 공유하게 됩니다.

### Q3. 자바는 Call-by-Value인가요, Call-by-Reference인가요?
> **모범 답안**: **100% Call-by-Value**입니다. 참조형 매개변수를 넘길 때도 변수 자체가 아니라 **객체의 참조 주소값이라는 '값'을 복사해서 전달**합니다. 따라서 메서드 안에서 객체 내부 필드는 변경할 수 있지만, 매개변수 자체에 새 객체를 재할당해도 호출한 쪽의 원래 변수는 바뀌지 않습니다.

### Q4. `NullPointerException`은 왜 발생하며 실무에서 어떻게 방어하나요?
> **모범 답안**: `null`(참조 주소가 없음)인 참조 변수에 `.`을 찍어 필드나 메서드에 접근하려 할 때 발생합니다. 실무에서는 빈 컬렉션 반환(`List.of()`), 상수 선비교(`"VIP".equals(str)`), `Optional<T>` 반환, Null Object 패턴 등으로 방어합니다.

### Q5. 생성자를 하나라도 직접 작성하면 왜 기본 생성자가 사라지나요?
> **모범 답안**: 개발자가 필수 초기값을 강제하기 위해 생성자를 정의했는데 컴파일러가 기본 생성자를 몰래 만들어 버리면, 필수 값이 비어 있는 불완전한 객체 생성을 막으려던 의도가 깨지기 때문입니다.

### Q6. 진정한 캡슐화란 무엇인가요? 단순히 `private` + Setter를 만드는 것과 뭐가 다른가요?
> **모범 답안**: 캡슐화는 데이터와 데이터를 다루는 메서드를 하나로 묶고, **외부에서 내부 구현을 직접 조작하지 못하도록 숨기는 것**입니다. 모든 필드에 무분별한 `public` Setter를 열면 사실상 `public` 필드와 다름없어지므로, Setter를 닫고 `deposit()`, `withdraw()`처럼 검증 로직이 담긴 의미 있는 도메인 메서드만 공개해야 합니다.

### Q7. JVM 메모리 구조(메서드, 스택, 힙)의 역할을 설명해 주세요.
> **모범 답안**: **메서드 영역**은 클래스 설계도, `static` 변수, 상수 풀 등 공용 데이터를 보관합니다. **스택 영역**은 스레드마다 독립적으로 존재하며 메서드 호출 프레임과 지역 변수를 LIFO 구조로 관리합니다. **힙 영역**은 `new`로 생성된 모든 인스턴스와 배열이 저장되며 GC의 관리 대상입니다.

### Q8. `static` 메서드 안에서 인스턴스 변수를 바로 사용할 수 없는 이유는?
> **모범 답안**: `static` 메서드는 객체 생성(`new`) 없이 클래스 이름으로 호출할 수 있어 참조값(`this`)이 존재하지 않기 때문에, 힙 영역의 어떤 인스턴스 변수에 접근해야 할지 알 수 없기 때문입니다.

### Q9. `final` 참조형 변수(`final List<String> list`)인데 왜 `list.add()`가 가능한가요?
> **모범 답안**: 참조형 변수에 붙은 `final`은 **변수에 저장된 참조 주소값 자체의 재할당(`list = new ArrayList<>()`)**만 금지할 뿐, 그 주소가 가리키는 힙 객체 내부의 상태를 변경하는 것까지 막지는 않기 때문입니다.

### Q10. 불변 객체(Immutable Object)를 쓰면 어떤 장점이 있나요?
> **모범 답안**: 생성 후 상태가 절대 변하지 않으므로 참조 공유로 인한 예상치 못한 사이드 이펙트를 원천 차단하고, 멀티스레드 환경에서도 별도 락 없이 완벽하게 스레드 안전(Thread-Safe)합니다. Java 16+에서는 `record`로 불변 DTO를 간결하게 작성할 수 있습니다.

### Q11. 상속 시 메모리 구조와 생성자 호출 순서는 어떻게 되나요?
> **모범 답안**: 자식 객체를 생성하면 하나의 인스턴스 안에 **부모와 자식 공간이 함께 생성**됩니다. 생성자는 자식 생성자 첫 줄의 `super(...)`를 통해 최상위 부모까지 올라간 뒤, **최상위 부모 → 중간 부모 → 자식** 순으로 초기화가 완료됩니다.

### Q12. 왜 "상속보다 조합(Composition)을 우선하라"고 하나요?
> **모범 답안**: 상속은 부모와 자식 간의 결합도가 매우 높아 부모의 내부 구현 변경이 자식 전체를 망가뜨릴 수 있고, 불필요한 메서드까지 물려받게 됩니다. 반면 조합(다른 객체를 필드로 품고 위임)은 인터페이스를 통해 유연하게 부품을 교체할 수 있어 유지보수성이 훨씬 뛰어납니다.

### Q13. 다형성의 두 가지 핵심 원리는 무엇인가요?
> **모범 답안**: ① **다형적 참조**(부모 타입 변수가 자식 인스턴스를 참조할 수 있음)와 ② **메서드 오버라이딩 최우선**(변수 타입이 부모라도 실제 인스턴스의 오버라이딩된 메서드가 동적 디스패치로 실행됨)입니다.

### Q14. 추상 클래스와 인터페이스의 차이와 선택 기준은?
> **모범 답안**: 추상 클래스는 공통 상태(인스턴스 필드)와 일부 구현을 물려주는 **단일 상속(IS-A)** 관계에 적합하고, 인터페이스는 인스턴스 필드 없이 순수한 역할 규격만 정의하며 **다중 구현(CAN-DO)**이 가능합니다. 유연한 역할·구현 분리가 필요한 실무에서는 인터페이스를 우선 사용합니다.

### Q15. 순수 자바 다형성만으로는 OCP를 완벽히 지키기 어려운 이유와 해결책은?
> **모범 답안**: 클라이언트는 인터페이스에만 의존하도록 분리할 수 있지만, 어딘가에서는 여전히 `new 구현체()`를 선택하고 조립하는 코드(`PayStore` 등)를 수정해야 합니다. 이 객체 생성과 조립 책임을 외부 컨테이너에 맡기는 **DI(의존관계 주입)** — 즉 **스프링 프레임워크**를 통해 OCP와 DIP를 완성할 수 있습니다.

---

## 🎓 다음 학습으로 바로 넘어가기!
자바 OOP의 모든 기초와 심화를 완주하셨습니다! 🎉
이제 이 개념들이 스프링에서 어떻게 폭발적인 힘을 발휘하는지 바로 이어서 학습해 보세요:

👉 **[🌱 스프링 핵심 원리 - 입문부터 심화까지 (강의 웹페이지)](https://juim21.github.io/spring-core-lecture/)**
