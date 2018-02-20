모든 포트관련 설정을 관리한다.
```xml
<port number="2000" maxLength="2000" description="for maven build">
	<sessionHandler class="team.balam.exof.test.SessionEventHandlerImpl"/>
	<channelHandler class="team.balam.exof.module.listener.handler.codec.NullDelimiterStringCodec"/>
	<messageTransform class="team.balam.exof.module.listener.handler.transform.JsonTransform"/>
</port>
```
소켓을 사용할 경우 설정을 추가하며 sessionHandler 은 필요할 경우에 추가하며 channelHandler, messageTransform 는 필수요소이다.