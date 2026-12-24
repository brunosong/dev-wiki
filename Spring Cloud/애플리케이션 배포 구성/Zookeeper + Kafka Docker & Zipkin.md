# Zookeeper + Kafka Docker & Zipkin

- Zookeeper + kafka Standalone
    - docker-compose 로 실행
    - git clone [https://github.com/wurstmeister/kafka-docker](https://github.com/wurstmeister/kafka-docker)
    - docker-compose-single-broker.yml 수정

---

## 1. 도커 컴포즈 파일 생성

```yaml
version: '2'
services:
  zookeeper:
    image: wurstmeister/zookeeper
    ports:
      - "2181:2181"
    networks:
      my-network:
        ipv4_address: 172.18.0.100
  kafka:
    # build: .
    image: wurstmeister/kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_ADVERTISED_HOST_NAME: 172.18.0.101
      KAFKA_CREATE_TOPICS: "test:1:1"
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    depends_on:
      - zookeeper
    networks:
      my-network:
        ipv4_address: 172.18.0.101

networks:
  my-network:
    name: ecommerce-network #172.18.0.1 ~
```

도커 컴포즈 기동

```bash
docker-compose -f .\kafka-docker-compose.yml up -d
```

---

---

## 2. Zipkin

```bash
docker run -d -p 9411:9411 --network ecommerce-network --name zipkin openzipkin/zipkin
```
