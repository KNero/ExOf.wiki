ServiceObject는 Service를 호출하기 위한 중요한 수단으로 원하는 Service(특정 Method)를 찾고 Service에 해당하는 Parameter를 지정할 수 있다.
ServiceObject를 생성할 때는 Service Path를 반드시 입력해야 한다.

```java
ServiceObject serviceObject = new ServiceObject(String _path);
```
  
Service에 해당하는 Method를 호출할 때는 ServiceObject의 `final public Object[] getServiceParameter()`의 리턴값을 사용하여 Method의 Parameter로 사용하게 되는데 이 값은 사용자에 의해 Inbound 혹은 MessageTransform에서 ServiceObject의 public `void setServiceParameter(Object[] _parameter)`를 통해서 지정할 수 있다.
### Parameter 사용의 우선순위
1. 사용자가 지정한 ServiceParameter가 있다면 ServiceParameter사용
   (ServiceParameter는 [Inbound](https://github.com/KNero/ExOf/wiki/Service_Inbound_Outbound) 에서 설정 가능하다)
2. 요청데이터와 서비스 등록 시 사용한 [serviceVariable](https://github.com/KNero/ExOf/wiki/Service_%EB%A7%8C%EB%93%A4%EA%B8%B0#servicexml%EC%97%90-service-%EB%93%B1%EB%A1%9D)가 있다면 Request + ServiceVariables(Request가 맨 앞에 오며 ServiceVariable는 모두 String으로 배치된다.)
   
   ex)testMehtod(Object _request, String _var1, String _var2...)
3. 요청 데이터만 있다면 요청 데이터만 사용 (ServiceObject.setRequest로 설정된 값)
4. [Servicevariable](https://github.com/KNero/ExOf/wiki/ServiceObject/_edit#servicevariables)가 있다면 Request + ServiceVariables(Request가 맨 앞에 온며 ServiceVariable는 모두 String으로 배치된다.)만 있다면 ServiceVariable만 사용

### ServiceVariable
service.xml파일에 설정돼 있는 값들을 말한다.
```xml
<serviceDirectory class="team.balam.exof.test.SchedulerTest" path="/test/scheduler">
	<serviceVariable serviceName="testScheduler">
		<variable name="a" value="a1"/>
		<variable name="b" value="b2"/>
		<variable name="c" value="c3"/>
	</serviceVariable>
</serviceDirectory>
```
해당 variable들은 service가 호출 될 경우 service의 parameter로 사용될 수 있으며 이 경우에는 순서대로 parameter에 세팅된다.