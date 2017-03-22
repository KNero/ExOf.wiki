service.xml에 Service를 등록한 뒤 해당 Service에 scheduler를 걸어 주면 된다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<services>
	<serviceDirectory class="balam.exof.test.SchedulerTest" path="/test/scheduler">
		<serviceVariable serviceName="testScheduler">
			<variable name="a" value="a1"/>
			<variable name="b" value="b2"/>
			<variable name="c" value="c3"/>
		</serviceVariable>
	</serviceDirectory>
		
	<scheduler id="" servicePath="/test/scheduler/testScheduler" cron="0/5 * * * * ?" duplicateExecution="no" use="yes" initExecution="no"/>
</services>
```

- id : 각 스케쥴러의 id로 중복이 되면 안된다. 사용하지 않을 경우 각 스케쥴러의 id는 자동으로 부여된다.
- servicePath : 실행 시킬 Service Path(ServiceDirectory + "/" + ServiceName)
- cron : 스케쥴러의 실행 시간([Quartz](https://quartz-scheduler.org) 참고)
- duplicateExecution(yes/no) : 이전 스케쥴러가 종료되지 않았다면 다음 스케쥴러를 중복해서 실행할 지 여부
- use(yes/no) : 사용 여부. framework.xml에 autoReload가 활성화 돼 있다면 runtime중에 실행 여부를 설정할 수 있다.
- initExecution(yes/no) : 초기에 한 번 실행할 지 여부.