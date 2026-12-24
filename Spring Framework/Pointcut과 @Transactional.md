---
tags:
  - AOP
library: "Spring-Aop"
선택: "No"
---

# Pointcut과 @Transactional

## 개요

`Pointcut`으로 `service` 클래스의 메소드를 설정했을 때, 그 메소드에 `@Transactional`이 붙어 있다면 롤백이 어떻게 처리되는지 정리했습니다.

---

## 예제

### 1. 예외 처리 AOP 구성

1.1 Aspect 클래스 작성

```java
package com.example.demo.aop;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class LoggingAspect {

    @Around("execution(* com.example.demo.service.*.*(..))")
    public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
        try {
            logger.info("Method {} is called with arguments {}", joinPoint.getSignature(), joinPoint.getArgs());
            Object result = joinPoint.proceed();
            logger.info("Method {} returned with result {}", joinPoint.getSignature(), result);
            return result;
        } catch (Exception e) {
		        logger.error("Method {} thrown an exception", joinPoint.getSignature(), e);
            throw e;
        }
    }
}
```

1.2 Service 레이어에서 예외 처리

```java
package com.example.demo.service;

import org.springframework.stereotype.Service;

@Service
public class MyService {
		
		@Transactional
    public String doSomething() {
        // 비즈니스 로직
        throw new RuntimeException("Something went wrong");
    }
    
    public String doSomething_notran() {
        // 비즈니스 로직
        throw new RuntimeException("Something went wrong");
    }
}
```

1.3 Controller 레이어 (예외처리는 생략)

```java
@RestController
public class MyController {

    private final MyService myService;

    public MyController(MyService myService) {
        this.myService = myService;
    }
		
    @GetMapping("/do-something")
    public ResponseEntity<String> doSomething() {
        return ResponseEntity.ok(myService.doSomething());
    }
}    
```

---

## 궁금증

제가 아는 `@Transactional`은 AOP 기반으로 동작합니다. 스프링 부트를 쓰기 전 트랜잭션 설정은 다음과 같았습니다.

```xml
...
<!-- 트랜잭션 매니저 설정 -->
<bean id="transactionManager" class="org.springframework.orm.jpa.JpaTransactionManager">
    <property name="entityManagerFactory" ref="entityManagerFactory"/>
</bean>

<!-- 트랜잭션 관리 advice 설정 -->
<tx:advice id="txAdvice" transaction-manager="transactionManager">
    <tx:attributes>
        <!-- 모든 메서드에 대해 트랜잭션 적용 -->
        <tx:method name="*"/>
    </tx:attributes>
</tx:advice>

<!-- AOP 설정 -->
<aop:config>
    <aop:pointcut id="serviceOperation" expression="execution(* com.example.myapp.service.*.*(..))"/>
    <aop:advisor advice-ref="txAdvice" pointcut-ref="serviceOperation"/>
</aop:config>
...
```

트랜잭션 매니저는 결국 AOP로 실행됩니다.

Q : MyController에서 호출한 `myService.doSomething();`은 프록시 객체로 호출되었을까요?

A : 확인 필요합니다. 아직 정리하지 못했습니다.
