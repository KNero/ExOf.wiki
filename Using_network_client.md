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