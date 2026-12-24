# RequestContextHolder

앞의 문제를 처리하려면 `RequestContextHolder`를 알아볼 필요가 있습니다.

```java
public abstract class RequestContextHolder  {

	  private static final boolean jsfPresent =
				ClassUtils.isPresent("javax.faces.context.FacesContext", RequestContextHolder.class.getClassLoader());
	
		private static final ThreadLocal<RequestAttributes> requestAttributesHolder =
				new NamedThreadLocal<>("Request attributes");
	
		private static final ThreadLocal<RequestAttributes> inheritableRequestAttributesHolder =
				new NamedInheritableThreadLocal<>("Request context");

		...
}
```

중요해 보이는 세 가지를 가져왔습니다.

`ThreadLocal<RequestAttributes>`만 봐도 알 수 있듯이, `RequestContextHolder`는 `ThreadLocal`로 Request와 Response의 상태를 저장하는 것으로 보입니다.

> [!tip]
> `ThreadLocal`은 한 스레드에서 생성된 값을 그 스레드가 끝날 때까지 유지시켜 주는 기능입니다. 스레드 풀에서 쓸 때는 주의해야 합니다.
