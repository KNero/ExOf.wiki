Exof의 환경설정 파일로 container를 제외한 부분은 새로 추가 없이 수정해서 사용하면되며 yaml문법을 따른다.
tab은 허용되지 않으며 3번의 스페이스를 기준으로 depth를 구분한다.

container는 앞에 '-'를 붙여서 리스트임을 표시해서 추가하여야 한다.

```yaml
framework :
   container :
      #- a.b.c.Test
      
   autoReload :
      scheduler : yes
      serviceVariable : yes
   
   scheduler :
      org.quartz.scheduler.instanceName : SchedulerInit
      org.quartz.threadPool.threadCount : 5
      org.quartz.jobStore.class : org.quartz.simpl.RAMJobStore
      org.quartz.threadPool.class : org.quartz.simpl.SimpleThreadPool
      org.quartz.scheduler.instanceId : AUTO
      org.quartz.jobStore.misfireThreshold : 60000

   external :
```

- autoReload : 파일이 수정될 경우 바로 적용할 지의 여부를 결정한다.
  - scheduler  : service.xml의 scheduler use속성을 수정하면 바로 해당 scheduler의 사용 여부를 적용할 지 여부
  - serviceVariable : service.xml의 serviceVariable에서 variable을 수정할 경우 서비스에 바로 적용할지 여부

- scheduler : org.quartz로 시작되는 옵션은 Quartz의 환경설정으로 [Quartz](https://quartz-scheduler.org) 홈페이지를 참고.
- external : 사용자가 추가로 사용하고 싶은 설정을 정의해서 사용할 수 있다.

### external
예제 1)
```yaml
   external :
      test : abcde
```
```java
Map<String, Object> extMap = SystemSetting.getInstance().getExternal();
Assert.assertEquals("abcde", extMap.get("test"));
```
예제 2)
```yaml
   external : abcde
```
```java
String test = SystemSetting.getInstance().getExternal();
Assert.assertEquals("abcde", test);
```