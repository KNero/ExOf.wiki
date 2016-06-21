Exof의 환경설정 파일로 container를 제외한 부분은 새로 추가 없이 수정해서 사용하면되며 yaml문법을 따릅니다.
tab은 허용되지 않으며 3번의 스페이스를 기준으로 depth를 구분합니다.

container는 앞에 '-'를 붙여서 리스트임을 표시해서 추가하여야 합니다.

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
```

- autoReload : 파일이 수정될 경우 바로 적용할 지의 여부를 결정합니다.
  - scheduler  : service.xml의 scheduler use속성을 수정하면 바로 해당 scheduler의 사용 여부를 적용할 지 여부
  - serviceVariable : service.xml의 serviceVariable에서 variable을 수정할 경우 서비스에 바로 적용할지 여부

- scheduler : org.quartz로 시작되는 옵션은 Quartz의 환경설정으로 [Quartz](https://quartz-scheduler.org) 홈페이지를 참고해 주세요.