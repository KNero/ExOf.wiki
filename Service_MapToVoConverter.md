MapToVoConverter기능은 Map형태의 request를 원하는 vo로 변환해 주는 기능으로 @MapToVo를 Service에 등록하여 사용할 수 있다.
```java
@ServiceDirectory
public class ServiceTest
{
	@Service(name="testScheduler")
	@MapToVo(className="balam.exof.test.TestVo")
	public String execute(TestVo _vo) throws Exception ...
}
```
MapToVo는 Inbound가 호출되기 전에 호출되며 listern의 [Transform](https://github.com/KNero/ExOf/wiki/Listener-Transform)에서 setRequest로 등록된 객체를 사용하여 해당 객체가 Map일 경우에 ```className```에 등록된 class 로 변환하여 다시 setRequest를 통해 전달해 준다. 만약 request가 Map이 아닐경우 예외가 발생한다.