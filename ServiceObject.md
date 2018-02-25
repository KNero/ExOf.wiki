ServiceObject는 Service를 호출하기 위한 중요한 수단으로 원하는 Service(특정 Method)를 찾고 Service에 해당하는 Parameter를 지정할 수 있다.
**messageTransform 에서 반환되는 ServiceObject는 Service Path를 반드시 입력해야 한다.**

```java
ServiceObject serviceObject = new ServiceObject(String _path);
```
  
Service에 해당하는 Method를 호출할 때는 ServiceObject의 `final public Object[] getServiceParameter()`의 리턴값을 Method의 Parameter로 사용하게 되는데 이 값은 사용자에 의해 Inbound 혹은 MessageTransform에서 ServiceObject의 public `void setServiceParameter(Object[] _parameter)`를 통해서 지정할 수 있다.
### Parameter 사용의 우선순위
1. 사용자가 지정한 ServiceParameter가 있다면 ServiceParameter사용
   (ServiceParameter는 [Inbound](https://github.com/KNero/ExOf/wiki/Service_Inbound_Outbound) 에서 설정 가능하다)
2. 만약 ServiceParameter 가 설정되지 않았다면 messageTransform 에서 setRequest 에 설정한 값이 전달된다.