ExOf는 jetty를 내장하고 있으며 사용하기 위해서는 아래와 같이 설정을 추가해 준다.
**listener.xml**
```xml
<port type="jetty" http="8080" maxIdleTime="30000" requestHeaderSize="8192"
	descriptor="./webapp/WEB-INF/web.xml" 
	resourceBase="./webapp" contextPath="/"/>
```
- descriptor : web.xml위치
- resourceBase : web application 폴더 위치
- contextPath : 접속 url ("/"일 경우 http://localhost:8080, "/test"일 경우 http://localhost:8080/test)
현재 샘플로 설치 폴더 안에 webapp가 포함돼 있으며 webapp밑으로 개발을 한다면 기본 설정만으로 웹앱을 개발할 수 있다.

### HTTPS
**listener.xml**
https는 sslContextClass를 설정해 줘야 한다. sslContextClass는 ```team.balam.exof.module.was.SslContextFactoryBuilder```를 구현해서 사용하면 된다.
```java
public interface SslContextFactoryBuilder {
	SslContextFactory build(PortInfo _portInfo) throws Exception;
}
```
build를 통해서 jetty의 SslContextFactory를 리턴해야 하며 전달받은 PortInfo를 통해서 listener.xml의 port 설정을 사용할 수 있다.

   **현재 ```team.balam.exof.module.was.SimpleSslContextFactory``` 가 구현돼 있으며 jks(Java Keystore) 파일을 사용하여 https 를 사용할 수 있게 해준다. 아래와 같이 구현돼 있다.**
```java
public class SimpleSslContextFactory implements SslContextFactoryBuilder {
	@Override
	public SslContextFactory build(PortInfo _portInfo) throws Exception {
		SslContextFactory factory = new SslContextFactory();
		factory.setKeyStorePath(_portInfo.getAttribute("keystorePath"));
		factory.setKeyStorePassword(_portInfo.getAttribute("keystorePassword"));
		
		return factory;
	}
}
```
아래와 같이 listener.xml 에 설정을 추가하여 사용할 수 있다.
```xml
<port type="jetty" http="8080" https="8090" maxIdleTime="30000" requestHeaderSize="8192"
	keystorePath="./env/keystore.jks"
	keystorePassword="test123"
	sslContextClass="team.balam.exof.module.was.SimpleSslContextFactory" 
	descriptor="./webapp/WEB-INF/web.xml" 
	resourceBase="./webapp" contextPath="/"/>
```
**listener 에 포트를 다르게 2개를 설정하면 독립된 환경의 Embedded WAS 를 사용할 수 있다.**
실제로 별도의 포트로 모바일, 데스트탑 was 를 올리고 nginx 로 분배를 해서 사용했다.

### Jetty 에서 ExOf 서비스 사용하기
```xml
<filter>
    <filter-name>exofRequestFilter</filter-name>
    <filter-class>team.balam.exof.module.was.ExofRequestFilter</filter-class>
    <init-param>
        <param-name>servicePathExtractor</param-name>
        <param-value>team.balam.exof.module.was.SimpleRequestLogger</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>exofRequestFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```
서비스로 등록된 url를 제외한 요청은 모두 jetty 로 넘어간다. 만약 servicePathExtractor 로 `public interface ServicePathExtractor`를 구형하여 SimpleRequestFilter 대신 등록해 준다.