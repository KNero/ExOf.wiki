Runtime 에서 Service 를 배포할 수 있는 쉬운 방법을 제공한다. 

   Deploy exof 의 lib/external 폴더의 라이브러리만 적용되고 사용하기 위한 Port 설정을 추가하면 사용할 수 있다.
```xml
<port number="3002" type="deploy" id="test" password="S0p8q/ylzIXELzui1jrVlA=="/>
```
id, password 는 사용하지 않을 수 있고 password 는 Console 기능을 사용하여 암호화 할 수 있다. (기본 : P@ssword)
```### API Spec
Service path : /exof/deploy/library (jar 파일 전송)
Service path : /exof/deploy/service (Service 배포)
Service path : /exof/deploy/rollback (배포 rollback)
```
* /exof/ 로 시작되는 서비스는 프레임워크가 사용하는 영역으로 사용을 피하는 것이 좋다.

## 라이브러리 전송
jar 파일 하나만을 전송하게 되며 exof jar 파일에 포함돼 있는 DeployRequester 를 사용해서 쉽게 전송할 수 있다.
```java
DeployRequester requester = new DeployRequester("localhost", 3002);
requester.setId("test");
requester.setPassword("P@ssword");
requester.sendExternalLib(new File("./lib/ext2/ext1.jar"));
```
전송된 파일은 lib/external 폴더에 저장되고 기존 파일은 롤백을 위해 백업된다.

## 배포
```java
DeployRequester requester = new DeployRequester("localhost", 3002);
requester.setId("test");
requester.setPassword("P@ssword");
requester.reloadService();
```
Runtime 에서 배포가 가능하며 배포된 후 부터는 Service가 새로운 라이브러리를 사용하게 된다.

## 배포 취소
배포된 라이브러리가 잘 못되었을 경우 백업해둔 바로 전 버전의 jar 파일로 교체할 수 있으며
하나의 jar 파일의 롤백만을 지원한다.
```
DeployRequester requester = new DeployRequester("localhost", 3002);
requester.setId("test");
requester.setPassword("P@ssword");
requester.rollbackExternalLib("ext1.jar");
```
롤백은 jar의 교체만을 수행하기 때문에 원하는 jar를 모두 롤백하고 배포를 수행해야 롤백된 라이브러리를 Service 에 적용할 수 있다.