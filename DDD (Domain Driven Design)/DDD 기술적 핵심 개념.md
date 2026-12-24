# DDD 기술적 핵심 개념

DDD를 코드로 옮길 때 바탕이 되는 개념을 정리했습니다. DIP, 고수준과 저수준 모듈, 그리고 네 영역으로 나눈 프로젝트 구조를 다룹니다.

---

## DIP : Dependency Inversion Principle

A객체가 B객체를 참조해서 써야 하는 경우, 그러니까 다른 클래스의 메서드를 써야 하는 경우에 그 클래스를 직접 참조하지 말고 상위 요소인 추상 클래스나 인터페이스로 참조하라는 원칙입니다.

![[DDD 기술적 핵심 개념 01.png]]

---

## 고수준 모듈? 저수준 모듈?

### 고수준 모듈

도메인(비즈니스)에서 제공해야 하는 기능을 온전하게 제공하는 단일 기능이나 메서드를 말합니다. 쉽게 말하면 Application Layer(응용계층)의 메서드를 고수준 모듈이라고 볼 수 있습니다.

예를 들어 `CalculateDiscountService#calculateDiscountAmount`는 “할인금액 계산”이라는 온전한 기능을 구현하고 제공합니다.

### 저수준 모듈

고수준 모듈은 작은 메서드로 구성되어 있습니다. 이 메서드를 저수준 모듈이라고 합니다. 혼자서는 온전한 기능을 제공할 수 없는 메서드를 말합니다.

`CalculateDiscountService#calculateDiscountAmount`의 로직을 실제로 수행하는 작은 메서드(selectDiscountPolicy, isEnableDiscount)들이 저수준 모듈입니다.

---

## 그렇다면 왜 DIP가 중요할까?

**변하기 쉬운 개념에는 직접 의존하지 않는다**는 것이 핵심입니다.

```java
public class Kid {
	private Robot toy;
	public void setToy(Robot toy) {
		this.toy = toy;
	}
	public void play() {
		System.out.println(toy.toString();	
	}
}
```

고수준 모듈(Kid)이 변하기 쉬운 저수준 모듈(Toy)에 의존하면 변경의 영향에 그대로 노출됩니다. 장난감을 하나 더 추가하려고 Kid 클래스를 수정하게 되었고, 이러면 앞에서 이야기한 OCP를 위반합니다.

```java
public class Kid {
	private Robot toy;
	private Lego legotoy;
	public void setToy(Robot toy) {
		this.toy = toy;
	}
	public void setToy(Lego toy) {
		this.legotoy= toy;
	}
	public void play() {
		System.out.println(toy.toString();	
	}
}
```

“아이는 장난감을 가지고 논다”라는 개념은 거의 변하지 않습니다. 하지만 아이가 가지고 노는 장난감의 종류는 늘 변합니다. 이처럼 구체적인 객체(모형 자동차, 인형, 레고 등)에 직접 의존하지 않고 이것들의 상위 개념을 만들어 의존하는 것이 맞습니다.

```java
public class Kid {

	private Toy toy; // 인터페이스
	
	public void setToy(Robot toy) {
		this.toy = toy;
	}
	
	public void play() {
		System.out.println(toy.toString();	
	}
}
```

---

## 프로젝트 구조

### Presentation : 표현 영역

사용자의 요청을 처리하고 사용자에게 정보를 보여주는 역할을 합니다. 여기서 사용자는 웹 브라우저로 요청을 보내는 클라이언트일 수도 있고 외부 시스템일 수도 있습니다. 외부 시스템은 Front Server가 될 수도 있고, OpenAPI 형태로 요청을 보내는 시스템이 될 수도 있습니다.

![[DDD 기술적 핵심 개념 02.png]]

### Domain : 도메인 영역

시스템(비즈니스)이 제공해야 하는 도메인 규칙을 구현합니다. 비즈니스의 핵심 규칙을 정의하고 구현하는 곳입니다.

### Application : 응용 영역

사용자가 요청한 기능을 실행합니다. 업무 로직을 직접 구현하지 않고 도메인 계층을 조합해서 기능을 실행합니다. 도메인 계층에 구현된 비즈니스 핵심 규칙들을 조합해서 온전한 기능을 제공합니다.

기능 구현을 책임지는 계층이 아니라, 이미 만들어져 있는 기능을 조합해서 온전한 기능을 만드는 계층이라고 생각하면 됩니다.

### Infrastructure : 인프라 영역

Application의 Context 경계를 벗어나는 외부 시스템과의 연동을 구현합니다.

인프라스트럭처와 도메인을 제외한 나머지 계층은 저수준 모듈이 아니라 고수준 모듈에 의존해서 코드를 작성합니다. 반면 도메인과 인프라스트럭처 계층은 저수준 모듈을 구현해서 실제 기능을 제공합니다. 이 점이 다른 계층과의 차이입니다.

---

## 결론

DIP나 OCP 같은 객체지향 SOLID를 생각하지 않거나 중요하지 않다고 여기고 개발하면, 버그 하나 고쳤더니 새 버그가 일곱 개 나오는 상황을 겪게 됩니다.

DIP를 위배하고 코드를 작성해도 구현 자체에는 문제가 없습니다. 위배된 코드는 복잡하지도 않고 아주 단순합니다. 대신 변경의 유연함이 사라집니다.

전통적인 프로젝트 구조로도 DDD를 구현할 수 있습니다. 그런데도 새로운 구조로 네 영역을 나눈 이유는 변경의 유연함을 얻기 위해서입니다.

OOP나 SOLID도 마찬가지입니다. 결국 “변화”라는 바람에 모든 촛불이 꺼지는 것이 아니라, 바람이 불어오는 방향에 있는 촛불만 꺼지도록 하려는 이론입니다.
