# maven-shade-plugin

jar로 빌드할 때 의존 라이브러리가 함께 담기지 않는 문제와, 이걸 maven-shade-plugin으로 해결하는 방법을 정리했습니다.

---

## mvn package

자바 웹 프로젝트를 war로 빌드하면 `WEB-INF/lib` 폴더에 관련 라이브러리들이 담깁니다.

하지만 jar 파일로 빌드하면 프로젝트 클래스만 빌드될 뿐 jar 파일 안에 또 다른 jar 파일이 들어가지는 않습니다. jar 파일 안에는 기본적으로 jar 파일이 담기지 않기 때문입니다.

```xml
<dependency>
    <groupId>org.apache.storm</groupId>
    <artifactId>storm-core</artifactId>
    <version>2.3.0</version>
    <scope>provided</scope>
</dependency>

<dependency>
    <groupId>org.apache.storm</groupId>
    <artifactId>storm-kafka-client</artifactId>
    <version>2.3.0</version>
</dependency>

<dependency>
    <groupId>org.apache.kafka</groupId>
    <artifactId>kafka-clients</artifactId>
    <version>2.6.0</version>
</dependency>
```

위 pom.xml 상태 그대로 빌드하면 이렇습니다.

![[maven-shade-plugin 01.png]]

jar 파일 안에 다른 jar 파일이 들어가 있지 않습니다.

그래서 `storm-kafka-client-2.3.0.jar`, `kafka-clients-2.6.0.jar` 같은 라이브러리들이, 실행을 담당하는 애플리케이션의 `storm/lib` 폴더에 들어 있어야 정상적으로 실행됩니다. 내가 개발한 모든 라이브러리를 실행 애플리케이션의 /lib 폴더에 직접 넣어야 한다면 무척 번거로운 일이 됩니다.

---

## maven-shade-plugin으로 해결

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.2.4</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

다시 `mvn clean package`를 해보면 이렇습니다.

![[maven-shade-plugin 02.png]]

관련된 모든 라이브러리가 jar로 담기는 게 아니라 클래스 파일 자체로 담깁니다.

---

## scope provided

그렇다고 너무 많은 라이브러리를 전부 담기에도 무리가 있고, 실행할 애플리케이션이 이미 가지고 있는 라이브러리도 있습니다.

그럴 때 쓰는 것이 `<scope>provided</scope>`입니다. War로 빌드할 때 이 옵션 때문에 `WEB-INF/lib`에 포함되지 않는 것처럼, jar 파일에도 클래스 파일로 포함되지 않게 할 수 있습니다.
