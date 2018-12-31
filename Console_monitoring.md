콘솔을 사용하여 간단한 모니터링을 할 수 있으며 현재는 활성화된 서비스의 리스트만 확인할 수 있으며
console을 사용할 포트를 아래와 같이 설정해야 한다.
```xml
<port number="3001" type="console"/>
```
설치 파일을 다운받고 압축을 푼 뒤 console이라는 파일을 실행하면(windows는 console.cmd) 쉽게 사용할 수 있다.([배포본](https://github.com/KNero/ExOf/releases))
![](https://github.com/KNero/ExOf/blob/master/images/console/console_main.png)
### Framework 정보 가져오기
`(1) get Info` 로 이동 후 각 정보들을 볼 수있다.

service list

![](https://github.com/KNero/ExOf/blob/master/images/console/service%20list.png)

schedule list

![](https://github.com/KNero/ExOf/blob/master/images/console/schedule%20list.png)

port list

![](https://github.com/KNero/ExOf/blob/master/images/console/port%20list.png)

(dynamic setting 은 key, value 구조로 간단한 변수를 저장하는 기능.)

### set Info
service variable 변경 및 스케쥴러 관련 작업을 수행할 수 있고 dynamic setting 값을 변경할 수 있다.
```
(1)service variable
(2)scheduler on/off
(3)scheduler cron expression
(4)add dynamic setting
(5)update dynamic setting value, description
(6)remove dynamic setting
(9)quit
```


### Update service variable