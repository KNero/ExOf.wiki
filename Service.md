Service는 소켓 혹은 스케쥴러에서 호출하는 대상이며 특정 Class의 Method에 해당합니다. 
하나의 Method는 하나의 서비스 이며 ExOf는 서비스를 호출할 수 있는 쉬운 방법을 path(/a/b/c, Directory Path + "/" + Service Name)를 통해서 제공합니다.

이러한 Service는 스케쥴러와 소켓을 통해서 호출할 수 있으며 소켓을 통해서 호출할 경우 받은 데이터를 Wrapping한
ServiceObject에 의해서 호출이 되고 각 서비스는 호출 전 호출 후 실행되는 Chain구조의 필터(Inbound, Outbound)를
설정할 수 있습니다.

service.xml에 Service를 등록할 때 재활용을 위해서 외부에서 변수를 설정할 수 있도록 ServiceVariables를 지정할 수 있으며
이 ServiceVariables는 ServiceObject에 저장됩니다. 그리고 저장된 ServiceVariables는 Service에 해당하는 Method를 호출할 때 Parameter로 사용할 수 있습니다. 

Parameter 지정방법은 ServiceObject 페이지를 참고해 주세요.

```xml
<serviceDirectory class="balam.exof.test.SchedulerTest" path="/test/scheduler">
	<serviceVariable serviceName="testScheduler">
		<variable name="a" value="a1"/>
		<variable name="b" value="b2"/>
		<variable name="c" value="c3"/>
	</serviceVariable>
</serviceDirectory>
```
```java
public String execute(String _a, String _b, String _c) throws Exception
{
	Logger logger = LoggerFactory.getLogger(this.getClass());
	logger.info("Scheduler execute : {} / {} / {}", _a, _b, _c);
	
	return "Success";
}
```
