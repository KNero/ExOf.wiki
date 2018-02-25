Service는 외부(소켓, 스케쥴러 및 Class)에서 호출할 수 있는 하나의 Method이며 Service로 사용될 Method는 @Service로 지정되어야 한다. 그리고 Service 를 소유한 class는 @ServiceDirectory로 지정되어 있어야 한다.

   하나의 Method는 하나의 서비스 이며 ExOf는 서비스를 호출할 수 있는 쉬운 방법을 path(/a/b/c, Directory Path + "/" + Service Name)를 통해서 제공한다.

   이러한 Service는 스케쥴러와 소켓 등 외부에서 호출할 경우 받은 데이터를 Wrapping한
[ServiceObject](https://github.com/KNero/ExOf/wiki/ServiceObject)를 사용하여 호출할 수 있고 각 서비스는 호출 전 호출 후 실행되는 필터(Inbound, Outbound)를
설정할 수 있다.

   service.xml에 Service를 등록할 때 재활용을 위해서 외부 변수를 설정할 수 있도록 [serviceVariable](https://github.com/KNero/ExOf/wiki/ServiceObject#servicevariable)를 지정할 수 있으며
이 [serviceVariable](https://github.com/KNero/ExOf/wiki/ServiceObject#servicevariable)는 ServiceObject에 담겨서 Service로 전달된다. ([ServiceDirectory](https://github.com/KNero/ExOf/wiki/ServiceDirectory/_edit#variable)를 참조하면 된다.

   ServiceVariables외에 사용자가 원하는 Parameter를 지정할 수 있는데 Parameter 지정방법은 [ServiceObject](https://github.com/KNero/ExOf/wiki/ServiceObject)페이지를 참고하면 된다.

```java
package balam.exof.test;

@ServiceDirectory
public class SchedulerTest {
	@Service(name="testScheduler")
	public String execute(String _a, String _b, String _c) throws Exception {
		Logger logger = LoggerFactory.getLogger(this.getClass());
		logger.info("Scheduler execute : {} / {} / {}", _a, _b, _c);
	
		return "Success";
	}
}
```
@Service의 name은 지정하지 않을 경우 Method의 기본 이름이 사용된다.
```xml
<serviceDirectory class="balam.exof.test.SchedulerTest" path="/test/scheduler">
	<serviceVariable serviceName="testScheduler">
		<variable name="a" value="a1"/>
		<variable name="b" value="b2"/>
		<variable name="c" value="c3"/>
	</serviceVariable>
</serviceDirectory>
```
등록된 서비스 경로는 `/test/scheduler/testScheduler` 이다.

   만약 같은 name의 variable이 여러 개 있을 경우 해당 variable은 List로 변환되어서 사용된다.
```xml
<serviceDirectory class="balam.exof.test.SchedulerTest" path="/test/scheduler">
	<serviceVariable serviceName="arrayParam">
		<variable name="a" value="a1"/>
		<variable name="b" value="b2"/>
		<variable name="c" value="c1"/>
		<variable name="c" value="c2"/>
		<variable name="c" value="c3"/>
		<variable name="c" value="c4"/>
	</serviceVariable>
</serviceDirectory>
```
```java
@Service
public void arrayParam(String _a, String _b, List<String> _c) {
	this.logger.info("Service Variable : " + _a + " / " + _b + " / " + _c);
}
```
[**서비스는 xml 을 사용하지 않고 자동등록할 수도 있다.**](https://github.com/KNero/ExOf/wiki/Service_%EC%9E%90%EB%8F%99_%EB%93%B1%EB%A1%9D)
### Service 호출
Service는 사용자도 호출할 수 있으며 service path를 통해서 호출할 수 있다.
```java
String servicePath = "/test/scheduler/testScheduler";
ServiceObject serviceObject = new ServiceObject(servicePath);
serviceObject.setRequext(request);

ServiceWrapper service = ServiceProvider.lookup(servicePath);
service.call(serviceObject);
```