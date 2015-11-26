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

- autoRelad : 파일이 수정될 경우 바로 적용할 지의 여부를 결정한다. 
⋅⋅*scheduler  : service.xml의 scheduler use속성을 수정하면 바로 해당 scheduler의 사용 여부를 적용할 지 여부
⋅⋅*serviceVariable : service.xml의 serviceVariable에서 variable을 수정할 경우 서비스에 바로 적용할지 여부