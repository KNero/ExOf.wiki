원격지의 서버를 호출하기 위한 client 를 제공하며 Netty 를 사용하기 때문에 Netty가 제공하는 ```ChannelHandler```를 
사용할 수 있다.

## DefaultClient
일회성의 요청이 필요할 경우 사용하며 사용 후 연결을 닫아야 한다.
### HTTP GET 예제
netty 요청을 생성한다.
```java
URI uri = new URI("/test/receiveHttp?message=response");
HttpRequest request = new DefaultHttpRequest(HttpVersion.HTTP_1_1, HttpMethod.GET, uri.toASCIIString());
request.headers().set(HttpHeaderNames.HOST, "localhost");
request.headers().set(HttpHeaderNames.CONNECTION, HttpHeaderValues.CLOSE);
```
이제 client 를 생성하고 연결한다.
```java
team.balam.exof.client.Client client = new DefaultClient(new HttpClientCodec());
client.setConnectTimeout(3000);
client.connect("localhost", 2001);
```
생성자 파라미터로 전달하는 codec 은 ```team.balam.exof.module.listener.handler.ChannelHandlerMaker```을 확장하여 만든다.
   
   동기로 응답을 받기 위해서는 아래처럼 요청한다.
```java
FullHttpResponse response = sender.sendAndWait(request);
```
HttpClientCodec 내부에서 netty http handler 가 설정돼 있기 때문에 응답으로는 netty 의 객체가 반환된다.
비동기로 사용하기 위해서는 아래와 같이 사용한다.
```java
client.send(request);
client.flush();
ResponseFuture responseFuture = sender.getResponse();
```
ResponseFuture 설명
```
await(_timeoutMillis) : 특정시간 동안 응답을 기다리며 응답이 오면 빠져나온다. (read timeout 발생할 수 있다.)
isDone : 응답을 받았는지 여부
get : 응답을 가져온다. 네크워크 예외, read timeout 이 발생하면 예외가 발생한다.
```
**완료 후 close() 를 호출해 준다.**
### Pool 사용
다수의 remote address 를 등록할 경우 round robin 방식과 같이 요청을 적절히 분산해준다. 
그리고 장애가 발생한 remote server 는 요청에서 제외되며 장애가 복구될 때 까지 정상 remote server 만을 요청한다.

   Pool 을 생성한다.
```java
final ClientPool clientPool = new ClientPool.Builder()
	.addTarget("localhost", 2000) // 호출 대상 서버 추가
	.addTarget("localhost", 2001) // 호출 대상 서버 추가
	.setMaxPoolSize(5) // pool max size
	.setReadTimeout(5000) //응답을 기다리는 시간
	.setAcquireTimeout(100000) // pool 에서 client 획듣하기 위한 시간
	.setChannelHandlerMaker(new HttpClientCodec()) // netty handler 를 생성하기 위한 방법
	.build();
```
setChannelHandlerMaker 은 ```team.balam.exof.module.listener.handler.ChannelHandlerMaker```을 확장하여 만든다.
   
   client 를 가져온다.
```java
team.balam.exof.client.Client client = clientPool.get();
```
얻은 client 를 사용하는 방법은 DefaultClient 와 같다. (connect를 사용하지 않는다.)
### HealthChecker 사용하기
어느 정도의 TCP 연결 에러는 감지할 수 있지만 서버 상태를 가장 정확히 확인할 수 있는 방법은 주기적으로 Health 를 확인하는 것이다. 
이를 위해서 Netty 의 HealthChecker 를 wrapping 한 ClientHealthChecker 를 제공한다.
```java
package team.balam.exof.client;

public interface ClientHealthChecker {
	boolean check(Client _client);
}
```
ClientPool.Builder 를 통해서 설정할 수 있다.
```java
new ClientPool.Builder().setClientHealthChecker(clientHealthChecker)
```
HealthChecker 는 장애가 발생할 경우 주기적으로 상태를 확인하기 위해서 사용된다.

   **장애로 등록되는 경우는 read timeout 이 발생하거나 netty 가 감지할 수 있는 network 장애가 발생했을 경우이다.**