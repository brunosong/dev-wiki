---
선택: "No"
---

# Interface default method는 기능을 제공하기에 적합한가?

자바 interface에는 default 메소드가 존재합니다. 자바 8부터 지원을 하였으며 기존에 자바 interface는 구현체를 만들 수 없는 문제와, static 메소드를 만들 수 없는 문제를 해결하였습니다.

디폴트 메소드가 생기면서 좋아진 점부터 보겠습니다.

```java
public interface List {}

public class ArrayList implements List {}

public class LinkedList implements List {}
```

실제 List를 구현한 구현체들입니다. 여기서 List에 특정한 기능을 넣고 싶어졌다면 어떻게 해야 할까요?

자바 8 이전에는 인터페이스 안에 기능을 넣을 수 없었습니다. 명세를 추상 메소드로 정의할 수 있었을 뿐입니다. List를 쓰는 클라이언트에게 새 기능을 제공하려면 List를 구현한 모든 구현체에 새 추상 메소드를 구현하도록 강제해야 했습니다. 상당히 부담스러운 작업입니다.

디폴트 메소드가 등장하면서 기능이 필요하면 인터페이스에서 바로 바디를 만들어 제공할 수 있게 됐습니다. 구현체가 그 기능을 직접 구현하고 싶다면 예전처럼 오버라이드하면 됩니다.

여기서 본론입니다. 디폴트 메소드로 기능만을 제공해서 클래스의 기능 확장에 쓸 수 있을까요?

디폴트 메서드가 기능을 제공할 수 있게 됐다고 했습니다. 그렇다면 특정 클래스의 기능을 확장할 때, 인터페이스에 디폴트 메소드만 정의해서 기능을 확장하도록 쓸 수 있게 된 셈입니다.

---

## 1. 다중상속 입장에서 살펴보기

자바는 다중 상속이 불가능합니다. 상속은 한 클래스만 가능합니다.

```java
public class ClassA {
	public ClassA createA() {
		// 엄청 복잡한 로직
	}
}

public class ClassB {
	public ClassA createB() {
		// 엄청 복잡한 로직
	}
}

// 두개의 기능을 같이 쓰고 싶은데??? 
public class ClassC extends ClassA, ClassB {
	// 불가능
} 
```

위처럼 `ClassC`는 서로 관계가 없는 `ClassA`의 기능과 `ClassB`의 기능을 함께 쓰고 싶습니다. 하지만 자바에서는 불가능합니다. 그렇다면 이 문제를 인터페이스로 해결할 수 있을까요?

```java
public interface InterfaceA { ClassA createA(); }

public interface InterfaceB { ClassB createB(); }

// 두개의 기능을 같이 쓰고 싶은데??? 
public class ClassC implements InterfaceA, InterfaceB {
	@Override
  public ClassA createA() {}

  @Override
  public ClassB createB() {}
} 
```

인터페이스를 두 개 선언했습니다. 그런데 문제가 있습니다. `ClassC`가 오히려 기능을 제공해야 하는 상황입니다. 이게 인터페이스를 기능 확장 용도로 쓰지 않았던 이유입니다.

하지만 디폴트 메소드가 등장하면서는 상황이 조금은 달라졌습니다.

```java
public interface InterfaceA {
	default ClassA createA() {
		// 복잡한 로직 (생성도 하고 다른 클래스 호출도 하고)
	}
}

public interface InterfaceB {
	default ClassB createB() {
		// 복잡한 로직 (생성도 하고 다른 클래스 호출도 하고)
	}
}

public class ClassC implements InterfaceA, InterfaceB {
	public void call() {
		ClassA classA = createA();
		ClassB classB = createB();
	}
}
```

인터페이스가 기능을 제공할 수 있게 됐습니다. `ClassC`는 `InterfaceA`의 기능으로 `ClassA` 객체를 받고, `InterfaceB`의 기능으로 `ClassB` 객체를 받을 수 있게 됐습니다. 그럼 이렇게 써도 정말 문제가 없을까요?

### 1.1 다이아몬드 문제 발생

다이아몬드 문제는 인터페이스끼리 이름이 같은 메소드가 있을 때 어떤 메소드를 호출할지 알 수 없는 문제입니다. 위 예제처럼 printA(), printB()로 이름이 명확히 다르면 생기지 않습니다. 하지만 서로 전혀 연관이 없는 인터페이스를 구현하다 보면 이름이 겹칠 수 있습니다.

```java
public interface InterfaceA {
	default ClassA createObject() {
		// 복잡한 로직 (생성도 하고 다른 클래스 호출도 하고)
	}
}

public interface InterfaceB {
	default ClassB createObject() {
		// 복잡한 로직 (생성도 하고 다른 클래스 호출도 하고)
	}
}

public class ClassC implements InterfaceA, InterfaceB {
	public void call() {
		???? = createObject();
	}
}
```

이런 상황은 컴파일할 때 잡히기 때문에 개발자가 확인할 수는 있습니다.

```java
public class ClassC implements InterfaceA, InterfaceB {
    @Override
    public ClassB createObject() {
        return InterfaceB.super.createObject();
    }
}
```

결국 위와 같은 방식을 써야 합니다.

### 1.2 인터페이스 역할 문제

인터페이스의 디폴트 메소드에 복잡한 로직을 넣으면 어떤 문제가 생길까요? 동작에는 대개 문제가 없습니다. 하지만 인터페이스가 본래 역할을 충실히 하는지에는 문제가 있을 수 있습니다.

인터페이스의 기본 역할은 클래스 간의 중간다리 역할을 하거나, 그 클래스가 제공하는 기능에 대한 계약을 정의하는 것입니다.

```java
public interface InterfaceA {
	default ClassA createObject() {
		ClassA classA = new ClassA();
		return classA.createA();
	}
}
```

이 예시에서 `ClassA`의 메소드가 바뀌면 `InterfaceA`도 바꿔야 합니다. 인터페이스는 외부 클래스에 의존하지 않아야 한다는 원칙이 있습니다. 전혀 다른 클래스의 변경이 인터페이스에 영향을 준다면 좋은 선택이 아닙니다.

그렇다면 해결 방법으로 외부에서 객체를 주입받아 사용하게 한다면 문제가 없을까요?

```java
public interface InterfaceA {
	default ClassA print(ClassA classA) {
		return classA.createA();
	}
}
```

얼핏 보면 문제가 없어 보이지만 여전히 `InterfaceA`는 `ClassA`에 의존합니다. 근본적인 해결 방법이 아닙니다.

---

## 2. Interface에서 Interface 상속

```java
public interface InterfaceA {
	default ClassA createObjectA() {
		// 복잡한 로직 (생성도 하고 다른 클래스 호출도 하고)
	}
}

public interface InterfaceB extends InterfaceA {
	default ClassB createObjectB() {
		...
		ClassA classA = createObjectA();
		...
	}
}

public class ClassC implements InterfaceB {
	public void call() {
		ClassB classB = createObjectB();
	}
}
```

위 예제처럼 문제를 해결하는 건 어떨까요?

먼저 생각해 볼 문제는 `InterfaceB`가 `InterfaceA`를 의존하게 된다는 점입니다. 상속받는 것이니 의존은 당연합니다. 그래서 `InterfaceA`의 기능인 `createObjectA()`를 `InterfaceB`에서 쓰는 것은 크게 문제가 없어 보입니다.

```java
ClassC classC = new ClassC();
// 로직
classC.call();
```

이렇게 인터페이스의 default 메소드를 기능 확장으로 써도 원래 의도한 기능 확장은 가능해 보입니다. 그렇다고 이 코드에 문제가 없을까요?

인터페이스가 인터페이스를 상속한다는 건 어떤 의미일까요? 기능의 확장일까요?

정확히는 계약의 확장입니다. 위 예제는 디폴트 메소드를 제공하기 때문에 기능을 제공하는 것처럼 보일 수 있습니다. 하지만 디폴트 메소드가 아니라면 `ClassC`에서 `InterfaceB`가 상속받은 모든 인터페이스를 구현해야 합니다.

실제 기능을 `ClassC`에서 모두 만들어 제공해야 합니다. `ClassC`의 기능을 확장하려고 시작했는데, 인터페이스를 쓰면서 거꾸로 인터페이스에 기능을 제공해야 하는 상황이 된 것입니다.

### 2.1 인터페이스의 역할 문제

이 방식에도 여전히 인터페이스의 역할 문제가 있습니다. 인터페이스는 계약을 나타내는 명세입니다. 디폴트 메소드가 생겼다고 해서 인터페이스의 역할이 바뀐 것은 아닙니다.

인터페이스를 쓰는 Client, 즉 인터페이스 소비자 입장에서는 "이 인터페이스의 구현체를 쓰면 특정 기능을 제공받을 수 있다"고 봅니다. 반면 `ClassC`, 즉 인터페이스 구현체 입장에서는 "이 인터페이스를 구현하려면 여기 정의된 모든 기능을 만들어 Client에 제공해야 한다"고 봅니다. 입장이 완전히 다른 상황이 됩니다.

처음에 `ClassC`의 목적은 기능을 확장하는 것뿐이었습니다. 그런데 디폴트 메소드에 기능을 넣을 수 있다는 점을 이용해 확장하려다가, 오히려 확장된 기능을 제공해야 하는 상황이 되어 버렸습니다.

```java
public class ClassZ {
    private InterfaceB interfaceB;

    public ClassZ(InterfaceB interfaceB) { this.interfaceB = interfaceB; }

    public void call() {
        ClassB object = interfaceB.createObject();
        ...
    }
}

class Main {
    public static void main(String[] args) {
        ClassZ classZ = new ClassZ(new ClassC());
        classZ.call();
    }
}
```

인터페이스는 위와 같이 써야 합니다. 기능 확장만을 위해 인터페이스의 디폴트 메소드를 쓰는 것은 역할에 맞지 않습니다.
