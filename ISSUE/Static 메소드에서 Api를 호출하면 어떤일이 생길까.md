# Static 메소드에서 Api를 호출하면 어떤일이 생길까?

레거시 소스를 보던 중 Static 메소드에서 Api를 호출하는 공통 Static 클래스를 발견했습니다. 느낌상 이렇게 만들면 안 될 것 같은데, 정확히 어떤 이유로 이 방식을 쓰지 않는지 정리했습니다.

```java
public class ApiRequestSampleClass {
		public static List<Map<String, Object>> requestGetUri(RequestDTO dto) throws Exception {
		HttpResponse<JsonNode> result = null;
		List<Map<String, Object>> resultList = new ArrayList<Map<String, Object>>();
		 
		try{
			if(dto == null){
					throw new Exception("");
			}
			
			result = HttpManager.requestGet(uri, dto);
			if (조건){
				resultList = JsonManager.convertJsonNodeToMapList(result );
			}
			
		} catch (Exception e) {
			e.printStackTrace();
		}
		return resultList;
	}
}

public class HttpManager {
	public static HttpResponse<JsonNode> requestGet(String resourceUri, RequestDTO dto) {
        HttpResponse<JsonNode> response = null;

        try {
						...
            GetRequest body = Unirest.get(reqUrl);
            body.headers(initHeader(serviceName, REQ_DATA));
            response = body.asJson();
            return response;
        } catch (Exception exception) {
   	        ...
        }
    }
}
```

예제 클래스입니다. 클라이언트는 `ApiRequestSampleClass.requestGetUri()`로 Api를 호출합니다.

---

## 1. Connection

가장 중요하게 봐야 하는 `Connection`부터 보겠습니다. Unirest는 기본 커넥션 설정이 200이고 라우트당 20입니다.

![[Static 메소드에서 Api를 호출하면 어떤일이 생길까 01.png]]

---

## 1.1 Unirest 동작방식

```java
package com.mashape.unirest.http;

public class Unirest {
	...
	public static GetRequest get(String url) {
			return new GetRequest(HttpMethod.GET, url);
	}
	...
}
```

`Unirest.get()`을 호출하면 새 객체를 생성합니다. 새 객체를 생성하기 때문에 static의 가장 큰 문제인 공유자원 문제는 생기지 않는 것으로 보입니다. Unirest는 기본적으로 Thread safe하게 설계되어 있습니다.

`GetRequest`는 `HttpRequest`를 상속받고, `HttpRequest`는 `BaseRequest`를 상속받습니다. 그래서 `asJson()`은 `BaseRequest`의 메소드입니다.

```java
package com.mashape.unirest.request;

public abstract class BaseRequest {
		...
		public HttpResponse<JsonNode> asJson() throws UnirestException {
			return HttpClientHelper.request(httpRequest, JsonNode.class);
		}
		...
}
```

여기서는 `HttpClientHelper`로 연결을 시도합니다.

HttpClientHelper

```java
package com.mashape.unirest.http;

public class HttpClientHelper {
		...
		public static <T> HttpResponse<T> request(HttpRequest request, Class<T> responseClass) throws UnirestException {
				HttpRequestBase requestObj = prepareRequest(request, false);
				HttpClient client = ClientFactory.getHttpClient(); // The
																	// DefaultHttpClient
																	// is thread-safe
		
				org.apache.http.HttpResponse response;
				try {
					response = client.execute(requestObj);
					HttpResponse<T> httpResponse = new HttpResponse<T>(response, responseClass);
					requestObj.releaseConnection();
					return httpResponse;
				} catch (Exception e) {
					throw new UnirestException(e);
				} finally {
					requestObj.releaseConnection();
				}
		}
			...
}
```

`ClientFactory.getHttpClient()`로 `HttpClient` 객체를 가져옵니다. 여기서 가져오는 `HttpClient`는 `org.apache.http.client`의 `HttpClient`입니다.

ClientFactory

```java
package com.mashape.unirest.http.utils;

import org.apache.http.client.HttpClient;
import org.apache.http.impl.nio.client.CloseableHttpAsyncClient;

import com.mashape.unirest.http.options.Option;
import com.mashape.unirest.http.options.Options;

public class ClientFactory {

	public static HttpClient getHttpClient() {
		return (HttpClient) Options.getOption(Option.HTTPCLIENT);
	}

	public static CloseableHttpAsyncClient getAsyncHttpClient() {
		return (CloseableHttpAsyncClient) Options.getOption(Option.ASYNCHTTPCLIENT);
	}
	
}
```

여기서 봐야 하는 것은 `Options`입니다. Unirest의 기본 설정을 담당하면서 `HttpClient` 객체를 생성해 줍니다.

Options

```java

package com.mashape.unirest.http.options;

import org.apache.http.HttpHost;
import org.apache.http.client.config.RequestConfig;
import org.apache.http.impl.client.HttpClientBuilder;
import org.apache.http.impl.conn.PoolingHttpClientConnectionManager;
import org.apache.http.impl.nio.client.CloseableHttpAsyncClient;
import org.apache.http.impl.nio.client.HttpAsyncClientBuilder;
import org.apache.http.impl.nio.conn.PoolingNHttpClientConnectionManager;
import org.apache.http.impl.nio.reactor.DefaultConnectingIOReactor;
import org.apache.http.nio.reactor.IOReactorException;

import com.mashape.unirest.http.async.utils.AsyncIdleConnectionMonitorThread;
import com.mashape.unirest.http.utils.SyncIdleConnectionMonitorThread;

public class Options {

	public static final long CONNECTION_TIMEOUT = 10000;
	private static final long SOCKET_TIMEOUT = 60000;
	public static final int MAX_TOTAL = 200;
	public static final int MAX_PER_ROUTE = 20;

	private static Map<Option, Object> options = new HashMap<Option, Object>();

	private static boolean customClientSet = false;

	public static void setOption(Option option, Object value) {
		...
		options.put(option, value);
	}

	public static Object getOption(Option option) {
		return options.get(option);
	}

	static {
		refresh();
	}

	public static void refresh() {
		// Load timeouts
		Object connectionTimeout = Options.getOption(Option.CONNECTION_TIMEOUT);
		if (connectionTimeout == null)
			connectionTimeout = CONNECTION_TIMEOUT;
		Object socketTimeout = Options.getOption(Option.SOCKET_TIMEOUT);
		if (socketTimeout == null)
			socketTimeout = SOCKET_TIMEOUT;

		// Load limits
		Object maxTotal = Options.getOption(Option.MAX_TOTAL);
		if (maxTotal == null)
			maxTotal = MAX_TOTAL;
		Object maxPerRoute = Options.getOption(Option.MAX_PER_ROUTE);
		if (maxPerRoute == null)
			maxPerRoute = MAX_PER_ROUTE;

		// Load proxy if set
		HttpHost proxy = (HttpHost) Options.getOption(Option.PROXY);

		// Create common default configuration
		RequestConfig clientConfig = RequestConfig.custom().setConnectTimeout(((Long) connectionTimeout).intValue()).setSocketTimeout(((Long) socketTimeout).intValue()).setConnectionRequestTimeout(((Long) socketTimeout).intValue()).setProxy(proxy).build();

		PoolingHttpClientConnectionManager syncConnectionManager = new PoolingHttpClientConnectionManager();
		syncConnectionManager.setMaxTotal((Integer) maxTotal);
		syncConnectionManager.setDefaultMaxPerRoute((Integer) maxPerRoute);

		// Create clients
		setOption(Option.HTTPCLIENT, HttpClientBuilder.create().setDefaultRequestConfig(clientConfig).setConnectionManager(syncConnectionManager).build());
		SyncIdleConnectionMonitorThread syncIdleConnectionMonitorThread = new SyncIdleConnectionMonitorThread(syncConnectionManager);
		setOption(Option.SYNC_MONITOR, syncIdleConnectionMonitorThread);
		syncIdleConnectionMonitorThread.start();

		DefaultConnectingIOReactor ioreactor;
		PoolingNHttpClientConnectionManager asyncConnectionManager;
		try {
			ioreactor = new DefaultConnectingIOReactor();
			asyncConnectionManager = new PoolingNHttpClientConnectionManager(ioreactor);
			asyncConnectionManager.setMaxTotal((Integer) maxTotal);
			asyncConnectionManager.setDefaultMaxPerRoute((Integer) maxPerRoute);
		} catch (IOReactorException e) {
			throw new RuntimeException(e);
		}

		CloseableHttpAsyncClient asyncClient = HttpAsyncClientBuilder.create().setDefaultRequestConfig(clientConfig).setConnectionManager(asyncConnectionManager).build();
		setOption(Option.ASYNCHTTPCLIENT, asyncClient);
		setOption(Option.ASYNC_MONITOR, new AsyncIdleConnectionMonitorThread(asyncConnectionManager));
	}

}
```

중요한 부분이라 간추리지 못했습니다. 이 옵션에 따라 동기와 비동기를 쓸 수 있습니다. 앞에서 본 것처럼 maxConnection은 200, routeConnection은 20입니다.

설정을 바꾸고 싶다면 Unirest.setConcurrency()로 바꿀 수 있습니다.

```java
public static void setConcurrency(int maxTotal, int maxPerRoute) {
		Options.setOption(Option.MAX_TOTAL, maxTotal);
		Options.setOption(Option.MAX_PER_ROUTE, maxPerRoute);

		// Reload the client implementations
		Options.refresh();
	}
```

---

## 1.2 Static으로 인해 thread가 꼬이는 상황

static 때문에 thread가 꼬이는 상황은 없어 보입니다.

![[Static 메소드에서 Api를 호출하면 어떤일이 생길까 02.png]]

위 그림처럼 requestGet 메소드는 static이라 모든 자원에서 공유되지만, 그 안에서 new로 새 객체를 만들기 때문에 요청마다 새 객체가 만들어집니다. 그래서 자원이 공유되는 현상은 생기지 않습니다.

- 다만 내부에서 static 변수를 쓰면 스레드 안전 문제가 생길 수 있습니다.

그리고 Connection thread는 Pool에서 꺼내 쓰기 때문에 커넥션이 급격하게 늘어나는 상황도 생기지 않습니다.

다만 static과는 관련이 없지만, Unirest 기본 설정이 라우트당 커넥션 20개만 쓰기 때문에 요청이 많은 서비스에서는 옵션을 바꿔야 합니다.

---

## 1.3 200명이 동시에 요청을 보내게 된다면?

이 주제는 static과 별개의 문제지만, static 메소드에 200개의 요청이 들어왔을 때 어떻게 되는지 보겠습니다.

![[Static 메소드에서 Api를 호출하면 어떤일이 생길까 03.png]]

static이라서 대기 시간이 생기는 것은 아닙니다. 대기 시간이 생기는 이유는 Connection Pool을 기다리기 때문이고 static과는 상관이 없습니다.

![[Static 메소드에서 Api를 호출하면 어떤일이 생길까 04.png]]

위처럼 Heap 안에 requestGet 메소드가 있어도 같은 문제가 생깁니다.
