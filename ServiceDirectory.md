ServiceDirectory는 서비스에 해당하는 method를 갖고 있는 class로 하나의 path에 매핑된다. @ServiceDirectory로 지정된 class를service.xml에 등록하면 @Service로 지정된 메소드가 자동으로 서비스에 등록된다.
```xml
<serviceDirectory class="team.balam.exof.test.TestService" path="/test">
	<serviceVariable serviceName="execute">
		<variable name="a" value="a1"/>
		<variable name="b" value="b2"/>
		<variable name="c" value="c3"/>
	</serviceVariable>
</serviceDirectory>
```
ServiceDirectory에는 Framework의 시작과 끝에 호출할 method를 지정할 수 있다.
```java
@ServiceDirectory
class TestService {
	@Startup
	public void start(Map<String, ServiceWrapper> _serviceMap) {
		...
	}

	@Shutdown
	public void stop() {
		...
	}
}
```
@Startup 으로 선언된 메소드의 parameter는 ServiceDirectory에 등록된 Service가 전달되며 이름으로 꺼낼 수 있도록 Map<이름, ServiceWrapper>로 전달된다. 여기서 Service의 ```getServiceVariable(String _name)``` method를 통해 service.xml에 설정한 serviceVariable를 가져올 수 있다.

### @Variable
ServiceDirectory로 지정된 class의 멤버 변수에 @Variable을 선언한다면 service.xml에 등록된 serviceVariable의 값들로 초기화 할 수 있다.
```java
@ServiceDirectory
class TestService {
	@Variable(serviceName="execute")
	private String a; // a1로 초기화 된다.
	
	@Variable(serviceName="execute")
	private List<String> list;
}
```
primitive type에 해당하는 int, long, float, double, byte, short는 해당 type으로 변환되어 저장되며 그 외는 String type의 값이 초기화 된다.
   
   List 의 경우 Type 을 ```List<String>``` 로 선언해 주어야 하며 ServiceDirectory 안에 Service 가 하나일 경우 serviceName 을 생략할 수 있다.