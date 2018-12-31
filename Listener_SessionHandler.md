SessionHandler는 Session에 대한 event를 처리하는 handler로 세 가지 event를 전달 받는다.
- open
- close
- exception

```java team.balam.exof.module.listener.handler.SessionEventHandler``` interface를 구현하여 사용한다.
그리고 구현된 SessionHandler는 아래와 같이 listener.xml의 port에 설정해 준다.

```xml
<port number="2000" legthOffset="0" lengthSize="4" maxLength="1000">
    <sessionHandler class="team.balam.test.TestSessionHandler"/>
</port>
```
만약 SessionHandler를 port의 속성(예 maxLength="1000")을 사용하여 초기화가 필요할 경우에는 ```default void init(PortInfo _portInfo)```을 Override하면 Port의 Attribute를 사용하여 SessionHandler 을 초기화할 수 있다.

#### **init(PortInfo _info)** 로 전달되는 PortInfo는 listener.xml에 추가된 port의 attribute를 전달해 준다.
```xml
<port number="2000" timeout="1000">
```
```java
public class Test implements SessionEventHandler {
    public void init(PortInfo portInfo) {
        int timeout = portInfo.getAttributeToInt("timeout ", 10);
    }
}
```