---
tags:
  - 분산-데이터베이스
  - 설치
  - 전처리
---

# Hbase 설치

Hbase 설치와 설정을 정리했습니다.

![[Hbase 설치 01.png]]

![[Hbase 설치 02.png]]

하둡 버전을 먼저 확인해야 합니다. 설치하다 보면 알게 되는데 생각보다 중요합니다.

공식 가이드는 [Apache HBase ™ Reference Guide](https://hbase.apache.org/book.html#standalone_dist)입니다.

---

## 설치

```
# 버전은 선택하여 받으면 된다.
wget https://archive.apache.org/dist/hbase/2.3.7/hbase-2.3.7-bin.tar.gz

# 압축해제
tar -xvf hbase-2.3.7-bin.tar.gz

# 폴더명 변경
mv hbase-2.3.7-bin hbase

# 실행
/bin/start-hbase.sh
```

---

## Hbase 설정

```xml
  **//conf/hbase-site.xml**
  
  <property>
    <name>hbase.cluster.distributed</name>
    <value>true</value>
  </property>
  <property>
    <name>hbase.tmp.dir</name>
    <value>./tmp</value>
  </property>
  <property>
    <name>hbase.unsafe.stream.capability.enforce</name>
    <value>false</value>
  </property>
  <property>
    <name>hbase.zookeeper.quorum</name>
    <value>localhost</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.clientPort</name>
    <value>2181</value>
  </property>
```

이 부분에서 조금 헤맬 수 있습니다.

---

## Zookeeper 설정

Hbase 주키퍼 대신 카프카 컨플루언트에 있는 주키퍼를 기동해 쓰던 중, 자바 클라이언트로 접속이 되지 않는 문제가 생겨 설정을 살펴봤습니다.

카프카도 그렇지만 Hbase도 설치 패키지 안에 주키퍼가 들어 있습니다. `start-hbase.sh`로 Hbase를 기동하면 설정에 따라 내장 주키퍼를 띄우거나 외부 주키퍼를 쓰게 할 수 있습니다.

`start-hbase.sh` 기동 스크립트를 잠깐 보면, `hbase.cluster.distributed` 설정이 false면 `hbase-daemon.sh`를 실행하고 true면 `hbase-daemons.sh`를 써서 주키퍼 실행 스크립트인 `zookeepers.sh`가 실행됩니다.

내장 주키퍼 사용 여부는 이렇게 설정합니다.

```java
//conf/**hbase-env.sh**
export HBASE_MANAGES_ZK=false
```

외부 주키퍼를 쓰려면 `hbase.cluster.distributed`를 true로 하고 `conf/hbase-env.sh`를 위와 같이 바꿉니다. 그러면 `zookeepers.sh`에서 `if [ "$HBASE_MANAGES_ZK" == "true" ]` 분기를 타게 되어 실행됩니다.

`hbase.cluster.distributed`가 false여도 zookeeper는 실행됩니다. 다만 Hbase 실행 시 클러스터를 쓰지 않기 때문에 `/bin/hbase zkcli`로 기동시키는 것으로 보입니다. 더 확인되면 다시 적겠습니다.

---

## HDFS를 기본 저장소로 쓰는 이유

hbase는 hdfs를 기본 데이터 저장소로 쓰는 것이 좋습니다. 이유는 다음과 같습니다.

- 분산 스토리지

    hbase는 분산 데이터베이스입니다. HDFS는 대용량 데이터를 분산된 클러스터에 저장하고 관리하는 데 최적화된 파일시스템이므로, hbase가 HDFS를 쓰면 가용성과 확장성을 확보할 수 있습니다.

- 내결함성

    HDFS는 데이터 복제로 내결함성을 제공합니다. 데이터 블록이 여러 노드에 분산 저장되기 때문에 노드 하나가 실패해도 데이터 손실을 막을 수 있습니다. hbase 데이터의 안정성이 높아집니다.

- 높은 처리량

    HDFS는 대규모 데이터 처리에 적합한 높은 처리량을 제공합니다. hbase가 HDFS 위에서 동작하면 빠른 읽기와 쓰기 성능을 얻을 수 있습니다.

- 데이터 통합

    hbase는 하둡 생태계의 일부이므로 다른 하둡 구성요소와 쉽게 연동됩니다.

- 대규모 파일 처리

    HDFS는 대규모 파일을 효율적으로 처리하도록 설계되어 있습니다. hbase는 많은 데이터를 다루기 때문에 HDFS의 장점을 최대한 활용할 수 있습니다.

설정은 `conf/hbase-site.xml`에서 합니다.

```xml
<property>
  <name>hbase.rootdir</name>
  <value>hdfs://localhost:9000/hbase</value>
</property>
```

확인은 HDFS에서 `hdfs dfs -ls /hbase` 명령으로 합니다. 정상적으로 조회되면 hbase가 HDFS 저장소를 쓰고 있는 것입니다.

UI는 `localhost:16010`으로 접속합니다.
