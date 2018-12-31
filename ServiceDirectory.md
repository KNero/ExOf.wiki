ServiceDirectory는 서비스에 해당하는 method를 갖고 있는 class로 하나의 path에 매핑된다. @ServiceDirectory로 지정된 class를service.xml에 등록하면 @Service로 지정된 메소드가 자동으로 서비스에 등록된다.
```xml
<serviceDirectory class="team.balam.exof.test.TestService" path="/test">
	<variable name="a" value="a1"/>
	<variable name="b" value="b2"/>
	<variable name="c" value="c3"/>
</serviceDirectory>
```
   
   ServiceDirectory에는 Framework의 시작과 종료에 호출할 method를 지정할 수 있으며 @Startup, @Shutdown 을 상요하여 등록한다.
(여러 개 설정할 경우 그 중 하나만 등록된다.)
```java
@ServiceDirectory
class TestService {
	@Startup
	public void start() {
		...
	}

	@Shutdown
	public void stop() {
		...
	}
}
```
외부 호출을 막고 내부(소켓을 제외한 호출)에서만 호출 가능하도록 하고 싶을 경우 internal 속성을 사용한다.
```java
@ServiceDirectory(internal = true)
```
이 설정이 추가 되면 소켓을 통해서 사용할 수 없다.

### @Variable
ServiceDirectory로 지정된 class의 멤버 변수에 @Variable을 선언한다면 service.xml에 등록된 serviceVariable의 값들로 초기화 할 수 있다.
```java
@ServiceDirectory
class TestService {
	@Variable
	private String a; // a1로 초기화 된다.
	
	@Variable
	private List<String> list;
}
```
primitive type에 해당하는 int, long, float, double, byte, short는 해당 type으로 변환되어 저장되며 그 외는 String type의 값이 초기화 된다.
   
   List 의 경우 Type 을 ```List<String>``` 로 선언해 주어야 한다.

### @Service
ServiceDirectory로 지정된 class의 멤버 변수에 @Service 를 선언하면 로딩된 서비스를 바인딩할 수 있다.
```java
@ServiceDirectory
class TestService {
	@Service("/test/get")
	private ServiceWrapper testService;
}
```
타입은 ServiceWrapper 로 선언해 줘야 한다.

### @ServiceDirectory
멤버 변수로 @ServiceDirectory 를 사용한다면 해당 path에 등록된 ServiceDirectory 의 객체를 바인딩할 수 있다.
```java
@ServiceDirectory(path = "/internal", internal = true)
public class InternalService {
	@Service //name을 선언하지 않으면 "/internal" 에 등록된다.
	public String test2() {
		return "test_test2";
	}
}
```
```java
@ServiceDirectory("/autoScan")
public class ScanTestService {
	@ServiceDirectory("/internal")
	private InternalService internalService;

	@Service("call-internal-service")
	public void callInternalService() {
		this.internalService.test2();
	}
}
```
