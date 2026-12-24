---
Type: "Example"
---

# Load Balance

이전에 `uri: lb://FIRST-SERVICE` 와 `uri: lb://SECOND-SERVICE` 로 Eureka 로 포워딩 시켜주도록 설정을 하였습니다.

실제 로드밸런싱이 되면서 포워딩이 되는지 확인해봅니다.

먼저 first-service 를 포트번호를 9091 로 등록하고 서비스를 하나 더 띄웁니다.

![[Load Balance 01.png]]

second-service 도 포트번호를 9092 로 등록하고 서비스를 하나 더 띄웁니다.

![[Load Balance 02.png]]

Eureka에 등록이 되어있는지 확인합니다.

![[Load Balance 03.png]]

등록이 잘 되어있습니다.

화면에 포트번호가 보이도록 컨트롤러를 등록해 줍니다.

![[Load Balance 04.png]]

Second-service 부터 호출해봅니다.

![[Load Balance 05.png]]

![[Load Balance 06.png]]

First-service를 호출 해봅니다.

![[Load Balance 07.png]]

![[Load Balance 08.png]]

둘 다 로드밸런싱이 잘 됩니다.

다만 지금은 포트를 일일이 지정했습니다. 실제 운영 서버에서는 포트를 자동으로 할당받게 해야 합니다. 그래서 포트를 랜덤으로 잡은 뒤에도 로드밸런싱이 되는지 확인해 보겠습니다.

![[Load Balance 09.png]]

포트번호를 지워줬습니다. first 도 똑같이 해줘야 합니다.

```yaml
server:
  port: 0
```

포트 번호도 0으로 변경 해줍니다.

```yaml
instance:
  instance-id: ${spring.application.name}:${spring.application.instance_id:${random.value}}
```

포트 번호 표시도 지워줬습니다.

![[Load Balance 10.png]]

![[Load Balance 11.png]]

유레카에 잘 등록이 되었습니다.

로드밸런싱이 되는지 확인해봅니다.

![[Load Balance 12.png]]

![[Load Balance 13.png]]

잘 동작합니다.

---

## 정리

여기서 확인한 것은 Api Gateway 가 로드밸런싱을 할 수 있다는 점입니다. 그러면 왜 로드밸런서가 따로 필요한지 의문이 생깁니다. 그 부분은 따로 정리해 보겠습니다.
