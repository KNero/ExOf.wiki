ChannelHandler는 Netty에서 ```java io.netty.channel.ChannelHandler ```를 외부에서 전달하는 역할을 하며 
```java 
team.balam.exof.module.listener.handler.ChannelHandlerArray 
```
를 구현하여 사용할 수 있으며 아래 3개의 메소드를 구현해 줘야 한다.

```java 
public void init(PortInfo _info);
public void destroy();
public ChannelHandler[] make(SocketChannel _socketChannel);
```
#### **init(PortInfo _info)** 로 전달되는 PortInfo는 listener.xml에 추가된 port의 attribute를 전달해 준다.
```xml
<port number="2000" timeout="1000">
```
```java
int timeout = _info.getAttributeToInt("timeout ", 10);
```

**make**에 의해서 return되는 ChannelHandler[]는 Netty SocketChannel의 pipe line의 마지막에 차례로 추가된다.
```java 
_socketChannel.pipeline().addLast(self.channelHandlerArray.make(channelHandler.make()))
```
ChannelHandler의 구현은 [Netty](http://netty.io)를 참고하면 된다.
구현된 Handler는 아래와 같이 listener.xml에 추가하여 사용할 수 있다.
```xml
<port number="2000">
	<channelHandler class="team.balam.exof.module.listener.handler.codec.HttpServerCodec"/>
</port>
```
각 포트 별로 요청을 처리하는 Thread의 개수를 아래와 같이 설정할 수 있다.
```xml
<port number="2000" workerSize="200"> ...
```
workerSize는 Netty의 childGroup의 Thread 설정을 할 수 있게 해준다.

* [주의 할 점은 channelHadler에 의해서 최종 적으로 변환된 타입은 messageTransform으로 전달된다. 
이 타입은 messageTransform을 생성할 때 ```ServiceObjectTransform<T>```의 T에 세팅되어야 한다.](https://github.com/KNero/ExOf/wiki/Listener_Transform)

### 현재 구현돼 있는 ChannelHandler
#### LengthFieldByteCodec
```java 
team.balam.exof.module.listener.handler.codec.LengthFieldByteCodec
```
n바이트(int)의 길이 정보만큼 데이터를 읽는다.
```xml
<port number="2000" legthOffset="0" lengthSize="4" maxLength="1000">
	<channelHandler class="team.balam.exof.module.listener.handler.codec.LengthFieldByteCodec"/>
</port>

legthOffset : 길이 정보 위치
lengthSize : 길이 정보의 byte 개수
maxLength : 데이터의 최고 길이
위 설정은 처음 4바이트를 읽어서 그 만큼의 데이터를 읽는다.
* messageTransform으로 전달되는 타입은 byte[]
```

#### NullDelimiterStringCodec
```java 
team.balam.exof.module.listener.handler.codec.NullDelimiterStringCodec
```
UTF-8 인코딩된 데이터를 NUL(0x00)바이트 까지 읽는다.
```xml
<port number="2000">
	<channelHandler class="team.balam.exof.module.listener.handler.codec.NullDelimiterStringCodec"/>
</port>
* messageTransform으로 전달되는 타입은 String
```

#### HttpServerCodec
```java 
team.balam.exof.module.listener.handler.codec.HttpServerCodec
```
Http사용을 위한 Handler.
```xml
<port number="2000" ssl="yes" certificatePath="/home/usr/test/test.crt" 
                               privateKeyPath="/home/usr/test/test.key" maxLength="8000">
	<channelHandler class="team.balam.exof.module.listener.handler.codec.HttpServerCodec"/>
</port>

ssl : https 사용을 위한 ssl 사용 유무.(yes/no)
certificatePath : ssl 사용을 위한 인증서 위치.
privateKeyPath : ssl 사용을 위한 private key 파일 위치.
maxLength : max content length.
* messageTransform으로 전달되는 타입은 FullHttpRequest
```