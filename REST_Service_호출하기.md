호출하기 위한 요청을 만든다.
```java
URI uri = new URI("/test/receiveHttp?message=hello world");
HttpRequest request = new DefaultHttpRequest(HttpVersion.HTTP_1_1, HttpMethod.GET, uri.toASCIIString());
```
ExOf 에서 제공하는 [Client](https://github.com/KNero/ExOf/wiki/Using_network_client#defaultclient) 를 생성하고 연결한다.
```java
team.balam.exof.client.Client client = new DefaultClient(new HttpClientCodec());
client.setConnectTimeout(3000);
client.connect("localhost", 2001);
```
호출 후 응답을 가져온다.
```
FullHttpResponse response = client.sendAndWait(request);
client.close();
```