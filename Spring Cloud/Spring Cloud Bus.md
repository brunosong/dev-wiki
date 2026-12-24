---
tags:
  - Spring-Cloud-Bus
---

# Spring Cloud Bus

컨피그 파일이 바뀌었을 때 마이크로서비스들이 갱신된 값을 가져오는 방법은 크게 3가지입니다.

- 서버 재기동. 실효성이 거의 없습니다
- 액추에이터 refresh. 일일이 다 해줘야 해서 불편합니다. 마이크로서비스가 수십, 수백 개면 번거롭습니다
- Spring Cloud Bus 사용
    - 분산 시스템의 노드를 경량 메시지 브로커와 연결합니다
    - 상태와 구성 변경 사항을 연결된 노드에 전파합니다 (Broadcast)

---

## AMQP

Advanced Message Queuing Protocol. 메시지 지향 미들웨어를 위한 개방형 표준 응용 계층 프로토콜입니다.

- 메시지 지향, 큐잉, 라우팅, 신뢰성, 보안
- Erlang 으로 만들어진 RabbitMQ 가 이 프로토콜을 씁니다 (가벼운 프로세스가 특징)

---

## kafka 프로젝트

- Apache Software Foundation 이 스칼라 언어로 개발한 오픈 소스 메시지 브로커 프로젝트
- 분산형 스트리밍 플랫폼
- 대용량의 데이터를 처리 가능한 메시징 시스템

---

## RabbitMQ 와 카프카 비교

RabbitMQ

- 메시지 브로커
- 초당 20K+ 메시지를 소비자에 전달
- 메시지 전달 보장, 시스템 간 메시지 전달
- 브로커, 소비자 중심

카프카

- 초당 100K+ 이벤트 처리
- Pub/Sub, Topic에 메시지 전달
- Ack 를 기다리지 않고 전달 가능
- 생산자 중심

---

## 갱신 흐름

HTTP POST /busrefresh → config-server → bus
