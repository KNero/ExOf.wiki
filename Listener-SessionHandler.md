SessionHandler는 Session에 대한 event를 처리하는 handler로 세 가지 event를 전달 받는다.
- open
- close
- exception

```java team.balam.exof.module.listener.handler.SessionHandler ``` interface를 구현하여 사용하면 된다.
구현된 SessionHandler는 아래와 같이 listener.xml의 port에 설정해 준다.

```xml
<port number="2000" legthOffset="0" lengthSize="4" maxLength="1000">
    <sessionHandler class="team.balam.test.TestSessionHandler"/>
</port>
```
```default void init(PortInfo _portInfo) throws Exception```을 Override해서 사용할 경우 [<Port>의 Attribute를 전달 받아서 사용할 수 있다.](https://github.com/KNero/ExOf/wiki/Listener-ChannelHandler#init-로-전달되는-portinfo는-listenerxml에-추가된-의-attribute를-전달해-준다)