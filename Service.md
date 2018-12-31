Service는 외부(소켓, 스케쥴러 및 Class)에서 호출할 수 있는 하나의 Method이며 Service로 사용될 Method는 @Service or @RestService 로 지정되어야 한다. 그리고 Service 를 소유한 class는 @ServiceDirectory로 지정되어야 한다.

   하나의 Method는 하나의 서비스 이며 ExOf는 서비스를 호출할 수 있는 쉬운 방법을 path(/a/b/c, Directory Path + "/" + Service Name)를 통해서 제공한다.

   이러한 Service는 스케쥴러와 소켓 등 외부에서 호출할 경우 받은 데이터를 Wrapping한
[ServiceObject](https://github.com/KNero/ExOf/wiki/ServiceObject)를 사용하여 호출할 수 있고 각 서비스는 호출 전 호출 후 실행되는 필터(Inbound, Outbound)를
설정할 수 있다.

   service.xml에 Service를 등록할 때 재활용을 위해서 외부 변수를 설정할 수 있도록 serviceVariable 을 지정할 수 있다. ([ServiceDirectory의 Variable](https://github.com/KNero/ExOf/wiki/ServiceDirectory#variable)를 참조하면 된다.

   ServiceVariables외에 사용자가 원하는 Parameter를 지정할 수 있는데 Parameter 지정방법은 [ServiceObject](https://github.com/KNero/ExOf/wiki/ServiceObject)페이지를 참고하면 된다.

```java
package balam.exof.test;

@ServiceDirectory
public class SchedulerTest {
	@Variable
	private String a;

	@Variable
	private int b;

	@Variable
	private float c;

	@Service("/test/service") // 특정 서비스를 variable 로 주입 받아서 호출 할 수 있다. (inbound, outbound 가 호출 된다.)
	private ServiceWrapper testService;

	@ServiceDirectory("/internal") // 서비스 호출이 아닌 메소드 호출을 위해서 ServiceDirectory 를 주입받을 수 있다.
	private InternalService internalService;

	@Service("testScheduler")
	public String execute() throws Exception {
		this.testService.call(this.a, this.b);

		...
		return "Success";
	}
}
```
`@Service의 name은 지정하지 않을 경우 ServiceDirectory 의 path 로 호출할 수 있다.`
```xml
<serviceDirectory class="balam.exof.test.SchedulerTest" path="/test/scheduler">
	<variable name="a" value="a1"/>
	<variable name="b" value="2"/>
	<variable name="c" value="3.1"/>
</serviceDirectory>
```
등록된 서비스 경로는 `/test/scheduler/testScheduler` 이다.

[**서비스는 xml 을 사용하지 않고 자동등록할 수도 있다.**](https://github.com/KNero/ExOf/wiki/Service_%EC%9E%90%EB%8F%99_%EB%93%B1%EB%A1%9D)
### Service 호출
변수로 선언된 서비스를 호출할 경우에는 paramter 를 바로 사용할 수 있다.
```java
@ServiceDirectory
public class SchedulerTest {
	@Service("/test/service")
	private ServiceWrapper testService;

	@Service("testScheduler")
	public String execute() throws Exception {
		String a = "a";
		int b = 2;
		this.testService.call(a, b);

		...
		return "Success";
	}
}
```
또한 service path 를 사용하여 호출할 수도 있다.
```java
ServiceWrapper serviceWrapper = ServiceProvider.lookup("/a/b/c");
serviceWrapper.call(a, b);
```
만약 서비스로 등록된 메소드에서 자신이 정의한 예외가 발생한다면 call 메소드에서도 전달 받을 수 있다.
```java
public class TestException extends Exception {
}
```
```java
@Service("throwException")
public void throwException() throws TestException {
	throw new TestException();
}
```
```java
ServiceWrapper serviceWrapper = ServiceProvider.lookup("/test/throwException");
try {
	serviceWrapper.call(a, b);
} catch (TestException e) {
	// 내가 정의한 예외 catch 가능
}
```