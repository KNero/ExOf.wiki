Inbound, Outbound는 각 Service의 호출 전/후 처리를 위해 제공되는 기능이다.  interface인 team.balam.exof.service.component.Inbound, team.balam.exof.service.component.Outbound를 구현하고 원하는 Service에 @Inbound, @Outbound로 등록하여 사용할 수 있다.
```java
public interface Inbound
{
	void execute(ServiceObject _se) throws InboundExecuteException;
}
```
```java
public interface Outbound<I, O>
{
	O execute(I _result) throws OutboundExecuteException;
}
```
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
Inbound, Outbound는 모두 **,** 를 사용하여 여러개를 등록할 수 있으며 차례로 호출하게 된다.
###활용
Inbound은 각 Service를 호출할 때 사용할 parameter를 가공하는 용도 및 로그 등의 용도로 활용할 수 있다. Outbound는 외부 호출 및 로드 등의 용도로 활용할 수 있다. 
###주의
각 Service의 Inbound, Outbound는 다른 객체를 소유하게 된다. 또한 Outbound는 Service 실행 후 처음으로 실행되는 `Outbound<I, O>`의 **I**는 Service Method의 리턴 타입이 사용되어야 하며 다음 부터 연결되는 `Outbound<I, O>`의 **I**는 그전 `Outbound<I, O>`의 return 타입인 **O**입니다. 
`<A, B> -> <B, C> -> <C, D>`