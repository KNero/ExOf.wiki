### service.xml servicePackage 설정을 통해서 특정 package 밑의 Service 를 자동으로 등록해 준다.
* service.xml 에 servicePackage 를 추가한다. **이 기능에서는 serviceVariable 을 사용할 수 없다.**
```xml
<servicePackage package="team.balam.exof.test"/>
```
* 기존과 동일하게 Service 의 class 는 @ServiceDirectory 로 마킹이 되어 있어야 하며 **추가로 path가 설정되어 있어야 한다.**
```java
@ServiceDirectory("/test") 
public class Test { 
...
```
* @Service 의 schedule 설정을 통해서 스케쥴러에 등록할 수 있다.
```java
@Service(name = "user", schedule = "0/5 * * * * ?")
public void execute() {
...
```
service.xml 에 serviceDirectory, scheduler 설정을 사용하지 않아도 자동으로 Service 로 등록된다.
### @Variable 사용하기
```xml
<serviceDirectory path="/test/scheduler">
	<variable name="a" value="a1"/>
	<variable name="b" value="2"/>
	<variable name="c" value="3.1"/>
</serviceDirectory>
```
serviceDirectory 의 class 를 사용하지 않으면 자동 등록된 서비스에 variable 을 지정할 수 있다.