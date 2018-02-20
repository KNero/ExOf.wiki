[설치본을 다운 받는다](https://github.com/KNero/ExOf/releases)(최신 버전을 다운받길 권장)

   다운받은 zip파일을 압축을 풀면 설치는 완료된다.

### 폴더 구조
```
classes
env
lib
logs
webapp (jetty 사용을 위한 템플릿 폴더)
- console (linux에서 console monitoring 실행)
- console.cmd (windows 에서 cmd로 console monitoring 실행)
- server (linux에서 백그라운드 실행)
- serverrun (linux에서 콘솔 모드로 실행)
- serverrun.cmd (windows 에서 cmd로 실행)
- log.sh (tail로 로그를 확인)
```
linux 실행 : server start
linux 정지 : server stop

**사용자 라이브러리 추가는 lib/external 에 추가할 수 있다**

   **사용자 정의 class파일이나 자원은 classes폴더 밑에 저장해 준다**

   설치 후 테스트로 동작하는 Service 로 인해서 스케쥴러가 동작하는 것을 확인할 수 있으며 
이는 service.xml 에 설정을 모두 주석처리하면 동작을 멈출 수 있다