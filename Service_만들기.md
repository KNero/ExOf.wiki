Service로 사용할 Method를 포함하고 있는 클래스는 **@ServiceDirectory(balam.exof.service.annotation.ServiceDirectory)** 를 사용하여 지정한다. 이렇게 지정된 클래스 안에서 
Service로 사용 할 Method는 **@Service(balam.exof.service.annotation.service)** 를 사용하여 Service로 지정한다.

   @Service의 name속성을 사용하여 노출시킬 서비스의 이름을 지정할 수 있으며 사용하지 않을 경우 Method이름이 사용된다.
```java
@ServiceDirectory
public class ServiceTest {
	@Service(name="testScheduler")
	public String execute(String _a, String _b, String _c) throws Exception {
		Logger logger = LoggerFactory.getLogger(this.getClass());
		logger.info("Scheduler execute : {} / {} / {}", _a, _b, _c);
		
		return "Success";
	}
}
```
Service로 등록된 메소드의 parameter 설정 방법은 [Parameter 우선순위](https://github.com/KNero/ExOf/wiki/ServiceObject#parameter-%EC%82%AC%EC%9A%A9%EC%9D%98-%EC%9A%B0%EC%84%A0%EC%88%9C%EC%9C%84)를 참고하여 설정
### service.xml에 Service 등록
```xml
<serviceDirectory class="balam.exof.test.ServiceTest" path="/test/service">
    <serviceVariable serviceName="testScheduler">
        <variable name="a" value="a1"/>
        <variable name="b" value="b2"/>
        <variable name="c" value="c3"/>
    </serviceVariable>
</serviceDirectory>
```
**serviceVariable 를 통해서 instance 로 설정값을 넘길 수 있으며 필요하지 않을 경우 제외시켜도 된다.**


   **Inbound, Outbound는 옵션이므로 제외해도 된다.**
### Inbound 만들기
Inbound는 team.balam.exof.service.component.Inbound 인터페이스를 구현하여 만들 수 있다. 
```java
public class TestInboun implements Inbound {
	void execute(ServiceObject _se) throws InboundExecuteException {
		...
	}
}
```
Inbound는 서비스가 호출되기 전 호출된다. 전달되는 serviceObject 는 request, serviceVariable 가 저장되어 있으며 Inbound에서 setServiceParameter 를 통해서 service method 로 전달할 parameter 를 설정할 수 있다.

### Outbound 만들기
Outbound는 team.balam.exof.service.component.Outbound 인터페이스를 구현하여 만들 수 있다. 
```java
public class TestOutbound implements Outbound<String, String> {
	String execute(String _result) throws OutboundExecuteException {
		return _result + " Test";
	}
}
```
Outbound는 서비스 실행 후 실행되며 자세한 설명은 [Service 의 Inbound/Outbound](https://github.com/KNero/ExOf/wiki/Service_Inbound_Outbound#%EC%A3%BC%EC%9D%98)

### Inbound/Outbound 설정
```java
	@Inbound(classObject=TestInbound.class)
	@Outbound(classObject=TestOutbound.class)
	@Service(name="testScheduler")
	public String execute(String _a, String _b, String _c) throws Exception
	...
```

### Service 호출
등록된 서비스는 ```/test/service/testScheduler``` 로 호출 할 수있고 execute가 호출 될때 ```a1, b2, c3```가 파라미터로 전달된다.
```java
ServiceObject serviceObject = new ServiceObject("/test/service/testScheduler");
Service service = ServiceProvider.lookup(serviceObject.getServicePath());

service.call(serviceObject);
```