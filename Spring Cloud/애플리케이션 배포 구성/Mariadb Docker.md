# Mariadb Docker

## 1. 도커 파일 작성

```dockerfile
FROM mariadb
ENV MYSQL_ROOT_PASSWORD test1357
ENV MYSQL_DATABASE mydb
EXPOSE 3306

RUN echo lower_case_table_names=1 >> /etc/mysql/conf.d/docker.cnf
RUN echo default-time-zone='+9:00' >> /etc/mysql/conf.d/docker.cnf
RUN echo collation-server = utf8mb4_unicode_ci >> /etc/mysql/conf.d/docker.cnf
RUN echo collation-server = utf8mb4_0900_ai_ci >> /etc/mysql/conf.d/docker.cnf
RUN echo character-set-server = utf8mb4 >> /etc/mysql/conf.d/docker.cnf
RUN echo skip-character-set-client-handshake >> /etc/mysql/conf.d/docker.cnf
```

---

## 2. 도커 빌드

```bash
docker build -t airtrack1234/mariadb .

docker run -d -p 3306:3306 --name mariadb --network ecommerce-network airtrack1234/mariadb
```

---

## 3. 접속과 권한 설정

도커 접속

```bash
docker exec -it mariadb /bin/bash
```

마리아 디비 접속

```bash
mariadb -u root -p
```

root 로 어디서든 들어올 수 있도록 설정합니다.

```sql
grant all privileges on *.* to 'root'@'%' identified by 'test1357';
```
