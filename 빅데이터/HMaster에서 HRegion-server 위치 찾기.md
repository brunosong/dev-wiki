# HMaster에서 HRegion-server 위치 찾기

HMaster와 HRegion이 서로 어떻게 연결되는지 정리했습니다.

자바 클라이언트 프로그램에서 WSL 우분투에 설치한 HBase에 연결되지 않는 문제를 풀다가, HBase와 Zookeeper가 어떻게 동작하는지 알아본 내용입니다.

---

## HBase와 Zookeeper

주키퍼 등록 프로세스

1. hbase-site.xml에 주키퍼 주소를 등록합니다.

    ```xml
    <property>
      <name>hbase.zookeeper.quorum</name>
      <value>zk1.example.com,zk2.example.com,zk3.example.com</value>
    </property>
    ```

2. HMaster는 시작할 때 주키퍼에 연결해 자신을 등록합니다.
    - HMaster는 주키퍼의 특정 ZNode(`/hbase/master`)에 자신의 IP 주소와 포트 정보를 기록합니다.
3. HRegionServer도 시작할 때 주키퍼에 연결해 자신을 등록합니다.
    - HRegionServer는 `/hbase/rs` 하위에 자신의 IP 주소와 포트 정보를 기록합니다.

HBase Master와 Zookeeper 상호작용

- HMaster는 `.META.` 테이블을 쓰는데, 이 정보가 주키퍼에 저장됩니다. (`/hbase/meta-region-server`)
- HMaster는 모든 리전을 모니터링하다가 리전이 이동하거나 새 리전이 생기면 `.META.`을 업데이트합니다.
    - 리전서버가 주키퍼에 등록하면 `/hbase/rs`에 자신의 존재를 기록합니다. 호스트명, 포트 번호 등의 정보가 들어갑니다.
    - HMaster는 주키퍼의 `/hbase/rs` 노드 상태를 실시간으로 감시하며 RegionServer의 추가나 삭제 같은 변화를 즉시 감지합니다.
    - 이때 `.META.` 테이블에 리전 정보를 저장하고, 리전 서버의 위치 정보도 함께 담습니다.
- HMaster는 `.META.` 테이블에서 얻은 정보를 바탕으로 리전 서버에 접근해 데이터를 읽거나 씁니다.
- HMaster는 HRegionServer의 상태를 모니터링하고 장애를 복구하는 역할도 합니다.
    - HMaster는 주키퍼의 `/hbase/rs` 노드를 실시간으로 감시해 HRegionServer의 상태 변화를 감지합니다.
    - 주키퍼는 HRegionServer 노드의 생성, 삭제, 변경 이벤트를 HMaster에 알려 줍니다.

---

## 요약

1. RegionServer 상태 모니터링
    - HMaster는 Zookeeper의 `/hbase/rs` 노드로 모든 RegionServer의 상태를 모니터링합니다.
    - RegionServer의 추가, 제거 같은 이벤트를 실시간으로 감지합니다.
2. 리전 정보 관리
    - HMaster는 `.META.` 테이블로 각 리전이 할당된 RegionServer의 위치를 확인합니다.
3. RegionServer 접근
    - HMaster는 `.META.` 테이블과 Zookeeper의 `/hbase/rs` 노드에서 얻은 정보를 바탕으로 특정 RegionServer에 접근해 필요한 작업을 수행합니다.

---

## 클라이언트에서 Hbase 찾기

1. Client가 주키퍼에게 HBase의 위치를 묻습니다.
2. 주키퍼가 HRegionServer의 hostname과 주소를 Client에게 전달합니다.
