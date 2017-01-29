Service는 ServiceProvider에 등록이 되며 각 Service는 ServiceDirectory에 속하게 됩니다.
Service로 사용할 Method를 포함하고 있는 클래스는 ServiceDirectory로 지정되어야 하며 **@ServiceDirectory(balam.exof.service.annotation.ServiceDirectory)**를 사용하여 지정할 수 있습니다. 이렇게 지정된 클래스 안에서 
Service로 사용 할 Method는 **@Service(balam.exof.service.annotation.service)**를 사용하여 Service로 사용할 수 있습니다.
@Service의 name속성을 사용하여 노출시킬 서비스의 이름을 지정할 수 있으며 사용하지 않을 경우 Method이름이 사용됩니다.

```java
@ServiceDirectory
public class ServiceTest
{
	@Service(name="testScheduler")
	@Inbound(className="balam.exof.test.TestInbound1,balam.exof.test.TestInboun2")
	@Outbound(className="balam.exof.test.TestOutbound1,balam.exof.test.TestOutbound2")
	public String execute(String _a, String _b, String _c) throws Exception
	{
		Logger logger = LoggerFactory.getLogger(this.getClass());
		logger.info("Scheduler execute : {} / {} / {}", _a, _b, _c);
		
		return "Success";
	}
}
```

### Inbound 만들기
Inbound는 team.balam.exof.service.component.Inbound 인터페이스를 구현하여 만들 수 있습니다. 
```java
public interface Inbound
{
	void execute(ServiceObject _se) throws InboundExecuteException;
}
```
만든 인터페이스는 Service에 해당하는 Method에 `@Inbound(className="balam.exof.test.TestInbound")`와 같이
어노테이션을 사용하여 적용하며 ','를 통해서 다수의 Inbound를 연결할 수 있습니다. Parameter로 들어오는 ServiceObject에는
소켓을 통해 받은 데이터와 외부 설정의 ServiceVariable이 담겨있고 이를 활용하여 호출할 Method의 Parameter를 만들 수 있습니다.

### Outbound 만들기
Outbound는 team.balam.exof.service.component.Outbound 인터페이스를 구현하여 만들 수 있습니다. 
```java
public interface Outbound<I, O>
{
	O execute(I _result) throws OutboundExecuteException;
}
```
설정 방법은 Inbound와 동일하며 Service 실행 후 처음으로 실행되는 `Outbound<I, O>`의 **I**는 Service Method의 리턴 타입이 사용되어야 하며 다음 부터 연결되는 `Outbound<I, O>`의 **I**는 그전 `Outbound<I, O>`의 return 타입인 **O**입니다. 
`<A, B> -> <B, C> -> <C, D>`