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
    @Service("get")
    @Inbound({HttpGet.class, QueryStringToMap.class})
    public void receiveGet(Map<String, Object> _request) {
        ...
    }


    @Service("post")
    @Inbound({HttpPost.class, JsonToMap.class})
    public void receivePost(Map<String, Object> _request) {
        ...
    }
}
```
- @Service 에 name 을 지정하지 않을 경우 메소드 이름이 서비스 이름으로 등록된다.
- (Inbound)[https://github.com/KNero/ExOf/wiki/Service_Inbound_Outbound] 는 각 서비스를 호출하기전 pre filter 이다. (HttpGet : get 외의 요청은 501 응답을 보낸다. / QueryStringToMap : query string 을 map 으로 변환해 준다.)
- _request의 value 는 ```String``` OR ```List<String>``` 이다.