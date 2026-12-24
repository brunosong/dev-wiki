---
tags:
  - API-Gateway
---

# Spring Cloud

## 기본적인 API GATEWAY 와 DISCOVERY SERVICE 구성도

![[Spring Cloud.png]]

마이크로서비스들은 기동시 discovery service 에게 자기 자신(microservice) 이 어디에 있는지 알립니다.

클라이언트들은 게이트웨이에게 요청을 하면 게이트웨이는 discovery service 에게 해당 요청을 처리할 수 있는 마이크로 서비스가 어디있는지 알려달라고 요청합니다. 요청정보를 받고 discovery service는 등록된 정보들을 게이트웨이로 전달합니다. 게이트웨이에서는 로드밸런싱을 처리할 수 있기에 2개의 마이크로서비스에게 한번씩 요청을 전달합니다.
