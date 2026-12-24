# PushGateway last push Faild

2.0에 적용 후 로컬에서 성공적으로 Push가 되었습니다.

하지만 개발서버에 적용하려고 하니 문제가 발생했습니다.

Pushgateway 화면의 Metrics 탭에 잡이 이렇게 나옵니다.

```
job="study-gateway-dev"  instance="dev-instance"  Last push failed!
job="actuatorSampleJob"  instance="instance1"     Last push failed!
job="shop-api"           instance="pod-shop-api-7d9f8c6b5-abcde"
job="shop-api"           instance="pod-shop-api-7d9f8c6b5-fghij"
```

개발서버에서는 문제가 발생했습니다.

![[PushGateway last push Faild 02.png]]

로컬에서는 아무 문제가 없습니다.

보내는 서버 오류 내용

```java
java.io.IOException: Response code from http://21.101.10.15:9092/metrics/job/actuatorSampleJob was 400, response body: pushed metrics are invalid or inconsistent with existing metrics: 13 error(s) occurred:
* collected metric "tomcat_global_sent_bytes_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"name"  value:"http-nio-7501"}  untyped:{value:0}} is not a COUNTER
* collected metric "tomcat_global_received_bytes_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"name"  value:"http-nio-7501"}  untyped:{value:0}} is not a COUNTER
* collected metric "jvm_gc_memory_allocated_bytes_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  untyped:{value:3.29777152e+08}} is not a COUNTER
* collected metric "tomcat_cache_access_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  untyped:{value:0}} is not a COUNTER
* collected metric "tomcat_servlet_error_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"name"  value:"default"}  untyped:{value:0}} is not a COUNTER
* collected metric "tomcat_cache_hit_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  untyped:{value:0}} is not a COUNTER
* collected metric "logback_events_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"level"  value:"error"}  untyped:{value:0}} is not a COUNTER
* collected metric "logback_events_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"level"  value:"warn"}  untyped:{value:2}} is not a COUNTER
* collected metric "logback_events_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"level"  value:"info"}  untyped:{value:20}} is not a COUNTER
* collected metric "logback_events_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"level"  value:"debug"}  untyped:{value:0}} is not a COUNTER
* collected metric "logback_events_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"level"  value:"trace"}  untyped:{value:0}} is not a COUNTER
* collected metric "jvm_gc_memory_promoted_bytes_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  untyped:{value:8192}} is not a COUNTER
* collected metric "tomcat_global_error_total" { label:{name:"instance"  value:""}  label:{name:"job"  value:"actuatorSampleJob"}  label:{name:"name"  value:"http-nio-7501"}  untyped:{value:0}} is not a COUNTER
```

푸시게이트웨이 오류 내용

```java

ts=2024-03-13T05:38:44.698Z caller=push.go:141 level=error msg="pushed metrics are invalid or inconsistent with existing metrics" method=POST source=10.145.163.96:62782 err="13 error(s) occurred:\n* 
collected metric \"logback_events_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"level\"  value:\"error\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"logback_events_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"level\"  value:\"warn\"}  untyped:{value:2}} is not a COUNTER\n* 
collected metric \"logback_events_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"level\"  value:\"info\"}  untyped:{value:20}} is not a COUNTER\n* 
collected metric \"logback_events_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"level\"  value:\"debug\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"logback_events_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"level\"  value:\"trace\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"tomcat_servlet_error_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"name\"  value:\"default\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"tomcat_cache_hit_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"tomcat_global_error_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"name\"  value:\"http-nio-7501\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"tomcat_global_received_bytes_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"name\"  value:\"http-nio-7501\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"tomcat_global_sent_bytes_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  label:{name:\"name\"  value:\"http-nio-7501\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"tomcat_cache_access_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  untyped:{value:0}} is not a COUNTER\n* 
collected metric \"jvm_gc_memory_promoted_bytes_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  untyped:{value:8192}} is not a COUNTER\n* 
collected metric \"jvm_gc_memory_allocated_bytes_total\" { label:{name:\"instance\"  value:\"instance1\"}  label:{name:\"job\"  value:\"actuatorSampleJob\"}  untyped:{value:1.71442176e+08}} is not a COUNTER"

```

---

## 이유

한참 찾아서 알아낸 것인데, 메트릭 종류가 다르면 나중에 들어온 값이 저런 식으로 표시됩니다. 처음 들어온 메트릭이 기준이 되는 것입니다.

그럼 로컬에서 2.7 메트릭을 보내 보겠습니다.

![[PushGateway last push Faild 03.png]]

똑같은 오류가 발생했습니다.

해결 방법은 2.0 메트릭을 수집하는 푸시게이트웨이를 도커 인스턴스로 하나 더 띄워서 적용하는 것입니다.

[푸시게이트웨이 설명서](https://github.com/prometheus/pushgateway/blob/master/README.md)

![[PushGateway last push Faild 04.png]]

이 부분을 읽어 보면 같은 유형이어야 한다는 뜻인데, 2.7과 2.0 메트릭은 상당 부분 다릅니다.
