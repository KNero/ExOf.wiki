Transform은 ChannelHandler에 의해서 받은 데이터를 ServiceObject로 변환하는 역할을 한다.  
ServiceObject는 서비스를 호출하기 위한 객체로 모든 Socket으로 수신한 모든 데이터는 ServiceObject로 Wrapping 되어야 한다.  
  
Transform은 ```java team.balam.exof.module.listener.handler.transform.ServiceObjectTransform<T>```를 구현하여 사용한다.  
여기서 T는 ChannleHandler에 의해서 최종 적으로 전달되는 객체의 타입이다.  

이렇게 구현된 Transform은 listener.xml의 port에 설정해 준다.
```xml
<port number="2000" maxLength="8192">
	<messageTransform class="team.balam.exof.module.listener.handler.transform.HttpTransform"/>
</port>
```
##현재 구현돼 있는 Transform
###HttpTransform
