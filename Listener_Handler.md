Handler는 Netty에서 ```java io.netty.channel.ChannelHandler ```를 전달하는 역할을 하며 
```java 
team.balam.exof.module.listener.handler.ChannelHandlerArray 
```
를 확장하여 구현할 수 있습니다.

```java 
public abstract void init(PortInfo _info);
public abstract void destroy();
public abstract ChannelHandler[] make(SocketChannel _socketChannel);
```

**make**에 의해서 return되는 ChannelHandler[]는 Netty SocketChannel의 pipe line의 마지막에 차례로 추가된다.
```java 
_socketChannel.pipeline().addLast(self.channelHandlerArray.make(_socketChannel))
```
ChannelHandler의 구현은 [Netty](http://netty.io)를 참고하면 된다.
구현된 Handler는 아래와 같이 listener.xml에 추가하여 사용할 수 있다.
```xml
<port number="2000">
	<channelHandler class="team.balam.exof.module.listener.handler.codec.HttpServerCodec"/>
</port>
```
###현재 구현돼 있는 Handler

