Service는 소켓 혹은 스케쥴러에서 호출하는 대상이며 특정 Class의 Method에 해당합니다. 
하나의 Method는 하나의 서비스 이며 ExOf는 서비스를 호출할 수 있는 쉬운 방법을 path(/a/b/c)를 통해서 제공합니다.

이러한 Service는 스케쥴러와 소켓을 통해서 호출할 수 있으며 소켓을 통해서 호출할 경우 받은 데이터를 Wrapping한
ServiceObject에 의해서 호출이 되고 각 서비스는 호출 전 호출 후 실행되는 Chain구조의 필터(Inbound, Outbound)를
설정할 수 있습니다.

***
Service는 ServiceProvider에 등록이 되며 각 Service는 ServiceDirectory에 속하게 됩니다.
Service로 사용할 Method를 포함하고 있는 클래스는 ServiceDirectory로 지정되어야 하며 @ServiceDirectory(balam.exof.service.annotation.ServiceDirectory)를 사용하여 지정할 수 있습니다. 이렇게 지정된 클래스 안에서 
Service로 사용 할 Method는 @Service(balam.exof.service.annotation.service)를 사용하여 Service로 사용할 수 있습니다.
@Service의 name속성을 사용하여 노출시킬 서비스의 이름을 지정할 수 있으며 사용하지 않을 경우 Method이름이 사용됩니다.

```java
@ServiceDirectory
public class ServiceTest
{
	@Service(name="testScheduler")
	public String execute(String _a, String _b, String _c) throws Exception
	{
		Logger logger = LoggerFactory.getLogger(this.getClass());
		logger.info("Scheduler execute : {} / {} / {}", _a, _b, _c);
		
		return "Success";
	}
}
```