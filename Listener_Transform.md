Transform은 ChannelHandler에 의해서 받은 데이터를 ServiceObject로 변환하는 역할을 한다.  
ServiceObject는 서비스를 호출하기 위한 객체로 Service를 호출하는 모든 데이터는 ServiceObject로 Wrapping 되어야 한다.  

   ServiceObject 생성 시 전달되는 **`servicePath(service directory path + "/" + service name)`** 를 통해 요청 데이터가 호출해야 할 Service를 지정할 수 있으며 수신 받은 데이터는 setRequest를 통해서 serviceObject에 저장한다.
```java
ServiceObject serviceObject = new ServiceObject("servicePath");
serviceObject.setRequest(receiveData);
```
  
   Transform은 ``` team.balam.exof.module.listener.handler.transform.ServiceObjectTransform<T>```를 구현하여 사용하며 
여기서 T는 ChannleHandler에 의해서 최종 적으로 전달되는 객체의 타입이다.  

이렇게 구현된 Transform은 listener.xml의 port에 설정해 준다.
```xml
<port number="2000" ssl="no" maxLength="8192">
	<messageTransform class="team.balam.exof.module.listener.handler.transform.HttpTransform"/>
</port>
```

```ServiceObject transform(T _msg) throws Exception```구현 시 ```team.balam.exof.module.listener.handler.transform.BadFormatException```를 던질 경우 에러와 함께 클라이언트 세션을 닫을 수 있다.

   ```default void init(PortInfo _portInfo)```을 Override해서 사용할 경우 [Port의 Attribute를 전달 받아서 사용할 수 있다.](https://github.com/KNero/ExOf/wiki/Listener-ChannelHandler#init-로-전달되는-portinfo는-listenerxml에-추가된-의-attribute를-전달해-준다)

## 현재 구현돼 있는 Transform
### HttpTransform
```java
team.balam.exof.module.listener.handler.transform.HttpTransform
```
``` io.netty.handler.codec.http.FullHttpRequest ```의 ``` uri() ```Mehtod를 통해서 얻은 Path를 통해
ServiceObject를 생성하며 FullHttpRequest 가 ServiceObject의 request로 전달된다.
```xml
<port number="2000" maxLength="8192">
	<channelHandler class="team.balam.exof.module.listener.handler.codec.HttpServerCodec"/>
	<messageTransform class="team.balam.exof.module.listener.handler.transform.HttpTransform"/>
</port>
```
### SimpleJsonTransform
```java
team.balam.exof.module.listener.handler.transform.SimpleJsonTransform
```
ChannelHandler에서 String의 객체를 넘겨줘야 하며 넘어온 json format의 String객체를 ```Map<String, Object>```로 변환한다.
변환된 객체에서 ``` setServicePathKey(String servicePathKey) ```에 의해 설정된 키값으로 servicePath를 찾으며
이 servicePath로 ServiceObject를 생성한다. ```Map<String, Object>```로 변환 된 객체는 request로 전달된다.
```xml
<port number="2000" maxLength="8192">
	<messageTransform class="team.balam.exof.module.listener.handler.transform.JsonTransform"/>
</port>
```
또한 다른 Transform에서 SimpleJsonTransform을 객체로 생성하여 변환용도로 사용할 수 있으며 이 경우 ```convert(String _msg)```를 사용하여 Map을 변환할 수 있다. 이때도 동일하게 servicePathKey로 servicePath를 찾아 ServiceObject를 생성하게 된다.

   **```setServicePathKey(String servicePathKey)```를 사용하여 json 에서 service path 의 key 를 변경할 수 있다.**
### 다른 JsonTransform 만들기
```java
team.balam.exof.module.listener.handler.transform.AbstractJsonTransform
```
이 클래스를 확장하면 Object 로 변환하는 JsonTransform 을 만들 수 있다.
```java
public class TestValue {
    private String servicePath;
    private String a;
    private int b;

    public String getServicePath() {
        return servicePath;
    }

    public void setServicePath(String servicePath) {
        this.servicePath = servicePath;
    }

    public String getA() {
        return a;
    }

    public void setA(String a) {
        this.a = a;
    }

    public int getB() {
        return b;
    }

    public void setB(int b) {
        this.b = b;
    }
}

// 위에 생성한 클래스로 변환해 주는 transform 을 만든다.
public class JsonTransformTest extends AbstractJsonTransform<TestValue> {
    public JsonTransformTest() {
        super(TestValue.class);
    }
}
```