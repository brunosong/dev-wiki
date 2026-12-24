---
tags:
  - Hbase
  - 설치
---

# Hbase 실행

Hbase를 실행하는 게 은근히 어려워서, 공식 다큐먼트를 보면서 어떻게 구성하고 실행하는지 정리했습니다. Standalone 모드와 Cluster 모드를 다룹니다.

---

## 1. Standalone

Hbase를 한 서버에서 간단히 테스트할 때 쓰는 모드입니다. HMaster, HRegion, Zookeeper 세 개가 명령 하나로 함께 실행됩니다.

`jps`로 보면 HMaster만 프로세스로 등록되어 있습니다. 하지만 포트로 검색해 보면 2181 포트(주키퍼)와 16020 포트(HRegion)가 LISTEN 상태입니다. HMaster 프로세스 하나에서 전부 실행된다는 뜻입니다.

### 1.1 hbase-env.sh 설정

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/
```

Java의 Path를 설정해 줍니다.

### 1.2 hbase-site.xml 설정

```xml
<property>
  <name>hbase.cluster.distributed</name>
  <value>false</value>
</property>
<property>
  <name>hbase.tmp.dir</name>
  <value>./tmp</value>
</property>
<property>
  <name>hbase.unsafe.stream.capability.enforce</name>
  <value>false</value>
</property>
```

기본 설정 그대로 씁니다.

### 1.3 Hbase shell

```bash
# Hbase cli 접속
/bin/hbase shell

# Table 생성
hbase:004:0> create 'test_table', 'cf'
Created table test_table
Took 0.7963 seconds
=> Hbase::Table - test_table
hbase:005:0>

# Table 정보 확인
hbase:005:0> describe 'test_table'
Table test_table is ENABLED
test_table
COLUMN FAMILIES DESCRIPTION
{NAME => 'cf', BLOOMFILTER => 'ROW', IN_MEMORY => 'false', VERSIONS => '1', KEEP_DELETED_CELLS => 'FALSE', DATA_BLOCK_EN
CODING => 'NONE', COMPRESSION => 'NONE', TTL => 'FOREVER', MIN_VERSIONS => '0', BLOCKCACHE => 'true', BLOCKSIZE => '6553
6', REPLICATION_SCOPE => '0'}

1 row(s)
*Quota is disabled
Took 0.0618 seconds*
```

Hbase shell로 접속해 테이블이 정상적으로 생성되는지 확인하면 됩니다. 여기까지가 Standalone 모드 실행입니다.

---

## 2. Cluster

클러스터 모드로 Hbase를 기동하는 방법입니다. 저장소는 Hadoop을 씁니다. Standalone 모드는 HMaster 프로세스 하나만 실행되었지만, Cluster 모드에서는 HMaster, HRegion, Zookeeper가 각각의 프로세스로 실행됩니다.

### 2.1 Cluster 설정

```xml
<property>
  <name>hbase.cluster.distributed</name>
  <value>true</value>
</property>
```

클러스터를 쓰겠다는 설정부터 바꿉니다. 위와 같이 바꾸고 `start-hbase.sh`를 실행하면 HMaster와 HRegionServer 두 프로세스가 뜹니다. 하지만 HMaster는 곧 에러를 내고 멈춰 버립니다.

로그를 보면 이렇습니다.

```java
zookeeper.ClientCnxn: Session 0x0 for server localhost/127.0.0.1:2181, Closing socket connection. Attempting reconnect except it is a SessionExpiredException.
java.net.ConnectException: Connection refused
        at java.base/sun.nio.ch.SocketChannelImpl.checkConnect(Native Method)
        at java.base/sun.nio.ch.SocketChannelImpl.finishConnect(SocketChannelImpl.java:777)
        at org.apache.zookeeper.ClientCnxnSocketNIO.doTransport(ClientCnxnSocketNIO.java:344)
        at org.apache.zookeeper.ClientCnxn$SendThread.run(ClientCnxn.java:1289)
```

주키퍼를 찾을 수 없는 것으로 보입니다.

### 2.2 start-hbase.sh 살펴보기

Hbase를 전체적으로 실행시켜 주는 스크립트에서 중요한 부분만 보겠습니다.

```bash
# HBASE-6504 - only take the first line of the output in case verbose gc is on
distMode=`$bin/hbase --config "$HBASE_CONF_DIR" org.apache.hadoop.hbase.util.HBaseConfTool hbase.cluster.distributed | head -n 1`

if [ "$distMode" == 'false' ]
then 
	"$bin"/hbase-daemon.sh --config "${HBASE_CONF_DIR}" $commandToRun master
else
  "$bin"/hbase-daemons.sh --config "${HBASE_CONF_DIR}" $commandToRun zookeeper
  "$bin"/hbase-daemon.sh --config "${HBASE_CONF_DIR}" $commandToRun master
  "$bin"/hbase-daemons.sh --config "${HBASE_CONF_DIR}" --hosts "${HBASE_REGIONSERVERS}" $commandToRun regionserver
  "$bin"/hbase-daemons.sh --config "${HBASE_CONF_DIR}" --hosts "${HBASE_BACKUP_MASTERS}" $commandToRun master-backup
fi
```

클러스터 모드(`hbase.cluster.distributed=true`)의 기동 순서는 주키퍼, 마스터, 리전서버, 마스터백업 순입니다. 주키퍼를 실행시켜 주는 `zookeepers.sh`에서 왜 실행되지 않았는지 확인해 보겠습니다.

### 2.3 zookeepers.sh 살펴보기

```bash
...

. "$bin"/hbase-config.sh

if [ "$HBASE_MANAGES_ZK" = "" ]; then
  HBASE_MANAGES_ZK=true
fi

if [ "$HBASE_MANAGES_ZK" = "true" ]; then
  hosts=`"$bin"/hbase org.apache.hadoop.hbase.zookeeper.ZKServerTool | grep '^ZK host:' | sed 's,^ZK host:,,'`
  cmd=$"${@// /\\ }"
  for zookeeper in $hosts; do
   ssh $HBASE_SSH_OPTS $zookeeper $cmd 2>&1 | sed "s/^/$zookeeper: /" &
   if [ "$HBASE_SLAVE_SLEEP" != "" ]; then
     sleep $HBASE_SLAVE_SLEEP
   fi
  done
fi
```

`hbase-config.sh`에는 `HBASE_MANAGES_ZK`가 없기 때문에 `"$HBASE_MANAGES_ZK" = "true"`가 됩니다. 스크립트를 보면 주키퍼를 기동할 때 ssh로 기동하는 것을 확인할 수 있습니다. 한 서버에서 기동하더라도 각 프로세스를 실행시키려면 ssh로 접속해서 실행합니다. 제 서버는 ssh 포트가 22번이 아니라 2222로 설정되어 있어서 접속할 수 없었던 것입니다.

### 2.4 hbase-env.sh에 ssh port 추가

```bash
# Extra ssh options.  Empty by default.
export HBASE_SSH_OPTS="-o ConnectTimeout=1 -o SendEnv=HBASE_CONF_DIR -p 2222"
```

### 2.5 start-hbase.sh 실행

![[Hbase 실행.png]]

HMaster, HRegionServer, Zookeeper 세 개가 정상적으로 실행되었습니다. 하지만 테이블을 생성해 보면 생성되지 않습니다.

```bash
hbase:002:0> create 'test_table', 'cf'

ERROR: org.apache.hadoop.hbase.PleaseHoldException: Master is initializing
        at org.apache.hadoop.hbase.master.HMaster.checkInitialized(HMaster.java:2846)
        at org.apache.hadoop.hbase.master.HMaster.createTable(HMaster.java:2101)
        at org.apache.hadoop.hbase.master.MasterRpcServices.createTable(MasterRpcServices.java:699)
        at org.apache.hadoop.hbase.shaded.protobuf.generated.MasterProtos$MasterService$2.callBlockingMethod(MasterProtos.java)
        at org.apache.hadoop.hbase.ipc.RpcServer.call(RpcServer.java:387)
        at org.apache.hadoop.hbase.ipc.CallRunner.run(CallRunner.java:132)
        at org.apache.hadoop.hbase.ipc.RpcExecutor$Handler.run(RpcExecutor.java:369)
        at org.apache.hadoop.hbase.ipc.RpcExecutor$Handler.run(RpcExecutor.java:349)

For usage try 'help "create"'

Took 8.2949 seconds
```

master.log는 이렇습니다.

```bash
util.CommonFSUtils: Unable to set storagePolicy=HOT for path=file:/home/brunosong/hbase/tmp/hbase/MasterData/data/master/store/1595e783b53d99cd5eef43b6debb2682/proc. DEBUG log level might have more details.
java.lang.UnsupportedOperationException: RawLocalFileSystem doesn't support setStoragePolicy
        at org.apache.hadoop.fs.FileSystem.setStoragePolicy(FileSystem.java:3041)
        at org.apache.hadoop.fs.FilterFileSystem.setStoragePolicy(FilterFileSystem.java:643)
        at org.apache.hadoop.hbase.util.CommonFSUtils.invokeSetStoragePolicy(CommonFSUtils.java:521)
        at org.apache.hadoop.hbase.util.CommonFSUtils.setStoragePolicy(CommonFSUtils.java:504)
        at org.apache.hadoop.hbase.util.CommonFSUtils.setStoragePolicy(CommonFSUtils.java:477)
        at org.apache.hadoop.hbase.regionserver.HRegionFileSystem.setStoragePolicy(HRegionFileSystem.java:220)
        at org.apache.hadoop.hbase.regionserver.HStore.<init>(HStore.java:252)
        at org.apache.hadoop.hbase.regionserver.HRegion.instantiateHStore(HRegion.java:6371)
        at org.apache.hadoop.hbase.regionserver.HRegion$1.call(HRegion.java:1117)
        at org.apache.hadoop.hbase.regionserver.HRegion$1.call(HRegion.java:1114)
        at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
        at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:515)
        at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
        at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128)
        at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:628)
        at java.base/java.lang.Thread.run(Thread.java:829)
```

HBase 클러스터 모드는 HDFS 위에서 쓰는 것을 권장합니다. 로컬 파일시스템에서 쓰는 것은 권장하지 않습니다. `hbase-site.xml`에서 저장소를 HDFS로 바꿔 주면 해결됩니다.

### 2.6 hbase-site.xml 수정

```xml
...
<property>
    <name>hbase.rootdir</name>
    <value>hdfs://namenode:포트/hbase</value>
</property>
...
```
