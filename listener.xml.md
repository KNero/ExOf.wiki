```xml
<port number="2000" maxLength="2000" description="for maven build">
	<sessionHandler class="team.balam.exof.test.SessionEventHandlerImpl"/>
	<channelHandler class="team.balam.exof.module.listener.handler.codec.NullDelimiterStringCodec"/>
	<messageTransform class="team.balam.exof.module.listener.handler.transform.JsonTransform"/>
</port>
```