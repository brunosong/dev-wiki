---
tags:
  - SiteMash
---

# SiteMash : Cannot construct Factory Error

com.opensymphony.module.sitemesh.factory.DefaultFactory: java.lang.IllegalArgumentException: The resource path [/WEB-INF/sitemesh.xml]

기본 스프링 부트 프로젝트에서 잘 동작하던 SiteMesh가, 프로젝트를 컨테이너 모듈로 만들면서 갑자기 안 되는 이슈를 정리했습니다.

프로젝트 구조를 MSA로 바꾸면서 모듈화를 진행했습니다.

```java
Application
 └─src
    └─main
       ├─java
       ├─resources
		   └─webapp
		     └─WEB-INF
					 └─sitemesh.xml
```

```java
Application
└─application-container
   └─src
      └─main
         ├─java
         ├─resources
			   └─webapp
				   └─WEB-INF
						 └─sitemesh.xml
```

---

## 1. 설정

```java
@Bean
public FilterRegistrationBean<SiteMeshFilter> siteMeshFilter(){
		FilterRegistrationBean<SiteMeshFilter> registrationBean = new FilterRegistrationBean<>();
		registrationBean.setFilter(new SiteMeshFilter());
		registrationBean.addUrlPatterns("/*");
		registrationBean.setOrder(1);
		registrationBean.setName("siteMash-filter");
		registrationBean.setInitParameters(config);
		return registrationBean;
}
```

필터에 sitemesh를 걸어서 씁니다.

---

## 2. 원인

`com.opensymphony.module.sitemesh.factory.DefaultFactory`를 보겠습니다.

```java
public class DefaultFactory extends BaseFactory {
	...
	public DefaultFactory(Config config) {
	        super(config);
	        this.configFileName = config.getServletContext().getInitParameter("sitemesh.configfile");
	        if (this.configFileName == null) {
	            this.configFileName = "/WEB-INF/sitemesh.xml";
	        }
	
	        String initParamConfigFile = config.getConfigFile();
	        if (initParamConfigFile != null) {
	            this.configFileName = initParamConfigFile;
	        }
	
	        String configFilePath = config.getServletContext().getRealPath(this.configFileName);
	        if (configFilePath != null) {
	            this.configFile = new File(configFilePath);
	        }
	
	        this.loadConfig();
	}
	...
}
```

SiteMesh는 Config 파일을 여러 곳에서 찾습니다. 아무것도 없으면 `"/WEB-INF/sitemesh.xml"` 경로에서 찾습니다.

여기서 문제가 생깁니다. `config.getServletContext().getRealPath(this.configFileName);` 부분입니다.

![[SiteMash Cannot construct Factory Error 01.png]]

스프링 부트의 임베디드 톰캣을 쓰고 있어서 톰캣의 임시 경로를 바라보기 때문에 생긴 문제입니다.

컨테이너 모듈로 만들기 전에 `config.getServletContext().getRealPath("/")`를 확인해 보면 프로젝트 경로를 정확히 바라보고 있습니다. `C:\DEV\WORKSPACE\APPLICATION\src\main\webapp\`

> [!tip]
> 체크 1.
>
> 인텔리제이의 Project Structure, Facets, Web, Web Resource Directories 설정도 두 경우에 동일하게 맞춰 두었습니다.
>
> ```java
> C:\DEV\WORKSPACE\APPLICATION\src\main\webapp\                             /
> C:\DEV\WORKSPACE\APPLICATION\application-container\src\main\webapp\       /
> ```
>
> 이 설정은 Web 프로젝트일 때 Root 디렉터리를 지정하는 부분입니다. 그래서 `config.getServletContext().getRealPath("/")`를 하면 지정한 위치가 나와야 합니다. 하지만 모듈로 옮긴 프로젝트는 임베디드 톰캣의 Temp 경로를 바라보고 있습니다.

두 경우의 차이는 모듈에서 실행할 때 -cp 옵션을 쓴다는 것입니다. 이 옵션 차이 때문에 모듈로 실행될 때 ServletContext가 `/tmp` 디렉터리가 됩니다.

---

## 3. 해결

인텔리제이에서 실행할 때 경로가 문제이므로, 이 모듈의 경로를 설정해 주면 됩니다.

Run/Debug Configuration에서 모듈 경로를 `$MODULE_WORKING_DIR$`로 지정하면 해결됩니다.

![[SiteMash Cannot construct Factory Error 02.png]]

다만 운영에 배포할 때는 배포 방식에 따라 설정을 다시 맞춰 줘야 한다는 점을 주의해야 합니다.
