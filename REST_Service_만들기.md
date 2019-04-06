서비스를 개발하기 위해서는 우선 클래스를 만들고 서비스 디렉토리로 지정해 준다.
```java
@ServiceDirectory("/test") //서비스 디렉토리의 path 를 설정한다.
public class HttpService {
}
```
그리고 서비스에 해당하는 메소드를 만들어 준다. 
```java
@ServiceDirectory("/test")
public class HttpService {
    @RestService(method = HttpMethod.GET, name = "get")
    public void receiveGet(@Variable("paramA") String paramA, @Variable("paramB") String paramB) {
        ...
    }


    @RestService(method = HttpMethod.POST, name = "/rest/post1/{variable1}", bodyToObject = TestObject.class)
    public void post1(@Variable("variable1") String variable1, @Variable("a") String a, TestObject object) {
        ...
    }
}
```
- 예제와 같이 service path 의 variable1 과 url 의 query string 인 a (? 뒤로 붙는) 그리소 body 의 json 형태의 데이터를 object 로 변환할 수 있다. (bodyToObject 설정이 있을 경우에만 json이 object 로 변환되며 content-type 이 application/json 이어야 한다.)

- @Service 에 name 을 지정하지 않을 경우 메소드 이름이 서비스 이름으로 등록된다.

- query string 의 value 는 ```String``` OR ```List<String>``` 이다.

- http accept header 의 값이 application/json 일 경우 return 값을 json string 으로 변환해 준다.