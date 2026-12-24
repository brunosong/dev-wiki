# Apache + Tomcat Blue-Green 적용기

아파치와 톰캣으로 Blue-Green을 적용하려고 여러 방법을 시도했습니다. 안 되는 방법과 그 이유, 그리고 최종적으로 무엇을 골랐는지 정리했습니다.

---

## 시나리오

톰캣 1번(8080)에서 서비스하던 중 배포할 일이 생겼습니다. 톰캣 2번에 신규 소스를 배포하고 Apache에서 graceful로 톰캣 2번(8081)을 바라보게 하려는 것입니다.

---

## 1. Apache config에 `<If>` 사용, 안 됨

가장 단순하게 생각해 봅니다. 아파치에 IF문으로 실시간으로 바뀌게 할 수 있지 않을까요?

```xml
<VirtualHost *:80>
    ServerName www.brunosong.com

    SetEnv ENVIRONMENT green

    <If "reqenv('ENVIRONMENT') == 'blue'">
        ProxyPass / http://localhost:8080/
        ProxyPassReverse / http://localhost:8080/
    </If>

    <If "reqenv('ENVIRONMENT') == 'green'">
        ProxyPass / http://localhost:8081/
        ProxyPassReverse / http://localhost:8081/
    </If>
</VirtualHost>
```

배포할 때 컨피그 파일의 SetEnv ENVIRONMENT를 blue로 바꿔서 재시작하면 될 것 같지만 안 됩니다.

이유는 간단합니다. ProxyPass는 `<If>` 안에 넣을 수 없습니다.

---

## 2. Apache `<IfDefine>` 사용, 안 됨

`<IfDefine>`으로 `<If>`와 비슷한 효과를 내는 방법입니다. `<If>` 안에 ProxyPass가 들어갈 수 없다고 했으니 이 방법으로 바꿔 봅니다.

```xml
<VirtualHost *:80>
    ServerName www.brunosong.com
		
		IncludeOptional sites-available/proxy-settings.conf

    <Proxy *>
        Order deny,allow
        Allow from all
    </Proxy>

    # 로그 설정 (옵션)
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

-----------------------------------
proxy-settings.conf

<IfDefine BLUE>
    ProxyPass / http://localhost:8080
    ProxyPassReverse / http://localhost:8080
</IfDefine>

<IfDefine GREEN>
    ProxyPass / http://localhost:8081
    ProxyPassReverse / http://localhost:8081
</IfDefine>
```

될 것 같은 느낌이 강하게 들지만 결과적으로는 동작하지 않습니다. `<If>`와 다른 점은, 아예 기동조차 안 되는 것과 달리 IfDefine은 기동은 된다는 것입니다.

`sudo systemctl start apache2 -D BLUE`, `sudo systemctl start apache2 -D GREEN`

이렇게 하면 BLUE와 GREEN을 골라서 기동할 수 있습니다. 하지만 restart와 graceful이 동작하지 않습니다.

IfDefine은 서버가 시작될 때 딱 한 번만 읽어 들이기 때문입니다. 그래서 stop을 하고 start를 해야 적용됩니다.

---

## 3. Apache Config 변경, 작동

톰캣 1번으로 설정한 뒤 컨피그 파일을 톰캣 2번으로 바꾸고 graceful을 해봅니다.

```xml
<VirtualHost *:80>
	ServerName www.brunosong.com
	...
  ProxyPass / http://localhost:8080/
  ProxyPassReverse / http://localhost:8080/
  ...
</VirtualHost>
```

정상적으로 기동된 것을 확인한 뒤 `http://localhost:8080/` 을 `http://localhost:8081/` 로 바꿉니다.

![[Apache + Tomcat Blue-Green 적용기 01.png]]

8080은 톰캣이 정상적으로 떠 있는 상태입니다. `apachectl graceful`을 해봅니다.

![[Apache + Tomcat Blue-Green 적용기 02.png]]

원하는 대로 8081로 넘어갔습니다. `000-default.conf` 파일은 graceful이 정상 작동하는 것을 확인했습니다.

---

## 4. Apache Config 변경 2, 작동

Config를 변경하면 graceful이 적용된다는 것을 확인했습니다. 이제 파일을 교체해 가면서 적용하는 방법을 해봅니다. 방법은 위와 똑같고, 쉘을 작성해서 동적으로 바꿉니다.

```xml
<VirtualHost *:80>
    ServerName www.brunosong.com
		
		Include /etc/apache2/sites-available/proxy-settings.conf

    <Proxy *>
        Order deny,allow
        Allow from all
    </Proxy>
	  ...
</VirtualHost>
```

Shell 스크립트

```bash
#!/bin/bash

if [ "$1" == "blue" ]; then
    sudo cp /etc/apache2/sites-available/proxy-settings-blue.conf /etc/apache2/sites-available/proxy-settings.conf
elif [ "$1" == "green" ]; then
    sudo cp /etc/apache2/sites-available/proxy-settings-green.conf /etc/apache2/sites-available/proxy-settings.conf
else
    echo "Usage: $0 {blue|green}"
    exit 1
fi

sudo apachectl -k graceful
```

`./switch_env.sh blue`와 `./switch_env.sh green`으로 실행하면 원하는 대로 적용됩니다.

---

## 본론

더 다양한 시도가 있을 수 있겠지만 여기까지만 하고 본론으로 들어가겠습니다.

실제로 아파치와 톰캣을 운영하면 아파치 한 대로 여러 대의 톰캣에 로드밸런싱을 해서 씁니다. 그때 쓰는 모듈이 `mod_jk`입니다.
