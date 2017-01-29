ServiceDirectory는 서비스에 해당하는 method를 갖고 있는 class로 하나의 path에 매핑된다. @ServiceDirectory로 지정된 class를service.xml에 등록하면 @Service로 지정된 메소드가 서비스로 등록된다.
```xml
<serviceDirectory class="team.balam.exof.test.SchedulerTest" path="/test/scheduler">
	<serviceVariable serviceName="testScheduler">
		<variable name="a" value="a1"/>
		<variable name="b" value="b2"/>
		<variable name="c" value="c3"/>
	</serviceVariable>
</serviceDirectory>
```
ServiceDirectory에는 Framework의 시작과 끝에 호출할 method를 지정할 수 있다.
```java
@ServiceDirectory
class TestService
{
	@Startup
	public void start(Map<String, Service> _serviceMap) ...

	@Shutdown
	public void stop() ...
}
```
@Startup 으로 선언된 메소드의 parameter는 ServiceDirectory에 등록된 Service가 전달되며 이름으로 꺼낼 수 있도록 Map<이름, Service>로 전달된다. 여기서 Service의 ```getServiceVariable(String _name)``` method를 통해 service.xml에 설정한 serviceVariable를 가져올 수 있다.
