# ☕ 실전 자바 기본편 (OOP 완전 정복) - 입문부터 심화까지

> 인프런 백엔드 로드맵의 핵심 출발점인 **「실전 자바 - 기본편」** 커리큘럼을 바탕으로, **초보자도 눈으로 그림을 보며 바로 따라 칠 수 있는 실행 코드**와 **실무·JVM 내부 원리를 쉽게 풀어낸 심화(Deep Dive)**를 함께 담은 오리지널 강의 노트입니다.

---

## 🎯 이 강의의 특징

1. **그대로 쳐서 바로 실행**: 챕터마다 `main()` 메서드와 예상 출력 결과까지 포함해, IntelliJ에서 바로 따라 치며 결과를 확인할 수 있습니다.
2. **메모리 그림으로 직관적 이해**: 자바에서 가장 헷갈리는 **스택(Stack) · 힙(Heap) · 참조값(`x001`) · `static` · 상속 · 다형성**을 시각 다이어그램으로 풀어냅니다.
3. **스프링 핵심 원리와 완벽 연결**: 마지막 11강(다형성과 설계)을 끝내면 바로 [🌱 스프링 핵심 원리 강의](https://juim21.github.io/spring-core-lecture/)로 자연스럽게 이어집니다!

---

## 🗺️ 전체 커리큘럼 & 학습 로드맵

```mermaid
flowchart TD
    J1["1강. 클래스와 데이터<br/>(객체·인스턴스·배열)"] --> J2["2강. 기본형과 참조형<br/>(참조값·null·GC)"]
    J2 --> J3["3강. 객체 지향 프로그래밍<br/>(절차 vs 객체 지향)"]
    J3 --> J4["4강. 생성자<br/>(this·오버로딩)"]
    J4 --> J5["5강. 패키지와 접근 제어자<br/>(private·캡슐화)"]
    J5 --> J6["6강. 자바 메모리 구조와 static<br/>(Stack·Heap·Method)"]
    J6 --> J7["7강. final과 불변<br/>(상수·참조형 final)"]
    J7 --> J8["8강. 상속<br/>(extends·super·오버라이딩)"]
    J8 --> J9["9강. 다형성 1 - 기본<br/>(캐스팅·instanceof·동적 디스패치)"]
    J9 --> J10["10강. 다형성 2 - 추상과 인터페이스<br/>(abstract·interface)"]
    J10 --> J11["11강. 다형성과 좋은 설계<br/>(역할과 구현·OCP -> 스프링 연결!)"]
    J11 --> J12["부록. 종합 실습 미션 & 면접 Q&A"]
```

| 챕터 | 제목 | 핵심 입문 키워드 | 🔥 심화 (Deep Dive) 키워드 |
| :--- | :--- | :--- | :--- |
| **1강** | [클래스와 데이터](./01-class-and-data.md) | 클래스, 객체, 인스턴스, 참조값(`x001`), 객체 배열 | 힙(Heap) 메모리 배치, 객체 헤더, 참조 배열 구조 |
| **2강** | [기본형과 참조형](./02-primitive-and-reference.md) | 값 복사 vs 참조 복사, `null`, `NullPointerException` | 자바는 100% Call-by-Value, GC 기초, `Optional` 예고 |
| **3강** | [객체 지향 프로그래밍](./03-oop-basics.md) | 절차 지향 vs 객체 지향, 데이터+기능 결합 | 응집도와 결합도, Tell Don't Ask 원칙 |
| **4강** | [생성자](./04-constructor.md) | 생성자, `this`, 기본 생성자, 오버로딩, `this()` | 정적 팩토리 메서드(`of`/`from`), 빌더 패턴 맛보기 |
| **5강** | [패키지와 접근 제어자](./05-package-and-access.md) | `package`, `import`, `private`~`public`, 캡슐화 | 정보 은닉과 유지보수, Setter를 무작정 열면 안 되는 이유 |
| **6강** | [자바 메모리 구조와 static](./06-memory-and-static.md) | 메서드·스택·힙 영역, `static` 변수/메서드 | JVM 런타임 데이터 영역, `StackOverflowError` vs `OOM`, 멀티스레드 `static` 주의 |
| **7강** | [final과 불변](./07-final-and-immutability.md) | `final` 변수, `static final` 상수, 참조형 `final` | 불변 객체(Immutable Object)의 힘, Java `record` |
| **8강** | [상속](./08-inheritance.md) | `extends`, `super`, 생성자 순서, `@Override` | 상속의 메모리 구조(부모+자식 공존), 상속보다 조합(Composition) |
| **9강** | [다형성 1 - 기본](./09-polymorphism-basics.md) | 다형적 참조, 업/다운 캐스팅, `instanceof` | `vtable` 동적 디스패치, Java 16+ 패턴 매칭 `instanceof` |
| **10강** | [다형성 2 - 추상과 인터페이스](./10-abstract-and-interface.md) | `abstract` 클래스, `interface`, 다중 구현 | 추상 클래스 vs 인터페이스 선택 기준, `default` 메서드 |
| **11강** | [다형성과 좋은 설계](./11-polymorphism-and-design.md) | 역할과 구현 분리, OCP 원칙, 결제 시스템 예제 | 순수 자바 OCP의 한계 → 스프링 DI로 이어지는 다리 |
| **부록** | [종합 실습 & 면접 Q&A](./12-practice-and-interview.md) | 따라 치기 실습 프로젝트 가이드 | 자바 OOP 실무 함정 & 핵심 기술 면접 Q&A 15선 |

---

## 🛠️ 실습 환경 준비 (1분 컷)
- **Java 버전**: Java 21 (LTS) 권장 (Java 17 이상이면 100% 동일하게 동작)
- **프로젝트 생성**: IntelliJ → `New Project` → **Language: Java**, **Build system: IntelliJ** (순수 자바라서 스프링이나 Gradle 설정이 전혀 필요 없습니다!)
- **실행 방법**: 각 챕터의 `Main` 클래스를 만들고 초록색 재생 버튼(▶)만 누르면 바로 실행됩니다!
